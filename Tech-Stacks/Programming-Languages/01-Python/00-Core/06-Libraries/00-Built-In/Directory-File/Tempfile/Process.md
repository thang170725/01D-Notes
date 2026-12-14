- [.NamedTemporaryFile (Tạo một file tạm có tên thật trên ổ đĩa)](#namedtemporaryfile-tạo-một-file-tạm-có-tên-thật-trên-ổ-đĩa)
  - [.name (đường dẫn file)](#name-đường-dẫn-file)
  - [.read() (đọc file tạm)](#read-đọc-file-tạm)
  - [.write() (ghi vào file)](#write-ghi-vào-file)
  - [.close() (đóng file)](#close-đóng-file)
---
# .NamedTemporaryFile (Tạo một file tạm có tên thật trên ổ đĩa)
**Syn**
```bash
tempfile.NamedTemporaryFile(
    mode='w+b',
    buffering=-1,
    encoding=None,
    newline=None,
    suffix=None,
    prefix=None,
    dir=None,
    delete=True
)

- Input:
    + mode      : chế độ mở file
    + suffix	: đuôi file
    + prefix	: tiền tố tên file
    + dir	    : thư mục lưu
    + delete	: tự xóa khi đóng. 
        - True  : mặc định là True (khi thoát khỏi with sẽ xóa file)
        - False : Không xóa
```
**Ex: Tạo file tạm**
```python
import tempfile

with tempfile.NamedTemporaryFile(
        suffix=".pdf",
        delete=False
) as f:

    print(f.name)
```
## .name (đường dẫn file)
**Ex**
```python
import tempfile

with tempfile.NamedTemporaryFile() as f:
    print(f.name) # /tmp/tmp7h8x2abc
```
## .read() (đọc file tạm)
**Ex: Ghi và đọc file tạm**
```python
import tempfile

with tempfile.NamedTemporaryFile(mode="w+") as f:
    f.write("Hello")
    f.seek(0)

    print(f.read())
```
## .write() (ghi vào file)
## .close() (đóng file)
Các cú pháp cơ bản
Hàm	Công dụng
tempfile.TemporaryFile()	Tạo file tạm
tempfile.NamedTemporaryFile()	Tạo file tạm có tên
tempfile.TemporaryDirectory()	Tạo thư mục tạm
tempfile.mkstemp()	Tạo file tạm cấp thấp
tempfile.mkdtemp()	Tạo thư mục tạm
tempfile.gettempdir()	Lấy đường dẫn thư mục tạm mặc định

Ví dụ 1: Tạo file tạm
import tempfilewith tempfile.TemporaryFile(mode="w+t") as file:    file.write("Hello Agent")    file.seek(0)    content = file.read()    print(content)



Kết quả:
Hello Agent


Giải thích:
- TemporaryFile(): Tạo file tạm.
- w+t: Mở file ở chế độ đọc/ghi dạng text.
- write(): Ghi dữ liệu.
- seek(0): Đưa con trỏ về đầu file.
- read(): Đọc dữ liệu.
Khi thoát khỏi with, file được tự động đóng và thường được xóa.
Ví dụ 2: Tạo file tạm có tên
import tempfilewith tempfile.NamedTemporaryFile(    mode="w",    suffix=".txt") as file:    print(file.name)    file.write("Temporary data")



Kết quả giả định trên macOS:
/var/folders/xx/tmpabc123.txt


Tên file thực tế sẽ khác nhau mỗi lần chạy.
Ví dụ 3: Tạo thư mục tạm
import tempfileimport oswith tempfile.TemporaryDirectory() as folder:    print(folder)    file_path = os.path.join(folder, "data.txt")    with open(file_path, "w") as file:        file.write("Hello World")    print(os.path.exists(file_path))



Kết quả giả định:
/var/folders/xx/T/tmpxyz123
True


Khi kết thúc khối with, thư mục và nội dung bên trong sẽ được xóa.

Ứng dụng trong AI Agent:

Giả sử Hermes Agent nhận được một file PDF:
1. Tải PDF về.
2. Lưu vào thư mục tạm bằng tempfile.
3. Đọc nội dung PDF.
4. Gửi nội dung cho LLM.
5. Xóa file tạm sau khi xử lý.
Nhờ vậy không cần lưu tất cả file trung gian vào ổ cứng lâu dài