- [du](#du)
  - [-sh . (Tổng dung lượng thư mục)](#-sh--tổng-dung-lượng-thư-mục)
  - [-sh \* (Dung lượng từng mục)](#-sh--dung-lượng-từng-mục)
- [df](#df)
  - [-h (Dung lượng ổ đĩa)](#-h-dung-lượng-ổ-đĩa)
- [tree (Hiển thị cấu trúc thư mục)](#tree-hiển-thị-cấu-trúc-thư-mục)
  - [Installation](#installation)
  - [-L ... (Hiển thị tối đa n cấp)](#-l--hiển-thị-tối-đa-n-cấp)
  - [-P](#-p)
  - [Language       files    blank   comment    code](#language-------files----blank---comment----code)
  - [JSON              10       40         0      400](#json--------------10-------40---------0------400)
---

Mình ưu tiên các lệnh phục vụ công việc lập trình, quản lý dự án, Git, SSH, Python, Node.js, Docker và vận hành local LLM trên Mac.
1. Lệnh điều hướng thư mục và file
Lệnh	Chức năng
pwd	Xem thư mục hiện tại
ls	Liệt kê file, thư mục
ls -la	Xem tất cả file, kể cả file ẩn
ls -lh	Xem dung lượng dễ đọc
cd folder	Đi vào thư mục
cd ..	Lùi một cấp
cd ~	Về thư mục Home
cd -	Quay lại thư mục trước
mkdir folder	Tạo thư mục
mkdir -p a/b/c	Tạo thư mục nhiều cấp
touch file.txt	Tạo file
cp a.txt b.txt	Sao chép file
cp -R a b	Sao chép thư mục
mv a.txt b.txt	Đổi tên hoặc di chuyển file
rm file.txt	Xóa file
rm -rf folder	Xóa thư mục và nội dung
open .	Mở thư mục hiện tại bằng Finder
open file.txt	Mở file bằng ứng dụng mặc định
Ví dụ:
cd ~/workspace
mkdir -p ai_hermes
cd ai_hermes
pwd
Kết quả giả định:
/Users/bao/workspace/ai_hermes
2. Lệnh đọc và chỉnh sửa file
Lệnh	Chức năng
cat file.txt	In toàn bộ nội dung
less file.txt	Đọc file dài
head file.txt	Xem 10 dòng đầu
head -n 20 file.txt	Xem 20 dòng đầu
tail file.txt	Xem 10 dòng cuối
tail -f app.log	Theo dõi log realtime
nano file.txt	Chỉnh sửa file
vim file.txt	Mở Vim
wc -l file.txt	Đếm số dòng
"grep ""text"" file.txt"	Tìm chuỗi trong file
"grep -rn ""text"" ."	Tìm chuỗi trong thư mục
sed -n '1,50p' file.txt	In dòng 1–50
Ví dụ:
tail -f logs/app.log
Kết quả giả định:
2026-12-13 19:30:01 INFO Server started
2026-12-13 19:30:02 INFO Connected to database
2026-12-13 19:30:05 ERROR Connection timeout
Nhấn Ctrl + C để dừng.
3. Tìm kiếm file và thống kê dự án
Lệnh	Chức năng
"find . -name ""*.py"""	Tìm file Python
"find . -name ""*.json"""	Tìm file JSON
find . -type d	Tìm thư mục
# du 
## -sh . (Tổng dung lượng thư mục)
## -sh * (Dung lượng từng mục)
**Ex**
```bash
du -sh *	
```
# df 
## -h (Dung lượng ổ đĩa)
file filename	Xác định loại file
# tree (Hiển thị cấu trúc thư mục)
## Installation
**Syn**
```bash
brew install tree
```
## -L ... (Hiển thị tối đa n cấp)
## -P 
**Ex: chỉ thống kế các file .py**
```bash
tree -P "*.py" -I ".venv|__pycache__" # Chỉ hiển thị file Python và thư mục chứa chúng.
```
Cách 2 – Chỉ liệt kê file .py:
find . -type f -name "*.py" \
  -not -path "*/.venv/*" \
  -not -path "*/__pycache__/*"
Cách 3 – Thống kê số lượng file .py:
find . -type f -name "*.py" \
  -not -path "*/.venv/*" \
  -not -path "*/__pycache__/*" | wc -l
Nếu muốn xem cấu trúc project Python của bạn, tôi khuyên dùng:
tree -P "*.py" -I ".venv|__pycache__"
Lưu ý: tree có thể cần cài bằng brew install tree.
cloc .	Thống kê số dòng code
tokei .	Thống kê code theo ngôn ngữ
Cài đặt công cụ:
brew install cloc tokei tree
Ví dụ thống kê dự án:
cloc . --exclude-dir=.git,node_modules,venv,.venv,dist,build
Kết quả giả định:
Language       files    blank   comment    code
------------------------------------------------
Python            35      450       120     3200
JavaScript        20      200        80     1800
TypeScript        15      180        50     1500
JSON              10       40         0      400
------------------------------------------------
SUM:              80      870       250     6900
4. Lệnh quản lý tiến trình và hệ thống
Lệnh	Chức năng
top	Xem tiến trình realtime
ps aux	Liệt kê tiến trình
ps aux \| grep python	Tìm tiến trình Python
kill PID	Dừng tiến trình
kill -9 PID	Buộc dừng tiến trình
uptime	Thời gian hệ thống hoạt động
whoami	Xem user hiện tại
hostname	Xem tên máy
uname -a	Thông tin hệ điều hành
sw_vers	Phiên bản macOS
sysctl -n hw.ncpu	Số CPU logic
sysctl -n hw.memsize	RAM tính bằng byte
history	Lịch sử lệnh
clear	Xóa màn hình Terminal
Ví dụ tìm tiến trình chiếm cổng 20128:
lsof -nP -iTCP:20128 -sTCP:LISTEN
Kết quả giả định:
COMMAND   PID USER   FD   TYPE DEVICE SIZE/OFF NODE NAME
node     1234 bao    20u  IPv4 ...    0t0      TCP *:20128 (LISTEN)
Dừng tiến trình:
kill 1234
5. Lệnh quản lý mạng và kết nối
Lệnh	Chức năng
ifconfig	Xem cấu hình mạng
ipconfig getifaddr en0	Xem IP Wi-Fi
ping google.com	Kiểm tra kết nối
curl URL	Gửi HTTP request
curl -I URL	Xem HTTP headers
wget URL	Tải file (nếu đã cài)
netstat -an	Xem kết nối mạng
lsof -i :PORT	Xem tiến trình sử dụng port
nslookup domain.com	Tra cứu DNS
ssh user@host	Kết nối SSH
scp file user@host:/path	Sao chép file qua SSH
Ví dụ kiểm tra API local:
curl http://localhost:20128/v1/models
Kết quả giả định:
{
  "data": [
    {
      "id": "claude-sonnet-5-5",
      "object": "model"
    }
  ]
}
6. Lệnh Git
Đây là nhóm rất quan trọng khi làm việc với các repository như Hermes Agent, ZCA-JS và code riêng.
Lệnh	Chức năng
git init	Khởi tạo repository
git clone URL	Clone repository
git status	Xem trạng thái
git add .	Đưa tất cả thay đổi vào staging
git add file.py	Add một file
"git commit -m ""message"""	Tạo commit
git log	Xem lịch sử commit
git log --oneline	Lịch sử dạng ngắn
git branch	Liệt kê branch
git branch name	Tạo branch
git switch name	Chuyển branch
git switch -c name	Tạo và chuyển branch
git merge name	Merge branch
git pull	Pull code mới
git push	Push code
git remote -v	Xem remote
git diff	Xem thay đổi
git stash	Tạm cất thay đổi
git stash pop	Khôi phục thay đổi
Ví dụ quy trình commit:
git status
git add .
git commit -m "Update Hermes integration"
git push origin main
Kết quả giả định:
[main a1b2c3d] Update Hermes integration
 5 files changed, 120 insertions(+), 30 deletions(-)
Lưu ý: git add . chỉ đưa thay đổi vào staging, chưa upload lên server. git push mới đẩy commit lên remote.
7. Lệnh SSH và quản lý key
Lệnh	Chức năng
ssh-keygen -t ed25519	Tạo SSH key
ls -la ~/.ssh	Xem SSH folder
cat ~/.ssh/id_ed25519.pub	Xem public key
pbcopy < ~/.ssh/id_ed25519.pub	Copy public key vào clipboard
ssh user@IP	SSH vào máy chủ
ssh -T git@github.com	Kiểm tra Git SSH
ssh-add ~/.ssh/id_ed25519	Thêm key vào agent
ssh-add -l	Liệt kê key đã nạp
scp file user@IP:/path	Copy file qua SSH
Ví dụ:
ssh -T git@192.168.110.138
Kết quả giả định:
Welcome to GitLab, bao!
8. Lệnh Homebrew
Homebrew là trình quản lý package phổ biến trên macOS.
Lệnh	Chức năng
brew --version	Xem phiên bản
brew update	Cập nhật danh sách package
brew upgrade	Nâng cấp package
brew install package	Cài package
brew uninstall package	Gỡ package
brew list	Liệt kê package
brew info package	Thông tin package
brew services list	Xem dịch vụ
brew services start name	Khởi động service
brew services stop name	Dừng service
brew cleanup	Dọn package cũ
Ví dụ:
brew install node python git cloc
9. Lệnh Python và môi trường ảo
Lệnh	Chức năng
python3 --version	Xem phiên bản
python3 script.py	Chạy Python
pip3 list	Danh sách thư viện
pip3 install package	Cài thư viện
python3 -m venv venv	Tạo virtual environment
source venv/bin/activate	Kích hoạt môi trường
deactivate	Thoát môi trường
pip freeze	Xuất danh sách package
pip freeze > requirements.txt	Lưu dependencies
pip install -r requirements.txt	Cài dependencies
Ví dụ:
cd ai_hermes
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python3 main.py
10. Lệnh Node.js và npm
Lệnh	Chức năng
node -v	Xem Node version
npm -v	Xem npm version
npm init -y	Tạo package.json
npm install	Cài dependencies
npm install package	Cài package
npm uninstall package	Gỡ package
npm run dev	Chạy dev script
npm run build	Build dự án
npm run start	Chạy ứng dụng
npm list	Xem dependencies
npm outdated	Kiểm tra package lỗi thời
npx command	Chạy package không cần cài global
Ví dụ:
cd zca-js
npm install
npm run build
11. Lệnh Docker
Lệnh	Chức năng
docker --version	Xem phiên bản
docker ps	Container đang chạy
docker ps -a	Tất cả container
docker images	Liệt kê image
docker build -t app .	Build image
docker run -d -p 8080:8080 app	Chạy container
docker stop ID	Dừng container
docker start ID	Khởi động container
docker rm ID	Xóa container
docker logs ID	Xem log
docker exec -it ID bash	Vào container
docker compose up -d	Khởi chạy compose
docker compose down	Tắt compose
Ví dụ:
docker compose up -d
docker compose ps
docker compose logs -f
12. Lệnh quản lý biến môi trường và PATH
Lệnh	Chức năng
echo $PATH	Xem PATH
echo $HOME	Xem Home directory
env	Xem biến môi trường
export KEY=value	Khai báo biến tạm thời
unset KEY	Xóa biến
source ~/.zshrc	Nạp lại cấu hình zsh
nano ~/.zshrc	Chỉnh sửa cấu hình
which python3	Tìm đường dẫn executable
command -v opencode	Kiểm tra lệnh có trong PATH
type opencode	Kiểm tra cách shell phân giải lệnh
Ví dụ:
echo 'export PATH="$HOME/.opencode/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
command -v opencode
Kết quả:
/Users/bao/.opencode/bin/opencode
13. Các phím tắt Terminal cần nhớ
Phím tắt	Tác dụng
Ctrl + C	Dừng tiến trình
Ctrl + D	Đóng shell / kết thúc input
Ctrl + L	Xóa màn hình
Ctrl + A	Về đầu dòng
Ctrl + E	Về cuối dòng
Ctrl + U	Xóa từ vị trí hiện tại về đầu dòng
Ctrl + K	Xóa từ vị trí hiện tại đến cuối dòng
Ctrl + R	Tìm lệnh trong history
Tab	Tự động hoàn thành
↑ / ↓	Di chuyển lịch sử lệnh
Option + Click	Đặt con trỏ tại vị trí click (tùy Terminal)
14. Bảng tra cứu nhanh – 20 lệnh nên thuộc
Lệnh	Nhớ nhanh
pwd	Tôi đang ở đâu?
ls -la	Có những file gì?
cd	Đi đến đâu?
mkdir -p	Tạo thư mục
rm -rf	Xóa thư mục
cp -R	Copy thư mục
mv	Di chuyển/đổi tên
cat	Đọc file
grep -rn	Tìm nội dung
find	Tìm file
tree	Xem cấu trúc
du -sh	Xem dung lượng
cloc .	Đếm dòng code
ps aux	Xem tiến trình
lsof -i :PORT	Ai đang chiếm port?
curl	Gọi API
ssh	Kết nối máy chủ
git status	Kiểm tra Git
brew install	Cài công cụ
source	Nạp cấu hình
15. Một số điểm khác biệt giữa macOS và Ubuntu
Vì bạn sử dụng cả Mac và Ubuntu server, có một số lệnh cần phân biệt:
Chức năng	macOS	Ubuntu
Cài package	brew install	apt install
Xem IP	ifconfig / ipconfig	ip addr
Clipboard copy	pbcopy	xclip
Clipboard paste	pbpaste	xclip -o
Mở thư mục	open .	xdg-open .
Thông tin OS	sw_vers	lsb_release -a
Package manager	Homebrew	APT
Shell mặc định thường gặp	zsh	bash
Lưu ý quan trọng: macOS sử dụng BSD utilities, Ubuntu sử dụng GNU utilities. Một số tham số của sed, date, stat và grep có thể khác nhau.
Gợi ý tổ chức tài liệu
Mình khuyên bạn lưu bộ lệnh này thành một tài liệu CLI Cheat Sheet để sử dụng lâu dài. Đặc biệt khi làm dự án có nhiều thành phần như:
- Hermes Agent: Python, môi trường ảo, process, log.
- ZCA-JS: Node.js, npm, package.
- Code riêng: Git, SSH, quản lý branch.
- Local LLM / 9Router: port, curl, process, API.
- Ubuntu server: SSH, Docker, systemd, log.
Một nguyên tắc đáng nhớ: Terminal không chỉ là nơi chạy lệnh, mà là công cụ để kiểm tra, quan sát, điều khiển và chẩn đoán toàn bộ hệ thống.

sudo powermetrics --samplers gpu_power -i 1000
((.venv) ) bao@Dos-Mac-Studio thang_agent % sudo du -sh /Users/*
Password:
900K    /Users/bang
 24G    /Users/bao
626G    /Users/do
904K    /Users/do1
105G    /Users/hiep
 12G    /Users/phong
  0B    /Users/Shared
904K    /Users/tien
((.venv) ) bao@Dos-Mac-Studio thang_agent % 