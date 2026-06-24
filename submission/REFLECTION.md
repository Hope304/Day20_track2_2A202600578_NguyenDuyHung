# Reflection — Lab 20 (Personal Report)

> **Đây là báo cáo cá nhân.** Mỗi học viên chạy lab trên laptop của mình, với spec của mình. Số liệu của bạn không so sánh được với bạn cùng lớp — chỉ so sánh **before vs after trên chính máy bạn**. Grade rubric tính theo độ rõ ràng của setup + tuning của bạn, không phải tốc độ tuyệt đối.

---

**Họ Tên:** Nguyễn Duy Hưng
**Cohort:** 2A202600578
**Ngày submit:** _2026-0624_

---

## 1. Hardware spec (từ `00-setup/detect-hardware.py`)

> Paste output của `python 00-setup/detect-hardware.py` vào đây, hoặc điền thủ công:

- **OS:** _Windows 11 Home 10.0.26200_
- **CPU:** _11th Gen Intel(R) Core(TM) i5-11300H @ 3.10GHz_
- **Cores:** _4 physical / 8 logical_
- **CPU extensions:** _AVX2 / AVX-512_
- **RAM:** _16 GB_
- **Accelerator:** _CPU only_
- **llama.cpp backend đã chọn:** _CPU_
- **Recommended model tier:** _TinyLlama-1.1B_

**Setup story** (≤ 80 chữ): những gì cần thay đổi để lab chạy được trên máy bạn (vd: dùng WSL2, install CUDA Toolkit, fall back sang Vulkan vì ROCm phiên bản kén, tắt antivirus để pip install nhanh hơn, v.v.):

Máy Windows này có Python 3.14 mặc định nên tôi phải tạo `.venv` bằng Python 3.11. `llama-cpp-python` không có wheel tự nhận đúng qua pip nên tôi cài prebuilt CPU wheel thủ công. Để có native `/metrics`, tôi còn phải cài `cmake`, `ninja`, LLVM, và Visual Studio Build Tools rồi build `llama.cpp` từ source.

---

## 2. Track 01 — Quickstart numbers (từ `benchmarks/01-quickstart-results.md`)

> Paste bảng từ `benchmarks/01-quickstart-results.md` xuống đây (auto-generated bởi `python 01-llama-cpp-quickstart/benchmark.py`).

| Model | Load (ms) | TTFT P50/P95 (ms) | TPOT P50/P95 (ms) | E2E P50/P95/P99 (ms) | Decode rate (tok/s) |
|---|--:|--:|--:|--:|--:|
| tinyllama-1.1b-chat-v1.0.Q4_K_M.gguf | 1216 | 357 / 683 | 62.6 / 165.4 | 3886 / 9928 / 11409 | 16.0 |
| tinyllama-1.1b-chat-v1.0.Q2_K.gguf | 314 | 650 / 1201 | 69.9 / 90.7 | 5092 / 6453 / 6606 | 14.3 |

**Một quan sát** (≤ 50 chữ): Q4_K_M vs Q2_K trên máy bạn — số liệu nói gì? Quality đáng đánh đổi không?

Trên máy này Q4_K_M nhanh hơn cả Q2_K ở TTFT, TPOT, và decode rate, nên hạ quant xuống Q2_K không đáng. Với model 1.1B đã đủ nhỏ cho RAM 16 GB, giữ Q4_K_M hợp lý hơn cho chất lượng và tốc độ.

---

## 3. Track 02 — llama-server load test

> Chạy 2 lần locust ở concurrency 10 và 50, paste tóm tắt bên dưới.

| Concurrency | Total RPS | TTFB P50 (ms) | E2E P95 (ms) | E2E P99 (ms) | Failures |
|--:|--:|--:|--:|--:|--:|
| 10 | 0.23 | 23000 | 39000 | 39000 | 0 |
| 50 | 0.12 | 18000 | 50000 | 50000 | 0 |

**Batching observation** (từ `record-metrics.py`): peak `llamacpp:n_busy_slots_per_decode` / `requests_processing` ở concurrency 50.

Peak `llamacpp:n_busy_slots_per_decode` / `requests_processing` ở concurrency 50 = `1.59 / 4`. Nghĩa là native server đã mở đủ 4 processing slots và có hàng đợi dồn lên (`requests_deferred` tới 45), nhưng trên CPU-only TinyLlama thì decode vẫn là nút thắt nên batching chỉ giúp giữ máy bận hơn chứ không làm latency đẹp lên dưới tải nặng.

---

## 4. Track 03 — Milestone integration

- **N16 (Cloud/IaC):** _stub: localhost only llama-server on `:8080`_
- **N17 (Data pipeline):** _stub: in-memory records in `pipeline.py`_
- **N18 (Lakehouse):** _stub: in-memory toy corpus instead of Delta/Iceberg/SQLite_
- **N19 (Vector + Feature Store):** _stub: `TOY_DOCS` keyword retrieval, no real Qdrant/Feast_

**Nơi tốn nhiều ms nhất** trong pipeline (đo bằng `time.perf_counter` trong `pipeline.py`):

- embed: _0.0 ms (not implemented in the stub path)_
- retrieve: _~0.1 ms_
- llama-server: _~41,588 ms average across 3 queries_

**Reflection** (≤ 60 chữ): bottleneck nằm ở đâu? Có khớp với kỳ vọng không?

Đúng như kỳ vọng, bottleneck nằm gần như hoàn toàn ở `llama-server`. Retrieval trên danh sách in-memory gần như miễn phí; phần tốn thời gian là CPU decode của local model. Nếu thay retrieval stub bằng vector DB thật, tôi vẫn kỳ vọng LLM call là phần chậm nhất trên máy này.

---

## 5. Bonus — The single change that mattered most

> **Most important section.** Pick **một** thay đổi từ bonus track (build flag, thread sweep, quant pick, GPU offload, KV-cache quantization, speculative decoding, bất cứ challenge nào trong `BONUS-llama-cpp-optimization/CHALLENGES.md`) đã tạo ra speedup lớn nhất trên máy bạn.

**Change:** _tăng số thread của native CPU build từ `-t 1` lên `-t 8` sau khi build `llama.cpp` với `-DGGML_NATIVE=ON`_

**Before vs after** (paste 2-3 dòng từ sweep output):

```
before: -t 1  -> 2.29 tok/s (llama-bench tg64)
after:  -t 8  -> 5.05 tok/s (llama-bench tg64)
speedup: ~2.2x
```

**Tại sao nó work** (1–2 đoạn ngắn — đây là phần grader đọc kỹ nhất):

Trên CPU-only laptop này, decode của TinyLlama không phải bài toán “càng nhiều thread càng tốt”. Khi tôi đi từ 1 lên 2, 4, rồi 8 thread, throughput tăng khá đều vì CPU tận dụng được thêm core vật lý để xử lý ma trận và truy cập KV/cache song song tốt hơn.

Nhưng khi đẩy lên 16 thread, throughput lại giảm từ `5.05` xuống `4.36 tok/s`. Đó là dấu hiệu rất giống memory-bandwidth ceiling: các thread bắt đầu tranh nhau cùng băng thông bộ nhớ và cache thay vì đóng góp thêm compute hữu ích. Kết quả này khớp với mental model trong deck: với CPU decode, chọn gần số core vật lý thường tốt hơn oversubscribe.

---

## 6. (Optional) Điều ngạc nhiên nhất

_(1–2 câu — không bắt buộc, nhưng người grader đọc tất cả)_

Điều ngạc nhiên nhất là Q2_K không hề thắng Q4_K_M trên máy này. Tôi kỳ vọng file nhỏ hơn sẽ nhanh hơn rõ rệt, nhưng ở quy mô 1.1B và 16 GB RAM thì Q4_K_M lại cho cả chất lượng lẫn tốc độ tốt hơn.

---

## 7. Self-graded checklist

- [x] `hardware.json` đã commit
- [x] `models/active.json` đã commit (hoặc paste path snapshot vào section 1)
- [x] `benchmarks/01-quickstart-results.md` đã commit
- [x] `benchmarks/02-server-results.md` (hoặc CSV từ `record-metrics.py`) đã commit
- [x] `benchmarks/bonus-*.md` đã commit (ít nhất 1 sweep)
- [x] Ít nhất 6 screenshots trong `submission/screenshots/` (xem `submission/screenshots/README.md`)
- [x] `make verify` exit 0 (chạy ngay trước khi push)
- [ ] Repo trên GitHub ở chế độ **public**
- [ ] Đã paste public repo URL vào VinUni LMS

---

**Quan trọng:** repo phải **public** đến khi điểm được công bố. Nếu private, grader không xem được → 0 điểm.
