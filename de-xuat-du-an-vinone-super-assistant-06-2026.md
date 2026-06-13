# 🚀 ĐỀ XUẤT DỰ ÁN: "VinOne" — Engine Trợ Lý AI Tái Dùng + Super-Assistant Xuyên Hệ Sinh Thái

> Hiện thực hóa **tiềm năng ẩn 3.1 (engine RAG tái dùng phủ ~60 đề) + 3.2 (Super-Assistant xuyên Vingroup)** từ `map-ngan-hang-de-ai20k-mo-rong-tiem-an-06-2026.md`.
> Đây là đề tham vọng nhưng có **MVP khả thi trong build phase** và **ăn điểm cao** vì khác biệt rõ. Ngày: 13/06/2026.

---

## 1. Tóm tắt & vì sao

**Vấn đề:** Trong 250 đề, hàng chục đề lặp lại cùng một lõi "RAG Q&A có trích nguồn + guardrail" cho từng silo (cư dân Vinhomes, khách Vinpearl, hành khách XanhSM, học vụ, HR...). Mỗi nhóm làm 1 trợ lý riêng → **trùng lặp công sức, không ai nối lại**. Đồng thời, một người Việt thường là **cư dân + khách nghỉ dưỡng + hành khách + bệnh nhân + phụ huynh** trong cùng hệ sinh thái Vingroup.

**Ý tưởng:** Xây **1 engine trợ lý AI đa-tenant ("VinRAG Core")** — làm một lần, cắm vào nhiều domain qua config — rồi dùng nó để trình diễn **"VinOne": một trợ lý duy nhất phục vụ người dùng xuyên 3 domain** (Vinhomes + Vinpearl + XanhSM) dưới một danh tính, có **trích nguồn, guardrail, và hành động thực thi** (đặt lịch, tạo yêu cầu).

**Vì sao thắng (so với chọn 1 đề lẻ):**
- **Đòn bẩy kỹ thuật:** 1 engine → nhiều assistant (đúng tinh thần platform, gây ấn tượng hội đồng).
- **Khác biệt rõ:** đa số team làm 1 chatbot RAG đơn lẻ; bạn làm **nền tảng + cross-domain + citation + agentic** → nổi bật.
- **Đúng tinh thần đề bài Vingroup** (tích hợp hệ sinh thái).
- **Vẫn khớp tiêu chí chấm** (web app deployed, login, RBAC, UI hoàn chỉnh, user mgmt).

---

## 2. Phạm vi (giữ MVP khả thi)

**LÀM (MVP build phase):**
- VinRAG Core: ingest tài liệu → RAG có trích nguồn → guardrail → eval.
- **3 domain adapter** (chọn vì dữ liệu công khai dễ thu thập): **Vinhomes** (dịch vụ/tiện ích cư dân), **Vinpearl** (concierge nghỉ dưỡng), **XanhSM** (hỏi đáp dịch vụ gọi xe).
- **1 danh tính hợp nhất**: user đăng nhập một lần, trợ lý biết họ vừa là cư dân vừa là khách → trả lời xuyên domain ("đặt shuttle từ căn hộ ra sân bay rồi book Vinpearl").
- **2 hành động thực thi (agentic)**: tạo yêu cầu bảo trì căn hộ + đặt lịch tiện ích/đặt xe (giả lập backend).
- Web app + Auth + RBAC (resident / staff / admin) + admin quản lý knowledge base & user.

**KHÔNG làm (để không vỡ scope):** dữ liệu thật nhạy cảm, thanh toán thật, >3 domain, fine-tune model riêng.

---

## 3. Kiến trúc

```mermaid
graph TD
  U[Người dùng - 1 danh tính đa vai] --> WEB[Web App Next.js + Auth/RBAC]
  WEB --> ORC[Orchestrator / Router]

  ORC --> INT[Intent + Domain Classifier - Haiku 4.5]
  INT --> ADP{Domain Adapter}

  ADP --> AVH[Vinhomes KB + tools]
  ADP --> AVP[Vinpearl KB + tools]
  ADP --> AXS[XanhSM KB + tools]

  AVH & AVP & AXS --> RAG[VinRAG Core]
  RAG --> RET[Retrieve + Rerank → Vector DB pgvector]
  RAG --> GEN[Generate + Citation - Sonnet 4.6]
  ORC --> AGENT[Agentic Action Layer - Opus 4.8]
  AGENT --> TOOLS[Tools: tạo yêu cầu bảo trì / đặt lịch / đặt xe - mock API]

  GEN --> GRD[Guardrail + Hallucination check]
  GRD --> EVAL[(Eval harness: golden Q&A, citation faithfulness)]
  GRD --> WEB
  ADMIN[Admin: quản lý KB + user + xem log] --> WEB
```

**Các lớp:**
1. **Identity & Profile** — 1 user, nhiều "vai" (resident_id, guest_id, rider_id). Profile quyết định trợ lý được phép trả lời/hành động gì.
2. **Orchestrator/Router** — phân loại intent + domain (Haiku 4.5, rẻ/nhanh), định tuyến tới adapter đúng; nhận diện yêu cầu xuyên domain.
3. **VinRAG Core (lõi tái dùng)** — ingest → chunk → embed → pgvector → retrieve → rerank → generate **bắt buộc trích nguồn**; nếu không tìm thấy → từ chối, không bịa.
4. **Domain Adapter** — chỉ là **config + knowledge base + tool set** riêng cho mỗi domain (chứng minh tính tái dùng: thêm domain = thêm config, không sửa core).
5. **Agentic Action Layer** — khi user muốn *thực thi* (không chỉ hỏi), Opus 4.8 lập kế hoạch + gọi tool (mock backend), có **gate xác nhận** trước hành động khó đảo ngược.
6. **Guardrail + Eval** — kiểm faithfulness (câu trả lời có khớp nguồn không), chặn ảo giác, refusal-on-unknown; eval harness chấm tự động trên golden set.

---

## 4. Tech stack & lựa chọn model (giá chính xác)

| Tầng | Lựa chọn | Ghi chú |
|---|---|---|
| Frontend | **Next.js + Tailwind** | UI/UX hoàn chỉnh (khớp tiêu chí chấm) |
| Backend | **FastAPI** (Python) | khớp định hướng đề bài |
| Auth/RBAC | Auth.js / Clerk hoặc JWT tự build | 3 vai: resident/staff/admin |
| Vector DB | **pgvector** (Postgres) | rẻ, 1 hạ tầng, đủ cho MVP |
| LLM Gateway | **LiteLLM / OpenRouter** | routing đa model + fallback + theo dõi cost |
| Phân loại intent (rẻ) | **Haiku 4.5** — `claude-haiku-4-5` | $1/$5 /1M token |
| Trả lời RAG (chính) | **Sonnet 4.6** — `claude-sonnet-4-6` | $3/$15 — ngựa thồ |
| Agent/reasoning khó | **Opus 4.8** — `claude-opus-4-8` | $5/$25 — chỉ khi cần |
| Giảm chi phí | **Prompt caching** (cache KB context, −~90%) + **Batch API** cho ingest | đòn bẩy "giá Việt" |
| Deploy | Vercel (FE) + Railway/Render (BE) + Supabase (Postgres+pgvector) | có URL online, free tier đủ demo |

**Quy tắc routing:** Haiku phân loại & truy vấn đơn giản → Sonnet 4.6 sinh câu trả lời có trích nguồn → Opus 4.8 chỉ khi cần lập kế hoạch đa bước/hành động. Prompt caching cho phần knowledge-base lặp lại.

---

## 5. Dữ liệu (không cần dữ liệu thật nhạy cảm)

- **Vinhomes:** FAQ dịch vụ/tiện ích/phí công khai trên web Vinhomes + tự soạn bộ quy định cư dân giả lập.
- **Vinpearl:** thông tin dịch vụ/gói nghỉ dưỡng công khai.
- **XanhSM:** chính sách dịch vụ/giá/khu vực công khai.
- **Hành động:** mock backend (DB giả lập yêu cầu bảo trì, lịch tiện ích, đặt xe).
> 📌 Ghi rõ trong báo cáo: dùng dữ liệu công khai/giả lập → tránh rủi ro pháp lý, vẫn chứng minh kiến trúc.

---

## 6. Eval & Guardrail (điểm cộng lớn, ít team làm)

- **Golden Q&A set** (~50–100 câu/domain) có đáp án + nguồn chuẩn.
- **Citation faithfulness**: câu trả lời có trích đúng nguồn không (LLM-as-judge + check overlap).
- **Refusal-on-unknown**: hỏi ngoài KB → phải từ chối, không bịa.
- **Cross-domain test**: yêu cầu xuyên 3 domain trả lời đúng ngữ cảnh.
- Hiển thị **dashboard eval** trong admin → gây ấn tượng "có đo lường chất lượng".

---

## 7. Lộ trình build (gợi ý 6 tuần, team 2 người)

| Tuần | Mục tiêu | Người A | Người B |
|---|---|---|---|
| 1 | Setup + ingest + pgvector | Backend/RAG core | FE skeleton + Auth |
| 2 | RAG có trích nguồn (1 domain Vinhomes) | RAG + citation | Chat UI + RBAC |
| 3 | Thêm 2 domain qua adapter (chứng minh tái dùng) | Adapter config | Admin KB/user mgmt |
| 4 | Identity hợp nhất + routing xuyên domain | Orchestrator | Profile đa vai UI |
| 5 | Agentic actions (2 tool) + guardrail | Action layer + guardrail | Confirm-action UI |
| 6 | Eval harness + dashboard + deploy + polish | Eval | Deploy + UX hoàn thiện |

---

## 8. Demo đạt tiêu chí chấm (checklist)

- ✅ Web app **deployed online có URL**.
- ✅ **Đăng nhập + RBAC** 3 vai (resident/staff/admin).
- ✅ **UI/UX hoàn chỉnh** (chat + dashboard + admin).
- ✅ **Quản lý user** + quản lý knowledge base.
- ✅ KHÔNG phải notebook/CLI/localhost.
- ➕ Điểm cộng: trích nguồn, cross-domain, agentic action, eval dashboard.

---

## 9. Rủi ro & giảm thiểu

| Rủi ro | Giảm thiểu |
|---|---|
| Scope quá rộng (3 domain) | MVP: mỗi domain chỉ 1 KB nhỏ + 2 action; core tái dùng nên thêm domain rẻ |
| Chi phí token | Haiku cho phân loại + prompt caching KB + Sonnet mặc định, Opus hạn chế |
| Ảo giác | RAG bắt buộc trích nguồn + refusal-on-unknown + eval harness |
| Agentic phức tạp | Chỉ 2 action mock + gate xác nhận; bắt đầu workflow, không over-engineer |
| Dữ liệu thật | Dùng công khai/giả lập, nêu rõ trong báo cáo |

---

## 10. Vì sao đề này ăn điểm

1. **Khác biệt:** platform tái dùng + cross-domain + citation + agentic — vượt "1 chatbot RAG" mà phần lớn team làm.
2. **Đúng tinh thần Vingroup:** tích hợp hệ sinh thái.
3. **Có chiều sâu kỹ thuật để kể chuyện:** routing đa model, prompt caching, guardrail, eval.
4. **Vẫn an toàn về deploy:** lõi vẫn là RAG chuẩn (rủi ro thấp), chỉ thêm lớp tích hợp.

> Nếu thấy 3 domain vẫn nhiều → **rút còn 2 domain (Vinhomes + XanhSM)** vẫn giữ trọn ý "engine tái dùng + cross-domain".
