# Nghiên cứu 02 — Bin picking & ước lượng tư thế 6D

> **Pain point cốt lõi:** Gắp vật ngẫu nhiên trong thùng (bin picking) đòi hỏi ước lượng tư thế 6D chính xác,
> nhưng vật công nghiệp thật (kim loại, không kết cấu, đối xứng, trong suốt, phản chiếu) trong cảnh chồng lấp
> phá vỡ cả phương pháp dựa RGB lẫn dựa độ sâu. Mô hình SOTA "bão hòa" trên benchmark đồ gia dụng nhưng
> **suy giảm mạnh** trên dữ liệu công nghiệp thật.

Phạm vi ảnh hưởng: Robot công nghiệp gắp-thả ⚠️⚠️⚠️ · Logistics ⚠️⚠️⚠️ · AMR ⚠️ · Dịch vụ ⚠️

> ⭐ *Báo cáo này có 8 findings được kiểm chứng đối kháng thành công (vote 3-0) — độ tin cậy cao.*

---

## 1. Mô tả pain point — 4 thuộc tính vật thể gây gãy

CV cho bin-picking thất bại chủ yếu trên 4 thuộc tính đan xen (theo tài liệu peer-reviewed):

1. **Vật không kết cấu (textureless):** linh kiện điện, chi tiết kim loại → thiếu màu/kết cấu, RGB không có keypoint ổn định.
2. **Bề mặt kim loại phản chiếu/bóng (specular):** làm hỏng độ sâu RGB-D → point cloud vỡ vụn hoặc mất.
3. **Vật trong suốt:** khúc xạ + phản xạ gương → 2 loại lỗi độ sâu (mất độ sâu & độ sâu nền giả).
4. **Chồng lấp & che khuất nặng (clutter/occlusion):** vật xếp ngẫu nhiên trong thùng cộng dồn tất cả lỗi trên.

## 2. Nguyên nhân kỹ thuật (đã kiểm chứng)

| Pain point | Cơ chế | Bằng chứng/Benchmark | Nguồn |
|---|---|---|---|
| **Textureless** | Thiếu màu/kết cấu → RGB feature-based mất keypoint ổn định | Benchmark T-LESS (30 vật điện không kết cấu/màu) | IJCV 2025, MDPI Sensors 2024 |
| **Phản chiếu/kim loại** | Ánh sáng phản xạ tán xạ khó lường → multipath, structured-light sai → point cloud vỡ/mất | "fragmented depth images" | MDPI Sensors 2024, IJPEM 2026, GAA-TSO |
| **Trong suốt** | Type I: mất độ sâu do phản xạ gương; Type II: độ sâu nền giả do khúc xạ → méo hình học 3D, giảm mạnh độ chính xác pose | ClearGrasp, ClearPose, TransNet | MDPI Sensors 2020 (PMC7729467), ClearGrasp ICRA 2020 |
| **Clutter/Occlusion** | Vật xếp ngẫu nhiên che lẫn nhau | Dataset IC-BIN (CVPR 2016), XYZ-IBD | IJCV 2025, Pickalo |
| **Gap benchmark vs thực tế** | Vật gia dụng giàu texture/ngữ nghĩa, ít che khuất → benchmark bão hòa; vật công nghiệp phản chiếu/đối xứng/không đặc trưng | XYZ-IBD: "significant performance degradation" so với benchmark gia dụng | XYZ-IBD (arXiv 2506.00599), ISR 2026 |

## 3. Mức độ ảnh hưởng công nghiệp (số liệu)

- **Suy giảm SOTA:** Phương pháp đạt gần bão hòa trên đồ gia dụng **suy giảm đáng kể** trên bin-picking công nghiệp thật (XYZ-IBD), **không đạt** độ chính xác sub-mm cần cho grasp-and-place → cản trở áp dụng thực tế (XYZ-IBD, ISR 2026).
- **Rào cản kép:** Áp dụng bị hạn chế bởi (a) khó xử lý tự động vật không kết cấu/phản chiếu, và (b) **khan hiếm dataset gán nhãn chất lượng cao**, cộng (c) **chi phí cảm biến 3D** cao (ISR 2026, Pickalo).
- **Lưu ý:** Nhiều nghiên cứu vẫn dùng setup đơn giản hóa (ít che khuất) → kém bền trong môi trường công nghiệp thật (ISR 2026).

## 4. Các cách xử lý hiện đại (đã kiểm chứng)

### 4.1. Point-cloud deep learning + instance decomposition
- Phân đoạn cảnh point cloud thành từng instance riêng → ước lượng pose từng vật (PPR-Net, pipeline segment-then-pose). Hợp depth + normal feature (Elsevier 2023). ✅ Xử lý chồng lấp. ⚠️ PPR-Net (2019) đã bị PPR-Net++/PS6D vượt — không còn là SOTA hiện tại.

### 4.2. Foundation models cho vật mới (không cần fine-tune)
- **FoundationPose (NVIDIA, CVPR 2024 Highlight):** mô hình thống nhất, ước lượng + bám pose 6D **vật mới không cần fine-tune**, chỉ cần CAD model HOẶC vài ảnh tham chiếu; cầu nối model-based ↔ model-free qua neural implicit representation (novel view synthesis) (arXiv 2312.08344). ✅ Tổng quát hóa mạnh. ⚠️ Hiệu năng đo trên vật công nghiệp trong suốt/phản chiếu/che khuất chưa rõ.

### 4.3. Synthetic data
- Pipeline instance-segmentation huấn luyện **hoàn toàn bằng ảnh synthetic** đạt **90% grasp success** trong môi trường che khuất nặng (ISR 2026); Pickalo báo cáo **96–99%** trên UR5e với Mask R-CNN synthetic. ✅ Vá khan hiếm dữ liệu. ⚠️ Vẫn còn sim-to-real gap (xem [#05](05-data-sim-to-real.md)).

## 5. Khoảng trống & câu hỏi mở

- **Tactile/visuo-tactile fusion:** đề cập nhiều nhưng **chưa có bằng chứng định lượng** cho bin-picking trong suốt/phản chiếu — đây là white-space.
- **Multi-view:** chỉ xuất hiện gián tiếp; cần lượng hóa lợi ích vs phạt cycle-time cho vật đối xứng/specular.
- **Số đo công nghiệp của FoundationPose/MegaPose** trên vật khó: chưa rõ.

## 6. Khuyến nghị thực tiễn (Pareto)

1. **Mặc định:** point-cloud + instance segmentation + synthetic data → giải 80% bài toán bin-picking phổ thông.
2. **Vật mới/đa dạng SKU:** dùng foundation model (FoundationPose) để tránh fine-tune từng vật.
3. **Vật trong suốt/phản chiếu:** cần multi-modal sensing (xem [#09](09-depth-3d-vision.md)) — đây là ngách chưa ai giải tốt.
4. **Đừng tin benchmark gia dụng** — luôn kiểm thử trên vật công nghiệp thật.

## Nguồn tham khảo

- *6D Pose Estimation Survey*, IJCV 2025 — https://link.springer.com/article/10.1007/s11263-025-02646-6
- *Bin-Picking Vision Survey*, MDPI Sensors 2024 — https://www.mdpi.com/1424-8220/24/4/1076
- *XYZ-IBD: Industrial Bin-picking Benchmark* (BOP 2025) — https://arxiv.org/pdf/2506.00599
- *Occlusion-resilient pose of textureless components*, ISR 2026 — https://link.springer.com/article/10.1007/s11370-026-00711-8
- *FoundationPose* (NVIDIA, CVPR 2024) — https://arxiv.org/abs/2312.08344 · https://nvlabs.github.io/FoundationPose/
- *ClearGrasp: Transparent Object Depth* (ICRA 2020) — https://arxiv.org/pdf/1910.02550
- *Transparent object pose error analysis*, MDPI Sensors 2020 — https://pmc.ncbi.nlm.nih.gov/articles/PMC7729467/
- *Instance-segmentation point-cloud bin-picking*, Elsevier 2023 — https://www.sciencedirect.com/science/article/pii/S0736584523000170
- *GAA-TSO: transparent/specular depth* — https://arxiv.org/abs/2503.17106
- *Reflective metal depth errors*, IJPEM 2026 — https://link.springer.com/article/10.1007/s12541-026-01488-7
- *Pickalo: industrial bin-picking* — https://arxiv.org/html/2604.04690

> *Ghi chú phương pháp: 8 findings được kiểm chứng đối kháng vote 3-0 (chạy lại đơn lẻ, không rate-limit). Một số URL bị 403 nên trích dẫn được đối chiếu chéo độc lập. Số liệu cụ thể (90% grasp...) là kết quả đơn-nghiên-cứu, không phải bảo đảm toàn ngành.*
