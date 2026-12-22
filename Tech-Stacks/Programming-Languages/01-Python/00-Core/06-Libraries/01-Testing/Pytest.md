Pytest trong Python là gì?
Pytest là một thư viện (framework) dùng để kiểm thử chương trình Python (Python Testing Framework).

Nói đơn giản, Pytest giúp bạn viết các chương trình kiểm tra xem code Python của mình có hoạt động đúng như mong đợi hay không.

Ví dụ:

Bạn viết một hàm tính tổng hai số:
def tinh_tong(a, b):    return a + b
Bạn muốn kiểm tra:
- 2 + 3 có trả về 5 không?
- 10 + 20 có trả về 30 không?
- Hàm có xử lý đúng số âm không?
Thay vì tự chạy từng trường hợp và kiểm tra thủ công, bạn viết các bài kiểm thử bằng Pytest. Pytest sẽ tự động chạy và thông báo trường hợp nào đạt, trường hợp nào lỗi.
programmeringipython.se
2. Pytest được sử dụng để làm gì?
Công việc	Ví dụ
Kiểm tra hàm Python	Kiểm tra hàm tính tổng
Kiểm tra dữ liệu	Kiểm tra dữ liệu đầu vào hợp lệ
Kiểm tra API	Kiểm tra API có trả về đúng kết quả
Kiểm tra cơ sở dữ liệu	Kiểm tra truy vấn SQL
Kiểm thử website	Kết hợp Selenium để kiểm thử giao diện
Kiểm thử tự động	Chạy hàng trăm bài kiểm tra cùng lúc
Phát hiện lỗi	Xác định chức năng nào đang hoạt động sai
Ví dụ thực tế:

Bạn xây dựng một hệ thống quản lý nhà máy điện, có các chức năng:
- Thêm thiết bị.
- Sửa thông tin thiết bị.
- Xóa thiết bị.
- Tính sản lượng điện.
- Xuất báo cáo.
Bạn có thể dùng Pytest để kiểm tra từng chức năng trước khi đưa phần mềm vào sử dụng.
3. Cài đặt Pytest
Mở Terminal hoặc CMD:
pip install pytest
Kiểm tra phiên bản:
pytest --version
Nếu sử dụng môi trường ảo Python:
python -m venv .venv
Windows:
.venv\Scripts\activate
Linux:
source .venv/bin/activate
Sau đó:
pip install pytest
4. Cấu trúc một chương trình Pytest cơ bản
Đầu tiên, tạo file main.py:
def tinh_tong(a, b):    return a + b
Tiếp theo, tạo file test_main.py:
from main import tinh_tongdef test_tinh_tong():    assert tinh_tong(2, 3) == 5
Chạy kiểm thử:
pytest
Kết quả khi kiểm thử thành công sẽ có dạng:
============================= test session starts =============================

collected 1 item

test_main.py .                                      [100%]

============================== 1 passed ==============================
Giải thích:
Thành phần	Ý nghĩa
test_main.py	File chứa bài kiểm thử
test_tinh_tong()	Hàm kiểm thử
assert	Khẳng định điều kiện đúng
pytest	Lệnh chạy kiểm thử
1 passed	Có 1 bài kiểm thử thành công
Quy tắc quan trọng: Pytest mặc định nhận diện file có tên bắt đầu bằng test_ hoặc kết thúc bằng _test.py, và các hàm kiểm thử thường bắt đầu bằng test_.
5. Các cú pháp và lệnh Pytest cơ bản
Đây là phần quan trọng nhất. Bạn nên nắm các cú pháp này vì chúng xuất hiện thường xuyên trong các dự án kiểm thử Python.
5.1. Lệnh assert – Kiểm tra điều kiện
assert là lệnh quan trọng nhất khi viết test bằng Pytest.

Cú pháp:
assert biểu_thức_điều_kiện
Nếu điều kiện đúng, bài kiểm thử thành công. Nếu sai, Pytest báo lỗi.

Ví dụ:
def test_kiem_tra():    assert 5 > 3    assert 10 == 10    assert "Python" in "Hoc Python"
Một số kiểu kiểm tra thường gặp:
Cú pháp	Ý nghĩa
assert a == b	a bằng b
assert a != b	a khác b
assert a > b	a lớn hơn b
assert a >= b	a lớn hơn hoặc bằng b
assert a < b	a nhỏ hơn b
assert a in b	a nằm trong b
assert a not in b	a không nằm trong b
assert condition	Kiểm tra điều kiện đúng
assert not condition	Kiểm tra điều kiện sai
Ví dụ kiểm tra một hàm:
def kiem_tra_tuoi(tuoi):    return tuoi >= 18def test_kiem_tra_tuoi():    assert kiem_tra_tuoi(20) == True    assert kiem_tra_tuoi(15) == False
5.2. Kiểm thử nhiều trường hợp trong một file
Bạn có thể viết nhiều hàm test trong cùng một file.

File main.py:
def tinh_tong(a, b):    return a + bdef tinh_hieu(a, b):    return a - bdef tinh_tich(a, b):    return a * bdef tinh_thuong(a, b):    return a / b
File test_main.py:
from main import *def test_tinh_tong():    assert tinh_tong(2, 3) == 5def test_tinh_hieu():    assert tinh_hieu(5, 3) == 2def test_tinh_tich():    assert tinh_tich(2, 3) == 6def test_tinh_thuong():    assert tinh_thuong(10, 2) == 5
Chạy:
pytest
Kết quả:
4 passed
Như vậy, chỉ với một lệnh bạn đã kiểm thử được bốn chức năng.
5.3. pytest.raises() – Kiểm tra chương trình có phát sinh lỗi không
Trong thực tế, không phải lúc nào chương trình cũng trả về kết quả.

Ví dụ hàm chia hai số, nếu số chia bằng 0 thì Python phát sinh ZeroDivisionError.

Bạn muốn kiểm tra xem chương trình có phát sinh đúng lỗi hay không.
import pytestdef chia(a, b):    return a / bdef test_chia_cho_0():    with pytest.raises(ZeroDivisionError):        chia(10, 0)
Ý nghĩa:
- pytest.raises(): Kiểm tra xem đoạn code có phát sinh ngoại lệ không.
- ZeroDivisionError: Loại lỗi mong đợi.
- Nếu không có lỗi hoặc phát sinh sai loại lỗi, test thất bại.
Có thể kiểm tra cả nội dung thông báo lỗi:
def test_loi_chia():    with pytest.raises(        ZeroDivisionError,        match="division by zero"    ):        chia(10, 0)
Một số ngoại lệ Python thường kiểm thử:
Ngoại lệ	Ý nghĩa
ValueError	Giá trị không hợp lệ
TypeError	Sai kiểu dữ liệu
KeyError	Không tìm thấy key
IndexError	Chỉ số ngoài phạm vi
FileNotFoundError	Không tìm thấy file
ZeroDivisionError	Chia cho 0
5.4. @pytest.mark.parametrize – Kiểm thử nhiều bộ dữ liệu
Đây là một trong những tính năng rất hữu ích của Pytest.

Giả sử bạn muốn kiểm tra hàm tính tổng với 10 bộ dữ liệu khác nhau.

Nếu không dùng parametrize, bạn phải viết nhiều hàm test hoặc nhiều câu assert.

Với parametrize, bạn chỉ cần viết một hàm.
import pytestdef tinh_tong(a, b):    return a + b@pytest.mark.parametrize(    "a, b, expected",    [        (2, 3, 5),        (10, 20, 30),        (0, 5, 5),        (-2, 2, 0),        (-5, -5, -10),    ])def test_tinh_tong(a, b, expected):    assert tinh_tong(a, b) == expected
Giải thích:
- @pytest.mark.parametrize: Khai báo nhiều bộ dữ liệu kiểm thử.
- "a, b, expected": Các tham số truyền vào hàm test.
- (2, 3, 5): Bộ dữ liệu kiểm thử thứ nhất.
- (10, 20, 30): Bộ dữ liệu kiểm thử thứ hai.
- expected: Kết quả mong đợi.
Pytest sẽ tự động chạy 5 lần với 5 bộ dữ liệu.
Rất nên học kỹ
Tính năng này đặc biệt hữu ích khi kiểm tra:
- Hàm tính toán.
- Dữ liệu đầu vào.
- Các trường hợp biên.
- Nhiều tài khoản đăng nhập.
- Nhiều loại dữ liệu trong cơ sở dữ liệu.
5.5. @pytest.fixture – Tạo dữ liệu và chuẩn bị môi trường kiểm thử
Đây là một tính năng rất quan trọng khi xây dựng dự án lớn.

Ví dụ: Bạn có 10 bài kiểm thử đều cần một đối tượng người dùng.

Nếu mỗi hàm test đều phải tạo người dùng thì code sẽ bị lặp lại.

Bạn có thể sử dụng Fixture.
import pytest@pytest.fixturedef user():    return {        "username": "admin",        "password": "123456",        "role": "manager"    }def test_username(user):    assert user["username"] == "admin"def test_role(user):    assert user["role"] == "manager"
Giải thích:
Thành phần	Ý nghĩa
@pytest.fixture	Khai báo Fixture
def user()	Hàm tạo dữ liệu kiểm thử
return	Trả về dữ liệu
test_username(user)	Nhận dữ liệu từ Fixture
Pytest tự nhận diện tham số user và gọi Fixture tương ứng để cung cấp dữ liệu.

Fixture còn có thể thực hiện các công việc như:
- Kết nối cơ sở dữ liệu.
- Khởi tạo trình duyệt Chrome.
- Tạo tài khoản kiểm thử.
- Tạo dữ liệu mẫu.
- Chuẩn bị môi trường trước khi chạy test.
Ví dụ Fixture kết nối với Selenium:
import pytestfrom selenium import webdriver@pytest.fixturedef driver():    browser = webdriver.Chrome()    yield browser    browser.quit()def test_google(driver):    driver.get("https://www.google.com")    assert "Google" in driver.title
Ở đây:
- Trước yield: Khởi tạo Chrome.
- yield browser: Cung cấp trình duyệt cho bài test.
- Sau yield: Đóng Chrome sau khi bài test hoàn thành.
Đây là cách kết hợp Selenium và Pytest rất phổ biến.
5.6. @pytest.mark – Phân loại bài kiểm thử
Khi dự án có hàng trăm bài test, bạn thường muốn phân chia thành các nhóm.

Ví dụ:
- Test chức năng đăng nhập.
- Test API.
- Test cơ sở dữ liệu.
- Test giao diện.
Pytest cho phép tạo các marker.
import pytest@pytest.mark.logindef test_login():    assert 1 == 1@pytest.mark.apidef test_api():    assert 2 == 2@pytest.mark.databasedef test_database():    assert 3 == 3
Chạy tất cả:
pytest
Chỉ chạy nhóm login:
pytest -m login
Chỉ chạy nhóm API:
pytest -m api
Chạy tất cả trừ nhóm API:
pytest -m "not api"
Để tránh cảnh báo marker chưa đăng ký, bạn có thể khai báo trong file pytest.ini:
[pytest]
markers =
    login: kiem thu dang nhap
    api: kiem thu API
    database: kiem thu co so du lieu
5.7. pytest.approx() – Kiểm tra số thực
Một vấn đề thường gặp trong Python là số thực có thể có sai số khi tính toán.

Ví dụ:
def tinh_toan():    return 0.1 + 0.2
Kết quả có thể không hoàn toàn bằng 0.3 do cách biểu diễn số thực.

Không nên kiểm tra theo cách:
assert tinh_toan() == 0.3
Thay vào đó:
import pytestdef test_tinh_toan():    assert tinh_toan() == pytest.approx(0.3)
Có thể chỉ định sai số:
assert tinh_toan() == pytest.approx(    0.3,    abs=0.001)
Rất hữu ích khi kiểm tra:
- Công thức kỹ thuật.
- Sản lượng điện.
- Tỷ lệ phần trăm.
- Giá trị trung bình.
- Các phép tính số thực.
5.8. @pytest.mark.skip và skipif – Bỏ qua bài kiểm thử
Có những bài kiểm thử chưa muốn chạy hoặc chỉ chạy trong điều kiện nhất định.

Bỏ qua một bài test:
import pytest@pytest.mark.skip(reason="Chua hoan thanh")def test_chuc_nang_moi():    assert 1 == 1
Bỏ qua theo điều kiện:
import pytestPHIEN_BAN = 2@pytest.mark.skipif(    PHIEN_BAN < 3,    reason="Can phien ban tu 3 tro len")def test_tinh_nang():    assert True
5.9. setup và teardown – Chuẩn bị và dọn dẹp
Trong kiểm thử, thường có hai giai đoạn:
- Setup: Chuẩn bị dữ liệu trước khi kiểm thử.
- Teardown: Dọn dẹp dữ liệu sau khi kiểm thử.
Với Pytest, cách phổ biến là sử dụng Fixture kết hợp yield.
import pytest@pytest.fixturedef database():    print("Ket noi database")    db = {"status": "connected"}    yield db    print("Dong ket noi database")def test_database(database):    assert database["status"] == "connected"
Khi chạy:
pytest -s
Bạn sẽ thấy các thông báo:
Ket noi database
Dong ket noi database
1 passed
Tham số -s giúp hiển thị các câu lệnh print() trong quá trình test.
6. Các lệnh chạy Pytest thường dùng trong Terminal
Ngoài lệnh pytest, còn có nhiều tham số giúp bạn kiểm soát quá trình kiểm thử.
Lệnh	Chức năng
pytest	Chạy tất cả bài test
pytest -v	Hiển thị chi tiết từng bài test
pytest -q	Hiển thị kết quả ngắn gọn
pytest -s	Hiển thị nội dung print
pytest test_main.py	Chạy một file cụ thể
pytest test_main.py::test_tinh_tong	Chạy một hàm test cụ thể
"pytest -k ""login"""	Chạy test có tên chứa login
pytest -x	Dừng ngay khi gặp lỗi đầu tiên
pytest --maxfail=3	Dừng sau 3 lỗi
pytest -m api	Chạy nhóm test có marker api
pytest --tb=short	Hiển thị thông báo lỗi ngắn
pytest --tb=long	Hiển thị thông báo lỗi đầy đủ
pytest --collect-only	Liệt kê các test được phát hiện
pytest -ra	Hiển thị tổng kết các test không chạy thành công theo các nhóm trạng thái
Ví dụ:

Chạy toàn bộ test và hiển thị chi tiết:
pytest -v
Chạy riêng bài kiểm thử đăng nhập:
pytest -v test_login.py
Chạy một hàm cụ thể:
pytest test_login.py::test_login_success
Chạy các bài test có chữ login trong tên:
pytest -k login
Chạy và dừng ngay khi phát hiện lỗi:
pytest -x
7. Cấu trúc thư mục dự án sử dụng Pytest
Khi làm dự án thực tế, không nên đặt tất cả code và test trong một file.

Bạn nên tổ chức thư mục như sau:
my_project/
│
├── main.py
│
├── calculator/
│   ├── __init__.py
│   └── operations.py
│
├── tests/
│   ├── __init__.py
│   ├── test_calculator.py
│   ├── test_login.py
│   └── test_api.py
│
├── conftest.py
│
└── pytest.ini
Ý nghĩa:
File/thư mục	Chức năng
main.py	Chương trình chính
calculator/	Chứa các module chức năng
tests/	Chứa các bài kiểm thử
test_calculator.py	Test chức năng tính toán
test_login.py	Test đăng nhập
test_api.py	Test API
conftest.py	Chứa Fixture dùng chung
pytest.ini	Cấu hình Pytest
Lưu ý về conftest.py:

Đây là file rất hữu ích. Bạn có thể khai báo Fixture dùng chung tại đây để các file test trong phạm vi thư mục có thể sử dụng mà không cần import trực tiếp.

Ví dụ conftest.py:
import pytest@pytest.fixturedef user_data():    return {        "username": "admin",        "password": "123456"    }
Trong test_login.py:
def test_username(user_data):    assert user_data["username"] == "admin"
Không cần viết:
from conftest import user_data
Pytest tự phát hiện Fixture trong conftest.py.
8. Kết hợp Pytest với Selenium
Đây là nội dung đặc biệt đáng học nếu mục tiêu của bạn là tự động hóa website.

Hai thư viện có vai trò khác nhau:
- Selenium: Thực hiện thao tác trên trình duyệt.
- Pytest: Quản lý và đánh giá kết quả kiểm thử.
Pytest

Khởi chạy và quản lý bài kiểm thử
Selenium WebDriver

Điều khiển Chrome / Edge / Firefox
Website cần kiểm thử

Đăng nhập, tìm kiếm, nhập dữ liệu, lấy kết quả
PASSED

Đạt yêu cầu
FAILED

Không đạt yêu cầu
Ví dụ: Kiểm thử chức năng tìm kiếm Google
Cài đặt:
pip install selenium pytest
Tạo file test_google.py:
import pytestfrom selenium import webdriverfrom selenium.webdriver.common.by import Byfrom selenium.webdriver.common.keys import Keysfrom selenium.webdriver.support.ui import WebDriverWaitfrom selenium.webdriver.support import expected_conditions as EC@pytest.fixturedef driver():    browser = webdriver.Chrome()    yield browser    browser.quit()def test_google_search(driver):    # Mở Google    driver.get("https://www.google.com")    # Tìm ô tìm kiếm    search_box = WebDriverWait(driver, 10).until(        EC.visibility_of_element_located(            (By.NAME, "q")        )    )    # Nhập từ khóa    search_box.send_keys("Python Selenium")    # Nhấn Enter    search_box.send_keys(Keys.ENTER)
Chạy:
pytest -v test_google.py
Trong ví dụ này:
1. Pytest gọi hàm test_google_search().
2. Fixture driver khởi tạo Chrome.
3. Selenium mở Google.
4. Selenium nhập từ khóa và tìm kiếm.
5. Pytest kiểm tra URL và tiêu đề.
6. Fixture đóng Chrome sau khi test kết thúc.
Lưu ý: Google có thể thay đổi giao diện, hiển thị CAPTCHA hoặc yêu cầu xác minh. Trong dự án thực tế, nên ưu tiên website kiểm thử do mình kiểm soát.
9. Phân biệt Pytest với unittest
Python có sẵn thư viện kiểm thử unittest, vậy tại sao nhiều người lại sử dụng Pytest?
Tiêu chí	Pytest	Unittest
Cài đặt	Cần cài thêm	Có sẵn trong Python
Cú pháp	Ngắn gọn	Tương đối nhiều cấu trúc
Kiểm tra	assert	self.assertEqual()
Fixture	Linh hoạt	setUp/tearDown
Parametrize	Hỗ trợ trực tiếp	Cần cách triển khai khác
Plugin	Hệ sinh thái phong phú	Có nhưng ít linh hoạt hơn
Selenium	Kết hợp tốt	Kết hợp tốt
Ví dụ cùng kiểm tra phép cộng:

Với Pytest:
def test_cong():    assert 2 + 3 == 5
Với Unittest:
import unittestclass TestCong(unittest.TestCase):    def test_cong(self):        self.assertEqual(2 + 3, 5)if __name__ == "__main__":    unittest.main()
Pytest thường thuận tiện hơn khi bạn muốn viết nhanh nhiều bài kiểm thử và sử dụng Fixture, Parametrize.
10. Những kiến thức Pytest nên học theo thứ tự
STT	Kiến thức	Mức độ quan trọng
1	assert	Rất cao
2	Quy tắc đặt tên file và hàm test	Rất cao
3	Chạy test bằng Terminal	Rất cao
4	pytest.raises()	Cao
5	parametrize	Rất cao
6	fixture và yield	Rất cao
7	conftest.py	Cao
8	mark, skip, skipif	Cao
9	Setup và teardown	Cao
10	Kết hợp Selenium, Requests, API	Nâng cao
Tài liệu chính thức:
- Pytest Documentation.
- Pytest Fixtures.
- Parametrization.
- Pytest Markers.
11. Bài tập thực hành Pytest
Để học chắc thư viện này, tôi đề xuất 6 bài tập theo thứ tự tăng dần độ khó.
Tiến độ học tập
0/6
[ ] Bài 1: Kiểm tra phép tính

Viết các hàm cộng, trừ, nhân, chia và kiểm tra bằng assert.
[ ] Bài 2: Kiểm tra dữ liệu

Kiểm tra tuổi, tên người dùng, email và mật khẩu hợp lệ.
[ ] Bài 3: Kiểm tra lỗi

Sử dụng pytest.raises() để kiểm tra các trường hợp phát sinh ngoại lệ.
[ ] Bài 4: Parametrize

Kiểm thử một hàm với 10 bộ dữ liệu khác nhau.
[ ] Bài 5: Fixture

Tạo dữ liệu người dùng, kết nối database giả lập và dọn dẹp sau test.
[ ] Bài 6: Selenium + Pytest

Tự động mở website, đăng nhập, tìm kiếm và kiểm tra kết quả.
12. Tổng kết: Pytest cần nhớ những gì?
Nếu chỉ ghi nhớ những cú pháp quan trọng nhất, hãy lưu bảng sau:
Cú pháp	Công dụng
assert	Kiểm tra kết quả
pytest.raises()	Kiểm tra ngoại lệ
@pytest.mark.parametrize	Kiểm thử nhiều bộ dữ liệu
@pytest.fixture	Chuẩn bị dữ liệu, môi trường
yield	Phân tách chuẩn bị và dọn dẹp
@pytest.mark	Phân loại test
@pytest.mark.skip	Bỏ qua test
pytest.approx()	So sánh số thực
conftest.py	Chứa Fixture dùng chung
pytest -v	Chạy test chi tiết
Lời khuyên: Nếu bạn đã học Selenium, hãy học Pytest tiếp theo. Hai thư viện này kết hợp với nhau rất tốt để xây dựng hệ thống tự động hóa và kiểm thử phần mềm chuyên nghiệp.

Bước tiếp theo tôi đề xuất là xây dựng một dự án thực hành Selenium + Pytest từ đầu, có cấu trúc thư mục chuẩn, file conftest.py, Fixture khởi tạo Chrome, các test đăng nhập và kiểm tra dữ liệu, sau đó chạy toàn bộ bằng một lệnh pytest.
# Cách chạy file pytest
```bash
pytest tests/test_agent.py -v
```