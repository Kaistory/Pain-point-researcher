# Nghiên cứu 01 — Ánh sáng & điều kiện môi trường thay đổi

> **Pain point cốt lõi:** Hệ thống thị giác máy tính (CV) của robot giả định điều kiện ánh sáng ổn định,
> nhưng thực tế ánh sáng biến đổi liên tục (nắng/bóng đổ, phản chiếu, thiếu sáng, thời tiết) phá vỡ
> giả định đó và làm sụt giảm nghiêm trọng độ chính xác nhận diện, định vị và bám vật.
> Đây là pain point xuất hiện ở **hầu hết** ứng dụng robot dùng camera — đặc biệt robot ngoài trời và nông nghiệp.

Phạm vi ảnh hưởng: Robot công nghiệp ⚠️ · AMR ⚠️⚠️ · Robot dịch vụ/nông nghiệp ⚠️⚠️⚠️

---

## 1. Mô tả pain point

Camera là cảm biến **thụ động** — nó đo ánh sáng phản xạ từ vật thể, nên mọi thay đổi về cường độ, hướng,
quang phổ của nguồn sáng đều làm thay đổi giá trị pixel mà mô hình CV nhận được. Các biểu hiện thực tế:

- **Biến đổi ánh sáng trong ngày / ngoài trời:** cùng một vị trí trông rất khác lúc 7h sáng, giữa trưa, hoàng hôn.
- **Bóng đổ & phản chiếu (specular highlights):** tạo cạnh giả, che mất đặc trưng thật.
- **Thiếu sáng (low-light):** nhiễu tăng, độ tương phản giảm, đặc trưng vật thể bị "chìm".
- **Dải tương phản cao (HDR):** vùng vừa quá sáng vừa quá tối trong cùng khung hình (ví dụ cửa nhà kho mở ra ngoài nắng).
- **Thời tiết bất lợi:** sương mù, mưa, tuyết, bụi gây nhiễu và domain shift.

## 2. Nguyên nhân kỹ thuật

| Nguyên nhân | Giải thích | Nguồn |
|---|---|---|
| **Vi phạm giả định "độ sáng bất biến" (brightness constancy)** | Visual odometry/feature tracking giả định độ sáng của một điểm không đổi giữa các khung hình; ánh sáng thay đổi phá vỡ giả định này → mất khả năng bám điểm đặc trưng | arXiv 1707.01274 |
| **Đặc trưng "bất biến" thực ra không bất biến với ánh sáng** | Đặc trưng như SIFT không thực sự bất biến với biến đổi ánh sáng ngoài trời, vì thay đổi quang phổ/hướng nguồn sáng không đơn thuần là phép co giãn đồng đều mức xám | Oxford Robotics (Maddern, ICRA 2014) |
| **Auto-exposure (AE) tiêu chuẩn không tối ưu cho robot** | Mục tiêu giữ mức sáng trung bình ~50% là chưa tối ưu cho thị giác robot; thiếu sáng buộc phơi sáng dài/gain cao → giảm FPS và tăng nhiễu | NightHawk, arXiv 2506.06394 |
| **Domain shift do ánh sáng** | Mô hình học trên một điều kiện sáng hoạt động kém ở điều kiện khác (lab vs nắng tự nhiên), đặc biệt với ảnh siêu phổ nông nghiệp | arXiv 2510.04864 (LISA) |
| **Chiếu sáng chủ động cũng gây tác dụng phụ** | Đèn gắn trên robot trong môi trường tối tạo phản chiếu gương, cháy sáng cục bộ và tăng tiêu thụ điện | NightHawk, arXiv 2506.06394 |

## 3. Mức độ ảnh hưởng theo nhóm robot (số liệu thực)

**Nhận diện vật thể (object detection):**
- Mô hình detection chuẩn rớt xuống **30–60% hiệu năng gốc** trên ảnh bị nhiễu/thời tiết (arXiv 1907.07484).
- Detector tốt nhất được thử (YOLOv11) chỉ đạt **81.9% accuracy nhưng precision 0.247** trên tập low-light ExDark → tỉ lệ báo nhầm rất cao (Springer s42452-025-08051-5).
- YOLOv8m: mAP@0.5 rớt từ **0.712 → 0.639** dưới nhiễu Gaussian + blur (Nature s41598-025-28737-5).

**Bám vật (tracking) — quan trọng cho AMR & robot dịch vụ:**
- Transformer tracker SOTA: AUC rớt từ **79.30% → 73.86%** khi nhiễu tăng từ 0 → 40 (PMC11244102).
- Giảm độ sáng (gamma 1 → 0.3): AUC/precision rớt **6–10%** (PMC11244102).

**Định vị (localization) — quan trọng cho AMR ngoài trời:**
- Biến đổi ánh sáng làm suy giảm chất lượng ảnh → hỏng định vị bằng camera, buộc phải điều khiển phơi sáng thời gian thực (Springer/ACM s10514-022-10036-x).

**Nông nghiệp & robot ngoài trời (chịu ảnh hưởng nặng nhất):**
- Ánh sáng biến thiên gây domain shift là rào cản lớn cho ảnh siêu phổ (HSI) trong canh tác — mô hình chạy giữa ánh sáng lab và nắng tự nhiên các thời điểm khác nhau bị giảm mạnh độ tổng quát (arXiv 2510.04864).

## 4. Các cách xử lý hiện đại

### 4.1. Tiền xử lý & biến đổi ảnh bất biến ánh sáng
- **Illumination-invariant transform (Oxford):** chỉ cần 1 tham số lấy từ datasheet cảm biến, loại bỏ gần hết biến thiên do nắng/hướng/quang phổ/bóng trong chu kỳ 24h. ✅ Rẻ, real-time. ⚠️ Giả định nguồn sáng "vật đen" — **thất bại với đèn natri/LED nhân tạo ban đêm** (lúc đó ảnh RGB thô lại ổn định hơn).

### 4.2. Điều khiển phơi sáng/chiếu sáng chủ động
- **Auto-exposure tối ưu cho robot + chiếu sáng chủ động (NightHawk):** kiểm chứng thực địa trong cống ngầm 66m dưới kênh Erie trên robot Spot (Boston Dynamics) → cải thiện phát hiện & ghép đặc trưng **47–197%**. ✅ Hiệu quả nơi cực tối. ⚠️ Tốn điện, gây phản chiếu nếu không kiểm soát.
- **Camera HDR:** chụp nhiều mức phơi sáng rồi gộp, xử lý cảnh tương phản cao (cửa kho ra nắng). ✅ Giải quyết HDR. ⚠️ Có thể tạo ảnh giả (ghosting) với vật chuyển động nhanh.

### 4.3. Domain adaptation & học sâu
- **Zero-shot day-night domain adaptation:** tổng quát detector từ điều kiện đủ sáng sang thiếu sáng **không cần dữ liệu low-light thật** (arXiv 2312.01220). ✅ Tiết kiệm annotation. ⚠️ Vẫn kém hơn huấn luyện có dữ liệu thật.
- **Light-Invariant Spectral Autoencoder (LISA):** khung domain-adversarial học đặc trưng bất biến ánh sáng từ dữ liệu chưa hiệu chỉnh → cải thiện độ tổng quát **>20%** (arXiv 2510.04864).
- **Domain randomization / augmentation:** YOLO tăng độ bền nhờ augmentation, trong khi Faster R-CNN 2 giai đoạn bị ảnh hưởng nặng hơn nếu không có domain adaptation (Nature s41598-025-28737-5).

### 4.4. Khai thác thời gian & đa cảm biến
- **Thông tin thời gian (temporal):** tận dụng chuỗi khung hình cải thiện đáng kể độ bền với nhiễu (arXiv 2405.17426).
- **Pre-training + biến đổi BEV không phụ thuộc depth:** tăng độ bền với dữ liệu OOD (ánh sáng/thời tiết bất lợi) (arXiv 2405.17426).
- **Multi-modal sensing:** kết hợp camera với LiDAR/thermal/radar để bù khi camera "mù" vì ánh sáng (xem [Nghiên cứu 09](09-depth-3d-vision.md)).

## 5. Khuyến nghị thực tiễn (Pareto)

1. **Robot công nghiệp:** kiểm soát ánh sáng môi trường (đèn cố định, hộp che) là giải pháp rẻ và hiệu quả nhất; không có "setup ánh sáng hoàn hảo" nên thiết kế theo vật thể cụ thể.
2. **AMR trong nhà:** illumination-invariant + điều khiển phơi sáng + temporal fusion.
3. **Robot ngoài trời/nông nghiệp:** bắt buộc domain adaptation + HDR + đa cảm biến; coi domain shift do ánh sáng là rủi ro thiết kế chính.

## Nguồn tham khảo

- Maddern et al., *Illumination Invariant Imaging*, ICRA 2014 — https://www.robots.ox.ac.uk/~mobile/Papers/2014ICRA_maddern.pdf
- *Challenges in Visual Odometry* — https://arxiv.org/pdf/1707.01274
- *Automated Camera-Exposure Control for Robust Localization*, Autonomous Robots — https://dl.acm.org/doi/abs/10.1007/s10514-022-10036-x
- *NightHawk: Active Illumination + Exposure Control* — https://arxiv.org/pdf/2506.06394
- *LISA: Light-Invariant Spectral Autoencoder* (nông nghiệp/HSI) — https://arxiv.org/pdf/2510.04864
- *Benchmarking Robustness of Object Detection (image corruptions)* — https://arxiv.org/pdf/1907.07484
- *Zero-shot Day-Night Domain Adaptation* — https://arxiv.org/pdf/2312.01220
- *Low-light Object Detection survey* — https://link.springer.com/article/10.1007/s42452-025-08051-5
- *Adverse Weather & Object Detection*, Scientific Reports — https://www.nature.com/articles/s41598-025-28737-5
- *Robustness via Temporal & BEV* — https://arxiv.org/pdf/2405.17426
- *Low-light Object Tracking* — https://pmc.ncbi.nlm.nih.gov/articles/PMC11244102/
- Robotiq, *Robot Vision Lighting* — https://blog.robotiq.com/robot-vision-lighting-why-theres-no-perfect-setup
- e-con Systems, *HDR Cameras in Embedded Vision* — https://www.e-consystems.com/blog/camera/applications/why-are-hdr-cameras-important-and-what-are-their-major-embedded-vision-use-cases/

> *Ghi chú phương pháp: Các claim trên được trích xuất từ nguồn sơ cấp đã fetch thành công trong quá trình deep-research. Bước kiểm chứng đối kháng (adversarial verify) bị gián đoạn do rate-limit API, nên độ tin cậy dựa trên chất lượng nguồn gốc (phần lớn là primary: arXiv, Nature, Springer, Oxford Robotics) thay vì vote kiểm chứng.*
