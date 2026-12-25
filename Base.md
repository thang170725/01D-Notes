+ [<<Back](README.md)
- [Directory Structure](#directory-structure)
---
# Directory Structure
dev-notes/                                                  ```mình dùng thư mục này là second brain```    
├── [Companies](Companies/Base.md)                          ```mình dùng thư mục này để xem giới thiệu về các công ty công nghệ (các dịch vụ của họ)```   
├── [Domains](Domains/Base.md)                              ```mình dùng thư mục này để xem các lĩnh vực trong ngành IT```   
├── [System-Architectures](System-Architectures/Base.md)    ```mình dùng thư mục này để thiết kế kiến trúc hệ thống```   
├── [Tech-Stacks](Tech-Stacks/Base.md)                      ```mình dùng thư mục này để xem tất cả kiến thức về lĩnh vục trong CNTT```   
└── [Terminology](Terminology/Base.md)                      ```mình dùng thư mục này để xem tất cả thuật ngữ chuyên ngành IT```   

ruamel.yaml
Cách 1: Mở nhanh bằng menu ứng dụng (khuyên dùng)
MK admin: Zk0lMmOQSjDT
Nhấn phím Super (phím Windows) trên bàn phím để mở danh sách ứng dụng.
Gõ Hikvision.
Nhấn Enter hoặc bấm vào Hikvision Camera (Live).
Khi xem xong: bấm nút X trên cửa sổ video hoặc nhấn phím q để tắt.

(File shortcut nằm tại hikvision-cam.desktop)

Cách 2: Mở bằng Terminal
Mở Terminal (Ctrl + Alt + T).
Chạy lệnh xem Full HD 1080p (luồng chính):
bash
~/.local/bin/hikvision-cam
(Hoặc nếu muốn nhẹ hơn / mạng yếu, xem luồng phụ):
bash
~/.local/bin/hikvision-cam sub
Khi xem xong: nhấn phím q trong cửa sổ video (hoặc Ctrl + C trong Terminal).

(Script chạy nằm tại hikvision-cam)

Xem mật khẩu / vào trang quản trị camera (khi cần)
Xem lại IP, user, mật khẩu tại file: credentials.env
Mở trình duyệt truy cập: http://192.168.80.200 (tài khoản admin, mật khẩu CAM_PASS trong file trên).
Lưu ý nếu chưa dọn IP phụ tạm

Nếu bạn chưa chạy lệnh gỡ IP phụ lúc nãy, chạy 1 lần trong Terminal là xong:

bash
sudo ip addr del 192.168.1.100/24 dev enp2s0