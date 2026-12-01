# FINDINGS · S2 · Du Văn Hùng · 2A202603975

> Phân tích có AI hỗ trợ biên soạn từ file kết quả trong repo; không tạo số đo mới và không sửa dự đoán. Học viên cần tự kiểm chứng theo [RULES.md](../../RULES.md).

## 1. Môi trường và dự đoán trước đo

Theo [local.json](../../results/local.json): macOS Darwin 25.3.0, arm64, Python 3.12.6, `cpu_count = 8`; đây là số CPU hệ điều hành báo, chưa đủ để kết luận có 8 core cùng hiệu năng. Matrix dùng `n_workers: 8` từ [predictions.yaml](predictions.yaml), commit **bac0b15**, trước commit số đo **7e65514**.

[matrix.json](../../results/s2/matrix.json) ghi `predictions_sha = f688492b5b21228c`, `predictions_mtime = 1796121151.743205`; thời điểm kết quả `1796121215.126985` muộn hơn khoảng **63,38 s**. Đây là bằng chứng lưu trước lần đo được ghi, không chứng minh độc lập chưa từng đo thử. File dự đoán được giữ nguyên.

## 2. Dự đoán so với số đo

Speedup = thời gian sequential / thời gian mode của cùng workload trong matrix. Mốc sequential: W1 **1,903235 s**, W2 **1,111162 s**, W3 **6,033274 s**. Có đủ **12/12 ô**: ba workload × bốn mode, không có ô lỗi.

| Workload | Mode | Dự đoán | Thời gian đo (s) | Speedup đo |
|---|---|---:|---:|---:|
| W1 | threads | 1.00× | 1.781800 | 1.068× |
| W1 | processes | 3.00× | 0.624917 | 3.046× |
| W1 | async | 1.00× | 1.788223 | 1.064× |
| W2 | threads | 3.00× | 0.228826 | 4.856× |
| W2 | processes | 2.00× | 0.376559 | 2.951× |
| W2 | async | 1.00× | 1.099674 | 1.010× |
| W3 | threads | 7.00× | 0.756156 | 7.979× |
| W3 | processes | 5.00× | 0.968247 | 6.231× |
| W3 | async | 7.50× | 0.778222 | 7.753× |

- **W1 — Python thuần:** Threads và async chỉ khoảng 1,07×, gần dự đoán 1×; chênh lệch nhỏ có thể do nhiễu/tần số CPU, chưa chứng minh tính song song. GIL ngăn nhiều thread thực thi Python bytecode đồng thời trong CPython thông thường. Processes đạt 3,05×, gần dự đoán 3×, nhưng không đạt 8× vì spawn, pickle, lịch CPU và overhead.
- **W2 — hashlib C:** Threads đạt **4,86×**, cao hơn dự đoán 3×; processes **2,95×**, cao hơn dự đoán 2× nhưng vẫn chậm hơn threads. Code gọi `h.update` với block 1 MiB; Python nhả GIL khi hash hơn 2047 byte mỗi lần, nên threads có thể thực sự tính song song. Process phải trả thêm chi phí interpreter/import/pickle; workload truyền seed nhỏ nên không được quy toàn bộ overhead cho sao chép 160 MiB qua IPC. Async **1,01×** vì tính toán C vẫn chạy đồng bộ trên thread event loop. [Tài liệu hashlib](https://docs.python.org/3/library/hashlib.html).
- **W3 — chờ I/O:** Threads **7,98×**, processes **6,23×**, async **7,75×**, đều tốt hơn dự đoán 7×/5×/7,5×. Trong 60 ms chờ mạng CPU có thể phục vụ việc khác; tối đa tám request cùng chờ giảm tổng thời gian. Threads hơi nhanh hơn async trong lần đo này; không kết luận async luôn nhanh nhất. Process có overhead lớn hơn hai cách còn lại.

## 3. Spawn, pickle và giữ thứ tự

[demo_spawn.py](../../lab/s2/demo_spawn.py) dùng `if __name__ == "__main__"` để process con import module mà không tạo pool lặp lại; giữ start method **spawn**. [run_processes](../../lab/s2/executors.py) truyền callable top-level có thể import/pickle được, thay lambda/closure, và dùng `map` giữ thứ tự đầu vào. `run_async` dùng `asyncio.Semaphore(n)` giới hạn concurrency và `asyncio.gather` giữ thứ tự kết quả.

## 4. Scaling W1 và fit Amdahl

Dữ liệu từ [scale_w1_processes.json](../../results/s2/scale_w1_processes.json). Dùng baseline **một process của cùng thí nghiệm scaling**, không lấy sequential ở matrix, để tính `S(n) = T(1)/T(n)`.

| n process | Thời gian (s) | S(n) đo | S(n) fit |
|---:|---:|---:|---:|
| 1 | 2,319792 | 1,000 | 1,000 |
| 2 | 1,047142 | 2,215 | 1,794 |
| 4 | 0,591422 | 3,922 | 2,977 |
| 8 | 0,574867 | 4,035 | 4,439 |

Fit bình phương tối thiểu trực tiếp trên speedup, ràng buộc `0 ≤ s ≤ 1`:

`argmin_s Σ [S_đo(n) − 1 / (s + (1−s)/n)]²`

Kết quả **s ≈ 0,11459**, tương đương **11,46% phần tuần tự hiệu dụng**, SSE ≈ **1,23465**. Với mô hình này, trần lý thuyết `1/s ≈ 8,73×`, nhưng không phải throughput được bảo đảm.

Fit không thật sát: S(2) = 2,215 vượt mức lý tưởng 2×, trong khi từ 4 lên 8 process chỉ nhanh thêm **2,88%**. Một lần chạy có thể chịu ảnh hưởng spawn/import, cache, turbo, core khác hiệu năng và lịch OS; overhead không cố định theo n nên s chỉ là tham số hiệu dụng, không phải phép đo vật lý chính xác tỷ lệ code tuần tự. Chọn 4 process là điểm hợp lý nếu cần tiết kiệm tài nguyên cho W1 này; đo lặp lại mới kết luận chắc hơn.

## 5. Sharding

[shard.json](../../results/s2/shard.json): **6000/6000 kiện xử lý đúng một lần**, **0 trùng**, **0 thiếu**. Bốn worker nhận lần lượt **1535, 1474, 1464, 1527** kiện; imbalance `1535 / 1500 = 1,0233 ≤ 1,25`. Wall time **0,941218 s**. Khóa chia dùng hash ổn định từ ID kiện, tránh hash ngẫu nhiên giữa process và tránh gom tất cả kiện cùng kho vào một worker.

## 6. Hai policy autoscale

Cùng replay seed **1969**, capacity **8 task/s/worker**, cold start lấy từ S1 **0,300142858 s**. Số liệu là mô phỏng bước **1 s**, không phải kết quả live Kubernetes.

| Chỉ số | CPU policy | Queue policy |
|---|---:|---:|
| Request phục vụ | 1901 | 1901 |
| p95 wait (s) | 154 | 0 |
| Tỷ lệ chờ quá SLO 2 s | 94,90% | 0% |
| Worker-seconds | 239 | 350 |
| Late-task-seconds | 145921 | 0 |
| Cost theo công thức lab | 29423,2 | 350 |
| Số lần thay đổi scale | 0 | 8 |

Nguồn: [CPU replay](../../results/s2/autoscale_cpu_sim.json), [queue replay](../../results/s2/autoscale_queue_sim.json), [công thức sim](../../lab/s2/sim.py).

Worker I/O bận hết vẫn chỉ dùng khoảng **15% CPU**, thấp hơn target **60%** của policy CPU nên policy này không scale lên; hàng đợi kéo dài đến khi drain hết. Queue policy dùng lượng việc, xu hướng tải, worker đang khởi động và khoảng ổn định scale-down, nên tăng tài nguyên kịp hơn trong replay này.

Queue policy dùng thêm **111 worker-seconds (+46,44%)**, đổi lại không có request vượt SLO. Theo công thức `worker_seconds + 0,2 × late_task_seconds`, cost giảm từ **29423,2 xuống 350**, khoảng **98,81%**. Đây là đơn vị chi phí quy ước của lab, không phải USD; ít worker-seconds không đồng nghĩa tổng cost thấp nếu khách phải chờ lâu.

Kết quả p95 = 0 là queue-wait theo độ phân giải 1 s, không có nghĩa request mất 0 s để xử lý. Cold start 0,3 s nhỏ hơn một bước replay, nên chưa chứng minh policy sẽ tốt ở cold start 10–40 s hay trace khác. Kết quả grade seed bổ sung là kiểm tra riêng, không sửa số đo replay này.

## 7. Nguồn và vai trò AI

Kết quả gốc nằm ở [results/s2.json](../../results/s2.json) và các JSON được dẫn ở trên. OpenAI Codex đã gợi ý dự đoán trước đo, hỗ trợ đọc code, tính speedup/fit Amdahl và biên soạn bản phân tích này; đây không phải bằng chứng học viên đã tự viết toàn bộ phần dự đoán/phân tích. Cần tự rà soát nội dung và đối chiếu phạm vi AI trong [RULES.md](../../RULES.md) trước khi nộp.
