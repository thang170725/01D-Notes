urllib là thư viện có sẵn trong Python, dùng để giao tiếp với Internet hoặc các dịch vụ thông qua HTTP/HTTPS.

Nói đơn giản, urllib giúp chương trình Python gửi yêu cầu đến một server, nhận dữ liệu trả về và xử lý dữ liệu đó.

Ví dụ trong dự án Zalo Bot của bạn, urllib có thể dùng để Python giao tiếp với Zalo Bridge thông qua địa chỉ http://127.0.0.1:8787.
1. urllib dùng để làm gì?
Một số công việc phổ biến:
Chức năng	Ý nghĩa
Gửi GET	Lấy dữ liệu từ server
Gửi POST	Gửi dữ liệu lên server
Gửi PUT	Cập nhật dữ liệu
Gửi DELETE	Xóa dữ liệu
Tải file	Download ảnh, PDF, dữ liệu
Đọc response	Nhận dữ liệu server trả về
Xử lý lỗi HTTP	Bắt lỗi 404, 500, 403...
2. Các module thường dùng trong urllib
urllib được chia thành nhiều module nhỏ.
Module	Công dụng
urllib.request	Gửi HTTP request, tải dữ liệu
urllib.parse	Xử lý URL, mã hóa tham số URL
urllib.error	Xử lý lỗi HTTP và URL
urllib.response	Làm việc với HTTP response
3. Các cú pháp thường dùng
A. Gửi GET request
Lấy dữ liệu từ server.
from urllib.request import urlopenurl = "https://httpbin.org/get"response = urlopen(url)data = response.read().decode("utf-8")print(data)
Kết quả giả định:
{
  "url": "https://httpbin.org/get",
  "method": "GET"
}
B. Gửi POST request
Gửi dữ liệu lên server.
import jsonfrom urllib.request import Request, urlopenurl = "https://httpbin.org/post"data = {    "username": "admin",    "message": "Hello Zalo"}body = json.dumps(data).encode("utf-8")request = Request(    url,    data=body,    headers={"Content-Type": "application/json"},    method="POST")response = urlopen(request)print(response.read().decode("utf-8"))
Kết quả giả định:
{
  "json": {
    "username": "admin",
    "message": "Hello Zalo"
  }
}
C. Xử lý lỗi HTTP
from urllib.error import HTTPError, URLErrorfrom urllib.request import urlopentry:    response = urlopen("https://example.com/api")    print(response.status)except HTTPError as e:    print("Lỗi HTTP:", e.code)except URLError as e:    print("Lỗi kết nối:", e.reason)
Ví dụ kết quả:
Lỗi HTTP: 404
D. Mã hóa URL
from urllib.parse import urlencodeparams = {    "name": "Nguyen Van A",    "age": 25}url = "https://example.com?" + urlencode(params)print(url)
Kết quả:
https://example.com?name=Nguyen+Van+A&age=25
4. Áp dụng vào dự án Zalo Bot của bạn
Trong đoạn code đăng nhập Zalo mà bạn từng đưa, có đoạn:
from urllib.request import Request, urlopenfrom urllib.error import HTTPError, URLError
Và:
BRIDGE = "http://127.0.0.1:8787"
Cơ chế hoạt động:
Python Zalo Bot

Tạo HTTP Request bằng urllib
HTTP Request
Zalo Bridge

127.0.0.1:8787
Xử lý yêu cầu và trả JSON
Python Zalo Bot

Nhận và xử lý response
Ví dụ:
- Python yêu cầu Bridge cung cấp mã QR đăng nhập.
- Bridge trả về dữ liệu QR.
- Python nhận dữ liệu và lưu thành file qr/qr.png.
5. urllib và requests khác nhau thế nào?
Tiêu chí	urllib	requests
Có sẵn trong Python	Có	Không
Cần cài đặt	Không	pip install requests
GET / POST	Có	Có
Xử lý JSON	Phải tự xử lý	Tiện hơn
Cú pháp	Hơi dài	Đơn giản
Phù hợp	Thư viện chuẩn, tác vụ HTTP cơ bản	API, ứng dụng cần HTTP tiện lợi
Kết luận: Với dự án Zalo Bot, bạn có thể sử dụng urllib mà không cần cài thêm thư viện. Nếu muốn code API dễ đọc, dễ bảo trì hơn thì requests cũng là một lựa chọn tốt.

Lưu ý: urllib không phải thư viện chuyên xử lý Zalo. Nó chỉ là công cụ giúp Python giao tiếp với Zalo Bridge.