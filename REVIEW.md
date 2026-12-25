# Review instructions

Failure in this repo means a user loses a file: `apply`, `add --adopt`, `unlink` or `delete` removes or overwrites something that is not recoverable from the backup. That is always Important.

- A claim about behavior needs a file and a line as evidence.
- If a bug is part of a pattern, say so, so every case gets fixed.
- When `internal/linker` changes, check what happens to an existing `dst` that is a regular file, a directory, a symlink to somewhere else, and an existing backup.
- When path handling changes, check `~/`, `$HOME`, relative paths, a trailing `/`, and a `dst` that is the home directory or one of its parents.
- File names and config values are untrusted: anything printed to the terminal goes through the escaping in `internal/diff`.
- Tests touch the filesystem only through `internal/testenv` or `t.TempDir()`. A test that could reach the real home directory is Important.
- Skip `go.sum`, files with the header `Managed by github-utils templates`, and anything CI already checks.
- Style and naming are a Nit. Report five of those at most.
