# 🏆 TOP 15 Đề "Dễ Ăn Điểm Nhất" — Ngân Hàng Đề AI20K (Cohort 2)

> Lọc từ 250 đề: những đề **dễ đạt yêu cầu chấm + rủi ro thấp + vẫn khác biệt được**. Ngày: 13/06/2026.
> Nguồn: `AI20K Build Phase Exams - Cohort 2 Official.xlsx`.

---

## Tiêu chí chấm điểm (mỗi tiêu chí /5)

Yêu cầu bắt buộc của chương trình: **web/app deployed online + login + RBAC + UI/UX hoàn chỉnh + quản lý user**. Vì vậy "dễ ăn điểm" = khớp các tiêu chí sau:

1. **Khớp tiêu chí chấm** — tự nhiên cần đa vai + dashboard + CRUD + chat (dễ chứng minh "app hoàn chỉnh").
2. **Dễ deploy / rủi ro kỹ thuật thấp** — kiến trúc RAG/CRUD chuẩn, không cần ML khó/robot/sensor thật.
3. **Sẵn data hoặc dễ giả lập** — không phụ thuộc dữ liệu thật nhạy cảm (bệnh án, log thật).
4. **Khác biệt được** — có chỗ để ghi điểm (bản địa hóa tiếng Việt, trích nguồn, UX) thay vì "chatbot generic".

→ **Điểm "Dễ" = TB 4 tiêu chí.** Càng cao càng dễ ăn điểm với công sức hợp lý.

---

## Bảng xếp hạng TOP 15

| # | Mã | Đề tài | Khớp chấm | Dễ deploy | Sẵn data | Khác biệt | **Dễ** |
|---|---|---|:--:|:--:|:--:|:--:|:--:|
| 1 | **003** | Hỏi đáp học vụ & hỗ trợ SV 24/7 | 5 | 5 | 5 | 4 | **4.75** |
| 2 | **133** | Trợ lý cư dân đại đô thị 24/7 (Vinhomes) | 5 | 5 | 4 | 5 | **4.75** |
| 3 | **191** | Concierge số 24/7 khu nghỉ dưỡng (Vinpearl) | 5 | 5 | 4 | 5 | **4.75** |
| 4 | **044** | Hỏi đáp chính sách nhân sự & hỗ trợ NV | 5 | 5 | 4 | 4 | **4.5** |
| 5 | **030** | Hỏi đáp thư viện & định vị tài nguyên | 5 | 5 | 5 | 3 | **4.5** |
| 6 | **001** | AI gia sư cá nhân hóa theo năng lực | 5 | 4 | 5 | 5 | **4.75** |
| 7 | **131** | Tư vấn bán hàng BĐS 24/7 (Vinhomes) | 5 | 5 | 4 | 4 | **4.5** |
| 8 | **222** | Chăm sóc & hỗ trợ KH gọi xe (XanhSM) | 5 | 5 | 4 | 3 | **4.25** |
| 9 | **015** | Tạo đề thi & ngân hàng câu hỏi theo CĐR | 4 | 5 | 4 | 4 | **4.25** |
| 10 | **069/077** | Helpdesk phụ huynh/học sinh (Vinschool) | 5 | 5 | 4 | 3 | **4.25** |
| 11 | **006** | Phân tích phản hồi & khảo sát SV (sentiment) | 5 | 4 | 4 | 4 | **4.25** |
| 12 | **120** | SOC Tier-1 chatbot hỏi đáp cảnh báo (VinSOC) | 4 | 4 | 4 | 5 | **4.25** |
| 13 | **026** | Quản lý tài liệu & tri thức khoa/bộ môn | 5 | 5 | 4 | 3 | **4.25** |
| 14 | **217** | Trợ lý nội bộ nhân viên resort (Vinpearl) | 5 | 5 | 4 | 3 | **4.25** |
| 15 | **194** | Đặt phòng & tư vấn gói nghỉ dưỡng (Vinpearl) | 5 | 4 | 4 | 4 | **4.25** |

---

## Ghi chú từng đề (vì sao dễ + cách ăn điểm)

1. **003 Học vụ 24/7** — RAG quy chế có trích nguồn, đa vai (SV/phòng đào tạo/admin), data quy chế công khai. *Ăn điểm:* trích nguồn + refusal-on-unknown + chuyển ca phức tạp.
2. **133 Cư dân Vinhomes** — RAG FAQ tiện ích + tạo yêu cầu bảo trì (CRUD đẹp), data web Vinhomes. *Ăn điểm:* thêm 1 action thực thi (tạo ticket) → "không chỉ chatbot".
3. **191 Concierge Vinpearl** — như 133 cho khách nghỉ dưỡng; *ăn điểm:* đa ngôn ngữ + gợi ý dịch vụ.
4. **044 HR helpdesk** — RAG chính sách nhân sự, đa vai NV/HR. Cực chuẩn, ít rủi ro.
5. **030 Thư viện** — RAG catalog + search; data thư viện dễ giả lập. Khác biệt thấp → bù bằng UX.
6. **001 AI gia sư** — nhu cầu rõ, data giáo trình giả lập dễ; *ăn điểm:* chế độ Socratic (gợi mở, không cho đáp án) + theo dõi tiến bộ + guardrail chống gian lận. Hơi đông team chọn → phải khác biệt bằng UX.
7. **131 Sales BĐS 24/7** — RAG + so khớp nhu cầu; data sản phẩm công khai. *Ăn điểm:* lead capture + gợi ý căn phù hợp.
8. **222 CSKH gọi xe** — RAG chính sách + tra cứu chuyến (mock). Đơn giản, an toàn.
9. **015 Tạo đề thi** — generator + duyệt; ít cần auth phức tạp → bù bằng quản lý ma trận đề/Bloom.
10. **069/077 Helpdesk phụ huynh** — RAG thông tin trường; đa vai phụ huynh/GV. Rất chuẩn.
11. **006 Phân tích phản hồi** — sentiment + dashboard (mockable). *Ăn điểm:* dashboard insight đẹp + báo cáo hành động.
12. **120 SOC Tier-1 chatbot** — RAG playbook/cảnh báo; khác biệt cao (an ninh "ngầu") nhưng cần hiểu domain SOC. Data có thể giả lập alert.
13. **026 Tri thức khoa** — RAG nội bộ + phân quyền tài liệu. Chuẩn, an toàn.
14. **217 Trợ lý nội bộ resort** — RAG quy trình nhân viên; như 044 cho Vinpearl.
15. **194 Đặt phòng Vinpearl** — RAG + booking flow (mock). *Ăn điểm:* upsell + flow đặt phòng hoàn chỉnh.

---

## Phân nhóm theo khẩu vị

- **🟢 Siêu an toàn (RAG Q&A thuần, rủi ro thấp nhất):** 003, 044, 030, 026, 217, 222, 069/077 — chọn nếu ưu tiên *chắc chắn đạt yêu cầu*.
- **🟡 Cân bằng (RAG + 1 action/dashboard, ăn điểm hơn):** 133, 191, 131, 194, 006, 015 — chọn nếu muốn *vượt mức "chatbot"*.
- **🔵 Khác biệt vừa phải (cùng độ khó nhưng "ngầu" hơn):** 001 (gia sư Socratic), 120 (SOC) — chọn nếu muốn *nổi bật* mà vẫn an toàn deploy.

---

## 3 nguyên tắc để mọi đề trên "ăn điểm chắc"

1. **Luôn có trích nguồn + refusal-on-unknown** — biến RAG thành "đáng tin", tránh ảo giác (điểm cộng dễ nhất).
2. **Thêm ít nhất 1 hành động thực thi** (tạo ticket/đặt lịch) — nâng từ "chatbot" lên "trợ lý làm được việc", gây ấn tượng hội đồng.
3. **Bản địa hóa tiếng Việt + UX sạch** — đa số team làm generic; đây là chỗ ghi điểm rẻ nhất.

> ⚠️ **Tránh nếu muốn dễ:** đề Robotics (161–190), đề cần dữ liệu thật nhạy cảm (y tế 092–101, log SOC thật), đề Vision/RL/SLAM/Control — *khó deploy, khó kiếm data, rủi ro cao* (chỉ chọn nếu chủ đích học sâu/chấp nhận khó).

---

*Liên kết: `map-ngan-hang-de-ai20k-mo-rong-tiem-an-06-2026.md` (map đầy đủ 250 đề), `de-xuat-du-an-vinone-super-assistant-06-2026.md` (đề tham vọng hơn).*
