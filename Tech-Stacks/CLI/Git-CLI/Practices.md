- [Tạo một repository trên gitHub (dùng khi đã có code rồi và muốn tạo repo trên github)](#tạo-một-repository-trên-github-dùng-khi-đã-có-code-rồi-và-muốn-tạo-repo-trên-github)
- [quay lại commit cũ khi đã thêm sửa xóa repo](#quay-lại-commit-cũ-khi-đã-thêm-sửa-xóa-repo)
- [mô phỏng lại quá trình làm team với git](#mô-phỏng-lại-quá-trình-làm-team-với-git)
- [Cách khắc phục khi lỡ commit key bị lỗi push nhưng khi fix xong thì lại không push lên được nữa](#cách-khắc-phục-khi-lỡ-commit-key-bị-lỗi-push-nhưng-khi-fix-xong-thì-lại-không-push-lên-được-nữa)
---
# Tạo một repository trên gitHub (dùng khi đã có code rồi và muốn tạo repo trên github)
**Step: Các bước hướng dẫn**
```bash
1. echo "# tri_tue_nhan_tao" >> README.md
2. git init
3. git add README.md
4. git commit -m "first commit"
5. git branch -M main
6. git remote add origin https://github.com/thang170725/tri_tue_nhan_tao.git # git remote set-url origin .... nếu add origin bị lỗi
7. git push -u origin main

Lưu ý: Cần sử dụng git config trước để tạo tên đăng nhập
```
# quay lại commit cũ khi đã thêm sửa xóa repo
**Bước 1: Tạo repo**
```bash
1. mkdir git-practice # tạo thư mục test
2. cd git-practice # đi vào thư mục
3. git init # tạo git repo
4. Tạo 3 file:
    - a.txt có nội dung "Hello A"
    - b.txt có nội dung "Hello B"
    - c.txt có nội dung "Hello C"
5. Commit đầu tiên:
    - git add .
    - git commit -m "Initial commit"
```
**Bước 2: Tạo commit thứ hai**
```bash
1. Sửa a.txt: Hello A -> Version 2
2. Xóa b.txt
3. Thêm d.txt có nội dung là "Hello D"
4. Commit:
    - git add .
    - git commit -m "Second commit"

Lúc này:
    Commit 2
    ├── a.txt (đã sửa)
    ├── c.txt
    └── d.txt (mới)

    Commit 1
    ├── a.txt
    ├── b.txt
    └── c.txt
```
**Bước 3: Tạo commit thứ ba**
```bash
1. Sửa c.txt: Hello C -> Version 3
2. Thêm e.txt
3. Commit:
    - git add .
    - git commit -m "Third commit"
```
**Bây giờ bạn có thể thực hành**
**1. Xem lịch sử**
```bash
git log --oneline
# a1b2c3 Third commit
# d4e5f6 Second commit
# g7h8i9 Initial commit
```
**2. Quay về commit cũ (không phá lịch sử)**
```bash
git checkout g7h8i9 hoặc git switch --detach g7h8i9
    Bạn sẽ thấy:
        a.txt
        b.txt
        c.txt

    Không còn
        d.txt
        e.txt

Đây chỉ là xem lại lịch sử.

Quay về mới nhất: git switch main
```
**3. Reset**
```bash
git reset --soft HEAD~1 # Kết quả: Commit thứ 3 biến mất Các thay đổi vẫn nằm trong Staging Area

git reset HEAD~1 # Kết quả Commit biến mất File vẫn còn. Chưa được git add

git reset --hard HEAD~1 # Kết quả Commit biến mất. File quay lại trạng thái commit trước. Mọi thay đổi chưa commit cũng mất
```
**4. Restore một file**
```bash
Ví dụ:
    sửa: a.txt
        rồi: git restore a.txt
-> File trở về đúng nội dung của commit gần nhất.
```
**5. Khôi phục file đã xóa**
```bash
rm b.txt
    Git báo: deleted: b.txt

Khôi phục: git restore b.txt
```
**6. Khôi phục file đã commit trước đó**
```bash
git restore --source=g7h8i9 b.txt
```
# mô phỏng lại quá trình làm team với git
```bash
Ví dụ mô phỏng một team 3 người:
                main
                 │
      ┌──────────┴──────────┐
      │                     │
  feature/login        feature/payment
      │                     │
   commit A               commit C
      │                     │
      └────── merge ────────┘
                 │
              conflict
                 │
              resolve

Ta sẽ cố tình tạo:
    - Branch
    - Nhiều developer cùng sửa một file
    - Merge bình thường
    - Merge conflict
    - Resolve conflict
    - Commit nhầm
    - git restore
    - git reset
    - git revert
    - Push/pull mô phỏng remote
    - Tạo tình huống non-fast-forward
    - Rebase để hiểu tại sao team hay dùng nó

Quan trọng: làm trên một project test riêng, đừng làm trên project thật.
```
**1. Tạo project mô phỏng**
```bash
1. cd D:\workspace
2. mkdir git_team_simulation
3. cd git_team_simulation
4. git init
5. Kiểm tra:
    - git status
    - git branch
6. Tạo file:
    - echo "# Git Team Simulation" > README.md
    - echo "print('Hello')" > app.py
7. Commit:
    - git add .
    - git commit -m "Initial project"
8. Kiểm tra:
    - git log --oneline --graph --all
    - git branch # Nếu là master: git branch -M main
```
**2. Mô phỏng Developer A**
```bash
Giả sử Developer A nhận task: Làm chức năng login.

1. Tạo branch: git switch -c feature/login
2. Kiểm tra: git branch 
# Bạn sẽ thấy:
# * feature/login
#   main
3. Sửa app.py thành:
def login():
    print("Login by Developer A")
4. Commit:
    - git add app.py
    - git commit -m "Add login feature"
# Lúc này lịch sử:
# main
#  │
#  ● Initial project
#  │
#  ● Add login feature
#        ↑
#  feature/login

# main vẫn ở commit cũ.
```
**3. Developer B làm việc song song**
```bash
1. Quay về main: git switch main
2. Tạo branch của Developer B: git switch -c feature/payment
3. Sửa app.py:
def payment():
    print("Payment by Developer B")
4. Commit:
    - git add app.py
    - git commit -m "Add payment feature"
# Bây giờ Git graph:
#                     ● Add login
#                    /
# ● Initial project
#                    \
#                     ● Add payment
-> Đây chính là tình huống hai developer tách ra từ cùng một commit.
```
**4. Merge Developer A**
```bash
1. Quay về main: git switch main
2. Merge: git merge feature/login
# Nếu thành công:
# main
#  │
#  ● Add login
3. Kiểm tra: git log --oneline --graph --all
```
**5. Bây giờ chơi trò nguy hiểm 😈**
```bash
1. git switch main
2. git merge feature/payment
# Bạn rất có thể sẽ gặp conflict.
# Git có thể báo:
# CONFLICT (content): Merge conflict in app.py
# Automatic merge failed; fix conflicts and then commit the result.
```
**6. Mở app.py**
```bash
<<<<<<< HEAD
def login():
    print("Login by Developer A")
=======
def payment():
    print("Payment by Developer B")
>>>>>>> feature/payment

print("Hello")
```
```bash
<<<<<<< HEAD
        ↓
Code hiện tại của main

=======

        ↓
Code từ feature/payment

>>>>>>> feature/payment
```
**7. Sửa thành**
```bash
def login():
    print("Login by Developer A")


def payment():
    print("Payment by Developer B")


print("Hello")

# Xóa toàn bộ:
# <<<<<<<
# =======
>>>>>>>
```
```bash
1. git status # Git sẽ nói rằng có file conflict đã được giải quyết nhưng cần stage.
2. git add app.py
3. git commit # Git có thể tự tạo merge commit message.
```
**8. Nhìn lại lịch sử**
```bash
git log --oneline --graph --all
# *   Merge payment feature
# |\
# | * Add payment feature
# * | Add login feature
# |/
# * Initial project
```
**9. Tiếp tục mô phỏng Developer C**
```bash
1. git switch main
2. git switch -c feature/profile
3. Sửa:
    def profile():
        print("Profile")
4. git add .
5. git commit -m "Add profile"
```
# Cách khắc phục khi lỡ commit key bị lỗi push nhưng khi fix xong thì lại không push lên được nữa
```bash
Điểm quan trọng là: Git lưu lịch sử commit. Việc bạn sửa file rồi commit lần 2 không xóa secret khỏi commit lần 1.

Ví dụ:
    Commit A: code + API_KEY=abc123    ← secret vẫn nằm ở đây
           ↓
    Commit B: xóa API_KEY              ← hiện tại đã sạch
           ↓
    git push
-> GitHub vẫn thấy abc123 trong Commit A, nên GitHub Secret Scanning/Push Protection có thể chặn push.
```
**Nếu commit chứa secret chưa từng push lên GitHub**
```bash
A -- B -- C (chứa key)
```
```bash
1. git reset --soft HEAD~1
2. git status # File vẫn còn các thay đổi nhưng commit cuối đã bị bỏ.
3. nano config.py
4. git add .
5. git commit -m "initial commit"
6. git push
```
**Nếu secret nằm sâu nhiều commit**
```bash
A -> B -> C (chứa API key) -> D -> E (hiện tại)
```
```bash
git rebase -i HEAD~5
# Git sẽ mở danh sách:
# pick abc111 commit A
# pick abc222 commit B
# pick abc333 commit C
# pick abc444 commit D
# pick abc555 commit E

edit abc333 commit C # Sau đó Git dừng tại commit đó để bạn sửa lại.
```