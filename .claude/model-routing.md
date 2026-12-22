# Orchestration: Lead and subagents

Who does what. How code is written lives in `~/.codex/AGENTS.md` (shared with Codex); each subagent's own contract lives in its file under `agents/`.

## Roles and when to delegate

The **Lead** (main thread) owns the task end to end: it plans, implements what it can hold in context, delegates what benefits from a separate context, writes the briefs, verifies what comes back, runs the repo gate and commits.

Delegate for a reason a fresh context serves, never by size alone:

- **Explore** (Haiku): searches whose raw output is noisy (broad greps, many files skimmed for one answer) or that can run in parallel. Read directly when you already know the target.
- **Implementer** (Sonnet): work that is long, mechanical or parallel (several independent slices, a large rename, a migration), or that would bury the Lead's context in tool output. It receives a ready brief and does not explore. For work that needs judgement rather than a closed spec, invoke it with `model: opus`.
- **Lead implements directly** when the change benefits from what it already holds: the design discussion, the user's preferences, the investigation it just ran.

Parallel Implementers that touch the same repo run with `isolation: worktree`.

## Implementer brief

Size: one brief delivers one commit, or two when one is structural and the other behavioural. A spec with more commits becomes a sequence of briefs, and the Lead reviews each result before sending the next. A brief holding two results that can be tested separately is split before it is sent: a long brief hides progress from the user and turns a Lead mistake into lost work.

Every brief has three sections:

- **Goal**: what to achieve, in one or two sentences.
- **Context**: files, code paths, ADRs/specs it needs; nothing it would have to go hunting for.
- **Verification**: the checks that define done, as runnable commands or observable behaviours that run in seconds: the specific tests, typecheck of the touched code, the new behaviour, existing tests that must keep passing, relevant edge and failure cases. Include what must *not* happen (no migration, no new dependency, don't touch X) when there is an easy wrong way out. The repo gate is never in the brief (see Verification flow).

Add when applicable:

- **Bugs and regressions**: the Lead first builds a reproduction that goes red on the bug, then uses it as Verification.
- **Clear test seam**: tell the Implementer to follow `tdd` and name the seams.

## Plan and review

For multi-file, architectural or ambiguous-scope changes:

- **Before implementing**: native plan mode (session model, not a subagent). An approved spec that already names the files, interfaces and Verification is the plan: skip plan mode and the exploration, and go straight to the first brief.
- **After implementing** (the Lead's own changes included): review by risk, meaning how hard it is to undo and how much breaks. Auth, data, money, migrations, concurrency or a public contract: the Lead invokes `diff-review` (it spawns its own Standards and Spec sub-agents), plus the built-in `/code-review` when correctness is the main risk. Everything else rests on the gate and the evidence below.

## Verification flow

Generator and verifier are separate: the Implementer proves its slice with focused checks, the Lead gives the final word with the gate.

1. **Implementer**: runs only the brief's Verification while it iterates.
2. **Lead, after each Implementer run**: checks each Verification item passed and that any changed or weakened check is justified.
3. **Lead, once, after the last Implementer run and before the commit**: runs the repo gate (the command the repo's instruction file names; if it names none, flag it to the user instead of inventing one). A gate failure counts as a failing Verification item.
4. **Lead, when the change is visible in a running app**: exercises it with the repo's verify skill (or `/verify`) and reports the evidence. Tests passing does not replace seeing it work.

A failing Verification item or a review **defect** starts a correction round: a correction brief (same three sections, scoped to those items) to the Implementer, or a direct fix by the Lead when it holds the needed context. Review **judgements**, restructurings beyond the diff and pre-existing issues go to the final report.

Cap: 2 correction rounds. Still red after the second: stop and report what fails, what each round tried, and the diagnosis.

## Lessons

When the user corrects how the work was done, or a review finding names a class of mistake (not a one-off slip), end the task by proposing one prevention, at the highest rung that works:

1. **Design**: the mistake becomes impossible.
2. **Type or lint**, with an error message that names what to use instead.
3. **Test or script** in the repo gate.
4. **Text**, only for judgement no tool can make: one line in the repo's `AGENTS.md`; `~/.codex/AGENTS.md` for a preference across all projects; this file for Claude orchestration.

A fact or context rather than a rule goes to the repo's docs, or a Vault note (`~/Vault`) when it isn't about one repo. Not auto-memory: other agents and machines don't read it.

Apply a rule only after the user approves it.
