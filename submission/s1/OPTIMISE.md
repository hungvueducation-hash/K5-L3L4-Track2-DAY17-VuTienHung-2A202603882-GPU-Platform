# S1 · Các lượt tối ưu

Mỗi lượt chỉ thay một yếu tố so với lượt trước. Raw evidence nằm trong `results/s1/bench_*.json`.

| Tag | Thay đổi | Train img/s | Infer img/s | p95 infer | Cold start | Agreement |
|---|---|---:|---:|---:|---:|---:|
| `baseline` | batch train/infer 16, worker 0 | 668 | 1.108 | 13,55 ms | 0,22 s | 1,000 |
| `batch64` | tăng batch train 16 → 64 | 1.503 | 1.001 | 12,96 ms | 0,14 s | 1,000 |
| `infer128` | tăng batch infer 16 → 128 | 1.397 | 1.682 | 73,83 ms | 0,22 s | 1,000 |
| `workers4` | tăng data worker 0 → 4 | 457 | 127 | 69,60 ms | 14,20 s | 1,000 |
| `amp_infer` | AMP FP16 chỉ khi infer | 1.338 | 2.440 | 32,45 ms | 1,25 s | 1,000 |

## Quyết định

`batch64` tăng throughput train 2,25× nhờ giảm số bước và tận dụng GPU tốt hơn. `infer128` tăng throughput infer 1,52×. Sau đó `amp_infer` dùng Tensor Core FP16 cho inference, đạt 2.440 ảnh/s (2,20× baseline), p95 32,45 ms và agreement 1,000; đây là tag được export sang `results/s1.json`.

Thay đổi không giúp ích là `workers4`. Trên Windows, `spawn` phải khởi tạo bốn interpreter và mỗi worker mở dữ liệu riêng. Vì dataset/biến đổi nhỏ, chi phí khởi tạo và IPC lớn hơn 4,57 ms data wait ban đầu: train giảm còn 0,68× baseline, infer giảm còn 0,11× và cold start tăng từ 0,22 lên 14,20 giây. Code cuối do đó giữ `NUM_WORKERS=0`.

AMP chỉ bọc forward inference; train vẫn FP32 để giữ đường loss so sánh được. Cold start AMP tăng lên 1,25 giây do khởi tạo kernel lần đầu, nhưng throughput và p95 steady-state tốt hơn.
