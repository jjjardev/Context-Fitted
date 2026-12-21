# AGENTS.md

## Context-fitting protocol

This repo runs an explicit builder/auditor split. Keep local mastery where it helps, and keep objectivity where it matters. The split is a heuristic drawn from the model in README.md, not a proven rule. Treat it as a default and measure locally.

### Roles

**Builder (primary session).** Plans, implements, refactors, debugs. Reads the repo, the spec, related modules, and its own logs. Should stay well-fitted: enough context to match local conventions, not so much that it stops questioning them.

**Auditor (isolated sub-agent).** Reviews diffs, hunts edge cases, checks security, verifies the spec. Starts with zero history from the builder. May read the repository, but never the builder's conversation.

### Handoff rule

Do not forward summaries, excuses, or chain-of-thought from the builder to the auditor. Pass:

1. The git diff or changed files.
2. The frozen spec, issue, or acceptance criteria.
3. Test, lint, and type-check output.

A review request goes in a fresh user message in a new session, never as a follow-up in the builder's own thread.

The builder records any non-obvious invariant, with its evidence, in a code comment, test, or spec. An unwritten invariant is one the auditor may flag for removal.

### Reset triggers

Pause and de-fit when any of these show up:

- Three failed attempts at the same test or build.
- Workarounds piling up instead of a root cause fix.
- The agent explaining why a failing case doesn't matter.

Recovery:

1. Write verified progress and open blockers into files or the spec.
2. Stop and ask the user or orchestrator to start a new session.
3. In the new session, start from the files only.

### Scope note

The auditor's findings are advisory. The builder or the human decides. A cold agent can be confidently wrong about local invariants, and the spec is the tiebreaker. If the spec is missing or contradicts the code, ask the human instead of picking a side.
