# Mapping Pain Point ĐẠT (≥80%) → Đề tài GenAI khả thi

> **Ngày:** 13/06/2026 · **Đầu vào:** 8 pain point ĐẠT ngưỡng 80% từ `bao-cao-pain-point-he-sinh-thai-vingroup-vinfast-06-2026.md`
> **Khung tham chiếu:** Mã đề `AI20K-xxx` trong `AI20K Build Phase Exams - Cohort 2 Official.xlsx` + yêu cầu sản phẩm tối thiểu của chương trình (web/app hoàn chỉnh, deployed, có GenAI).

## Cách đọc bảng

Mỗi đề tài có: **Kỹ thuật GenAI · Tech stack · MVP (sản phẩm tối thiểu) · Độ khả thi (cho 1 nhóm 2 người, ~vài tuần) · Mã AI20K gần nhất**.

Thang khả thi: 🟢 Cao (data giả lập được, scope gọn) · 🟡 Vừa (cần data/tích hợp) · 🔴 Khó (cần dữ liệu thật/độ chính xác cao).

> ⚠️ **Lưu ý quan trọng:** P1 và P2 là pain **tài chính/chiến lược**, *không* phải bài toán phần mềm. Không thể "xây app để hết lỗ". Tôi vẫn đưa **góc AI phân tích phụ trợ** (decision-support) cho ban lãnh đạo, nhưng đánh dấu rõ đây là *công cụ hỗ trợ ra quyết định*, không phải giải pain trực tiếp. 6 pain còn lại (P3, P5, P6, P8, P9, P11) là **bài toán xây được**.

---

## P9 — Vinpearl: Công suất phòng ~52% & mùa vụ (83%) → 🟢 ƯU TIÊN SỐ 1 ĐỂ XÂY

*Đây là pain "đáng xây bằng GenAI nhất": trục D cao, data du lịch dễ giả lập, scope rõ.*

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **AI Concierge số đa ngữ** | Trợ lý 24/7 trả lời khách lưu trú (giờ hồ bơi, đặt nhà hàng, tour, xin khăn...) bằng nhiều thứ tiếng, đặt dịch vụ ngay trong chat | LLM + RAG (KB dịch vụ resort) + function-calling (đặt chỗ) | Claude/GPT, RAG, FastAPI, web/Zalo widget | Chatbot trả lời FAQ resort + đặt 1 dịch vụ thật (nhà hàng) qua API giả lập | 🟢 | AI20K-191, 204 |
| **Lập lịch trải nghiệm cá nhân hóa** | Gợi ý lộ trình hoạt động/ăn uống theo sở thích & thời gian lưu trú → tăng số dịch vụ khách dùng (chống "chỉ trải nghiệm vài cái rồi về") | LLM + recommendation + RAG (catalog hoạt động) | LLM, vector DB, FastAPI, app | Nhập sở thích → sinh lịch 3 ngày có thể chỉnh + lý do gợi ý | 🟢 | AI20K-192, 202 |
| **Phân tích review đa OTA** | Gom review TripAdvisor/Booking/Google/Agoda → phân loại chủ đề, phát hiện vấn đề nóng (vệ sinh, F&B, ngôn ngữ) sớm | LLM phân loại + tóm tắt + sentiment + clustering | LLM, pipeline ETL, dashboard (Streamlit) | Upload CSV review → dashboard chủ đề + trend + cảnh báo | 🟢 | AI20K-193, 203 |
| **Trợ lý revenue management** | Giải thích & gợi ý giá phòng theo mùa/cầu (chống "để giá cố định → bán rẻ lúc cao điểm/trống lúc thấp điểm") | LLM + forecasting (cầu) + giải thích bằng NN | LLM, time-series model, FastAPI | Dự báo cầu giả lập + đề xuất giá + giải thích lý do | 🟡 | AI20K-195, 218 |

**Khuyến nghị nhóm:** chọn **Concierge số đa ngữ** hoặc **Phân tích review đa OTA** làm đề chính — gọn, demo ấn tượng, data giả lập tốt.

---

## P11 — VinSOC: Thiếu nhân lực ATTT & quá tải cảnh báo SOC (81%) → 🟢 ƯU TIÊN SỐ 2

*Cầu thị trường đã chứng minh; GenAI giải đúng chỗ đau (triage, tóm tắt, NL→query).*

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **Trợ lý triage cảnh báo SOC** | Tóm tắt + xếp ưu tiên cảnh báo SIEM/EDR, gom cảnh báo trùng, đề xuất bước xử lý → giảm alert fatigue tier-1 | LLM + RAG (playbook) + phân loại độ ưu tiên | LLM, FastAPI, sample log dataset | Nhập batch alert (JSON) → mỗi alert có tóm tắt + mức ưu tiên + hành động gợi ý | 🟢 | AI20K-091, 108 |
| **NL → truy vấn săn mối đe dọa** | "Có máy nào trong dải kế toán kết nối ra IP lạ ở nước ngoài 24h qua không?" → tự sinh query SPL/KQL/Lucene | LLM text-to-query + schema grounding | LLM, FastAPI, mock SIEM schema | Nhập câu hỏi tiếng Việt/Anh → sinh query đúng cú pháp + giải thích | 🟢 | AI20K-103 |
| **Tự động dựng báo cáo sự cố** | Sau sự cố: gom log nhiều nguồn → dựng timeline + báo cáo cho quản lý/khách hàng | LLM tóm tắt + RAG + sinh báo cáo có cấu trúc | LLM, FastAPI, template engine | Upload log mẫu → sinh timeline + báo cáo Markdown/PDF | 🟢 | AI20K-102 |
| **Trợ lý phân tích phishing email** | Phân tích email nghi giả mạo (giả CEO, link giả đăng nhập) → chấm rủi ro + giải thích dấu hiệu | LLM phân tích nội dung + URL/intent | LLM, FastAPI, web | Dán email → điểm rủi ro + lý do + khuyến nghị | 🟢 | AI20K-105 |

**Khuyến nghị nhóm:** **NL → truy vấn** là demo "wow" nhất và scope cực gọn; **Trợ lý triage** sát pain nhất.

---

## P6 — Xanh SM: Ma sát chính sách tài xế & lệch cung–cầu điều phối (80%) → 🟡

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **Dự báo cầu theo giờ/vùng + gợi ý di chuyển tài xế** | Thay vì "phạt tài xế lười", *gợi ý* tài xế tới vùng sắp có cầu cao → giải lệch cung–cầu mềm mại hơn | Forecasting + LLM giải thích gợi ý | Time-series, LLM, FastAPI, bản đồ | Heatmap cầu dự báo (data giả lập) + gợi ý vùng cho tài xế | 🟡 | AI20K-221, 229 |
| **Trợ lý hỏi-đáp đối tác tài xế** | Giải đáp chính sách hoa hồng/thưởng/quy định phức tạp 24/7 (chống quá tải hỗ trợ + minh bạch hóa) | LLM + RAG (tài liệu chính sách) | LLM, RAG, FastAPI, Zalo/app | Chatbot trả lời chính sách hoa hồng/thưởng từ KB | 🟢 | AI20K-239, 230 |
| **Onboarding tài xế bằng AI** | Đào tạo tài xế mới về app/quy định/xử lý tình huống qua hội thoại + tình huống mô phỏng | LLM role-play + chấm điểm | LLM, FastAPI, web | Mô phỏng 5 tình huống + phản hồi/chấm điểm | 🟢 | AI20K-230, 249 |

**Khuyến nghị:** **Trợ lý hỏi-đáp đối tác tài xế** (🟢, RAG kinh điển, sát pain minh bạch chính sách).

---

## P8 — VinBus: Trợ giá không đủ, tuyến lỗ (80%) → 🟡

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **Tối ưu tuyến/lịch buýt theo cầu thực** | Phân tích cầu theo giờ/ngày/sự kiện → đề xuất điều chỉnh tần suất/tuyến để giảm chi phí-trên-chuyến | Forecasting + tối ưu + LLM giải thích | Time-series, OR-tools, LLM, dashboard | Data cầu giả lập → đề xuất giãn/dồn chuyến + ước tính tác động chi phí | 🟡 | AI20K-224, 229 |
| **Trợ lý lập báo cáo trợ giá** | Tự động dựng hồ sơ/báo cáo chi phí–doanh thu–đề xuất trợ giá gửi cơ quan quản lý | LLM sinh báo cáo + RAG quy định | LLM, FastAPI, template | Nhập số liệu tuyến → sinh báo cáo đề xuất trợ giá có cấu trúc | 🟢 | AI20K-243, 247 |
| **Trợ lý hành khách buýt điện** | Cho biết xe đến khi nào, còn chỗ không, dừng ở đâu (cải thiện trải nghiệm → tăng lượng khách → giảm lỗ) | LLM + realtime data + RAG | LLM, FastAPI, app | Hỏi-đáp lịch trình/ETA từ data GTFS giả lập | 🟢 | AI20K-235 |

**Khuyến nghị:** **Tối ưu tuyến/lịch buýt** sát pain gốc nhất (giảm lỗ vận hành), nhưng cần kèm phần tối ưu (không chỉ LLM).

---

## P3 — VinFast: Chất lượng/độ tin cậy & lỗi phần mềm (80%) → 🟡

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **Phân tích phản hồi chủ xe** | Gom phản hồi (forum, app, social, khiếu nại) → phân loại lỗi (phần mềm/sạc/build), phát hiện cụm lỗi nổi lên sớm | LLM phân loại + clustering + trend | LLM, ETL, dashboard | Upload feedback → dashboard cụm lỗi + cảnh báo lỗi mới nổi | 🟢 | AI20K-223 (mobility feedback) |
| **Trợ lý chẩn lỗi cho kỹ thuật/khách** | Mô tả triệu chứng ("màn hình tối", "sạc chậm") → gợi ý nguyên nhân/cách xử lý/khi nào cần OTA-service | LLM + RAG (sổ tay kỹ thuật) | LLM, RAG, FastAPI, app | Chatbot chẩn lỗi từ KB triệu chứng→nguyên nhân | 🟢 | AI20K-178 (diagnostics) |
| **Trợ lý hậu mãi/đặt lịch dịch vụ** | Hỏi-đáp bảo hành, đặt lịch xưởng, tra phụ tùng (củng cố điểm mạnh hậu mãi đang có) | LLM + RAG + booking | LLM, FastAPI, app | Hỏi-đáp bảo hành + đặt lịch xưởng giả lập | 🟢 | AI20K-094-style |

**Khuyến nghị:** **Phân tích phản hồi chủ xe** — biến anecdote rải rác thành tín hiệu lỗi sớm (đúng giá trị, data social giả lập được).

---

## P5 — Xanh SM: Đốt vốn / đường tới lợi nhuận (85%) → 🟡 (góc AI phân tích)

*Pain tài chính-vận hành; AI giúp ở khâu tối ưu chi phí, không phải "tạo lợi nhuận".*

| Đề tài GenAI | Mô tả | Kỹ thuật | Tech stack | MVP | Khả thi | Mã AI20K |
|---|---|---|---|---|---|---|
| **Tối ưu hiệu quả khuyến mãi** | Phân tích chương trình khuyến mãi → cái nào thực sự hiệu quả, cắt lãng phí (giảm đốt tiền) | LLM + phân tích nhân-quả/giải thích | LLM, analytics, dashboard | Data khuyến mãi giả lập → xếp hạng hiệu quả + giải thích | 🟡 | AI20K-245 |
| **Phát hiện gian lận chuyến/khuyến mãi** | Phát hiện cuốc ảo/tài khoản giả săn thưởng (đã có vụ 283 tài khoản ảo + 817 cuốc giả) → chống rò rỉ trợ giá | LLM + anomaly detection + giải thích | ML, LLM giải thích, FastAPI | Data giao dịch giả lập → flag bất thường + lý do | 🟡 | AI20K-231 |
| **Ops Intelligence (dashboard hỏi-đáp)** | Lãnh đạo hỏi tiếng Việt "tỉ lệ hủy theo tỉnh tuần này?" → AI truy vấn + trả lời + biểu đồ | LLM text-to-SQL + viz | LLM, SQL, dashboard | Hỏi-đáp NL trên DB vận hành giả lập | 🟢 | AI20K-232 |
| **Tối ưu vòng đời pin** | Phân tích cách sạc/lái → dự báo suy giảm pin, khuyến nghị giảm thay pin sớm (tài sản đắt nhất của EV) | LLM + dự báo + RAG | ML, LLM, FastAPI | Data telemetry giả lập → cảnh báo sức khỏe pin + khuyến nghị | 🔴 | AI20K-250 |

**Khuyến nghị:** **Ops Intelligence text-to-SQL** (🟢, demo mạnh) hoặc **Phát hiện gian lận** (sát pain rò rỉ trợ giá có thật).

---

## P1 & P2 — VinFast tài chính/chiến lược (90%, 86%) → ⚠️ KHÔNG phải bài toán app

Không xây sản phẩm để "hết lỗ" hay "cứu thị trường Mỹ". Nhưng có **công cụ AI hỗ trợ ra quyết định** cho ban lãnh đạo/đầu tư:

| Đề tài (decision-support) | Mô tả | Kỹ thuật | Khả thi | Mã AI20K |
|---|---|---|---|---|
| **AI Market Intelligence** | Quét tin tức/chính sách/đối thủ EV theo thị trường → tóm tắt, cảnh báo, hỗ trợ quyết định mở/rút thị trường | LLM + RAG + web monitoring | 🟡 | AI20K-145, 213 |
| **Trợ lý phân tích báo cáo tài chính** | Hỏi-đáp trên BCTC/filings ("biên gộp quý này?", "dòng tiền hoạt động?") + cảnh báo chỉ số | LLM + RAG (tài liệu tài chính) | 🟢 | AI20K-046, 220 |

> Đây là *gợi ý phụ*. Nếu mục tiêu là **chọn đề để xây**, hãy bỏ qua P1/P2 và tập trung P9, P11, P6, P3, P8, P5.

---

## Tổng hợp khuyến nghị chọn đề (cho nhóm xây sản phẩm)

| Hạng | Đề tài | Pain | Khả thi | Lý do chọn |
|---|---|---|---|---|
| 🥇 | **Concierge số đa ngữ (Vinpearl)** | P9 | 🟢 | Pain điểm cao nhất xây được, demo đẹp, data dễ |
| 🥇 | **NL → truy vấn săn mối đe dọa (VinSOC)** | P11 | 🟢 | Scope gọn, demo "wow", cầu thị trường thật |
| 🥈 | **Phân tích review đa OTA (Vinpearl)** | P9 | 🟢 | RAG/phân loại kinh điển, giá trị rõ |
| 🥈 | **Trợ lý triage cảnh báo SOC** | P11 | 🟢 | Sát pain alert fatigue nhất |
| 🥈 | **Trợ lý hỏi-đáp đối tác tài xế (Xanh SM)** | P6 | 🟢 | RAG chính sách, minh bạch hóa |
| 🥉 | **Phân tích phản hồi chủ xe (VinFast)** | P3 | 🟢 | Biến anecdote thành tín hiệu lỗi sớm |
| 🥉 | **Ops Intelligence text-to-SQL (Xanh SM)** | P5 | 🟢 | Demo mạnh, tái dùng cho nhiều entity |

**Nguyên tắc chọn:** ưu tiên đề 🟢 (data giả lập được, scope vài tuần), kỹ thuật **LLM + RAG + function-calling** là xương sống (đúng định hướng tech stack của AI20K), tránh đề 🔴 cần dữ liệu telemetry thật (vòng đời pin) hoặc tối ưu nặng nếu nhóm thiếu nền ML.

---

*Mapping dựa trên báo cáo pain point 13/06/2026 + ngân hàng đề AI20K. Mã AI20K là "gần nhất", có thể tinh chỉnh phạm vi theo yêu cầu sản phẩm tối thiểu của chương trình.*
