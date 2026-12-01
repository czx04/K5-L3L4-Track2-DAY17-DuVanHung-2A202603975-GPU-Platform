# STACK · S1 · Colab T4

Nguồn: `results/env.json` (lệnh `python run.py check env` trên Colab, 2026-12-01).

## Chuỗi từ phần cứng đến framework

```
┌──────────────────────────────────────────────────────────────┐
│ Code của mình          lab/s1/pipeline.py (ResNet-18)        │
├──────────────────────────────────────────────────────────────┤
│ Framework              PyTorch 2.14.1+cu130 · torchvision    │
│                        Python 3.13.16                        │
├──────────────────────────────────────────────────────────────┤
│ Thư viện GPU           cuDNN 9.28.0 (92800) · cuBLAS         │
│ (đóng gói trong wheel) kernel conv/matmul đã biên dịch       │
├──────────────────────────────────────────────────────────────┤
│ CUDA runtime           13.0  (torch.version.cuda, wheel cu130)│
├──────────────────────────────────────────────────────────────┤
│ Driver NVIDIA          580.82.07  (hỗ trợ tối đa CUDA 13.0)   │
│                        libcuda (user mode) + kernel module    │
├──────────────────────────────────────────────────────────────┤
│ OS                     Linux 6.6.159+ (Colab VM, x86_64)      │
├──────────────────────────────────────────────────────────────┤
│ Phần cứng              Tesla T4 · Turing · sm_75              │
│                        15360 MiB VRAM · tensor core fp16/int8 │
│                        (không có tensor core bf16)            │
└──────────────────────────────────────────────────────────────┘
```

- `nvidia-smi` báo "CUDA Version: 13.0": đây là mức CUDA **tối đa driver hỗ trợ**, không phải bản CUDA đang dùng.
- `torch_cuda 13.0`: CUDA runtime **đóng gói trong wheel PyTorch**. Runtime 13.0 ≤ mức driver 13.0 nên chạy được.
- Compute capability `[7, 5]` = sm_75. Wheel phải chứa kernel biên dịch cho sm_75 (hoặc PTX dịch được cho sm_75).
- Hệ quả đo được ở S1: fp16 dùng được tensor core trên T4, bf16 thì không; vì vậy lượt `amp` dùng `float16`.

## Câu 1 · Wheel PyTorch build cho CUDA mới hơn mức driver hỗ trợ

**Lỗi gì:** `torch.cuda.is_available()` trả `False` kèm cảnh báo kiểu
`The NVIDIA driver on your system is too old (found version ...)`, hoặc khi gọi CUDA thì
`RuntimeError: CUDA driver version is insufficient for CUDA runtime version`
(mã lỗi `cudaErrorInsufficientDriver`).

**Ở tầng nào:** ranh giới **CUDA runtime ↔ driver**. Runtime trong wheel yêu cầu API của driver
mới hơn bản `libcuda` đang cài. Code, PyTorch và GPU đều không sai; driver quá cũ.
Sửa bằng cách nâng driver, hoặc cài wheel build cho CUDA cũ hơn (vd. `cu126` thay vì `cu130`).
Trong cùng một major version, CUDA có *minor-version compatibility* nên chênh lệch nhỏ đôi khi vẫn chạy;
nhảy major (12 → 13) thì bắt buộc driver đủ mới.

## Câu 2 · Image chỉ build cho `sm_90` chạy trên T4 (sm_75)

**Kết quả:** import và `is_available()` vẫn có thể thành công, nhưng PyTorch cảnh báo
`Tesla T4 with CUDA capability sm_75 is not compatible with the current PyTorch installation`,
và kernel đầu tiên chạy trên GPU sẽ lỗi
`CUDA error: no kernel image is available for execution on the device`.

**Vì sao:** binary (SASS) build cho sm_90 (Hopper) không chạy được trên kiến trúc cũ hơn.
PTX chỉ tương thích **tiến** (PTX `compute_75` JIT được lên sm_90), không tương thích lùi:
PTX `compute_90` không dịch xuống sm_75 được. Lỗi nằm ở tầng **kernel đã biên dịch trong
framework/thư viện ↔ phần cứng**. Driver và runtime không có lỗi.
Sửa bằng cách dùng image/wheel có `sm_75` trong `TORCH_CUDA_ARCH_LIST`, hoặc chạy trên GPU sm_90 (H100).
