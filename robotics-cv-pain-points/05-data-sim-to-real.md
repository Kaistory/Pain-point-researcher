# Nghiên cứu 05 — Dữ liệu huấn luyện & khoảng cách sim-to-real

> **Pain point cốt lõi:** Mô hình CV học sâu cần lượng lớn dữ liệu gán nhãn chất lượng cao, nhưng dữ liệu
> thật cho vật thể/môi trường robot mới rất khan hiếm và đắt (đặc biệt nhãn 3D/pose). Huấn luyện trong
> mô phỏng để né chi phí annotation lại vấp phải **sim-to-real gap** — mô hình chạy tốt trong sim nhưng kém ngoài thực tế.

Phạm vi ảnh hưởng: Robot công nghiệp ⚠️⚠️ · AMR ⚠️⚠️ · Robot dịch vụ/nông nghiệp ⚠️⚠️⚠️ (mọi nhóm đều dính)

---

## 1. Mô tả pain point

Đây là pain point **nền tảng** chi phối toàn bộ vòng đời mô hình CV cho robot:

- **Khan hiếm dữ liệu gán nhãn:** Mỗi vật thể/môi trường/điều kiện mới cần dữ liệu mới; thực tế dữ liệu thường khan hiếm, nhiễu, mất cân bằng lớp, hoặc gán nhãn yếu.
- **Chi phí annotation cao:** Gán nhãn pose 6D/3D đặc biệt tốn thời gian và tiền — là yếu tố giới hạn thực tế khi triển khai thị giác robot.
- **Sim-to-real gap (reality gap):** Mô hình học thuần trên dữ liệu mô phỏng bị suy giảm hiệu năng trên ảnh thật — vấn đề cốt lõi khi triển khai vision huấn luyện từ sim.

## 2. Nguyên nhân kỹ thuật

| Nguyên nhân | Giải thích | Nguồn |
|---|---|---|
| **Phụ thuộc dữ liệu lớn, sạch** | Mô hình học sâu cần dataset gán nhãn quy mô lớn, chất lượng cao — thường đắt và bất khả thi để thu thập đầy đủ | Springer s11831-026-10558-y |
| **3 thách thức dữ liệu cốt lõi** | Khan hiếm dữ liệu (data scarcity), dữ liệu nhiễu (noisy), mất cân bằng lớp (class imbalance) | Springer s11831-026-10558-y |
| **Sim-to-real phân rã thành 4 khoảng cách (RL)** | Observation gap, action gap, transition/dynamics gap, reward gap | AwesomeSim2Real (GitHub) |
| **Chi phí nhãn pose 6D** | Học pose 6D cần nhiều dữ liệu gán nhãn; gán nhãn tốn thời gian và tiền là yếu tố giới hạn triển khai | PMC10565011 (6IMPOSE) |

## 3. Mức độ ảnh hưởng & số liệu thực

- **Bin-picking từ dữ liệu tổng hợp:** Huấn luyện thuần synthetic + tự huấn luyện (self-training) cải thiện hiệu năng thật: ADD(-S) tăng **11.49%** và **22.62%**, tỉ lệ bin-picking thành công tăng **19.54%** (arXiv 2204.07049).
- **6IMPOSE:** hệ pose 6D huấn luyện **hoàn toàn bằng synthetic, không fine-tune thật**, đạt **87% grasp success** trên 5 vật gia dụng trong cảnh lộn xộn, ánh sáng thay đổi (PMC10565011).
- **Độ chính xác cạnh tranh:** pose huấn luyện synthetic đạt **83.6%** trên benchmark LineMod, cạnh tranh với SOTA huấn luyện dữ liệu thật (PMC10565011).

→ Thông điệp: synthetic + domain techniques đã đủ tốt cho nhiều bài toán thật, nhưng **không miễn phí** — vẫn cần self-training/adaptation để vá gap.

## 4. Các cách xử lý hiện đại

### 4.1. Sinh dữ liệu tổng hợp (synthetic data)
- Dùng simulator photo-realistic sinh dữ liệu ảo dồi dào thay cho gán nhãn ảnh thật (arXiv 2204.07049). ✅ Vô hạn nhãn, rẻ. ⚠️ Có reality gap.

### 4.2. Domain randomization
- Biến thiên tham số sim khi huấn luyện (pose vật thể, nền, ánh sáng, môi trường) để mạng chuyển từ sim sang thật (PMC10565011, AwesomeSim2Real). ✅ Đơn giản, hiệu quả. ⚠️ Cần tinh chỉnh dải ngẫu nhiên hóa.

### 4.3. Domain adaptation
- Kỹ thuật adversarial & unsupervised ở mức pixel và mức feature để đóng gap sim-real (AwesomeSim2Real). ✅ Không cần nhãn thật. ⚠️ Phức tạp huấn luyện.

### 4.4. Self-training / pseudo-labeling
- Vòng teacher-student lặp, sinh pseudo-label trên dữ liệu thật **không gán nhãn**, kèm **cơ chế chọn lọc thích ứng** để lọc dự đoán pose đáng tin (arXiv 2204.07049). ✅ Tận dụng dữ liệu thật chưa nhãn. ⚠️ Pseudo-label nhiễu nếu không lọc tốt.

### 4.5. Học hiệu quả dữ liệu (data-efficient)
- Data augmentation, semi-supervised, transfer learning, few-shot, self-supervised learning (Springer s11831-026-10558-y).

### 4.6. Foundation models
- LLM/VLM nổi lên như hướng mới vá sim-to-real: reward shaping, thiết kế task, grounding hành động robot (AwesomeSim2Real). Sim-to-real là chủ đề nghiên cứu sôi động tại ICRA, IROS, CoRL, ICLR, AAAI, CVPR, NeurIPS.

## 5. Khuyến nghị thực tiễn (Pareto)

1. **Mặc định bắt đầu bằng synthetic + domain randomization** cho vật thể/môi trường mới — rẻ nhất.
2. **Thêm self-training trên dữ liệu thật chưa nhãn** để vá gap mà không tốn chi phí annotation.
3. **Đầu tư foundation models** cho bài toán đa nhiệm/đa vật thể để giảm phụ thuộc dữ liệu chuyên biệt.
4. Liên hệ chặt với [Nghiên cứu 02 (bin picking/6D pose)](02-bin-picking-6d-pose.md) và [Nghiên cứu 08 (tổng quát hóa)](08-generalization-reliability.md).

## Nguồn tham khảo

- *Data-Efficient Computer Vision survey*, Springer — https://link.springer.com/article/10.1007/s11831-026-10558-y
- *Sim-to-Real 6D Pose via Self-Training* — https://arxiv.org/pdf/2204.07049
- *6IMPOSE: Synthetic-only 6D Pose for Grasping*, PMC — https://pmc.ncbi.nlm.nih.gov/articles/PMC10565011/
- *Awesome Sim-to-Real* (tổng hợp phương pháp) — https://github.com/LongchaoDa/AwesomeSim2Real

> *Ghi chú phương pháp: Claim trích từ nguồn sơ cấp đã fetch (3/4 là primary: Springer, arXiv, PMC). Bước verify đối kháng bị rate-limit, độ tin cậy dựa trên chất lượng nguồn gốc.*
