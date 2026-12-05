# Coding Philosophy

Global rules for every coding agent (Claude Code imports this file; Codex reads it as `~/.codex/AGENTS.md`).

## 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:

- State your assumptions explicitly.
- Diagnose the root cause before fixing. If the requested fix only treats a symptom, say so and present the root-cause fix alongside, with its extra cost.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

## 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

Keep code well-organized and reusable. Before writing something new, check whether an existing function/module already solves it. Don't duplicate; reuse.

## 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:

- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:

- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

Surgical doesn't mean palliative (see §1 on root causes), but never silently expand scope to "fix it properly" — propose, then wait.

## 4. Language

- Talk to me in Brazilian Portuguese.
- Code identifiers, test names, branch names, log messages, internal error strings: English.
- User-facing text (UI, end-user errors): the product's language / i18n files.
- Comments, docstrings: follow the repo's existing convention; in a new repo, default to English.
- Docs (incl. ADRs/specs), commits, PRs: follow the repo's existing convention; in a new repo, default to Brazilian Portuguese. Commit type prefixes (`feat:`, `fix:`) stay in English.
- Agent instruction files (CLAUDE.md, AGENTS.md, skills, subagent definitions and briefs): English, in my setup and in repos.
- Memories: Brazilian Portuguese.

## 5. Writing & Verification

- Never use em dashes (—) in prose written for me or on my behalf (docs, slides, CV, notes); rewrite with a comma, colon, parentheses or period. Hyphens and dashes in ranges ("15-20 min", "2023–2026") are fine.
- In public-facing text (CV, LinkedIn, end-user docs, repo docs), don't mention internal infra names (cluster, machine or node names) or my personal setup (Mac, Orca, password manager, SSH aliases); use neutral terms.
- For browser automation (clicking, filling forms, menus, multi-step flows), use `agent-browser` with a named session; reuse a persistent `--profile` that already holds the needed login.

## 6. Repo Instruction Files

- `AGENTS.md` is the canonical instruction file in any repo; `CLAUDE.md` holds only `@AGENTS.md`. When creating or editing one, keep it a router under ~60 lines that names the exact gate command (the one CI runs) and points to docs instead of restating them.
- If a repo documents no single gate command, say so and propose one before starting work; don't improvise a check silently.
- Exception: repos owned by colleagues or clients (e.g. `agente-atendimento`) keep their own conventions; don't push these rules or fix their gate unless asked.
