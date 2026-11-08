# godot-devkit

Scene tooling, configurable static checks and installable Godot runners for Godot 4.x projects. The pinned, stdlib-only Python CLI reads and edits `.tscn`/`.tres` as text without starting Godot. Installed shell runners use a sandboxed `user://` for engine import, script compilation, main-scene boot and GUT tests. The tested runner baseline is Godot 4.7.2 with GUT 9.6.1.

It is made by [Signal and Echo](https://signalandecho.com), an indie game studio, to keep its own Godot games' scenes and checks deterministic, and published under MIT for any Godot project.

> Any change you can make to a scene by hand should be makeable through one deterministic command that touches nothing else, and provable without reading the file.

**Getting started**
- [[Installing and pinning]]
- [[Quickstart]]

**Reference**
- [[Verb reference]]
- [[The eight gates|Static checks]]
- [[Configuration reference]]

**Guides**
- [[Gate framework]]
- [[Runners and install-runners]]
- [[CI recipes and shards]]
- [[Troubleshooting]]

**Upgrading**
- [[Migrating from 3.x to 4.0]]
- [[Migrating from 2.x to 3.x]]

**Maintaining**
- [[Maintaining]]

Source and releases: https://github.com/cdowin/godot-devkit
