# Gateway latency review

The canary brought median latency below **200 ms**. Streaming requests saw the largest improvement during the afternoon traffic peak.

## Results

| Request path | Before | After |
| :--- | ---: | ---: |
| Chat completions | 226 ms | 184 ms |
| Streaming | 248 ms | 171 ms |
| Embeddings | 142 ms | 138 ms |

## Rollout notes

- Keep the canary at **10% of traffic** for the next observation window.
- Compare the p95 for each request path before increasing traffic.

```yaml
canary:
  traffic_percent: 10
  p95_budget_ms: 450
```

## What the median misses

A faster median can hide a slow tail. Before increasing traffic, compare the 95th percentile for the canary against the control over the same window. For streaming, measure time to the first token separately from total request time.

| Signal | Compare | Decision |
| --- | --- | --- |
| Time to first token | Canary and control | Expand if the canary holds its lead |
| p95 latency | Each request path | Hold if any path exceeds its budget |
| Error rate | Same observation window | Pause on a sustained increase |

## Next observation

Keep the traffic split fixed for one more peak window so the comparison includes a similar request mix. Record the sample count alongside each percentile before deciding whether to expand the rollout.
