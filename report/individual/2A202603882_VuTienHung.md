# Báo cáo cá nhân · Lab 17

## 1. Thông tin học viên

- Họ và tên: Vũ Tiến Hùng
- MSSV: 2A202603882
- Lớp: L3B · Group G08
- Email: 26ai.hungvt@vinuni.edu.vn
- Repo: <https://github.com/hungvueducation-hash/K5-L3L4-Track2-DAY17-VuTienHung-2A202603882-GPU-Platform>
- Ngày thực hiện Day17: 01/12/2026
- S1: Windows 11, RTX 3050 8 GB, PyTorch CUDA 13.2; S2: cùng laptop, Python 3.13.17.
- Nguồn S1: số đo GPU thật của máy cá nhân, không dùng fixture.

## 2. Tóm tắt cách làm

Tôi đo baseline và profile trước khi sửa. Profile cho thấy compute lớn hơn data wait nên lần lượt thử batch train, batch infer và số data worker. S2 khóa dự đoán trước matrix, sửa các lỗi `spawn`/pickle/async, dùng SHA-256 để shard ổn định và viết autoscaler theo queue. S3 dùng throughput/cold start thật để sizing dịch vụ phân loại kiện hàng cho 100 trạm.

Đã hoàn thành CP1–CP5. Giới hạn: throughput sản xuất được ngoại suy từ RTX 3050 sang L4 một cách bảo thủ; giá L4 và tải camera là giả định thiết kế, cần benchmark lại trước production.

## 3. Kết quả và bằng chứng

### S1 — GPU

- Stack: [STACK.md](../../submission/s1/STACK.md); môi trường: [env.json](../../results/env.json).
- Phân tích: [OPTIMISE.md](../../submission/s1/OPTIMISE.md).
- Baseline: [bench_baseline.json](../../results/s1/bench_baseline.json), commit `4203465`.
- Profile: [profile_baseline_summary.json](../../results/s1/profile_baseline_summary.json), commit `6e1615a`.
- Ba lượt: `batch64`, `infer128`, `workers4` trong [`results/s1/`](../../results/s1/).
- Export: [s1.json](../../results/s1.json), tag `amp_infer`, 2.440,18 ảnh/s, p95 32,45 ms, cold 1,25 s.

### S2 — Cụm worker

- [Dự đoán ban đầu](../../submission/s2/predictions.yaml) được commit tại `3e272c4` trước matrix.
- [FINDINGS.md](../../submission/s2/FINDINGS.md) và [s2.json](../../results/s2.json).
- Raw evidence: [matrix](../../results/s2/matrix.json), [scaling](../../results/s2/scale_w1_processes.json), [shard](../../results/s2/shard.json), [CPU policy](../../results/s2/autoscale_cpu_sim.json), [queue policy](../../results/s2/autoscale_queue_sim.json).
- Spawn chạy sạch; matrix đủ 12 ô; shard đúng 6.000/6.000; queue p95 2 s so với CPU 157 s.

### S3 — Thiết kế scale

- [design.yaml](../../submission/s3/design.yaml) và [DESIGN.md](../../submission/s3/DESIGN.md).
- Manifest: [API](../../submission/s3/manifests/01-api.yaml), [GPU inference](../../submission/s3/manifests/02-inference.yaml), [availability/quota](../../submission/s3/manifests/03-availability.yaml).
- Ứng dụng: ParcelVision phân loại ảnh kiện hàng cho 100 trạm, peak 3.000 rps, SLO p95 200 ms.
- `python run.py s3 check`: 19/19 kiểm tra đạt.

## 4. Quyết định kỹ thuật

Quyết định quan trọng nhất là scale GPU theo queue thay vì CPU. Worker IO-bound chỉ dùng khoảng 15% CPU ngay khi queue tăng, nên CPU policy không scale và tạo p95 wait 157 s. Queue policy nhìn backlog, capacity, worker starting và cooldown; p95 giảm còn 2 s, cost mô phỏng từ 30.183,8 xuống 395,0.

Con số có thể bảo vệ khi vấn đáp: `X_gpu=2.440,18 ảnh/s`. Nó là throughput tổng ở pass infer timed của `bench_amp_infer.json`, đơn vị ảnh/giây, batch 128 và AMP FP16 trên RTX 3050. Nếu tắt AMP hoặc giảm batch, throughput giảm; nếu đổi GPU cần benchmark lại, không mặc định giữ nguyên.

## 5. Khó khăn và cách xử lý

- Terminal Windows dùng cp1252 gây `UnicodeEncodeError`: chạy với `PYTHONUTF8=1`, không sửa CLI FROZEN.
- Wheel PyTorch mặc định là CPU: cài wheel chính thức `torch 2.15.0+cu132`, kiểm tra phép toán CUDA thật.
- `NUM_WORKERS=4` làm cold start tăng 14,2 s do `spawn`: giữ kết quả làm bằng chứng không cải thiện và trả code về 0 worker.
- Lambda không pickle được với process spawn: thay bằng adapter top-level; bảo vệ pool bằng `if __name__ == "__main__"`.
- `hash()` khác giữa process và shard theo depot gây lệch: dùng toàn parcel ID cùng SHA-256.

## 6. Tự đánh giá và sử dụng AI

- CP1: môi trường GPU/laptop và MSSV đầy đủ.
- CP2: baseline, profile, ba lượt tối ưu, một lượt không giúp ích, export đầy đủ.
- CP3: dự đoán trước matrix, spawn/process/async và Amdahl đầy đủ.
- CP4: shard đúng, hai autoscaler và export đầy đủ.
- CP5: thiết kế hai tier, sizing, chi phí, failure mode và ba manifest; checker 19/19.

Theo xác nhận của học viên rằng giảng viên cho phép AI thực hiện toàn bộ lab, Codex đã hỗ trợ cài môi trường, chạy phép đo, sửa code, phân tích số liệu, xây dựng thiết kế và soạn báo cáo. Tất cả số đo là kết quả lệnh chạy thật trên máy được ghi trong JSON; không chỉnh sửa tay JSON và không dùng fixture. Học viên chịu trách nhiệm đọc lại, hiểu và bảo vệ các quyết định khi vấn đáp.

`run.py grade` chỉ là điểm script công khai; phần nội dung và vấn đáp vẫn do TA chấm.

## 7. Tài liệu tham khảo

- Tài liệu và starter code đi kèm repo Lab 17.
- PyTorch Get Started: <https://pytorch.org/get-started/locally/>.
- Kubernetes documentation về Deployment, HPA, PDB và ResourceQuota: <https://kubernetes.io/docs/>.
