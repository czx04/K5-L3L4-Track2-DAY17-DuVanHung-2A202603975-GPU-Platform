# OPTIMISE · S1 · Tesla T4

> Số liệu trong bảng lấy nguyên từ `results/s1/bench_*.json` và `profile_baseline_summary.json`.

## Bảng tổng hợp

| Tag | Commit | Train img/s | ×base | Loss tail | Infer img/s | ×base | p50 ms | p95 ms | Cold s | Agreement |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | c983ed3 | 662 | 1.00 | 1.887 | 1729 | 1.00 | 3.56 | 4.13 | 0.2 | 1.000 |
| gpu-preproc | 4228e5c | 1067 | 1.61 | 1.885 | 4007 | 2.32 | 3.49 | 4.65 | 0.2 | 0.999 |
| amp | 52cbe98 | 936 | 1.41 | 1.863 | 3811 | 2.20 | 3.76 | 4.10 | 0.2 | 0.995 |
| batch | f0fffba | 3949 | 5.97 | 1.728 | 19475 | 11.27 | 9.36 | 10.25 | 0.3 | 0.997 |

Profile baseline (median mỗi step): chờ dữ liệu **6.3 ms**, move+compute **17.7 ms**.
Lượt export: `batch` → `results/s1.json`.

## 1. gpu-preproc

- **Nút thắt thấy trước khi sửa:** Profile baseline cho thấy chờ dữ liệu **6,3 ms/step**, so với **17,7 ms** chuyển dữ liệu + tính toán; CPU tốn thời gian resize, đổi tensor, normalize và ghép batch.
- **Đổi gì:** Chuyển ảnh uint8 32×32 lên GPU rồi resize thành 64×64 và normalize theo batch, thay cho tiền xử lý từng ảnh trên CPU.
- **Trước → sau:** Train **662 → 1067 img/s**; infer **1729 → 4007 img/s**; p95 **4,13 → 4,65 ms**.
- **Vì sao:** Giảm công việc CPU và lượng dữ liệu truyền giúp throughput tăng. Theo `lab/s1/bench.py`, timer p95 bắt đầu sau H2D và chỉ bao quanh `infer_step`, còn throughput tính toàn vòng lặp gồm DataLoader/H2D/xử lý đầu ra. Preprocessing chuyển từ CPU ngoài timer vào `infer_step` trên GPU, nên throughput tăng vẫn có thể đi kèm p95 tăng; chưa có lặp đo để tách nhiễu.

## 2. amp — thay đổi KHÔNG giúp gì

- **Giả thuyết trước khi sửa:** FP16 tận dụng Tensor Cores trên T4, giảm bộ nhớ và thời gian tính toán.
- **Đổi gì:** Thêm `autocast(float16)` cho train/infer và `GradScaler` cho train; giữ batch 16.
- **Trước → sau:** So với gpu-preproc, train **1067 → 936 img/s**, infer **4007 → 3811 img/s**; p95 **4,65 → 4,10 ms**.
- **Vì sao không giúp:** Batch 16 có ít công việc mỗi lần gọi; overhead CPU, phát kernel, ép kiểu và GradScaler có thể lấn át lợi ích FP16. Đây là giả thuyết phù hợp số đo, chưa được xác nhận bằng profile AMP.

## 3. batch

- **Nút thắt thấy trước khi sửa:** Batch 16 có thể chưa tận dụng hết GPU, trong khi vẫn trả overhead cho từng step; tăng batch là cách kiểm chứng giả thuyết này.
- **Đổi gì:** Tăng batch train **16 → 128**, infer **16 → 256**, giữ GPU preprocessing và AMP.
- **Trước → sau:** So với AMP, train **936 → 3949 img/s**, infer **3811 → 19475 img/s**; so với baseline đạt **5,97×/11,27×**. p95 tăng **4,10 → 10,25 ms**.
- **Vì sao:** Batch lớn chia overhead cho nhiều ảnh và tăng mức song song, đổi lại tăng độ trễ mỗi batch và bộ nhớ. Loss tail **1,728 với 79 step** chưa chứng minh hội tụ tốt hơn vì số lần cập nhật và cửa sổ tính trung bình khác batch 16 (**625 step**).

## Câu hỏi tự kiểm (docs/s1-gpu.md)

- **Nếu chỉ được sửa một thứ:** Tôi chọn tăng batch nếu ưu tiên throughput và đủ bộ nhớ; đây là thay đổi cho mức tăng lớn nhất trong các lần thử.
- **Throughput tăng thì p95 tăng hay giảm; batch nào cho SLO 200 ms:** p95 có thể tăng hoặc giảm; lần tăng batch này làm p95 tăng. Infer batch **256** đạt p95 **10,25 ms**, dưới 200 ms trong benchmark; SLO đầu cuối còn phải tính thời gian chờ gom batch và truyền dữ liệu.
- **Cold start bao nhiêu giây, gồm những phần nào:** Cấu hình batch đo được **0,300142858 s**. Theo `bench.py`, timer gồm dựng model, nạp state vào model, prepare (chuyển device/compile nếu có), lấy/chuyển batch đầu, infer và đồng bộ GPU; đọc checkpoint từ đĩa và dựng loader nằm ngoài timer. Đây không phải cold start toàn bộ Python/CUDA từ trạng thái chưa khởi tạo.
