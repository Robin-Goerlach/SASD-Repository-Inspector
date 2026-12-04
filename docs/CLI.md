# CLI contract — draft

```text
python3 -m sri scan ROOT [ROOT ...] [--format text|json]
python3 -m sri --help
python3 -m sri --version
```

Text is default. Explicit roots must be directories; invalid or inaccessible roots become scan errors (other roots still processed). Missing roots/invalid options are usage errors. Relative roots resolve from caller's current directory. Explicit symlink roots are resolved as user-selected roots; discovered directory symlinks are skipped. Empty successful discovery is valid. Output sorted by canonical worktree path (filesystem byte order); errors sorted by path and stage. Text includes per-repository state and overall counts. Use visible escaping for control and format characters (including Unicode bidi controls) and undecodable bytes in all displayed names, paths and diagnostics; avoid terminal escape injection.

JSON stdout is one object followed by newline, with `schema_version: 1`, `complete: boolean`, `repositories: array`, `errors: array`. Repository fields: path, branch (string/null), head_state (branch/detached/unborn/unknown), head_commit (string/null), worktree_state (clean/dirty/unknown), staged, unstaged, untracked, conflicts (integer/null), upstream (string/null), upstream_state (synchronized/ahead/behind/diverged/no_upstream/gone/not_applicable/unknown), ahead, behind (integer/null). Errors: path, stage, code (stable within the increment); no raw stderr or secrets. Encode non-decodable filesystem bytes using Python filesystem surrogate escapes serialized with ASCII JSON escaping; document this representation and its interoperability limitation. Null means unavailable or not applicable, not zero. Upstream counts are local observations only. Failed validated worktrees may retain partial fields; failed candidates appear as errors. complete is true exactly when no scan errors occurred. Expected states such as detached/unborn HEAD, no upstream, gone or explicitly detected shallow history do not themselves make the scan incomplete; unknown caused by query/parser failure does. A rejected partial clone or unresolved upstream mapping is an explicit scan error. No JSON output is required for invalid CLI syntax.

| Exit | Meaning |
| --- | --- |
| 0 | Scan complete (dirty/diverged repositories are observations, not execution errors); help/version success |
| 1 | Incomplete or failed scan, including invalid/inaccessible root, Git failure/timeout |
| 2 | CLI usage error |

Diagnostics to stderr, structured data to stdout; no debug chatter in JSON. Missing Git must produce a clear diagnostic and incomplete result. No severity policy or filtering in v0.1.0.
