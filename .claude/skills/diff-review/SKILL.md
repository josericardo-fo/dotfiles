---
name: diff-review
description: Review a change on two axes in parallel fresh-context subagents, Standards (repo conventions plus a smell baseline) and Spec (does it do what was asked). Use after implementing a change that alters behaviour, a contract, or something costly to get wrong, or when the user asks to review a branch, PR, or work in progress.
---

# Diff review

Two reviewers, each in a fresh context, so one axis never masks the other: code can follow every convention and build the wrong thing, or build the right thing against the repo's conventions.

## 1. Pin the diff

The base is what the user named (commit, branch, tag); otherwise the merge-base with the default branch. Review committed and uncommitted work together: `git diff $(git merge-base <base> HEAD)`, plus untracked files from `git status --porcelain`. Done when the base resolves and the diff is non-empty; a bad ref or an empty diff stops here.

## 2. Gather the sources

- **Spec**: the brief or request that produced the change (in this conversation), issue references in the commits, a spec or plan file the user or the repo points to. When none exists, the Spec reviewer is skipped and the report says so.
- **Standards**: every file in the repo that documents how code is written (`AGENTS.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, ADRs touching the changed area), plus the baseline below.

## 3. Dispatch both reviewers in one message

Each prompt carries the diff command, the commit list, and its sources pasted or linked. Each report covers every finding, one short paragraph each, quoting its hunk.

- **Standards**: report (a) each breach of a documented standard, citing file and rule, and (b) each baseline smell found, by name. Skip whatever tooling already enforces.
- **Spec**: report (a) requirements missing or partial, (b) behaviour nobody asked for (scope creep), (c) requirements implemented wrongly. Quote the spec line for each.

## 4. Report

Two sections, `## Standards` and `## Spec`, kept separate and unranked across axes. Tag every finding:

- **defect**: wrong behaviour, a broken documented standard, or a spec miss. Defects drive correction rounds.
- **judgement**: a baseline smell or a restructuring idea. Judgements go to the final report for the user to decide.

End with one line: finding count per axis and the worst defect in each.

## Smell baseline

Labelled heuristics ("possible Feature Envy"), always **judgement**, scoped to the diff. A documented repo standard overrides any of them.

- **Mysterious Name**: name hides what it does or holds. → rename; no honest name means murky design.
- **Duplicated Code**: same logic shape in several hunks or files. → extract the shared shape.
- **Feature Envy**: a function reaches into another object's data more than its own. → move it to that data.
- **Data Clumps**: the same fields or params keep travelling together. → bundle them into one type.
- **Primitive Obsession**: a primitive standing in for a domain concept. → give the concept a small type.
- **Repeated Switches**: the same `switch`/`if` cascade on one type at several sites. → one map or polymorphism.
- **Ad-hoc Conditionals**: special-case `if`s added to make one path work. → model the case once.
- **Hidden Invariant**: an optional field, `any`, or cast covering a value that is always present or of a known type. → make the type say it.
- **Wrong Layer**: logic placed where it was convenient instead of where its data or responsibility lives. → move it to the owning layer.
- **Oversized File**: the change pushes a file past ~1000 lines. → split along a real seam.
- **Shotgun Surgery**: one logical change scattered across many files. → gather what changes together.
- **Divergent Change**: one module edited for unrelated reasons. → split by reason to change.
- **Speculative Generality**: abstractions, params or hooks the spec does not need. → inline until a real need shows.
- **Message Chains**: long `a.b().c().d()` walks the caller depends on. → hide the walk behind one method.
- **Middle Man**: a layer that mostly delegates. → call the real target.
- **Refused Bequest**: a subclass that ignores most of what it inherits. → use composition.
