- [Gradient Boosting Introduction (vừa là thuật toán vừa là mô hình dùng để dự báo hoặc phân loại)](#gradient-boosting-introduction-vừa-là-thuật-toán-vừa-là-mô-hình-dùng-để-dự-báo-hoặc-phân-loại)
- [Demo thuật toán](#demo-thuật-toán)
- [Ask](#ask)
  - [Tại sao gọi là Gradient?](#tại-sao-gọi-là-gradient)
---
# Gradient Boosting Introduction (vừa là thuật toán vừa là mô hình dùng để dự báo hoặc phân loại)
```bash
Gradient Boosting thuộc nhóm (ensemble method - mô hình học kết hợp) mỗi cây mới sẽ học phần lỗi (residual) của mô hình hiện tại.
```
# Demo thuật toán
**Ex: dự đoán giá nhà**
*Dữ liệu*
```bash
Nhà	    Diện tích	Giá thực tế (tỷ đồng)
A	    50 m²	    2
B	    60 m²	    3
C	    70 m²	    4
```
*Bước 1: khởi tạo dự đoán ban đầu*
```bash
Gradient boosting bắt đầu bằng dự đoán trung bình của giá nhà
F0(x) = (2+3+4)/3 = 3 # tất cả dự đoán ban đầu đều là 3
```
*Bước 2: Tính sai số*
```bash
ri = yi - F0(xi)

Giá thực tế    Dự đoán    Residual
    2 tỷ          3 tỷ      -1
    3 tỷ          3 tỷ       0
    4 tỷ          3 tỷ      +1
```
*Bước 3: Xây dựng Tree1*
```bash
# giả sử cây chia diện tích tại 55 m**2
Tree1
├── Nhà A (Residual = -1)
└── Nhà B, C (Residual = 0, +1)
-> Giá trị dự đoán tại mỗi node là trung bình residual
    - Lá trái = -1
    - Lá phải = (0+1)/2 = 0.5
Nhà 	Residual thực tế	Tree 1 dự đoán
A	    -1	                -1
B	    0	                0.5
C	    +1	                0.5
```
*Bước 4: Cập nhật mô hình sau tree1*
```bash
F1(x) = F0(x) + nT1(x)
- F0(x): dự đoán ban đầu.
- T1(x): kết quả dự đoán của Tree 1.
- n: Learning Rate.

Giả sử: n = 0.5
Ta tính:
Nhà	    Giá thực tế	    Ban đầu	    Tree 1	Dự đoán mới
A	    2	            3	        -1	    2.5
B	    3	            3	        0.5	    3.25
C	    4	            3	        0.5	    3.25

Ví dụ nhà A: F1(A) = 3+0.5*(-1) = 2.5
```
*Bước 4. Tính Residual mới để xây Tree 2*
```bash
r2_i = yi - F1(xi)

Tính được:
Nhà	    Giá thực tế	    Dự đoán mới	    Residual mới
A	    2	            2.5	            -0.5
B	    3	            3.25	        -0.25
C	    4	            3.25	        +0.75

# giả sử cây chia diện tích tại 65 m**2
Tree2
├── lá trái: A, B = (-0.5-0.25)/2=-0.375
└── lá phải: C = 0.75

Tree 2 dự đoán:
Nhà	    Residual cần học	Tree 2 dự đoán
A	    -0.5	            -0.375
B	    -0.25	            -0.375
C	    +0.75	            +0.75
```
*Bước 5. Cập nhật mô hình sau Tree 2*
```bash
F2(x) = F1(x) + n*T2(x)

Với Learning Rate = 0.5:
Nhà	Giá thực tế	Dự đoán cũ	Tree 2	Dự đoán mới
A	2	        2.5	        -0.375	2.3125
B	3	        3.25	    -0.375	3.0625
C	4	        3.25	    +0.75	3.625

Ví dụ nhà A: F_2(A) = 2.5 + 0.5(-0.375) = 2.3125

Tính Residual lần nữa:
Nhà	Giá thực tế	Dự đoán	Residual
A	2	        2.3125	-0.3125
B	3	        3.0625	-0.0625
C	4	        3.625	+0.375
-> Vẫn còn sai số nên tiếp tục xây Tree 3.
```
*Bước 6: Lặp lại tương tự*
# Ask
## Tại sao gọi là Gradient?
```bash
Vì về mặt toán học, nó đang tối ưu hàm mất mát bằng cách đi theo hướng:
    Negative Gradient. giống Gradient Descent.

Ý tưởng cốt lõi là:
    Tree mới ≈ Gradient của Loss => Nên gọi là Gradient Boosting.
```
**XGBoost, LightGBM, CatBoost là gì?**
```bash
Đều là các phiên bản cải tiến của Gradient Boosting.
    - XGBoost
        Thêm:
            + Regularization
            + Pruning
            + Parallelization
        => Nhanh và chính xác hơn Gradient Boosting gốc.

    - LightGBM
        Tối ưu cho: Dataset lớn. Rất nhanh.

    - CatBoost
        Tối ưu cho: Categorical features
```
**Tại sao Boosting giảm Bias?**
```bash
Giả sử cây đầu:
    - Dự đoán 2 tỷ
    - Thực tế 3 tỷ
    - Sai: +1 tỷ

Cây sau học phần sai:
    - +0.8 tỷ

Cây sau nữa:
    - +0.15 tỷ

Sai số ngày càng nhỏ.
=> Bias giảm.
```