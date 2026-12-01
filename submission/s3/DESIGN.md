# Trợ lý tra cứu quy trình nội bộ LogiX-VN

> Bản thiết kế có AI hỗ trợ biên soạn từ số liệu trong repo. Các giá trị sizing khớp [design.yaml](design.yaml); X, W và cold start của chatbot là giả định, chưa phải benchmark LLM. Nguồn thực nghiệm là [S1](../../results/s1.json) và [S2](../../results/s2.json). Học viên cần tự kiểm chứng và giải thích nội dung theo [RULES.md](../../RULES.md).

## 1. Ứng dụng và tải

Ứng dụng giúp nhân viên tra cứu quy trình, chính sách và SOP kho vận; mỗi câu trả lời phải có trích dẫn tài liệu và ngày cập nhật. Quy mô tăng từ 100 người thử nghiệm lên **10 000 nhân viên**, tương đương **100×**.

Giả sử mỗi người hỏi 10 câu/ngày, tổng tải là **100 000 request/ngày**. Trong 8 giờ làm việc, λ trung bình = 100 000 / 28 800 ≈ **3,47 req/s**. Hệ số peak/trung bình bằng 3 cho khoảng **10,42 req/s**; thiết kế dùng **10 req/s làm mốc gần đúng**, không gọi đây là làm tròn lên. Tính lại với 10,42 req/s vẫn cho cùng số replica ở mục 3.

SLO là **p95 TTFT ≤ 2000 ms**, tính từ lúc API nhận câu hỏi đến khi gửi token nội dung đầu tiên. Đây là độ trễ ra chữ đầu tiên; thời gian hoàn tất câu trả lời dự kiến khoảng 6–6,5 s. Prompt sau RAG, gồm lịch sử và system prompt, dự kiến trung bình khoảng 2000 token; câu trả lời dự kiến 250 token. Manifest API đặt trần input 3000 token, vLLM đặt trần tổng sequence 4096 token; ứng dụng phải đặt thêm giới hạn output 250 token.

## 2. Nút thắt nằm ở đâu, và bạn biết bằng cách nào

Nút thắt dự kiến là tầng **LLM GPU**: mỗi replica chỉ đạt giả định 2 req/s, còn chat-api và retrieval đạt lần lượt 8 và 10 req/s. Cần load test với đúng phân bố độ dài prompt/output để xác nhận throughput và TTFT, đồng thời theo dõi hàng đợi, prefill, decode và KV cache.

S1 cho thấy tăng batch làm infer throughput tăng **1729 → 19475 img/s**, nhưng p95 tăng **4,13 → 10,25 ms**. Điều này minh họa đánh đổi throughput–latency và là động lực thử continuous batching cho LLM; mức tăng của ResNet không chuyển trực tiếp thành mức tăng của LLM, và cấu hình S1 cuối còn gồm GPU preprocessing và AMP.

S2 tại [matrix.json](../../results/s2/matrix.json) cho W3 async tăng tốc **7,75×** với 8 worker; policy CPU có p95 chờ **154 s**, còn policy queue là **0 s**, theo [cpu](../../results/s2/autoscale_cpu_sim.json) và [queue](../../results/s2/autoscale_queue_sim.json). Vì vậy dùng async cho kết nối chờ I/O, và dùng hàng đợi cùng số request đang chạy để scale LLM. CPU usage không phản ánh trực tiếp mức bận của GPU. Kết quả replay có cold start **0,300142858 s** và bước thời gian 1 s, chưa chứng minh policy sẽ giữ SLO khi LLM thật khởi động mất 90 s.

## 3. Sizing

Mọi request đều đi qua cả ba tầng nên **share = 1**. Với X là throughput một replica, dùng công thức:

`replicas = ceil(λ × share / (X × ρ))`

- **chat-api — I/O-bound:** X = 8 req/s, ρ = 0,6 ⇒ ceil(10 / 4,8) = **3 replica peak**, tối thiểu **2**. W trung bình = 6,5 s ⇒ L = λW = **65 request đang xử lý** toàn tầng. Mục tiêu khoảng **31,2 kết nối/replica** tại mức sử dụng thiết kế; scale theo số request streaming đang hoạt động. Cold start giả định **10 s**.
- **retrieval — CPU-bound:** X = 10 req/s/replica với 1 vCPU, ρ = 0,7 ⇒ ceil(10 / 7) = **2 replica peak**, tối thiểu **1**. W trung bình = 0,15 s ⇒ L = **1,5 request** toàn tầng. Scale theo CPU mục tiêu **70%**. Cold start giả định **20 s**; vector DB được coi là dịch vụ lưu trữ riêng, không nằm trong hai pod stateless này.
- **llm — GPU-bound:** X = 2 req/s/GPU, ρ = 0,7 ⇒ ceil(10 / 1,4) = **8 replica peak**, tối thiểu **1 ngoài giờ**. W trung bình = 6 s ⇒ L = **60 request** toàn tầng, khoảng 7,5 request/replica khi có 8 replica. Scale theo queue depth, kèm số request đang chạy để tránh scale xuống khi GPU vẫn phục vụ streaming. Cold start giả định **90 s**.

W trong Little’s Law phải là giá trị trung bình, không thay bằng p95. Mức tối thiểu 1 GPU chỉ dành cho tải thấp ngoài giờ; tải trung bình trong giờ làm việc cần ceil(3,47 / 1,4) = **3 GPU**. Công thức capacity chưa chứng minh p95 TTFT đạt SLO; phải kiểm tra bằng load test đầu cuối.

Trong 90 s khởi động, **10 × 90 = 900 request sẽ đến**. Backlog phát sinh gần đúng là `max(0, λ − capacity đang sẵn sàng) × 90`, không mặc định bằng 900. Ví dụ chỉ có 1 GPU với capacity thiết kế 1,4 req/s thì backlog có thể tăng khoảng **774 request**, nên cần prewarm trước giờ cao điểm.

## 4. Kiến trúc (vẽ đi)

```mermaid
flowchart TD
    U[Nhân viên nội bộ] --> G[Ingress / SSO / rate limit]
    G --> A[chat-api async · 2–3 replica]
    A --> R[retrieval CPU · 1–2 replica]
    R --> V[(Vector DB · lưu bền)]
    V --> R
    R -->|Đoạn trích đã lọc quyền| A
    A --> Q[Admission / routing · hàng đợi có giới hạn]
    Q --> L[vLLM · 1–8 replica · 1 L4 / replica]
    L -->|Token streaming| A
    A -->|SSE + trích dẫn| U
    D[(SOP / chính sách gốc)] --> J[Job ingest / reindex theo phiên bản]
    J --> V
    A -.-> M[Prometheus / dashboard / cảnh báo TTFT]
    R -.-> M
    L -.-> M
    M -.-> H[HPA + lịch prewarm]
    H -.-> A
    H -.-> R
    H -.-> L
```

Chat-api xác thực người dùng, gọi retrieval, dựng prompt và chuyển tiếp token qua SSE. Retrieval lọc tài liệu theo quyền truy cập ngay khi tìm kiếm; LLM chỉ nhận các đoạn người dùng được phép xem. Không có nguồn phù hợp thì bot thông báo chưa đủ thông tin.

Lịch trong manifest giữ floor **3 GPU từ 8:45 đến 18:00 ngày làm việc**, nâng floor **8 GPU từ 8:45–10:00 và 12:45–14:00**, múi giờ Việt Nam. Cần làm nóng cả node GPU và model, chỉ nhận traffic sau readiness. Route theo mức bận của replica để tránh dồn streaming vào một pod. SSO và admission là phần ứng dụng dự kiến; chưa có deployment thực tế xác nhận các cơ chế này.

## 5. GPU: loại nào, bao nhiêu, chia sẻ thế nào

Chọn **NVIDIA L4 24 GB**, mỗi pod vLLM dùng độc quyền **1 GPU**, không tensor-parallel cho model 8B. Manifest nạp model gốc Llama-3.1-8B với `--quantization=fp8`, tức quantize online bằng vLLM v0.6.3; giả định KV cache vẫn ở FP16/BF16. Khi khởi động, vLLM phải nạp trọng số ở độ chính xác gốc trước khi quantize, nên peak VRAM lúc load có thể cao hơn dự toán trạng thái chạy FP8. [Tài liệu FP8 v0.6.3](https://docs.vllm.ai/en/v0.6.3/quantization/fp8.html).

Ước tính VRAM: trọng số FP8 khoảng **8 GB**; KV cache khoảng **128 KiB/token**, tương đương **281,25 MiB/request** tại 2250 token. Với 16 request đồng thời, KV cache khoảng **4,39 GiB**; cộng khoảng **1,5 GB** bộ nhớ phụ cho tổng gần **14–15 GB**. Đây là dự toán, phải đo thêm CUDA graphs, workspace, metadata và cách vLLM cấp phát cache. Ở trần 4096 token/sequence của manifest, riêng KV cache cho 16 sequence có thể lên **8 GiB**, nên ngân sách typical 14–15 GB không phải mức sử dụng tối đa. Giới hạn 16 sequence là cấu hình ban đầu, chưa phải concurrency được bảo đảm đạt SLO.

Mức 128 KiB/token giả định 32 layer, 8 KV head, head dimension 128 và 2 byte/phần tử: `2 × 32 × 8 × 128 × 2`. FP8 cho trọng số không tự động làm KV cache thành FP8; cần đối chiếu cấu hình checkpoint thực tế.

**L4 không hỗ trợ MIG**, vì vậy thiết kế không dùng MIG. Nhiều request chia sẻ cùng model qua continuous batching trong một vLLM engine; chưa dùng time-slicing giữa nhiều pod để tránh tranh chấp tài nguyên và nhân bản trọng số. [Nguồn NVIDIA](https://images.nvidia.com/data-center/technical-brief-gpu-positioning-virtualized-compute-and-graphics-workloads.pdf).

Nếu nhiều team dùng chung cluster, đặt ResourceQuota tối đa **8 GPU phục vụ** cho namespace (tối đa **9** khi cho phép rolling surge); dùng Kueue cho batch reindex/evaluation để tránh tranh quota với dịch vụ online. Đây là đề xuất quản trị, chưa có manifest quota/Kueue.

Cold start LLM **90 s** là giả định gồm chuẩn bị image/model, khởi tạo runtime CUDA, nạp trọng số và warmup; thời gian tạo node hoặc tải từ xa có thể làm tổng thời gian dài hơn. Đọc [bench.py](../../lab/s1/bench.py) xác nhận S1 đo **0,300142858 s** từ dựng model, nạp state vào model, `prepare_for_inference`, lấy/chuyển batch đầu, chạy infer và đồng bộ GPU. Đọc checkpoint từ đĩa, dựng loader, chọn device và lần đồng bộ trước timer nằm ngoài phép đo; đây không phải cold start toàn bộ process hay node.

## 6. Manifest (đặt trong manifests/)

Có đúng **3 file** cho hai tầng quan trọng nhất, theo yêu cầu 2–4 file:

- [chat-api.yaml](manifests/chat-api.yaml): Deployment ban đầu 2 pod, Service và KEDA ScaledObject 2–3 replica. Scale theo tổng kết nối đang hoạt động, ngưỡng **31** gần với `8 × 0,6 × 6,5 = 31,2` kết nối/replica. Spread theo zone là best-effort (`ScheduleAnyway`), không bảo đảm chắc chắn hai zone.
- [llm-vllm.yaml](manifests/llm-vllm.yaml): Deployment vLLM **v0.6.3**, Service và PodDisruptionBudget. Mỗi pod yêu cầu số nguyên `nvidia.com/gpu: 1`, node L4, startup probe tối đa 300 s và readiness qua `/health` khi engine đã sẵn sàng; model length tối đa 4096 token, tối đa 16 sequence. `maxSurge: 1` khi rolling update có thể cần GPU thứ 9 tạm thời.
- [llm-scaledobject.yaml](manifests/llm-scaledobject.yaml): KEDA 1–8 replica, poll 5 s, scale-down có cửa sổ ổn định 300 s. Query cộng request **waiting + running**, target **8,4/replica** theo `2 × 0,7 × 6`; đây là tín hiệu outstanding work có chứa queue depth. Cron đặt floor 3 trong giờ làm việc và floor 8 trước hai peak.

Đây là manifest thiết kế, **chưa apply lên Kubernetes**. Phải cung cấp namespace, KEDA, Prometheus và scrape labels, device plugin/node pool L4, image API, secret `hf-token` và PVC `llm-model-cache` phù hợp truy cập đa node. Retrieval và vector DB chưa có manifest trong bộ ba file này; chúng là dependency phải triển khai riêng. Phiên bản vLLM/FP8 và quyền tải checkpoint phải được kiểm thử trên L4 trước khi vận hành.

## 7. Khi nó hỏng

1. **SOP đã đổi nhưng chỉ mục còn cũ:** Bot có thể trích đúng một tài liệu lỗi thời. Phát hiện bằng chênh lệch phiên bản/hash giữa nguồn và index, độ trễ ingest và phản hồi người dùng; similarity cao vẫn có thể là tài liệu cũ. Reindex theo phiên bản, đổi index sau khi kiểm tra và hiển thị ngày cập nhật trong trích dẫn.
2. **KV cache chịu áp lực vì prompt dài:** Theo dõi metric cache và preemption đúng với vLLM **v0.6.3** đã pin (manifest dùng tên `vllm:gpu_cache_usage_perc`), cùng TTFT. Giới hạn input, output và top-k; kiểm tra đơn vị/range của metric trên `/metrics` trước khi đặt ngưỡng. Bản vLLM mới có tên `kv_cache_usage_perc`, vì vậy không đổi tên metric trong alert nếu chưa nâng phiên bản. [Nguồn vLLM](https://docs.vllm.ai/en/stable/design/metrics/).
3. **Bão request sáng thứ Hai:** Theo dõi số request chờ, thời gian chờ và p95 TTFT đầu cuối. Prewarm trước peak, đặt deadline và giới hạn hàng đợi; khi hết khả năng tiếp nhận thì trả **429 kèm Retry-After** trước khi mở stream. Nếu một GPU hỏng ở peak, 7 GPU còn 9,8 req/s theo capacity thiết kế; muốn chịu mất một GPU mà vẫn giữ mức này cần replica dự phòng thứ 9 và ngân sách tương ứng.

## 8. Chi phí và một phương án rẻ hơn

Dùng **0,71 USD/GPU-giờ làm đơn giá giả định**, không coi là báo giá L4 hiện hành. Giá thực tế tùy nhà cung cấp, vùng, loại VM và cam kết; CPU, RAM, vector DB, storage, network và control plane phải tính riêng. [Tham khảo cách niêm yết giá GPU của Google Cloud](https://cloud.google.com/products/compute/gpus-pricing?hl=en).

- Giữ 1 GPU suốt ngày: **24 GPU-giờ × 0,71 = 17,04 USD/ngày**; mức này không đủ cho tải giờ làm việc.
- Giữ 8 GPU suốt ngày: **192 GPU-giờ × 0,71 = 136,32 USD/ngày**.
- Kịch bản autoscale minh họa: **16 giờ × 1 GPU + 6 giờ × 3 GPU + 2 giờ × 8 GPU = 50 GPU-giờ/ngày**. Chi phí GPU là **35,50 USD/ngày**, tương đương **0,355 USD/1000 request** tại 100 000 request/ngày. Đây là kịch bản ngân sách lý tưởng. Lịch cron thực tế trong manifest giữ floor 1 trong 14,75 giờ, floor 3 trong 6,75 giờ và floor 8 trong 2,5 giờ: tổng **55 GPU-giờ/ngày làm việc**, hay **39,05 USD/ngày ≈ 0,3905 USD/1000 request**, chưa cộng scale-down và node nhàn rỗi. Đã cập nhật `design.yaml` dùng **55 GPU-giờ/ngày làm việc** và **0,3905 USD/1000 request** để khớp lịch cron; mức 0,355 là phương án ngân sách lý tưởng trước phần prewarm bổ sung.

Phương án rẻ hơn là thử model khoảng **3B** đã đánh giá tốt trên tiếng Việt và SOP nội bộ, kết hợp cache cho câu hỏi lặp lại. Model nhỏ có thể giảm VRAM và số GPU cần thiết, nhưng phải benchmark lại X, TTFT, độ đúng và chất lượng trích dẫn trước khi chốt sizing. Không dùng MIG như phương án tiết kiệm trên L4.
