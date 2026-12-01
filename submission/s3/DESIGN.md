# ParcelVision · Scale phân loại ảnh kiện hàng cho 100 trạm

## 1. Ứng dụng và tải

Mỗi camera chụp một ảnh kiện, API xác thực/ghi metadata, đưa ảnh vào queue, GPU chạy ResNet-18 theo batch và trả nhãn tuyến chia chọn. Giả định 100 trạm × 30 ảnh/s tạo `λ_peak=3.000 rps`; trung bình bằng 1/3 peak. SLO end-to-end p95 là 200 ms để cơ cấu chia làn còn đủ thời gian phản ứng. Nếu số camera hoạt động đồng thời chỉ bằng 50%, replica peak có thể giảm theo cùng công thức.

## 2. Nút thắt và bằng chứng

Ingest là IO-bound; inference là GPU-bound. S1 đo RTX 3050 với AMP đạt 2.440,18 ảnh/s, batch 128, p95 32,45 ms và cold start 1,25 s. S2 cho thấy workload IO đạt 7,93× bằng async/8 concurrency, trong khi Python thuần chỉ đạt 2,91× với 8 process và phần tuần tự fit khoảng 24%. Vì vậy API dùng async, còn resize/normalize ưu tiên thư viện C/vectorized thay vì loop Python.

S2 cũng cho thấy CPU autoscaling thất bại với IO-bound: p95 wait 157 s; queue policy đạt 2 s. Tầng GPU vì thế scale theo queue depth/oldest message age, không theo CPU.

## 3. Sizing

| Tier | Công thức | Peak replicas | Little `L=λW` | Headroom `λT_cold` |
|---|---|---:|---:|---:|
| Ingest API | `ceil(3000/(500×0,7))` | 9 | `3000×0,015=45` | `3000×2=6.000` request |
| GPU inference | `ceil(3000/(2440,177×0,6))` | 3 | `3000×0,0324475=97,34` | `3000×1,251≈3.753` ảnh |

Một replica GPU chạy dedicated một NVIDIA L4 24 GB. ResNet-18 chỉ chiếm phần nhỏ VRAM; phần còn lại dành cho batch, CUDA context và headroom. Dedicated được chọn vì SLO ngắn và tránh nhiễu hiệu năng giữa tenant.

## 4. Kiến trúc

```mermaid
flowchart LR
  C[100 camera stations] --> LB[Load Balancer]
  LB --> API[Ingest API · 3–9 pods]
  API --> Q[(Durable image queue)]
  Q --> GPU[ResNet inference · 1–3 L4]
  GPU --> R[(Result store)]
  R --> PLC[Sorting controller]
  M[Prometheus] -. queue age/concurrency .-> API
  M -. queue depth/readiness .-> GPU
```

API là Deployment stateless, scale theo concurrency. GPU là Deployment có queue consumer, scale theo queue depth. Queue bền tách burst khỏi model và cho phép retry idempotent bằng parcel ID. Readiness chỉ trả 200 sau khi trọng số đã load và warm-up hoàn tất.

## 5. GPU và quota

Peak cần 3 L4, min 1. GPU dedicated ổn định hơn time-slicing/MPS cho p95; MIG không cần vì model nhỏ nhưng workload đã đủ giữ GPU bận ở peak. ResourceQuota giới hạn namespace tối đa 3 GPU. Nếu nhiều team dùng chung cluster, Kueue/ClusterQueue cấp nominal quota 3 GPU cho ParcelVision và preemption chỉ áp dụng cho batch job, không lấy GPU của serving.

## 6. Manifest

- `01-api.yaml`: API Deployment và Service.
- `02-inference.yaml`: GPU Deployment, Service và HPA theo external queue depth.
- `03-availability.yaml`: PDB và ResourceQuota GPU.

## 7. Khi hệ thống hỏng

1. Ảnh mờ/sai exposure: phát hiện bằng blur score và confidence thấp theo trạm; yêu cầu chụp lại, chuyển làn thủ công.
2. Pod đã Running nhưng model chưa load: readiness fail; Service không gửi traffic và rollout giữ pod cũ.
3. Burst vượt headroom 3.753 ảnh: queue age/p95 wait tăng; scale sớm, ưu tiên kiện SLA cao và backpressure camera.
4. Drift do mẫu bao bì mới: theo dõi phân bố class/operator override; canary, gán nhãn lại và rollback.

## 8. Chi phí và phương án rẻ hơn

Giả định L4 là 0,80 USD/GPU-giờ. Min 1 GPU cả ngày = 24 GPU-giờ; nếu peak 4 giờ với 3 GPU thì `20×1+4×3=32 GPU-giờ/ngày`, tương ứng 25,60 USD. Với trung bình 1.000 rps, có 86,4 triệu request/ngày; GPU cost xấp xỉ `25,6/86.400=0,00030 USD/1.000 request` (chưa gồm CPU, storage, network).

Phương án rẻ hơn là INT8/TensorRT hoặc time-slicing để giảm còn 1–2 GPU. Đổi lại cần hiệu chuẩn accuracy, kiểm tra agreement và chấp nhận p95 biến động do tenant khác. Với target utilization bảo thủ 60%, GPU thứ ba cần khi tải vượt `2×2440,177×0,6≈2.928 rps`; dưới mức đó chỉ cần hai GPU peak.
