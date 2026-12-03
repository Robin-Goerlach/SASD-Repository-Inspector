# Lean architecture

Proposed Python package `sri`, executable via `python3 -m sri` from the repository root. Standard library: argparse, pathlib/os, subprocess, dataclasses as useful, json and unittest. No packaging or third-party dependency is needed for this increment.

```text
CLI / exit policy
  -> discovery (candidate paths and discovery errors)
  -> inspection (Git adapter and porcelain parser)
  -> normalized result records
  -> text / JSON renderer
```

Keep responsibilities independently testable; choose the smallest sensible module split during implementation. Git adapter uses explicit argument lists, controlled environment, timeout and byte-oriented output. Discovery has no Git mutation; parsers have no filesystem side effects. Rendering never executes paths or raw control characters. Errors are data, not silent empty records. Do not introduce a plugin system, database, parallel executor or abstract framework. See [Git semantics](docs/GIT-SEMANTICS.md) and [CLI](docs/CLI.md).

Proposed dependencies and constraints are not verified yet. Public interface stability beyond this pilot is not committed.
