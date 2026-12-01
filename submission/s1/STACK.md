# S1 · GPU stack

- Máy: Windows 11, AMD64, 12 logical CPU.
- GPU: NVIDIA GeForce RTX 3050, 8 GB, compute capability 8.6.
- Driver NVIDIA: 610.88.
- Python: 3.13.17.
- PyTorch: 2.15.0+cu132; CUDA runtime 13.2; cuDNN 9.2.6.
- Dữ liệu: CIFAR-10 rút thành 10.000 ảnh train và tập test theo `data/cifar10k.npz`.

Bằng chứng máy sinh nằm tại [`results/env.json`](../../results/env.json). GPU driver cho phép hệ điều hành giao tiếp với RTX 3050; CUDA runtime là lớp thực thi kernel mà wheel PyTorch mang theo; cuDNN cung cấp kernel tối ưu cho convolution của ResNet-18.

## Baseline

Baseline dùng batch train/infer 16 và `NUM_WORKERS=0`. Kết quả:

- Train: 668,06 ảnh/s, 14,97 giây/epoch.
- Infer: 1.107,72 ảnh/s; p95 13,55 ms/batch; cold start 0,22 giây.
- Prediction agreement với tham chiếu FP32: 1,000.

Profile đo median 4,57 ms chờ dữ liệu và 19,89 ms move+compute mỗi bước. Compute/batch overhead chiếm phần lớn hơn, nên ưu tiên tăng batch trước khi thêm data worker.
