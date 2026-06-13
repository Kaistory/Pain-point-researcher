# Nghiên cứu 06 — Visual SLAM & điều hướng cho robot di động

> **Pain point cốt lõi:** SLAM thị giác giả định môi trường tĩnh và giàu đặc trưng, nhưng robot di động thật
> phải hoạt động trong môi trường động (người/xe di chuyển), khu vực thiếu đặc trưng (hành lang trắng, kho lặp lại),
> điều kiện GPS-denied — gây drift tích lũy, loop closure thất bại và mất định vị.

Phạm vi ảnh hưởng: AMR ⚠️⚠️⚠️ · Robot kho ⚠️⚠️⚠️ · Robot ngoài trời ⚠️⚠️⚠️ · Robot công nghiệp cố định ⚠️ (ít liên quan)

---

## 1. Mô tả pain point

Visual SLAM (định vị & dựng bản đồ đồng thời) là xương sống điều hướng của robot di động, nhưng dễ vỡ ở:

- **Môi trường động:** Hầu hết thuật toán SLAM giả định môi trường tĩnh — giả định này **thất bại** ở cảnh thật có người/xe di chuyển, làm suy giảm định vị và bản đồ.
- **Khu vực thiếu đặc trưng/lặp lại:** Hành lang dài lặp lại, kho hàng, tường trắng — đặc trưng điểm nghèo nàn → mất bám.
- **Drift tích lũy & loop closure thất bại:** Sai số IMU tích lũy không thể loại bỏ khi mất đặc trưng lâu trong vùng ít kết cấu.
- **Rolling shutter & motion blur:** Camera rolling-shutter gây nhòe khi xoay, làm hỏng visual odometry.

## 2. Nguyên nhân kỹ thuật & số liệu thực

| Vấn đề | Bằng chứng định lượng | Nguồn |
|---|---|---|
| **Giả định tĩnh sai** | Đa số SLAM giả định môi trường tĩnh, thất bại khi người/xe di chuyển | arXiv 2205.04300 |
| **Mất đặc trưng vùng ít kết cấu** | VI-SLAM thuần điểm bị sai số IMU tích lũy không loại bỏ được khi mất đặc trưng lâu → cần thêm đặc trưng đường (line) | arXiv 2401.01081 (PLE-SLAM) |
| **Drift trong kho thật** | Trên quỹ đạo kho ~1.7km, hệ lai cuVSLAM + back-end đạt APE thấp nhất **0.91m** (RMSE 0.54m); cuVSLAM end-to-end **không** quản lý bản đồ drift tới **1.57m** | arXiv 2603.16240 |
| **Dense stereo VO sụp đổ** | RTAB-Map dense stereo **mất hoàn toàn VO** trên một chuỗi kho (Seq-570), APE **5.89m** trên Seq-1700 | arXiv 2603.16240 |
| **Rolling shutter** | Camera rolling-shutter gây nhòe khi xoay; baseline wheel-encoder vượt mọi phương pháp thị giác ở chuỗi xoay nhiều | arXiv 2603.16240 |
| **Particle filter LiDAR cũng lỗi** | Trong kho thật (~1.7km, 38 phút), định vị particle-filter LiDAR lỗi do lối đi lặp lại, xe nâng/pallet/người di chuyển | arXiv 2603.16240 |
| **Semantic SLAM giới hạn bởi segmentation** | Phân đoạn không hoàn hảo/thiếu sót làm giảm chất lượng bản đồ và độ chính xác định vị | arXiv 2205.04300 |

## 3. Mức độ ảnh hưởng theo nhóm robot

- **AMR/robot kho:** Chịu nặng nhất — môi trường lặp lại + động + GPS-denied. Cả LiDAR particle-filter lẫn visual SLAM đơn lẻ đều có điểm gãy; chỉ hệ lai có back-end quản lý bản đồ mới giữ được sai số thấp.
- **Robot ngoài trời:** Thêm thách thức thay đổi ánh sáng/mùa (xem [Nghiên cứu 01](01-anh-sang-moi-truong.md)).
- **Robot công nghiệp cố định:** Ít liên quan (không cần SLAM).

## 4. Các cách xử lý hiện đại

### 4.1. Point-Line fusion
- Đặc trưng đường (line) phổ biến ở cảnh nhân tạo và bền hơn với thay đổi ánh sáng/góc nhìn so với điểm → point-line fusion xử lý vùng nghèo đặc trưng + ánh sáng biến thiên (PLE-SLAM, arXiv 2401.01081). ✅ Bền vùng ít texture. ⚠️ Tăng chi phí tính toán.

### 4.2. Loại bỏ vật thể động bằng deep learning
- **PLE-SLAM:** YOLOv5 + DeepSORT phát hiện & loại đặc trưng động (arXiv 2401.01081).
- **Geometry + semantic segmentation:** kết hợp phân cụm hình học + phân đoạn ngữ nghĩa để nhận diện & loại vật động, giảm lỗi từ vật nhỏ/che khuất/nhòe; chạy **>10 Hz** dựng bản đồ tĩnh dày (arXiv 2205.04300). ✅ Xử lý môi trường động. ⚠️ Phụ thuộc chất lượng segmentation.

### 4.3. Deep descriptors cho loop closure
- SuperPoint + SuperGlue cải thiện phát hiện loop closure nơi phương pháp cổ điển thất bại (PLE-SLAM). ✅ Bền điều kiện khó. ⚠️ Nặng tính toán.

### 4.4. Khởi tạo IMU nhanh & sensor fusion
- PLE-SLAM dùng nghiệm closed-form (giải tích) khởi tạo IMU nhanh hơn lặp.
- **Hệ lai VSLAM + back-end quản lý bản đồ** (cuVSLAM + Idealworks/NVIDIA): loop closure/back-end vá drift tích lũy — đạt APE thấp nhất trên kho 1.7km (arXiv 2603.16240). ✅ Sai số thấp. ⚠️ Phức tạp tích hợp.
- **Fusion với wheel-encoder/LiDAR:** bù khi thị giác gãy (chuỗi xoay nhiều) (arXiv 2603.16240).

## 5. Khuyến nghị thực tiễn (Pareto)

1. **Không dùng VSLAM đơn lẻ** trong môi trường kho lặp lại/động — bắt buộc back-end quản lý bản đồ + loop closure.
2. **Sensor fusion** (visual + inertial + wheel/LiDAR) là tiêu chuẩn để sống sót vùng ít đặc trưng và chuyển động xoay.
3. **Loại vật động bằng segmentation** cho môi trường có người/xe.
4. Liên hệ [Nghiên cứu 09 (depth/3D)](09-depth-3d-vision.md) và [Nghiên cứu 01 (ánh sáng)](01-anh-sang-moi-truong.md).

## Nguồn tham khảo

- *PLE-SLAM: Point-Line + Deep features VI-SLAM* — https://arxiv.org/html/2401.01081v2
- *Benchmarking SLAM in Real Warehouse (cuVSLAM/RTAB-Map)* — https://arxiv.org/pdf/2603.16240
- *Dynamic-environment SLAM via geometry + semantics* — https://arxiv.org/pdf/2205.04300

> *Ghi chú phương pháp: Claim trích từ 3 nguồn arXiv primary đã fetch. Bước verify đối kháng bị rate-limit; độ tin cậy dựa trên chất lượng nguồn gốc.*
