---
name: bitwarden
description: 'How to read and store secrets in the user''s Bitwarden vault via the `bw` CLI: session handling, unlock flow, resolving item ids, piping passwords safely (stdin only, never printed), and saving files or text (recovery codes, tokens) as items. Use whenever a task needs a credential from Bitwarden or must put one into it. Triggers: "pega no Bitwarden", "salva/guarda no Bitwarden", "senha/credencial/token no Bitwarden", "bw unlock", "vault travado/locked".'
---

# bitwarden

The one place for **how to move secrets in and out of Bitwarden**. Which item a
task needs is the consumer's job (e.g. the `remote-gpu-access` skill maps GPU
machines to their items); this skill covers only the mechanics.

> A secret only ever travels through **stdin** or a **file path** into the program
> that consumes it: never in argv, `echo`, a log, or tool output. The session token
> is a secret too. If you can see it, you leaked it.

## Session

The session token is cached in `~/.bw-session`. Call `bw` through this function,
which hands the token over by environment (argv is visible in `ps` and in error
messages):

```sh
bwc(){ BW_SESSION="$(cat ~/.bw-session)" bw --nointeraction "$@"; }
bwc status | python3 -c "import sys,json;print(json.load(sys.stdin)['status'])"   # expect unlocked
```

Define `bwc` at the top of every Bash call (shell state does not persist). Keep the
command in a function, never in a string variable: zsh does not word-split
`$BW`, so the whole string, token included, runs as one "command not found".

**`--nointeraction` is mandatory.** Without it a locked vault prompts for the
master password and crashes in a non-tty shell (`ERR_USE_AFTER_CLOSE`).

If status is `locked` or the session is invalid, the user unlocks it
interactively: ask them to run `! bw unlock` and drop the returned session into
`~/.bw-session`. Never request or handle the master password yourself. Until
they do, you are blocked on any Bitwarden-backed secret: say so and continue
with what doesn't need it.

If a token does leak, tell the user and have them run `! bw lock` then
`! bw unlock` to invalidate it.

## Resolving an item id

Search by name and print id/name only:

```sh
bwc list items --search "example" \
  | python3 -c "import sys,json;[print(i['id'], i['name']) for i in json.load(sys.stdin)]"
bwc list folders | python3 -c "import sys,json;[print(i['id'], i['name']) for i in json.load(sys.stdin)]"
```

Prefer the item **id** (stable) over the name in scripts and notes.

## Reading a secret

Fetch by id and pipe it straight into the consumer:

```sh
bwc get password "$ID" | <program that reads stdin>
```

When the consumer needs a trailing newline (e.g. `sudo -S`), append it inside the
pipe, never via `printf "$(...)"` (that puts the secret in printf's argv):

```sh
{ bwc get password "$ID"; echo; } | <consumer>
```

For other fields, `bwc get item "$ID"` returns JSON: extract the one field with
`python3` and pipe it onward.

If the secret must land in a shell variable (e.g. a curl header):
`TOK="$(bwc get password "$ID")"`, use `"$TOK"` once, then `unset TOK`. Never
pass it on a remote command line.

## Storing a secret

1. **Search first** (see above) so you update an existing item instead of
   creating a duplicate.
2. **Build the JSON in `python3 -I`, reading the secret from its file path**, then
   `encode` and `create`. Secure note = `type: 2`, `secureNote: {type: 0}`:
   ```sh
   python3 -I -c "
   import json,sys
   print(json.dumps({'type':2,'name':sys.argv[2],'notes':open(sys.argv[1]).read(),
     'secureNote':{'type':0},'folderId':sys.argv[3] or None,'fields':[],'reprompt':0}))
   " "$FILE" "$NAME" "$FOLDER_ID" | bwc encode | bwc create item \
     | python3 -c "import sys,json;i=json.load(sys.stdin);print(i['id'],i['name'])"
   ```
   New folder: `echo '{"name":"X"}' | bwc encode | bwc create folder`.
   Edit = `bwc get item "$ID"`, change fields in python, `encode`, `bwc edit item "$ID"`
   (a full replace, so start from the fetched object).
3. **Verify** by fetching the item and comparing to the source inside python,
   printing only `True`/`False`. Normalize line endings and surrounding
   whitespace (Bitwarden turns `\r\n` into `\n` and trims).
4. **Delete the plaintext source only after verification passed**, and tell the
   user it was removed with `rm` (no Trash).

## Troubleshooting

- **`bw` returns nothing / "locked"**: session expired, user re-unlocks.
- **readline crash (`ERR_USE_AFTER_CLOSE`)**: `bw` ran without
  `--nointeraction` against a locked vault.
- **Stale data after edits in the app**: `bwc sync` refreshes the local cache.
