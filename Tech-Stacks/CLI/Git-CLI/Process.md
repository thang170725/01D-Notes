- [git –-version (Hiển thị thông tin phiên bản của git)](#git--version-hiển-thị-thông-tin-phiên-bản-của-git)
- [Git –-help (hiển thị ra các câu lệnh hướng dẫn)](#git--help-hiển-thị-ra-các-câu-lệnh-hướng-dẫn)
- [git init (Tạo ra một kho lưu trữ repo)](#git-init-tạo-ra-một-kho-lưu-trữ-repo)
- [git config (đê định danh người dùng)](#git-config-đê-định-danh-người-dùng)
  - [–l | --list (Xem toàn bộ thông tin cấu hình hiện tại)](#l----list-xem-toàn-bộ-thông-tin-cấu-hình-hiện-tại)
  - [--global usser.name (Cấu hình tên của người dùng)](#--global-ussername-cấu-hình-tên-của-người-dùng)
  - [--global user.email (Cấu hình email của người dùng)](#--global-useremail-cấu-hình-email-của-người-dùng)
  - [--local user.name (Cấu hình tên của người dùng)](#--local-username-cấu-hình-tên-của-người-dùng)
  - [--local user.email (Cấu hình email của người dùng)](#--local-useremail-cấu-hình-email-của-người-dùng)
- [git clone (sao chép một repo về máy)](#git-clone-sao-chép-một-repo-về-máy)
- [git pull (Lấy dữ liệu \& hợp nhất)](#git-pull-lấy-dữ-liệu--hợp-nhất)
  - [--no-rebase (Bắt Git dùng fetch rồi merge)](#--no-rebase-bắt-git-dùng-fetch-rồi-merge)
  - [--rebase](#--rebase)
- [git config pull (đây là cách pull cũ)](#git-config-pull-đây-là-cách-pull-cũ)
- [git push](#git-push)
  - [-u | --set-upstream (push lên github đồng thời git nhớ url để lần sau pull push)](#-u----set-upstream-push-lên-github-đồng-thời-git-nhớ-url-để-lần-sau-pull-push)
  - [-f | --force (push đè nhánh)](#-f----force-push-đè-nhánh)
  - [--delete (xóa nhánh trên github)](#--delete-xóa-nhánh-trên-github)
  - [--force-with-lease](#--force-with-lease)
- [git reset (dùng để đưa HEAD branch staging area quay về commit cũ hoặc trạng thái khác)](#git-reset-dùng-để-đưa-head-branch-staging-area-quay-về-commit-cũ-hoặc-trạng-thái-khác)
  - [–soft](#soft)
  - [–hard (Di chuyển con trỏ head về vị trí commit reset và loại bỏ tất cả sử thay đổi của file)](#hard-di-chuyển-con-trỏ-head-về-vị-trí-commit-reset-và-loại-bỏ-tất-cả-sử-thay-đổi-của-file)
- [git remote (Dùng để kết nối môt repository git cục bộ (trên máy tính của bạn) với một repository từ xa (trên gitHub))](#git-remote-dùng-để-kết-nối-môt-repository-git-cục-bộ-trên-máy-tính-của-bạn-với-một-repository-từ-xa-trên-github)
  - [-v (Xem remote hiện tại là gì)](#-v-xem-remote-hiện-tại-là-gì)
  - [add](#add)
  - [set-url (Khi bạn muốn dùng remote origin nhưng trỏ tới repo mới)](#set-url-khi-bạn-muốn-dùng-remote-origin-nhưng-trỏ-tới-repo-mới)
- [git add (Đưa vào khu vực tổ chức staging area nói với git những thay đổi nào muốn lưu lại)](#git-add-đưa-vào-khu-vực-tổ-chức-staging-area-nói-với-git-những-thay-đổi-nào-muốn-lưu-lại)
  - [-A](#-a)
- [git commit (đưa vào kho lưu trữ repository)](#git-commit-đưa-vào-kho-lưu-trữ-repository)
- [Display (Nhóm cung cấp thông tin)](#display-nhóm-cung-cấp-thông-tin)
  - [git status (Dùng để xem trạng thái repo hiện tại)](#git-status-dùng-để-xem-trạng-thái-repo-hiện-tại)
  - [git log (Hiển thị lịch sử các commit)](#git-log-hiển-thị-lịch-sử-các-commit)
    - [--oneline (Rút gọn mỗi commit thành 1 dòng)](#--oneline-rút-gọn-mỗi-commit-thành-1-dòng)
    - [--graph (Vẽ cây branch/merge bằng ASCII)](#--graph-vẽ-cây-branchmerge-bằng-ascii)
    - [--all (xem mọi branch: local branches, remote-tracking branches)](#--all-xem-mọi-branch-local-branches-remote-tracking-branches)
  - [git diff (dùng để so sánh commit cuối cùng giữa nội dung cũ và mới)](#git-diff-dùng-để-so-sánh-commit-cuối-cùng-giữa-nội-dung-cũ-và-mới)
    - [git diff --check (dùng để kiểm tra các lỗi khoảng trắng trong những thay đổi Git)](#git-diff---check-dùng-để-kiểm-tra-các-lỗi-khoảng-trắng-trong-những-thay-đổi-git)
    - [git diff --staged	Hiển thị những thay đổi đã đưa vào staging](#git-diff---stagedhiển-thị-những-thay-đổi-đã-đưa-vào-staging)
- [Git revert (Quay lại commit trước đây)](#git-revert-quay-lại-commit-trước-đây)
- [Remove (nhóm xóa)](#remove-nhóm-xóa)
  - [git rm](#git-rm)
    - [git rm --cached (không cho git theo dõi một file)](#git-rm---cached-không-cho-git-theo-dõi-một-file)
---
# git –-version (Hiển thị thông tin phiên bản của git)
**Ex**
```bash
thang@PhatToNhuLai:~/workspace/lightgbm$ git --version
# git version 2.43.0
```
# Git –-help (hiển thị ra các câu lệnh hướng dẫn)
**Ex**
```bash
(.venv) thang@PhatToNhuLai:~/workspace/lightgbm$ git --help
# usage: git [-v | --version] [-h | --help] [-C <path>] [-c <name>=<value>]
#            [--exec-path[=<path>]] [--html-path] [--man-path] [--info-path]
#            [-p | --paginate | -P | --no-pager] [--no-replace-objects] [--bare]
#            [--git-dir=<path>] [--work-tree=<path>] [--namespace=<name>]
#            [--config-env=<name>=<envvar>] <command> [<args>]

# These are common Git commands used in various situations:

# start a working area (see also: git help tutorial)
#    clone     Clone a repository into a new directory
#    init      Create an empty Git repository or reinitialize an existing one

# work on the current change (see also: git help everyday)
#    add       Add file contents to the index
#    mv        Move or rename a file, a directory, or a symlink
#    restore   Restore working tree files
#    rm        Remove files from the working tree and from the index

# examine the history and state (see also: git help revisions)
#    bisect    Use binary search to find the commit that introduced a bug
#    diff      Show changes between commits, commit and working tree, etc
#    grep      Print lines matching a pattern
#    log       Show commit logs
#    show      Show various types of objects
#    status    Show the working tree status

# grow, mark and tweak your common history
#    branch    List, create, or delete branches
#    commit    Record changes to the repository
#    merge     Join two or more development histories together
#    rebase    Reapply commits on top of another base tip
#    reset     Reset current HEAD to the specified state
#    switch    Switch branches
#    tag       Create, list, delete or verify a tag object signed with GPG

# collaborate (see also: git help workflows)
#    fetch     Download objects and refs from another repository
#    pull      Fetch from and integrate with another repository or a local branch
#    push      Update remote refs along with associated objects

# 'git help -a' and 'git help -g' list available subcommands and some
# concept guides. See 'git help <command>' or 'git help <concept>'
# to read about a specific subcommand or concept.
# See 'git help git' for an overview of the system.
```
# git init (Tạo ra một kho lưu trữ repo)
```bash
- Dùng để:
    1. Tạo ra thư mục ẩn “.git” chứa tất cả các thông tin cần thiết để git theo dõi các thay đổi của dự án.
    2. Hiểu đơn giản là bất đầu nói với git theo dõi sự thay đổi của dự án.
```
**Ex1**
```bash
git init EX1 # Git sẽ tạo ra một thư mục EX1 mới và nó sẽ trở thành kho lưu trữ repo (là nơi để quản lý file)
```
**Ex2**
```bash
1. cd vào thư mục a
2. git init # Thư mục a sẽ trở thành kho lưu trữ repo
```
# git config (đê định danh người dùng)
```bash
Khi làm việc, git không biết bạn là ai -> bạn phải nói cho nó cho nó biết bạn là ai
```
## –l | --list (Xem toàn bộ thông tin cấu hình hiện tại)
**Ex: ví dụ về lệnh git config -l**
```bash
thang@PhatToNhuLai:~/workspace/lightgbm$ git config -l
# user.name=le duc thang
# user.email=leducthang@gmail.com
# credential.helper=store
# core.repositoryformatversion=0
# core.filemode=true
# core.bare=false
# core.logallrefupdates=true
# remote.origin.url=https://github.com/thang170725/lightgbm.git
# remote.origin.fetch=+refs/heads/*:refs/remotes/origin/*
# branch.main.remote=origin
# branch.main.merge=refs/heads/main
# branch.main.vscode-merge-base=origin/main
# branch.thang.vscode-merge-base=origin/main
```
**Ex2: Xem thông tin cấu hình của global**
```bash
git config –l --global
```
**Ex3**
```bash
git config –l --local (Xem thông tin cấu hình của local)
```
**Ex3: Sử dụng --list**
```bash
git config --list                              
```
## --global usser.name (Cấu hình tên của người dùng)
**Ex**
```bash
git config –-global user.name “Le Duc Thang“
```
## --global user.email (Cấu hình email của người dùng)
**Ex**
```bash
git config –-global user.email “Le Duc Thang“
```
## --local user.name (Cấu hình tên của người dùng)
**Ex**
```bash
git config --local user.name “Le Duc Thang“
```
## --local user.email (Cấu hình email của người dùng)
**Ex**
```bash
git config --local user.email “Le Duc Thang“
```
# git clone (sao chép một repo về máy)
**Sao chép những cái gì?**
```bash
Lệnh này giúp bạn sao chép:
  - toàn bộ mã nguồn
  - lịch sử thay đổi
  - nhánh
  - commit
  - tất cả các file trong dự án về máy tính để làm việc trực tiếp.
```
**Ex1: Sao chép mã nguồn từ gitHub vào thư mục dev1**
```bash
git clone https://github.com/thang1707/lesson1.git dev1
```
**Ex2: Sao chép mã nguồn từ gitHub về thư mục hiện tại**
```bash
git clone https://github.com/thang1707/lesson1.git .
```
**Ex3: clone nhánh cụ thể về máy tính**
```bash
git clone --branch khue --single-branch https://github.com/thang170725/elgamal.git
```
# git pull (Lấy dữ liệu & hợp nhất)
```bash
Lệnh này là sự kết hợp của 2 lệnh:
  - git fetch (lấy các thay đổi từ kho lưu trữ từ xa)
  - git merge (hợp nhất các thay đổi vào nhánh hiện tại)
```
**Ex: pull từ nhánh main**
```bash
git pull origin main
```
## --no-rebase (Bắt Git dùng fetch rồi merge)
**Ex**
```bash
git pull --no-rebase origin feature/profile 
```
## --rebase
# git config pull (đây là cách pull cũ)
**Syn**
```bash
git config pull.rebase false # tương đương với git pull --no-rebase
git config pull.rebase true # git pull --rebase
git config pull.ff only # git pull --ff-only
```
# git push
## -u | --set-upstream (push lên github đồng thời git nhớ url để lần sau pull push)
**Ex**
```bash
git push -u origin feature/login

- origin    : Là remote repo (thường là GitHub).
    + origin chỉ là nickname, có thể đổi tên khác được.
- feature/login : Branch local bạn muốn push lên remote.
- -u    : -u = --set-upstream
    + Nó thiết lập branch local theo dõi branch remote tương ứng:
    + feature/login  ---> origin/feature/login
    + Sau đó Git nhớ:
        - pull từ đâu
        - push tới đâu
        - lần sau chỉ cần chạy git push hoặc git pull

# Lần đầu: git push -u origin feature/login
# Các lần sau chỉ cần: git push hoặc git pull
# không cần ghi lại origin + branch.
```
**Nếu không có -u**
```bash
git push origin feature/login

# vẫn push được. Nhưng lần sau: git push có thể Git báo: no upstream branch vì chưa liên kết tracking branch.
```
**Có bỏ origin được không?**
```bash
Lần đầu thường không nên bỏ.

git push -u origin feature/login # rõ ràng nhất.

# Sau khi set upstream rồi:
# Có thể: git push không cần origin.
# Tư duy Lần đầu: git push -u origin feature/login = "Đẩy branch này lên GitHub và nhớ đây là branch remote của tôi."
# Sau đó: git pushgit pull là đủ.
```
## -f | --force (push đè nhánh)
**Ex**
```bash
git push -f origin main # force push đè GitHub
```
## --delete (xóa nhánh trên github)
```bash
git push origin --delete feature/login # xóa branch trên gitHub
```
## --force-with-lease
# git reset (dùng để đưa HEAD branch staging area quay về commit cũ hoặc trạng thái khác)
## –soft 
## –hard (Di chuyển con trỏ head về vị trí commit reset và loại bỏ tất cả sử thay đổi của file)
**Ex**
```bash
A --- B --- C   (main) # Hiện tại đang ở commit C.
```
```bash
git reset --hard B # A --- B   (main) Commit C coi như bị bỏ khỏi branch hiện tại.
```
**Ex2**
```bash
Bạn code:
git add .git commit -m "bug code"
Sau đó phát hiện commit này phá project.
Bạn muốn quay về commit trước:
git reset --hard HEAD~1
Ý nghĩa:
HEAD = commit hiện tại
HEAD~1 = commit trước đó
Kết quả:
commit lỗi biến mất
code trong folder cũng quay lại như trước
```
**Ex3**
```bash
Bạn đang ở nhánh:
main  -> code mớithang -> code cũ
Bạn chạy:
git checkout thang
git reset --hard main
Nghĩa là: "hãy làm cho nhánh thang giống y hệt commit hiện tại của main"
Sau đó: 
main  -> A B C
thang -> A B C
Code cũ trên thang biến mất.
```
# git remote (Dùng để kết nối môt repository git cục bộ (trên máy tính của bạn) với một repository từ xa (trên gitHub))
```bash
- giúp git push và git pull. Khi bạn khởi tạo một repository mới trên máy (git init), nó chưa biết liên kết với nơi nào để push code lên
- Dùng khi bạn đã có sẵn code trên máy và muốn đẩy dự án này lên gitHub.
```
## -v (Xem remote hiện tại là gì)
**Syn**
```bash
git remote -v
```
## add
**Syn**
```bash
git remote add origin https://github.com/thang1707/an_toan_bao_mat_tt.git
```
## set-url (Khi bạn muốn dùng remote origin nhưng trỏ tới repo mới)
**Syn**
```bash
git remote set-url origin https://github.com/thang170725/elgamal.git
```
# git add (Đưa vào khu vực tổ chức staging area nói với git những thay đổi nào muốn lưu lại)
```bash
git add chỉ lưu vào vùng nhớ tạm thời không đưa vào lịch sử dự án nên cần phải commit để làm điều này.
```
**Ex**
```bash
git add ReadMe.txt # Lưu lại những thay đổi trong file ReadMe.txt
git add . # Lưu lại tất cả
```
## -A
# git commit (đưa vào kho lưu trữ repository)
**Ex**
```bash
git commit –m “them file”
```
# Display (Nhóm cung cấp thông tin)
## git status (Dùng để xem trạng thái repo hiện tại)
```bash
- đang ở branch nào
- file nào sửa nhưng chưa stage
- file nào đã stage
- có conflict không
- branch có ahead/behind remote không
```
**Ex**
```bash
git add app.py
git status
# Changes to be committed:
#   modified: app.py
# Nghĩa: file đã vào staging area -> sẵn sàng commit
```
## git log (Hiển thị lịch sử các commit)
**Syn**
```bash
git log --oneline --graph --all
```
### --oneline (Rút gọn mỗi commit thành 1 dòng)
**Ex**
```bash
git log --oneline -6
```
### --graph (Vẽ cây branch/merge bằng ASCII)
### --all (xem mọi branch: local branches, remote-tracking branches)
**Cách thoát khỏi git log**
```bash
Để thoát, chỉ cần nhấn: q # (q = quit)
```
**Ex**
```bash
PS D:\workspace\learn_project> git log --oneline --graph --all
* df75c47 (HEAD -> main) Initial project
```
## git diff (dùng để so sánh commit cuối cùng giữa nội dung cũ và mới)
**Syn**
```bash
git diff # Xem xem nội dung đã thay đổi với lần commit gần nhất hay chưa
git diff name.txt # Xem xem nội dung đã thay đổi với lần commit gần nhất hay chưa, tại file name.txt
```
**Ex2**
```bash
File cũ: print("hello")
Bạn sửa: print("hello world")

chạy: git diff
  ra:
    -print("hello")
    +print("hello world")
  Ý nghĩa:
  - dòng bị xóa: -
  - dòng thêm: +
  - Quan trọng: git diff
  - so sánh: Working directory vs staging (tức sửa nhưng chưa add)
  - Sau git add. git diff có thể không ra gì. vì đã stage.
```
### git diff --check (dùng để kiểm tra các lỗi khoảng trắng trong những thay đổi Git)
### git diff --staged	Hiển thị những thay đổi đã đưa vào staging
**Ex**
*Giả sử bạn sửa file Python như sau*
```python
def hello():    
  print("Hello")    

# Dòng print("Hello") có dấu cách thừa ở cuối dòng.

# Chạy:
# git diff --check

# Git có thể báo:
# main.py:2: trailing whitespace.
# +    print("Hello")

# Điều này cho biết dòng số 2 có khoảng trắng ở cuối dòng. Dấu + cho biết đây là dòng mới được thêm hoặc thay đổi.
# Ngoài trailing whitespace, lệnh này còn có thể phát hiện một số vấn đề như dấu cách trước tab trong phần thay đổi.
```
# Git revert (Quay lại commit trước đây)
# Remove (nhóm xóa)
## git rm
### git rm --cached (không cho git theo dõi một file)
**Ex**
```bash
git rm --cached secret.json
git rm --cached local_data.json
```
rm -rf .git