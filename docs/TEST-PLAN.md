# Verification plan — proposed

Use temporary synthetic repositories, local commits/refs and isolated Git configuration. No remote network, valuable data or production paths. Use unittest and actual Git for integration checks, with focused parser tests for hard-to-reproduce conditions.

| Check | Expected evidence |
| --- | --- |
| Discovery (F01) | Multiple roots, nested and hidden repos, duplicate roots, linked worktree, symlink loop/skipped discovered link, no traversal of metadata; conventional bare repository skipped; discovered symlink .git marker rejected; empty root succeeds |
| HEAD (F02) | Normal commit, detached HEAD, branch literally named (detached) and unborn branch distinguished |
| Status (F03) | Clean, staged, unstaged, both, untracked, ignored and real merge conflict; correct counts including unusual filename delimiters |
| Upstream (F04) | Synthetic local refs cover equal/ahead/behind/diverged/no upstream/gone, detached/unborn and shallow unknown; shallow expected limitation versus query failure distinguished |
| Interface (F05) | Help/version, invalid invocation, deterministic text/JSON, control-character escaping, null semantics and exit policy |
| Partial failure (F06) | Invalid root and malformed candidate alongside valid repo; subprocess failure/timeout, unexpected parser record and missing Git produce incomplete state, not clean |
| Safeguards (Q01–Q02) | Paths treated as arguments, inherited Git overrides neutralized, no network/optional index writes in supported fixtures; check before/after refs, index bytes/metadata and worktree contents; exercise transport denial and pre-object-read partial/promisor rejection; test configured promisor and pack marker (including alternate store or explicit rejection) |
| Handoff (Q03–Q04) | Repeatable test command, documentation/help/version agreement, actual source and Git/Python/OS versions, final diff review |

Tests may combine cases. Add checks if material risks or behavior are uncovered; no arbitrary coverage quota. If a necessary safeguard cannot be verified, narrow intended use with approval or report BLOCKED/INCOMPLETE.

Planned: `python3 -m unittest discover -s tests -v`. Not yet run; no source exists.
