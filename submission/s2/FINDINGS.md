# S2 · Findings

Dự đoán được khóa ở commit `3e272c4` trước khi chạy matrix với 8 worker.

## Dự đoán và số đo

| Workload | Mode | Dự đoán | Đo được | Nhận xét |
|---|---|---:|---:|---|
| W1 Python thuần | threads | 0,90× | 1,09× | Gần tuần tự vì GIL; sai số/clock tạo mức nhỉnh nhẹ. |
| W1 Python thuần | processes | 5,50× | 2,63× | Dự đoán quá cao: spawn, IPC và phần tuần tự giới hạn hiệu quả. |
| W1 Python thuần | async | 1,00× | 1,06× | Đúng xu hướng: coroutine CPU vẫn chặn event loop. |
| W2 SHA-256 | threads | 5,00× | 5,71× | `hashlib` chạy C và nhả GIL, thread dùng nhiều lõi tốt. |
| W2 SHA-256 | processes | 4,00× | 2,51× | Process tốn spawn/IPC và chịu giới hạn băng thông bộ nhớ. |
| W2 SHA-256 | async | 1,00× | 1,00× | Đúng: CPU chạy trực tiếp trong event loop nên không song song. |
| W3 gọi IO | threads | 7,50× | 8,36× | Thread che thời gian chờ socket gần tuyến tính. |
| W3 gọi IO | processes | 5,00× | 5,82× | Có lợi nhưng overhead lớn hơn thread/async. |
| W3 gọi IO | async | 7,50× | 7,93× | Một event loop giữ tối đa 8 request in-flight hiệu quả. |

## Spawn, thứ tự và shard

`demo_spawn.py` đặt việc tạo pool trong `main()` và guard `if __name__ == "__main__"`, tránh process con import lại rồi tự tạo pool. `run_processes` dùng adapter top-level thay lambda để pickle được dưới `spawn`. `run_async` dùng semaphore giới hạn concurrency và `gather` giữ thứ tự kết quả.

Shard dùng toàn bộ parcel ID làm key và SHA-256 thay cho `hash()` ngẫu nhiên theo process. Kết quả 6.000/6.000 kiện được xử lý đúng một lần, không mất/trùng; phân bố 1.546/1.529/1.418/1.507, imbalance 1,03×.

## Amdahl

W1 process có speed-up lần lượt 1,00×, 1,76×, 2,42× và 2,91× tại 1/2/4/8 process. Fit `S(n)=1/(s+(1-s)/n)` cho `s≈0,240`. Nghĩa là khoảng 24% thời gian hiệu dụng không song song được hoặc bị overhead; trần lý thuyết khi số process tiến tới vô hạn chỉ khoảng `1/s≈4,17×`.

## Autoscaler

Hai policy dùng cùng trace seed 1190 và cold start 0,22 giây từ S1:

| Policy | p95 wait | Vi phạm SLO | Worker-seconds | Late task-seconds | Cost |
|---|---:|---:|---:|---:|---:|
| CPU | 157 s | 94,63% | 241 | 149.714 | 30.183,8 |
| Queue | 2 s | 0% | 395 | 0 | 395,0 |

CPU của worker IO-bound chỉ quanh 15%, nên policy CPU không scale dù queue dài. Policy queue ước lượng worker cho tải đang phục vụ cộng backlog cần xả trong một decision window, tính cả worker đang starting và giữ warm capacity ít nhất `max(30 s, cold start)` trước khi scale down. Nó dùng thêm 154 worker-seconds nhưng loại bỏ hoàn toàn late penalty, giảm cost khoảng 98,7%.
