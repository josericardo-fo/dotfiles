---
name: diff-review
description: Review a change on two axes in parallel fresh-context subagents, Standards (repo conventions) and Spec (does it do what was asked). Use after a change to auth, data, money, migrations, concurrency or a public contract, or when the user asks to review a branch, PR, or work in progress.
---

# Diff review

Two reviewers, each in a fresh context, so one axis never masks the other: code can follow every convention and build the wrong thing, or build the right thing against the repo's conventions.

## 1. Pin the diff

The base is what the user named (commit, branch, tag); otherwise the merge-base with the default branch. Review committed and uncommitted work together: `git diff $(git merge-base <base> HEAD)`, plus untracked files from `git status --porcelain`. Done when the base resolves and the diff is non-empty; a bad ref or an empty diff stops here.

## 2. Gather the sources

- **Spec**: the brief or request that produced the change (in this conversation), issue references in the commits, a spec or plan file the user or the repo points to. When none exists, the Spec reviewer is skipped and the report says so.
- **Standards**: every file in the repo that documents how code is written (`AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, ADRs touching the changed area).
- **Evidence**: what already ran on this change: gate result, test that went red then green, screenshots from the repo's verify skill. Missing evidence for a behaviour the spec asks for is itself a Spec finding.

## 3. Dispatch both reviewers in one message

Each prompt carries the diff command, the commit list, and its sources pasted or linked. Each report covers every finding, one short paragraph each, quoting its hunk.

- **Standards**: report each breach of a documented standard, citing file and rule, and any design problem that will make the next change harder (logic in the wrong layer, duplicated knowledge, an abstraction the spec does not need). Skip style and whatever tooling already enforces.
- **Spec**: report (a) requirements missing or partial, (b) behaviour nobody asked for (scope creep), (c) requirements implemented wrongly. Quote the spec line for each, and check the evidence shows what it claims.

## 4. Report

Two sections, `## Standards` and `## Spec`, kept separate and unranked across axes. Tag every finding:

- **defect**: wrong behaviour, a broken documented standard, or a spec miss. Defects drive correction rounds. Each one names the **check that would have caught it** (type, lint, test), or says why none could; the fix includes that check when it is cheap.
- **judgement**: a restructuring idea. Judgements go to the final report for the user to decide.

End with one line: finding count per axis and the worst defect in each.
