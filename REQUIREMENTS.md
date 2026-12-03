# Initial requirements — proposed v0.1.0

| ID | Observable requirement |
| --- | --- |
| SRI-F01 | Discover normal and linked Git working trees under one or more explicit directory roots, include hidden directories, deduplicate identical canonical worktree paths, do not descend into .git metadata or discovered directory symlinks. Continue into other nested directories. |
| SRI-F02 | Identify each validated worktree, branch/detached/unborn HEAD and last commit hash when present. |
| SRI-F03 | Report staged, unstaged, untracked and conflict counts according to docs/GIT-SEMANTICS.md; classify clean/dirty only from successfully collected data. |
| SRI-F04 | Report configured upstream relation (synchronized, ahead, behind, diverged, no upstream, gone, or not applicable/unknown), with numeric counts only when available; never imply live remote freshness. |
| SRI-F05 | Provide scan, help and version; text and JSON output as specified in docs/CLI.md, deterministic path order, explicit errors and meaningful exit codes. |
| SRI-F06 | Preserve usable results when individual directory or Git queries fail; report incomplete scans, including failed candidates and root failures, without conflating unknown with clean. |
| SRI-Q01 | Offline and read-only in intent for trusted trees; no deliberate writes, network, shell interpolation, elevated privileges or Git security bypasses. Apply safeguards in SECURITY.md. |
| SRI-Q02 | Validate inputs; bound child process duration; escape terminal control characters and avoid disclosing remote credentials or raw sensitive diagnostics. |
| SRI-Q03 | Provide repeatable automated tests covering agreed behavior, boundaries, failures and material safeguards per docs/TEST-PLAN.md. |
| SRI-Q04 | Maintain concise usage, dependency constraints, version and limitations; review final diff and identify tested source/environment and actual results. |

All rows are proposed until the contract is adopted. See CLI and Git semantics for precise definitions. No requirement implies a later roadmap feature or public stable JSON API.
