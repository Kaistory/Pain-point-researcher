# Nghiên cứu 03 — Hand-eye calibration & độ chính xác không gian

> **Pain point cốt lõi:** Hand-eye calibration (xác định phép biến đổi cứng giữa camera và robot) là **nền tảng**
> để quy đổi tọa độ pixel sang hệ tọa độ thế giới của robot. Độ chính xác bị giới hạn bởi sai số hiệu chỉnh camera
> + sai số động học robot, và **trôi theo thời gian** chủ yếu do giãn nở nhiệt — làm lệch điểm gắp dù robot "trông vẫn chạy bình thường".

Phạm vi ảnh hưởng: Robot công nghiệp độ chính xác cao ⚠️⚠️⚠️ · Bin picking/lắp ráp ⚠️⚠️⚠️ · AMR ⚠️

> ⭐ *Báo cáo này có findings được kiểm chứng đối kháng 3-0 — độ tin cậy cao.*

---

## 1. Mô tả pain point

Hand-eye calibration giải bài toán kinh điển **AX = XB** (A = chuyển động tương đối của gripper, B = chuyển động tương đối của camera/target, X = phép biến đổi tay-mắt cần tìm). Không có nó, ánh xạ pixel→world **không đáng tin**. Hai cấu hình:

- **Eye-in-hand:** camera gắn trên robot, di chuyển cùng — phổ biến nhất cho gắp-thả/lắp ráp.
- **Eye-to-hand:** camera cố định trong môi trường, tách rời cánh tay.

## 2. Nguyên nhân kỹ thuật (đã kiểm chứng 3-0)

| Pain point | Cơ chế | Nguồn |
|---|---|---|
| **2 nguồn sai số gốc rễ** | (1) Sai số hiệu chỉnh camera + (2) động học robot không hoàn hảo (mô hình thuận/nghịch đều có sai số) → chuyển động tay & camera chỉ biết tới mức bất định | Horaud & Dornaika (IJRR 1995), ScienceDirect S1526612523005571 |
| **Phương pháp tuyến tính 2 bước (Tsai-Lenz) kém bền nhiễu** | Tách rời quay/tịnh tiến → ill-conditioned dưới nhiễu; sai số quay **lan truyền** làm hỏng vector tịnh tiến. Tsai cực nhạy nhiễu quay | Horaud & Dornaika, PLOS ONE pone.0273261, PMC11207387 |
| **Chọn tư thế hiệu chỉnh ảnh hưởng lớn** | Phương pháp tách rời cần biên độ **quay** lớn; phương pháp đồng thời cần biên độ **tịnh tiến** lớn | PLOS ONE, Applied Math Modelling 2025 |
| **Trôi hiệu chỉnh do NHIỆT (chủ đạo)** | Nhiệt độ môi trường/cấu trúc nóng lên → biến thiên chiều dài cánh tay → lệch TCP khỏi tham chiếu, giảm độ chính xác | US Patent 5,400,638; IEEE TASE 10309933 (ETH 2024) |

## 3. Số liệu thực

- **Trôi nhiệt:** drift đo được **~0.3 mm** so với spec repeatability **0.05 mm** (Cambridge Robotica, MDPI Applied Sciences) — tức trôi nhiệt lớn gấp ~6 lần độ tái lập cơ khí.
- **Mô hình nhiệt ETH:** cần đo **300–400 tư thế** robot trong quá trình nóng lên để ước lượng tham số (IEEE TASE 10309933).
- **So sánh thuật toán (chèn chính xác cao):** DQCR **~2.9 mm** vs Tsai ~4.4 mm, Horaud ~4.0 mm, Daniilidis ~3.4 mm (PMC11207387).
- **Phi tuyến đồng thời bền hơn:** sai số tịnh tiến 4% (phi tuyến) vs 6.5% (2 bước) với 4 chuyển động ở nhiễu xấu nhất (Horaud & Dornaika).

## 4. Các cách xử lý hiện đại (đã kiểm chứng)

### 4.1. Chọn đúng thuật toán theo nguồn nhiễu chủ đạo
- **Đồng thời (phi tuyến, coupled):** bền với nhiễu quay hơn; **tách rời (2 bước):** chịu nhiễu tịnh tiến tốt hơn (PLOS ONE). ✅ Tối ưu theo bài toán. ⚠️ Phi tuyến phụ thuộc giá trị khởi tạo, dễ kẹt cực trị địa phương.

### 4.2. Convex relaxation / dual-quaternion (vượt cực trị địa phương)
- **DQCR (dual-quaternion convex relaxation):** vượt giới hạn tối ưu phi tuyến truyền thống (phụ thuộc khởi tạo/local optima), đạt **~2.9 mm** cho chèn chính xác cao (PMC11207387, Sensors 2024). ✅ Tối ưu toàn cục. ⚠️ Benchmark đơn-nghiên-cứu, task cụ thể.

### 4.3. Auto/self-calibration học sâu (markerless)
- **LRBO:** dùng chính đế robot làm vật hiệu chỉnh (không cần marker), hiệu chỉnh trong **~1 giây** với **1 chuyển động** (so với ≥2 truyền thống), đạt **~0.930 mm** tịnh tiến / **0.265°** quay (arXiv 2311.01335, JIRS 2024). ✅ Nhanh, không marker. ⚠️ Benchmark trên rig của tác giả.

### 4.4. Bù trôi nhiệt online & mô hình thống nhất
- **Mô hình phổ quát (product-of-exponentials, ETH):** bù đồng thời sai số hình học + backlash + trôi nhiệt từ **một** dataset, giảm sai số định vị trung bình còn **0.15 mm** (IEEE TASE 10309933). ⚠️ Là hiệu chỉnh động học (geometric/backlash/thermal), KHÔNG phải hand-eye vision — đừng nhầm lẫn.
- **Cảm biến non-contact trên đầu công cụ** (camera + laser displacement) tính sai số 3D, suy ra biến thiên chiều dài cánh tay do nhiệt để bù (US Patent 5,400,638).

## 5. Câu hỏi mở (white-space)

- **Repeatability riêng của hand-eye drift** (tách khỏi repeatability cơ khí) — chưa có con số cứng.
- Các phương pháp auto/online recalib hoạt động thế nào dưới **điều kiện công nghiệp bên thứ 3** (không phải rig tác giả)? ~1mm có giữ được cho task sub-mm không?
- **Eye-in-hand vs eye-to-hand:** khác biệt định lượng về độ nhạy drift & sai số pixel→world.
- **Tần suất/trigger recalibration online** để giữ drift trong dung sai khi sản xuất liên tục, và chi phí downtime.

> 🔗 Pain point này là gốc của pain point tiềm ẩn **B2 (trôi hiệu chỉnh do nhiệt/rung)** trong [phân tích tổng hợp](00-phan-tich-kha-thi-va-pain-point-tiem-an.md).

## 6. Khuyến nghị thực tiễn (Pareto)

1. **Khớp thuật toán với nguồn nhiễu chủ đạo** thay vì mặc định Tsai-Lenz.
2. **Tối ưu chọn tư thế hiệu chỉnh** (biên độ quay/tịnh tiến phù hợp phương pháp).
3. **Bù trôi nhiệt bắt buộc** cho robot chạy 24/7 độ chính xác cao — drift nhiệt ~6x repeatability.
4. **Auto/self-calibration** để giảm downtime recalibration.

## Nguồn tham khảo

- Horaud & Dornaika, *Hand-Eye Calibration* (IJRR 1995, re-archived) — https://arxiv.org/abs/2311.12655
- Enebuse et al., *Comparative analysis of hand-eye calibration*, PLOS ONE 2022 — https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0273261
- *DQCR: Dual-Quaternion Convex Relaxation*, Sensors 2024 — https://pmc.ncbi.nlm.nih.gov/articles/PMC11207387/
- *LRBO: markerless 1-second self-calibration*, JIRS 2024 — https://arxiv.org/html/2311.01335v3
- *Universal thermal/backlash compensation model*, IEEE TASE 2024 (ETH) — https://ieeexplore.ieee.org/document/10309933/
- US Patent 5,400,638 — *Calibration for arm-length variation due to temperature* — https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/5400638
- *Separable dual-quaternion framework*, Applied Math Modelling 2025 — https://www.sciencedirect.com/science/article/abs/pii/S0307904X25001519
- *Hand-eye calibration considering robot kinematic errors*, Elsevier 2023 — https://www.sciencedirect.com/science/article/abs/pii/S1526612523005571
- MathWorks, *What Is Robot Hand-Eye Calibration?* — https://www.mathworks.com/help/vision/ug/what-is-robot-hand-eye-calibration.html

> *Ghi chú phương pháp: Findings kiểm chứng đối kháng 3-0 (chạy lại đơn lẻ). Một claim bị bác: "AX=XB tự nó tách rời quay-tịnh tiến" — sai, chỉ phương pháp giải tuyến tính 2 bước mới tách. Số liệu accuracy là benchmark đơn-nghiên-cứu trên rig tác giả, chưa tái lập độc lập.*
