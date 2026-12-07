Thư viện contextlib trong Python dùng để làm gì?
contextlib là thư viện có sẵn trong Python (không cần cài đặt bằng pip), dùng để quản lý tài nguyên và xử lý các thao tác trước, trong và sau khi thực hiện một khối lệnh with.

Nói đơn giản: contextlib giúp bạn viết code gọn hơn, tránh quên đóng tài nguyên và đảm bảo các thao tác dọn dẹp được thực hiện ngay cả khi chương trình xảy ra lỗi.
1. Trước tiên: Hiểu with trong Python
Bạn thường gặp đoạn code:
with open("data.txt", "w") as file:    file.write("Hello Python")
Ý nghĩa:
1. Mở file data.txt.
2. Gán đối tượng file vào biến file.
3. Thực hiện lệnh ghi dữ liệu.
4. Khi ra khỏi khối with, Python tự động đóng file.
Kể cả khi xảy ra lỗi trong khối with, file vẫn được đóng.

Nếu không dùng with, bạn phải tự quản lý:
file = open("data.txt", "w")try:    file.write("Hello Python")finally:    file.close()
Bạn thấy đấy, with giúp code gọn hơn rất nhiều.

Vậy contextlib làm gì?

Nó cung cấp các công cụ giúp bạn tự tạo và quản lý những khối with tương tự như trên.
2. Các chức năng thường dùng trong contextlib
Có một số chức năng quan trọng:
Chức năng	Công dụng
@contextmanager	Tạo context manager từ một hàm
closing()	Tự động gọi close()
suppress()	Bỏ qua một số exception được chỉ định
redirect_stdout()	Chuyển hướng dữ liệu print()
redirect_stderr()	Chuyển hướng thông báo lỗi
ExitStack()	Quản lý nhiều context manager linh hoạt
nullcontext()	Tạo context manager không thực hiện thao tác gì
Chúng ta đi từng cái với ví dụ.
3. @contextmanager – Tự tạo context manager
Đây là chức năng quan trọng nhất khi học contextlib.

Giả sử bạn muốn tạo một khối with để thông báo khi bắt đầu và kết thúc công việc.

Thông thường, bạn có thể viết class:
class MyContext:    def __enter__(self):        print("Bắt đầu")    def __exit__(self, exc_type, exc_val, exc_tb):        print("Kết thúc")
Sử dụng:
with MyContext():    print("Đang xử lý...")
Kết quả:
Bắt đầu
Đang xử lý...
Kết thúc
Nhưng viết class như vậy hơi dài.

contextlib cho phép bạn viết ngắn hơn bằng @contextmanager.
Ví dụ:
from contextlib import contextmanager@contextmanagerdef my_context():    print("Bắt đầu")    yield    print("Kết thúc")with my_context():    print("Đang xử lý...")
Kết quả:
Bắt đầu
Đang xử lý...
Kết thúc
Giải thích từng dòng:
- @contextmanager: Biến hàm thành một context manager.
- print("Bắt đầu"): Chạy trước khi vào khối with.
- yield: Điểm tạm dừng, chuyển quyền thực thi vào bên trong khối with.
- print("Kết thúc"): Chạy khi thoát khỏi khối with.
Bạn có thể hình dung:
1. Trước yield

Khởi tạo tài nguyên
2. yield

Cho phép chạy code bên trong with
3. Sau yield

Dọn dẹp tài nguyên
Ví dụ thực tế: Quản lý kết nối database
from contextlib import contextmanager@contextmanagerdef database():    print("Kết nối database")    db = "My Database Connection"    try:        yield db    finally:        print("Đóng kết nối database")with database() as db:    print("Đang truy vấn:", db)
Kết quả:
Kết nối database
Đang truy vấn: My Database Connection
Đóng kết nối database
Ở đây:
- Trước yield: Tạo kết nối.
- yield db: Trả kết nối cho code bên trong with.
- finally: Đảm bảo thực hiện thao tác dọn dẹp khi thoát khỏi with, kể cả khi có exception.
Lưu ý: Đây là ví dụ mô phỏng, chưa tạo kết nối database thật.
4. suppress() – Bỏ qua exception
Giả sử bạn có đoạn code:
try:    x = 10 / 0except ZeroDivisionError:    passprint("Chương trình tiếp tục")
Kết quả:
Chương trình tiếp tục
Bạn có thể viết ngắn hơn bằng suppress():
from contextlib import suppresswith suppress(ZeroDivisionError):    x = 10 / 0print("Chương trình tiếp tục")
Kết quả:
Chương trình tiếp tục
Giải thích:
with suppress(ZeroDivisionError):
Có nghĩa là nếu bên trong khối with xuất hiện lỗi ZeroDivisionError, Python sẽ bỏ qua lỗi đó.

Ví dụ khác:
from contextlib import suppresswith suppress(FileNotFoundError):    with open("abc.txt", "r") as file:        print(file.read())print("Hoàn thành")
Nếu abc.txt không tồn tại:
Hoàn thành
Không xuất hiện lỗi FileNotFoundError.

Chú ý: Chỉ nên bỏ qua những exception mà bạn thực sự biết cách xử lý. Không nên dùng suppress(Exception) một cách tùy tiện vì có thể che giấu lỗi nghiêm trọng.
5. closing() – Tự động đóng tài nguyên
Một số đối tượng có phương thức .close() nhưng không hỗ trợ context manager trực tiếp.

Ví dụ:
from contextlib import closingclass MyResource:    def close(self):        print("Đã đóng tài nguyên")    def process(self):        print("Đang xử lý dữ liệu")with closing(MyResource()) as resource:    resource.process()
Kết quả:
Đang xử lý dữ liệu
Đã đóng tài nguyên
Giải thích:
with closing(MyResource()) as resource:
Khi thoát khỏi khối with, Python tự động gọi:
resource.close()
Ứng dụng: Quản lý những tài nguyên có phương thức close() nhưng không có __enter__() và __exit__().
6. redirect_stdout() – Chuyển hướng kết quả print
Thông thường:
print("Hello Python")
Kết quả xuất hiện trên Terminal.

Nhưng bạn muốn lưu kết quả print() vào file thì có thể dùng:
from contextlib import redirect_stdoutwith open("output.txt", "w") as file:    with redirect_stdout(file):        print("Hello Python")        print("Learning contextlib")
Kết quả trong Terminal:
Không có gì được in ra
Nội dung file output.txt:
Hello Python
Learning contextlib
Nghĩa là:
redirect_stdout(file)
Chuyển đầu ra chuẩn của Python từ Terminal sang file.
7. ExitStack() – Quản lý nhiều tài nguyên
Giả sử bạn muốn mở 3 file cùng lúc.

Thông thường:
with open("a.txt") as f1:    with open("b.txt") as f2:        with open("c.txt") as f3:            print("Đang xử lý 3 file")
Code bị lồng nhiều tầng.

Bạn có thể dùng ExitStack:
from contextlib import ExitStackwith ExitStack() as stack:    f1 = stack.enter_context(open("a.txt"))    f2 = stack.enter_context(open("b.txt"))    f3 = stack.enter_context(open("c.txt"))    print("Đang xử lý 3 file")
Kết quả:
Đang xử lý 3 file
Khi thoát khỏi ExitStack, cả 3 file đều được đóng.

Điểm mạnh: Số lượng tài nguyên có thể được quyết định trong lúc chương trình chạy.
8. nullcontext() – Context manager không làm gì
Đôi khi bạn muốn một đoạn code có thể chạy với with hoặc không cần quản lý tài nguyên.

Ví dụ:
from contextlib import nullcontextwith nullcontext("Hello Python") as value:    print(value)
Kết quả:
Hello Python
nullcontext() không thực hiện thao tác mở hoặc đóng tài nguyên. Nó đơn giản cung cấp một context manager trống.
9. Bài tập tổng hợp để hiểu contextlib
Hãy xem ví dụ này:
from contextlib import contextmanager, suppress@contextmanagerdef process():    print("Bắt đầu chương trình")    try:        yield    finally:        print("Kết thúc chương trình")with process():    print("Đang xử lý dữ liệu")    with suppress(ZeroDivisionError):        result = 10 / 0    print("Chương trình vẫn chạy")
Kết quả:
Bắt đầu chương trình
Đang xử lý dữ liệu
Chương trình vẫn chạy
Kết thúc chương trình
Bạn có thể giải thích được tại sao kết quả lại xuất hiện theo thứ tự này không?
10. Tổng kết: Khi nào nên sử dụng contextlib?
Tình huống	Nên sử dụng
Muốn tự tạo khối with	@contextmanager
Muốn bỏ qua một lỗi cụ thể	suppress()
Muốn tự động gọi .close()	closing()
Muốn chuyển print() vào file	redirect_stdout()
Muốn quản lý nhiều tài nguyên	ExitStack()
Muốn tạo khối with không làm gì	nullcontext()
Điều quan trọng nhất cần nhớ:

contextlib không phải thư viện dùng để xử lý logic nghiệp vụ. Nó chủ yếu giúp quản lý vòng đời tài nguyên và kiểm soát quá trình thực thi của khối with.

Nếu bạn đang đọc các dự án Python có sử dụng API, database, file hoặc AI Agent thì contextlib đặc biệt hữu ích, nhất là @contextmanager và ExitStack.