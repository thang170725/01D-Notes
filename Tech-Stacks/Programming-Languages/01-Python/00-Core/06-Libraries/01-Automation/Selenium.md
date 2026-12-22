- [Installation](#installation)
- [.__version__](#version)
- [WebDriver (là thành phần giúp Python giao tiếp và điều khiển trình duyệt)](#webdriver-là-thành-phần-giúp-python-giao-tiếp-và-điều-khiển-trình-duyệt)
  - [.chrome](#chrome)
    - [.options](#options)
      - [Options (Cấu hình trình duyệt Chrome)](#options-cấu-hình-trình-duyệt-chrome)
        - [.add\_argument() (Thêm tham số khởi chạy Chrome)](#add_argument-thêm-tham-số-khởi-chạy-chrome)
        - [.add\_experimental\_option() (Thêm cấu hình thử nghiệm của Chrome)](#add_experimental_option-thêm-cấu-hình-thử-nghiệm-của-chrome)
- [Tìm một phần tửelement = driver.find\_element(By.TAG\_NAME, "input")# Tìm tất cả phần tửelements = driver.find\_elements(By.TAG\_NAME, "input")](#tìm-một-phần-tửelement--driverfind_elementbytag_name-input-tìm-tất-cả-phần-tửelements--driverfind_elementsbytag_name-input)
  - [support](#support)
    - [ui](#ui)
      - [WebDriverWait (Chờ phần tử hoặc điều kiện xuất hiện)](#webdriverwait-chờ-phần-tử-hoặc-điều-kiện-xuất-hiện)
        - [.until()](#until)
- [Tìm ô nhập liệuusername = driver.find\_element(By.ID, "username")# Xóa nội dung cũusername.clear()# Nhập nội dung mớiusername.send\_keys("admin")# Tìm nút đăng nhậplogin\_button = driver.find\_element(By.ID, "login")# Nhấn nútlogin\_button.click()](#tìm-ô-nhập-liệuusername--driverfind_elementbyid-username-xóa-nội-dung-cũusernameclear-nhập-nội-dung-mớiusernamesend_keysadmin-tìm-nút-đăng-nhậplogin_button--driverfind_elementbyid-login-nhấn-nútlogin_buttonclick)
- [Lấy nội dung văn bảntitle = driver.find\_element(By.ID, "title").textprint(title)](#lấy-nội-dung-văn-bảntitle--driverfind_elementbyid-titletextprinttitle)
- [Lấy danh sách tabtabs = driver.window\_handles# Chuyển sang tab thứ haidriver.switch\_to.window(tabs\[1\])](#lấy-danh-sách-tabtabs--driverwindow_handles-chuyển-sang-tab-thứ-haidriverswitch_towindowtabs1)
- [Tìm theo IDdriver.find\_element(By.CSS\_SELECTOR, "#username")# Tìm theo classdriver.find\_element(By.CSS\_SELECTOR, ".form-control")# Tìm theo thẻdriver.find\_element(By.CSS\_SELECTOR, "input")# Tìm theo thuộc tínhdriver.find\_element(    By.CSS\_SELECTOR,    'input\[type="text"\]')# Tìm nút theo classdriver.find\_element(    By.CSS\_SELECTOR,    "button.btn-login")](#tìm-theo-iddriverfind_elementbycss_selector-username-tìm-theo-classdriverfind_elementbycss_selector-form-control-tìm-theo-thẻdriverfind_elementbycss_selector-input-tìm-theo-thuộc-tínhdriverfind_element----bycss_selector----inputtypetext-tìm-nút-theo-classdriverfind_element----bycss_selector----buttonbtn-login)
- [Tìm theo IDdriver.find\_element(    By.XPATH, '//*\[@id="username"\]')# Tìm theo classdriver.find\_element(    By.XPATH, '//*\[@class="form-control"\]')# Tìm theo tên thẻdriver.find\_element(    By.XPATH, "//input")# Tìm nút theo nội dungdriver.find\_element(    By.XPATH, "//button\[text()='Đăng nhập'\]")# Tìm theo thuộc tínhdriver.find\_element(    By.XPATH, '//input\[@type="text"\]')# Tìm phần tử chứa một phần nội dungdriver.find\_element(    By.XPATH, "//button\[contains(text(), 'Đăng')\]")](#tìm-theo-iddriverfind_element----byxpath-idusername-tìm-theo-classdriverfind_element----byxpath-classform-control-tìm-theo-tên-thẻdriverfind_element----byxpath-input-tìm-nút-theo-nội-dungdriverfind_element----byxpath-buttontextđăng-nhập-tìm-theo-thuộc-tínhdriverfind_element----byxpath-inputtypetext-tìm-phần-tử-chứa-một-phần-nội-dungdriverfind_element----byxpath-buttoncontainstext-đăng)
---
1. Selenium và Selenium WebDriver trong Python là gì?
Selenium là một bộ công cụ tự động hóa trình duyệt web (Browser Automation). Nó cho phép bạn viết chương trình Python để điều khiển trình duyệt như Chrome, Edge, Firefox thay vì phải thao tác thủ công bằng chuột và bàn phím.
# Installation 
```bash
pip install selenium
```
# .__version__
**Ex**
```py
python -c "import selenium; print(selenium.__version__)"
```
# WebDriver (là thành phần giúp Python giao tiếp và điều khiển trình duyệt)

Ví dụ, thay vì bạn tự thực hiện các thao tác:
1. Mở Chrome.
2. Truy cập một website.
3. Nhập tên đăng nhập.
4. Nhập mật khẩu.
5. Nhấn nút Đăng nhập.
6. Tìm kiếm thông tin.
7. Lấy dữ liệu từ trang web.
8. Tải file Excel hoặc PDF.
Bạn có thể viết một chương trình Python để Selenium tự thực hiện tất cả những công việc đó.
10
2. Selenium thường được sử dụng để làm gì?
Công việc	Ví dụ
Tự động mở website	Mở trang quản lý nội bộ
Tự động đăng nhập	Nhập username, password
Tự động nhấn nút	Nhấn Tìm kiếm, Lưu, Gửi
Nhập dữ liệu	Điền biểu mẫu trực tuyến
Thu thập dữ liệu	Lấy bảng dữ liệu từ website
Tự động tải file	Tải Excel, PDF
Kiểm thử website	Kiểm tra nút, biểu mẫu, chức năng
Tự động hóa quy trình	Thực hiện công việc lặp đi lặp lại
Ví dụ thực tế: Bạn có một website quản lý sản xuất, mỗi ngày phải đăng nhập, tìm kiếm dữ liệu sản xuất, tải báo cáo Excel. Selenium có thể tự động thực hiện chuỗi thao tác này.

Lưu ý: Selenium điều khiển trình duyệt thực tế, không đơn thuần tải HTML như một số thư viện lấy dữ liệu web khác.
3. Cài đặt Selenium trong Python

Selenium phiên bản hiện đại có Selenium Manager hỗ trợ tự tìm và quản lý WebDriver tương thích, nên thông thường bạn không cần tải ChromeDriver thủ công.
4. Cấu trúc chương trình Selenium cơ bản
Ví dụ mở Chrome và truy cập Google:
from selenium import webdriver# Khởi tạo trình duyệt Chromedriver = webdriver.Chrome()# Truy cập websitedriver.get("https://www.google.com")# Đóng trình duyệtdriver.quit()
Giải thích:
Câu lệnh	Ý nghĩa
from selenium import webdriver	Import Selenium WebDriver
## .chrome
### .options
#### Options (Cấu hình trình duyệt Chrome)
```bash
- Chạy Chrome ẩn (không hiển thị giao diện).
- Chạy Chrome toàn màn hình.
- Tắt thông báo.
- Thiết lập ngôn ngữ.
- Thiết lập thư mục tải file.
- Sử dụng profile Chrome.
- Cấu hình proxy.
```
**Ex**
```py
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options() # Tạo đối tượng cấu hình
driver = webdriver.Chrome(options=options) # Biến lưu các thiết lập
```
##### .add_argument() (Thêm tham số khởi chạy Chrome)
##### .add_experimental_option() (Thêm cấu hình thử nghiệm của Chrome)
options.add_extension()	Cài extension từ file
options.binary_location	Chỉ định đường dẫn Chrome
options.page_load_strategy	Thiết lập chiến lược chờ tải trang
options.set_capability()	Thiết lập capability cho trình duyệt
1.3. Các cấu hình Chrome phổ biến
A. Chạy Chrome ẩn (Headless)
options = Options()options.add_argument("--headless=new")driver = webdriver.Chrome(options=options)
Chrome vẫn hoạt động nhưng không hiển thị cửa sổ trên màn hình.

Ứng dụng: chạy kiểm thử tự động trên máy chủ hoặc CI/CD.

B. Mở Chrome toàn màn hình
options.add_argument("--start-maximized")
C. Thiết lập ngôn ngữ tiếng Việt
options.add_argument("--lang=vi")
D. Tắt thông báo trình duyệt
options.add_argument("--disable-notifications")
E. Chạy Chrome ở chế độ riêng tư
options.add_argument("--incognito")
F. Tắt một số thành phần GPU
options.add_argument("--disable-gpu")
G. Thiết lập thư mục tải file
options.add_experimental_option(    "prefs",    {        "download.default_directory": r"D:\Downloads",        "download.prompt_for_download": False,        "download.directory_upgrade": True    })
Khi đó, file tải về sẽ được lưu tại D:\Downloads thay vì hỏi vị trí lưu mỗi lần.
1.4. Ví dụ kết hợp nhiều Options
from selenium import webdriverfrom selenium.webdriver.chrome.options import Optionsoptions = Options()options.add_argument("--start-maximized")options.add_argument("--lang=vi")options.add_argument("--disable-notifications")options.add_experimental_option(    "prefs",    {        "download.default_directory": r"D:\Downloads",        "download.prompt_for_download": False    })driver = webdriver.Chrome(options=options)driver.get("https://www.google.com")
1. By – Tìm kiếm phần tử HTML trên website
Import:
from selenium.webdriver.common.by import By
By là lớp cung cấp các phương thức xác định cách Selenium tìm phần tử HTML.

Ví dụ website có HTML:
<input id="username" name="user" type="text">

<button class="btn-login">Đăng nhập</button>
Muốn thao tác với ô username, trước tiên bạn phải tìm nó.
username = driver.find_element(By.ID, "username")
2.1. Các phương thức By thường dùng
Phương thức	Cú pháp	Ý nghĩa
ID	By.ID	Tìm theo ID
NAME	By.NAME	Tìm theo NAME
CLASS_NAME	By.CLASS_NAME	Tìm theo class
TAG_NAME	By.TAG_NAME	Tìm theo tên thẻ
CSS_SELECTOR	By.CSS_SELECTOR	Tìm theo CSS
XPATH	By.XPATH	Tìm theo XPath
LINK_TEXT	By.LINK_TEXT	Tìm link theo nội dung đầy đủ
PARTIAL_LINK_TEXT	By.PARTIAL_LINK_TEXT	Tìm link theo một phần nội dung
2.2. Cách sử dụng từng loại By
Giả sử HTML:
<input id="username" name="user" class="form-control">

<button class="btn-login">Đăng nhập</button>

<a href="/report">Xem báo cáo</a>
Tìm theo ID:
element = driver.find_element(By.ID, "username")
Tìm theo NAME:
element = driver.find_element(By.NAME, "user")
Tìm theo CLASS_NAME:
element = driver.find_element(By.CLASS_NAME, "form-control")
Lưu ý: By.CLASS_NAME chỉ nhận một tên class, không truyền chuỗi chứa nhiều class cách nhau bằng dấu cách.

Tìm theo TAG_NAME:
element = driver.find_element(By.TAG_NAME, "input")
Tìm theo CSS_SELECTOR:
element = driver.find_element(By.CSS_SELECTOR, "#username")element = driver.find_element(By.CSS_SELECTOR, ".form-control")element = driver.find_element(    By.CSS_SELECTOR,    'input[name="user"]')
Tìm theo XPATH:
element = driver.find_element(    By.XPATH,    '//*[@id="username"]')element = driver.find_element(    By.XPATH,    '//button[text()="Đăng nhập"]')
Tìm theo LINK_TEXT:
element = driver.find_element(    By.LINK_TEXT,    "Xem báo cáo")
Tìm theo PARTIAL_LINK_TEXT:
element = driver.find_element(    By.PARTIAL_LINK_TEXT,    "báo cáo")
2.3. Phân biệt find_element() và find_elements()
Đây là hai phương thức bạn sẽ dùng liên tục.
# Tìm một phần tửelement = driver.find_element(By.TAG_NAME, "input")# Tìm tất cả phần tửelements = driver.find_elements(By.TAG_NAME, "input")
Ví dụ lấy tất cả ô nhập liệu:
inputs = driver.find_elements(By.TAG_NAME, "input")for item in inputs:    print(item.get_attribute("name"))
Kết quả là danh sách tên các ô input trên website.

Lưu ý: find_element() không tìm thấy sẽ phát sinh NoSuchElementException, còn find_elements() không tìm thấy sẽ trả về danh sách rỗng.
3. Select – Xử lý Dropdown (danh sách thả xuống)
Import:
from selenium.webdriver.support.ui import Select
Select là lớp chuyên dùng để thao tác với thẻ HTML <select>.

Ví dụ website có danh sách chọn phòng ban:
<select id="department">
    <option value="">-- Chọn phòng ban --</option>
    <option value="1">Phòng Kế hoạch</option>
    <option value="2">Phòng Kỹ thuật</option>
    <option value="3">Phòng Tài chính</option>
</select>
3.1. Khởi tạo Select
dropdown = driver.find_element(By.ID, "department")select = Select(dropdown)
Giải thích:
- find_element(): Tìm phần tử HTML.
- Select(dropdown): Chuyển phần tử <select> thành đối tượng có thể thao tác bằng các phương thức Select.
3.2. Các phương thức Select thường dùng
Cú pháp	Chức năng
"select.select_by_value(""1"")"	Chọn theo giá trị thuộc tính value
"select.select_by_visible_text(""Phòng Kỹ thuật"")"	Chọn theo nội dung hiển thị
select.select_by_index(0)	Chọn theo vị trí
select.first_selected_option	Lấy option đang được chọn đầu tiên
select.all_selected_options	Lấy tất cả option đang được chọn
select.options	Lấy toàn bộ option
"select.deselect_by_value(""1"")"	Bỏ chọn theo value
"select.deselect_by_visible_text(""Phòng Kỹ thuật"")"	Bỏ chọn theo nội dung
select.deselect_by_index(0)	Bỏ chọn theo vị trí
select.deselect_all()	Bỏ chọn tất cả
Lưu ý: Các phương thức deselect_*() chỉ dùng được với dropdown hỗ trợ chọn nhiều (multiple).
3.3. Ví dụ cách chọn Dropdown
Cách 1: Chọn theo value
dropdown = driver.find_element(By.ID, "department")select = Select(dropdown)select.select_by_value("2")
Kết quả: Chọn Phòng Kỹ thuật.

Cách 2: Chọn theo nội dung hiển thị
select.select_by_visible_text("Phòng Tài chính")
Cách 3: Chọn theo vị trí
select.select_by_index(1)
Lưu ý: Index bắt đầu từ 0, tức option đầu tiên có index bằng 0.
3.4. Lấy giá trị Dropdown đang được chọn
selected = select.first_selected_optionprint(selected.text)print(selected.get_attribute("value"))
Kết quả:
Phòng Kỹ thuật
2
3.5. Lấy toàn bộ danh sách Dropdown
options = select.optionsfor option in options:    print(        option.text,        option.get_attribute("value")    )
Kết quả:
-- Chọn phòng ban --
Phòng Kế hoạch 1
Phòng Kỹ thuật 2
Phòng Tài chính 3
3.6. Dropdown chọn nhiều giá trị
Ví dụ:
<select id="skills" multiple>
    <option value="1">Python</option>
    <option value="2">SQL</option>
    <option value="3">Java</option>
</select>
Selenium:
dropdown = driver.find_element(By.ID, "skills")select = Select(dropdown)# Chọn nhiều giá trịselect.select_by_value("1")select.select_by_value("2")# Lấy danh sách đã chọnfor item in select.all_selected_options:    print(item.text)# Bỏ chọn một giá trịselect.deselect_by_value("1")# Bỏ chọn tất cảselect.deselect_all()
Điểm cần nhớ: Select chỉ sử dụng được với thẻ <select> và <option> HTML chuẩn. Nếu website thiết kế dropdown bằng div, li, JavaScript hoặc framework giao diện thì phải dùng find_element() và các thao tác click thông thường.

## support
### ui
#### WebDriverWait (Chờ phần tử hoặc điều kiện xuất hiện)
**WebDriverWait dùng để làm gì?**
```bash
Giả sử bạn thực hiện quy trình:
    1. Mở website.
    2. Nhập từ khóa tìm kiếm.
    3. Nhấn nút tìm kiếm.
    4. Website gọi API để lấy dữ liệu.
    5. Sau 3 giây dữ liệu mới xuất hiện.
=> Nếu Selenium tìm dữ liệu ngay sau bước 3, có thể gặp lỗi NoSuchElementException.
```
##### .until()
**Ex**
```py
wait = WebDriverWait(driver, 10)
element = wait.until(
    EC.presence_of_element_located(
        (By.ID, "result")    
    )
)
```
Giải thích:
Thành phần	Ý nghĩa
WebDriverWait()	Tạo đối tượng chờ
driver	Trình duyệt đang điều khiển
10	Thời gian chờ tối đa 10 giây
wait.until()	Chờ đến khi điều kiện đúng
EC	Các điều kiện chờ có sẵn
"(By.ID, ""result"")"	Định vị phần tử cần chờ
Mặc định, Selenium kiểm tra điều kiện theo chu kỳ khoảng 0,5 giây. Nếu điều kiện thỏa mãn trước 10 giây thì chạy tiếp ngay. Nếu hết thời gian mà vẫn không thỏa mãn, sẽ phát sinh TimeoutException.
4.3. Các phương thức WebDriverWait thường dùng
Cú pháp	Chức năng
wait.until(condition)	Chờ điều kiện đúng
wait.until_not(condition)	Chờ điều kiện không còn đúng
wait = WebDriverWait(driver, 10)	Chờ tối đa 10 giây
wait = WebDriverWait(driver, 20, poll_frequency=1)	Chờ tối đa 20 giây, kiểm tra mỗi 1 giây
Ví dụ:
wait = WebDriverWait(    driver,    timeout=20,    poll_frequency=1)
5. expected_conditions as EC – Các điều kiện chờ có sẵn
Import:
from selenium.webdriver.support import expected_conditions as EC
Đây là thành phần thường được sử dụng cùng WebDriverWait.

expected_conditions cung cấp các điều kiện để Selenium xác định khi nào có thể tiếp tục thao tác.

Bạn có thể hiểu đơn giản:
- WebDriverWait: Quy định phải chờ bao lâu.
- EC: Quy định cần chờ điều gì.
5.1. Các điều kiện EC thường dùng
Điều kiện	Chức năng
EC.presence_of_element_located()	Chờ phần tử xuất hiện trong DOM
EC.visibility_of_element_located()	Chờ phần tử hiển thị
EC.element_to_be_clickable()	Chờ phần tử có thể nhấn
EC.invisibility_of_element_located()	Chờ phần tử biến mất hoặc không hiển thị
EC.presence_of_all_elements_located()	Chờ tất cả phần tử phù hợp xuất hiện
EC.visibility_of_all_elements_located()	Chờ tất cả phần tử phù hợp hiển thị
EC.text_to_be_present_in_element()	Chờ phần tử chứa nội dung xác định
EC.title_contains()	Chờ tiêu đề chứa chuỗi
EC.title_is()	Chờ tiêu đề bằng chuỗi xác định
EC.url_contains()	Chờ URL chứa chuỗi
EC.url_to_be()	Chờ URL bằng đường dẫn xác định
EC.alert_is_present()	Chờ Alert xuất hiện
EC.frame_to_be_available_and_switch_to_it()	Chờ iframe sẵn sàng và chuyển vào iframe
5.2. Ví dụ sử dụng từng điều kiện
Giả sử website có:
<input id="username">
<button id="login">Đăng nhập</button>

<div id="result">Đăng nhập thành công</div>

<div id="loading">Đang tải...</div>
A. presence_of_element_located()

Chờ phần tử tồn tại trong HTML DOM.
element = wait.until(    EC.presence_of_element_located(        (By.ID, "result")    ))
Lưu ý: Phần tử có thể tồn tại nhưng chưa hiển thị trên màn hình.

B. visibility_of_element_located()

Chờ phần tử tồn tại và hiển thị.
element = wait.until(    EC.visibility_of_element_located(        (By.ID, "result")    ))
Đây là lựa chọn tốt khi bạn cần lấy nội dung hoặc tương tác với phần tử đang hiển thị.

C. element_to_be_clickable()

Chờ phần tử có thể nhấn.
button = wait.until(    EC.element_to_be_clickable(        (By.ID, "login")    ))button.click()
Đặc biệt hữu ích khi nhấn nút Đăng nhập, Lưu, Tìm kiếm hoặc Gửi.

D. invisibility_of_element_located()

Chờ phần tử loading biến mất.
wait.until(    EC.invisibility_of_element_located(        (By.ID, "loading")    ))
E. presence_of_all_elements_located()

Chờ danh sách các phần tử xuất hiện.
rows = wait.until(    EC.presence_of_all_elements_located(        (By.CSS_SELECTOR, "table tbody tr")    ))for row in rows:    print(row.text)
F. text_to_be_present_in_element()

Chờ nội dung xuất hiện.
wait.until(    EC.text_to_be_present_in_element(        (By.ID, "result"),        "Đăng nhập thành công"    ))
G. title_contains()

Chờ tiêu đề trang chứa nội dung.
wait.until(    EC.title_contains("Dashboard"))
H. url_contains()

Chờ URL chứa một chuỗi.
wait.until(    EC.url_contains("dashboard"))
I. alert_is_present()

Chờ hộp thoại Alert xuất hiện.
alert = wait.until(    EC.alert_is_present())print(alert.text)alert.accept()
J. frame_to_be_available_and_switch_to_it()

Chờ iframe và tự động chuyển Selenium vào iframe đó.
wait.until(    EC.frame_to_be_available_and_switch_to_it(        (By.ID, "my_frame")    ))
Sau khi chuyển vào iframe, bạn có thể tìm các phần tử nằm bên trong iframe.

Muốn quay về trang chính:
driver.switch_to.default_content()
6. Kết hợp By, Select, WebDriverWait và EC trong một chương trình
Đây là phần bạn nên đặc biệt chú ý vì khi làm dự án thực tế, các thành phần này thường được sử dụng cùng nhau.

Giả sử bạn cần tự động thực hiện quy trình:
1. Mở website.
2. Chờ ô nhập username xuất hiện.
3. Nhập username.
4. Nhập password.
5. Chọn phòng ban trong Dropdown.
6. Chờ nút Đăng nhập có thể nhấn.
7. Nhấn Đăng nhập.
8. Chờ thông báo đăng nhập thành công.
9. Kiểm tra kết quả.
Ví dụ sử dụng website Selenium Web Form để minh họa cách thao tác:
from selenium import webdriverfrom selenium.webdriver.chrome.options import Optionsfrom selenium.webdriver.common.by import Byfrom selenium.webdriver.support.ui import Select, WebDriverWaitfrom selenium.webdriver.support import expected_conditions as EC# 1. Cấu hình Chromeoptions = Options()options.add_argument("--start-maximized")# 2. Khởi tạo trình duyệtdriver = webdriver.Chrome(options=options)# 3. Khởi tạo WebDriverWaitwait = WebDriverWait(driver, 10)try:    # 4. Mở website    driver.get(        "https://www.selenium.dev/selenium/web/web-form.html"    )    # 5. Chờ ô nhập liệu xuất hiện    textbox = wait.until(        EC.visibility_of_element_located(            (By.NAME, "my-text")        )    )    # 6. Nhập dữ liệu    textbox.send_keys("Nguyen Van A")    # 7. Tìm phần tử textarea    textarea = driver.find_element(        By.NAME, "my-textarea"    )    textarea.send_keys("Du lieu kiem thu")    # 8. Chờ nút Submit có thể nhấn    button = wait.until(        EC.element_to_be_clickable(            (By.CSS_SELECTOR, "button")        )    )    # 9. Nhấn nút    button.click()    # 10. Chờ kết quả hiển thị    result = wait.until(        EC.visibility_of_element_located(            (By.ID, "message")        )    )    # 11. Kiểm tra kết quả    print("Ket qua:", result.text)    assert result.text == "Received!"finally:    # 12. Đóng trình duyệt    driver.quit()
Lưu ý: Website ví dụ này không có Dropdown đăng nhập, nên phần Select được minh họa riêng ở phần 3. Khi làm với website thực tế, bạn chỉ sử dụng Select nếu phần tử là thẻ <select>.
7. Bảng tổng hợp các thư viện bạn vừa học
Để dễ ghi nhớ, bạn có thể lưu bảng này làm tài liệu tra cứu khi lập trình.
Thư viện	Đối tượng/phương thức	Công dụng
Options	add_argument()	Cấu hình Chrome
Options	add_experimental_option()	Cấu hình nâng cao
By	ID	Tìm phần tử theo ID
By	NAME	Tìm theo NAME
By	CLASS_NAME	Tìm theo class
By	XPATH	Tìm theo XPath
By	CSS_SELECTOR	Tìm theo CSS
Select	select_by_value()	Chọn Dropdown theo value
Select	select_by_visible_text()	Chọn theo nội dung
Select	select_by_index()	Chọn theo vị trí
Select	options	Lấy danh sách option
WebDriverWait	until()	Chờ điều kiện
WebDriverWait	until_not()	Chờ điều kiện không còn đúng
EC	presence_of_element_located()	Chờ phần tử tồn tại
EC	visibility_of_element_located()	Chờ phần tử hiển thị
EC	element_to_be_clickable()	Chờ phần tử có thể nhấn
EC	invisibility_of_element_located()	Chờ phần tử biến mất
EC	text_to_be_present_in_element()	Chờ văn bản xuất hiện
EC	alert_is_present()	Chờ Alert
8. Một số lưu ý khi sử dụng các thư viện này
1. Không lạm dụng time.sleep()

Nên ưu tiên:
wait.until(    EC.visibility_of_element_located(        (By.ID, "result")    ))
Thay vì:
time.sleep(5)
2. Không sử dụng Select cho mọi Dropdown

Chỉ sử dụng Select cho thẻ HTML <select> chuẩn.

3. Phân biệt tồn tại và hiển thị
- presence_of_element_located: Có trong DOM.
- visibility_of_element_located: Có trong DOM và đang hiển thị.
- element_to_be_clickable: Hiển thị và được kích hoạt để nhấn.
4. Hạn chế kết hợp Implicit Wait và Explicit Wait

Khi mới học, nên ưu tiên Explicit Wait (WebDriverWait) để dễ kiểm soát thời gian chờ.
9. Bài tập thực hành
Tôi đề xuất bạn thực hành ba bài sau để nắm chắc các thành phần vừa học.
Bài tập kiểm tra kiến thức
Bài 1 – Options

Khởi tạo Chrome, mở toàn màn hình, đặt ngôn ngữ tiếng Việt và truy cập Google.
Bài 2 – By và Select

Mở website Selenium Web Form, tìm các phần tử bằng ID, NAME, CSS Selector và thực hành Dropdown trên một trang có thẻ select.
Bài 3 – WebDriverWait và EC

Mở website, chờ ô nhập liệu hiển thị, nhập dữ liệu, chờ nút nhấn được, gửi biểu mẫu và kiểm tra kết quả.
Gửi bài tập để kiểm tra
Tài liệu tham khảo chính thức:
- Selenium WebDriver.
- Selenium Python API.
- Expected Conditions API.
Lời khuyên của tôi: Hãy học thật chắc 4 thành phần By, Select, WebDriverWait, EC. Đây là bộ công cụ nền tảng để bạn xử lý phần lớn thao tác trên các website có biểu mẫu, bảng dữ liệu, Dropdown và nội dung tải động.

As this conversation gets longer, ChatGPT may lose track of details from earlier in the chat. Upgrade for more context in every conversation.
Upgrade to Plus
webdriver.Chrome()	Khởi tạo Chrome
driver.get(url)	Truy cập website
driver.quit()	Đóng trình duyệt và kết thúc phiên làm việc
Trong Selenium, biến driver thường được sử dụng để điều khiển trình duyệt trong suốt chương trình.
5. Các lệnh Selenium WebDriver cơ bản
Đây là phần quan trọng nhất khi bắt đầu học Selenium.
5.1. Nhóm lệnh điều khiển trình duyệt
Cú pháp	Chức năng
driver.get(url)	Mở website
driver.back()	Quay lại trang trước
driver.forward()	Đi tới trang tiếp theo
driver.refresh()	Tải lại trang
driver.title	Lấy tiêu đề trang
driver.current_url	Lấy URL hiện tại
driver.quit()	Đóng toàn bộ phiên trình duyệt
driver.close()	Đóng tab/cửa sổ hiện tại
Ví dụ:
from selenium import webdriverdriver = webdriver.Chrome()driver.get("https://www.google.com")print("Tiêu đề:", driver.title)print("Đường dẫn:", driver.current_url)driver.refresh()driver.quit()
5.2. Nhóm lệnh tìm kiếm phần tử trên website
Đây là nhóm lệnh cực kỳ quan trọng.

Muốn Selenium nhập dữ liệu, nhấn nút hoặc lấy nội dung thì trước tiên phải tìm được phần tử HTML tương ứng.

Ví dụ website có ô tìm kiếm:
<input id="search" name="q" type="text">
Selenium có thể tìm ô này bằng nhiều cách.
Cú pháp	Ý nghĩa
find_element()	Tìm một phần tử đầu tiên
find_elements()	Tìm danh sách các phần tử
By.ID	Tìm theo thuộc tính ID
By.NAME	Tìm theo thuộc tính NAME
By.CLASS_NAME	Tìm theo tên class
By.TAG_NAME	Tìm theo tên thẻ HTML
By.CSS_SELECTOR	Tìm theo CSS Selector
By.XPATH	Tìm theo XPath
By.LINK_TEXT	Tìm theo nội dung đầy đủ của liên kết
By.PARTIAL_LINK_TEXT	Tìm theo một phần nội dung liên kết
Cú pháp:
from selenium.webdriver.common.by import Byelement = driver.find_element(By.ID, "search")
Ví dụ đầy đủ:
from selenium import webdriverfrom selenium.webdriver.common.by import Bydriver = webdriver.Chrome()driver.get("https://www.google.com")# Tìm ô tìm kiếmsearch_box = driver.find_element(By.NAME, "q")# In thông tin phần tửprint(search_box)driver.quit()
Phân biệt hai lệnh:
element = driver.find_element(By.TAG_NAME, "input")
Tìm một phần tử đầu tiên phù hợp.
elements = driver.find_elements(By.TAG_NAME, "input")
Tìm tất cả phần tử phù hợp và trả về danh sách.
5.3. Nhóm lệnh thao tác với phần tử
Sau khi tìm được phần tử, bạn có thể thực hiện các thao tác.
Cú pháp	Chức năng
element.click()	Nhấn vào phần tử
"element.send_keys(""text"")"	Nhập nội dung
element.clear()	Xóa nội dung trong ô nhập
element.submit()	Gửi biểu mẫu
element.text	Lấy nội dung văn bản
"element.get_attribute(""href"")"	Lấy giá trị thuộc tính HTML
element.is_displayed()	Kiểm tra có hiển thị không
element.is_enabled()	Kiểm tra có được kích hoạt không
element.is_selected()	Kiểm tra checkbox/radio đã chọn chưa
Ví dụ:
# Tìm ô nhập liệuusername = driver.find_element(By.ID, "username")# Xóa nội dung cũusername.clear()# Nhập nội dung mớiusername.send_keys("admin")# Tìm nút đăng nhậplogin_button = driver.find_element(By.ID, "login")# Nhấn nútlogin_button.click()
Lưu ý: send_keys() không chỉ nhập chữ mà còn có thể gửi phím Enter, Tab, tổ hợp phím...

Ví dụ nhấn Enter:
from selenium.webdriver.common.keys import Keyssearch_box.send_keys("Python Selenium")search_box.send_keys(Keys.ENTER)
5.4. Nhóm lệnh lấy dữ liệu từ website
Giả sử website có đoạn HTML:
<h1 id="title">Báo cáo sản xuất</h1>

<a href="https://example.com/report">Tải báo cáo</a>
Bạn có thể lấy dữ liệu:
# Lấy nội dung văn bảntitle = driver.find_element(By.ID, "title").textprint(title)
Lấy đường dẫn liên kết:
link = driver.find_element(By.TAG_NAME, "a")url = link.get_attribute("href")print(url)
Lấy thuộc tính khác:
element.get_attribute("id")element.get_attribute("class")element.get_attribute("value")element.get_attribute("src")
5.5. Nhóm lệnh xử lý Dropdown, Checkbox và Radio
A. Dropdown

Ví dụ HTML:
<select id="department">
    <option value="1">Phòng Kế hoạch</option>
    <option value="2">Phòng Kỹ thuật</option>
</select>
Sử dụng Selenium:
from selenium.webdriver.support.ui import Selectdropdown = driver.find_element(By.ID, "department")select = Select(dropdown)# Chọn theo giá trị valueselect.select_by_value("1")# Chọn theo nội dung hiển thịselect.select_by_visible_text("Phòng Kỹ thuật")# Chọn theo vị tríselect.select_by_index(0)
B. Checkbox
checkbox = driver.find_element(By.ID, "agree")if not checkbox.is_selected():    checkbox.click()
C. Radio
radio = driver.find_element(By.ID, "male")radio.click()
5.6. Nhóm lệnh chờ website tải dữ liệu
Đây là kiến thức rất quan trọng.

Ví dụ: Bạn nhấn nút tìm kiếm, website cần 3 giây để tải kết quả. Nếu Selenium tìm dữ liệu ngay lập tức thì có thể báo lỗi không tìm thấy phần tử.

Có hai cách phổ biến.

Cách 1: Chờ cố định bằng time.sleep()
import timetime.sleep(3)
Selenium sẽ dừng chương trình 3 giây rồi chạy tiếp.

Cách 2: Explicit Wait (nên ưu tiên)
from selenium.webdriver.common.by import Byfrom selenium.webdriver.support.ui import WebDriverWaitfrom selenium.webdriver.support import expected_conditions as ECwait = WebDriverWait(driver, 10)element = wait.until(    EC.presence_of_element_located((By.ID, "result")))
Ý nghĩa:
- WebDriverWait(driver, 10): Chờ tối đa 10 giây.
- until(): Chờ điều kiện xảy ra.
- presence_of_element_located(): Chờ phần tử xuất hiện trong DOM.
- Nếu phần tử xuất hiện sớm, chương trình chạy tiếp ngay, không cần chờ đủ 10 giây.
Một số điều kiện thường dùng:
Điều kiện	Chức năng
presence_of_element_located()	Phần tử tồn tại trong HTML
visibility_of_element_located()	Phần tử tồn tại và hiển thị
element_to_be_clickable()	Phần tử có thể nhấn
text_to_be_present_in_element()	Chờ văn bản xuất hiện
invisibility_of_element_located()	Chờ phần tử biến mất
url_contains()	Chờ URL chứa chuỗi xác định
Ví dụ chờ nút có thể nhấn:
button = wait.until(    EC.element_to_be_clickable((By.ID, "submit")))button.click()
Theo tài liệu Selenium, Explicit Wait thường là lựa chọn tốt hơn việc sử dụng sleep() cố định để đồng bộ với website. Selenium+1

5.7. Nhóm lệnh xử lý cửa sổ và Tab
Cú pháp	Chức năng
driver.window_handles	Lấy danh sách các cửa sổ/tab
driver.current_window_handle	Lấy ID cửa sổ hiện tại
driver.switch_to.window(handle)	Chuyển sang tab khác
"driver.switch_to.new_window(""tab"")"	Mở tab mới
"driver.switch_to.new_window(""window"")"	Mở cửa sổ mới
Ví dụ:
# Lấy danh sách tabtabs = driver.window_handles# Chuyển sang tab thứ haidriver.switch_to.window(tabs[1])
5.8. Nhóm lệnh xử lý Alert
Ví dụ website hiện thông báo JavaScript:
alert("Bạn có chắc chắn muốn xóa?");
Selenium xử lý:
alert = driver.switch_to.alert# Đọc nội dungprint(alert.text)# Đồng ýalert.accept()# Hoặc từ chối# alert.dismiss()
6. Một chương trình Selenium hoàn chỉnh
Bây giờ hãy kết hợp các lệnh đã học để tạo một chương trình thực tế.

Mục tiêu:
1. Mở Chrome.
2. Truy cập website thử nghiệm.
3. Tìm ô nhập liệu.
4. Nhập nội dung.
5. Nhấn nút gửi.
6. Lấy kết quả trả về.
7. Đóng trình duyệt.
Sử dụng website thực hành chính thức của Selenium.
Ví dụ có thể chạy trực tiếp
from selenium import webdriverfrom selenium.webdriver.common.by import Byfrom selenium.webdriver.support.ui import WebDriverWaitfrom selenium.webdriver.support import expected_conditions as EC# 1. Khởi tạo Chromedriver = webdriver.Chrome()try:    # 2. Truy cập website    driver.get(        "https://www.selenium.dev/selenium/web/web-form.html"    )    # 3. Khởi tạo thời gian chờ    wait = WebDriverWait(driver, 10)    # 4. Tìm ô nhập liệu    textbox = wait.until(        EC.visibility_of_element_located(            (By.NAME, "my-text")        )    )    # 5. Nhập dữ liệu    textbox.send_keys("Hoc Selenium Python")    # 6. Tìm nút Submit    button = driver.find_element(        By.TAG_NAME, "button"    )    # 7. Nhấn nút    button.click()    # 8. Chờ kết quả
Kết quả mong đợi:
Kết quả: Received!
Ví dụ này dựa trên bài thực hành chính thức của Selenium. Selenium+1

7. Cách sử dụng XPath và CSS Selector
Khi làm Selenium thực tế, bạn sẽ thường xuyên gặp hai cách tìm phần tử này.

Đây là kiến thức nên học kỹ vì nhiều website không có ID hoặc NAME rõ ràng.

Giả sử HTML:
<input id="username" class="form-control" type="text">

<button class="btn-login">Đăng nhập</button>
A. CSS Selector
# Tìm theo IDdriver.find_element(By.CSS_SELECTOR, "#username")# Tìm theo classdriver.find_element(By.CSS_SELECTOR, ".form-control")# Tìm theo thẻdriver.find_element(By.CSS_SELECTOR, "input")# Tìm theo thuộc tínhdriver.find_element(    By.CSS_SELECTOR,    'input[type="text"]')# Tìm nút theo classdriver.find_element(    By.CSS_SELECTOR,    "button.btn-login")
B. XPath
# Tìm theo IDdriver.find_element(    By.XPATH, '//*[@id="username"]')# Tìm theo classdriver.find_element(    By.XPATH, '//*[@class="form-control"]')# Tìm theo tên thẻdriver.find_element(    By.XPATH, "//input")# Tìm nút theo nội dungdriver.find_element(    By.XPATH, "//button[text()='Đăng nhập']")# Tìm theo thuộc tínhdriver.find_element(    By.XPATH, '//input[@type="text"]')# Tìm phần tử chứa một phần nội dungdriver.find_element(    By.XPATH, "//button[contains(text(), 'Đăng')]")
Nên nhớ:
Trường hợp	Nên dùng
Có ID rõ ràng	By.ID
Có NAME rõ ràng	By.NAME
Có class rõ ràng	By.CLASS_NAME
Tìm theo cấu trúc HTML	By.CSS_SELECTOR
Tìm theo nội dung văn bản	By.XPATH
Tìm phần tử có quan hệ cha/con phức tạp	By.XPATH
8. Một số lỗi thường gặp khi sử dụng Selenium
Lỗi	Nguyên nhân thường gặp
NoSuchElementException	Không tìm thấy phần tử
TimeoutException	Chờ quá thời gian quy định
ElementNotInteractableException	Phần tử không thể thao tác
ElementClickInterceptedException	Có phần tử khác che nút
StaleElementReferenceException	Phần tử cũ không còn hợp lệ
SessionNotCreatedException	Không tạo được phiên trình duyệt
Một nguyên tắc quan trọng: không nên mặc định rằng website đã tải xong thì mọi thành phần trên website cũng đã sẵn sàng để thao tác.
9. Phân biệt Selenium với Requests và BeautifulSoup
Nếu bạn học Python để tự động hóa và thu thập dữ liệu web thì nên biết cả ba thư viện.
Selenium

Điều khiển trình duyệt thật, có thể nhấn nút, nhập dữ liệu, đăng nhập, chuyển trang.
Tự động hóa trình duyệt
Requests

Gửi HTTP request để lấy dữ liệu từ máy chủ, không cần mở trình duyệt.
Giao tiếp HTTP
BeautifulSoup

Phân tích HTML/XML để trích xuất dữ liệu như bảng, tiêu đề, liên kết.
Phân tích HTML
Ví dụ:
- Muốn tự động đăng nhập vào website: Selenium.
- Muốn lấy dữ liệu từ API: Requests.
- Muốn phân tích bảng HTML: BeautifulSoup.
- Muốn tự động đăng nhập, tìm kiếm rồi tải báo cáo: Selenium có thể phù hợp.
10. Lộ trình học Selenium đề xuất
Nếu mới bắt đầu, tôi khuyên bạn học theo thứ tự sau:
Thứ tự	Nội dung	Mức độ
1	Khởi tạo WebDriver, mở và đóng trình duyệt	Cơ bản
2	Tìm phần tử bằng ID, NAME, CSS, XPath	Rất quan trọng
3	Click, send_keys, clear	Cơ bản
4	Lấy dữ liệu bằng text, get_attribute	Cơ bản
5	Xử lý dropdown, checkbox, radio	Trung bình
6	Explicit Wait, Expected Conditions	Rất quan trọng
7	Xử lý nhiều tab, popup, alert	Trung bình
8	Upload và download file	Trung bình
9	Xử lý bảng HTML, phân trang	Nâng cao
10	Tự động hóa quy trình hoàn chỉnh	Nâng cao
Tài liệu chính thức: Selenium WebDriver Documentation và Selenium Python API Reference.
11. Bài tập thực hành để nắm vững Selenium
Tôi đề xuất học theo kiểu làm từng bài tập, không chỉ đọc cú pháp.
Danh sách bài tập
0/6 hoàn thành
[ ] Bài 1: Mở trình duyệt

Mở Chrome, truy cập Google, in tiêu đề và URL.
[ ] Bài 2: Tìm phần tử

Tìm ô tìm kiếm bằng ID, NAME và CSS Selector.
[ ] Bài 3: Nhập và tìm kiếm

Nhập từ khóa Python Selenium và nhấn Enter.
[ ] Bài 4: Lấy dữ liệu

Lấy tiêu đề, văn bản và liên kết trên website.
[ ] Bài 5: Đăng nhập tự động

Thực hành điền username, password và nhấn Login trên website thử nghiệm.
[ ] Bài 6: Tải báo cáo

Tìm nút Download và tự động tải file.
Một câu hỏi để xác định hướng học tiếp theo:

Bạn muốn học Selenium chủ yếu để làm công việc nào?
1. Tự động đăng nhập website, nhập biểu mẫu và thao tác thay con người.
2. Thu thập dữ liệu từ website (Web Scraping).
3. Tự động tải báo cáo Excel/PDF từ các website quản lý.
4. Kiểm thử phần mềm và kiểm tra chức năng website.
5. Học toàn diện Selenium Python từ cơ bản đến nâng cao.
Tôi có thể hướng dẫn bạn theo từng bài, giải thích từng dòng code và giao bài tập thực hành trên Windows.