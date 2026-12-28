# Ask
## Cách cài ssh key trên gitlab
**Cách nhận biết lỗi ssh key**
```bash
thang@DESKTOP-CJEBPKC:~/workspace/camera_ai_project$ git clone git@192.168.110.138:bao/camerahotel.git .
Cloning into '.'...
The authenticity of host '192.168.110.138 (192.168.110.138)' can't be established.
ED25519 key fingerprint is SHA256:z15q8Pih3CotM0HqrLcpRMCn/90BtbTomlIiKEm16Lo.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])? yes
Warning: Permanently added '192.168.110.138' (ED25519) to the list of known hosts.
git@192.168.110.138's password: 
Permission denied, please try again.
git@192.168.110.138's password: 
Permission denied, please try again.
git@192.168.110.138's password:
```
**Nguyên nhân phổ biến**
```bash
1. Bạn chưa tạo SSH key trên máy tính.
2. Bạn đã có SSH key nhưng chưa đăng ký public key lên Git server.
3. Tài khoản Git của bạn chưa được cấp quyền truy cập repository bao/camerahotel.git.
3. Kiểm tra và xử lý
```
**Các bước thực hiện**
*Bước 1: Kiểm tra đã có SSH key chưa*
```bash
ls -la ~/.ssh/
# Nếu thấy các file như:
# id_ed25519
# id_ed25519.pub
# thì bạn đã có SSH key.
```
*Bước 2: Nếu chưa có SSH key, tạo mới*
```bash
ssh-keygen -t ed25519 -C "thang@DESKTOP-CJEBPKC" # đổi tên máy nếu cần
# Nhấn Enter để chấp nhận vị trí mặc định. Có thể đặt passphrase hoặc để trống.
```
*Bước 3: Hiển thị public key*
```bash
cat ~/.ssh/id_ed25519.pub # Copy toàn bộ nội dung hiển thị trên terminal
# Ví dụ: ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... thang@DESKTOP-CJEBPKC
```
*Bước 4: Đăng ký SSH key lên Git server*
```bash
1. bấm vào avatar chọn edit profile
2. chọn access (menu bên trái) -> chọn SSH keys
3. chọn add new key -> paste public key đã copy ở bươc 3
4. chọn add key
```
*Bước 5: Kiểm tra kết nối*
```bash
ssh -T git@192.168.110.138
# Welcome to GitLab, @thang! -> kết quả như này là thành công
```
*Bước 6: Clone về và làm như bình thường*
[Học các lệnh github](../Platforms/GitHub/Readme.md)