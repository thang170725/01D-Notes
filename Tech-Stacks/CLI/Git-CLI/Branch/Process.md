- [git fetch (Lấy các thông tin về commit mới từ central kiểm tra sự thay đổi)](#git-fetch-lấy-các-thông-tin-về-commit-mới-từ-central-kiểm-tra-sự-thay-đổi)
  - [--prune](#--prune)
  - [--track](#--track)
- [git checkout (Tạo nhánh và chuyển sang nhánh đó (đây là cách cũ))](#git-checkout-tạo-nhánh-và-chuyển-sang-nhánh-đó-đây-là-cách-cũ)
  - [-b](#-b)
  - [--orphan (Tạo branch mới không có lịch sử)](#--orphan-tạo-branch-mới-không-có-lịch-sử)
- [git branch (Dùng để tạo nhánh mới nhưng chưa chuyển sang)](#git-branch-dùng-để-tạo-nhánh-mới-nhưng-chưa-chuyển-sang)
  - [Display (Nhóm cung cấp thông tin)](#display-nhóm-cung-cấp-thông-tin)
    - [-l \& --list (chỉ liệt kê local branches trên máy của bạn, không phải toàn bộ nhánh trên GitHub)](#-l----list-chỉ-liệt-kê-local-branches-trên-máy-của-bạn-không-phải-toàn-bộ-nhánh-trên-github)
    - [-a (Để xem nhánh trên cả local và remote)](#-a-để-xem-nhánh-trên-cả-local-và-remote)
    - [-r (liệt kê remote-tracking branches)](#-r-liệt-kê-remote-tracking-branches)
  - [Update (Nhóm cập cật)](#update-nhóm-cập-cật)
    - [-m (đổi tên nhánh)](#-m-đổi-tên-nhánh)
    - [-M (đổi tên nhánh và force)](#-m-đổi-tên-nhánh-và-force)
  - [Remove (Nhóm xóa)](#remove-nhóm-xóa)
    - [-D (xóa branch)](#-d-xóa-branch)
    - [-d (xóa nhánh trên máy local)](#-d-xóa-nhánh-trên-máy-local)
- [git switch (vừa tạo nhánh mới từ nhánh hiện tại và checkout sang nhánh mới)](#git-switch-vừa-tạo-nhánh-mới-từ-nhánh-hiện-tại-và-checkout-sang-nhánh-mới)
  - [-c (tạo nhánh mới đồng thời chuyển qua nhánh mới)](#-c-tạo-nhánh-mới-đồng-thời-chuyển-qua-nhánh-mới)
  - [--orphan](#--orphan)
- [git rebase (Tái cơ sở cho một nhánh)](#git-rebase-tái-cơ-sở-cho-một-nhánh)
  - [--abort](#--abort)
  - [-i](#-i)
  - [–continue](#continue)
  - [–skip](#skip)
- [pick (giữ commit)](#pick-giữ-commit)
- [reword (đổi commit message)](#reword-đổi-commit-message)
- [edit (dừng lại để chỉnh commit)](#edit-dừng-lại-để-chỉnh-commit)
- [squash (gộp commit vào commit trước)](#squash-gộp-commit-vào-commit-trước)
- [fixup (gộp commit, bỏ message của nó)](#fixup-gộp-commit-bỏ-message-của-nó)
- [drop (xóa commit)](#drop-xóa-commit)
- [merge (gộp lịch sử commit, tức áp dụng các thay đổi changes/diffs không phải cộng file kiểu union)](#merge-gộp-lịch-sử-commit-tức-áp-dụng-các-thay-đổi-changesdiffs-không-phải-cộng-file-kiểu-union)
- [cherry-pick (lấy một vài commit cụ thể từ branch khác sang branch hiện tại)](#cherry-pick-lấy-một-vài-commit-cụ-thể-từ-branch-khác-sang-branch-hiện-tại)
- [interactive (chỉnh sửa lịch sử commit của chính branch hiện tại gộp đổi message đổi thứ tự xóa commit)](#interactive-chỉnh-sửa-lịch-sử-commit-của-chính-branch-hiện-tại-gộp-đổi-message-đổi-thứ-tự-xóa-commit)
---
# git fetch (Lấy các thông tin về commit mới từ central kiểm tra sự thay đổi)
**Nó làm gì?**
```bash
Git đi hỏi GitHub:
  - Có commit mới nào không?
  - Có branch mới nào không?
  - Có branch nào thay đổi không?

rồi cập nhật các remote-tracking branch:
  - origin/main
  - origin/dev2

Nó KHÔNG:
  - không sửa code working directory của bạn
  - không merge vào branch đang đứng
  - không commit gì cả
=> An toàn.
```
**Syn**
```bash
git fetch origin # lấy thông tin / commit mới từ remote (origin) về, nhưng không merge vào branch hiện tại.
```
## --prune
```bash
git fetch --prune # --prune dọn các remote-tracking branch đã bị xóa
```
## --track
# git checkout (Tạo nhánh và chuyển sang nhánh đó (đây là cách cũ))
## -b
**Ex**
```bash
git checkout -b feature/login origin/feature/login # Tạo branch tên feature/login rồi chuyển sang đó

# nghĩa là: 
# git branch feature/login
# git checkout feature/login
```
## --orphan (Tạo branch mới không có lịch sử)
**Ex**
```bash
git checkout --orphan new-main # tạo branch new-main không có lịch sử
```
# git branch (Dùng để tạo nhánh mới nhưng chưa chuyển sang)
**Ex**
```bash
git branch dev2 # tạo nhánh dev2 nhưng chưa chuyển sang
```
## Display (Nhóm cung cấp thông tin)
### -l & --list (chỉ liệt kê local branches trên máy của bạn, không phải toàn bộ nhánh trên GitHub)
**Syn**
```bash
1. git branch
2. git branch -l
3. git branch --list
```
### -a (Để xem nhánh trên cả local và remote)
**Syn**
```bash
git branch -a
```
### -r (liệt kê remote-tracking branches)
```bash
“remote-tracking branch” là gì?
  - Không phải branch thật trên GitHub, cũng không phải branch local bạn code.
  - Nó là bản ghi local của bạn về branch trên remote.
```
**Ex**
```bash
git branch -r 
# origin/HEAD -> origin/main
# origin/feature/login
# origin/main

# nghĩa là Git của bạn biết remote origin có:
# branch main
# branch feature/login
```
## Update (Nhóm cập cật)
### -m (đổi tên nhánh)
**Ex**
```bash
git branch -m main # đổi tên thành main
```
### -M (đổi tên nhánh và force)
```bash
tức là -M = -m + force
```
## Remove (Nhóm xóa)
### -D (xóa branch)
**Ex**
```bash
git branch -D main
```
### -d (xóa nhánh trên máy local)
**Syn**
```bash
git branch -d <branch_name>
```
# git switch (vừa tạo nhánh mới từ nhánh hiện tại và checkout sang nhánh mới)
## -c (tạo nhánh mới đồng thời chuyển qua nhánh mới)
```bash
git switch -c dev2 # -c = create
```
**Ex: tạo nhánh mới và tải code từ gitlab về nhánh đó**
```bash
1. git fetch origin
2. git switch -c v0_0_1 origin/v0_0_1
```
## --orphan
# git rebase (Tái cơ sở cho một nhánh)
**Ex**
```bash
Giả sử bạn có:
  A---B---C   main
       \
        D---E   feature

Bạn đang làm ở branch feature, trong khi main đã có thêm commit C.

Bạn muốn đưa các thay đổi của main vào feature.

Có 2 cách phổ biến:
  Cách 1: merge
    1. git checkout feature
    2. git merge main
    Kết quả:
      A---B---C------M   feature
           \        /
            D------E
    -> Có thêm một merge commit M.

  Cách 2: rebase
    1. git checkout feature
    2. git rebase main
    
    Git sẽ "bê" các commit D, E lên trên C:
      A---B---C---D'---E'   feature
      Lưu ý: D', E' không phải commit cũ, mà là các commit mới có nội dung tương đương.
```
**Quy trình rebase thường dùng**
```bash
Ví dụ bạn đang code trên: feature/login và muốn cập nhật nó theo main.

Bước 1: kiểm tra branch
  git branch
  # * feature/login - Dấu * cho biết bạn đang ở feature/login.
  #   main

Bước 2: lấy thông tin mới nhất từ remote
  git fetch origin # Lệnh này cập nhật thông tin về remote nhưng không tự merge code vào branch của bạn.

Bước 3: rebase lên main mới nhất
  git rebase origin/main # Đang đứng trên feature/login, lấy origin/main làm nền mới, rồi đặt các commit của feature/login lên trên nền đó.

  Ví dụ
    Ban đầu:
      main:          A──B──C
                          \
      feature/login:       D──E

      Trong đó:
      - A B C: code trên main
      - D E: code bạn đang làm trên feature/login
      
    Sau khi người khác cập nhật main:
      main:          A──B──C──F──G
                          \
      feature/login:       D──E

    Bạn đang đứng ở: git branch
      * feature/login
        main

    Sau:
      git fetch origin
      git rebase origin/main

    Git sẽ làm thành:
      main:          A──B──C──F──G
                               \
      feature/login:            D'──E'

    Tức là:
      feature/login = code mới nhất của main + code của bạn.
      Còn nếu muốn gộp feature/login vào main thì phải làm ngược lại
        Ví dụ:
          git switch main
          git merge feature/login

          Khi đó mới là:
            main:          A──B──C──F──G──D──E

          Tức là đưa code của feature/login vào main.
          
          Vì vậy 2 câu lệnh này hoàn toàn khác nhau
          
          Đang ở feature:
            git rebase origin/main → main làm nền cho feature.
              
              main ────────────────┐
                                   ↓
              feature ───────────── code của feature

          Đang ở main: git merge feature/login → đưa feature vào main.
            feature ─────────────┐
                                 ↓
            main ─────────────── code của feature

          Và có một chi tiết quan trọng: origin/main là main trên remote, không nhất thiết là branch main local của bạn.

          Vì vậy chuỗi:
            git switch feature/login
            git fetch origin
            git rebase origin/main

          rất hợp lý khi mục đích là:
            "Tôi đang làm feature, hãy cập nhật feature của tôi dựa trên main mới nhất, nhưng đừng đưa feature của tôi vào main."

          Nếu bạn muốn, mình có thể giải thích tiếp `merge` vs `rebase` bằng một sơ đồ commit rất trực quan, vì đây là chỗ người mới dùng Git rất dễ nhầm.
```
**Nếu xảy ra conflict thì sao?**
```bash
Nếu: git rebase origin/main
  Git báo: CONFLICT (content): Merge conflict in app.py -> Git dừng lại.

Bạn mở app.py:
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from feature")
>>>>>>> 
-> Bạn tự quyết định code đúng là gì.

Sau đó: git add app.py

Rồi: git rebase --continue
```
## --abort
**Ex**
```bash
feature trước rebase -> git rebase origin/main -> CONFLICT -> không muốn xử lý nữa -> git rebase --abort -> quay lại trạng thái trước rebase
```
## -i
**Ex**
```bash
git rebase -i HEAD~3 # -i = interactive.
```
**Ex2**
```bash
A---B---C---D -> Bạn muốn chỉnh 3 commit gần nhất:

git rebase -i HEAD~3

Git mở:
  pick abc123 Add login
  pick def456 Fix login
  pick ghi789 Fix login again

Bạn có thể đổi:
  pick abc123 Add login
  squash def456 Fix login
  squash ghi789 Fix login again

Kết quả: A---B---C'
```
## –continue
## –skip
# pick (giữ commit)
# reword (đổi commit message)
# edit (dừng lại để chỉnh commit)
# squash (gộp commit vào commit trước)
# fixup (gộp commit, bỏ message của nó)
# drop (xóa commit)
# merge (gộp lịch sử commit, tức áp dụng các thay đổi changes/diffs không phải cộng file kiểu union)
```bash
"Fast-forward" nghĩa là gì?
  Lịch sử kiểu này:
    A---B---C   (dev1)
             \          D---E (feature/login)
  
  Nếu dev1 vẫn ở C và feature/login chỉ đi tiếp từ đó:
    Git chỉ kéo con trỏ:
      A---B---C---D---E
    dev1 trỏ sang E.
  => Đó là fast-forward.
```
**Ex**
```bash
# tại nhánh main chạy lệnh
thang@PhatToNhuLai:~/workspace/test/github-test/dev1$ git merge feature/login # gom nhánh feature/login vào main
# Updating 2c13965..cc60419
# Fast-forward
#  login.txt | 2 ++
#  test.txt  | 3 ---
#  2 files changed, 2 insertions(+), 3 deletions(-)
#  create mode 100644 login.txt
#  delete mode 100644 test.txt

Merge đã mang những thay đổi đó sang branch hiện tại.
Nên kết quả:
login.txt   ✅
test.txt    bị xóa
=> hoàn toàn đúng.

Vì sao không còn cả hai file?
Giả sử: 
- Branch A (dev1)
    + test.txt
- Branch B (feature/login), ai đó làm:
    1. rm test.txt
    2. touch login.txt
    3. git commit
    => thì B bây giờ là: login.txt
Merge B vào A 
    - không phải: test.txt + login.txt
    - mà là: áp dụng thay đổi từ B:
        1. xóa test.txt
        2. thêm login.txt
```
# cherry-pick (lấy một vài commit cụ thể từ branch khác sang branch hiện tại)
**Ex**
```bash
A---B---C---D---E   main
     \
      F---G---H     feature
```
```bash
git cherry-pick abc123
# Trong feature, commit G có một bug fix rất quan trọng. Bạn không muốn lấy F và H, chỉ muốn lấy đúng G.
# A---B---C---D---E---G'   main
#      \
#       F---G---H           feature
```
# interactive (chỉnh sửa lịch sử commit của chính branch hiện tại gộp đổi message đổi thứ tự xóa commit)