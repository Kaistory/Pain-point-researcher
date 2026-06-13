# ROADMAP — Tất cả hướng & chủ đề đề ra

> File ghi nhận **toàn bộ** hướng nghiên cứu và chủ đề đã đề xuất trong dự án "Pain points của Computer Vision
> trong Robotics". Dùng làm bản đồ tổng để theo dõi, mở rộng và chọn đề tài đào sâu.
> Cập nhật: 2026-06-13.

Liên quan: [README](README.md) · [Phân tích khả thi & pain point tiềm ẩn](00-phan-tich-kha-thi-va-pain-point-tiem-an.md)

---

## 1. Mười (10) chủ đề nghiên cứu chính (Pareto ~80% nhu cầu)

| # | Chủ đề | File | Trạng thái | Nhóm robot ảnh hưởng nặng |
|---|--------|------|-----------|---------------------------|
| 01 | Ánh sáng & điều kiện môi trường thay đổi | [01](01-anh-sang-moi-truong.md) | ✅ | Nông nghiệp/ngoài trời, AMR |
| 02 | Bin picking & ước lượng tư thế 6D | [02](02-bin-picking-6d-pose.md) | ✅ | Công nghiệp, logistics |
| 03 | Hand-eye calibration & độ chính xác không gian | [03](03-hand-eye-calibration.md) | 🔄 | Công nghiệp độ chính xác cao |
| 04 | Độ trễ & xử lý thời gian thực trên edge | [04](04-real-time-edge-latency.md) | 🔄 | AMR, công nghiệp tốc độ cao |
| 05 | Dữ liệu huấn luyện & khoảng cách sim-to-real | [05](05-data-sim-to-real.md) | ✅ | Tất cả |
| 06 | Visual SLAM & điều hướng robot di động | [06](06-visual-slam-navigation.md) | ✅ | AMR, robot kho, ngoài trời |
| 07 | Phát hiện/tránh vật cản & an toàn người-robot | [07](07-obstacle-safety-hri.md) | ✅ | Cobot, AMR, dịch vụ |
| 08 | Tổng quát hóa & độ tin cậy mô hình (OOD) | [08](08-generalization-reliability.md) | 🔄 | Tất cả |
| 09 | Cảm biến độ sâu & 3D vision | [09](09-depth-3d-vision.md) | 🔄 | Gắp-thả, AMR, xe tự hành |
| 10 | Tích hợp / MLOps / chi phí / triển khai | [10](10-integration-deployment-cost.md) | ✅ | Mọi doanh nghiệp, SME, nông nghiệp |

## 2. Bản đồ tính khả thi (Impact × Feasibility) — xếp hạng ưu tiên

| Ưu tiên | Đề tài | Lý do |
|---|---|---|
| 🥇 Cao nhất | **#10 MLOps/observability + #08 OOD/reliability** (gộp) | Phổ biến tối đa, ít đối thủ riêng cho robot, là bài toán phần mềm/vận hành; trị 4 pain point ẩn nguy hiểm nhất |
| 🥈 Cao | **#05 Synthetic data + foundation model** · **#09 Depth vật trong suốt** | White-space rộng, pain rõ, ROI chứng minh được |
| 🥉 Ngách | #04 edge · #01 ánh sáng · #02 bin picking | Khả thi nhưng cần ngách cụ thể / đã đông |
| ⚠️ Thận trọng | #03 calibration (đã giải) · #06 SLAM (đông) · #07 HRI (rào cản chứng nhận) | Đất hẹp / rào cản lớn |

## 3. Mười một (11) pain point TIỀM ẨN (khó nhận ra, xác suất tương lai cao)

> Chi tiết đầy đủ trong [00-phan-tich...](00-phan-tich-kha-thi-va-pain-point-tiem-an.md). Tóm tắt để theo dõi:

| Mã | Pain point ẩn | Rủi ro | Liên kết đề tài |
|---|---|:---:|---|
| B1 | Trôi mô hình âm thầm trên edge (silent drift) | 🔴 | 08, 10, 01 |
| B2 | Trôi hiệu chỉnh do nhiệt/rung (calibration drift) | 🟠 | 03 |
| B3 | Học tắt / tương quan giả (shortcut learning) | 🔴 | 08, 05 |
| B4 | Ảo giác VLM trong nhận thức robot | 🔴 (mới nổi) | 08, 05 |
| B5 | Jitter độ trễ (p99) chứ không phải trung bình | 🟠 | 04 |
| B6 | Quá tin tự động hóa (automation complacency) | 🟠 | 07, 08 |
| B7 | Nợ vòng đời cảm biến / EOL phần cứng | 🟠 | 09, 10 |
| B8 | An ninh nhận thức: tấn công cảm biến/adversarial | 🟠 (mới nổi) | 08, 07 |
| B9 | Phân kỳ đội hình (fleet divergence) khi cập nhật | 🟡 | 10, 05 |
| B10 | Pháp lý & quyền riêng tư camera robot | 🟡 | 10, 07 |
| B11 | "Đuôi dài 5% cuối" nuốt chi phí (long-tail) | 🔴 | 08, 05, 10 |

## 4. Hướng phái sinh / white-space đáng đào sâu (từ câu hỏi mở của nghiên cứu)

### 4.1. Từ #02 (Bin picking)
- **Tactile / visuo-tactile fusion** cho vật trong suốt/phản chiếu/che khuất — *chưa có bằng chứng định lượng* (white-space rõ).
- Số đo công nghiệp của **FoundationPose/MegaPose** trên vật khó (trong suốt/textureless/đối xứng).
- Lợi ích **multi-view** vs phạt cycle-time cho vật đối xứng/specular.
- Kỹ thuật domain-randomization/adaptation nào đóng sim-to-real gap tốt nhất cho vật công nghiệp.

### 4.2. Từ #10 (MLOps/chi phí)
- **Pain point định lượng riêng cho CV-robot/ROS** (chi phí cảm biến/tính toán, thời gian tích hợp, tần suất recalibration) — *chưa có nguồn*.
- **SME & nông nghiệp**: trải nghiệm pain point & liệu **RaaS** có vá được không (cần kiểm chứng).
- Quản lý vòng đời mô hình **trên edge** có thực sự khó hơn cloud (bằng chứng sơ cấp)?
- **No-code vision tools** có giảm rào cản thiếu nhân lực & MLOps không?

### 4.3. Ý tưởng sản phẩm/nghiên cứu giao điểm vàng
- **Nền tảng "Độ tin cậy & Vòng đời" cho CV-robot** = #08 (phát hiện OOD/lỗi runtime) + #10 (giám sát drift, quản lý phiên bản edge). Trị trực diện B1, B3, B4, B11.
- **Data engine tự động** (synthetic + domain randomization) cho #05.
- **Multi-modal depth cho vật trong suốt** (thermal/polarised + depth completion) cho #09.

## 5. Nhật ký phương pháp & ghi chú

- **Phương pháp:** mỗi đề tài chạy qua harness deep-research (5 luồng search → fetch ~15-22 nguồn → trích claim → kiểm chứng đối kháng 3 phiếu → tổng hợp).
- **Sự cố rate-limit:** Lần đầu chạy 10 workflow song song → API rate-limit làm hỏng bước verify của nhiều topic. Đã chuyển sang **chạy tuần tự từng cái** khi chạy lại → verify thành công (vote 3-0).
- **Độ tin cậy theo báo cáo:**
  - Verify đầy đủ (vote thật): **02, 10** (và các topic chạy lại sau).
  - Verify bị rate-limit (claim từ nguồn thật nhưng chưa vote): **01, 05, 06, 07** — độ tin cậy dựa trên chất lượng nguồn gốc (primary: arXiv/Nature/Springer/Oxford).
- **Phần B (pain point tiềm ẩn):** suy luận từ tài liệu + kiến thức lĩnh vực, **chưa qua deep-research riêng** → là giả thuyết định hướng.

## 6. Việc còn lại  ⏸️ TẠM DỪNG ngày 2026-06-13 (hết token)

**Đã xong 8/10 báo cáo:** 01, 02, 03, 04, 05, 06, 07, 10 + file phân tích + roadmap này.

**Còn phải làm khi resume:**
- [ ] **Topic 08** (Tổng quát hóa & OOD/reliability) — chạy lại deep-research & xuất `08-generalization-reliability.md`.
- [ ] **Topic 09** (Depth & 3D vision) — chạy deep-research & xuất `09-depth-3d-vision.md`.
- [ ] (Tùy chọn) Deep-research riêng cho pain point tiềm ẩn ưu tiên (B1, B3, B4, B11).
- [ ] (Tùy chọn) Nghiên cứu định lượng white-space mục 4.1–4.2.

**Cách resume (quan trọng — tránh lỗi rate-limit):** chạy deep-research **TUẦN TỰ từng cái một**, KHÔNG chạy song song nhiều workflow. Prompt gợi ý:
- *Topic 08:* "Pain points của CV trong robotics về tổng quát hóa & độ tin cậy mô hình (OOD, edge cases, overconfidence, shortcut learning, adversarial) + cách xử lý (uncertainty estimation, OOD detection, runtime monitoring, conformal prediction, test-time adaptation)."
- *Topic 09:* "Pain points của CV trong robotics về cảm biến độ sâu & 3D vision (stereo/ToF/structured-light/LiDAR, bề mặt trong suốt/phản chiếu, nhiễu ngoài trời, fusion camera-LiDAR) + cách xử lý (sensor fusion, deep depth completion, NeRF/3D reconstruction, transparent object depth)."
