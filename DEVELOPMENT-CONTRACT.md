# Development contract — proposed R1 pilot

**DRAFT — owner approval pending.** Repository initialization is authorized separately; no implementation or release authorization follows from this draft.

Proposed complete adoption of [CORE](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/CORE.md) and [R1](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/profiles/R1.md) at revision `4f535a2c093c10760d54a7a4f15e2e66a47bb555`. This is a candidate, not ratification or certification.

| Field | Proposed agreement |
| --- | --- |
| Objective | One offline overview of multiple local Git working trees |
| Users and environment | Individual SASD developer; bounded trusted trees on Debian 12, Python >=3.11, Git >=2.39; non-privileged |
| Delivery | Source, runnable module, help/version, concise usage and repeatable automated tests; no installation or release |
| Scope | SRI-F01–F06 and SRI-Q01–Q04 in REQUIREMENTS.md |
| Exclusions | Fetch/pull/push, Git mutation, bare repositories, recursive submodule inspection as part of parent status, arbitrary hostile repositories, policy audit, GUI/TUI, monitoring, size/history statistics, concurrent scans, other platforms |
| Risks and controls | Stale refs, incomplete discovery, unsafe paths/configuration, Git child processes, credential disclosure; see SECURITY.md and docs/GIT-SEMANTICS.md |
| Acceptance | Required automated checks pass; help/version/docs agree; final diff reviewed; actual source, environment and evidence retained |
| Authorized actions after adoption | Local development and synthetic fixture tests, scoped local commits if authorized; no live-tree scan, install, push, tag or release without separate applicable approval |
| Estimate | 1–4 hours for implementation and verification; not a guarantee or limit |
| Review boundary | One implementation assignment; stop at acceptance, material blocker, threatened four-hour estimate, or assignment end if elapsed time is not reliably measurable. Continuation requires owner approval |
| Optional allowance | None |
| Decision authority | Repository owner; routine reversible in-scope decisions delegated after approval |

R1 is suitable because the tool is reusable and bounded, has no persistent database or third-party Python packages, and can be verified against isolated Git fixtures. Failure could mislead a developer, so unknown/incomplete results must be explicit. Git is a justified external dependency for repository semantics. No untrusted repositories, elevated privileges or public operational deployment; reassess scope, risk and profile for these or materially greater maintenance commitments. R0 is less suitable for this reusable tested tool; R2 is deferred by the candidate.

Review: 2026-12-04; scope retained, Git semantics and completion clarified in linked documents. See [Assignment 1](ASSIGNMENT-01.md). Preparation is not implementation authority.

Approval reference: **pending**. Record explicit approval and material changes here or link the approving record. Apply Scope Guard and Requirement Brake to both features and process. Required failures or missing checks block DONE.
