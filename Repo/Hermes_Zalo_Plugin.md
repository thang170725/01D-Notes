BƯỚC 1: Hiểu repo này là gì?
Đầu tiên, hãy quên những từ kỹ thuật như API, WebSocket, SSE, Gateway đi.

Hãy tưởng tượng bạn có một nhân viên trợ lý tên là Hermes.

Nhân viên này rất thông minh, có thể đọc tài liệu, viết code, tra cứu dữ liệu và làm nhiều công việc khác.

Nhưng Hermes không có tài khoản Zalo để nói chuyện với bạn.

Bạn muốn ngồi ở nhà, mở Zalo trên điện thoại và nhắn:

"Kiểm tra giúp tôi tình hình công việc hôm nay."

Làm thế nào để Hermes nhận được tin nhắn đó?

Đó chính là nhiệm vụ của hermes-zalo-plugin.
Ví dụ đời thực










Bạn

Gửi tin nhắn trên Zalo



hermes-zalo-plugin
Người đưa thư

Nhận tin nhắn từ bạn và chuyển đến Hermes.












Hermes Agent

Bộ não xử lý và tạo câu trả lời


Câu trả lời đi ngược lại qua plugin











Bạn nhận được câu trả lời trên Zalo.



Bạn chỉ cần nhớ 3 thành phần
Thành phần	Vai trò
Zalo	Nơi bạn nhắn tin
hermes-zalo-plugin	Cầu nối truyền tin
Hermes Agent	Bộ não AI

Một điều rất quan trọng:

Plugin không phải là AI. Nó chỉ giúp Zalo và AI giao tiếp với nhau.

Ví dụ nếu Hermes đang sử dụng model Qwen thì plugin không quan tâm đó là Qwen, Llama hay DeepSeek. Nó chỉ chịu trách nhiệm chuyển tin nhắn qua lại.