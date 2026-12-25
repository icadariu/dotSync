---
name: verify
description: Check a dotsync change by running the built binary in a throwaway HOME. Use before committing a change to what the CLI does or prints; not for docs-only or test-only changes.
---

# Verify a dotsync change

`make test` drives the cobra commands in-process. This runs the real binary the way a user does.

dotsync replaces files in the home directory, so every command below runs with `HOME` and `DOTSYNC_CONFIG` inside a temp dir. Set both before the first `dotsync` call: with either one missing, the run can touch the real `~/.dotsync.yaml`.

## 1. Baseline flow

```bash
make build
bin=$PWD/dotsync; box=$(mktemp -d); export HOME=$box DOTSYNC_CONFIG=$box/.dotsync.yaml NO_COLOR=1
mkdir "$box/dot"; echo new >"$box/dot/vimrc"; echo old >"$box/.vimrc"; echo t >"$box/dot/tmux"; cd "$box"

"$bin" add dot/vimrc ~/.vimrc          # warns: already exists, apply will back it up
"$bin" add dot/tmux ~/.tmux.conf
"$bin" plan --no-pager                 # [1] ~ replace with a diff, [2] + create
"$bin" apply --force                   # 2 linked, 0 unchanged
readlink ~/.vimrc; cat ~/.vimrc.bk     # -> dot/vimrc; the backup still says "old"
"$bin" plan --no-pager                 # no changes
"$bin" unlink --force --restore        # both links gone, .vimrc is a regular file again
cat ~/.vimrc                           # old
```

The one result that must never change by accident: the user's original file survives, either in place or as the `.bk` backup.

## 2. The part you changed

Run the changed command or flag in the same sandbox, then try to break it. Pick what fits the change:

- `dst` is a directory, a dangling symlink, a symlink to somewhere else, or not writable.
- Paths with spaces, a trailing `/`, `~/`, relative paths, a file name containing an escape sequence.
- A missing `src` (exits 1), an unknown key in the config, no config file.
- The same command twice in a row, and with no terminal on stdin (`</dev/null`).

## 3. Report

Show the commands you ran and their real output, including what you tried in order to break it. If the build or a command failed, give the error.
