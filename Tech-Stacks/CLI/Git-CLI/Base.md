- [Directory Structure (cấu trúc cây thư mục)](#directory-structure-cấu-trúc-cây-thư-mục)
- [Git introduction (một công cụ quản lý phiên bản Version Control System – VCS giúp bạn theo dõi, lưu trữ và quản lý những thay đổi trong mã nguồn khi phát triển phần mềm)](#git-introduction-một-công-cụ-quản-lý-phiên-bản-version-control-system--vcs-giúp-bạn-theo-dõi-lưu-trữ-và-quản-lý-những-thay-đổi-trong-mã-nguồn-khi-phát-triển-phần-mềm)
  - [Các thuật ngữ được nhắc đến nhiều trong git](#các-thuật-ngữ-được-nhắc-đến-nhiều-trong-git)
    - [Repository (nơi git lưu trữ toàn bộ lịch sử và trạng thái của một project)](#repository-nơi-git-lưu-trữ-toàn-bộ-lịch-sử-và-trạng-thái-của-một-project)
- [Installation](#installation)
---
# Directory Structure (cấu trúc cây thư mục)
Git-CLI/                                ```mình dùng thư mục này để xem kiến thức cơ bản về git```  
├── [Process](Process.md)               ```mình dùng file này để học tất cả các lệnh cơ bản trong git```  
├── [File Directory](File_Directory.md) ```mình dùng file này để thao tác với file, thư mục```
├── [Branch](Branch/Process.md)         ```mình dùng file này để thao tác với nhánh```  
└── [Practices](Practices.md)           ```mình dùng file này xem bài tập, các trường hợp dùng git trong thực tế```  

# Git introduction (một công cụ quản lý phiên bản Version Control System – VCS giúp bạn theo dõi, lưu trữ và quản lý những thay đổi trong mã nguồn khi phát triển phần mềm)
## Các thuật ngữ được nhắc đến nhiều trong git
### Repository (nơi git lưu trữ toàn bộ lịch sử và trạng thái của một project)
**Ex: ví dụ về 1 repo**
*Ví dụ bạn có project*
```bash
json_service/
├── app/
├── tests/
├── requirements.txt
└── README.md
```
*Nếu chạy: git init -> Git sẽ tạo thêm*
```bash
json_service/
├── app/
├── tests/
├── requirements.txt
├── README.md
└── .git/ # Thư mục .git/ chính là Git repository ở local.
```
**Repository chứa những gì?**
```bash
Nó không chỉ chứa code, mà còn lưu:
    - Các commit trước đây
    - Lịch sử thay đổi của file
    - Branch (main, develop, feature/...)
    - Tag
    - Thông tin về remote repository
    - Trạng thái để Git biết file nào đã thay đổi
```
# Installation
**Linux**
```bash
1. sudo apt update
2. sudo apt install git
```