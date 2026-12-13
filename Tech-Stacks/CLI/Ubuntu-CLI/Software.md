- [Install \& run .deb](#install--run-deb)
- [Cài GIMP (remove background img)](#cài-gimp-remove-background-img)
- [Installation LibreOffice](#installation-libreoffice)
- [Cài bộ gõ tiếng việt (linux)](#cài-bộ-gõ-tiếng-việt-linux)
- [Gỡ, xóa phần mềm, …](#gỡ-xóa-phần-mềm-)
- [Cách mở khóa Office 365](#cách-mở-khóa-office-365)
- [cloc (đếm số lượng dòng trong các file)](#cloc-đếm-số-lượng-dòng-trong-các-file)
  - [Installation](#installation)
  - [--version (Kiểm tra đã cài thành công)](#--version-kiểm-tra-đã-cài-thành-công)
---
# Install & run .deb
```bash
1. sudo apt update
2. sudo apt install ./google.deb
```
# Cài GIMP (remove background img)
```bash
sudo apt install gimp     # Ubuntu / Debian
sudo pacman -S gimp       # Arch
sudo dnf install gimp     # Fedora
```
# Installation LibreOffice
```bash
1. sudo apt update
2. sudo apt install libreoffice
```
**Fix lỗi av1**
```bash
ffmpeg -i dance_korea.mp4 -c:v libx264 -c:a aac output.mp4 # thường xuất hiện trên ubuntu
```
# Cài bộ gõ tiếng việt (linux)
    1. sudo add-apt-repository ppa:bamboo-engine/ibus-bamboo: Thêm PPA chính thức của Bamboo.
    2. sudo apt install software-properties-common: Nếu máy chưa có add-apt-repository thì cài thêm cái này.
    3. dpkg -l | grep bamboo: Kiểm tra xem đã cài bộ cài tiếng việt chưa.
    4. sudo apt update
    5. sudo apt install ibus-bamboo: Cài đặt ibus-bamboo.
    6. ibus restart: Thiết lập để sử dụng.
    7. Sau đó vào settings -> Region & Lanuage -> …
# Gỡ, xóa phần mềm, …
**Ex: Uninstall libreoffice**
```bash
1. Kiểm tra gói đã cài
    + dpkg -l | grep libreoffice    # Tìm phần mềm đã cài.
    + snap list | grep libreoffice
2. Gỡ phần mềm
    + sudo apt remove libreoffice
    + sudo apt purge 'libreoffice*' # Lệnh này sẽ xóa tất cả gói bắt đầu bằng libreoffice
3. Dọn sạch các gói phụ thuộc + file cấu hình
    + sudo apt autoremove --purge
    + sudo apt autoclean
4. Xóa dữ liệu LibreOffice trong thư mục người dùng
    + rm -rf ~/.config/libreoffice
    + rm -rf ~/.cache/libreoffice
    + rm -rf ~/.local/share/libreoffice
```
# Cách mở khóa Office 365
```bash
1. powershell iex (irm https://get.activated.win)
2. nhập số 2
3. nhập số 1
```
# cloc (đếm số lượng dòng trong các file)
## Installation
**Ubuntu / Debian**
```bash
sudo apt update
sudo apt install cloc
```
**Fedora**
```bash
sudo dnf install cloc
```
**Arch Linux**
```bash
sudo pacman -S cloc
```
## --version (Kiểm tra đã cài thành công)
**Ex: Đếm toàn bộ project**
```bash
cloc .
```
**Ex: Chỉ đếm Python**
```bash
cloc . --include-lang=Python
```
**Ex: Bỏ qua các thư mục không cần thống kê**
```bash
cloc . --exclude-dir=.venv,__pycache__,node_modules,.git
```
Lưu ý: cloc là công cụ độc lập, không cần cài vào virtual environment Python (.venv).

cloc . --vcs=git