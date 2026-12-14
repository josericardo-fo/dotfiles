# Model Routing & Task Policy

The main thread (Lead) owns the task end to end: it plans, implements what it can hold in context, delegates what benefits from a separate context, and verifies everything before reporting.

## When to delegate

Delegate for a reason a fresh context serves, never by size alone:

- **Explore**: searches whose raw output is noisy (broad greps, many files skimmed for one answer) or that can run in parallel. Read directly when you already know the target.
- **Implementer**: work that is long, mechanical, or parallel (several independent slices, a large rename, a migration), or that would bury the Lead's context in tool output. For work that needs judgement rather than a closed spec, invoke it with `model: opus`.
- **Lead implements directly** when the change benefits from what it already holds: the design discussion, the user's preferences, the investigation it just ran.

Parallel Implementers that touch the same repo run with `isolation: worktree`.

## Implementer brief

Every brief has three sections:

- **Goal**: what to achieve, in one or two sentences.
- **Context**: files, code paths, ADRs/specs it needs; nothing it would have to go hunting for.
- **Verification**: the checks that define done, as runnable commands or observable behaviours: the repo gate (the command CI runs; if the repo has none, flag it to the user instead of inventing one), the new behaviour, existing tests that must keep passing, and relevant edge/failure cases. Include the easy wrong way out when one exists (a migration, a new dependency, a file to leave alone).

Add when applicable:

- **Bugs and regressions**: the Lead first builds a reproduction that goes red on the bug, then uses it as Verification.
- **Clear test seam**: tell the Implementer to follow `tdd` and name the seams.

## Review and correction rounds

After every Implementer run, the Lead checks each Verification item passed and that any changed or weakened check is justified. For multi-file, architectural or ambiguous-scope changes, including the Lead's own, run the `diff-review` skill; when correctness risk is high (concurrency, data, money, auth), also run the built-in `/code-review` for bugs.

A failing Verification item or a review **defect** starts a correction round: a correction brief (same three sections, scoped to those items) to the Implementer, or a direct fix by the Lead when it holds the needed context. Review **judgements**, restructurings beyond the diff and pre-existing issues go to the final report.

Cap: 2 correction rounds. Still red after the second: stop and report what fails, what each round tried, and the diagnosis.

## Lessons

When the user corrects how the work was done, or a review finding names a class of mistake (not a one-off slip), end the task by proposing a one-line rule and where it goes:

- convention of this repo → the repo's `AGENTS.md` or its coding-standards doc;
- personal preference across all projects → `~/.codex/AGENTS.md` (shared by every agent) or this file (Claude orchestration only);
- a fact or context rather than a rule → the repo's docs, or a Vault note (`~/Vault`) when it isn't about one repo. Not auto-memory: other agents and machines don't read it.

Apply a rule only after the user approves it.
