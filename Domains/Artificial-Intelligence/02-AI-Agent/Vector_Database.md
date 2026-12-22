- [ChromaDB  (là một cơ sở dữ liệu vector thường được sử dụng trong các ứng dụng AI đặc biệt là chatbot có khả năng tìm kiếm tài liệu và trả lời câu hỏi dựa trên dữ liệu riêng)](#chromadb--là-một-cơ-sở-dữ-liệu-vector-thường-được-sử-dụng-trong-các-ứng-dụng-ai-đặc-biệt-là-chatbot-có-khả-năng-tìm-kiếm-tài-liệu-và-trả-lời-câu-hỏi-dựa-trên-dữ-liệu-riêng)
---
# ChromaDB  (là một cơ sở dữ liệu vector thường được sử dụng trong các ứng dụng AI đặc biệt là chatbot có khả năng tìm kiếm tài liệu và trả lời câu hỏi dựa trên dữ liệu riêng)
```bash
Nói đơn giản: ChromaDB giúp AI tìm được những nội dung có ý nghĩa tương tự với câu hỏi của người dùng, thay vì chỉ tìm kiếm từ khóa giống nhau.
```
**ChromaDB dùng để làm gì?**
*Ex: Ví dụ về chatbot hỗ trợ tra cứu tài liệu trong nhà máy, gồm**
```bash
- Quy trình vận hành máy móc.
- Quy định an toàn lao động.
- Hướng dẫn bảo trì thiết bị.
- Các báo cáo sản xuất.

Người dùng hỏi: Làm thế nào để xử lý khi máy bơm bị quá nhiệt?
Chatbot cần tìm nội dung liên quan trong tài liệu, kể cả khi tài liệu không chứa chính xác cụm từ "máy bơm bị quá nhiệt". => ChromaDB hỗ trợ việc này bằng cách tìm kiếm theo ngữ nghĩa.
```
**ChromaDB hoạt động như thế nào?**
```bash
1. Tài liệu đầu vào: PDF, Word, TXT, nội dung cơ sở dữ liệu...
2. Chia nhỏ tài liệu (Chunking)
3. Tách tài liệu thành những đoạn văn bản nhỏ
4. Embedding Model: Chuyển văn bản thành vector (dãy số biểu diễn ý nghĩa)
5. Lưu vector, văn bản và metadata; tìm kiếm nội dung tương đồng
6. LLM / Chatbot: Nhận nội dung liên quan và tạo câu trả lời
=> Quy trình này thường được gọi là RAG (Retrieval-Augmented Generation) – sinh câu trả lời có hỗ trợ truy xuất dữ liệu.
```
