# Nghiên cứu 04 — Độ trễ & xử lý thời gian thực trên edge

> **Pain point cốt lõi:** Chạy mô hình CV nặng trên phần cứng edge hạn chế (Jetson, NPU nhúng) buộc đánh đổi
> giữa **độ chính xác ↔ FPS ↔ công suất ↔ độ trễ**. Pipeline đa tầng (cảm biến→nhận thức→lập kế hoạch→hành động)
> đặc biệt nhạy với **độ trễ đuôi (p99/jitter)** vì độ trễ tích lũy qua các tầng — bùng phát gây phản ứng chậm và lỗi an toàn.

Phạm vi ảnh hưởng: AMR ⚠️⚠️⚠️ · Robot công nghiệp tốc độ cao ⚠️⚠️ · Robot dùng VLA/foundation model ⚠️⚠️⚠️

> ⭐ *Báo cáo này có findings kiểm chứng đối kháng 3-0 — độ tin cậy cao, nhiều số liệu đo thực.*

---

## 1. Mô tả pain point

- **Ràng buộc băng thông bộ nhớ (không phải số học):** Mô hình VLA tự hồi quy (OpenVLA-7B cần ~14GB FP16) **vượt** ngân sách SoC bộ nhớ hợp nhất như Jetson Orin NX 8GB → băng thông bộ nhớ là nút thắt chủ đạo.
- **Độ trễ đuôi (p99/jitter) quan trọng hơn trung bình:** pipeline robot nhạy với tail latency hơn hệ real-time thường vì độ trễ **tích lũy** qua các tầng; bùng phát → phản ứng chậm → lỗi an toàn ở robot tốc độ cao. *(Đây chính là pain point tiềm ẩn B5.)*
- **Đánh đổi quantization phi tuyến:** nén quá mạnh có thể **sụp đổ chính xác thảm khốc** tùy mô hình.

## 2. Nguyên nhân kỹ thuật & số liệu thực (đã kiểm chứng 3-0)

| Pain point | Số liệu | Nguồn |
|---|---|---|
| **Tail latency tích lũy** | Pipeline AV/robot nhạy p99 do "latency aggregation accumulating with bursts" → phản ứng chậm | COLA, UC San Diego (arXiv 2305.07147) |
| **VLA vượt ngân sách edge** | OpenVLA-7B ~14GB FP16 > Orin NX 8GB; sinh 1 action mất 0.33s trên A100 (3–5Hz) | arXiv 2603.16952, OpenVLA |
| **Sensor-to-actuation breakdown** | Quadruped CPU-only: trung vị 176ms/chu kỳ 400ms; **driver cảm biến VLP-16 ~84ms** (gần nửa critical path!) > tính toán CV | arXiv 2603.04470 (Missouri S&T) |
| **Quantization sụp đổ** | EfficientViT-SAM (L2/XL0/XL1) **mIoU về 0** ở FP16; NanoSAM ổn định. XNOR-Net: 32x nhỏ hơn, 58x nhanh nhưng AlexNet rớt ~12 điểm (56.6%→44.2%) | PMC12583037, XNOR-Net (arXiv 1603.05279) |

## 3. Các cách xử lý hiện đại (đã kiểm chứng)

### 3.1. Lượng tử hóa (quantization)
- **INT8 PTQ qua TensorRT:** ResNet-50 chỉ giảm **0.13%** top-1, ResNet-101 **+0.01%**; INT8 giảm **75%** bộ nhớ (4→1 byte). ✅ Gần như miễn phí cho CNN. ⚠️ **Phụ thuộc kiến trúc** — MobileNet v2 PTQ rớt tới **-8.2%**; phải benchmark từng model.
- **FP16 TensorRT:** NanoOWL patch16 từ 147.28ms → 39.15ms (**~3.76x**); DINOv2 600 → **>1500 FPS** (~3x).
- **4-bit VLA (Q4_K_M GGUF, distilled SmolVLM-256M):** chạy on-device AGX Orin, end-to-end ảnh→hành động **150.5ms (~6.6Hz)** trong ROS 2 → đủ chuyển từ open-loop (>1s, stop-and-go) sang **visuomotor vòng kín** (LiteVLA-Edge, arXiv 2603.03380). ⚠️ Preprint v1, demo closed-loop là mô phỏng.

### 3.2. Hardware accelerator / NPU
- **NPU edge ≤10W** vs GPU tới 200W cùng inference CV (arXiv 2511.15300).
- **Jetson T4000 (Blackwell):** 1,200 FP4 Sparse TFLOPs, 40–70W, ~2x AGX Orin; TensorRT Edge-LLM hỗ trợ FP8/NVFP4/INT4 (NVIDIA, 01/2026). ⚠️ Spec marketing, chưa benchmark độc lập.

### 3.3. Điều phối đánh đổi tốc-độ/chính-xác
- Trên AGX Orin: NanoOWL patch32 + EfficientViT-SAM-L0 FP16 đạt **47.51 FPS @ 84.64% mIoU** (cân bằng hấp dẫn nhất); cấu hình chính xác cao SAM-L1 FP32 đạt 91.60% mIoU nhưng chậm hơn (PMC12583037). → Đánh đổi **có thể điều phối** được để đạt real-time.

### 3.4. Offloading & kiến trúc thay thế
- **Computational offloading sang edge gateway:** giảm chất lượng/kích thước ảnh >1 bậc độ lớn **không** giảm độ chính xác odometry, còn tăng frame-rate — với gateway mạnh + link độ trễ thấp (Wi-Fi/5G) (MDPI JSAN 2025). ⚠️ Cloud offload thì "compromises latency".
- **Tránh CV nặng hoàn toàn:** stack điều hướng quadruped chạy **toàn bộ trên CPU Intel NUC** (40W, không GPU rời), trung vị 176ms — so với hệ GPU trước tới 425W (arXiv 2603.04470).

## 4. Câu hỏi mở (white-space)

- Ngân sách p99/jitter **chặt đến đâu cho robot công nghiệp tốc độ cao thật** (không phải AMR delivery/quadruped)? Kỹ thuật nào đáp ứng trong sản xuất?
- **Pruning & distillation** đóng góp định lượng bao nhiêu — bằng chứng confirmed yếu hơn nhiều so với quantization/TensorRT/NPU.
- Số liệu Jetson T4000 chuyển thành FPS/độ-trễ thực bao nhiêu khi có benchmark độc lập?
- Làm sao **dự đoán trước** model nào sẽ sụp đổ khi quantization mạnh, thay vì thử-sai?

## 5. Khuyến nghị thực tiễn (Pareto)

1. **Đo p99/jitter, không chỉ FPS trung bình** — đây là nơi lỗi an toàn ẩn náu (B5).
2. **INT8/FP16 TensorRT** là đòn bẩy rẻ nhất cho CNN; nhưng **benchmark từng model** vì đánh đổi phi tuyến.
3. **Đừng bỏ qua driver cảm biến** — có thể chiếm gần nửa critical path, không phải tính toán CV.
4. **Cân nhắc tránh CV nặng** nếu bài toán cho phép (LiDAR + CPU) để tiết kiệm điện/độ trễ.

## Nguồn tham khảo

- *COLA: Latency in Autonomous Pipelines* — https://arxiv.org/pdf/2305.07147
- *Embodied Foundation Models at the Edge* — https://arxiv.org/pdf/2603.16952
- *Open-vocab CV real-time on Jetson*, Frontiers Robotics 2025 — https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12583037/
- *Quant-Trim* (Carl Zeiss, EurIPS 2025) — https://arxiv.org/pdf/2511.15300
- *LiteVLA-Edge* — https://arxiv.org/pdf/2603.03380
- *CPU-only quadruped navigation* — https://arxiv.org/pdf/2603.04470
- *Quantization survey* (Liang et al.) — https://arxiv.org/pdf/2101.09671
- *Edge Computing in Robotics survey*, MDPI JSAN 2025 — https://www.mdpi.com/2224-2708/14/4/65
- *XNOR-Net* (ECCV 2016) — https://arxiv.org/pdf/1603.05279
- NVIDIA Jetson T4000 / JetPack 7.1 — https://developer.nvidia.com/blog/accelerate-ai-inference-for-edge-and-robotics-with-nvidia-jetson-t4000-and-nvidia-jetpack-7-1/

> *Ghi chú phương pháp: Findings kiểm chứng 3-0. 4 claim bị bác (vote 1-2, đã loại): tối ưu latency cụ thể COLA, tỉ lệ >70% compute SLAM, jitter std-dev LiteVLA, chi tiết core Jetson. Nhiều nguồn 2025-2026 còn là preprint; số T4000 là spec vendor. Đánh đổi INT8 "không đáng kể" chỉ đúng cho CNN/ResNet.*
