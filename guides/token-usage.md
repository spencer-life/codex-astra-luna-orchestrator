# Token and usage measurement

Use the read-only reporter with the Codex rollout logs under `~/.codex/sessions`.
List sessions, then select a root or a time window to compare.

```sh
scripts/token_usage.py --list --date YYYY-MM-DD
scripts/token_usage.py --root ROOT_ID
scripts/token_usage.py --root ROOT_ID --since START_ISO8601 --until END_ISO8601 --format json
```

The report groups root and subagent threads and separates Auto-review usage by
default. It reports model, effort, tokens, and service-tier evidence when present.
The Standard-rate credit equivalent weights uncached input, cached input, and
output at published Standard rates. Unknown models or incomplete counters can
leave a known subtotal with no complete estimate. Billing and included allowance
consumption require account-level evidence.

When comparing routing choices, record the accepted result, elapsed time, repair
turns, and root and worker usage on comparable tasks. A requested service tier
alone cannot establish the tier that served the response. See
[performance and measurement](../PERFORMANCE.md) for the dated rate card, formula,
and limits of the measurements.
