- [Path (Tạo đối tượng)](#path-tạo-đối-tượng)
  - [/ (nối đường dẫn)](#-nối-đường-dẫn)
  - [.parent (dùng để lấy thư mục cha của một đường dẫn)](#parent-dùng-để-lấy-thư-mục-cha-của-một-đường-dẫn)
  - [.mkdir (Tạo thư mục)](#mkdir-tạo-thư-mục)
  - [.cwd() (thư mục làm việc hiện tại)](#cwd-thư-mục-làm-việc-hiện-tại)
  - [.iterdir() (Nó sẽ duyệt tất cả file và thư mục con)](#iterdir-nó-sẽ-duyệt-tất-cả-file-và-thư-mục-con)
  - [is\_dir() (Kiểm tra có phải thư mục không)](#is_dir-kiểm-tra-có-phải-thư-mục-không)
  - [.exists() (Kiểm tra file có tồn tại không)](#exists-kiểm-tra-file-có-tồn-tại-không)
  - [.name (Lấy tên cuối cùng)](#name-lấy-tên-cuối-cùng)
  - [.glob() (dùng để tìm các file hoặc thư mục theo một mẫu (pattern))](#glob-dùng-để-tìm-các-file-hoặc-thư-mục-theo-một-mẫu-pattern)
  - [.rglob()](#rglob)
  - [.resolve() (dùng để chuyển đường dẫn thành đường dẫn tuyệt đối)](#resolve-dùng-để-chuyển-đường-dẫn-thành-đường-dẫn-tuyệt-đối)
- [stem (tên file không bao gồm phần đuôi mở rộng)](#stem-tên-file-không-bao-gồm-phần-đuôi-mở-rộng)
- [with\_name() (tạo ra một đường dẫn mới bằng cách thay tên file, nhưng giữ nguyên thư mục chứa file)](#with_name-tạo-ra-một-đường-dẫn-mới-bằng-cách-thay-tên-file-nhưng-giữ-nguyên-thư-mục-chứa-file)
- [unlink() (dùng để xóa một file khỏi ổ đĩa)](#unlink-dùng-để-xóa-một-file-khỏi-ổ-đĩa)
---
# Path (Tạo đối tượng)
```bash
Dùng để biến một chuỗi thành một đối tượng đường dẫn.
  Nó là một đối tượng nên có rất nhiều hàm tiện ích.
```
**Ex**
```python
from pathlib import Path

path = Path("F:/jj/output/tables")

print(path) # F:\jj\output\tables
print(type(path)) # <class 'pathlib.WindowsPath'>
```
## / (nối đường dẫn)
**Ex**
```python
BASE_DIR = Path(r"D:\workspace\filter_signature")
YAML_PATH = BASE_DIR / "yolo_augmented_data" / "data.yaml"
```
## .parent (dùng để lấy thư mục cha của một đường dẫn)
**Ex1: Đường dẫn nhiều cấp**
```python
from pathlib import Path

path = Path("C:/Users/Thang/Documents/Python/demo.py")

print(path.parent) # C:\Users\Thang\Documents\Python
```
**Ex2: Lấy nhiều cấp cha**
```python
from pathlib import Path

path = Path("C:/Users/Thang/Documents/Python/demo.py")

print(path.parent)                # C:\Users\Thang\Documents\Python
print(path.parent.parent)         # C:\Users\Thang\Documents
print(path.parent.parent.parent)  # C:\Users\Thang
```
**Ex3: Lấy cấp cha thứ i**
```python
from pathlib import Path

path = Path("C:/Users/Thang/Documents/Python/demo.py")

print(path.parents[0]) # C:\Users\Thang\Documents\Python
print(path.parents[1]) # C:\Users\Thang\Documents
print(path.parents[2]) # C:\Users\Thang
```
## .mkdir (Tạo thư mục)
**Syn**
```bash
folder.mkdir(exist_ok=True, parents=True)

- Input:
    + exist_ok=True:
        - Nếu thư mục chưa có → tạo mới.
        - Nếu đã có → bỏ qua, không báo lỗi
    + parents=True: tự động tạo các thư mục cha nếu chưa có
```
## .cwd() (thư mục làm việc hiện tại)
**Syn**
```bash

- Output: <class 'pathlib.PosixPath'>
```
**Ex**
```python
from pathlib import Path

current_dir = Path.cwd()

print(current_dir)
/home/thang/project
```
## .iterdir() (Nó sẽ duyệt tất cả file và thư mục con)
**Ex**
```bash
tables
│
├── folder1
├── folder2
├── folder3
├── abc.txt
```
```python
from pathlib import Path

root = Path("tables")

for item in root.iterdir():
    print(item)
# tables\folder1
# tables\folder2
# tables\folder3
# tables\abc.txt
```
## is_dir() (Kiểm tra có phải thư mục không)
**Ex**
```bash
tables
│
├── folder1
├── folder2
├── a.txt
```
```python
for item in Path("tables").iterdir():
    print(item)
    print(item.is_dir())
# tables\folder1
# True

# tables\folder2
# True

# tables\a.txt
# False
```
## .exists() (Kiểm tra file có tồn tại không)
**Ex**
```python
from pathlib import Path

file = Path("abc.txt")

print(file.exists())
# Nếu có: True
# Không có: False
```
## .name (Lấy tên cuối cùng)
**Ex**
```python
folder = Path("F:/jj/output/tables/abc123")
print(folder.name) # abc123

file = Path("tables/test.json")
print(file.name) # test.json
```
## .glob() (dùng để tìm các file hoặc thư mục theo một mẫu (pattern))
**Syn**
```bash

- Output: Object - interable (đối tượng có thể )
```
**Ex1: Tìm tất cả file .txt trong cha**
```bash
# Giả sử thư mục của bạn là
# project/
# │
# ├── a.txt
# ├── b.txt
# ├── c.pdf
# ├── image.png
```
```python
from pathlib import Path

folder = Path("project")

for file in folder.glob("*.txt"):
    print(file)
# project\a.txt
# project\b.txt
```
**Ex2: Tìm tất cả file**
```python
from pathlib import Path

folder = Path("project")

for file in folder.glob("*"):
    print(file)
# a.txt
# b.txt
# c.pdf
# image.png
```
**Ex3: Tìm thư mục con**
```python
Giả sử
# project/
# │
# ├── data/
# ├── images/
# ├── test.py

from pathlib import Path

folder = Path("project")

for item in folder.glob("*"):
    if item.is_dir():
        print(item)
# project\data
# project\images
```
## .rglob()
**Ex: đếm file pdf**
```python
folder = Path(folder_path)

count = 0
for _ in folder.rglob("*.pdf"):
    count += 1
```
## .resolve() (dùng để chuyển đường dẫn thành đường dẫn tuyệt đối)
**Syn**
```bash
from pathlib import Path

Path.resolve(strict=False)

- Input:
    + strict=bool
        - False: mặc định, không bắt buộc đường dẫn phải tồn tại.
        - True: yêu cầu đường dẫn tồn tại; nếu không, Python sẽ báo lỗi FileNotFoundError.
```
**Ex: Đường dẫn tương đối → tuyệt đối**
*Giả sử bạn đang chạy Python tại thư mục D:\workspace\email_automation_project*
```python
from pathlib import Path

path = Path("data/original_data")

print(path.resolve()) # D:\workspace\email_automation_project\data\original_data
```
**Ex2: Xử lý . và ..**
```python
from pathlib import Path

path = Path("data/../data/original_data")
print(path.resolve()) # D:\workspace\email_automation_project\data\original_data
```
**Ex3: Dùng với __file__**
```python
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
print(BASE_DIR) # D:\workspace\email_automation_project\backend
```
# stem (tên file không bao gồm phần đuôi mở rộng)
Ví dụ:
Đường dẫn file ban đầu
D:/data/emails.json

emails

← stem

.json

← suffix (phần mở rộng)
from pathlib import Path

output_file = Path("D:/data/emails.json")

print(output_file.stem)    # emails
print(output_file.suffix)  # .json
print(output_file.name)    # emails.json
# with_name() (tạo ra một đường dẫn mới bằng cách thay tên file, nhưng giữ nguyên thư mục chứa file)
**Ex**
```python
from pathlib import Path

output_file = Path("D:/data/emails.json")
new_file = output_file.with_name("report.json")

print(new_file) # D:\data\report.json
# Lưu ý: with_name() chỉ tạo đối tượng đường dẫn mới, không tự tạo file trên ổ đĩa.
```
# unlink() (dùng để xóa một file khỏi ổ đĩa)

Trong dự án Zalo Bot của bạn, dòng QR_FILE.unlink(missing_ok=True) có nhiệm vụ xóa ảnh QR cũ trước khi tạo QR mới.
1. unlink() thuộc thư viện nào?
from pathlib import Path
Ví dụ tạo một đường dẫn:
from pathlib import PathQR_FILE = Path("qr/qr.png")
Lúc này QR_FILE là một đối tượng Path, có thể sử dụng các phương thức như:
- .exists() – kiểm tra file có tồn tại không.
- .unlink() – xóa file.
- .mkdir() – tạo thư mục.
- .rename() – đổi tên file.
- .read_text() – đọc nội dung file dạng văn bản.
- .write_text() – ghi nội dung vào file dạng văn bản.
2. Cú pháp unlink()
Path.unlink(missing_ok=False)
Có 1 tham số:
Tham số	Ý nghĩa
missing_ok	Cho phép file không tồn tại mà không báo lỗi
Có hai trường hợp:

Trường hợp 1:
QR_FILE.unlink()
- File tồn tại: xóa file.
- File không tồn tại: báo lỗi FileNotFoundError.
Trường hợp 2:
QR_FILE.unlink(missing_ok=True)
- File tồn tại: xóa file.
- File không tồn tại: bỏ qua, không báo lỗi.
3. Ví dụ thực tế
Giả sử cấu trúc thư mục:
project/
├── main.py
└── qr/
    └── qr.png
File qr.png đang chứa mã QR đăng nhập Zalo cũ.

Code:
from pathlib import PathQR_FILE = Path("qr/qr.png")QR_FILE.unlink(missing_ok=True)print("Đã xóa QR cũ")
Kết quả:
Đã xóa QR cũ
Sau khi chạy:
project/
├── main.py
└── qr/
File qr.png đã bị xóa.
4. Phân tích đoạn code Zalo Bot của bạn
Đoạn code:
QR_FILE.unlink(missing_ok=True)if request("/relogin", {"forceQR": True}).get("success") is not True:    raise RuntimeError("Bridge từ chối relogin")print(    "Đang tạo QR; chờ quét và xác nhận trong Zalo. Nhấn Ctrl+C để ngừng chờ.",    flush=True)
Giải thích thứ tự thực hiện:
1. Xóa QR cũ
   QR_FILE.unlink(missing_ok=True)
   
   
   Xóa ảnh QR cũ nếu tồn tại.
2. Yêu cầu Bridge đăng nhập lại
   request("/relogin", {"forceQR": True})
   
   
   Gửi yêu cầu tạo QR mới.
3. Kiểm tra kết quả
   .get("success") is not True
   
   
   Nếu Bridge không trả về success = True, chương trình báo lỗi.
4. Thông báo cho người vận hành
   print("Đang tạo QR...", flush=True)
   
   
   In thông báo và đẩy nội dung ra terminal ngay lập tức.
5. Một số phương thức pathlib nên biết
Phương thức	Chức năng	Ví dụ
exists()	Kiểm tra tồn tại	p.exists()
unlink()	Xóa file	p.unlink()
mkdir()	Tạo thư mục	p.mkdir()
rmdir()	Xóa thư mục rỗng	p.rmdir()
rename()	Đổi tên file	"p.rename(""new.png"")"
is_file()	Kiểm tra có phải file	p.is_file()
is_dir()	Kiểm tra có phải thư mục	p.is_dir()
stat()	Lấy thông tin file	p.stat()
Lưu ý: unlink() chỉ xóa file hoặc symbolic link, không dùng để xóa thư mục thông thường. Muốn xóa thư mục rỗng thì dùng rmdir().

Tóm lại: Trong code đăng nhập Zalo của bạn, QR_FILE.unlink(missing_ok=True) giúp loại bỏ QR cũ để tránh nhầm lẫn giữa mã QR đăng nhập cũ và mã QR mới.