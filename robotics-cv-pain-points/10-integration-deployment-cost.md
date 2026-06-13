# Nghiên cứu 10 — Tích hợp hệ thống, bảo trì, chi phí & triển khai

> **Pain point cốt lõi:** Phần khó nhất của CV trong robot **không phải thuật toán** mà là vận hành & tổ chức:
> tích hợp vào pipeline, bảo trì/hiệu chỉnh lại theo thời gian, thiếu nhân lực, ROI mơ hồ, quản lý vòng đời mô hình.
> Phần lớn dự án "chạy được về kỹ thuật" nhưng **không tạo ra giá trị kinh doanh**.

Phạm vi ảnh hưởng: Mọi doanh nghiệp triển khai robot ⚠️⚠️⚠️ — đặc biệt SME & nông nghiệp.

> ⭐ *Đây là nghiên cứu có nhiều claim được kiểm chứng đối kháng thành công nhất (vote thật, không bị rate-limit hoàn toàn) — độ tin cậy cao hơn các báo cáo còn lại.*

---

## 1. Mô tả pain point — thông điệp lớn

Bằng chứng hội tụ về một chủ đề lặp lại: **chế độ thất bại chủ đạo của triển khai CV/AI là vận hành & tổ chức, không phải thuật toán.** Nhiều triển khai vision vẫn kẹt ở vận hành thủ công, tạm bợ (deploy bằng tay, kiểm log thủ công, restart thủ công) — phản ánh MLOps non nớt; dự án "chết trong luyện ngục pilot" (*pilot purgatory*) khi do chuyên gia kỹ thuật sở hữu thay vì lãnh đạo vận hành có trách nhiệm.

## 2. Pain point đã kiểm chứng (confidence cao)

| Phát hiện | Số liệu | Độ tin cậy | Nguồn |
|---|---|---|---|
| **Tỉ lệ thất bại POC→production cao, ROI mơ hồ** | Gartner: **≥30%** dự án GenAI bị bỏ sau POC trước cuối 2025; RAND: **~80.3%** không tạo giá trị; MIT GenAI Divide: **~95%** thấy lợi nhuận đo được bằng 0 | Cao (vote 2-0/3-0) | Gartner, RAND, MIT NANDA |
| **Chất lượng dữ liệu kém là nguyên nhân then chốt** | "Garbage in, garbage out"; ~95% lỗi RAG doanh nghiệp do dữ liệu/ngữ cảnh chứ không phải tham số mô hình | Cao (vote 3-0) | Shelf.io, Tredence |
| **Triển khai thành công đảo ngược phân bổ chi phí (10-20-70 của BCG)** | ~**70%** vào con người & quy trình, **20%** hạ tầng, chỉ **10%** thuật toán | Trung bình (vote 2-1) | BCG, PMI |
| **Mua/hợp tác thành công ~gấp đôi tự xây in-house** | MIT NANDA: ~**67%** (mua/đối tác) vs ~**33%** (tự xây) | Cao (vote 2-1) | MIT NANDA, RTInsights |

→ Gartner quy nguyên nhân bỏ dự án: *"chất lượng dữ liệu kém, kiểm soát rủi ro chưa đủ, chi phí leo thang, hoặc giá trị kinh doanh không rõ ràng"* — đúng các pain point chi phí/ROI.

## 3. Pain point đặc thù CV-robot (chất liệu từ nguồn, verify chưa hoàn tất)

> ⚠️ Các claim dưới đây trích từ nguồn thật nhưng bước verify bị rate-limit (vote 0-0) — coi là **giả thuyết có nguồn** cần kiểm chứng thêm. Đây cũng là *khoảng trống bằng chứng* đáng chú ý: tài liệu sống sót chủ yếu là AI/GenAI tổng quát, **không** đặc thù CV-robot.

- **Tích hợp nhiều tầng hạ tầng:** Triển khai CV production cần video ingestion, orchestration pipeline, model execution, GPU scheduling, data pipeline, deploy automation, monitoring — mỗi tầng thêm điểm gãy ngoài mô hình (Plainsight).
- **Mất khả năng quan sát sau launch:** Đội không biết detection có chạy không, mô hình đã drift chưa, pipeline có đúng không (Plainsight).
- **Mô hình CV suy giảm theo thời gian:** ánh sáng đổi, camera xê dịch/lão hóa, edge case mới → cần validation & recalibration liên tục (Plainsight, vote 1-0).
- **Nợ kỹ thuật ML:** thêm ML tăng nợ kỹ thuật & chi phí bảo trì liên tục; khó theo dõi phụ thuộc và phát hiện khi mô hình sai (arXiv 2203.10923).
- **Edge/TinyML nhân bản phiên bản mô hình:** thiết bị không đồng nhất cần nhiều biến thể quantized/pruned → tăng chi phí vòng đời (arXiv 2203.10923).
- **Monitoring trên edge khó hơn cloud:** dữ liệu ở trên thiết bị, khó tập trung phân tích mà không phá vỡ quyền riêng tư (arXiv 2203.10923).
- **Hạ tầng edge phân mảnh:** nhiều nhà cung cấp, hỗ trợ phần cứng/phần mềm khác nhau, thiếu chuẩn hóa (arXiv 2203.10923).
- **Robots-as-a-Service (RaaS):** chuyển capex→opex, gói kỹ thuật + bảo trì + giám sát từ xa, triển khai nhanh, vá vòng đời từ xa (Automate.org). *(Lưu ý: toàn bộ claim RaaS chưa verify — cần kiểm chứng.)*

## 4. Các cách xử lý hiện đại

1. **MLOps trưởng thành:** Thoát "Level 0/ad hoc" (deploy thủ công, không monitoring) lên CI/CD/CT có giám sát hiệu năng liên tục (Google Cloud MLOps, Azure MLOps Maturity Model).
2. **Đảo ngược phân bổ nguồn lực (10-20-70):** đầu tư mạnh con người & quy trình, không chỉ thuật toán.
3. **Ưu tiên mua/hợp tác hơn tự xây:** thành công ~gấp đôi (MIT NANDA).
4. **Giao quyền sở hữu cho lãnh đạo vận hành** có trách nhiệm, không để chuyên gia kỹ thuật ôm pilot.
5. **Đầu tư chất lượng dữ liệu** trước khi tinh chỉnh mô hình.
6. **(Giả thuyết) RaaS / no-code vision tools** cho SME thiếu nhân lực — cần kiểm chứng thêm.

## 5. Câu hỏi mở (chưa có nguồn đủ mạnh)

- Pain point định lượng thực của CV **riêng cho robot/ROS** (chi phí cảm biến/tính toán, thời gian tích hợp, tần suất recalibration)?
- SME & nông nghiệp trải nghiệm các pain point này thế nào, RaaS có thực sự vá được không?
- Quản lý vòng đời mô hình trên edge có thực sự khó hơn cloud (bằng chứng sơ cấp)?
- No-code vision tools có giảm rào cản thiếu nhân lực & MLOps không?

## Nguồn tham khảo

- Gartner, *30% GenAI projects abandoned after POC by end-2025* — https://www.gartner.com/en/newsroom/press-releases/2024-07-29-gartner-predicts-30-percent-of-generative-ai-projects-will-be-abandoned-after-proof-of-concept-by-end-of-2025
- RAND, *Why AI projects fail* — https://www.rand.org/pubs/research_reports/RRA2680-1.html
- MIT NANDA, *The GenAI Divide: State of AI in Business 2025* — https://mlq.ai/media/quarterly_decks/v0.1_State_of_AI_in_Business_2025_Report.pdf
- BCG 10-20-70 — https://www.pmi.org/blog/ai-transformation-people-insights-bcg
- Shelf.io, *Garbage In, Garbage Out* — https://shelf.io/blog/garbage-in-garbage-out/
- Tredence, *Data Quality in GenAI* — https://www.tredence.com/blog/data-quality-in-generative-ai
- Plainsight, *Why Vision AI Deployments Fail After Launch* — https://plainsight.ai/plainsight-blog/why-vision-ai-deployments-fail-after-launch
- *ML Technical Debt / Edge MLOps* — https://arxiv.org/pdf/2203.10923
- Google Cloud, *MLOps: Continuous delivery & automation pipelines* — https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning
- Automate.org, *Robots-as-a-Service* — https://www.automate.org/robotics/industry-insights/robots-as-a-service-lowers-automation-adoption-barriers-creates-new-opportunities

> *Ghi chú phương pháp: Báo cáo này có 4 phát hiện được kiểm chứng đối kháng thành công (vote thật). Hai claim bị bác bỏ mạnh (0-3) đã được loại: "chi phí tài chính vượt 3-4x" và "pilot fail không phải do dữ liệu xấu". Phần 3 là chất liệu có nguồn nhưng verify chưa hoàn tất do rate-limit.*
