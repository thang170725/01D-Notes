hư viện unittest
Python Standard Library
Dùng để làm gì?

unittest là thư viện kiểm thử tự động (Unit Testing) có sẵn trong Python.

Nó giúp kiểm tra xem code có hoạt động đúng như mong đợi hay không.

Ví dụ:

Bạn viết một hàm cộng hai số:
def add(a, b):    return a + b



Bạn muốn đảm bảo:
- add(2, 3) phải trả về 5.
- add(10, 20) phải trả về 30.
- add(-1, 1) phải trả về 0.
Thay vì kiểm tra thủ công, bạn dùng unittest.
Các cú pháp cơ bản
Hàm	Công dụng
unittest.TestCase	Lớp chứa các bài kiểm thử
setUp()	Chạy trước mỗi test
tearDown()	Chạy sau mỗi test
assertEqual()	Kiểm tra hai giá trị bằng nhau
assertNotEqual()	Kiểm tra hai giá trị khác nhau
assertTrue()	Kiểm tra điều kiện đúng
assertFalse()	Kiểm tra điều kiện sai
assertIsNone()	Kiểm tra giá trị None
assertRaises()	Kiểm tra có phát sinh lỗi hay không
unittest.main()	Chạy các bài kiểm thử

Ví dụ 1: Kiểm thử một hàm
Tạo file calculator.py:
def add(a, b):    return a + bdef subtract(a, b):    return a - bdef multiply(a, b):    return a * b



Tạo file test_calculator.py:
import unittestfrom calculator import add, subtract, multiplyclass TestCalculator(unittest.TestCase):    def test_add(self):        self.assertEqual(add(2, 3), 5)    def test_subtract(self):        self.assertEqual(subtract(10, 5), 5)    def test_multiply(self):        self.assertEqual(multiply(3, 4), 12)if __name__ == "__main__":    unittest.main()



Chạy lệnh:
python -m unittest -v


Kết quả:
test_add ... ok
test_multiply ... ok
test_subtract ... ok

----------------------------------------------------------------------
Ran 3 tests in 0.001s

OK


Ví dụ 2: Kiểm tra lỗi
import unittestdef divide(a, b):    return a / bclass TestDivide(unittest.TestCase):    def test_divide(self):        self.assertEqual(divide(10, 2), 5)    def test_divide_by_zero(self):        with self.assertRaises(ZeroDivisionError):            divide(10, 0)if __name__ == "__main__":    unittest.main()



Kết quả:
test_divide ... ok
test_divide_by_zero ... ok

Ran 2 tests

OK


Ở đây, assertRaises() không có nghĩa là test bị lỗi. Nó kiểm tra xem chương trình có phát sinh đúng lỗi mong đợi hay không.

Ứng dụng trong AI Agent:

Giả sử bạn xây dựng Agent có các chức năng:
- Đăng nhập.
- Gọi LLM.
- Gọi Tool.
- Lưu Memory.
- Đọc file.
- Thực thi lệnh.
Bạn có thể viết test để kiểm tra từng chức năng độc lập trước khi đưa vào hệ thống thật.