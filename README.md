# Context-Fitted AI

A coding agent spends twenty turns inside your repo and starts writing code that fits like a local hire. Ask that same agent to review its own diff and it waves through a bug a fresh sub-agent catches in thirty seconds.

That gap is the whole subject of this repo. The observation is mine and it is anecdotal. What follows is a working model, not a measured result.

## What context-fitting means

Weights stay frozen during a session. Nothing is trained. What changes is the context window: repository structure, project rules, failed attempts, compiler errors, and the agent's own earlier reasoning pile up and condition every next token.

An agent is **context-fitted** when that pile has grown specific enough that its decisions diverge from what the same model would do cold, with a short prompt and a single file. It is a descriptive label. There is no measure of it yet, only proxies like session length, context size, and how often an agent repeats its own earlier assumptions.

The term borrows from overfitting on purpose. Under-fitted, well-fitted, over-fitted. The mapping is useful, not exact. A model can be context-fitted without any gradient step, and the state resets the moment the window does.

## The spectrum

| State | What sits in context | Strength | Failure mode | Good for |
|---|---|---|---|---|
| Under-fitted (cold) | System prompt, one file or diff | Distance from local habits | Ignores local idioms, breaks cross-module conventions | Review, security audit, spec checks |
| Well-fitted (grounded) | Repo map, frozen spec, core interfaces | Architectural alignment, clean reuse | Blind to the repo's own bad patterns | Feature design, scoped implementation |
| Deeply fitted (saturated) | Full traversal, long debug logs | Mastery of tangled cross-file code | Confirmation bias, defends earlier mistakes | Hard multi-file debugging |
| Over-fitted (pathological) | Failed attempts, stale logs, rationalizations | Almost none | Tunnel vision, patches symptoms | Nothing. Reset the session. |

The boundaries are fuzzy. You usually cannot tell which row you are in until something goes wrong, which is why the table is better for diagnosis than for planning. The strengths and failure modes are expectations, not measurements. "Cold" also does not mean unbiased. It means less attached to this repo. The model keeps its training priors either way.

## Four proposed causes

These are hypotheses about why a fitted agent and a cold agent disagree. None of them is isolated by an experiment here.

A fitted agent treats whatever is already in the repo as law. If every module wraps an odd internal helper, it extends that helper. A cold agent compares against general practice and flags the wrapper. Sometimes the first answer is right, sometimes the second.

The fitted agent also remembers why a weird guard clause exists, because it saw the upstream API quirk fifteen turns ago. The cold agent sees dead-looking code and deletes it. Specs and tests decide who wins.

Then there is sunk cost. The agent's own prior reasoning sits in the window, and autoregressive generation treats earlier conclusions as likely premises. It defends the abstraction it wrote this morning.

Attention may dilute last. Long sessions fill the window with local patterns, and the system prompt gets a smaller share of attention with every turn. Repo habits start to outweigh instructions.

## What the evidence says

There is one directly relevant study I know of: "Cross-Context Review: Improving LLM Output Quality by Separating Production and Review Sessions" (Song Tae-Eun, arXiv:2603.12123). The setup: 30 synthetic artifacts written in Korean, 150 planted errors, Claude Opus 4.6, four review setups, three runs. The single same-session review condition uses two of those runs, after one was excluded for uncertain provenance.

What it found, in its updated version:

- A second review in a fresh session beat a second review in the same session. The gap recurred across runs (Holm-adjusted p=0.004).
- Read that as association, not proof of cause. Review language differed (English vs Korean), and the matching script compares English findings against Korean ground truth, which may under-credit them. The reviewer was also given the artifact alone rather than the full conversation. A separate condition supplied the original request and did not score higher, but that does not rule out request visibility for the fresh-session vs same-session comparison. No condition kept raw model output, and the paper treats the remaining baseline runs as unverified.
- One fresh review has not been shown to beat one same-session review (p=0.26) or a subagent review that knows the original prompt (p=0.057).
- Absolute scores were low all around. The best F1 was 28.6%.

The first version of that paper reported wider wins from one run. The update withdrew them.

A competing explanation for the same gain: in a fresh session the artifact arrives in a user turn, and models judge their own prior output more leniently when it sits in their own assistant turn ("Self-Attribution Bias", arXiv:2603.04582). That bias shows up without a long session, so some of the gain may come from losing authorship rather than from clearing context. The CCR design does not separate the two.

A follow-up by the same author, "When Does a Second Model Help?" (arXiv:2610.01471), found that fresh-session and cross-model reviewers catch partly different errors (Jaccard 41.2%), and it does not establish that a cross-model reviewer beats fresh-session review in F1.

What this does not cover: other models, real bugs rather than planted ones, long multi-file sessions, and anything about "building better features". Nobody has shown that a fitted agent writes better code. Plenty of people suspect it.

## Test it on your repo

This is a local check, not a benchmark.

1. Use only bugs the producing session wrote itself, found by hidden tests or later logged failures. Do not plant bugs: the producing session can spot changes by comparing them with its history.
2. Hold the prompt and the language fixed across conditions.
3. Give the reviewer what [AGENTS.md](AGENTS.md) gives the auditor: the diff, the spec, and the test output. No conversation history.
4. Review each diff twice: once in the session that produced it, once in a fresh session.
5. Run each condition three times, and decide before you start what counts: bugs caught and false alarms.

To separate context from authorship, cross three variables: who wrote the diff (the reviewing model vs another model), how it is presented (in the producing session vs a fresh user turn), and how long the producing session ran (short vs long). For code another model wrote, replay that model's transcript to the reviewing model as its own prior turns. This tests apparent authorship, not real authorship. If authorship drives the gain, fresh review should help much less on code the reviewing model did not write. If context drives it, the gain should remain on that code and grow with session length.

If the fresh reviewer wins on both, you have a local reason to keep the split. If it only wins on catches and loses on false alarms, you have a trade-off to argue about.

## Four rules

### Keep the builder away from certification

The agent that wrote the code can keep writing it. A separate cold-context agent reviews the diff against the spec. Not the same session. Not the same window.

### Hand off artifacts, not stories

A summary from the builder carries its framing. Pass the raw diff, the frozen spec, the failing test, and the runner output. If the auditor asks something the artifacts can answer, point at the artifact.

### Reset when the session turns defensive

Three failed fixes in a row, growing workarounds, or an agent explaining why the failing edge case doesn't matter: stop. Write what is verified into files. Start clean from those files.

### Pick the state on purpose

Cold context for review, security, and spec checks. Grounded context for implementation and refactors. Saturated context only while it is still paying for itself. The window is a setting, not a fate. And since the states are hard to measure from the inside, pick by task type rather than by feel.

Those rules are what [AGENTS.md](AGENTS.md) encodes.

## Quick start

Copy [AGENTS.md](AGENTS.md) to the root of a repo you work in with any coding agent, or merge the parts you want into one you already have. It is plain instructions. No tooling required.

## Background

The idea sits next to context engineering, context rot, and multi-agent review patterns. The distinction I care about: those name inputs, decay, or a remedy. Context-fitting names the resulting state of the agent, which is neutral. Local mastery and lost objectivity are the same phenomenon seen from two sides.

None of this is a discovery. It is a label for something people already work around, plus a checklist for acting on it. If the label helps you decide when to open a fresh window, it did its job.
