# Maintaining this setup

Maintained source:
https://github.com/spencer-life/codex-astra-luna-orchestrator/tree/personal

Read the repository's current `AGENTS.md` and `PERSONAL.md` before maintenance.
`orchestrator/` is authoritative; installed agents and skill files are applied
copies. The config fragment owns only portable allowlisted settings.

Make changes in the repository, validate/test/review and commit, then use the
guarded mise sync/compatibility/plan/apply/status workflow. Preserve local drift,
unrelated settings, explicit session choices, permissions, providers, MCP/plugins,
service tier and voice/audio preferences.

## Checkout and recovery

Before sync, installation or recovery, inspect the private receipt and use its
recorded source root and branch. Do not rewrite receipt identity to move between
checkouts. Inspect and preserve tracked, staged, unstaged, untracked and local-only
work before reconciling a checkout. Review branches can validate source and run
tests without installing; apply requires clean committed `personal` source.

Do not delete receipts or local files to defeat ownership guards. Restore affected
files and their matching receipt from a single backup generation when recovery is
needed. Keep private settings, receipts, catalogs and backups out of the repository.

## v8 migration

The current receipt owns eight files: config, five roles, skill and this reference.
Migration accepts v1–v7 receipts and goes directly to the current layout.
v1/v2 retire their obsolete roles and managed depth setting; v4/v5 retire their
receipt-owned UI role; v2–v6 retire their obsolete reference. Never remove a file
that its prior receipt did not own. A changed, missing or symlinked owned retired
file blocks migration. Apply backs up affected state and rolls back on failure.
A custom file recreated at a retired path after v7 remains unmanaged.

v8 also removes the previously managed generic subagent model and effort settings.
It records their absence as managed state; reintroducing either setting is drift.
Do not write a literal `"default"` model ID. Plan shows the removed settings before
apply, and rollback restores the original config and matching receipt on failure.

## Model and client compatibility

The documented matrix was checked 2026-11-28 and includes both GPT-6.2 models.
Structural validation does not prove availability in a particular account.
The saved root remains GPT-6.2 Sol High; explorer and researcher use GPT-6 Luna
Medium, while worker and tester use GPT-6 Luna High. Explicit
primary session selections are preserved. Keep execution workers on Luna unless
the user explicitly requests a model change; difficult reasoning stays at the root.

Generic model and effort defaults are unset. Launch the unpinned reviewer directly
from the root to inherit its active model and effort. Ordinary execution uses the
named Luna roles; explicitly select Luna and effort for a generic execution worker.

Capture the installed client's effective model catalog through
`orchestrator:compatibility -- --refresh-catalog`, or supply a genuine catalog
with `--model-catalog PATH`. The underlying `codex debug models` command is present
in published CLI 0.172.0. Check current help/schema after updates.
Its output may be cached; a new capture is not proof of a fresh server response.
Verify provenance/freshness where material, and never fabricate catalog data.

Non-review role pins override conflicting spawn settings. Use an available
unpinned route with explicit model and effort when a task needs another Luna effort.
The reviewer is intentionally unpinned: omit the model and override only effort
when needed, normally xhigh for substantial reviews. Static catalog validation
checks the saved root and four Luna roles; it does not prove dynamic inheritance.
Verify the resolved reviewer model
before relying on review; disclose missing model verification or effort evidence.

The root performs visual and browser verification. Code review alone cannot
establish visual quality. Use the runtime's actual worker capacity and lifecycle;
do not assume V1 close behavior applies to V2.

## Permissions and retained context setting

Custom agents inherit parent sandbox and permissions. Existing `sandbox_mode`
fields do not enforce per-role boundaries; non-edit instructions are behavioral
constraints. Preserve parent permission and approval configuration.

The experimental context-management flag stays managed for receipt compatibility.
Current official docs mark it unavailable; do not claim a context/cache benefit.
Removing that key requires a deliberate ownership migration. `max_depth` remains
absent because current Codex documents it as V1-only.

After installing changed configuration or instructions, use a new Codex session.
Apply does not restart running work or rewrite an explicitly selected model.

Official references checked 2026-11-28:
[GPT-6.2 prompting](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra),
[subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents),
[configuration](https://learn.chatgpt.com/docs/config-file/config-reference).
