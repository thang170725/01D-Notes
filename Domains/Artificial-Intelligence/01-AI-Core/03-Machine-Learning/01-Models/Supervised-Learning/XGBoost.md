- [XGBoost Introduction](#xgboost-introduction)
---
# XGBoost Introduction
```bash
- Ý tưởng cốt lõi là "sai -> học thêm cây mới để sửa sai"
- Có thể phân loại và dự đoán
- XGBoost mạnh vì:
    + chạy nhanh
    + Xử lý dữ liệu lớn tốt
    + Tự xử lý missing value
    + phổ biến trong production
- XGBoost tốt cho:
    1. Dataset lớn, phức tạp. Boosting bắt nonlinear pattern tốt hơn.
    2. Muốn squeeze từng % accuracy. Competition / production high-stakes.
    3. Feature engineering chưa hoàn hảo. Boosting có thể học interaction tốt hơn.
    4. Tabular data structured. Trong 80% bài toán tabular → XGBoost thường thắng RF.
```
**Thư viện dùng cho XGBoost**
[XGBoost](../../../../../../Tech-Stacks/Programming-Languages/01-Python/00-Core/06-Libraries/01-AI-Libraries/00-ML/00-Train-Model/XGBoost/Readme.md)

1. Bài toán dự đoán giá nhà
Giả sử có dữ liệu:
Nhà	Diện tích (m²)	Giá thực tế (tỷ)
A	50	2
B	60	3
C	70	4
Ta muốn xây dựng mô hình dự đoán giá nhà.

Để đơn giản, giả sử:
- Loss Function: MSE.
- Learning Rate: \(\eta=0.3\).
- Regularization: \(\lambda=1\).
- Số cây: 2.
2. Bước 1: Khởi tạo dự đoán ban đầu
XGBoost thường khởi tạo dự đoán ban đầu trên thang điểm của hàm mục tiêu (raw prediction).

Với ví dụ này, ta chọn:
\[
\hat y_0=3
\]
Ban đầu:
Nhà	Giá thật	Dự đoán
A	2	3
B	3	3
C	4	3
3. Bước 2: Tính Gradient và Hessian
Đây là điểm quan trọng tạo nên sự khác biệt trong cách XGBoost xây dựng cây.

XGBoost không chỉ tính Residual như ví dụ Gradient Boosting trước đó, mà tính thêm:
- Gradient: đạo hàm bậc 1 của Loss.
- Hessian: đạo hàm bậc 2 của Loss.
Sử dụng hàm Loss:
\[
L(y,\hat y)=\frac{1}{2}(y-\hat y)^2
\]
Gradient:
\[
g_i=\frac{\partial L}{\partial \hat y_i}
=\hat y_i-y_i
\]
Hessian:
\[
h_i=\frac{\partial^2 L}{\partial \hat y_i^2}=1
\]
Tính cho từng căn nhà:
Nhà	Giá thật	Dự đoán	Gradient (g)	Hessian (h)
A	2	3	+1	1
B	3	3	0	1
C	4	3	-1	1
Ví dụ nhà A:
\[
g_A=3-2=1
\]
\[
h_A=1
\]
Ý nghĩa:
- Gradient dương: dự đoán đang cao hơn giá thật, cần điều chỉnh xuống.
- Gradient âm: dự đoán đang thấp hơn giá thật, cần điều chỉnh lên.
- Hessian thể hiện độ cong của hàm Loss, giúp xác định mức điều chỉnh phù hợp hơn.
4. Bước 3: Xây dựng Tree 1
Giả sử XGBoost thử chia dữ liệu tại diện tích 55 m²:
Diện tích ≤ 55?
Đúng
Nhà A

\(G=1\)

\(H=1\)
Sai
Nhà B, C

\(G=0-1=-1\)

\(H=1+1=2\)
Khác với cách lấy trung bình Residual đơn giản, XGBoost tính giá trị dự đoán tại mỗi lá theo công thức:
\[
\boxed{w_j=-\frac{G_j}{H_j+\lambda}}
\]
Trong đó:
- \(G_j\): Tổng Gradient của các mẫu thuộc lá.
- \(H_j\): Tổng Hessian của các mẫu thuộc lá.
- \(\lambda\): Hệ số Regularization.
- \(w_j\): Giá trị dự đoán của lá.
Tính lá trái (Nhà A):
\[
G_L=1,\quad H_L=1
\]
\[
w_L=-\frac{1}{1+1}=-0.5
\]
Tính lá phải (Nhà B, C):
\[
G_R=-1,\quad H_R=2
\]
\[
w_R=-\frac{-1}{2+1}=0.3333
\]
Vậy Tree 1 có kết quả:
Nhà	Gradient	Dự đoán của Tree 1
A	+1	-0.5
B	0	+0.3333
C	-1	+0.3333
5. Bước 4: Cập nhật dự đoán
XGBoost cập nhật dự đoán bằng cách cộng giá trị của cây mới, nhân với Learning Rate.

Công thức:
\[
\boxed{\hat y_1=\hat y_0+\eta T_1(x)}
\]
Với:
\[
\eta=0.3
\]
Ta tính:

Nhà A:
\[
\hat y_A=3+0.3(-0.5)=2.85
\]
Nhà B:
\[
\hat y_B=3+0.3(0.3333)=3.1
\]
Nhà C:
\[
\hat y_C=3+0.3(0.3333)=3.1
\]
Kết quả:
Nhà	Giá thật	Dự đoán cũ	Dự đoán mới
A	2	3	2.85
B	3	3	3.10
C	4	3	3.10
6. Bước 5: Tính Gradient và Hessian mới
Sau khi Tree 1 cập nhật dự đoán, XGBoost tính lại Gradient và Hessian.

Vẫn sử dụng:
\[
g_i=\hat y_i-y_i
\]
\[
h_i=1
\]
Kết quả:
Nhà	Giá thật	Dự đoán mới	Gradient mới	Hessian
A	2	2.85	+0.85	1
B	3	3.10	+0.10	1
C	4	3.10	-0.90	1
Lúc này, Tree 2 sẽ học Gradient và Hessian mới.

Nó không học lại Gradient ban đầu.
7. Bước 6: Xây dựng Tree 2
Giả sử Tree 2 chia tại 65 m².
- Lá trái: A, B.
- Lá phải: C.
Lá trái:
\[
G_L=0.85+0.10=0.95
\]
\[
H_L=1+1=2
\]
\[
w_L=-\frac{0.95}{2+1}=-0.3167
\]
Lá phải:
\[
G_R=-0.90,\quad H_R=1
\]
\[
w_R=-\frac{-0.90}{1+1}=0.45
\]
Tree 2 dự đoán:
Nhà	Gradient	Tree 2
A	+0.85	-0.3167
B	+0.10	-0.3167
C	-0.90	+0.45
8. Bước 7: Cập nhật dự đoán sau Tree 2
Sử dụng:
\[
\hat y_2=\hat y_1+\eta T_2(x)
\]
Với Learning Rate = 0.3:
Nhà	Giá thật	Dự đoán sau Tree 1	Tree 2	Dự đoán sau Tree 2
A	2	2.85	-0.3167	2.755
B	3	3.10	-0.3167	3.005
C	4	3.10	+0.45	3.235
Ví dụ nhà A:
\[
\hat y_A=2.85+0.3(-0.3167)
\]
\[
\hat y_A\approx2.755
\]
Mô hình tiếp tục xây dựng Tree 3, Tree 4... để điều chỉnh dự đoán.
9. Điểm khác biệt giữa Gradient Boosting và XGBoost
Đây là phần quan trọng nhất bạn cần phân biệt.
Tiêu chí	Gradient Boosting	XGBoost
Ý tưởng	Boosting	Boosting
Cây	Decision Tree	Decision Tree
Học từ	Negative Gradient	Gradient và Hessian
Giá trị tại lá	Tối ưu theo Loss	Có công thức tối ưu dùng G và H
Regularization	Tùy triển khai	Có L1, L2
Tối ưu chia nhánh	Có	Có thêm tiêu chí Gain
Xử lý dữ liệu thiếu	Tùy triển khai	Có cơ chế học hướng mặc định
Tối ưu tính toán	Cơ bản	Nhiều kỹ thuật tối ưu
10. Một công thức cực kỳ quan trọng: Gain
XGBoost không chia cây một cách tùy ý. Nó đánh giá một phép chia có tốt hay không bằng Gain.
\[
Gain=\frac{1}{2}\left[
\frac{G_L^2}{H_L+\lambda}
+\frac{G_R^2}{H_R+\lambda}
-\frac{G^2}{H+\lambda}
\right]-\gamma
\]
Trong đó:
- \(G_L,H_L\): Gradient và Hessian bên trái.
- \(G_R,H_R\): Gradient và Hessian bên phải.
- \(G,H\): Gradient và Hessian của node cha.
- \(\lambda\): Regularization L2.
- \(\gamma\): Chi phí để tạo thêm một nhánh.
Gain càng lớn thì phép chia càng có lợi. Nếu Gain không đủ lớn, XGBoost có thể không thực hiện phép chia đó.
11. Tóm tắt cách XGBoost hoạt động
Dữ liệu đầu vào

Diện tích nhà, giá nhà
Khởi tạo dự đoán ban đầu

\(\hat y_0\)
Tính Gradient và Hessian

\(g_i, h_i\)
Tìm cách chia cây tốt nhất

Tính Gain
Tính giá trị tại từng lá

\(w_j=-\frac{G_j}{H_j+\lambda}\)
Cập nhật dự đoán

\(\hat y_m=\hat y_{m-1}+\eta T_m(x)\)
Lặp lại cho đến khi đạt số cây hoặc điều kiện dừng
Bạn hãy nhớ sự khác nhau cốt lõi:
- Gradient Boosting: Tính Negative Gradient để xây cây tiếp theo.
- XGBoost: Sử dụng cả Gradient và Hessian, kết hợp Regularization và Gain để xây dựng cây tối ưu hơn.
Một lưu ý: Ví dụ trên dùng một số phép chia cây giả định để minh họa cách tính. Trong XGBoost thực tế, thuật toán sẽ so sánh Gain của các ngưỡng chia ứng viên và chọn phép chia phù hợp nhất.

Bước tiếp theo rất đáng học là so sánh cùng một bộ dữ liệu, cùng một phép chia cây giữa Gradient Boosting và XGBoost để thấy tại sao một bên lấy trung bình Residual còn bên kia dùng công thức Gradient/Hessian để tính trọng số tại lá.