tại sao mac lại gộp hết chung vào, khi tôi xem cấu hình máy chỉ thấy nó hiện ra 512G nhưng không biết nó là của cpu, gpu, ram hay gì cả. tại sao lại vậy

Bạn đang gặp một đặc điểm trong kiến trúc máy Mac đời mới, đặc biệt là các máy sử dụng chip Apple Silicon (M1, M2, M3, M4, M5). Apple gọi kiến trúc này là Unified Memory Architecture (UMA) – kiến trúc bộ nhớ thống nhất.

Điểm quan trọng là: Apple gộp RAM và bộ nhớ đồ họa (GPU Memory) thành một vùng bộ nhớ thống nhất, chứ không phải gộp CPU, GPU, RAM và SSD thành một thứ duy nhất.
1. Tại sao Mac chỉ hiển thị 512GB?
Có thể bạn đang nhìn thấy thông số dung lượng 512GB trên máy Mac. Cần phân biệt hai trường hợp:
- Nếu hiển thị 512GB Storage: Đây là dung lượng SSD để lưu trữ macOS, ứng dụng, file, dữ liệu.
- Nếu hiển thị 512GB Memory: Đây là dung lượng Unified Memory, dùng chung cho CPU, GPU và các bộ xử lý khác.
Ví dụ kiến trúc của một máy Mac Apple Silicon:
tinhte.vn
2. Apple khác Intel và PC truyền thống như thế nào?
PC truyền thống
Thông thường có các vùng bộ nhớ riêng:
CPU

Sử dụng RAM hệ thống
RAM – 32GB
GPU – VRAM 8GB
GPU có bộ nhớ đồ họa riêng (đối với card đồ họa rời).
Ví dụ:
- CPU sử dụng RAM 32GB.
- GPU có VRAM 8GB.
- Tổng dung lượng bộ nhớ vật lý là 40GB, nhưng mỗi bộ xử lý có vùng nhớ riêng.
Mac Apple Silicon
Apple Silicon SoC

CPU + GPU + Neural Engine + Media Engine
Unified Memory – 512GB (ví dụ)

Một vùng bộ nhớ vật lý dùng chung
CPU
GPU
Neural Engine
Các bộ xử lý có thể truy cập cùng vùng bộ nhớ, không cần sao chép dữ liệu qua lại giữa RAM và VRAM như kiến trúc truyền thống.
Lưu ý: 512GB ở đây chỉ là ví dụ minh họa, không phải cấu hình Mac phổ biến.
3. Vậy cách gộp này có lợi ích gì?
Có 4 lợi ích lớn:
1. GPU có thể sử dụng nhiều bộ nhớ hơn: Không bị giới hạn bởi một vùng VRAM cố định như GPU rời truyền thống.
2. Giảm sao chép dữ liệu: CPU và GPU có thể truy cập cùng dữ liệu trong bộ nhớ.
3. Tiết kiệm điện: Thiết kế SoC tích hợp giúp giảm chi phí truyền dữ liệu.
4. Rất tốt cho AI và LLM: Có thể nạp những mô hình AI lớn vào bộ nhớ thống nhất, miễn là còn đủ dung lượng cho model, hệ điều hành và các tác vụ khác.
Ví dụ, khi chạy một LLM local:
- Model chiếm 30GB.
- Context và KV Cache chiếm 10GB.
- Hệ điều hành và ứng dụng chiếm 15GB.
- GPU và CPU cùng sử dụng vùng Unified Memory.
Đây là một lý do khiến Mac Studio được nhiều người dùng để chạy LLM local.
4. Nhưng có một nhược điểm rất quan trọng
Unified Memory không có nghĩa là CPU và GPU mỗi bên được cấp toàn bộ dung lượng độc lập.

Ví dụ Mac có 64GB Unified Memory:
Thành phần	Bộ nhớ sử dụng
macOS và ứng dụng	12GB
CPU workloads	8GB
GPU workloads	35GB
Neural Engine và hệ thống khác	2GB
Còn trống	7GB
Đây chỉ là ví dụ phân bổ, không phải giới hạn cứng hay cách macOS luôn phân chia bộ nhớ.
5. Tôi muốn xác định chính xác thông số Mac của bạn
Bạn cho tôi biết một thông tin:

Bạn đang dùng Mac Studio hay MacBook Pro, và chip gì (M2 Max, M2 Ultra, M3 Max, M4 Max, M4 Ultra...)?

Hoặc chạy lệnh này trong Terminal:
system_profiler SPHardwareDataType SPDisplaysDataType SPMemoryDataType SPStorageDataType
Tôi có thể giúp bạn phân tích rõ:
- CPU có bao nhiêu nhân hiệu năng và nhân tiết kiệm điện.
- GPU có bao nhiêu nhân.
- Unified Memory thực tế là bao nhiêu.
- SSD có dung lượng bao nhiêu.
- Khi chạy AI local bằng OpenCode hoặc các LLM, bạn thực sự có bao nhiêu bộ nhớ để sử dụng.
Đặc biệt, tôi sẽ giải thích tại sao một chiếc Mac có 64GB Unified Memory đôi khi chạy được model AI lớn hơn PC có 64GB RAM và GPU 16GB VRAM.

vậy thì làm như thế có tốt hơn windows, linux không vì gpu, cpu phần cứng tính toán khác nhau mà

Câu hỏi này rất hay. Thực tế, đây là một trong những khác biệt quan trọng nhất giữa kiến trúc Apple Silicon và máy tính Windows/Linux truyền thống.

Câu trả lời là: Không hẳn Apple tốt hơn Windows/Linux. Apple có kiến trúc bộ nhớ thông minh hơn trong một số tình huống, nhưng Windows/Linux với CPU và GPU riêng biệt lại có lợi thế lớn trong những tình huống khác.

Để hiểu tại sao, chúng ta cần tách hai vấn đề: khả năng tính toán và khả năng truy cập bộ nhớ.
1. CPU và GPU vốn được thiết kế để làm những công việc khác nhau










CPU
- Xử lý logic.
- Điều khiển chương trình.
- Xử lý tuần tự.
- Phản hồi nhanh với nhiều loại tác vụ.











GPU
- Tính toán song song.
- Xử lý ma trận.
- Render đồ họa.
- AI và Deep Learning.


Vì vậy, CPU và GPU dù có thể dùng chung bộ nhớ nhưng không thể thay thế chức năng tính toán của nhau.

Ví dụ:
- CPU có thể điều khiển và chuẩn bị dữ liệu cho AI.
- GPU thực hiện hàng nghìn phép tính ma trận song song.
- RAM/VRAM chỉ là nơi chứa dữ liệu để các bộ xử lý truy cập.
Bộ nhớ lớn không đồng nghĩa với năng lực tính toán lớn.
2. Apple và Windows/Linux khác nhau như thế nào?
Apple Silicon – Unified Memory








blog.kubesimplify.com


Ưu thế về tích hợp bộ nhớ
- CPU và GPU chia sẻ một vùng bộ nhớ.
- Hạn chế sao chép dữ liệu giữa RAM và VRAM.
- Tiêu thụ điện năng hiệu quả.
- GPU có thể truy cập vùng nhớ lớn hơn mức VRAM thường thấy ở GPU phổ thông.

Windows/Linux – CPU + GPU rời








local-llm.net


Ưu thế về khả năng mở rộng và hiệu năng GPU
- CPU có RAM riêng.
- GPU có VRAM riêng.
- Có thể nâng cấp GPU, RAM độc lập.
- GPU rời có thể sở hữu năng lực tính toán rất cao.

Lưu ý: Windows/Linux cũng có máy dùng GPU tích hợp và bộ nhớ chia sẻ. Không phải tất cả máy Windows/Linux đều dùng RAM và VRAM riêng.
3. So sánh trong các tác vụ thực tế
Tiêu chí	Apple Silicon	Windows/Linux + GPU rời
Tiết kiệm điện	Rất tốt	Tùy cấu hình
Bộ nhớ dùng chung	Có	Thường không
Nâng cấp GPU	Không	Có
GPU hiệu năng cao	Có giới hạn theo chip	Rất mạnh
Chạy LLM lớn	Lợi thế dung lượng nhớ	Phụ thuộc VRAM
CUDA	Không hỗ trợ native	Hỗ trợ NVIDIA
Hệ sinh thái AI	Metal, MLX	CUDA, ROCm, Vulkan

4. Đặc biệt quan trọng: Khi chạy LLM local
Đây là ví dụ giúp bạn thấy rõ sự khác biệt.

Giả sử bạn có hai máy:
Máy A – Mac Studio
128GB
Unified Memory

CPU và GPU cùng truy cập vùng nhớ 128GB.


Máy B – PC Windows/Linux
64GB
RAM
24GB
VRAM

GPU có vùng VRAM riêng 24GB, CPU có RAM 64GB.


Giả sử bạn muốn chạy một model AI có dung lượng khoảng 70GB sau khi lượng tử hóa:
- Mac: Có khả năng nạp model vào Unified Memory, nếu còn đủ bộ nhớ cho hệ điều hành, context và các tác vụ khác.
- PC: GPU 24GB không thể chứa toàn bộ model. Tuy nhiên, có thể chia model giữa VRAM và RAM (CPU offloading), đổi lại hiệu năng thường giảm đáng kể.
Nhưng nếu model chỉ cần 20GB và bạn có một GPU NVIDIA mạnh với 24GB VRAM thì PC có thể chạy nhanh hơn Mac rất nhiều.

Đây là sự khác biệt giữa hai mục tiêu:
- Apple: Ưu tiên dung lượng bộ nhớ lớn, hiệu quả năng lượng và khả năng tích hợp.
- NVIDIA/PC: Ưu tiên năng lực tính toán GPU, băng thông và khả năng mở rộng.
5. Một yếu tố cực kỳ quan trọng: Băng thông bộ nhớ
Không chỉ dung lượng bộ nhớ, tốc độ truyền dữ liệu cũng quan trọng.

Ví dụ:
Phần cứng	Băng thông bộ nhớ tham khảo
Mac Studio M2 Ultra	800 GB/s
Mac Studio M4 Max	546 GB/s
NVIDIA RTX 4090	1.008 GB/s
NVIDIA RTX 5090	1.792 GB/s

Các con số này là băng thông lý thuyết tối đa, không phải tốc độ thực tế của mọi ứng dụng. Băng thông của bộ nhớ thống nhất và VRAM cũng không hoàn toàn tương đương về cách sử dụng.

GPU NVIDIA cao cấp có lợi thế rất lớn về năng lực tính toán và băng thông, trong khi Apple có lợi thế về dung lượng Unified Memory trên một số cấu hình.

6. Vậy nên chọn kiến trúc nào để chạy AI?










Mac Studio

Phù hợp nếu bạn:
- Muốn chạy LLM có kích thước lớn.
- Muốn thử nghiệm nhiều model.
- Cần bộ nhớ lớn nhưng không muốn đầu tư GPU NVIDIA đắt tiền.
- Ưu tiên điện năng và độ yên tĩnh.
  
  
  
  
  
  
  
  
  
  
  
  PC Linux + NVIDIA
  
  Phù hợp nếu bạn:
- Muốn huấn luyện AI.
- Muốn inference tốc độ cao.
- Phát triển hệ thống Deep Learning chuyên sâu.
- Cần CUDA, TensorRT, PyTorch và hệ sinh thái NVIDIA.

Quan điểm của tôi: Nếu mục tiêu là nghiên cứu và phát triển AI, không nên đánh đồng dung lượng Unified Memory với sức mạnh GPU. Một máy Mac 128GB không mặc nhiên mạnh hơn một PC có GPU NVIDIA 24GB.

Tôi muốn hỏi bạn thêm một điều để đi sâu hơn vào kiến trúc phần cứng:

Bạn đang muốn xây dựng máy chủ AI local để chạy các LLM lớn (Claude-like, DeepSeek, Qwen, Llama), hay muốn huấn luyện và phát triển mô hình AI từ đầu?

Hai mục tiêu này sẽ dẫn đến lựa chọn phần cứng rất khác nhau

Dưới đây là bộ tổng hợp các lệnh CLI thường dùng trên macOS (Terminal – zsh), chia theo từng nhóm công việc, có cú pháp, ví dụ thực tế và kết quả giả định.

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
du -sh .	Tổng dung lượng thư mục
du -sh *	Dung lượng từng mục
df -h	Dung lượng ổ đĩa
file filename	Xác định loại file
tree	Hiển thị cấu trúc thư mục
tree -L 2	Hiển thị tối đa 2 cấp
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