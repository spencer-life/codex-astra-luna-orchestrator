# Maintaining the personal setup

## Source and ownership

Use **https://github.com/spencer-life/codex-astra-luna-orchestrator/tree/personal**.
Read [AGENTS.md](AGENTS.md) before repository changes. Installed files are applied
copies of the maintained source:

- `orchestrator/config.toml`: saved root, agent enablement/concurrency, inherited
  generic model/effort defaults and the retained experimental context setting.
- `orchestrator/agents/*.toml`: five specialist instructions.
- `orchestrator/skills/astra-orchestrator/SKILL.md`: the execution workflow.
- Its `references/maintenance.md`: on-demand maintenance guidance.
- `scripts/orchestrator_sync.py`, `mise.toml` and tests: guarded maintenance.
- `scripts/token_usage.py` and [PERFORMANCE.md](PERFORMANCE.md): usage evidence.

Keep installed configs, credentials, permission profiles, providers, app settings,
private paths, sessions, catalogs, receipts and backups private. Edit maintained
source rather than installed copies.

## Current defaults and routing

Routing checked **2026-11-28**. The saved default root remains **GPT-6.2 Sol High**.
Preserve the user's active primary model and effort, including explicitly selected
Astra, Sol or Luna sessions.

| Role | Model / effort | Task |
| --- | --- | --- |
| explorer | GPT-6 Luna Medium | Bounded code mapping; no edits |
| researcher | GPT-6 Luna Medium | Version-specific facts; no edits |
| worker | GPT-6 Luna High | Assigned non-visual implementation |
| tester | GPT-6 Luna High | Focused verification; edits only to assigned tests |
| reviewer | Inherits the active root model; supported review effort | Independent no-edit review |
| generic fallback | Default: inherits the active parent's model and effort | Unpinned route |

Luna specialists keep delegated execution fast and lower cost while the root keeps
hard reasoning, architecture, integration and final judgment. Do not silently
promote execution workers to costlier models.

The root launches the reviewer directly. Both reviewer fields and both generic
subagent defaults are unset, so new reviewers inherit the root's active model and
effort at spawn time. For substantial independent reviews, override only effort
with `xhigh` when supported; otherwise select a supported effort and disclose the
difference. Verify the resolved model and disclose any effort uncertainty.

Omit `agents.default_subagent_model` and `agents.default_subagent_reasoning_effort`
to select inheritance; `"default"` is not a model ID. This is confirmed in published
[Codex 0.172.0 child configuration](https://github.com/openai/codex/blob/rust-v0.172.0/codex-rs/core/src/agent/child_config.rs)
and the [subagent guide](https://learn.chatgpt.com/docs/agent-configuration/subagents).

Other roles pin both fields. Those pins take precedence over spawn overrides.
Use those Luna roles for ordinary execution; explicitly select Luna and a supported
effort when a generic worker is needed, since the unpinned fallback inherits.
Use an available unpinned agent with explicit settings and a complete brief when
a task calls for another Luna effort or a user-requested model change. Do not
silently alias an unavailable model.

The root owns dispatch, architecture, integration, visual decisions, frontend work
requiring visual judgment, browser verification and final acceptance. Assign
independent work early, reassess as work becomes ready, and reuse relevant workers
for follow-ups. The skill owns this workflow; do not duplicate it in global guidance.

The configured cap is four spawned workers across the session tree, excluding
the primary in native Codex. Respect lower host limits. Current native V2 can
unload eligible idle residents; V1 has an explicit close lifecycle. Use the exposed
tools rather than assuming every completed worker must be closed. `max_depth`
is not managed because current Codex documents it as V1-only.

## Provenance

The original skill and five roles were based on upstream
`donvito/codex-astra-luna-orchestrator` commit
`f5efba0f957a1e3f0671e629ccc2c655725a7e7b`, under
`profiles/GPT6-SolMedium-LunaMax/`. The personal adaptations now include the
active-root policy, Luna specialist efforts, inherited same-model review,
ongoing dispatch and evidence ownership. This is a personal revision, not a
claim that upstream has adopted it.

Keep `main` as the last-reviewed upstream snapshot. The audit update does not
advance upstream provenance or change that branch.

## Local settings and context

Permissions, Auto-review/approval settings, providers, MCP/plugins, service tier,
voice/audio and other machine-local settings are outside this repository's scope.
Custom agents inherit parent permissions. Their non-edit instructions do not create
separate filesystem sandboxes.

The owned config retains:

```toml
[features.context_management]
experimental_mode = true
```

The [current configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
marks this experimental feature unavailable (checked 2026-11-28). It remains for
receipt compatibility, without a claimed context or cache benefit. Retiring the key
would require a deliberate ownership migration, not manual deletion.
Treat actual cache and compaction behavior as runtime evidence.

## Review, commit and apply

Prerequisites on the target host are Git, mise, uv and a compatible Codex client.
Use the maintained checkout recorded in the installed receipt before sync, plan,
apply or recovery. Preserve tracked, staged, unstaged, untracked and local-only work.
Do not rewrite receipt identity to switch checkouts or bypass a branch guard.

```sh
mise trust
mise run orchestrator:sync
mise run orchestrator:check
mise run orchestrator:plan
# Review and commit source changes before applying.
mise run orchestrator:apply
mise run orchestrator:status
git push origin personal
```

`sync` fast-forwards this fork's `personal` branch. It does not install a candidate
PR. Review and test remote candidates on their owning branches, then deliver them
to `personal`. Apply requires clean committed source and the receipt-bound
checkout. Source validation and tests may run on a review checkout without
installing into its home.

`orchestrator:check` runs validation, tests and compatibility against a captured
`codex debug models` catalog. It checks that the command is exposed and removes
its temporary JSON afterward. The command can return cached data; capture time
does not prove a new server fetch. Inspect the catalog's provenance/freshness when
availability matters. Do not fabricate a catalog or clear unrelated state.

The command is present in published Codex CLI **0.172.0** source (2026-11-24).
After client updates, check supported help/schema rather than assuming a command
is gone or that a debug interface is permanent.
`orchestrator:compatibility -- --model-catalog PATH` uses a supplied catalog;
`--refresh-catalog` captures the installed client's effective catalog.

The model/effort matrix was checked **2026-11-28** and includes both GPT-6.2 Astra
and Sol at `low`, `medium`, `high`, `xhigh` and `max`. It does not claim account
availability or client-only effort support. Verify the saved Sol High root, Luna
Medium/High specialists and any explicit session choice against the actual client.
Compatibility validates the five static selections: saved root and four Luna roles.
Inherited fallback and reviewer routing require session evidence.

After changed configuration or instructions are applied, use a new Codex session.
Apply does not restart running work or replace an explicit model choice.

## Receipt version 8 migration

The v8 source has eight managed files: config, five roles, skill and one reference.
Migration goes directly from a supported v1–v7 receipt to the current layout.

- v1 adds the current maintenance reference and retires its obsolete roles.
- v2 retires its obsolete roles; v1/v2 also retire managed `agents.max_depth`.
- v4/v5 retire the old UI specialist only when it matches the receipt.
- v2–v6 retire the obsolete reference that those receipts owned.
- v1–v7 remove their managed generic model and effort overrides. The v8 receipt
  manages their absence; reintroducing either setting is managed drift.
- Files never owned by a prior receipt remain untouched. In particular, v1
  custom reference files and custom UI roles outside the owning versions remain.
- A changed, missing or symlinked receipt-owned retired file stops migration.

Backups include affected files and the matching prior receipt. Failed apply restores
them. From v7 onward, a custom file recreated at a retired file path remains
unmanaged.

## Protection and recovery

Apply merges only allowlisted values while preserving unrelated settings and
comments, including `default_permissions`, named permission profiles,
`agents.interrupt_message`, MCP/plugins, approvals, service tier and audio.

The workflow validates exact source paths, role TOML, skill YAML and references,
model/effort pairs, secret patterns, installed hashes/settings, symlinks, checkout
identity and concurrent edits. Applies lock, back up, recheck before writing and
skip unchanged bytes.

State: `~/.local/state/astra-orchestrator/state.json`  
Backups: `~/.local/state/astra-orchestrator/backups/`

Keep both private because backups contain local configuration. Never alter receipt
hashes to bypass drift. Preserve unique work before recovery and restore files plus
their matching receipt from one backup generation.

## Original-project updates

`origin` is this personal fork; `upstream` is
`https://github.com/donvito/codex-astra-luna-orchestrator.git`.
Run `mise run orchestrator:upstream` to fetch and preview original changes without
modifying maintained or installed files. Role comparisons exclude only model and
effort; skill comparison uses local `main` as the last-reviewed upstream snapshot.

Port reviewed changes to `orchestrator/` while preserving the current personal
policy. Only then advance the upstream baseline and record its exact commit.
Leave the baseline unchanged for deferred changes. Never merge `personal` into
`main` or automatically install upstream templates.
