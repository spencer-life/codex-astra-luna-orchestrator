# Personal Codex orchestrator

The maintained setup is on the
[`personal` branch](https://github.com/spencer-life/codex-astra-luna-orchestrator/tree/personal),
with installable source under [`orchestrator/`](orchestrator/). Installed Codex
files are applied copies, not a competing source.

**ChatGPT and Codex: edit the same maintained files, validate, review, commit, then
apply.** Read [PERSONAL.md](PERSONAL.md) for the guarded workflow and recovery.
[PERFORMANCE.md](PERFORMANCE.md) records the current routing and measurement basis.

```sh
mise run orchestrator:upstream  # Preview original-project changes when updating
mise run orchestrator:check
mise run orchestrator:plan
# After review and merge/commit on personal:
mise run orchestrator:apply
mise run orchestrator:status
```

The default root is GPT-6.2 Sol at high reasoning. A model or effort selected in the
Codex picker/CLI remains the active root for that session, so a Luna-only session is
supported without rewriting the shared configuration. Explorer/researcher use GPT-6
Luna Medium; worker/tester and generic fallback use GPT-6 Luna High. The
independent no-edit reviewer uses the active root model, selected explicitly
at spawn. The root directly handles visual design, frontend work that needs
visual judgment, and browser verification.
Spawned concurrency is capped at four. Actual tool permissions and sandboxing
are inherited from the parent Codex session.

The routing skill and role instructions follow the original upstream templates,
with personal role settings retained. Review intentionally has no fixed model or
effort. The root owns architecture,
integration, and final verification; bounded work and useful independent checks
are delegated to specialists.

Semble is used directly through its installed MCP/CLI rather than through a dedicated
subagent. The maintained configuration enables experimental context management.
`max_depth` is no longer managed because current Codex V2 ignores that V1-only
setting.

The v6 maintained source contains **nine files**: one config fragment, five role
files, one routing skill, and two on-demand references. Guarded migration accepts
v1–v5 receipts. It backs up and retires only the matching, receipt-owned UI
specialist from v4/v5, and leaves unowned files alone.

The repository deliberately does **not** own the full `~/.codex/config.toml`.
Workspace Tools permission profiles, Auto-review/approval choices, MCPs/plugins,
service tier, audio devices, voice selection, desktop preferences, credentials, and
machine-specific settings stay local.

Before applying, use a Codex CLI with a current catalog that advertises
`gpt-6.2-sol/high` and the remaining Luna model/effort pairs.
Machine-local audio and realtime preferences remain outside the managed fragment.

The skill's filesystem path and frontmatter name remain `astra-orchestrator` for
installation compatibility, with the upstream orchestrator structure adapted to the configured model efforts.

`main`, inherited `profiles/`, and `setup.sh`/`setup.ps1` remain upstream
reference material rather than the personal apply path. Original project:
[donvito/codex-astra-luna-orchestrator](https://github.com/donvito/codex-astra-luna-orchestrator).
Licensed under [Apache 2.0](LICENSE).
