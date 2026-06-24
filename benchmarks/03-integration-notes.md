# 03 — Integration Notes

- N16: stubbed as localhost-only serving endpoint on `http://localhost:8080`
- N17: stubbed as in-memory records inside `pipeline.py`
- N18: stubbed as in-memory toy corpus instead of a lakehouse table
- N19: stubbed as `TOY_DOCS` keyword retrieval instead of a real vector store / feature store

## Timing Observation

- embed: 0.0 ms (not implemented; retrieval stub uses keyword overlap)
- retrieve: ~0.1 ms
- llama-server: ~41,588 ms average across 3 sample queries

The bottleneck was overwhelmingly the local generation call, not retrieval. That matches expectations on a CPU-only TinyLlama setup: retrieval over an in-memory list is effectively free, while decoding dozens of tokens on the local model dominates end-to-end latency.
