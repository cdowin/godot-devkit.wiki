# Runners and install-runners

`install-gates` writes `Makefile.gates` and its helper. `install-runners` writes `Makefile.tiers`, sandboxed shell runners, the engine-boot hook, GUT configs and test templates. These become project files. `--diff` previews changes; `--force` replaces each whole file, including a project-edited header. Review and carry local settings forward first. The installer prints agent context and hook settings; it does not edit `CLAUDE.md`, `AGENTS.md` or `.claude/settings.json`.

The Python CLI parses text without booting Godot. Installed engine runners sandbox `user://`, bound processes and record verdicts under `.gate-reports/`. Use `make help` for the target list. The tested baseline is Godot 4.7.2 and GUT 9.6.1; older versions are unverified.

| Target | 4.0 behavior |
|---|---|
| `make check` | Shellcheck plus `GDK_CHECKS`; name `godot-check` there for the configured Python check roster |
| `make parse` | Sandbox import, compile sweep of scripts and main-scene boot; `GDK_PARSE_TIMEOUT` bounds import (default 300 seconds) |
| `make lint` | gdlint over tracked source directories |
| `make spot ARGS="<GUT options>"` | Lint and compile changed scripts, then run GUT unit tests |
| `make unit ARGS="<GUT options>"` | GUT using `.gutconfig.json` by default |
| `make integration ARGS="<GUT options>"` | GUT using `.gutconfig.integration.json` by default |
| `make capture NAME=eyes` | Headed GUT `tests/capture/test_eyes.gd`, saving `.capture-reports/eyes.png`; local display required |
| `make ui-fit` | Boots each `[ui_fit]` scene headless with pseudolocalization at the smallest and largest window (and after `large_text_hook`); prints one line per cause, `  spills  <scene> : <node> — <why>` and `  cut  …`, where `<scene>` is the scene that saved the node, so a repeated sub-scene is one line ending `(x<n>, e.g. <booted scene> : <path>)` (the log keeps one `UI_FIT_AT` line per instance). Under a plain Control parent, `spills` counts only an axis the child grew past its anchors and offsets (authored overhang passes); `clip_text` is not an overflow policy (use `text_overrun_behavior`, `OVERRUN_TRIM_CHAR` for a hard cut). No `.godot/global_script_class_cache.cfg` exits 2 with a `make import` hint (4.8.0); draws each failing scene to `.ui-fit-reports/` through render.sh (display needed; `GDK_UI_FIT_CAPTURE=0` skips); 0 scenes fails |
| `make import` | Rebuild `.godot` import cache in sandbox |
| `make verify` | Configured checks plus `parse`, `lint`, `unit`, `integration` |

`make parse` runs native `--headless --import`, then the retained `compile_sweep.gd` and a main-scene boot. Import alone missed an unloaded script syntax error in a Godot 4.7.2 probe. The parse runner fails on engine errors and invalid UID output. It does not prove every gameplay path. The old `make warnings` and `make import-cache` targets are retired; `check warnings` reads `project.godot`, and `make import` replaces the cache target.

## GUT configs, census and isolation

The installer writes `.gutconfig.json` for unit tests and `.gutconfig.integration.json` for integration tests. `GDK_GUT_CONFIG` and `GDK_GUT_INTEGRATION_CONFIG` can select others. Both installed configs set `junit_xml_timestamp` to false. The runner calls `gut_cmdln.gd` (default `res://addons/gut/gut_cmdln.gd`) with `-gconfig`, enforced exit/error behavior and a JUnit path under `GDK_GATE_REPORT_DIR` (normally `.gate-reports/`). It checks JUnit results against discovered tests, including a test actually running. An empty config value disables the config file. `ARGS` passes other GUT options in single-process mode; the runner rejects competing config, JUnit and exit flags.

`GDK_INTEGRATION_PER_FILE=1` runs every integration `test_*.gd` file in its own sandboxed process. `GDK_JOBS` bounds concurrency (default 2). Do not pass `ARGS` in per-file mode. The 3.x scenario protocol, `make scenario`, `make smoke`, `integration-all`, `integration-diff`, `integration-list`, `SYS` slicing and `GDK_SHARD` are removed. `GDK_SHARD` fails explicitly. Use GUT `-gtest=res://...` through `ARGS` to select a file in single-process mode, or the per-file mode for isolation.

The installer also writes `integration_test_template.gd` and `measure_test_template.gd`. Copy them to project `test_*.gd` files and supply a valid target scene before they can prove behavior or performance. The measure template reads `Performance` monitors and compares them with project budgets.

The CI toolchain action provisions the configured engine, gdlint and shellcheck. Keep the GUT addon available in CI. An old `uid-guard.yml` stays until the project removes it; `check uid` is now opt-in, so explicitly retain that policy before deleting a dedicated guard.

See [[Migrating from 3.x to 4.0]], [[Configuration reference]], [[CI recipes and shards]] and [[Gate framework]].
