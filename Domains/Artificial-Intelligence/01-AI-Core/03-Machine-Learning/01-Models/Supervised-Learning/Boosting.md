- [Boosting](#boosting)
---
# Boosting
**Boosting là gì**
```bash
- Boosting là một kỹ thuật trong machine learning dùng để kết hợp nhiều mô hình yếu (weak learners) lại thành một mô hình mạnh hơn.
- Nói đơn giản: Thay vì cố tạo 1 model thật xịn ngay từ đầu, boosting sẽ học dần dần, mỗi bước sửa lỗi của bước trước.
```
**Ex1**
```bash
Giả sử bạn đang học toán:

Lần 1: bạn làm bài → sai nhiều chỗ
Lần 2: bạn tập trung sửa những chỗ sai đó
Lần 3: tiếp tục sửa những lỗi còn lại
...

=> Cuối cùng bạn giỏi lên vì luôn tập trung vào lỗi trước đó
=> Boosting = học từ sai lầm
```
**Ex2**
```bash
Giả sử bạn có bài toán phân loại: Nhìn ảnh và đoán: đây là mèo hay chó

Bước 1: Model 1 đoán:
    - đúng 70%
    - sai 30% (ví dụ nhầm chó thành mèo)
Bước 2: Model 2 sẽ:
    - chú ý nhiều hơn vào 30% dữ liệu bị sai
    - cố sửa lỗi đó
Bước 3:
    - Model 3 tiếp tục:
    - sửa các lỗi còn lại
=> Cuối cùng: kết hợp 3 model → độ chính xác cao hơn nhiều
```