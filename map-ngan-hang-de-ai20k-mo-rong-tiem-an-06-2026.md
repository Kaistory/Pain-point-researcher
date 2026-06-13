# 🗺️ MAP Ngân Hàng Đề AI20K (Cohort 2) — Chủ Đề, Khả Năng Mở Rộng & Tiềm Năng Ẩn

> **Nguồn:** `AI20K Build Phase Exams - Cohort 2 Official.xlsx` — 250 đề tài dự án, 10 nhóm chủ đề, chương trình GenAI Engineer (VinUni × Vingroup). Yêu cầu: web/app hoàn chỉnh, deployed online, mỗi đề tối đa 2 team.
> **Ngày phân tích:** 13/06/2026 · Liên kết: blueprint pain-point LLM/AI + map đề tài app trong cùng repo.

---

## 0. Tổng quan & đọc nhanh phân bố kỹ thuật

| Nhóm | Mã | Số đề | Ánh xạ Vingroup |
|---|---|--:|---|
| AI cho Giáo Dục Đại Học | 001–030 | 30 | (chung) |
| AI cho Nghiên Cứu | 031–040 | 10 | (chung) |
| AI Quản Trị Trường ĐH | 041–060 | 20 | **VinUni** |
| AI Giáo Dục Phổ Thông | 061–080 | 20 | **Vinschool** |
| AI Literacy / Phổ cập kỹ năng AI | 081–091 | 11 | (chung) |
| GenAI Y Tế | 092–101 | 10 | **VinMec** |
| GenAI An Ninh Mạng | 102–130 | 29 | **VinSOC** |
| GenAI Bất Động Sản | 131–160 | 30 | **Vinhomes** |
| AI Robotics | 161–190 | 30 | (Robotics) |
| GenAI Du Lịch Nghỉ Dưỡng | 191–220 | 30 | **Vinpearl** |
| AI Đi Lại Thông Minh | 221–250 | 30 | **XanhSM / VinBus** |

**Phân bố kỹ thuật (điều quan trọng nhất để đọc cả bộ đề):**
- **~70% là biến thể của 3 archetype LLM**: (1) RAG Q&A/trợ lý có trích nguồn (`LLM+RAG` 58 đề), (2) Phân tích/báo cáo (`Analytics+LLM` 31 đề), (3) Phân loại/dự đoán (`ML+LLM` 31 đề).
- **AI "khó" thật sự** (Vision, RL, SLAM, Control, Optimization, Simulation) **dồn vào Robotics + Mobility + một phần Security/Real Estate**. Nếu muốn học/khoe ML chiều sâu → vào Robotics (161–190) và các đề RL/Vision/Optimization.
- **Bị thiếu hụt (under-represented):** đa phương thức/video, **giọng nói tiếng Việt** (chỉ ~5 đề Speech/Voice dù nhu cầu VN khổng lồ), **agent thực thi tự động** (đa số là "trợ lý/chatbot" tư vấn, ít cái thực sự *thực thi*), **on-device/edge**.

> 📌 **Note đọc bộ đề:** Đây không phải 250 bài toán độc lập — mà là **~10–12 "engine lõi" được nhân bản qua 10 lĩnh vực**. Hiểu điều này là chìa khóa để (a) chọn đề thông minh và (b) thấy tiềm năng ẩn ở mục 3.

---

## 1. MAP chi tiết từng nhóm (cụm con + độ phủ)

### 🎓 Giáo Dục Đại Học (001–030) — *phủ rất dày*
- **Cụm dạy–học:** gia sư cá nhân hóa (001), học lập trình (021), thí nghiệm ảo (010), game hóa (024), ôn tập spaced-repetition (028).
- **Cụm giảng viên:** chấm bài (002), thiết kế bài giảng (005), ngân hàng câu hỏi (015), hướng dẫn luận văn (018).
- **Cụm sinh viên–dịch vụ:** học vụ 24/7 (003), tư vấn lộ trình (007), thư viện (030), career (016), wellbeing (029).
- **Cụm quản lý:** cảnh báo bỏ học (004), learning analytics (012), curriculum alignment (020).
- **Mở rộng (chưa có):** AI dạy kỹ năng viết học thuật cho SV (khác 033 dành NCS); peer-tutoring matching theo thời gian thực; AI mô phỏng phỏng vấn học bổng quốc tế; "digital twin" của sinh viên xuyên 4 năm.

### 🔬 Nghiên Cứu (031–040) — *gọn, chất*
- Literature review (031), data analysis (032), academic writing (033), hypothesis gen (034), peer review (035), reproducibility (036), trend map (037), grant (038), data extraction (039), sci-comm (040).
- **Mở rộng:** quản lý dữ liệu nghiên cứu (RDM/lab notebook); ghép cộng tác liên ngành; theo dõi tác động (citation/altmetrics); phát hiện p-hacking/lỗi thống kê; trợ lý đạo đức nghiên cứu (IRB).

### 🏛️ Quản Trị ĐH → VinUni (041–060) — *back-office hành chính*
- Tuyển sinh (041,042,052), HR (043,044,055), pháp chế (045), tài chính/ngân sách (046,047), workflow nội bộ (048), xếp lịch (049), kiểm định (058), executive dashboard (060), **tuân thủ Nghị định 13/2023 (056)**.
- **Mở rộng:** AI mô phỏng kịch bản tài chính/quy hoạch tuyển sinh; trợ lý đấu thầu/mua sắm; quản lý rủi ro vận hành; chatbot nội bộ hợp nhất (one-stop staff assistant).

### 🏫 Giáo Dục Phổ Thông → Vinschool (061–080)
- Gia sư K-12 (061), soạn giáo án (062), chấm bài (063), ngoại ngữ hội thoại (065), can thiệp sớm (066), special needs (073), digital safety (080), parent engagement (069).
- **Mở rộng:** trợ lý giáo dục cảm xúc–xã hội (SEL) sâu hơn; AI tạo nội dung STEM thực hành; cầu nối phụ huynh ↔ nhà trường đa kênh; chống bắt nạt mạng chủ động.

### 🤖 AI Literacy (081–091) — *phổ cập kỹ năng AI*
- Prompt tutor (081), vibe coding (082), AI fundamentals (083), responsible AI (085), prompt library tổ chức (088), critical evaluation (090). *(Lưu ý: 091 bị xếp nhầm — thực ra là SOC triage.)*
- **Mở rộng:** đánh giá năng lực AI có cấp chứng chỉ; sandbox thực hành agent an toàn; "AI adoption analytics" đo mức dùng AI trong tổ chức.

### 🏥 Y Tế → VinMec (092–101) — ⚠️ *CHỈ 10 ĐỀ — under-built so với giá trị*
- Tóm tắt bệnh án (092), triage cấp cứu (093), patient education (094), tương tác thuốc (095), ambient scribe (096), đọc ảnh y khoa (097), early warning nội trú (098), patient flow (099), medical coding (100), chronic care (101).
- **Mở rộng (giá trị cao, đang trống):** sức khỏe tinh thần/telemed; dinh dưỡng & phục hồi chức năng; ghép thử nghiệm lâm sàng; trợ lý điều dưỡng (nursing workflow); giải thích kết quả xét nghiệm cho bệnh nhân; quản lý chuỗi cung ứng thuốc.

### 🛡️ An Ninh Mạng → VinSOC (102–130) — *phủ sâu nhất, gần như đủ SOC*
- Incident response (102), threat hunting NL→query (103), threat intel (104), phishing (105), UEBA (107), SOAR (108), vuln mgmt (109), malware (110), DLP (127), deepfake (125), IoT/OT (130), PDPD compliance (124).
- **Mở rộng (meta & frontier):** **bảo mật cho chính hệ thống AI** (phòng prompt-injection, LLM security) — chưa có đề nào, rất đáng làm; bảo mật chuỗi cung ứng phần mềm (SBOM); purple-team tự động; SOC copilot end-to-end.

### 🏢 Bất Động Sản → Vinhomes (131–160) — *bán hàng + vận hành cư dân*
- Sales 24/7 (131), định giá (132), resident service (133), bảo trì (134), virtual tour (142), pricing tồn kho (144), an ninh thị giác (146), feng shui (154), footfall analytics (157), legal/contract (141,160).
- **Mở rộng:** quản lý dự án/thi công (construction); điều khiển smart-home/thiết bị căn hộ; chấm điểm tín dụng khách thuê; báo cáo ESG tòa nhà; cộng đồng cư dân thành "siêu app".

### 🦾 Robotics (161–190) — *nơi AI khó nhất, học sâu nhất*
- NL control (161), task planning (162), perception (163), imitation learning (164), bin picking (167), navigation+RL (168), sim-to-real (170), semantic SLAM (176), multi-robot (183), RL thích nghi (185), delivery robot (188), adaptive control (189).
- **Mở rộng (frontier):** **mô hình Vision-Language-Action (VLA)** hợp nhất (đang nóng toàn cầu, chưa tách riêng); teleoperation + can thiệp người; humanoid/manipulation khéo léo; chứng nhận an toàn robot; foundation model cho robot.

### 🏖️ Du Lịch → Vinpearl (191–220) — *trải nghiệm khách + vận hành resort*
- Concierge 24/7 (191), itinerary cá nhân hóa (192), review intelligence (193), revenue mgmt (195), virtual tour guide (198), MICE (201), upsell (202), AR experience (219), loyalty (208), sustainability (210).
- **Mở rộng:** dynamic packaging (gói động vé+phòng+tour); du lịch tiếp cận (accessibility tourism); trợ lý đa ngôn ngữ giọng nói thời gian thực tại quầy; "guest digital twin" xuyên chuyến.

### 🚐 Đi Lại Thông Minh → XanhSM/VinBus (221–250) — *fleet + EV + khách hàng*
- Fleet dispatch (221), bus route optimize (224), EV charging (225), driver safety (226), predictive maintenance (227), dynamic pricing (233), multimodal trip planning (228), voice booking tiếng Việt (244), battery lifecycle (250), sustainability (243).
- **Mở rộng (frontier):** **V2G / vehicle-to-grid** & giao dịch năng lượng; tín chỉ carbon tự động; MaaS tích hợp toàn thành phố; tiền đề xe tự hành (perception/planning dùng chung với Robotics).

---

## 2. Khả năng MỞ RỘNG theo chiều dọc (deepen) — tóm tắt

| Nhóm | Hướng mở rộng đáng giá nhất |
|---|---|
| Y Tế (mỏng nhất) | Mental health, telemed, nursing workflow, clinical-trial matching → **nhiều dư địa nhất** |
| Robotics | VLA model hợp nhất, teleoperation, humanoid → **frontier học thuật** |
| Mobility | V2G, carbon credit, tiền đề tự hành |
| An ninh | Bảo mật cho-AI (prompt-injection defense) — **meta gap** |
| Giáo dục | Digital twin sinh viên xuyên năm; peer-tutoring realtime |
| BĐS | Construction mgmt, smart-home control, ESG |

---

## 3. ⭐ KHẢ NĂNG TIỀM ẨN (cross-domain — "mỏ vàng" danh sách CHƯA tách ra)

Đây là phần giá trị nhất: những cơ hội **không nằm trong 250 đề** nhưng lộ ra khi nhìn xuyên các nhóm.

### 3.1 Engine lõi tái sử dụng — 1 sản phẩm phủ ~60 đề 🥇
Cùng một "RAG Q&A có trích nguồn + guardrail" được nhân bản ở: học vụ (003), thư viện (030), HR helpdesk (044), policy (045/115), resident service (133), concierge (191), staff assistant (217), SOC assistant (120)... → **Xây 1 nền tảng RAG-assistant đa tenant + adapter theo domain** là đòn bẩy cao nhất: làm 1 lần, deploy 8 lĩnh vực.
> 📌 *Tương tự cho 4 engine lặp khác:* **Feedback/Sentiment** (006,135,193,223), **Forecast+Optimize** (049,195,221,229,138), **Early-warning/Risk** (004,098,107,148,227), **Executive dashboard** (060,126,206,232).

### 3.2 "Vingroup Super-Assistant" xuyên hệ sinh thái 🥇🥇 (tiềm năng lớn nhất, KHÔNG có trong list)
Một người vừa là **cư dân Vinhomes**, **khách Vinpearl**, **hành khách XanhSM**, **bệnh nhân VinMec**, **phụ huynh Vinschool**. Mỗi nhóm làm trợ lý riêng → **chưa ai nối lại thành 1 trợ lý duy nhất xuyên ecosystem**. Đây là đề "tốt nghiệp" tham vọng nhất và đúng tinh thần Vingroup nhất.

### 3.3 Lớp Eval / Guardrail / Observability dùng chung 🥈 (meta gap)
Mọi đề đều cần guardrail + chống ảo giác + đo chất lượng, nhưng **không đề nào là về xây chính hạ tầng eval/guardrail/hallucination-detection**. Một team làm "AI quality & safety platform" phục vụ tất cả đề còn lại = giá trị nhân bản cực cao. (Khớp blueprint pain-point #2 Ảo giác + #8 An toàn.)

### 3.4 Moat dữ liệu tiếng Việt 🥈
Tái sử dụng xuyên đề: **Medical NER tiếng Việt** (cho VinMec), **RAG văn bản pháp luật VN** (Nghị định 13/PDPD — đề 056,124), **Speech tiếng Việt** (concierge, voice booking 244, driver training). Làm tốt lớp này = lợi thế bền (khớp blueprint pain-point #6 Bản địa hóa).

### 3.5 Nhảy từ "trợ lý" → "agent thực thi" 🥈 (frontier đúng xu hướng)
Đa số 250 đề là **advisory chatbot**. Rất ít cái *tự thực thi* (workflow 048, SOAR 108, scheduling 049). Theo dữ liệu Menlo (chỉ 16% triển khai là agent thật) → **nâng 1 đề bất kỳ từ "tư vấn" lên "tự động thực thi end-to-end" là điểm nhấn khác biệt** và đúng frontier 2026.

### 3.6 Vision/Multimodal & Giọng nói bị bỏ trống ngoài Robotics 🥉
- **Vision** mới dùng ở robotics/security/BĐS → tiềm năng: OCR/biểu mẫu (hành chính, bàn giao căn hộ), video analytics (footfall, an toàn resort), ảnh y khoa sâu hơn.
- **Voice tiếng Việt** gần như trống dù mọi domain customer-facing đều cần → wedge lớn.

### 3.7 Sim-to-real & Synthetic data dùng chung 🥉
Đề 170 (robotics) + 128 (breach simulation) + ca hiếm y tế → **một engine sinh dữ liệu mô phỏng** phục vụ nhiều domain thiếu data thật.

### 3.8 Cross-over đề hay (kết hợp 2 nhóm)
- Robotics × Mobility: perception/planning xe giao hàng tự hành (188) ↔ tiền đề tự hành XanhSM.
- BĐS × Mobility × Tourism: "shuttle thông minh trong đại đô thị/resort" (138 ↔ 224 ↔ 205).
- Security × mọi domain: "bảo mật & PDPD-compliance as a layer" cắm vào bất kỳ app nào.

---

## 4. Ghi chú chọn đề (khuyến nghị cho team)

1. **Muốn an toàn, dễ deploy đúng yêu cầu (web/app online):** chọn engine `LLM+RAG` (gia sư 001, concierge 191, resident 133...) — kiến trúc chuẩn, rủi ro thấp, nhưng **đông team chọn → khó nổi bật**. Phải thắng bằng UX + bản địa hóa (mục 3.4).
2. **Muốn khác biệt/điểm cao:** nhảy lên **agent thực thi (3.5)** hoặc làm **engine tái sử dụng đa domain (3.1/3.3)** — ít team dám, giá trị cao.
3. **Muốn học AI chiều sâu (không chỉ wrap API):** vào **Robotics (Vision/RL/SLAM/Control)** hoặc các đề `Forecast/Optimization/ML`.
4. **Muốn tác động xã hội + dư địa lớn:** **Y Tế (092–101)** đang mỏng nhất → mở rộng (3 mục ở §2) dễ ghi dấu.
5. **Tham vọng nhất:** thử **Super-Assistant xuyên hệ sinh thái (3.2)** — đúng tinh thần đề bài Vingroup.

> ⚠️ **Cảnh báo (nối từ blueprint pain-point):** Đừng overhype "agent". 84% triển khai toàn cầu mới là wrapper vì agent thật *khó*. Một wrapper RAG **làm tốt + bản địa hóa sâu** thực tế hơn một "agent" tham vọng nhưng không tin cậy. Bắt đầu từ workflow, lên agent sau.

---

*Phân tích dựa trên trích xuất đầy đủ 250 đề từ file Excel chính thức. Liên kết: `tong-hop-llm-ai-agent-pain-points-06-2026.md`, `map-de-tai-pain-point-stack-06-2026.md`.*
