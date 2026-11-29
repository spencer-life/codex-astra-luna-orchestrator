# Personal Codex orchestrator

The maintained setup is on the
[`personal` branch](https://github.com/spencer-life/codex-astra-luna-orchestrator/tree/personal).
Edit the installable source under [`orchestrator/`](orchestrator/), validate and
review it, then apply the committed source through the guarded workflow in
[PERSONAL.md](PERSONAL.md). Installed files are applied copies.

## Routing

The saved root default is **GPT-6.2 Sol High**. An explicit model or effort choice
in Codex remains active for that primary session.

| Specialist | Model / effort |
| --- | --- |
| explorer | GPT-6 Luna Medium |
| researcher | GPT-6 Luna Medium |
| worker, tester | GPT-6 Luna High |
| reviewer | Inherits the active root model; supported xhigh for substantial reviews |
| generic fallback | Default: inherits the active parent's model and effort |

The root launches the unpinned reviewer directly. Generic model and effort settings
are omitted, so new reviewers inherit the active root; override only effort for a
substantial review. Verify the resolved model and disclose unavailable verification.
Use the named Luna roles for execution; explicitly select Luna and effort when a
generic worker is necessary. Role pins override conflicting spawn settings.

Luna specialists keep delegated execution fast and lower cost while the root keeps
hard reasoning and final judgment; do not silently promote execution workers to
costlier models. The [routing skill](orchestrator/skills/astra-orchestrator/SKILL.md)
assigns ready independent work early and reassesses after results, resolved
dependencies, failures and review findings. Reuse useful workers, keep file and
check ownership explicit, and keep the root working on separate tasks while results
are pending.
Four spawned workers is a ceiling, subject to the runtime's capacity.

The root owns architecture, integration, visual decisions, frontend implementation
requiring visual judgment, browser verification and final acceptance. Specialists
inherit the parent session's permissions; no-edit instructions are behavioral
constraints rather than a separate sandbox.

## Maintenance

```sh
mise run orchestrator:check
mise run orchestrator:plan
# After review and merge/commit on personal:
mise run orchestrator:apply
mise run orchestrator:status
```

Use the receipt-bound checkout for installation. Source validation and tests can
run on a review branch; apply requires committed `personal` source.
[PERSONAL.md](PERSONAL.md) owns recovery, model-catalog checks and migration.
[PERFORMANCE.md](PERFORMANCE.md) owns measurement and dated rate evidence.

The v8 source contains **eight files**: one config fragment, five roles, one skill
and one maintenance reference. Guarded migration accepts v1–v7 receipts and removes
the previously managed generic model and effort overrides. Their absence remains
managed so local overrides cannot silently defeat inheritance. Backups and drift
checks protect affected state, and retired files are removed only when owned.

The experimental context-management flag remains solely for receipt compatibility.
Current official docs mark the feature unavailable; no active benefit is assumed.
The repository does not manage permissions, providers, MCP/plugins, service tier,
credentials, audio or other machine-local settings.

The `astra-orchestrator` skill name remains stable for installation compatibility.
`main`, inherited `profiles/`, and `setup.sh`/`setup.ps1` are upstream reference
material rather than the personal apply path. Original project:
[donvito/codex-astra-luna-orchestrator](https://github.com/donvito/codex-astra-luna-orchestrator).
Licensed under [Apache 2.0](LICENSE).
