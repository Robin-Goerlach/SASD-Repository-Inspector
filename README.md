# SASD Repository Inspector

Centralized status overview, analysis, and quality control of local Git repositories.

[Deutsch](README.de.md) | [Development contract](DEVELOPMENT-CONTRACT.md) | [Assignment 1](ASSIGNMENT-01.md) | [Roadmap](ROADMAP.md)

**Status:** documentation baseline; implementation pending. Version 0.1.0 is a target, not a released executable.

Inspect several local development trees in one offline, diagnostic CLI invocation. Unlike git status, the inspector discovers multiple working trees, normalizes their state and reports incomplete inspections explicitly.

## Planned first increment

- Discover working trees recursively under explicit roots, including linked worktrees.
- Report current branch or detached/unborn HEAD, last commit, staged/unstaged/untracked counts, conflicts and locally known upstream relation.
- Produce deterministic terminal and JSON output; retain partial results on recoverable failures.
- No network, repository mutations, installation or deployment.

Planned usage (not runnable yet):

```sh
python3 -m sri scan ~/Development /srv/git
python3 -m sri scan ~/Development --format json
python3 -m sri --help
python3 -m sri --version
python3 -m unittest discover -s tests -v
```

Proposed baseline: Debian 12, Python >= 3.11, Git >= 2.39, standard library only. Exact tested versions and source revision must be recorded before delivery. No elevated privileges. Use only bounded, trusted local working trees. Local remote-tracking data may be stale; no actual remote availability or push status is asserted. See [Git semantics](docs/GIT-SEMANTICS.md) and [security](SECURITY.md).

## Project documents

- [Status](PROJECT-STATUS.md), [contract](DEVELOPMENT-CONTRACT.md), [requirements](REQUIREMENTS.md), [architecture](ARCHITECTURE.md).
- [CLI](docs/CLI.md), [Git semantics](docs/GIT-SEMANTICS.md), [test plan](docs/TEST-PLAN.md).
- [Agent instructions](AGENTS.md), [contribution workflow](CONTRIBUTING.md), [pilot evidence](docs/PILOT-EVIDENCE.md), [handoff](LAST-SESSION.md), [changelog](CHANGELOG.md), [roadmap](ROADMAP.md).

Proposed R1 pilot: full [CORE](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/CORE.md) and [R1](https://github.com/Robin-Goerlach/SASD-Rapid-Development-Standard-RDS-/blob/4f535a2c093c10760d54a7a4f15e2e66a47bb555/profiles/R1.md) at the same fixed candidate revision, pending explicit adoption and implementation authority. No certification or conformance claim.

License: [MIT](LICENSE).
