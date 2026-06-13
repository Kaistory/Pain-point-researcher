# 🗺️ MAP: Đề tài App ↔ 10 Nhóm Pain Point LLM/AI ↔ Stack

> Ánh xạ **7 đề tài app** (từ 2 báo cáo thị trường VN) với **10 nhóm pain point LLM/AI** (từ blueprint) và **stack kỹ thuật** — để thấy app nào phủ nhiều pain ưu tiên nhất → đáng build nhất.
> Ngày: 13/06/2026 · Quy ước cường độ: ●●● mạnh · ●● vừa · ● yếu/không liên quan.

---

## 1. Danh mục đầu vào

**7 đề tài app** (báo cáo 1 đại chúng + báo cáo 2 Gen Z):
- **A1** Phim ngắn (short drama) Việt
- **A2** App quản lý chi tiêu tự động
- **A3** Game casual/puzzle "tử tế"
- **A4** AI trợ lý học tập (gia sư) cho sinh viên
- **A5** App học tiếng Anh / luyện IELTS-TOEIC + AI
- **A6** Tử vi / huyền học Gen Z
- **A7** AI companion thuần Việt

**10 nhóm pain** (P1–P10): P1 Chi phí · P2 Ảo giác · P3 Context dài · P4 Tốc độ · P5 Bảo mật · P6 Tiếng Việt · P7 Agent thực thi · P8 An toàn/đạo đức · P9 Thanh toán · P10 UX/ads.

---

## 2. Ma trận MAP (Đề tài × Pain point)

| App | P1 Chi phí | P2 Ảo giác | P3 Context | P4 Tốc độ | P5 Bảo mật | P6 Tiếng Việt | P7 Agent | P8 An toàn | P9 Thanh toán | P10 UX/ads | **Tổng AI-fit** |
|---|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| **A4 AI học tập** | ●●● | ●●● | ●● | ●● | ● | ●●● | ●● | ● | ●●● | ●● | **🥇 Rất cao** |
| **A5 Tiếng Anh+AI** | ●● | ●● | ● | ●● | ● | ●●● | ●● | ● | ●● | ●● | **🥈 Cao** |
| **A6 Tử vi Gen Z** | ●● | ●●● | ● | ● | ● | ●● | ● | ●●● | ●●● | ●● | **🥉 Cao** |
| **A7 AI companion** | ●● | ● | ●● | ●● | ●● | ●●● | ● | ●●● | ●● | ●●● | **Trung-cao** |
| **A2 Chi tiêu** | ●● | ●● | ● | ● | ●●● | ●● | ●●● | ● | ●● | ●● | **Trung bình** |
| **A1 Phim ngắn** | ● | ● | ● | ● | ● | ●● | ● | ●● | ●● | ●●● | **Thấp (không phải AI play)** |
| **A3 Game casual** | ● | ● | ● | ● | ● | ●● | ● | ● | ● | ●●● | **Thấp (không phải AI play)** |

**Đọc map:**
- **A4 (AI học tập)** chạm **mạnh nhất** các pain ưu tiên cao nhất (P1+P2+P6+P9) → fit nhất cho một LLM/agent product.
- **A5, A6, A7** cũng là AI play rõ.
- **A1, A2, A3** chủ yếu là content/automation/game — **A1 & A3 gần như KHÔNG phải bài toán LLM**; map vào framework AI rất yếu (insight quan trọng: đừng ép chúng thành "app AI").
- **A2 (chi tiêu)** là AI play kiểu khác: lõi là **P7 agent tự phân loại + P5 on-device privacy**, không phải chatbot.

---

## 3. Map dạng sơ đồ (4 app AI-fit cao nhất)

```mermaid
graph LR
  subgraph PAIN["Pain ưu tiên cao (20% phủ 80%)"]
    P1[P1 Chi phí]
    P2[P2 Ảo giác]
    P6[P6 Tiếng Việt]
    P9[P9 Thanh toán]
    P8[P8 An toàn]
  end

  A4[A4 AI học tập] --> P1 & P2 & P6 & P9
  A5[A5 Tiếng Anh+AI] --> P2 & P6 & P9
  A6[A6 Tử vi Gen Z] --> P2 & P8 & P9
  A7[A7 Companion] --> P6 & P8

  P1 -.giải.-> S1[Wrapper đa model + caching]
  P2 -.giải.-> S2[RAG trích nguồn + code engine]
  P6 -.giải.-> S3[RAG ngách Việt + chuẩn xưng hô]
  P9 -.giải.-> S4[MoMo/ZaloPay + pay-per-use]
  P8 -.giải.-> S5[Guardrail + an toàn tâm lý]
```

---

## 4. Map Đề tài → Stack kỹ thuật cụ thể

| App | Pain LÕI cần giải | Model khuyến nghị | Stack chính | Mô hình giá |
|---|---|---|---|---|
| **A4 AI học tập** | P1+P2+P6 | Wrapper: Gemini Flash/DeepSeek (rẻ) ↔ **Sonnet 4.6** (chính) ↔ **Opus 4.8** (khó) | RAG giáo trình VN + prompt caching + structured output + memory | Gói 29–69k/tháng + MoMo |
| **A5 Tiếng Anh+AI** | P6+P2+P4 | **Sonnet 4.6** + TTS/STT cho speaking | Speaking partner (LLM+STT) + chấm map band descriptor + RAG lỗi người Việt | Pay-per-use lượt chấm + <100k/tháng |
| **A6 Tử vi Gen Z** | P2+P8+P9 | **Haiku 4.5/Sonnet 4.6** (diễn giải) | **Engine lập lá số bằng code** (xác định) + LLM chỉ diễn giải + guardrail tâm lý | One-off 20–99k/báo cáo |
| **A7 Companion** | P6+P8+P10 | **Sonnet 4.6** + memory | Persona tiếng Việt (xưng hô/teencode) + memory dài hạn + moderation | 29–69k/tháng, không bóp theo vùng |
| **A2 Chi tiêu** | P7+P5 | **Haiku 4.5** (phân loại on-device khi được) | Đọc thông báo bank on-device + AI phân loại + export dữ liệu | Mua đứt 99–199k |
| A1 Phim ngắn | P10+P9 (≈ không AI) | — (AI chỉ phụ: dịch/lồng tiếng = P6) | Content play, không phải LLM stack | IAP/trọn bộ |
| A3 Game casual | P10 (≈ không AI) | — | Game engine, không phải LLM stack | Remove-ads one-off |

---

## 5. Kết luận từ map

1. **App AI-fit cao nhất = A4 (AI học tập)** — chạm 4/4 pain ưu tiên nhất (chi phí, ảo giác, tiếng Việt, thanh toán). Đây là nơi 10 nhóm pain LLM "ăn khớp" nhất với một đề tài.
2. **A5 + A4 là combo mạnh nhất** (đã nêu ở báo cáo 2): "AI gia sư tiếng Việt" + module luyện tiếng Anh — chung tệp sinh viên, chung hạ tầng, hai nguồn doanh thu, cùng giải P1/P2/P6/P9.
3. **A6 (tử vi)** ra tiền nhanh nhất với team nhỏ nhờ P9 (pay-per-use AOV cao) + giải P2 bằng "code engine + LLM diễn giải" — nhưng P8 (an toàn tâm lý) là rủi ro phải quản trị.
4. **A1, A3 KHÔNG nên ép vào khung LLM** — chúng là content/game play; map cho thấy AI chỉ là phụ trợ (cùng lắm là P6 dịch/lồng tiếng). Đừng phân bổ nguồn lực AI cho chúng.
5. **A2 (chi tiêu)** là AI play kiểu agent/automation (P7+P5), KHÔNG phải chatbot — stack khác hẳn (on-device, phân loại), đừng nhầm với A4/A5.

**Pareto cuối cùng:** Nếu chọn 1 sản phẩm → **A4+A5 combo** phủ nhiều pain ưu tiên nhất với 1 hạ tầng. Nếu cần dòng tiền nhanh/team siêu nhỏ → **A6**. Nếu đã có thế mạnh fintech → **A2**.

---

*Map dựa trên: bao-cao-nghien-cuu-app-vietnam-06-2026, bao-cao-app-genz-20-25-vietnam-06-2026, tong-hop-llm-ai-agent-pain-points-06-2026.*
