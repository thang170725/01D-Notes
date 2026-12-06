- [Redis (một cuốn sổ ghi chú siêu nhanh)](#redis-một-cuốn-sổ-ghi-chú-siêu-nhanh)
---
# Redis (một cuốn sổ ghi chú siêu nhanh)
```bash
Nó không phải database. Đặc điểm:
    - Đọc: khoảng vài trăm micro giây đến vài mili giây.
    - Ghi: rất nhanh.
    - Có thể tự xóa dữ liệu sau một thời gian (TTL).
    - Không dùng để lưu dữ liệu quan trọng lâu dài.
```
**So sánh giữa mariaDB và Redis**
```bash
- MariaDB: User -> SELECT -> Đọc từ ổ cứng
- Redis: User -> GET -> Đọc trực tiếp từ RAM # RAM nhanh hơn SSD rất nhiều.
```
**Trong AI Agent, thường có 4 mục đích lớn**
```bash
1. Session
    Ví dụ:
        User đăng nhập. -> Sau khi login thành công.
            Server tạo
                session_id: abc123xyz
                Redis lưu
                Key session:abc123xyz
                ↓
                Value
                    { 
                        user_id:15,
                        role:"premium",
                        expire:30 phút
                    }
            
            Lần request tiếp theo.
                Browser gửi
                    Cookie
                    abc123xyz

                Server
                ↓
                Redis
                ↓
                Lấy được: user_id=15 (Không cần query MariaDB) -> Nhanh hơn.

    Session Pipeline
        Login
        ↓
        MariaDB
        ↓
        Password đúng
        ↓
        Redis (session:abc123)
        ↓
        Browser lưu Cookie
        ↓
        Request mới
        ↓
        Redis
        ↓
        User

2. Cache
    Ví dụ: Có API GET /exercises
        Trong DB: 10000 bài tập
        Mỗi request: SELECT * FROM exercise -> Tốn.
        Thay vào đó. Lần đầu:
            Client
            ↓
            MariaDB
            ↓
            10000 exercise
            ↓
            Redis Cache
        Lần sau
            Client
            ↓
            Redis
            ↓
            Trả luôn: Không cần query SQL.

3. Conversation State
    Đây là phần AI Agent dùng rất nhiều.

    Ví dụ.
        Bạn chat
            User: Tôi muốn giảm cân.
            AI  : Được.
        Sau đó
            User: Nam. 25 tuổi. 70kg. Rồi. Tôi nên ăn gì? Nếu AI không nhớ. Nó sẽ hỏi lại.
            Redis sẽ lưu. conversation:abc
                {
                    goal:"lose weight",
                    gender:"male",
                    age:25,
                    weight:70
                }
        Lần prompt sau.
            AI đọc.
            ↓
            Biết ngay.

    Pipeline
        Prompt
        ↓
        Redis
        ↓
        Conversation State
        ↓
        LLM
        ↓
        Update State
        ↓
        Redis

4. Pending Actions
    Đây là phần rất nhiều AI Agent production sử dụng.

    Ví dụ.
        User: Đặt lịch tập cho ngày mai.
        AI  : Bạn có chắc không?
        User: Chưa trả lời.
            Redis lưu: pending_action {
                type:"create_workout",
                date:"tomorrow"
            }

        5 phút sau.
            User: Đồng ý.
            AI
            ↓
            Redis
            ↓
            Ồ. Đang chờ action
            ↓
            Thực hiện luôn.

        Nếu không có Redis. AI sẽ quên.

    Pipeline
        User
        ↓
        AI
        ↓
        Pending Action
        ↓
        Redis
        ↓
        Sau User: OK
        ↓
        Redis
        ↓
        Action
        ↓
        Database
```