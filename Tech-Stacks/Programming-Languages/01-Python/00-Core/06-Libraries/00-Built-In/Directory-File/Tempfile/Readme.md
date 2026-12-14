- [Directory Structure](#directory-structure)
- [Tempfile Introduction (dùng để tạo và quản lý các file/thư mục tạm thời)](#tempfile-introduction-dùng-để-tạo-và-quản-lý-các-filethư-mục-tạm-thời)
---
# Directory Structure
Tempfile/       
└── [Process](Process.md)  ```mình dùng thư mục này thể thao tác trong tempfile```  

# Tempfile Introduction (dùng để tạo và quản lý các file/thư mục tạm thời)
**Tại sao cần file tạm?**
*Ex*
```bash
- Tải file từ internet rồi xử lý
- Chuyển đổi SVG → PDF
- Giải nén file
- Xử lý ảnh trước khi lưu chính thức

Thay vì tạo:
    - file = open("temp.pdf", "w") rồi phải tự xóa, thì dùng tempfile: with tempfile.NamedTemporaryFile() as f: # dùng file
    - Khi kết thúc, file được xóa tự động.
```