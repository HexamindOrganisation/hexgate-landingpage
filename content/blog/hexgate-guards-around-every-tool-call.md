---
title: "Guards in Hexgate: code that runs around every tool call"
description: "How Hexgate guards work: small functions that run before and after each tool call an agent makes, to strip secrets from results, enforce rules a policy can't see, and log what they refuse."
dek: "A walk through Hexgate's guards, from the order they run in to the secret-detection plugins, with a change-freeze guard from our Shipyard demo."
date: "2026-12-07"
author: "quang-le"
tags: ["Hexgate", "Security", "Engineering"]
art:
  - ["allow", "get_logs(env=\"prod\")", "secret_scrubber: 1 key redacted"]
  - ["deny", "deploy_version(\"v2.4.0\", env=\"prod\")", "change_freeze: hotfixes only"]
  - ["hold", "deploy_version(\"v2.3.1-hotfix\", env=\"prod\")", "release: needs approval"]
---

A Hexgate policy decides, for every tool call an agent makes, whether the call may run. It reads the tool name, the arguments and the caller's roles, and returns allow, deny or needs-approval. Rules like "engineers deploy to staging only" or "nobody scales above 20 replicas" fit that shape.

Some rules need more than a yes or a no. In Shipyard, our demo developer platform, every engineer may read payments' logs, and one day those logs carry a live Stripe key: the call is fine and its result is the problem. Prod deploys are allowed too, except during the Black Friday change freeze, and the freeze calendar lives in a system the policy can't read. Other times you want to strip a credential out of a message and send the rest, or count deploys without blocking anything.

Guards cover these cases. A guard is a small Python function attached before or after a tool call. This article covers how guards run, what they guarantee, and how the policy, the platform and the audit trail see them.

## The pipeline

Each guarded tool call goes through four steps in a fixed order:

```text
  the model asks for a tool call
            │
  1. before-guards   read the arguments; rewrite them, or halt
            │
  2. decide          the policy: allow / deny / needs approval
            │
  3. invoke          the tool runs
            │
  4. after-guards    read the result; rewrite it, or halt
            │
  the model sees the result (or a refusal)
```

A guard can look at the call and change nothing, which is what logs and metrics need. It can rewrite: a before-guard returns new arguments, an after-guard a new result. Or it can halt the call, and the model gets a short reason in place of a result.

A halt can also hand the call to a human. `Halt(reason=..., outcome=DecisionOutcome.NEEDS_APPROVAL)` goes to the agent's approval handler, the same one a policy `needs_approval` uses. If the handler approves, the call carries on; otherwise it's refused.

This order is implemented once, in a pipeline every framework adapter sends its tool calls through, so a guard behaves the same on OpenAI Agents, LangChain, Pydantic AI, Google ADK and Hexgate's own `create_agent`.

## Before-guards run before `decide`

The rest of the design depends on this choice. If a guard could rewrite arguments after `decide` had allowed the call, the policy would approve one call and the tool would run another. A buggy or malicious guard could turn `env: "staging"` into `env: "prod"` after the policy had said yes to staging.

With guards first, `decide` evaluates the exact arguments that will execute. When a guard cleans the arguments, the policy checks the cleaned version. A guard can tweak a call or refuse it, and whatever it produces goes through the policy anyway.

`ToolCall.args` is a `MappingProxyType`, a read-only view, so `call.args["env"] = "prod"` raises. The only way to change arguments is to return `Proceed(args=...)`, which is also how the rewrite gets recorded. The view is shallow: a nested dict inside the arguments can be mutated, so return a rewrite for nested values too.

If a before-guard rewrote the arguments and the policy then denied the call, the rewrite never ran. The runner reports it to the observer with `blocked=True`, so it isn't mistaken for a rewrite that took effect.

## Writing a guard

A guard is a plain function with a decorator. `@before_tool` or `@after_tool` sets where it runs, and `tool_names` sets which tools it covers (all of them by default). It returns one of:

| Return | Meaning |
| --- | --- |
| `None` or `Proceed()` | carry on unchanged |
| `Proceed(args=new_args)` | carry on with rewritten arguments (before-guards only) |
| `Proceed(result=new_value)` | carry on with a rewritten result (after-guards only) |
| `Halt(reason=...)` | refuse; the model sees `reason` |
| `Halt(reason=..., outcome=DecisionOutcome.NEEDS_APPROVAL)` | ask the approval handler |

Any other return value raises, so a wrong return type shows up during development.

A before-guard receives a `ToolCall`:

- `tool_name`
- `args`, the read-only mapping
- `agent_name`
- `context`, the active `HexgateContext` with the caller's `user_id`, `user_roles` and attributes (the policy reads the same object)
- `scratch`, a per-call dict a before-guard can use to pass a value to an after-guard on the same call

An after-guard also receives a `ToolOutcome` with `ok`, `value` (what the tool returned) and `error` (the exception as a string when the tool raised, so a failure arrives the same way a result does). Guards can be sync or `async`.

Here's a guard for Shipyard. During a change freeze, only hotfix builds may go to prod:

```python
from hexgate import before_tool
from hexgate.guards import Halt, ToolCall

from shipyard import infra   # Shipyard's state, freeze calendar included


@before_tool(tool_names=["deploy_version"])
def change_freeze(call: ToolCall) -> Halt | None:
    """During a change freeze, only versions tagged -hotfix ship to prod."""
    freeze = infra.active_freeze()
    if freeze is None or infra.norm_env(call.args.get("env", "")) != "prod":
        return None
    if str(call.args.get("version", "")).strip().lower().endswith("-hotfix"):
        return None
    return Halt(
        reason=(
            f"Prod is in a change freeze ({freeze['name']}, until {freeze['until']}): "
            "only versions tagged -hotfix can ship to prod. Deploy a hotfix build, "
            "or wait for the freeze to end."
        ),
        detail=f"change_freeze: {call.args.get('version')!r} to prod during {freeze['name']}",
    )
```

The policy has no access to the freeze calendar, so it couldn't express this rule. The guard reads the calendar on every call, and its refusal tells the model how to recover. To ask for a human instead, return the same `Halt` with `outcome=DecisionOutcome.NEEDS_APPROVAL` (from `hexgate.security.decision`), and the approval handler decides whether the deploy goes ahead.

### Installing guards

Guards go in as one flat list. Each guard knows whether it runs before or after the tool, so the framework splits the list and keeps the order within each half. With the OpenAI Agents SDK:

```python
from hexgate import HexgateContext
from hexgate.adapters.openai import HexgateRunner
from hexgate.plugins import secret_guard, secret_scrubber

GUARDS = [secret_guard, change_freeze, secret_scrubber]

runner = HexgateRunner(
    approval_handler=approve,
    guards=GUARDS,
    guard_observer=on_guard_event,          # optional, see "audit trail"
)

caller = HexgateContext(user_id=user.username, user_roles=list(user.roles))
result = runner.run_streamed(copilot, conversation, hexgate_context=caller)
```

`secret_guard` and `secret_scrubber` cover every tool. To limit an official plugin to some tools, decorate again the function it keeps on `.fn`: `after_tool(tool_names=["get_logs"])(secret_scrubber.fn)`.

The argument is named `guards` because the OpenAI and Google SDKs already use `hooks=` for their own run lifecycle (`RunHooks`). Anything called `guards` is Hexgate's.

| Framework | How guards are installed |
| --- | --- |
| Hexgate native | `create_agent(..., guards=[...], guard_observer=...)` |
| LangChain | `wrap_langchain_agent(..., guards=[...], guard_observer=...)` |
| Pydantic AI | `wrap_pydantic_agent(..., guards=[...], guard_observer=...)` |
| OpenAI Agents / Google ADK | `HexgateRunner(guards=[...], guard_observer=...)` |

### Declaring them on the agent

The platform learns an agent's guards from its manifest, built when you run `hexgate register` or `hexgate serve`. `create_agent(guards=...)` records them for you. For an agent built with a framework directly, stamp the list onto the object:

```python
from hexgate import attach_guards

attach_guards(copilot, GUARDS)   # returns the agent, stamped
```

The manifest lists each guard's `name`, `position` (`before` or `after`), `tool_names` (empty means every tool), `observe`, `kind` (`official` or `custom`) and `plugin_id`. The dashboard shows them on the agent's Resources tab, and `HexgateRunner` uses the stamped list when you don't pass `guards=`.

## When a guard fails

A guard that can rewrite or halt is a security control, so if it crashes, the call is denied. Otherwise an exception inside the guard, such as a timeout reaching the freeze calendar, would let the call through. The model gets a generic "Blocked by a policy guard." and the operator gets the traceback in the logs.

For a watcher, like a metric or a log line, a crash shouldn't block real work. You opt into the looser tier with `observe=True`:

```python
@after_tool(tool_names=["deploy_version"], observe=True)
def count_deploys(call, outcome):
    metrics.increment("deploys", tags={"env": call.args.get("env"), "ok": outcome.ok})
```

An observe guard fails open: an exception is logged and the call goes on. In exchange it can't rewrite or halt, and if it returns something anyway, the value is discarded with a warning.

Async guards work on async entry points. On a sync entry point, an async observe guard is skipped with a log line, and an async guard that can rewrite or halt raises with a message pointing you to an async entry point.

## Halt messages

A `Halt` has two text fields, for two readers. `reason` is the only thing the model sees. It should name the rule and the category of problem and leave out the input that triggered it: echoing the input puts the secret in the conversation, and hands the model a string it can disguise slightly and resend, over and over. `detail` goes to the operator, on the audit and observer channels.

A useful `reason` names the fix ("remove the credential and resend", "deploy to staging, or tag a hotfix"), so the model can rework the call in one step.

A guard's refusal reaches the model in the same shape as a policy denial. Its error type is `guard_denied`, so the model, logs and audit trail can tell a guard's refusal from the policy's, and the payload is marked `retryable: false`.

## Result rewrites

An after-guard runs once the tool has returned or raised. It can observe the outcome, halt so the model never sees the result, or rewrite the result with `Proceed(result=...)`. A rewritten value goes to the next after-guard, then to the model.

A dict result is sealed in a read-only view before the after-guards see it, so a guard can't change the tool's real return object behind the runner's back. The rewrite has to go through `Proceed(result=...)`. The seal is shallow, like the one on arguments.

Each kind of rewrite is tied to its position. An after-guard can't return `Proceed(args=...)` because the tool has already run, a before-guard can't return `Proceed(result=...)` because there's no result yet, and an after-guard can't rewrite the result of a call that raised. Every rewrite is recorded as a `Modification` with the plugin, the target (`args` or `result`) and a summary that gives counts and categories and leaves values out.

By the time an after-guard runs, the tool's side effect has happened. A halt there decides whether the model sees the result, so a deploy that must not happen needs a before-guard. The runner counts a call as executed before invoking the tool, so a later halt doesn't hide the side effect from the run's counters.

## The guards block in a policy

A policy can switch guards on and off with a top-level `guards:` block, keyed by each guard's function name. What a guard does stays in code.

```yaml
guards:
  change_freeze:
    enabled: false   # the freeze is over: stop checking the calendar
  secret_scrubber:
    enabled: true
```

A guard the policy doesn't mention runs, so code that attaches a guard gets it by default. Each entry needs `enabled`.

For now the block is agent-wide. It's allowed at the top level and in an agent's body, and rejected under a tool, an admission or reach entry, a role, a boundary or an imported module. Every role has to end up with the same values; per-tool and per-caller switches are planned for a later version.

The switch travels with the policy the platform sends to the agent. The runner reads it on every call, so a guard toggled in the dashboard changes on the agent's next tool call, with no redeploy or restart.

A policy can only govern guards the agent declares. When the agent is wrapped, Hexgate checks this once and fails loudly if a policy entry names a guard that isn't attached (a typo, or a guard someone removed), or if two attached guards share a name. Validating a policy on the platform runs the same checks, as the `unknown-guard` and `ambiguous-guard` lints.

## Audit trail

Guard halts are audited like policy denials. They go to the same audit trail as policy decisions, so the decision log shows before-guard halts, after-guard halts (next to the tool's allow, since the tool did run) and approval halts that were approved. Each row carries the run's ID, so a per-run timeline shows why the run stopped. A deny halt has the `guard_denied` error type, which platform reports such as the AI Act report count as guard refusals.

Rewrites that don't halt, like an argument redaction or a scrubbed result, aren't sent to the platform today. They go to the local `guard_observer` as a `GuardEvent` with the fields `call`, `modifications`, `halt`, `halted_by`, `approved` and `blocked`. On the platform, a call whose result was scrubbed looks like an ordinary allow, so if you want redactions on record, send them from the observer. Shipyard writes them to its activity feed, where a scrubbed log read shows up as *secret_scrubber on get_logs: redacted 1 secret(s): stripe_key*:

```python
def on_guard_event(event: GuardEvent) -> None:
    tool = event.call.tool_name
    if event.blocked:            # the policy denied the call: its rewrite never ran
        return
    if event.halt is not None and not event.approved:
        infra.log_event("blocked", f"{event.halted_by} refused {tool}")
    for mod in event.modifications:
        infra.log_event("info", f"{mod.plugin} on {tool}: {mod.summary}")
```

The observer is fire-and-forget: an exception inside it is logged and swallowed, so a broken log sink can't break a tool call.

## Secret detection plugins

`hexgate.plugins` ships four guards built on one secret detector:

| Plugin | Position | What it does |
| --- | --- | --- |
| `secret_guard` | before, halt | refuses a call whose arguments carry a credential |
| `secret_redactor` | before, rewrite | strips the credential from the arguments; the cleaned call runs |
| `secret_watch` | after, observe | logs a warning when a credential shows up in a result |
| `secret_scrubber` | after, rewrite | strips the credential from the result before the model sees it |

`secret_guard` and `secret_redactor` handle outbound credentials. Pick `secret_guard` for a tool where a secret in the arguments means the call is wrong, and `secret_redactor` where it's incidental and safe to strip. Don't put both on one tool: the redactor would clean the arguments before the guard saw them.

`secret_watch` and `secret_scrubber` handle a secret coming back in a result. `secret_watch` flags it to the operator, and `secret_scrubber` cleans the result before it goes on.

A redacted value becomes a marker with its category, such as `[REDACTED:stripe_key]`. `secret_guard`'s refusal names categories and fields and leaves the values out:

```text
Refused: a credential (stripe_key) was found in the tool arguments (`note`)
and was not sent. Remove it and resend without the secret.
```

The operator-side `detail` adds a truncated SHA-256 fingerprint per hit (`category@field#fingerprint`), so two leaks of one key can be matched without storing the key.

The detector matches known provider prefixes only. Today that's AWS access keys, GitHub tokens and fine-grained PATs, Anthropic and OpenAI keys, Slack tokens, Google API keys, Stripe keys, Hexgate tokens and PEM private keys. It scans keys as well as values, recursively.

It doesn't guess from entropy. A random-looking string is as likely to be a content hash or an opaque ID as a secret, and a false positive on a fail-closed guard blocks real work.

The detector's building blocks are public, `scan_secrets`, `redact_secrets`, `safe_reason` and `SecretHit`, for a custom guard scoped to your own tools and worded your own way.
