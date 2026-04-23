# Day 16 Submission — Track 1 Phase 2
## Members
**Họ và tên**: Phạm Hoàng Kim Liên  
**MSSV**: 2A202600260

---

## 1. Idea reframed

Original idea:
> Phát triển một AI chatbot hỗ trợ người đi khám bệnh tại bệnh viện, giúp họ nắm rõ các thủ tục, biết cần đến khoa/phòng nào, và theo dõi tiến trình khám từ lúc đăng ký đến khi nhận kết quả.

Reframed as a product opportunity:
> Người đến bệnh viện thường bị mơ hồ, lạc lối và mất nhiều thời gian chờ đợi vì không biết quy trình khám cụ thể: đăng ký ở đâu, đi khoa nào, lấy kết quả chỗ nào và bao lâu thì có. Trong khi đó, bệnh viện có hàng nghìn bệnh nhân mỗi ngày, nhân viên và bác sĩ không thể giải đáp toàn bộ thắc mắc của từng người. AI có khả năng hội thoại tự nhiên, xử lý đồng thời nhiều yêu cầu và cung cấp thông tin chính xác theo thời gian thực—đây là giải pháp lý tưởng để lấp đầy khoảng trống này.

---

## 2. Customer / Segment Card

- **Segment name:** Bệnh nhân và người nhà đến khám tại bệnh viện
- **Operational context:** Người dùng đang ở trong hoặc chuẩn bị đến bệnh viện, thường lo lắng, không rành quy trình, cần được hướng dẫn nhanh và chính xác.
- **Recurring workflow:** Đến cổng → hỏi bảo vệ/lễ tân → tìm quầy đăng ký → ngồi chờ → hỏi thêm về phòng khám → đi khám → hỏi lại chỗ nhận kết quả → chờ đợi không rõ thời gian.
- **Pain moment:** Bệnh nhân mất thời gian hỏi thăm nhiều người, không biết mình cần làm gì tiếp theo, bực bội vì phải chờ đợi mà không có thông tin gì.
- **Why now:** Generative AI và NLP đã đủ mạnh để xây dựng chatbot hiểu ngữ cảnh tiếng Việt, tích hợp với hệ thống đặt lịch/quản lý bệnh viện để cung cấp thông tin thực tế.
- **Access path:** Kiosk tại bệnh viện, ứng dụng di động, QR code tại các điểm chờ, website bệnh viện.

One-sentence description:
> Người đến bệnh viện cần một trợ lý AI thông minh có thể hướng dẫn từng bước quy trình khám bệnh, từ đăng ký đến nhận kết quả, thay thế cho việc hỏi thăm mệt mỏi và chờ đợi không biết đến khi nào.

---

## 3. Need Map (2-3 needs)

### Need #1 — Hướng dẫn quy trình đăng ký và điều hướng trong bệnh viện

- **Statement (TBD):** Người đến khám cần biết ngay: đăng ký ở đâu, cần mang giấy tờ gì, và phải đến phòng/khoa nào dựa trên triệu chứng của mình.
- **Current workaround:** Hỏi bảo vệ, lễ tân, hoặc đi lòng vòng tìm bảng hiệu; đôi khi phải quay lại quầy vì thiếu giấy tờ.
- **Pain signal:** Bệnh nhân mệt mỏi, căng thẳng, dễ bỏ sót bước quan trọng, đặc biệt là người lớn tuổi hoặc đến bệnh viện lần đầu.
- **Evidence / proxy evidence:** Tại các bệnh viện lớn như Bạch Mai, Chợ Rẫy, người đến khám thường hỏi bảo vệ hàng chục lần một ngày về cùng một loại thông tin.
- **Why underserved:** Bảng thông báo tĩnh và website bệnh viện không đủ tương tác; nhân viên không thể phục vụ hàng nghìn người cùng lúc.

### Need #2 — Theo dõi tiến trình và thời gian chờ theo thời gian thực

- **Statement (TBD):** Bệnh nhân cần biết mình đang ở bước nào trong quy trình, còn bao lâu đến lượt, và khi nào có thể lấy kết quả xét nghiệm/chẩn đoán.
- **Current workaround:** Ngồi chờ thụ động, hỏi nhân viên nhiều lần, hoặc đứng xếp hàng theo dõi màn hình số thứ tự.
- **Pain signal:** Lo lắng, không dám rời chỗ, bỏ lỡ lượt, hoặc phải quay lại nhiều lần chỉ vì không biết khi nào có kết quả.
- **Evidence / proxy evidence:** Đây là phàn nàn phổ biến nhất trên các diễn đàn và fanpage bệnh viện — "chờ cả buổi không biết đến khi nào".
- **Why underserved:** Hệ thống xếp hàng điện tử hiện tại chưa được tích hợp với AI tư vấn; bệnh nhân chỉ thấy số thứ tự nhưng không hiểu nghĩa.

### Need #3 — Tư vấn sơ bộ về triệu chứng và gợi ý khoa phù hợp

- **Statement (TBD):** Trước khi đăng ký, người dùng cần được gợi ý nên khám ở khoa nào dựa trên mô tả triệu chứng của mình để không bị điều chuyển lòng vòng giữa các phòng.
- **Current workaround:** Tự đoán hoặc hỏi người thân, đôi khi đăng ký sai khoa và phải làm lại từ đầu.
- **Pain signal:** Mất thêm thời gian, tốn phí đăng ký lại, và tăng tải cho hệ thống bệnh viện.
- **Evidence / proxy evidence:** Nhiều bệnh viện ghi nhận tỷ lệ bệnh nhân đến sai khoa chiếm đáng kể, làm tắc nghẽn luồng khám.
- **Why underserved:** Không có công cụ tư vấn tự động theo triệu chứng bằng ngôn ngữ tự nhiên tại điểm tiếp nhận.

---

## 4. Strategy Statement

For **bệnh nhân và người nhà đến khám tại các bệnh viện lớn**  
who struggle with **việc không biết quy trình khám, lạc lối trong bệnh viện và chờ đợi không có thông tin**,  
our product helps them **hoàn thành toàn bộ hành trình khám bệnh một cách chủ động và không lo lắng**  
through **một AI chatbot hội thoại tự nhiên, tích hợp thời gian thực với hệ thống bệnh viện**,  
unlike **bảng thông báo tĩnh, lễ tân quá tải, hay website bệnh viện không có tương tác**,  
because we can leverage **khả năng xử lý ngôn ngữ tự nhiên tiếng Việt và tích hợp API với hệ thống quản lý bệnh viện (HIS) hiện có**.

---

## 5. Moat Hypothesis

**Moat mechanism:** Data flywheel từ hành vi bệnh nhân + tích hợp sâu hệ thống bệnh viện

If we deploy **tại 5–10 bệnh viện lớn trong 12 tháng**, the following improve:
1. **Độ chính xác của gợi ý khoa/phòng khám** — càng nhiều ca khám, AI càng học được pattern triệu chứng → phòng đúng hơn.
2. **Tốc độ phản hồi và độ phủ thông tin** — dữ liệu quy trình của từng bệnh viện được cập nhật và cá nhân hóa theo từng cơ sở.
3. **Lòng tin của người dùng** — lịch sử khám cá nhân hóa trải nghiệm, tăng tỷ lệ quay lại dùng.

Why competitors cannot easily replicate this:
> Đây không chỉ là chatbot thông thường — giá trị cốt lõi nằm ở **tích hợp sâu với HIS (Hospital Information System)** của từng bệnh viện, dữ liệu lịch sử ca khám, và sự tin tưởng từ phía bệnh viện. Đây là rào cản cao về mặt hợp đồng, kỹ thuật và quan hệ đối tác.

---

## 6. Initial TAM / SAM / SOM view

| Layer | Estimate | Key assumptions | Confidence |
|-------|----------|-----------------|------------|
| TAM | ~$500M–$1B/year (Đông Nam Á) | Thị trường AI y tế khu vực, bao gồm tất cả bệnh viện công/tư | Low |
| SAM | ~$50–$100M/year (Việt Nam) | ~1.200 bệnh viện, ~500M lượt khám/năm, mô hình SaaS per-hospital | Med |
| SOM | ~$1–3M/year (12–24 tháng) | 10–20 bệnh viện lớn tại TP.HCM & Hà Nội, phí triển khai + vận hành | Med |

**Top 3 unknowns requiring further research:**
1. Mức độ sẵn sàng tích hợp API của các bệnh viện công (HIS hiện tại có mở không?)
2. Mô hình doanh thu nào phù hợp: B2B (bệnh viện trả phí) hay B2C (bệnh nhân subscription)?
3. Quy định pháp lý về AI trong y tế tại Việt Nam (Bộ Y tế có yêu cầu gì khi triển khai?)

**Judgment:**
- [x] Worth pursuing now — nhu cầu rõ ràng, công nghệ đủ chín, thị trường chưa có giải pháp chuyên biệt

---

## 7. Positioning Note (2 sentences)

**What we are:**
> Trợ lý AI điều hướng bệnh viện — người bạn đồng hành thông minh giúp bệnh nhân hiểu quy trình, đến đúng khoa và theo dõi tiến trình khám trong thời gian thực, mọi lúc mọi nơi.

**What we are not / not yet:**
> Chúng tôi không phải công cụ chẩn đoán bệnh hay thay thế bác sĩ — chúng tôi chỉ giải quyết bài toán điều hướng và minh bạch hóa quy trình khám.

---

## 8. Self-assessment before Day 17

Trong 6 mắt xích (Idea / Customer / Need / Strategy / Moat / Market Size):
> - **Idea & Customer & Need**: Rõ ràng và thực tế — pain point đã được quan sát trực tiếp, có bằng chứng từ thực tế bệnh viện lớn tại Việt Nam.  
> - **Strategy**: Khả thi về mặt kỹ thuật, nhưng cần xác nhận lại khả năng tích hợp HIS với từng bệnh viện cụ thể.  
> - **Moat**: Hợp lý về lý thuyết, nhưng cần kiểm chứng bằng pilot thực tế để đo lường data flywheel.  
> - **Market Size**: Ước lượng còn sơ bộ, cần nghiên cứu thêm số liệu từ Bộ Y tế và báo cáo thị trường.

Open questions muốn khám phá thêm ở Day 17:
1. Bệnh viện sẵn sàng chi bao nhiêu/năm cho giải pháp này? Ai là người quyết định mua (procurement)?
2. Liệu có thể bắt đầu bằng một use case nhỏ hơn (ví dụ: chỉ hướng dẫn đăng ký và điều hướng) để validate nhanh hơn không?
3. Đối thủ cạnh tranh gián tiếp (app bệnh viện, Google Maps trong bệnh viện) đang làm tốt đến đâu, và khoảng trống nào họ chưa phủ?