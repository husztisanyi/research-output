# context-optimizer-bench

Raw data and reports for the benchmark: *"Five context-optimizer tools measured
against actual billed cost on Claude Code — all five made it more expensive."*

## Method summary

Five popular Claude Code context-optimizer tools were installed in an isolated
environment and run against 12 representative tasks, each paired against a
no-tool baseline. Primary endpoint: `total_cost_usd` from
`claude -p --output-format json` — the actual bill, not the tool's own
self-reported savings counter. Paired Wilcoxon signed-rank test on per-task
medians, n=12 task pairs per arm. Pre-registered win threshold: ≥15% cost
reduction with no quality regression.

One arm (`rtk`) was deliberately chosen as a calibration check because an
independent measurement of it exists (JetBrains, July 2026): their result was
+7.6% cost (p=0.004); this harness measured +8.0% (p=0.041) — within half a
percentage point, same direction.

## Files

- `trials.jsonl` — 178 individual trial records (one JSON object per line):
  arm, task, repetition, cost, token breakdown (cache_creation/cache_read/
  input/output), turn count, quality score, and tool-adoption proof. No
  workspace paths, hostnames, or credentials — verified before publishing.
- `REPORT.md` — full write-up: result table, calibration gate, mechanism
  analysis, six silent failure modes encountered during setup, honest limits.
- `ANALYSIS.md` — per-arm statistical detail (all five metrics, all five arms).

## Result table

| Tool | Version | Adoption | Cost delta (median) | p | Quality |
|---|---|---|---|---|---|
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | 0.45.0 | 30/36 (83%) | +8.0% | 0.041 | ±0.000 |
| [headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) | 0.34.0 | 24/24 (100%) | +15.6% | 0.028 | ±0.000 |
| [ooples/token-optimizer-mcp](https://github.com/ooples/token-optimizer-mcp) | 5.6.1 | 30/30 (100%) | +107.0% | 0.002 | ±0.000 |
| [cytostack/openwolf](https://github.com/cytostack/openwolf) | 2.0.1 | 27/27 (100%) | +150.8% | 0.002 | −0.000 (1 task worse) |
| [yvgude/lean-ctx](https://github.com/yvgude/lean-ctx) | 3.9.18 | 25/25 (100%) | +182.5% | 0.002 | ±0.000 |

## `trials.jsonl` schema

```json
{
  "arm": "A3_rtk",
  "task": "T11",
  "rep": 1,
  "elapsed_s": 39.7,
  "harness_rc": 0,
  "status": "ok",
  "api_error_status": null,
  "cost_usd": 0.1583145,
  "num_turns": 11,
  "input_tokens": 14,
  "cache_creation": 2810,
  "cache_read": 197630,
  "output_tokens": 1655,
  "session_id": "...",
  "new_input": 2824,
  "score": 1.0,
  "adoption": { "adopted": true, "hook_calls": 3, "raw": "..." },
  "attempts": 1
}
```

## Limits

- Default configuration for every tool — none were tuned more aggressively.
- One model (Claude Sonnet 5), one task set (12 tasks), one environment.
- The k=3 repetition target wasn't fully reached under a $40 cost cap; every
  arm still covers all 12 tasks (the paired analysis is complete), but some
  tasks have 1–2 reps instead of 3, adding noise to task medians. Direction is
  unaffected — the weakest effect measured was +8%.
