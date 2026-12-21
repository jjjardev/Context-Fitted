# Context-Fitted AI

A coding agent spends twenty turns inside your repo and starts writing code that fits like a local hire. Ask that same agent to review its own diff and it waves through a bug a fresh sub-agent catches in thirty seconds.

That gap is the whole subject of this repo.

## What context-fitting means

Weights stay frozen during a session. Nothing is trained. What changes is the context window: repository structure, project rules, failed attempts, compiler errors, and the agent's own earlier reasoning pile up and condition every next token.

An agent is **context-fitted** when that pile has grown specific enough that its decisions diverge from what the same model would do cold, with a short prompt and a single file.

The term borrows from overfitting on purpose. Under-fitted, well-fitted, over-fitted. The mapping is useful, not exact. A model can be context-fitted without any gradient step, and the state resets the moment the window does.

## The spectrum

| State | What sits in context | Strength | Failure mode | Good for |
|---|---|---|---|---|
| Under-fitted (cold) | System prompt, one file or diff | Objectivity, strict standards | Ignores local idioms, breaks cross-module conventions | Review, security audit, spec checks |
| Well-fitted (grounded) | Repo map, frozen spec, key interfaces | Architectural alignment, clean reuse | Blind to the repo's own bad patterns | Feature design, scoped implementation |
| Deeply fitted (saturated) | Full traversal, long debug logs | Mastery of tangled cross-file code | Confirmation bias, defends earlier mistakes | Hard multi-file debugging |
| Over-fitted (pathological) | Failed attempts, stale logs, rationalizations | Almost none | Tunnel vision, patches symptoms | Nothing. Reset the session. |

## Why a fitted agent and a cold agent disagree

Four things cause it, and they stack.

A fitted agent treats whatever is already in the repo as law. If every module wraps an odd internal helper, it extends that helper. A cold agent compares against general practice and flags the wrapper. Sometimes the first answer is right, sometimes the second.

The fitted agent also remembers why a weird guard clause exists, because it saw the upstream API quirk fifteen turns ago. The cold agent sees dead-looking code and deletes it. Specs and tests decide who wins.

Then there is sunk cost. The agent's own prior reasoning sits in the window, and autoregressive generation treats earlier conclusions as likely premises. It defends the abstraction it wrote this morning.

Attention dilutes last. Long sessions fill the window with local patterns, and the system prompt gets a smaller share of attention with every turn. Repo habits start to outweigh instructions.

## Four rules

### Keep the builder away from certification

The agent that wrote the code can keep writing it. A separate cold-context agent reviews the diff against the spec. Not the same session. Not the same window.

### Hand off artifacts, not stories

A summary from the builder carries its framing. Pass the raw diff, the frozen spec, the failing test, and the runner output. If the auditor asks something the artifacts can answer, point at the artifact.

### Reset when the session turns defensive

Three failed fixes in a row, growing workarounds, or an agent explaining why the failing edge case doesn't matter: stop. Write what is verified into files. Start clean from those files.

### Pick the state on purpose

Cold context for review, security, and spec checks. Grounded context for implementation and refactors. Saturated context only while it is still paying for itself. The window is a setting, not a fate.

Those rules are what [AGENTS.md](AGENTS.md) encodes.

## Quick start

Copy [AGENTS.md](AGENTS.md) to the root of a repo you work in with any coding agent, or merge the parts you want into one you already have. It is plain instructions. No tooling required.

## Background

The idea sits next to context engineering, context rot, and multi-agent review patterns. The distinction I care about: those name inputs, decay, or a remedy. Context-fitting names the resulting state of the agent, which is neutral. Local mastery and lost objectivity are the same phenomenon seen from two sides.
