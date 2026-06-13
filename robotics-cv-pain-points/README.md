# Nghiên cứu Pain Points: Computer Vision trong Robotics

> Bộ 10 nghiên cứu sâu về các điểm đau (pain points) cốt lõi của thị giác máy tính (computer vision)
> trong lĩnh vực robot, cùng nguyên nhân kỹ thuật và các hướng xử lý hiện đại.
> Phạm vi: tổng quát cả 3 nhóm — **robot công nghiệp**, **robot di động/AMR**, **robot dịch vụ & nông nghiệp**.
> Nguyên tắc chọn lọc: **Pareto ~80%** — ưu tiên các pain point xuất hiện ở phần lớn ứng dụng thực tế.

Cập nhật: 2026-06 · Ngôn ngữ: Tiếng Việt · Định dạng: Markdown (có dẫn nguồn)

---

## ⭐ Phân tích tổng hợp

- [`00-phan-tich-kha-thi-va-pain-point-tiem-an.md`](00-phan-tich-kha-thi-va-pain-point-tiem-an.md) — Bản đồ tính khả thi (impact × feasibility) của 10 đề tài + 11 pain point **tiềm ẩn** khó nhận ra, xác suất tương lai cao.

## Danh mục 10 nghiên cứu

| # | Chủ đề | File | Trạng thái |
|---|--------|------|-----------|
| 01 | Ánh sáng & điều kiện môi trường thay đổi | [`01-anh-sang-moi-truong.md`](01-anh-sang-moi-truong.md) | ✅ xong |
| 02 | Bin picking & ước lượng tư thế 6D | [`02-bin-picking-6d-pose.md`](02-bin-picking-6d-pose.md) | ✅ xong |
| 03 | Hand-eye calibration & độ chính xác không gian | [`03-hand-eye-calibration.md`](03-hand-eye-calibration.md) | ✅ xong |
| 04 | Độ trễ & xử lý thời gian thực trên edge | [`04-real-time-edge-latency.md`](04-real-time-edge-latency.md) | ✅ xong |
| 05 | Dữ liệu huấn luyện & khoảng cách sim-to-real | [`05-data-sim-to-real.md`](05-data-sim-to-real.md) | ✅ xong |
| 06 | Visual SLAM & điều hướng robot di động | [`06-visual-slam-navigation.md`](06-visual-slam-navigation.md) | ✅ xong |
| 07 | Phát hiện/tránh vật cản & an toàn người-robot | [`07-obstacle-safety-hri.md`](07-obstacle-safety-hri.md) | ✅ xong |
| 08 | Tổng quát hóa & độ tin cậy mô hình (OOD, edge cases) | [`08-generalization-reliability.md`](08-generalization-reliability.md) | ⏸️ tạm dừng (chưa xuất file) |
| 09 | Cảm biến độ sâu & 3D vision | [`09-depth-3d-vision.md`](09-depth-3d-vision.md) | ⏸️ tạm dừng (chưa chạy) |
| 10 | Tích hợp hệ thống, bảo trì, chi phí & triển khai | [`10-integration-deployment-cost.md`](10-integration-deployment-cost.md) | ✅ xong |

## Cách đọc mỗi báo cáo

Mỗi file gồm: mô tả pain point → nguyên nhân kỹ thuật → mức độ ảnh hưởng theo nhóm robot →
các cách xử lý hiện đại (kèm đánh giá ưu/nhược) → nguồn tham khảo.
