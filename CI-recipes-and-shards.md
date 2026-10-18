# CI recipes and GUT isolation

The installed `godot-toolchain` action sets up the engine, gdlint and shellcheck and imports the project. Run `make verify` after setup. The tested runner baseline is Godot 4.7.2 and GUT 9.6.1; older combinations are unverified. Keep the GUT addon available and publish `GDK_GATE_REPORT_DIR/*.xml` as JUnit artifacts if CI displays test results.

```yaml
- uses: ./.github/actions/godot-toolchain
  with: { godot-patch: "<n>" }
- run: make verify
```

`make parse` runs sandboxed import, then a retained compile sweep and main-scene boot. A Godot 4.7.2 probe showed `--import` alone missed an unloaded script syntax error. The parse runner also checks engine errors and invalid UID output. Its `GDK_PARSE_TIMEOUT` bounds import (default 300 seconds); it does not establish every runtime path.

## Integration test options

`make unit` uses `.gutconfig.json`, and `make integration` uses `.gutconfig.integration.json`. Both configs are installed examples that a project can edit. `ARGS` passes GUT options to a single-process run:

```sh
make integration ARGS="-gtest=res://tests/integration/test_boot.gd"
make integration GDK_INTEGRATION_PER_FILE=1 GDK_JOBS=2
```

Per-file mode runs each integration test script in a separate sandboxed engine process; `GDK_JOBS` bounds concurrent workers. `ARGS` is refused in that mode. The runner checks JUnit results against the discovered scripts and writes XML under `GDK_GATE_REPORT_DIR` (normally `.gate-reports/`). Do not pass competing config or JUnit flags through `ARGS`.

The 3.x `integration-all`, `integration-diff`, `integration-list`, `GDK_SHARD`, scenario headers, warm workers and diff-selected scenario coverage are removed. `GDK_SHARD` now fails with an upgrade hint. Replace old shard jobs with GUT file selection through `ARGS` or per-file mode. A CI matrix can partition explicit test files, but every job must keep a sound test census.

The engine runner library holds an admission lease for sandboxed boots. `GDK_ENGINE_GATE_SLOTS` and `GDK_ENGINE_GATE_WEIGHT` remain available for hosts running several checkouts. The parse import takes the full lease while it mutates cache state. Keep project jobs in the same admission domain unless they intentionally use isolated fixtures.

See [[Runners and install-runners]], [[Migrating from 3.x to 4.0]] and [[Troubleshooting]].
