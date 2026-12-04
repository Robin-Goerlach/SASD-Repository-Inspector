# Assignment 1 — Deliver the bounded v0.1.0 R1 pilot

**PREPARED — owner activation required.** This file alone does not authorize implementation. No public release or deployment is included.

## Activation (owner)

Supply the following statement to Codex in the local checkout:

> I adopt the complete RDS CORE and R1 at revision 4f535a2c093c10760d54a7a4f15e2e66a47bb555 for SASD Repository Inspector, approve DEVELOPMENT-CONTRACT.md as committed with ASSIGNMENT-01.md, and authorize Assignment 1: local implementation, synthetic automated tests and a scoped local commit on a new branch. No push, release, installation or live scans. Observe the agreed review boundary and stop after this assignment.

## Instructions to Codex

You are implementing the first useful version of SASD Repository Inspector, not the long-term product. Read AGENTS.md, DEVELOPMENT-CONTRACT.md, REQUIREMENTS.md, ARCHITECTURE.md, SECURITY.md, docs/CLI.md, docs/GIT-SEMANTICS.md, docs/TEST-PLAN.md, PROJECT-STATUS.md and LAST-SESSION.md. Read the entire pinned [CORE](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/CORE.md) and [R1](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/profiles/R1.md). If either is unavailable, stop and report BLOCKED. Treat them as candidate rules adopted for this pilot only.

1. **Establish baseline.** Verify explicit activation, repository identity, HEAD, branch, git status and relevant changes. Do not overwrite or stash user work. If safe isolation is not possible, stop. Record owner approval and starting revision in the contract or existing evidence record. Create a scoped local branch such as `r1/assignment-01` if available; do not overwrite an existing branch. Record OS, Python and Git versions; verify the Debian 12 reference environment or report missing reference verification (do not silently redefine support). No package installation or dependency acquisition without authority.
2. **Implement only the contract.** Create the smallest maintainable Python package with `python3 -m sri scan ROOT [ROOT ...] [--format text|json]`, help and version 0.1.0. Use the standard library, Git CLI, explicit argv and controlled environment. Cover SRI-F01–F06 and SRI-Q01–Q04, including linked worktrees, local upstream states, unknown/incomplete results, safe output, and offline/read-only safeguards for trusted trees. Avoid speculative interfaces. Do not run against real development repositories; synthetic fixtures only.
3. **Verify.** Implement unittest coverage of all applicable rows in docs/TEST-PLAN.md, with real Git integration fixtures and focused parser/process tests. Use `python3 -m unittest discover -s tests -v`; run help/version and synthetic text/JSON smoke checks. Verify actual exit codes, no unintended repository writes and rejection of unsupported partial clones. Record failures and rechecks, not just final successes. No manual-only substitute for required automation. Do not reduce acceptance to fit the budget.
4. **Review and hand off.** Review final changes and reconcile README, README.de, CHANGELOG, PROJECT-STATUS, LAST-SESSION and docs/PILOT-EVIDENCE as needed, retaining actual versions, commands/results, limitations and source identity. Commit locally on the scoped branch only if safe and authorized. Identify the tested source tree/configuration and commit, and explain equivalence if evidence-only changes follow verification. Check final status/diff. Do not push.
5. **Stop.** DONE only when the adopted requirements and acceptance checks are met for the intended environment. Otherwise BLOCKED, INCOMPLETE or STOPPED as appropriate. Stop at acceptance, material blocker, threatened four-hour estimate, or assignment end if time cannot reliably be measured. No optional allowance; no automatic continuation. If a necessary safeguard or required check cannot be established, report rather than waive it. Propose next decisions without implementing them.

## Exclusions

No fetch/pull/push by the tool, bare-repository support, hostile-tree containment, stats, stash or tag analysis, RDS auditor, TUI, monitoring, package publishing, parallel execution, broad platform support or release qualification. No mandatory CI, coverage quota or additional process files merely for R1. Git status is local observation, not remote verification.

## Completion report

- Outcome: DONE / BLOCKED / INCOMPLETE / STOPPED
- Starting and delivered revision, branch, tested source/configuration/environment
- Implemented scope and actual commands/check results (including failure/recheck history)
- Unavailable/not-run required checks, known limitations and risks
- Reliable effort measurements if available; otherwise observable start/end boundary, no invented timing
- Scope proposals and decisions, final Git state, next owner decision (if any)

End the assignment after this report. No next assignment or public release is authorized.
