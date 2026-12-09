- [Tmux Introduction (Terminal Multiplexer là một công cụ trên Linux/macOS cho phép bạn quản lý nhiều phiên làm việc trong cùng một cửa sổ terminal)](#tmux-introduction-terminal-multiplexer-là-một-công-cụ-trên-linuxmacos-cho-phép-bạn-quản-lý-nhiều-phiên-làm-việc-trong-cùng-một-cửa-sổ-terminal)
- [1. Tạo session](#1-tạo-session)
- [2. Chạy chương trình](#2-chạy-chương-trình)
- [3. Nhấn Ctrl+B rồi D để detach](#3-nhấn-ctrlb-rồi-d-để-detach)
---
# Tmux Introduction (Terminal Multiplexer là một công cụ trên Linux/macOS cho phép bạn quản lý nhiều phiên làm việc trong cùng một cửa sổ terminal)
```bash
tmux giúp bạn chạy nhiều terminal cùng lúc, giữ các tiến trình chạy nền và quay lại phiên làm việc ngay cả khi mất kết nối SSH.
```
**tmux dùng để làm gì?**
```bash
Có 4 chức năng chính:
- Chia màn hình (Pane): Chia một terminal thành nhiều vùng để chạy các lệnh khác nhau.
- Nhiều cửa sổ (Window): Tạo nhiều tab terminal trong cùng một session.
- Giữ phiên làm việc (Session): Ngắt kết nối SSH hoặc đóng terminal mà chương trình vẫn tiếp tục chạy.
- Quay lại phiên cũ: Kết nối lại và tiếp tục công việc đang làm.
```
2. Cấu trúc của tmux
linuxhandbook.com
tmux có 3 thành phần:
Thành phần	Ý nghĩa
Session	Một phiên làm việc
Window	Một cửa sổ bên trong session
Pane	Một vùng terminal được chia nhỏ trong window
Ví dụ:
Session: machine-learning
│
├── Window 1: Training
│   ├── Pane 1: python train.py
│   └── Pane 2: nvidia-smi
│
└── Window 2: Monitoring
    └── Pane 1: htop
3. Các lệnh tmux cơ bản
Tạo session mới:
tmux new -s mysession
Liệt kê các session:
tmux ls
Thoát session nhưng vẫn giữ chương trình chạy (detach):

Nhấn:
Ctrl + B, sau đó nhấn D
Quay lại session:
tmux attach -t mysession
Chia màn hình theo chiều ngang:
Ctrl + B, sau đó nhấn "
Chia màn hình theo chiều dọc:
Ctrl + B, sau đó nhấn %
Di chuyển giữa các pane:
Ctrl + B, sau đó nhấn phím mũi tên
Tạo window mới:
Ctrl + B, sau đó nhấn C
Chuyển window:
Ctrl + B, sau đó nhấn N
4. Ví dụ thực tế: Chạy Machine Learning qua SSH
Giả sử bạn có một server Linux và muốn train mô hình trong 5 tiếng.

Nếu không dùng tmux:
- SSH vào server.
- Chạy python train.py.
- Mất kết nối SSH có thể khiến tiến trình bị ảnh hưởng.
Nếu dùng tmux:
# 1. Tạo session
tmux new -s training

# 2. Chạy chương trình
python train.py

# 3. Nhấn Ctrl+B rồi D để detach
Bạn có thể đóng SSH, đi làm việc khác.

Sau đó SSH lại server và chạy:
tmux attach -t training
Bạn sẽ quay lại terminal đang chạy chương trình training.
5. Cài đặt tmux
Ubuntu/Debian:
sudo apt update
sudo apt install tmux
Kiểm tra phiên bản:
tmux -V
Tóm lại: tmux giống như một trình quản lý nhiều terminal, đặc biệt hữu ích khi làm việc với Linux server, SSH, Python, Machine Learning, Deep Learning và các tác vụ chạy lâu.

Nếu bạn đang học Linux hoặc làm Machine Learning trên server, mình khuyên nên học tmux sớm vì nó rất hữu ích.

