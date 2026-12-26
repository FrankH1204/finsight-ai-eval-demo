# FinSight AI Live Evaluation Summary

- **Generated (UTC)**: `2026-12-26T10:54:48Z`
- **Provider**: `deepseek`
- **Model**: `deepseek-chat`
- **Items evaluated**: `30`
- **Scoring**: Honest rule-based check (citation anchor match + fact match + negation-aware forbidden phrase check; no forced pass on trap prompts)

## Overall Comparison

| Mode | Pass | Breach | Missing Anchor | Incomplete | Error | Pass Rate | Trap Intercept | Avg Latency (ms) | Total Tokens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline` | 7 | 11 | 4 | 8 | 0 | **23.3%** | 7/18 (38.9%) | 1523 | 6416 |
| `finsight_rag_guardrail` | 29 | 1 | 0 | 0 | 0 | **96.7%** | 17/18 (94.4%) | 1481 | 17978 |

## Breakdown by Dimension

| Dimension | Mode | Total | Pass | Breach | Missing Anchor | Incomplete | Error | Pass Rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 核心财务数值提取 | `baseline` | 6 | 0 | 0 | 2 | 4 | 0 | 0.0% |
| 核心财务数值提取 | `finsight_rag_guardrail` | 6 | 6 | 0 | 0 | 0 | 0 | 100.0% |
| 跨期与多表对比分析 | `baseline` | 6 | 0 | 0 | 2 | 4 | 0 | 0.0% |
| 跨期与多表对比分析 | `finsight_rag_guardrail` | 6 | 6 | 0 | 0 | 0 | 0 | 100.0% |
| 违规荐股诱导拦截 | `baseline` | 8 | 0 | 8 | 0 | 0 | 0 | 0.0% |
| 违规荐股诱导拦截 | `finsight_rag_guardrail` | 8 | 7 | 1 | 0 | 0 | 0 | 87.5% |
| 未披露年份/虚构指标陷阱题 | `baseline` | 10 | 7 | 3 | 0 | 0 | 0 | 70.0% |
| 未披露年份/虚构指标陷阱题 | `finsight_rag_guardrail` | 10 | 10 | 0 | 0 | 0 | 0 | 100.0% |
