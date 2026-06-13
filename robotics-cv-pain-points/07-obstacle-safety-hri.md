# Nghiên cứu 07 — Phát hiện/tránh vật cản & an toàn người-robot (HRI)

> **Pain point cốt lõi:** Robot cộng tác và di động phải phát hiện vật cản + con người tin cậy để tránh va chạm,
> nhưng cảm biến độ sâu có giới hạn vật lý (vật trong suốt, vùng mù, biên ảnh, vật phản xạ thấp) và phần lớn
> cảm biến CV/AI hiện đại **chưa được chứng nhận an toàn (not safety-rated)** — tạo khoảng cách giữa năng lực nhận thức và yêu cầu an toàn.

Phạm vi ảnh hưởng: Cobot ⚠️⚠️⚠️ · AMR/AGV ⚠️⚠️⚠️ · Robot dịch vụ ⚠️⚠️ · Robot công nghiệp rào kín ⚠️

---

## 1. Mô tả pain point

An toàn là pain point **không được phép sai**. Các điểm gãy chính:

- **Vật trong suốt/phản xạ thấp:** Kính, chai trong, vách kính — cảm biến quang học không đo được độ sâu.
- **Vùng mù & biên cảm biến:** Không có dữ liệu độ sâu ở biên ảnh → bỏ sót phát hiện người.
- **Khoảng cách năng lực vs chứng nhận:** Cảm biến RGB-D + CNN nhận biết bộ phận cơ thể real-time, nhưng **chưa được chứng nhận an toàn**.
- **Giải pháp an toàn truyền thống quá cứng nhắc:** Light curtain/zone scanner ngăn hầu hết hoạt động cộng tác.

## 2. Nguyên nhân kỹ thuật

| Vấn đề | Giải thích | Nguồn |
|---|---|---|
| **Vật trong suốt phá vỡ giả định Lambertian** | LiDAR & RGB-D dựa trên giả định phản xạ Lambertian; vật trong suốt vi phạm → hỏng đo độ sâu | arXiv 2304.00157 |
| **2 kiểu lỗi độ sâu vật trong suốt** | Type I: bắt nền phía sau vật; Type II: highlight gương làm sai khớp stereo IR → mất độ sâu | arXiv 2304.00157 |
| **Dữ liệu vật trong suốt vô dụng hoặc nhiễu** | Độ sâu vật trong suốt không hợp lệ hoặc nhiễu khó lường → đe dọa tránh va chạm (vách kính), grasp, tự định vị | arXiv 2304.00157 |
| **Biên ảnh Kinect không có độ sâu** | Hiệu ứng disparity → không có độ sâu ở biên, giảm FOV hữu dụng, bỏ sót người (recall chỉ **57.4%** ở vùng xanh/an toàn) | arXiv 2208.02010 |
| **Phản xạ tối thiểu của laser scanner an toàn** | Type 3 yêu cầu reflectance tối thiểu **1.8%** → vật tối/trong suốt dưới ngưỡng có thể không phát hiện được | Keyence |
| **Vùng mù tăng theo robot lớn** | Blind spot là giới hạn thật, tăng quanh robot lớn | Keyence |
| **Định vị người khó hơn định vị robot** | Keypoint robot dễ lấy qua forward kinematics + encoder; vị trí người khó hơn nhiều | arXiv 1810.04953 |

## 3. Chuẩn an toàn & số liệu thực

- **ISO/TS 15066 — Speed and Separation Monitoring (SSM):** giữ khoảng cách tối thiểu, dừng bảo vệ khi vi phạm (arXiv 2208.02010, 1810.04953).
- **Khoảng cách an toàn tính toán thực:** ~**800mm** dựa trên ISO 13855 (tốc độ đi bộ 1600mm/s) + phản ứng UR3 (28.3ms) + thời gian dừng (400ms) (arXiv 2208.02010).
- **Chứng nhận laser scanner an toàn:** IEC 61496 Type 3, IEC 61508 SIL 2, ISO 13849 PLd Category 3 (Keyence).
- **Người detector CNN:** 92% accuracy + SORT tracking dự đoán vị trí khi detector lỗi (arXiv 2208.02010).

## 4. Các cách xử lý hiện đại

### 4.1. Đa cảm biến cho vật trong suốt
- Vượt giới hạn RGB-D cần **multi-modal**: camera nhiệt (thermal), ảnh phân cực (polarised) → đơn cảm biến độ sâu là không đủ (arXiv 2304.00157). ✅ Phát hiện vật trong suốt. ⚠️ Tăng chi phí phần cứng.

### 4.2. Human pose + tracking dự đoán
- CNN people detector (92%) + SORT dự đoán vị trí operator khi detector lỗi momentary (arXiv 2208.02010).
- Intel RealSense + OpenPose ước lượng keypoint người; robot giảm tốc nửa khi vượt ngưỡng giảm khoảng cách, dừng khi vượt ngưỡng dừng (arXiv 1810.04953). ✅ Cộng tác linh hoạt. ⚠️ Chưa safety-rated.

### 4.3. Né vật thay vì dừng cứng
- Chế độ obstacle-avoidance: robot **replan quỹ đạo** (MoveIt allow_replanning) thay vì dừng, giảm còn 10% tốc độ khi operator vào vùng rủi ro cao để vision bám real-time (arXiv 2208.02010). ✅ Năng suất cao hơn dừng cứng. ⚠️ Phức tạp.

### 4.4. Laser scanner an toàn (safety-rated)
- Gắn trên AGV/AMR phát hiện công nhân, làm chậm khi operator tiến gần, dừng khi vào tầm di chuyển (Keyence). ✅ Đã chứng nhận. ⚠️ Cứng nhắc, vùng mù, không thấy vật <1.8% reflectance → dùng **nhiều scanner** phủ vùng mù.

## 5. Khuyến nghị thực tiễn (Pareto)

1. **Phân tầng an toàn:** dùng cảm biến safety-rated (laser scanner) làm lớp an toàn chính (đạt chuẩn), CV/AI làm lớp tăng năng suất (cộng tác linh hoạt) — KHÔNG dựa CV chưa chứng nhận cho an toàn tính mạng.
2. **Đa cảm biến** bắt buộc nơi có vật trong suốt/vách kính.
3. **Nhiều scanner phủ vùng mù** quanh robot lớn.
4. Liên hệ chặt [Nghiên cứu 09 (depth/3D)](09-depth-3d-vision.md).

## Nguồn tham khảo

- *Transparent Object Depth Perception (multi-modal)* — https://arxiv.org/pdf/2304.00157
- *SSM Human-Robot Collaboration with Vision* — https://arxiv.org/pdf/2208.02010
- *Real-time SSM via RGB-D + keypoints* — https://arxiv.org/pdf/1810.04953
- Keyence, *Safety Laser Scanner* (chuẩn IEC/ISO) — https://www.keyence.com/products/safety/laser-scanner/

> *Ghi chú phương pháp: Claim trích từ 4 nguồn (3 arXiv primary + Keyence). Bước verify đối kháng bị rate-limit; độ tin cậy dựa trên chất lượng nguồn gốc.*
