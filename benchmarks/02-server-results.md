# 02 — Server Results

## Load Test Summary

| Concurrency | Total RPS | Response P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|---:|---:|---:|---:|---:|---:|
| 10 | 0.23 | 23000 | 39000 | 39000 | 0 |
| 50 | 0.12 | 18000 | 50000 | 50000 | 0 |

## Notes

- `-u 10` completed 13 requests in 60s on the Python server path.
- `-u 50` completed 7 requests in 60s on the Python server path.
- On this CPU-only Windows laptop, queueing dominated long before the server saturated throughput.
- Native `llama-server` with `--metrics --parallel 4 --cont-batching` exposed batching behavior under load; see `benchmarks/02-server-metrics.csv`.
