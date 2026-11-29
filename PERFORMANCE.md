# Performance and measurement

Maintained source: `personal`. Routing and rate evidence checked **2026-11-28**.
This is an on-demand measurement reference.

## Current policy

[PERSONAL.md](PERSONAL.md#current-defaults-and-routing) is the canonical routing
table; the [skill](orchestrator/skills/astra-orchestrator/SKILL.md) owns execution.
The saved root remains Sol High. Luna Medium/High specialists handle bounded work,
and independent review inherits the active root model, with a supported xhigh
effort override for substantial work. Generic defaults are unset; use named Luna
roles or explicit Luna settings for execution. Preserve explicit root choices and
the four-worker ceiling.

Keep small or tightly coupled tasks direct. Reassess delegation when a result,
resolved dependency, failure or review finding exposes useful independent work.
Reuse relevant workers, give files and routine checks one owner, and keep the root
progressing on separate work. The root owns integration, visual judgment and final
acceptance.

Luna delegates are selected for speed and lower cost while the root retains hard
reasoning and final judgment. Do not silently promote execution workers to costlier
models.

Role pins override conflicting spawn requests. Changing a named worker's requested
model or effort alone does not change its effective pin. Use an unpinned route
for another Luna effort or a user-requested model change. Compare accepted outcomes
and repair work before changing a default; model price alone does not determine
total task cost.

## Why execution stays on Luna

The [current model guide](https://learn.chatgpt.com/docs/model-selection) recommends
Luna for bounded, repeatable work and Sol 6.2 for broader engineering. This setup
uses the root to define the solution and scope, Luna to execute bounded assignments,
and an independent reviewer inheriting the root model to challenge the result.
Keep scans, factual lookups, prescribed edits, testing and concise reporting on
Luna. When an assignment exceeds its scope, the root refines the brief or handles
the difficult part. There is no automatic promotion to Sol or Astra workers.

Evidence checked **2026-11-28**:

- [GPT-6.2 announcement](https://openai.com/index/introducing-gpt-6-2-astra-sol/):
  Sol is within 0.5 points of Astra on FrontierCode 2.0, both at max effort.
  This comparison does not include Luna or establish Medium-effort results.
- [GPT-6 announcement](https://openai.com/index/introducing-gpt-6-sol-and-luna/):
  DeepSWE v1.1 reports 68.8% for GPT-6 Sol and 66.6% for GPT-6 Luna, both at max.
  The older Sol result does not establish the gap for Sol 6.2.
- The current Standard credit rates below make Sol 6.2 uncached input and output
  20 times Luna's rates, and cached input 10 times Luna's rate. Raw token count,
  charged credits and included subscription allowance are distinct measures.

These sources do not provide a current matched Sol 6.2 versus Luna coding or
end-to-end latency result. Evaluate accepted work, elapsed time and combined root
and worker usage before changing the configured defaults. A stronger delegate may
avoid failed attempts, but total savings depend on the task and repair work avoided.

## Evidence and context

Review a stable change. Share commands, results, environment and source state;
reuse applicable evidence and rerun checks when relevant inputs change. Keep bulky
logs with workers and concise material findings with the root.

The managed experimental context flag remains for receipt compatibility. Official
docs currently mark it unavailable. Do not attribute cache, compaction or routing
improvements to it. Observe runtime behavior instead.

Primary references checked 2026-11-28:

- [Prompting GPT-6.2 in Codex](https://learn.chatgpt.com/guides/prompting-gpt-6-2-astra)
- [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra)
- [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents)
- [Configuration reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [Codex pricing](https://learn.chatgpt.com/docs/pricing#token-rates)
- [Codex changelog](https://learn.chatgpt.com/docs/changelog)

## Read-only usage reports

`scripts/token_usage.py` groups recorded Codex rollout events by root session and
reports per-thread/model tokens, input sizes, tiers, cache use and a Standard-rate
credit equivalent.

```sh
mise run orchestrator:usage --root ROOT_ID
mise run orchestrator:usage --root ROOT_ID --include-guardian
mise run orchestrator:usage --root ROOT_ID --since START_ISO8601 --until END_ISO8601 --format json
```

Whole response records are counted by timestamp. The reporter does not infer queue
time, tool waits, compute time or task boundaries. Auto-review/guardian threads
are separated by default. A requested service tier does not prove the served tier.
Model and effort entries describe recorded thread context, not an independent
attestation of provider execution.

### Standard-rate comparison

Published Standard credit rates checked **2026-11-28**, per one million tokens:

| Model | Uncached input | Cached input | Output |
| --- | ---: | ---: | ---: |
| GPT-6.2 Astra | 200 | 10 | 1000 |
| GPT-6.2 Sol | 50 | 2.5 | 250 |
| GPT-6 Astra | 250 | 25 | 1250 |
| GPT-6 Sol | 50 | 5 | 250 |
| GPT-6.1 Sol | 50 | 2.5 | 250 |
| GPT-6.1 Terra | 25 | 1.25 | 125 |
| GPT-6 Luna | 2.5 | 0.25 | 12.5 |
| GPT-5.6 Sol | 100 | 10 | 500 |
| GPT-5.6 Terra | 50 | 5 | 300 |
| GPT-5.6 Luna | 5 | 0.5 | 30 |

Source: [official token rates](https://learn.chatgpt.com/docs/pricing#token-rates).
Historical model rows remain available for comparisons with older logs.

```text
((input - cached) * uncached_rate + cached * cached_rate + output * output_rate) / 1e6
```

Output already includes reasoning; do not count it again. This is a dated
**Standard-rate credit equivalent**, not an actual bill or subscription allowance.
It excludes speed multipliers, promotions, tools and other adjustments. Unknown
models or incomplete counters stay unpriced, and the complete estimate remains
unavailable. Known subtotals are not the full task cost.

## Evaluate delegation on real work

Use a few representative tasks rather than a large benchmark harness:

1. A localized edit, where direct execution may be sufficient.
2. A feature with independent discovery and implementation, where later findings
   should create appropriate follow-up assignments.
3. A reproduced failure followed by repair and consequential independent review.
4. A UI change when visual work is in scope, with root-owned rendered verification.

For each, record accepted outcome, missed requirements, elapsed time, repair turns,
material review findings, root/worker model and effort, raw token counts, and
requested/recorded service tier when present. Compare like tasks and environments.
Repeat enough work to avoid treating one stochastic result as a conclusion.

Check direct skill invocation and ordinary request discovery separately in fresh
sessions. Current configuration or phrase-matching tests do not prove effective
runtime routing or sustained delegation. Published capability scores do not
establish a workflow's speed or percentage savings.

Private logs, reports, catalogs, receipts, backups and machine paths stay local.
Only synthetic fixtures belong in this public repository.
