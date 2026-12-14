Thư viện base64
Python Standard Library
Dùng để làm gì?

base64 dùng để chuyển dữ liệu nhị phân thành chuỗi ký tự để dễ truyền tải hoặc lưu trữ.

Ví dụ:
- Chuyển ảnh thành chuỗi text.
- Mã hóa file để gửi qua API.
- Chuyển dữ liệu nhị phân thành chuỗi JSON-compatible.
- Giải mã dữ liệu Base64 nhận từ API.
Lưu ý: Base64 không phải mã hóa bảo mật (encryption). Ai cũng có thể giải mã được.
Các cú pháp cơ bản
Hàm	Công dụng
base64.b64encode()	Mã hóa dữ liệu
base64.b64decode()	Giải mã dữ liệu
base64.urlsafe_b64encode()	Mã hóa an toàn cho URL
base64.urlsafe_b64decode()	Giải mã Base64 URL
base64.b32encode()	Mã hóa Base32
base64.b16encode()	Mã hóa Base16

Ví dụ 1: Mã hóa chuỗi văn bản
import base64text = "Hello Python"# Chuyển text thành bytesdata = text.encode("utf-8")# Mã hóa Base64encoded = base64.b64encode(data)print(encoded)print(encoded.decode("utf-8"))



Kết quả giả định:
b'SGVsbG8gUHl0aG9u'
SGVsbG8gUHl0aG9u


Giải thích:
- encode("utf-8"): Chuyển chuỗi thành bytes.
- b64encode(): Mã hóa bytes thành Base64.
- decode("utf-8"): Chuyển bytes thành chuỗi thông thường.
Ví dụ 2: Giải mã Base64
import base64encoded = "SGVsbG8gUHl0aG9u"decoded = base64.b64decode(encoded)print(decoded)print(decoded.decode("utf-8"))



Kết quả:
b'Hello Python'
Hello Python


Ví dụ 3: Mã hóa ảnh thành Base64
import base64with open("avatar.png", "rb") as file:    image_data = file.read()encoded = base64.b64encode(image_data)print(encoded[:50])



Kết quả giả định:
b'iVBORw0KGgoAAAANSUhEUgAA...'


Ứng dụng trong AI Agent:

Khi Agent cần gửi ảnh cho LLM thông qua API, dữ liệu ảnh có thể được chuyển thành Base64 để truyền đi (tùy API).