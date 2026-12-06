# Bài toán cân bằng khi tải nặng
```bash
Trong CNTT, bài toán bạn đang hỏi thường được gọi là High Concurrency (xử lý đồng thời cao), Traffic Spike (lưu lượng truy cập tăng đột biến) và Scalability (khả năng mở rộng hệ thống).

Đây là một trong những bài toán quan trọng nhất khi xây dựng hệ thống thực tế.

Ví dụ, bạn xây dựng một website bán vé concert:
- Bình thường có 500 người truy cập cùng lúc.
- Khi mở bán vé, 100.000 người cùng truy cập trong 1 phút.
- Hàng chục nghìn người cùng nhấn nút mua vé.
- Database phải xử lý hàng chục nghìn yêu cầu đọc/ghi.
- Nếu không thiết kế tốt, website có thể bị treo, timeout hoặc bán vượt số lượng vé thực tế.
Điều quan trọng: Không phải cứ tăng cấu hình server là giải quyết được. Phải thiết kế hệ thống để chịu tải.
1. Nhìn tổng thể: Làm sao xử lý tải lớn?
medium.com
Một kiến trúc cơ bản sẽ có:
              100.000 USERS
                    |
                    v
              CDN / WAF
                    |
                    v
              LOAD BALANCER
                    |
          +---------+---------+
          |         |         |
          v         v         v
        API 1     API 2     API 3
          |         |         |
          +---------+---------+
                    |
              +-----+-----+
              |           |
              v           v
            REDIS       QUEUE
              |           |
              v           v
           DATABASE    WORKERS
Mỗi thành phần giải quyết một vấn đề khác nhau.
2. Những kỹ thuật quan trọng
2.1. Load Balancing – Cân bằng tải
designgurus.substack.com
Giả sử có 10.000 request/giây.

Nếu chỉ có một server xử lý:
10.000 requests/s
        |
        v
    SERVER 1
Server có thể quá tải.

Thay vào đó, sử dụng Load Balancer:
             10.000 requests/s
                      |
                      v
                LOAD BALANCER
                 /     |     \
                v      v      v
              API 1  API 2  API 3
              3.300  3.300  3.400
Load Balancer phân phối request sang nhiều server.

Một số thuật toán:
- Round Robin: Luân phiên phân phối request.
- Least Connections: Ưu tiên server có ít kết nối.
- Weighted Round Robin: Phân phối theo năng lực server.
Công nghệ: Nginx, HAProxy, AWS ALB, Kubernetes Ingress.

Lưu ý: Load Balancer không tự làm hệ thống mạnh hơn nếu các server phía sau vẫn dùng chung một database đang quá tải.
2.2. Caching – Bộ nhớ đệm
Đây là một trong những cách hiệu quả nhất để giảm tải database.

Ví dụ:

Một trang sản phẩm có 50.000 người cùng xem.

Nếu mỗi request đều truy vấn database:
50.000 requests
       |
       v
   DATABASE
Database phải xử lý 50.000 lượt đọc.

Thay vào đó:
       50.000 requests
               |
               v
             REDIS
               |
         Cache HIT?
          /       \
        YES        NO
         |          |
         v          v
      Trả kết    DATABASE
       quả          |
                    v
                Lưu Redis
Ví dụ:
def get_product(product_id):    cache_key = f"product:{product_id}"    # 1. Kiểm tra Redis    cached = redis.get(cache_key)    if cached:        return json.loads(cached)    # 2. Nếu cache miss thì truy vấn DB    product = db.query(Product).get(product_id)    # 3. Lưu kết quả vào Redis    redis.setex(        cache_key,        300,        json.dumps(product.to_dict())    )    return product
Nếu 50.000 người cùng xem một sản phẩm, phần lớn request có thể được trả về từ Redis thay vì database.

Công nghệ: Redis, Memcached, CDN.
2.3. Message Queue – Hàng đợi xử lý
Đây là kỹ thuật cực kỳ quan trọng khi có nhiều request cùng lúc.

Ví dụ: Hệ thống gửi email tự động.

Có 10.000 người cùng đăng ký tài khoản. Nếu API vừa nhận request vừa gửi email trực tiếp, server có thể phải chờ hàng nghìn tác vụ gửi email hoàn thành.

Thay vào đó:
github.com
10.000 USERS
      |
      v
   API SERVER
      |
      v
  MESSAGE QUEUE
      |
      +----------------+
      |                |
      v                v
   WORKER 1         WORKER 2
      |                |
      v                v
   SEND EMAIL       SEND EMAIL
API chỉ cần:
1. Nhận yêu cầu.
2. Xác thực dữ liệu.
3. Đưa công việc vào Queue.
4. Trả response ngay cho người dùng.
Worker sẽ xử lý công việc ở phía sau.

Ví dụ Python:
# API@app.post("/register")def register(user: UserSchema):    save_user(user)    # Đưa tác vụ vào queue    send_email_task.delay(user.email)    return {        "message": "Đăng ký thành công"    }
Worker:
@celery.taskdef send_email_task(email):    send_email(email)
Công nghệ:
- RabbitMQ
- Apache Kafka
- Redis Queue
- Celery
Điểm quan trọng: Queue giúp hấp thụ lượng request tăng đột biến, nhưng không làm cho công việc biến mất. Nếu tốc độ nhận việc lớn hơn tốc độ xử lý trong thời gian dài, queue vẫn sẽ tăng vô hạn. Vì vậy cần giới hạn tải và kiểm soát backlog.
2.4. Horizontal Scaling – Mở rộng theo chiều ngang
Có hai cách mở rộng server:
Vertical Scaling
Nâng cấp một server:
- CPU mạnh hơn.
- RAM lớn hơn.
- SSD nhanh hơn.
Horizontal Scaling
Thêm nhiều server:
- Server 1.
- Server 2.
- Server 3.
Ví dụ:
Số server	Khả năng xử lý giả định
1	1.000 request/s
2	2.000 request/s
5	5.000 request/s
10	10.000 request/s
Đây là ví dụ lý tưởng. Thực tế không tăng tuyến tính vì còn phụ thuộc database, network, cache và các tài nguyên dùng chung.

Horizontal Scaling thường được sử dụng trong hệ thống lớn.

Các công nghệ:
- Docker.
- Kubernetes.
- AWS Auto Scaling.
- Google Cloud Managed Instance Groups.
2.5. Database Optimization – Tối ưu Database
Đây thường là điểm nghẽn lớn nhất khi hệ thống có nhiều người dùng.

Ví dụ:

100.000 người cùng truy cập API, nhưng tất cả đều truy vấn vào một database duy nhất.

Dù bạn có 20 API server, database vẫn có thể quá tải.

Một số giải pháp:
Kỹ thuật	Tác dụng
Indexing	Tăng tốc độ truy vấn
Connection Pooling	Tái sử dụng kết nối DB
Read Replica	Phân tải truy vấn đọc
Database Sharding	Chia dữ liệu thành nhiều phần
Query Optimization	Tối ưu câu SQL
Partitioning	Chia bảng thành các phân vùng
Ví dụ Read Replica:
             APPLICATION
                  |
          +-------+-------+
          |               |
          v               v
      WRITE DB         READ DB
          |               |
          |          +----+----+
          |          |         |
          v          v         v
        WRITE     REPLICA 1  REPLICA 2
- Ghi dữ liệu vào Database chính.
- Các truy vấn đọc được phân phối sang các Replica.
- Giảm áp lực cho Database chính.
Lưu ý: Read Replica có thể bị trễ đồng bộ, vì vậy những dữ liệu cần đọc ngay sau khi ghi phải có chiến lược phù hợp.
2.6. Rate Limiting – Giới hạn số lượng request
Không phải lúc nào chúng ta cũng có thể đáp ứng tất cả request.

Ví dụ:
- Một IP gửi 10.000 request trong 1 giây.
- Một tài khoản liên tục gọi API.
- Bot gửi hàng triệu request làm nghẽn hệ thống.
Ta có thể giới hạn:
Một IP:
100 requests / phút

Một user:
50 requests / phút

Một API:
1.000 requests / giây
Ví dụ Python với SlowAPI:
from slowapi import Limiterfrom slowapi.util import get_remote_addresslimiter = Limiter(key_func=get_remote_address)@app.get("/api/products")@limiter.limit("100/minute")def get_products():    return {"products": []}
Nếu vượt giới hạn, hệ thống trả HTTP 429 Too Many Requests.

Rate Limiting giúp bảo vệ hệ thống, nhưng cần thiết kế giới hạn phù hợp để không chặn nhầm người dùng thật.
2.7. Auto Scaling – Tự động tăng giảm tài nguyên
Đây là giải pháp rất hữu ích khi có các thời điểm tải tăng đột biến.

Ví dụ:
medium.com
Bình thường:
CPU: 20%

Server: 2
Khi có sự kiện:
CPU: 90%

Server: 2 -> 5 -> 10
Khi hết sự kiện:
CPU: 15%

Server: 10 -> 5 -> 2
Hệ thống tự động tăng hoặc giảm số lượng server theo các chỉ số như:
- CPU.
- RAM.
- Số request.
- Request latency.
- Queue backlog.
Công nghệ:
- Kubernetes HPA.
- AWS Auto Scaling.
- Google Cloud Autoscaler.
Lưu ý: Auto Scaling không phản ứng tức thì. Nếu traffic tăng quá nhanh, bạn vẫn cần chuẩn bị trước năng lực dự phòng.
3. Một ví dụ thực tế: Website bán vé concert
Giả sử bạn xây dựng hệ thống bán 10.000 vé concert.

Vào lúc 10:00 sáng, 100.000 người cùng truy cập để mua vé.

Đây là một tình huống phức tạp hơn việc chỉ xử lý nhiều request.

Bạn phải giải quyết đồng thời:
1. Website không bị sập.
2. Người dùng không phải chờ quá lâu.
3. Không bán vượt quá 10.000 vé.
4. Không có hai người cùng mua một vé.
5. Không mất đơn hàng khi server gặp sự cố.
Tôi sẽ thiết kế như sau:
designgurus.substack.com
Bước 1: Virtual Waiting Room
100.000 người truy cập không có nghĩa là 100.000 người được phép mua vé cùng lúc.

Hệ thống tạo hàng đợi:
       100.000 USERS
              |
              v
       WAITING ROOM
              |
       Giới hạn 2.000
       người vào mua
              |
              v
        BOOKING API
Những người còn lại chờ đến lượt.
Bước 2: Kiểm tra vé bằng Redis
Ví dụ ban đầu có 10.000 vé.

Khi người dùng đặt vé, hệ thống phải giữ chỗ một cách atomic (nguyên tử).

Ví dụ về logic:
def reserve_ticket(ticket_id, user_id):    # Thực hiện thao tác giữ vé atomic    # Chỉ một người có thể giữ một vé    ...
Có thể sử dụng Redis Lua Script hoặc transaction phù hợp để tránh hai người cùng giữ một vé.
Bước 3: Xử lý thanh toán bất đồng bộ
Sau khi giữ chỗ:
USER
 |
 v
RESERVE TICKET
 |
 v
CREATE ORDER
 |
 v
PAYMENT PROCESS
 |
 +------+
 |      |
 v      v
SUCCESS FAILED
 |      |
 v      v
CONFIRM RELEASE
TICKET  TICKET
Ví dụ:
- Người A giữ vé trong 5 phút.
- Người A thanh toán thành công: xác nhận vé.
- Người A không thanh toán: hết hạn giữ chỗ và giải phóng vé.
Cần có cơ chế idempotency để việc retry thanh toán hoặc xử lý message nhiều lần không tạo ra nhiều đơn hàng hay trừ tiền nhiều lần.
Bước 4: Monitoring
Theo dõi liên tục:
- Số lượng request/giây.
- CPU, RAM.
- Database connections.
- API response time.
- Error rate.
- Queue backlog.
- Tỷ lệ thanh toán thành công.
Nếu phát hiện bất thường, hệ thống có thể tự động mở rộng hoặc kích hoạt cơ chế bảo vệ.
4. Tổng hợp các kỹ thuật và vấn đề chúng giải quyết
Kỹ thuật	Vấn đề giải quyết
Load Balancer	Một server nhận quá nhiều request
Redis Cache	Database bị quá tải do đọc nhiều
Message Queue	Quá nhiều tác vụ cần xử lý
Horizontal Scaling	Thiếu năng lực xử lý
Database Optimization	Database trở thành bottleneck
Rate Limiting	Request quá nhiều hoặc bị lạm dụng
Auto Scaling	Traffic tăng giảm đột biến
CDN	Quá nhiều request tải nội dung tĩnh
Circuit Breaker	Một dịch vụ lỗi kéo theo toàn hệ thống
Monitoring	Không phát hiện kịp thời sự cố
5. Nếu xây dựng một hệ thống thực tế, nên bắt đầu từ đâu?
Không nên áp dụng tất cả công nghệ ngay từ đầu. Tôi đề xuất chia thành 3 cấp độ.
Cấp độ 1 – Hệ thống nhỏ
Nên bắt đầu ở đây
- FastAPI hoặc Django.
- PostgreSQL.
- Redis.
- Nginx.
- Docker.
Mục tiêu: Xây dựng ứng dụng có caching, connection pooling và khả năng chạy nhiều API instance.
Cấp độ 2 – Hệ thống chịu tải lớn
- Load Balancer.
- RabbitMQ hoặc Kafka.
- Celery Workers.
- Redis Cluster.
- PostgreSQL Read Replica.
- Prometheus + Grafana.
Mục tiêu: Phân tán công việc, xử lý bất đồng bộ, kiểm soát tải và giám sát.
Cấp độ 3 – Hệ thống quy mô lớn
- Kubernetes.
- Auto Scaling.
- Distributed Database.
- Multi-region Deployment.
- CDN + WAF.
- Distributed Tracing.
Mục tiêu: Chịu tải lớn, có tính sẵn sàng cao và phục hồi khi một thành phần gặp sự cố.
6. Một điều rất quan trọng: Phải Load Test trước khi đưa lên Production
Bạn không thể chỉ nhìn CPU rồi kết luận hệ thống chịu được 100.000 người dùng.

Hãy sử dụng công cụ kiểm thử tải:
- Locust.
- k6.
- Apache JMeter.
Ví dụ với k6:
import http from 'k6/http';
import { sleep } from 'k6';

export const options = {
    vus: 1000,
    duration: '2m',
};

export default function () {
    http.get('http://localhost:8000/api/products');
    sleep(1);
}
Đo các chỉ số:
Chỉ số	Ý nghĩa
RPS	Request mỗi giây
p50 latency	50% request nhanh hơn mức này
p95 latency	95% request nhanh hơn mức này
p99 latency	99% request nhanh hơn mức này
Error rate	Tỷ lệ request lỗi
Throughput	Lượng dữ liệu xử lý
Đặc biệt, hãy kiểm thử cả tình huống traffic tăng đột ngột (Spike Test), không chỉ tăng từ từ.
7. Tư duy quan trọng nhất
Khi thiết kế hệ thống chịu tải lớn, hãy luôn tự hỏi 4 câu:
1. Scale: Nếu lượng người dùng tăng gấp 10 lần thì hệ thống có mở rộng được không?
2. Bottleneck: Thành phần nào sẽ quá tải đầu tiên: API, Redis, Database hay Network?
3. Resilience: Nếu một server hoặc một dịch vụ bị chết thì hệ thống có tiếp tục hoạt động không?
4. Consistency: Nếu 10.000 người cùng thao tác trên một dữ liệu thì có xảy ra sai lệch dữ liệu không?
Đừng chỉ tập trung vào việc làm cho hệ thống xử lý được nhiều request. Phải đảm bảo hệ thống vẫn trả về kết quả chính xác khi có nhiều người thao tác đồng thời.

Tôi gợi ý một bài thực hành rất tốt: Xây dựng một ứng dụng FastAPI + PostgreSQL + Redis + Celery, sau đó dùng Locust giả lập 10.000 người truy cập. Đo hiệu năng trước và sau khi áp dụng caching, queue và horizontal scaling. Đây là cách rất thực tế để hiểu sâu về High Concurrency và System Design.

À, giờ mình hiểu đúng bài toán của bạn rồi. Bạn không hỏi lý thuyết High Concurrency nữa, mà muốn giải quyết một tình huống rất cụ thể:
- Chỉ có 1 máy chủ.
- Có 2 GPU NVIDIA Ada, tổng VRAM 79 GB.
- Chỉ còn khoảng 30 GB VRAM trống dành cho dự án.
- Chạy LLM 7B.
- Cấu hình hiện tại: 16 slots, 32 threads.
- 100 request đến gần như cùng lúc.
- Tổng thời gian xử lý khoảng 37 giây.
- Bạn muốn người cuối cùng không phải đợi 35 giây, mà chỉ đợi tối đa 5–10 giây.
Câu trả lời ngắn: Chưa cần mua thêm server ngay. Có một số cách tối ưu đáng thử trước. Tuy nhiên, nếu 100 request đều phải nhận kết quả hoàn chỉnh trong 5–10 giây thì bạn phải tăng năng lực xử lý thực tế, chứ Load Balancer không tự giải quyết được vấn đề.

Mình lấy ví dụ thật đơn giản để bạn hình dung.
1. Tại sao người cuối cùng phải đợi 35 giây?
Giả sử server của bạn có 16 slots.

Hãy tưởng tượng đây là một quầy phục vụ:
- 100 người cùng đến.
- Có 16 nhân viên.
- Mỗi nhân viên xử lý một người trong khoảng 5,5 giây.
100 request – 16 slots
Slot 1


Slot 2


Slot 3


Slot 4


Slot 5


Slot 6


Slot 7


Slot 8


Slot 9


Slot 10


Slot 11


Slot 12


Slot 13


Slot 14


Slot 15


Slot 16



16 slots đang xử lý 16 request đầu tiên

Đợt	Số request	Thời gian
Đợt 1	16	5,5 giây
Đợt 2	16	5,5 giây
Đợt 3	16	5,5 giây
Đợt 4	16	5,5 giây
Đợt 5	16	5,5 giây
Đợt 6	16	5,5 giây
Đợt 7	4	5,5 giây

~38,5 giây
Mô hình minh họa xử lý theo từng đợt, giả định mỗi đợt mất 5,5 giây.

Đó là lý do request cuối cùng phải chờ lâu.

Điểm quan trọng là: 16 slots không có nghĩa là 100 request được xử lý cùng lúc.
2. Có 4 cách giải quyết mà chưa cần thêm server
Cách 1: Tăng số slots – nhưng phải cẩn thận
Ví dụ bạn tăng từ 16 lên 32 slots.
16 slots
Hiện tại



7 đợt

32 slots


4 đợt
Minh họa nếu mỗi slot vẫn duy trì được tốc độ xử lý như cũ.

Nhưng có một vấn đề:

LLM không giống một API thông thường.

Khi bạn tăng slots:
- Nhiều request cùng sử dụng GPU.
- KV Cache cần nhiều VRAM hơn.
- GPU phải chia sẻ băng thông bộ nhớ.
- Token generation có thể chậm hơn.
Ví dụ:
- 16 slots: mỗi request mất 5 giây.
- 32 slots: mỗi request có thể mất 8 giây.
- 64 slots: mỗi request có thể mất 15 giây.
Đây chỉ là ví dụ minh họa, không phải kết quả benchmark.

Vì vậy, tăng slots không đồng nghĩa tăng throughput tuyến tính.

Bạn cần tìm số slots tối ưu bằng benchmark, không phải cứ tăng càng nhiều càng tốt.
Cách 2: Continuous Batching – Đây là thứ mình muốn bạn tìm hiểu đầu tiên
Đây có thể là giải pháp quan trọng nhất cho bài toán của bạn.

Hãy so sánh hai cách phục vụ LLM.

Cách A – Static batching hoặc xử lý theo từng nhóm cố định
100 request đến
       |
       v
  Xử lý 16 request
       |
    Chờ xong
       |
       v
  Xử lý 16 request
       |
    Chờ xong
       |
       v
  ... tiếp tục


Cách B – Continuous batching

Giả sử có 16 request đang chạy:
- Request 1 hoàn thành.
- Slot của request 1 được giải phóng.
- Request 17 lập tức được đưa vào.
- Request 2 hoàn thành.
- Request 18 được đưa vào.
- Cứ tiếp tục như vậy.








medium.com


Như vậy GPU không phải chờ cả nhóm 16 request hoàn thành mới tiếp nhận nhóm tiếp theo.

Đây chính là cách các inference engine như vLLM tối ưu việc phục vụ nhiều request. Hugging Face cũng mô tả cơ chế này là thay thế request đã hoàn thành bằng request đang chờ ở mỗi bước sinh token. 
Hugging Face+1


Tuy nhiên, cần hiểu đúng: Continuous batching tăng hiệu quả sử dụng GPU và throughput, nhưng không đảm bảo 100 request đều hoàn thành trong 5 giây. Muốn đạt được điều đó vẫn phải đủ năng lực tính toán.
Cách 3: Chia nhỏ câu trả lời để giảm thời gian xử lý
Đây là cách rất thực tế đối với trợ lý ảo.

Ví dụ hiện tại một request yêu cầu LLM sinh 500 tokens.

Nếu model sinh được 50 tokens/giây thì riêng phần sinh nội dung đã mất:
\[
500/50 = 10 \text{ giây}
\]

Bạn có thể giảm số token cần sinh.

Ví dụ:
Trường hợp	Output
Trả lời chi tiết	500 tokens
Trả lời ngắn gọn	150 tokens
Trả về JSON tối giản	80 tokens

Nếu tốc độ sinh token không đổi, giảm output từ 500 xuống 150 tokens sẽ giảm đáng kể thời gian decode.

Với trợ lý ảo, bạn có thể:
- Giảm max_new_tokens.
- Giảm lịch sử hội thoại đưa vào prompt.
- Không gửi toàn bộ tài liệu nếu chỉ cần một phần.
- Dùng model nhỏ hơn cho các tác vụ phân loại, định tuyến.
- Chỉ gọi LLM lớn khi thật sự cần suy luận.
Một điều nữa: Nếu Agent của bạn gọi LLM 4 lần tuần tự, hãy kiểm tra có bước nào có thể gộp lại hoặc chạy song song không.

Ví dụ:
Hiện tại:

LLM 1 -> Tool 1 -> LLM 2 -> Tool 2 -> LLM 3

Tối ưu:

LLM 1 -> Tool 1 và Tool 2 song song -> LLM 2


Chỉ chạy song song những Tool độc lập, không phụ thuộc kết quả của nhau.
Cách 4: Streaming – Người dùng không phải nhìn màn hình chờ 35 giây
Giả sử một câu trả lời cần 10 giây để hoàn thành.

Không Streaming:
0s ------------------------ 10s
                             |
                             v
                       Hiện câu trả lời


Streaming:
0s   1s   2s   3s   4s   ... 10s
 |    |    |    |    |
 v    v    v    v    v
Tôi  có  thể  giúp bạn ...


Người dùng có thể bắt đầu đọc từ giây đầu tiên thay vì chờ đến giây thứ 10.

Đối với trợ lý ảo, mình rất khuyến nghị SSE (Server-Sent Events) hoặc WebSocket tùy nhu cầu.

Nhưng nhớ rằng:

Streaming giảm thời gian chờ cảm nhận, không làm cho model sinh xong câu trả lời nhanh hơn.

3. Cách tận dụng hai GPU của bạn
Đây là phần đáng quan tâm nhất.

Bạn có hai cách bố trí:
Phương án A – Một model chia trên hai GPU (Tensor Parallelism)








blog.squeezebits.com


    1 LLM 7B
        |
     Chia model
     /       \
    v         v
  GPU 1     GPU 2
     \       /
      Kết quả


Hai GPU cùng tham gia tính toán một model.

Có thể giúp phân bổ bộ nhớ và tăng năng lực tính toán, nhưng cần giao tiếp giữa GPU và không phải lúc nào cũng nhanh hơn chạy trên một GPU.

Phương án B – Hai bản model độc lập (Model Replicas)








rohan-paul.com


           LOAD BALANCER
             /       \
            v         v
         GPU 1      GPU 2
         Model A    Model B
         16 slots   16 slots


Mỗi GPU chạy một bản model riêng.

Request được chia đều cho hai GPU.

Đây là phương án rất đáng thử nếu mỗi GPU đủ VRAM để chạy model và KV Cache.

Ví dụ:
- GPU 1 nhận 50 request.
- GPU 2 nhận 50 request.
Nếu mỗi GPU có năng lực xử lý tương đương và độc lập, throughput tổng có thể tăng gần gấp đôi trong điều kiện lý tưởng.

Nhưng có một điểm quan trọng: Bạn nói chỉ còn 30 GB VRAM trống trên tổng hai GPU. Nếu chia đều thì có thể chỉ còn khoảng 15 GB mỗi GPU. Nếu model 7B đang chạy FP16, mỗi bản model cần khoảng 14 GB chỉ riêng trọng số, chưa tính KV Cache và bộ nhớ phụ trợ.

Vì thế, chưa thể kết luận bạn chạy được hai replica.

Bạn phải xem VRAM trống của từng GPU, chứ không chỉ nhìn tổng VRAM.

vLLM có các cơ chế quản lý KV Cache, giới hạn số sequence và batch token; nếu KV Cache không đủ, request có thể bị preempt và phải tính toán lại, làm latency tăng. 
vLLM+1

4. Vậy có cần mua thêm một server không?
Mình sẽ tính ngược từ mục tiêu của bạn.

Hiện tại:
\[
Throughput = \frac{100}{37} \approx 2.7
\]

Tức khoảng 2,7 request hoàn thành mỗi giây.

Muốn 100 request hoàn thành trong:
Mục tiêu	Throughput cần đạt	Mức tăng so với hiện tại
10 giây	10 req/s	3,7 lần
8 giây	12,5 req/s	4,6 lần
5 giây	20 req/s	7,4 lần

Đây là mức throughput trung bình cần đạt cho workload đó, chưa tính biến động thời gian giữa các request.

Nếu tối ưu inference engine, giảm token và dùng hai GPU hiệu quả mà vẫn không đạt mục tiêu thì lúc đó mới nên mở rộng thêm server.

Và nhớ:
- Có 2 server không có nghĩa throughput chắc chắn tăng gấp đôi.
- Load Balancer chỉ phân phối request.
- Muốn tăng năng lực xử lý, server thứ hai phải có tài nguyên inference độc lập.
5. Mình khuyên bạn thực hiện theo thứ tự này
Giai đoạn 1
Ưu tiên cao

Không mua thêm server.
- Kiểm tra inference engine hiện tại.
- Kiểm tra Continuous Batching.
- Bật Streaming.
- Giảm output tokens.
- Đo thời gian từng bước Agent.

Giai đoạn 2

Tối ưu GPU.
- Kiểm tra VRAM từng GPU.
- Đo GPU utilization.
- Kiểm tra KV Cache.
- Benchmark 16, 24, 32 slots.
- Thử model quantization nếu phù hợp.

Giai đoạn 3

Thử hai model replicas nếu đủ VRAM.
- GPU 1 chạy model A.
- GPU 2 chạy model B.
- Load Balancer chia request.

Giai đoạn 4

Nếu vẫn không đạt SLA:
- Thêm server GPU.
- Mỗi server chạy một inference instance.
- Load Balancer phân phối tải.

6. Mình cần 5 thông tin để tư vấn chính xác cho máy chủ của bạn
Không muốn khuyên bạn mua thêm GPU hoặc server khi có thể tối ưu được trên phần cứng hiện tại.

Bạn cho mình biết 5 thông tin sau:
1. Bạn đang dùng inference engine nào?

llama.cpp

vLLM

Ollama

Hugging Face Transformers

TensorRT-LLM

Khác / Không rõ


2. Model 7B đang chạy ở định dạng nào?

FP16 / BF16

INT8

4-bit (AWQ / GPTQ / GGUF Q4...)

Không rõ


3. Hai GPU đang được sử dụng như thế nào?

Một model chia trên 2 GPU

Mỗi GPU chạy một bản model

Một GPU chạy model, GPU kia chạy tác vụ khác

Không rõ


4. Con số 37 giây được đo như thế nào?

Toàn bộ 100 request hoàn thành sau 37 giây

Một request riêng lẻ mất 37 giây

Request cuối bắt đầu trả kết quả sau 35 giây

Chưa đo chính xác


5. Một request trợ lý ảo gọi LLM bao nhiêu lần?

1 lần

2–3 lần

4–5 lần

Nhiều lần, tùy luồng LangGraph

Gửi thông tin để tối ưu hệ thống
Khi có 5 thông tin này, mình có thể đi sâu vào cấu hình thực tế: nên dùng 16 hay 32 slots, có nên chạy hai replicas, có nên chuyển sang vLLM hay không, và cách phân phối request giữa hai GPU.

Mục tiêu của chúng ta là tận dụng tối đa hai GPU hiện có trước, rồi mới tính đến việc mua thêm server.