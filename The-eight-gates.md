# Static checks

This page keeps its historical wiki URL. In 4.0, `godot-devkit check all` runs the configured roster, not a fixed set of eight gates. The stock roster is `warnings`, `props`, `defaults`, `rng`, `tres-comment` and `unit-disk`. `uid`, `tres`, `canonical`, `patterns` and `test-shape` are opt-in through `[roster] checks`; each can also run as `check <name>`.

The Python checks parse project text and never start Godot. The installed `make parse` runner uses the engine's sandboxed import pass, retained script compile sweep and main-scene boot. Import alone missed an unloaded script syntax error in a Godot 4.7.2 probe. The runner still does not prove every gameplay path.

| check | What it checks | Configuration |
|---|---|---|
| `warnings` | Named GDScript warnings have Error level (`2`) under `[debug]` in `project.godot`; the analyzer stays enabled | `[warnings] errors` (nonempty) |
| `props` | Scene property assignments against script exports and engine properties | `[props]` |
| `defaults` | `.tres` assignments equal to declared export defaults | `[defaults]` |
| `rng` | Unseeded global random draws in configured roots | `[rng]` |
| `tres-comment` | Comments in text resources that Godot drops on save | `[tres_comment]` |
| `unit-disk` | Unit tests that touch real `user://` paths or project-defined disk calls | `[unit_disk]` |
| `uid` (opt-in) | Script reference and sidecar UID drift | `[uid]` |
| `tres` (opt-in) | Path-only resource references | `[tres]` |
| `canonical` (opt-in) | Resource spelling or order that Godot's saver rewrites; since 4.3.0 also dictionary key order, SpriteFrames, untyped-array wrappers and file layout (header, ext and sub order, shader parameters). since 4.4.0 also sub_resource walk order, upper-cased natural ext id order, script-typed arrays and SpriteFrames layout. FAIL reads `N drift(s) in X of Y .tres file(s)` | `[canonical]` |
| `patterns` (opt-in) | Project-defined regular-expression rules | `[[patterns.rule]]` |
| `test-shape` (opt-in) | Tracked integration-script line cap and ledger; no runner or scenario headers | `[test_shape] integration_root`, `unit_root`, `cap`, `ledger` |

Every check reports its scan census and a verdict. A required census of zero fails; unreadable or unresolved input is reported rather than silently treated as clean. Exit `0` means pass, `1` means findings and `2` means a usage or configuration error.

For `warnings`, list at least one warning in `[warnings] errors`. Set each corresponding `gdscript/warnings/<name>=2` in `project.godot`. The check fails if `gdscript/warnings/enable=false`. To turn off this policy, omit `warnings` from `[roster] checks`; an empty `errors` list is not a disable switch. The 3.x warnings shell runner is retired.

UID generation and saving belong to the editor. Import validation is part of `make parse`; add `uid` to the static roster only when the project chooses that extra policy. Older projects with UID drift can run `check uid` explicitly and review the findings before enabling it as a gate.

See [[Configuration reference]], [[Runners and install-runners]] and [[Migrating from 3.x to 4.0]].
