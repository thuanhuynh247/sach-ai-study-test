# Phần A: Hiểu NotebookLM theo phương pháp Feynman

Phương pháp Feynman có 4 bước: chọn khái niệm → giải thích đơn giản như dạy cho người mới → tìm lỗ hổng → đơn giản hóa thêm. 

## A.1 NotebookLM là gì?
> **Phép ẩn dụ Feynman:** Hãy tưởng tượng bạn đang thi mở sách. Thay vì trả lời từ trí nhớ (có thể sai), bạn mở đúng trang sách, đọc rồi mới viết câu trả lời. NotebookLM chính là "thí sinh thi mở sách" – tài liệu bạn tải lên là cuốn sách, AI Gemini là thí sinh. Mọi câu trả lời đều có ghi số trang để bạn kiểm tra lại.

NotebookLM là trợ lý nghiên cứu AI của Google, chạy trên nền Gemini. Điểm khác biệt cốt lõi: nó chỉ trả lời dựa trên tài liệu bạn cung cấp, không bịa thông tin từ internet.

## A.2 Bốn khái niệm cốt lõi giải thích đơn giản
1. **RAG = Thi mở sách**: AI mở tài liệu của bạn, tìm đoạn liên quan, rồi mới viết câu trả lời.
2. **Source Grounding = Thủ thư bị nhốt phòng**: AI chỉ được dùng nguồn bạn cho, không được lướt web tự do.
3. **Context Window = Kích thước bàn làm việc**: Khả năng xử lý lượng tài liệu. (Gemini xử lý được 1 triệu token).
4. **Hallucination = Bịa chuyện**: RAG giúp giảm thiểu tình trạng này.

## A.3 So sánh (NotebookLM vs ChatGPT)
| Tiêu chí | NotebookLM | ChatGPT |
| --- | --- | --- |
| Nguồn dữ liệu | Chỉ tài liệu tải lên | Internet + huấn luyện |
| Trích dẫn | Có, chính xác đến đoạn | Không nhất quán |
| Hallucination | Rất thấp | Trung bình - cao |
| Context Window | 1 triệu token | 128K token |

---
**Trắc nghiệm nhanh:**
- [ ] Tính năng nổi bật nhất của NotebookLM là gì?
- [ ] "Source Grounding" nghĩa là gì trong bối cảnh AI?
