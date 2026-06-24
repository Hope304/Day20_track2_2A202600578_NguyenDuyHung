# Bonus — Thread sweep

Model: `tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf`  ·  GPU layers: `0`

Note: these numbers come from native `llama-bench.exe` (`tg64`) on the MSVC Windows build. The bundled Python sweep script did not parse the newer bench output format correctly, so the table below records the real measured values.

| threads | tg64 (tok/s) |
|---:|---:|
| 1 | 2.29 |
| 2 | 3.42 |
| 4 | 4.58 |
| 8 | 5.05 |
| 16 | 4.36 |

**Best**: `-t 8` at `5.05 tok/s`.

The curve climbed steadily up to the logical/physical limit available to this laptop, then dropped once oversubscribed to 16 threads. That is the expected memory-bandwidth behavior for CPU-only decode: more threads help until the cores start contending for the same memory channels.
