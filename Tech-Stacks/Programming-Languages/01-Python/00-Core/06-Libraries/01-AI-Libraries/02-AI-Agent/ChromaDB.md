3. Ví dụ sử dụng ChromaDB bằng Python
Trước tiên, cài đặt:
pip install chromadb
Ví dụ đơn giản:
import chromadb# Tạo databaseclient = chromadb.PersistentClient(    path="./chroma_db")# Tạo collectioncollection = client.get_or_create_collection(    name="tai_lieu_nha_may")# Lưu dữ liệucollection.add(    documents=[        "Máy bơm cần được kiểm tra nhiệt độ định kỳ.",        "Khi động cơ quá nhiệt, cần kiểm tra hệ thống làm mát.",        "Nhân viên phải sử dụng đồ bảo hộ khi vận hành máy."    ],    ids=["doc1", "doc2", "doc3"])# Tìm kiếmresults = collection.query(    query_texts=[        "Cách xử lý động cơ bị nóng"    ],    n_results=2)print(results["documents"])
ChromaDB sẽ tìm ra những đoạn văn bản có ý nghĩa gần với câu hỏi.

Lưu ý: Trong ví dụ này, ChromaDB sử dụng embedding function mặc định; khi triển khai thực tế, bạn có thể cấu hình embedding model phù hợp với tiếng Việt.
4. ChromaDB khác gì SQL Server?
Tiêu chí	SQL Server	ChromaDB
Loại dữ liệu chính	Dữ liệu có cấu trúc	Vector, văn bản, metadata
Tìm kiếm	Theo điều kiện, từ khóa	Theo độ tương đồng ngữ nghĩa
Ví dụ	Tìm nhân viên mã NV001	Tìm tài liệu liên quan đến bảo trì
Ứng dụng	Quản lý nghiệp vụ	AI, chatbot, RAG
Hai loại database này có thể sử dụng cùng nhau, không nhất thiết phải chọn một trong hai.
5. Khi nào nên dùng ChromaDB?
Bạn nên cân nhắc ChromaDB khi xây dựng:
- Chatbot hỏi đáp dựa trên tài liệu nội bộ.
- Hệ thống tìm kiếm tài liệu thông minh.
- Trợ lý AI tra cứu quy trình sản xuất.
- Hệ thống RAG kết hợp LLM.
- Chatbot có khả năng ghi nhớ và truy xuất nội dung hội thoại (khi được thiết kế thêm cơ chế lưu trữ phù hợp).
Một điểm quan trọng: ChromaDB không phải mô hình AI và cũng không tự tạo câu trả lời. Nó chủ yếu đảm nhiệm việc lưu trữ và truy xuất dữ liệu liên quan. LLM mới là thành phần tạo câu trả lời.

Nếu bạn đang phát triển chatbot Python/FastAPI, mình có thể hướng dẫn cách tích hợp ChromaDB vào chatbot hiện tại, từ đọc tài liệu PDF/Word, tạo embedding, lưu vector đến tìm kiếm và đưa kết quả cho LLM trả lời.