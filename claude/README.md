# Claude

This directory contains the canonical Claude instructions and settings for this machine.

| Repo path | Local path |
|---|---|
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `claude/settings.json` | `~/.claude/settings.json` |

Use the root `README.md` reconciliation process as the default. The additive sync procedure below is a narrow extension for `CLAUDE.md` in the common case where the repo file only adds instructions that are missing from the user-level file. `settings.json` has its own [Settings](#settings) section with a limited reconciliation scope.

## Additive repo-to-local sync

1. Compare the repo file with the user-level file:

   ```sh
   diff -u --strip-trailing-cr claude/CLAUDE.md ~/.claude/CLAUDE.md
   ```

2. Confirm that every content difference is repo-only. Format-only differences, such as LF versus CRLF line endings or a missing final newline, do not count as content differences.

3. If the repo file is only additive, overwrite the user-level file:

   ```sh
   cp claude/CLAUDE.md ~/.claude/CLAUDE.md
   ```

4. Verify the files match after the copy:

   ```sh
   diff -u claude/CLAUDE.md ~/.claude/CLAUDE.md
   shasum -a 256 claude/CLAUDE.md ~/.claude/CLAUDE.md
   wc -l claude/CLAUDE.md ~/.claude/CLAUDE.md
   ```

## When not to overwrite

Do not use the additive sync procedure if the user-level file has local-only instructions or conflicting values. In that case, return to the root `README.md` process and resolve each difference individually.

Never use the additive sync procedure for `settings.json`.

## Settings

`claude/settings.json` is a full copy of `~/.claude/settings.json`, but only some of its keys are reconciled for now. Follow the root `README.md` reconciliation process for the keys in scope and skip every other key.

### Keys in scope

| Key | What it controls |
|---|---|
| `statusLine` | Custom status line command with powerline-style segments for Kubernetes context, current directory, git branch, remaining context window percentage, and model name. Requires `jq`, `git`, and `kubectl`, all installed by `brew/Brewfile`. |
| `editorMode` | Prompt input editing mode. `vim` enables vim-style normal and insert modes; `normal` uses standard editing keys. |

Every other key (currently `permissions`, `model`, `effortLevel`, `modelSettings`, `autoUpdatesChannel`, `tui`, and `theme`) is out of scope. The repo values for those keys are a snapshot and may be stale. Ignore differences in them and do not change them on either side during reconciliation.

To bring another key into scope, add it to the table above and to the `jq` filter in the compare command below. Once every key is in scope, remove this limitation and reconcile the whole file with the root process.

### Compare

Compare only the keys in scope:

```sh
diff -u <(jq -S '{statusLine, editorMode}' claude/settings.json) \
        <(jq -S '{statusLine, editorMode}' ~/.claude/settings.json)
```

No output means the in-scope keys match.

### Apply decisions

Resolve each difference with the root `README.md` options (A, B, C, or D), then edit only that key in the target file.

Do not `cp` either file over the other while the scope is limited. A whole-file copy would also change out-of-scope keys.

### Verify

Run the compare command again and confirm it prints nothing. Then confirm both files are still valid JSON:

```sh
jq empty claude/settings.json ~/.claude/settings.json
```
