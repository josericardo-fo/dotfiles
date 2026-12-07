---
name: generate-image
description: Generate or edit raster images (illustrations, photos, mockups, icons, banners, diagrams-as-pictures) by delegating to the local Codex CLI and its built-in `imagegen` skill (gpt-image, billed to the user's ChatGPT plan, no API key). Use when the user asks to create, draw, render or edit an image, or a task needs a bitmap asset that does not exist yet. Triggers: "gera uma imagem", "cria uma ilustração", "faz um banner/ícone/mockup", "edita essa imagem".
---

# Generate image via Codex

Claude has no image model; Codex does. This skill hands the job to `codex exec`, which calls its built-in `imagegen` tool and copies the result into a directory you choose. Each image turn spends Codex quota 3-5x faster than a text turn, so generate what was asked, not speculative variants.

## Steps

1. **Pick the destination.** The directory the user named, else the current project's asset folder if the image is for the project, else `~/Downloads`. Pick a descriptive kebab-case file name; if it already exists, use a versioned sibling (`hero-v2.png`). Done when you have an absolute directory and a file name that does not exist yet.

2. **Write the prompt.** Expand the user's request into a short spec: use (banner, icon, slide), subject, style, composition, aspect (landscape/portrait/square), exact text in quotes, and what to avoid. Keep the user's specifics; add detail only where the request is vague. For an edit, say what changes and what must stay unchanged.

3. **Run Codex** in the foreground with a 600000 ms Bash timeout (a single image takes about 30 s):

   ```bash
   codex exec --skip-git-repo-check --ephemeral -s workspace-write \
     -C "<dest_dir>" -o /tmp/codex-image-last.txt - <<'PROMPT'
   Use $imagegen to generate: <spec>. Copy the final PNG into the current directory as <file_name>, without overwriting existing files. Print its absolute path as the last line.
   PROMPT
   ```

   - The prompt always goes through stdin (`-` plus the quoted heredoc): `-i` takes multiple values and swallows a positional prompt placed after it.
   - Reference or edit target: add `-i <path>` (repeatable) before the `-` and state in the prompt whether each image is a style reference or the image to edit.
   - Several distinct images: one `codex exec` call, listing every asset and file name in the prompt.
   - `-C` must be the destination: the sandbox only writes inside it.

4. **Verify.** Read the output file with the Read tool and check it against the spec (subject, text spelling, aspect, avoid list). On a miss, rerun once with a single targeted correction in the prompt, then show the result either way. Done when the file exists, you have looked at it, and it matches or the remaining gap is stated.

5. **Report** the absolute path(s) and the final prompt used.

## Failure cases

- `codex: command not found` or a login error: tell the user to run `! codex login` (ChatGPT account); do not fall back to an API key.
- File missing after a successful run: the original lands in `~/.codex/generated_images/<session>/`; copy the newest PNG from there to the destination.
- Quota or rate-limit message from Codex: stop and report it; retrying spends nothing useful.
