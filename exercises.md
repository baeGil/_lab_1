# Ngày 1 — Bài Tập & Phản Ánh
## Nền Tảng LLM API | Phiếu Thực Hành

**Thời lượng:** 1:30 giờ  
**Cấu trúc:** Lập trình cốt lõi (60 phút) → Bài tập mở rộng (30 phút)

---

## Phần 1 — Lập Trình Cốt Lõi (0:00–1:00)

Chạy các ví dụ trong Google Colab tại: https://colab.research.google.com/drive/172zCiXpLr1FEXMRCAbmZoqTrKiSkUERm?usp=sharing

Triển khai tất cả TODO trong `template.py`. Chạy `pytest tests/` để kiểm tra tiến độ.

**Điểm kiểm tra:** Sau khi hoàn thành 4 nhiệm vụ, chạy:
```bash
python template.py
```
Bạn sẽ thấy output so sánh phản hồi của GPT-4o và GPT-4o-mini.

---

## Phần 2 — Bài Tập Mở Rộng (1:00–1:30)

### Bài tập 2.1 — Độ Nhạy Của Temperature
Gọi `call_openai` với các giá trị temperature 0.0, 0.5, 1.0 và 1.5 sử dụng prompt **"Hãy kể cho tôi một sự thật thú vị về Việt Nam."**

**Bạn nhận thấy quy luật gì qua bốn phản hồi?** (2–3 câu)
> Khi temperature tăng từ 0.0 lên 1.5, phản hồi chuyển từ trạng thái cực kỳ nhất quán và dễ đoán sang sáng tạo hơn và cuối cùng là trở nên lộn xộn hoặc ngẫu nhiên. Ở mức 1.5, mô hình có xu hướng lặp từ hoặc đưa ra các thông tin không chính xác.

**Bạn sẽ đặt temperature bao nhiêu cho chatbot hỗ trợ khách hàng, và tại sao?**
> Tôi sẽ đặt temperature khoảng **0.0 đến 0.2**. Điều này đảm bảo phản hồi luôn chính xác, nhất quán và đáng tin cậy, vốn là yếu tố quan trọng nhất trong dịch vụ khách hàng để tránh đưa ra thông tin sai lệch.

---

### Bài tập 2.2 — Đánh Đổi Chi Phí
Xem xét kịch bản: 10.000 người dùng hoạt động mỗi ngày, mỗi người thực hiện 3 lần gọi API, mỗi lần trung bình ~350 token.

**Ước tính xem GPT-4o đắt hơn GPT-4o-mini bao nhiêu lần cho workload này:**
> GPT-4o ($0.01/1K tokens) đắt hơn khoảng **16.67 lần** so với GPT-4o-mini ($0.0006/1K tokens). Với 10.5 triệu token mỗi ngày, chi phí GPT-4o sẽ là ~$105 trong khi GPT-4o-mini chỉ khoảng ~$6.3.

**Mô tả một trường hợp mà chi phí cao hơn của GPT-4o là xứng đáng, và một trường hợp GPT-4o-mini là lựa chọn tốt hơn:**
> GPT-4o xứng đáng khi cần giải quyết các bài toán logic phức tạp, lập trình nâng cao hoặc phân tích tài liệu chuyên sâu yêu cầu độ chính xác cao nhất. GPT-4o-mini tốt hơn cho các tác vụ đơn giản, lặp đi lặp lại như tóm tắt văn bản ngắn, phân loại cảm xúc hoặc các ứng dụng chatbot yêu cầu phản hồi nhanh với chi phí thấp.

---

### Bài tập 2.3 — Trải Nghiệm Người Dùng với Streaming
**Streaming quan trọng nhất trong trường hợp nào, và khi nào thì non-streaming lại phù hợp hơn?** (1 đoạn văn)
> Streaming cực kỳ quan trọng trong các ứng dụng chatbot tương tác thời gian thực vì nó giúp giảm "độ trễ cảm nhận", tạo cảm giác ứng dụng đang phản hồi ngay lập tức cho người dùng. Ngược lại, non-streaming phù hợp cho các tác vụ xử lý ngầm, API phục vụ ứng dụng khác hoặc khi bạn cần toàn bộ nội dung phản hồi để xử lý qua một hàm logic khác trước khi hiển thị.


## Danh Sách Kiểm Tra Nộp Bài
- [ ] Tất cả tests pass: `pytest tests/ -v`
- [ ] `call_openai` đã triển khai và kiểm thử
- [ ] `call_openai_mini` đã triển khai và kiểm thử
- [ ] `compare_models` đã triển khai và kiểm thử
- [ ] `streaming_chatbot` đã triển khai và kiểm thử
- [ ] `retry_with_backoff` đã triển khai và kiểm thử
- [ ] `batch_compare` đã triển khai và kiểm thử
- [ ] `format_comparison_table` đã triển khai và kiểm thử
- [ ] `exercises.md` đã điền đầy đủ
- [ ] Sao chép bài làm vào folder `solution` và đặt tên theo quy định 
