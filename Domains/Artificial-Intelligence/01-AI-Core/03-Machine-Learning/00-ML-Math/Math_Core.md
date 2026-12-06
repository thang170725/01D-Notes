- [Parameter (tham số mô hình)](#parameter-tham-số-mô-hình)
- [Hyperparameter](#hyperparameter)
- [Minkowski (Minkowski Distance - đo "độ xa" giữa hai điểm).](#minkowski-minkowski-distance---đo-độ-xa-giữa-hai-điểm)
- [Phương sai (cho biết mức độ phân tán của các giá trị trong tập dữ liệu so với giá trị trung bình của tập dữ liệu đó)](#phương-sai-cho-biết-mức-độ-phân-tán-của-các-giá-trị-trong-tập-dữ-liệu-so-với-giá-trị-trung-bình-của-tập-dữ-liệu-đó)
  - [Ask](#ask)
    - [Tại sao phải bình phương rồi lấy căn?](#tại-sao-phải-bình-phương-rồi-lấy-căn)
- [Độ lệch chuẩn (cho chúng ta biết các giá trị trong một tập dữ liệu phân tán xa hay gần giá trị trung bình)](#độ-lệch-chuẩn-cho-chúng-ta-biết-các-giá-trị-trong-một-tập-dữ-liệu-phân-tán-xa-hay-gần-giá-trị-trung-bình)
  - [độ lệch chuẩn mẫu](#độ-lệch-chuẩn-mẫu)
  - [độ lệch chuẩn tổng thể](#độ-lệch-chuẩn-tổng-thể)
  - [Ask](#ask-1)
    - [Tại sao chúng ta cần biết độ lệch chuẩn?](#tại-sao-chúng-ta-cần-biết-độ-lệch-chuẩn)
- [Bias (mô hình lệch có hệ thống khỏi đáp án đúng)](#bias-mô-hình-lệch-có-hệ-thống-khỏi-đáp-án-đúng)
- [Variance (mô hình quá nhạy với dữ liệu train)](#variance-mô-hình-quá-nhạy-với-dữ-liệu-train)
- [Cấp số cộng](#cấp-số-cộng)
- [Cấp số nhân](#cấp-số-nhân)
- [Preprocessor (Toán học trong tiền xử lý)](#preprocessor-toán-học-trong-tiền-xử-lý)
  - [Q1 \& Q2 (cách chia dữ liệu thành các phần)](#q1--q2-cách-chia-dữ-liệu-thành-các-phần)
- [clustering (gom cụm)](#clustering-gom-cụm)
  - [DBSCAN (Density-Based Spatial Clustering) (thuật toán clustering (phân cụm))](#dbscan-density-based-spatial-clustering-thuật-toán-clustering-phân-cụm)
  - [Gaussian Mixture Model (GMM)](#gaussian-mixture-model-gmm)
- [Tree](#tree)
  - [Bagging (Bootstrap Aggregating)](#bagging-bootstrap-aggregating)
  - [Bootstrap](#bootstrap)
- [Aggregating](#aggregating)
  - [Boosting](#boosting)
  - [AdaBoost (Boosting đời đầu)](#adaboost-boosting-đời-đầu)
  - [Gradient Boosting (không phải là một mô hình cụ thể. Nó là một framework / kỹ thuật xây dựng mô hình ensemble method)](#gradient-boosting-không-phải-là-một-mô-hình-cụ-thể-nó-là-một-framework--kỹ-thuật-xây-dựng-mô-hình-ensemble-method)
  - [Entropy (độ hỗn loạn)](#entropy-độ-hỗn-loạn)
  - [Information Gain (độ tăng thông tin):](#information-gain-độ-tăng-thông-tin)
  - [Thuật toán ID3 (Iterative Dichotomiser 3)](#thuật-toán-id3-iterative-dichotomiser-3)
- [Kiểm định giả thuyết (Hypothesis Testing)](#kiểm-định-giả-thuyết-hypothesis-testing)
- [Evaluation (đánh giá)](#evaluation-đánh-giá)
  - [K-Fold Cross Validation](#k-fold-cross-validation)
  - [Stratified K-Fold](#stratified-k-fold)
  - [TimeSeriesSplit](#timeseriessplit)
- [Ask](#ask-2)
  - [thế phương sai cũng dùng để xem mức độ phân tán, độ lệch chuẩn cũng thế thì 2 cái này khác gì nhau](#thế-phương-sai-cũng-dùng-để-xem-mức-độ-phân-tán-độ-lệch-chuẩn-cũng-thế-thì-2-cái-này-khác-gì-nhau)
- [Tính phương sai mẫuvariance = raw.var()# Tính độ lệch chuẩn mẫustd = raw.std()# Kiểm tra mối quan hệprint("Variance:")print(variance.head())print("\\nStandard Deviation:")print(std.head())# Kiểm tra SD = sqrt(Variance)import numpy as npprint(    np.allclose(        std,        np.sqrt(variance)    ))](#tính-phương-sai-mẫuvariance--rawvar-tính-độ-lệch-chuẩn-mẫustd--rawstd-kiểm-tra-mối-quan-hệprintvarianceprintvarianceheadprintnstandard-deviationprintstdhead-kiểm-tra-sd--sqrtvarianceimport-numpy-as-npprint----npallclose--------std--------npsqrtvariance----)
---
# Parameter (tham số mô hình)
```bash
Là những giá trị mà mô hình tự học được từ dữ liệu.

Ví dụ Linear Regression:
    y=w1.x1+w2.x2+b
        - Ở đây:
            + w1, w2
            + b
        => là parameters.

        - Sau khi train:
            + w1 = 2.5
            + w2 = -1.3
            + b = 10
=> Mô hình tự tìm ra các giá trị này.
```
# Hyperparameter
```bash
Là những giá trị do con người đặt trước khi train. Mô hình không tự học chúng.

Ví dụ:
    - learning_rate = 0.001
    - batch_size = 32
    - epochs = 100

Bạn phải quyết định:
    - học nhanh hay chậm
    - batch lớn hay nhỏ
    - train bao lâu
```
**Các hyperparameter cốt lõi**
```bash
1. Learning Rate (quan trọng nhất)
    Ký hiệu thường: η hoặc learning_rate

2. Batch Size
    Ví dụ: 100000 ảnh
    Không thể đưa hết vào RAM.
    Chia thành: batch_size = 32 hoặc batch_size = 64

3. Epochs
    Một epoch: Đi qua toàn bộ dataset 1 lần
    Ví dụ: 10000 ảnh
        Epoch 1: xem hết 10000 ảnh
        Epoch 2: xem lại 10000 ảnh

4. Regularization (L1/L2)
    Dùng để chống overfitting.


5. Number of Trees (Random Forest, XGBoost)
    Ví dụ: n_estimators = 100
        Ít cây - 10 cây
            - train nhanh
            - độ chính xác thấp
            - Nhiều cây
        1000 cây
            - chính xác hơn
            - train chậm hơn

6. Max Depth
    Áp dụng cho cây quyết định.

7. k trong KNN
    k = 3 nghĩa là xem 3 hàng xóm gần nhất.
```
# Minkowski (Minkowski Distance - đo "độ xa" giữa hai điểm).
**Formula**
```bash
d(x,y)=(∑

- x, y: hai điểm dữ liệu.
- p: tham số quyết định cách đo khoảng cách.
```
**Ex**
```bash
Giả sử bạn có hai điểm:
    - A = (1, 1)
    - B = (4, 5)

1. p = 1 → Manhattan Distance # Tùy chọn giá trị p, bạn sẽ có các kiểu khoảng cách khác nhau.
    Tên gọi xuất phát từ việc đi trên các ô phố vuông góc như ở Manhattan.

    Bạn chỉ được đi ngang và dọc:
        ∣4−1∣+∣5−1∣=3+4=7
    # Giống như phải đi theo đường phố chứ không được cắt ngang qua các tòa nhà.

2. p = 2 → Euclidean Distance
    Đây là khoảng cách "đường chim bay".
    
    d = (4−1)**2 +(5−1)**2 = 5
    => Đây là khoảng cách quen thuộc nhất trong hình học.

3. p → ∞ → Chebyshev Distance
    Chỉ quan tâm đến độ lệch lớn nhất giữa các chiều.
    
    Ví dụ:
        - lệch theo x = 3
        - lệch theo y = 4
    Khoảng cách = 4.
```
**Tại sao cần Minkowski?**
```bash
Vì nhiều thuật toán cần đo khoảng cách:
    - K-Nearest Neighbors (KNN)
    - K-Means

Thay vì viết riêng từng công thức, người ta dùng Minkowski và chọn giá trị p:
    - p	: Loại khoảng cách
    - 1	: Manhattan
    - 2	: Euclidean
    - ∞	: Chebyshev
```
**Cách nhớ nhanh**
```bash
Hãy coi Minkowski như một "hộp công thức khoảng cách":
    - p = 1 → đi theo đường phố → Manhattan.
    - p = 2 → đi thẳng → Euclidean.
    - p rất lớn → chỉ nhìn độ lệch lớn nhất → Chebyshev.

Nói ngắn gọn:
    Minkowski Distance là công thức tổng quát sinh ra nhiều loại khoảng cách khác nhau bằng cách thay đổi tham số p.
```
# Phương sai (cho biết mức độ phân tán của các giá trị trong tập dữ liệu so với giá trị trung bình của tập dữ liệu đó)
## Ask
### Tại sao phải bình phương rồi lấy căn?
```bash
- Bình phương giúp các khoảng cách âm và dương không triệt tiêu lẫn nhau.
- Lấy căn bậc hai giúp đưa kết quả về cùng đơn vị với dữ liệu ban đầu.
```
# Độ lệch chuẩn (cho chúng ta biết các giá trị trong một tập dữ liệu phân tán xa hay gần giá trị trung bình)
```bash
- Độ lệch chuẩn nhỏ: Các giá trị thường nằm gần giá trị trung bình.
- Độ lệch chuẩn lớn: Các giá trị phân tán rộng, có nhiều giá trị cách xa trung bình.
```
**Tại sao cần độ lệch chuẩn trong AI**
```bash
Hãy tưởng tượng bạn có hai nhóm dữ liệu về mức tiêu thụ điện:
    - Nhóm A: [48, 49, 50, 51, 52] -> Giá trị trung bình = 50 # Các giá trị tập trung quanh mức 50
    - Nhóm B: [10, 30, 50, 70, 90] -> Giá trị trung bình = 50 # Các giá trị phân tán rộng quanh mức 50

=> Cả hai nhóm đều có giá trị trung bình bằng 50. Nhưng:
    - Nhóm A: Mức tiêu thụ điện tương đối ổn định.
    - Nhóm B: Mức tiêu thụ điện biến động rất lớn.
-> Nếu chỉ nhìn vào Mean (trung bình), chúng ta không thể nhận ra sự khác biệt này. # Đây chính là lý do cần đến Standard Deviation.
```
## độ lệch chuẩn mẫu 
**Ex: 5 số 12,34,45,70,86**
```bash
1. Tính trung bình cộng: (12 + 34 + 45 + 70 + 86) / 5 = 49.4 
2. Tính khoảng cách từ của từng giá trị đên mean:
    - A = (12-49.4)
    - B = (34-49.4)
    - C = (45-49.4)
    - ...
3. Bình phương khoảng cách của từng giá trị điến mean và tính phương sai mẫu: 
    (A**2 + B**2 + C**2 + ... / (5-1) = 854.8 
4. Tính độ lệch chuẩn mẫu: sqrt(854.8)= 29.23696291
```
## độ lệch chuẩn tổng thể
**Ex: 5 số 12,34,45,70,86**
```bash
1. Tính trung bình cộng: (12 + 34 + 45 + 70 + 86) / 5 = 49.4 
2. 
    Tính phương sai mẫu: ((12-49.4)**2 + (34-49.4)**2 + (45-49.4)**2 + …) / (5-1) = 854.8 
    Tính phương sai tổng thể: ((12-49.4)**2 + (34-49.4)**2 + (45-49.4)**2 + …) / 5 = 683.84  
3. 
    Tính độ lệch chuẩn của phương sai mẫu: np.sqrt(854.8)= 29.23696291
    Tính độ lệch chuẩn của phương sai tổng thể: np.sqrt(683.84) = 26.15
```
## Ask 
### Tại sao chúng ta cần biết độ lệch chuẩn?
```bash
Có 5 ứng dụng rất quan trọng.
    - Ứng dụng 1: Đánh giá mức độ ổn định của dữ liệu
    - Ứng dụng 2: Phát hiện Outlier (giá trị ngoại lai)
    - Ứng dụng 3: Chuẩn hóa dữ liệu (Standardization) trong Machine Learning
    - Ứng dụng 4: Đánh giá mức độ biến động theo thời gian
    - Ứng dụng 5: Đánh giá độ ổn định của mô hình Machine Learning
```
# Bias (mô hình lệch có hệ thống khỏi đáp án đúng)
```bash
Bias = mô hình quá ngu vì quá đơn giản
    Không học đủ
    ↓
    Underfitting
```
**Ex**
```bash
Hãy tưởng tượng tâm bia là đáp án đúng.
      X
   X  O  X
      X

O = đáp án đúng
X = dự đoán của mô hình

1. Bias là gì?
    Ví dụ:
        X X X
        X X X
        X X X
                  O

        Tất cả mũi tên đều tập trung một chỗ. Nhưng lệch xa tâm.
            Điều này có nghĩa:
                - Mô hình học chưa đủ
                - Nó đang đơn giản hóa vấn đề quá mức.

    Ví dụ dự đoán giá nhà
        Giá thực tế:
            Diện tích	Giá
            50	        2 tỷ
            100	        6 tỷ
            150	        15 tỷ
        Quan hệ thực:    
                  *
                      *
            *
            (Cong mạnh)

        Nhưng bạn dùng Linear Regression: (chỉ là đường thẳng)
            Nó không thể mô tả được dữ liệu. => Sai ở mọi nơi.
        Đây là: High Bias
        
        Dấu hiệu
            - Train: Sai
            - Test: Cũng sai

        Ta gọi là:
            Underfitting
```
# Variance (mô hình quá nhạy với dữ liệu train)
```bash
Variance = mô hình quá thông minh đến mức học thuộc
    Học quá kỹ
    ↓
    Overfitting
    
    Vì thế người ta thường nói:
        - Machine Learning là bài toán cân bằng giữa Bias và Variance.
        - Tăng độ phức tạp mô hình → Bias giảm nhưng Variance tăng.
        - Giảm độ phức tạp mô hình → Variance giảm nhưng Bias tăng.
    => Mục tiêu là tìm điểm cân bằng sao cho mô hình vừa học đủ quy luật của dữ liệu, vừa không học thuộc dữ liệu train.
```
**Ex: bắn cung**
```bash
Hãy tưởng tượng tâm bia là đáp án đúng.
      X
   X  O  X
      X

O = đáp án đúng
X = dự đoán của mô hình

2. Variance là gì?
    Ví dụ:
        Dataset A:     
        50m² -> 2 tỷ
        60m² -> 2.5 tỷ

    Train ra cây:
        Nếu diện tích > 55
        Dataset B:
            Chỉ thay đổi một vài dòng:
            50m² -> 2 tỷ
            61m² -> 2.5 tỷ

    Lại ra cây:
        Nếu diện tích > 58
        Mô hình thay đổi rất mạnh chỉ vì dữ liệu thay đổi chút ít.
        Đó là: High Variance

    Ví dụ bắn cung
        X        X

             O

                  X

         X

        Các mũi tên bay lung tung. Không ổn định.
        => Overfitting chính là High Variance

Ví dụ có dữ liệu:

*
 *
  *
   *
    *

Decision Tree rất sâu:

Nếu tuổi = 31
Nếu tuổi = 32
Nếu tuổi = 33
Nếu tuổi = 34
...

Nó học thuộc dữ liệu.

Train:

99%

Test:

70%

Đây là:

High Variance
Bias vs Variance
High Bias
Train error  = cao
Test error   = cao

Mô hình quá đơn giản.

Ví dụ:

Linear Regression cho dữ liệu phức tạp
Tree quá nông
High Variance
Train error = thấp
Test error  = cao

Mô hình quá phức tạp.

Ví dụ:

Decision Tree cực sâu
Neural Network quá lớn
Minh họa 4 trường hợp
1. Bias thấp, Variance thấp

Lý tưởng

      X
    X O X
      X

Vừa đúng vừa ổn định.

2. Bias cao, Variance thấp
X X X
X X X
X X X


         O

Mọi dự đoán đều giống nhau.

Nhưng sai.

3. Bias thấp, Variance cao
X       X

     O

          X

 X

Trung bình gần đúng.

Nhưng mỗi lần dự đoán lại khác nhau.

4. Bias cao, Variance cao
X


X


      X


                O

Vừa sai vừa không ổn định.

Tệ nhất.
```
**Ex: Dự đoán giá nhà**
```bash
Giả sử bạn có dataset dự đoán giá nhà:
    Diện tích   Giá
    50          2 tỷ
    60          2.5 tỷ
    70          3 tỷ
    80          3.5 tỷ
    ...         ...
Bạn huấn luyện một cây quyết định.

Cây quyết định có nhược điểm:
    - Rất nhạy với dữ liệu train
    - Chỉ cần thay đổi vài dòng dữ liệu:
        + Dataset A => Tree A
        + Dataset B (khác một chút) => Tree B
        Có thể cho ra hai cây hoàn toàn khác nhau.
Ta gọi đây là high variance.
```
# Cấp số cộng
**Fomula**
```bash
Công thức số hạng tổng quát: un = u1+(n−1)d
```
**Cấp số cộng trong AI dùng ở đâu?**
```bash
a) Learning rate schedule
    Ví dụ learning rate giảm đều: 0.1,0.09,0.08,0.07,…
        Đây là một CSC với công sai: d=−0.01
        Ý tưởng: mỗi epoch giảm một lượng cố định.

b) Tính tổng số phép tính
    Ví dụ mạng neural có số neuron: 100,200,300,400
        Tổng số neuron: Sn = (n(a1+an))/2 => Chính là công thức tổng CSC.
```
# Cấp số nhân
**Fomula**
```bash
Công thức số hạng tổng quát: un = u1.q**(n−1)
```
**Cấp số nhân trong AI dùng ở đâu?**
```bash
Đây mới là thứ xuất hiện rất thường xuyên.

a) Learning rate decay
    Ví dụ: 0.1,0.09,0.081,0.0729,…
        Mỗi lần nhân với 0.9: un = u1×0.9**(n−1) => Đây là CSN.

b) Neural Network
    Lan truyền qua nhiều lớp thường có dạng: x,Wx,W**2.x, W**3.x, ...

    Nếu trị riêng của W là λ, độ lớn tín hiệu có xu hướng: 1, λ, λ**2, λ**3, ... => Đó chính là CSN.

    Từ đây xuất hiện hiện tượng:
        - Vanishing gradient (gradient giảm theo cấp số nhân).
        - Exploding gradient (gradient tăng theo cấp số nhân).
```
# Preprocessor (Toán học trong tiền xử lý)
## Q1 & Q2 (cách chia dữ liệu thành các phần)
```bash
Hình dung trực quan:
    Nếu dữ liệu là 100 người xếp hàng từ thấp đến cao:
    |---------|---------|---------|---------|
    0%        25%       50%       75%      100%
              Q1      Median       Q3
        - Q1: người đứng ở vị trí khoảng thứ 25.
        - Median: người đứng ở vị trí khoảng thứ 50.
        - Q3: người đứng ở vị trí khoảng thứ 75.
    Chúng chỉ là các mốc vị trí trong dữ liệu.

Vậy dùng Q1 và Q3 để làm gì?
    Chúng giúp trả lời câu hỏi: "Phần lớn dữ liệu nằm ở đâu?"
    
    Khoảng từ Q1 đến Q3 chứa 50% dữ liệu ở giữa.
        Ví dụ trên:
            - Q1 = 11.5
            - Q3 = 16.5
            
            Khoảng: 11.5 ---------------- 16.5 => là nơi tập trung của đa số điểm số "bình thường".

Có thể hiểu cực kỳ đơn giản như thế này:
    - Median: "Người ở giữa đám đông."
    - Q1: "Người ở giữa nửa dưới."
    - Q3: "Người ở giữa nửa trên."
Ba mốc này giúp bạn biết đám đông phân bố như thế nào mà không bị vài giá trị cực lớn hoặc cực nhỏ làm méo mó. Vì thế chúng rất hữu ích trong thống kê và phân tích dữ liệu.
```
**Ex**
```bash
Giả sử lớp bạn có 8 bạn và điểm kiểm tra là: 10, 11, 12, 13, 15, 16, 17, 100 
    Ta xếp từ thấp đến cao (ở đây đã xếp sẵn rồi).

Bước 1: Tìm điểm giữa (median)
    Có 8 số nên điểm giữa nằm giữa số thứ 4 và thứ 5:
    10 11 12 13 | 15 16 17 100
             ↑

    Median = (13 + 15) / 2 = 14
        Median chia dữ liệu thành hai nửa:
            - Nửa thấp: 10, 11, 12, 13
            - Nửa cao: 15, 16, 17, 100
        
        Q1 là điểm giữa của nửa thấp. Nửa thấp:
            10 11 12 13
                ↑  ↑
            
            Q1 = (11 + 12) / 2 = 11.5
                - Khoảng 25% dữ liệu nhỏ hơn Q1.
                - Nói cách khác, Q1 là mốc "1/4 quãng đường" của dữ liệu.
        
        Q3 là điểm giữa của nửa cao. Nửa cao:
            15 16 17 100
               ↑  ↑

            Q3 = (16 + 17) / 2 = 16.5
                - Khoảng 75% dữ liệu nhỏ hơn Q3.
                - Hay nói cách khác, Q3 là mốc "3/4 quãng đường".
```
# clustering (gom cụm)
**Gom cụm cứng và gom cụm mềm**
```bash
có hai kiểu phân cụm phổ biến:
    1. Gom cụm cứng (Hard Clustering): Mỗi điểm dữ liệu chỉ được thuộc đúng 1 cụm duy nhất.
        Ví dụ bạn có dữ liệu khách hàng:
            | Khách hàng | Cụm    |
            | ---------- | ------ |
            | A          | Nhóm 1 |
            | B          | Nhóm 1 |
            | C          | Nhóm 2 |
            | D          | Nhóm 3 |
        Khách hàng A thuộc nhóm 1 thì không thể thuộc nhóm khác
        
        Ví dụ trực quan. Phân loại động vật:
            - Con mèo → Nhóm Mèo
            - Con chó → Nhóm Chó
        Một con vật chỉ nằm trong một nhóm.

        Thuật toán tiêu biểu
            - K-Means
            - K-Medoids
            - DBSCAN
    
    2. Gom cụm mềm (Soft Clustering)
        Một điểm dữ liệu có thể thuộc nhiều cụm với các mức độ khác nhau.
        
        Ví dụ:
        | Khách hàng | Nhóm 1 | Nhóm 2 |
        | ---------- | ------ | ------ |
        | A          | 80%    | 20%    |
        | B          | 40%    | 60%    |
        A chủ yếu thuộc nhóm 1 nhưng vẫn có nét giống nhóm 2.
    
        Ví dụ trực quan. Giả sử bạn phân loại người theo sở thích:
            - Người A: 
                + Thích bóng đá: 70%
                + Thích game: 30%
            - Người B:
                + Thích bóng đá: 45%
                + Thích game: 55%
        => Rất khó nói họ thuộc hoàn toàn một nhóm nào.

        Hard Clustering. K-Means sẽ nói: x -> Cụm đỏ hoặc x -> Cụm xanh. Không có lựa chọn khác.
        Soft Clustering. Thuật toán có thể nói: x:70% cụm đỏ và 30% cụm xanh
            -> Nghe hợp lý hơn vì nó nằm giữa hai cụm.

        Thuật toán gom cụm mềm nổi tiếng
            - Fuzzy C-Means
            - Gaussian Mixture Model (GMM)

Khi nào dùng cái nào?
    - Hard Clustering. Khi bạn cần quyết định rõ ràng:
        + Phân nhóm khách hàng
        + Phân loại khu vực địa lý
        + Chia người dùng thành các segment
        Ví dụ: Khách hàng này thuộc nhóm VIP hay không? Cần câu trả lời dứt khoát.
    - Soft Clustering. Khi ranh giới không rõ ràng:
        + Phân tích hành vi khách hàng
        + Phân tích văn bản
        + Hệ gợi ý
        + Nhận dạng mẫu
        Ví dụ: Bộ phim này: 60% hành động 30% hài 10% tâm lý. Một bộ phim không nhất thiết chỉ thuộc một thể loại.
```
## DBSCAN (Density-Based Spatial Clustering) (thuật toán clustering (phân cụm))
```bash
DBSCAN là gì?
    👉 Là thuật toán học không giám sát (Unsupervised Learning)

🧠 Ý tưởng dễ hiểu:
    👉 Nó nhóm các điểm lại dựa trên:
        “chỗ nào đông người thì thành 1 nhóm”

📌 Cách hoạt động:
    - Nếu 1 điểm có nhiều điểm xung quanh → core point
    - Các điểm gần core → cùng 1 cụm
    - Điểm lẻ loi → noise (rác)
```
**Ex**
```bash
Bạn nhìn bản đồ:
    - Khu quán cà phê đông → 1 cụm
    - Khu công viên đông → 1 cụm
    - Người đứng lẻ 1 mình → noise
```
## Gaussian Mixture Model (GMM)
```bash
👉 GMM là huật toán học không giám sát (Unsupervised Learning), cũng là thuật toán clustering (phân cụm)

🧠 Ý tưởng dễ hiểu:
    👉 Thay vì “chia cứng”, GMM nói:
        “mỗi điểm có xác suất thuộc từng nhóm”

    📌 Ví dụ:
        1 điểm có thể:
            - 70% thuộc nhóm A
            - 30% thuộc nhóm B

💡 Hình dung:
    - DBSCAN: “anh thuộc nhóm này 100%”
    - GMM: “anh giống nhóm này 70%, nhóm kia 30%”
```
# Tree
## Bagging (Bootstrap Aggregating) 
```bash
Ý tưởng của Bagging, Thay vì:
    1 Dataset => 1 Tree => Prediction
    Ta làm:
    1 Dataset => Tạo nhiều dataset con => Train nhiều cây => Gộp kết quả

Tóm tắt dễ nhớ. Bagging hoạt động theo 3 bước:
    1. Bootstrap # Tạo nhiều dataset con bằng lấy mẫu có hoàn lại
    2. Train     # Huấn luyện một model trên mỗi dataset
    3. Aggregate # Gộp kết quả   - Classification → bỏ phiếu   - Regression → lấy trung bình
Ví dụ với 10.000 dòng dữ liệu:
    10.000 dòng => Tạo 100 bộ bootstrap => Train 100 cây => Lấy trung bình kết quả
    Đó chính là cơ chế cốt lõi của Bagging, và Random Forest là ứng dụng nổi tiếng nhất của kỹ thuật này.
```
**Bagging giảm cái gì?**
```bash
Trong Machine Learning có:
    Error = Bias + Variance + Noise

Bagging chủ yếu giảm: Variance

Ví dụ:
    Decision Tree:
        - Bias thấp
        - Variance cao
    Bagging:
        - Bias gần như giữ nguyên
        - Variance giảm mạnh
=> Tổng lỗi giảm.
```
**Tại sao Bagging giảm Variance?**
```bash
- Một cây => 2.5 tỷ
- Cây khác: => 1.8 tỷ
- Cây khác: => 2.2 tỷ
Lấy trung bình: (2.5 + 1.8 + 2.2)/3 = 2.17 tỷ

Kết quả ổn định hơn.
Variance giảm.
```
**Tại sao Bagging lại hiệu quả?**
```bash
Giả sử mỗi cây là một chuyên gia. Ta hỏi:
    - Chuyên gia A → 2 tỷ
    - Chuyên gia B → 2.2 tỷ
    - Chuyên gia C → 1.8 tỷ
    - Chuyên gia D → 2.1 tỷ
Nếu lấy trung bình: ≈ 2.0 tỷ => Sai số ngẫu nhiên của từng chuyên gia sẽ triệt tiêu nhau.

Minh họa bằng dart
    - Một cây:
          X      |      |      |      O
    Có thể ném lệch khá xa tâm.

    - Nhiều cây:
     X   X   X X   X
    Lấy trung bình vị trí:
          X      |      |      |      O
=> Gần tâm hơn.
```
## Bootstrap
```bash
Đây là phần đầu tiên của Bagging.
    Giả sử dataset gốc: ABCDE
        Ta lấy mẫu ngẫu nhiên có hoàn lại (with replacement).

Ví dụ:
    - Dataset 1: ABBDE
    - Dataset 2: AACDE
    - Dataset 3: BCCEE

Chú ý:
    - Một dòng có thể xuất hiện nhiều lần
    - Một dòng có thể không xuất hiện
    -> vì lấy mẫu có hoàn lại.
```
**Tại sao phải làm vậy?**
```bash
Mỗi dataset con sẽ hơi khác nhau.
    Dataset 1
    ↓
    Tree 1

    Dataset 2
    ↓
    Tree 2

    Dataset 3
    ↓
    Tree 3
```
**Ex**
```bash
Giả sử cần dự đoán giá căn nhà mới.

Các cây dự đoán:
    - Tree1 → 2.0 tỷ
    - Tree2 → 2.2 tỷ
    - Tree3 → 1.9 tỷ
    - Tree4 → 2.1 tỷ
    - Tree5 → 2.0 tỷ
```
# Aggregating
```bash
Regression: # Lấy trung bình.
    (2.0 + 2.2 + 1.9 + 2.1 + 2.0)/5= 2.04 tỷ

Classification: # Lấy phiếu bầu.

Ví dụ phân loại chó/mèo:
    - Tree1 → Chó
    - Tree2 → Chó
    - Tree3 → Mèo
    - Tree4 → Chó
    - Tree5 → Mèo
Kết quả:
    - Chó = 3 phiếu
    - Mèo = 2 phiếu
=> Dự đoán: Chó
```
**Random Forest liên quan gì?**
```bash
Random Forest chính là:
    Bagging+Random Feature Selection

Bagging thường:
    Dataset bootstrap => Train Tree

Random Forest:
    Dataset bootstrap => Khi split node:chỉ chọn ngẫu nhiên một phần feature => Train Tree

Ví dụ: Diện tích, Số phòng, Mặt tiền, Quận, Năm xây
    Random Forest chỉ cho phép cây nhìn: Diện tích, Mặt tiền ở một lần split.
    Node khác lại được nhìn: Quận, Năm xây
    Điều này làm các cây đa dạng hơn.
```
**So sánh Bagging và Boosting**
```bash
Bagging
    - Các cây train độc lập. Tree1, Tree2, Tree3, Tree4
    - Train song song được.
Boosting
    - Các cây phụ thuộc nhau.
    - Tree1 => Tree2 sửa lỗi Tree1 => Tree3 sửa lỗi Tree2 => Tree4 sửa lỗi Tree3
    - Phải train tuần tự.
```
## Boosting
```bash
Ý tưởng của Boosting:
    Kết hợp nhiều mô hình yếu (weak learners) để tạo thành một mô hình mạnh.

Thông thường weak learner là:
    Decision Tree nhỏ(max_depth = 1, 2, 3)

Boosting hoạt động tuần tự:
    Model 1
    ↓
    Model 2 sửa lỗi của Model 1   
    ↓
    Model 3 sửa lỗi của Model 2   
    ↓
    ...
=> Cuối cùng cộng kết quả lại.
```
**Ex**
```bash
Dự đoán giá nhà.
    Tree đầu tiên dự đoán: 100 triệu
        Giá thật: 120 triệu
        Sai: +20 triệu
    
    Tree thứ hai học phần sai đó: +15 triệu
        Còn sai: +5 triệu
    
    Tree thứ ba học tiếp: +4 triệu
=> Kết quả cuối: 100 + 15 + 4= 119 triệu
```
## AdaBoost (Boosting đời đầu)
```bash
Thuật toán Boosting nổi tiếng đầu tiên là: AdaBoost
    Ý tưởng:
        - Dữ liệu bị dự đoán sai sẽ được tăng trọng số.
        - Các mẫu khó sẽ được chú ý nhiều hơn ở vòng sau.
```
**Ex**
```bash
Mẫu A: dự đoán đúng → giảm trọng số
Mẫu B: dự đoán sa i→ tăng trọng số
=> Tree tiếp theo tập trung học mẫu B.
```
## Gradient Boosting (không phải là một mô hình cụ thể. Nó là một framework / kỹ thuật xây dựng mô hình ensemble method)
```bash


Công thức trực quan
Giả sử:
Giá thật = yDự đoán = ŷ
Mô hình ban đầu:
F0(x)
Sau cây đầu tiên:
F1(x) = F0(x) + Tree1(x)
Sau cây thứ hai:
F2(x) = F1(x) + Tree2(x)
...
Sau N cây:
FN(x)=F0(x)+Σ Tree_i(x)

Vậy XGBoost và LightGBM là gì?
Chúng đều là các triển khai của Gradient Boosting.
Gradient Boosting│├── GBM (bản gốc)│├── XGBoost│├── LightGBM│└── CatBoost
Có thể hình dung:
Gradient Boosting
là ý tưởng.
Còn:


XGBoost


LightGBM


CatBoost


là các phiên bản hiện thực hóa ý tưởng đó.
Giống như:
Neural Network
là ý tưởng.
Còn:


PyTorch


TensorFlow


là công cụ triển khai.

Random Forest có phải Gradient Boosting không?
Không.
Đây là hai họ thuật toán khác nhau.
Random Forest
Các cây hoạt động độc lập.
Tree1Tree2Tree3Tree4
Cuối cùng lấy trung bình:
Prediction=Average(Tree1, Tree2, Tree3, Tree4)

Gradient Boosting
Các cây phụ thuộc nhau.
Tree1↓ sửa lỗiTree2↓ sửa lỗiTree3↓ sửa lỗiTree4
Mỗi cây được tạo ra vì cây trước còn sai.

Cách nhớ nhanh


Decision Tree → một cây.


Random Forest → nhiều cây độc lập rồi lấy trung bình.


Gradient Boosting → nhiều cây nối tiếp nhau, cây sau sửa lỗi cây trước.

Gini Index (hay Gini Impurity) là một thước đo dùng trong Decision Tree để đánh giá một nút có "lẫn lộn" các loại dữ liệu hay không.

Ý tưởng rất đơn giản:

Nếu một nút chỉ chứa 1 loại dữ liệu → nút đó rất "sạch" → Gini = 0.
Nếu một nút chứa nhiều loại dữ liệu trộn lẫn → Gini lớn hơn.
Khi xây cây, thuật toán sẽ chọn cách chia làm cho các nút con sạch nhất có thể (Gini nhỏ nhất).
Ví dụ dễ hiểu

Giả sử bạn có một nút gồm 10 quả:

10 quả táo 🍎
0 quả cam 🍊

Nếu nhắm mắt bốc ngẫu nhiên một quả thì chắc chắn là táo.

=> Nút hoàn toàn thuần nhất.

Gini = 0

Bây giờ có:

5 táo 🍎
5 cam 🍊

Xác suất:

Táo = 0.5
Cam = 0.5

Đây là trạng thái lẫn lộn nhất vì bạn khó đoán được loại quả.

Gini = 0.5 (cao nhất với bài toán 2 lớp)

Công thức

Với k lớp:

Gini=1−∑p
i
2
	​


Trong đó:

p
i
	​

 là tỷ lệ của lớp i.

Ví dụ:

5 táo, 5 cam:

p
tao
	​

=0.5,p
cam
	​

=0.5
Gini=1−(0.5
2
+0.5
2
)
=1−(0.25+0.25)
=0.5
Decision Tree dùng Gini như thế nào?

Giả sử bạn muốn dự đoán khách hàng có mua sản phẩm hay không.

Có hai cách chia:

Cách chia A

Nhóm 1:

9 mua
1 không mua

Nhóm 2:

8 không mua
2 mua

Hai nhóm khá "sạch".

=> Gini thấp.

Cách chia B

Nhóm 1:

5 mua
5 không mua

Nhóm 2:

4 mua
6 không mua

Hai nhóm vẫn rất lẫn lộn.

=> Gini cao.

Thuật toán sẽ chọn Cách chia A vì sau khi chia, các nhóm con dễ phân loại hơn.

Trực giác quan trọng nhất

Bạn có thể hiểu Gini là:

"Nếu tôi chọn ngẫu nhiên một mẫu trong nút này, khả năng tôi gán nhầm nhãn cho nó là bao nhiêu?"

Gini = 0 → không thể nhầm.
Gini càng lớn → dữ liệu càng lẫn lộn.
Decision Tree luôn tìm cách chia để giảm Gini nhiều nhất.

Ví dụ nhanh:

Thành phần trong nút	Gini
100% Táo	0
90% Táo, 10% Cam	0.18
80% Táo, 20% Cam	0.32
50% Táo, 50% Cam	0.50

Nhìn bảng này có thể thấy: càng gần 50-50 thì Gini càng cao, vì dữ liệu càng khó phân biệt.
XGBoost / LightGBM / CatBoost → các phiên bản tối ưu của Gradient Boosting.


Nói ngắn gọn: Gradient Boosting là một thuật toán học tăng cường theo kiểu ensemble, không phải một mô hình cụ thể. Kết quả cuối cùng là một mô hình gồm nhiều cây quyết định được cộng lại với nhau.
```
```bash
Gradient Boosting là một loại Boosting khác. Nó không dùng trọng số mẫu như AdaBoost.
    Thay vào đó: Mỗi cây mới sẽ học phần lỗi (residual) của mô hình hiện tại.
```
**Ex**
```bash
Giả sử bạn muốn dự đoán giá nhà.

Bạn xây cây quyết định đầu tiên:
    Tree 1 Dự đoán:
        Giá thật    Dự đoán
        2 tỷ        1.8 tỷ
        3 tỷ        2.5 tỷ
        4 tỷ        4.2 tỷ
    -> Nó vẫn còn sai.
        
        Sai số:
            Giá thật    Dự đoán
            2 tỷ        1.8 tỷ      +0.23 tỷ
                        2.5 tỷ      +0.54 tỷ
                        4.2 tỷ      -0.2

    Gradient Boosting nói:
        - Đừng xây cây thứ hai để dự đoán giá nhà nữa.
        - Hãy xây cây thứ hai để học phần sai số của cây thứ nhất.


    Tree 2 học:
        +0.2
        +0.5
        -0.2
    
        Sau đó: Prediction = Tree1 + Tree2

    Vẫn còn sai? Lại xây Tree 3 học phần sai còn lại.
        Prediction= Tree1+ Tree2+ Tree3

    Cứ lặp đi lặp lại:
        Prediction =Tree1+ Tree2+ Tree3+ ...+ TreeN
        Mỗi cây mới sửa lỗi cho các cây trước.
        => Đó chính là ý tưởng của Boosting.
```
**Ex**
```bash
Giá nhà thật: 120

Tree 1 dự đoán: 100
    Residual: 120 - 100 = 20

Tree 2 học: 20
    Dự đoán mới: 100 + 20 = 120
```
**Tại sao gọi là Gradient?**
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
## Entropy (độ hỗn loạn)
```bash
Cho biết một tập dữ liệu có lẫn lộn hay không. (Khi chia dữ liệu theo thuộc tính A thì độ hỗn loạn mới là bao nhiêu)
```
**Formula**
```bash
Entropy(S) = -[p1.log2(p1) + p2.log2(p2) + … ]

- pi: phần trăm mẫu thuộc lớp i 
    + ví dụ: [‘no’, ‘no’, ‘yes’, ‘yes’, ‘yes’] thì p_no = 2/5). 
    + Nếu tập đã thuần (100% Yes) → entropy = 0 (không hỗn loạn).
    + Nếu chia đều (50% Yes - 50% No) → entropy = 1 (hỗn loạn tối đa).

EntropyA(S) = [(|Sv1| / S) * Entropy(Sv1) + (|Sv2| / S) * Entropy(Sv2) + ...]
    + Chia dữ liệu theo thuộc tính A → thành nhiều nhóm (ví dụ “Weather” → Sunny/Rain/Windy…)
    + Tính entropy của từng nhóm.
    + Lấy trung bình theo trọng số số lượng mẫu.
```
## Information Gain (độ tăng thông tin):
```bash
Sự giảm hỗn loạn khi chia theo thuộc tính. Thuộc tính có Information Gain cao nhất → chọn làm node.
```
**Formular**
```bash
Gain(S,A)=Entropy(S)−EntropyA(S)

- Gain = mức giảm độ hỗn loạn khi chia bằng A.
- A càng làm tập “thuần” hơn → Gain càng lớn → được chọn.
```
## Thuật toán ID3 (Iterative Dichotomiser 3)
```bash
Là thuật toán xây dựng cây quyết định (decision tree) bằng cách chọn thuộc tính “tốt nhất” để chia dữ liệu tại mỗi bước.
    Thuộc tính “tốt nhất” được chọn dựa trên việc giảm độ hỗn loạn (entropy) nhiều nhất → nghĩa là giúp dữ liệu trở nên “thuần” nhất có thể.
```
**Ex: Workflow**
```bash
Giả sử ta muốn dự đoán: Có đi chơi không?

Dữ liệu huấn luyện:
| Outlook  | Windy | Play |
| -------- | ----- | ---- |
| Sunny    | False | No   |
| Sunny    | True  | No   |
| Overcast | False | Yes  |
| Rain     | False | Yes  |
| Rain     | True  | No   |
| Overcast | True  | Yes  |
Trong đó:
- Outlook = Sunny, Overcast, Rain
- Windy = True, False
- Play = Yes hoặc No (label)
```
```bash
Step 1: Thử chia theo Outlook
    Tách dữ liệu:
        Sunny
            Outlook	Windy	Play
            Sunny	False	No
            Sunny	True	No

            Toàn bộ đều: No => Entropy: 0

        Overcast
            Outlook	Windy	Play
            Overcast	False	Yes
            Overcast	True	Yes

            Toàn bộ: Yes => Entropy: 0

        Rain
            Outlook	Windy	Play
            Rain	False	Yes
            Rain	True	No

            Entropy: 1
    
    Entropy sau khi chia: (2/6)*0 + (2/6)*0 +(2/6)*1 = 0.333
    
    Information Gain Với Outlook: Gain = 1 - 0.333 = 0.667

Bước 2: Thử chia theo Windy
    Windy=False
        Windy	Play
        False	No
        False	Yes
        False	Yes
        
        Entropy ≈ 0.918

    Windy=True
        Windy	Play
        True	No
        True	No
        True	Yes

        Entropy ≈ 0.918

    Entropy sau khi chia: (3/6)*0.918 + (3/6)*0.918 = 0.918
    Gain: 1 - 0.918 = 0.082

Bước 3: Chọn thuộc tính tốt nhất
    ID3 chọn: Outlook làm node gốc.

    Cây hiện tại
            Outlook
          /    |     \      
    Sunny Overcast  Rain
                    No    Yes     ?

Bước 4: Xử lý nhánh Rain
    Nhánh Rain vẫn chưa thuần:
    | Outlook | Windy | Play |
    | ------- | ----- | ---- |
    | Rain    | False | Yes  |
    | Rain    | True  | No   |

    Thuộc tính còn lại: Windy
    Chia tiếp:
        Rain
          |
         Windy
         /   \
        F     T
        Yes   No

    Cây cuối cùng
                Outlook
             /     |      \
         Sunny  Overcast  Rain
           No      Yes      |
                           Windy
                          /     \
                      False     True
                       Yes       No

Khi dự đoán
Ví dụ mẫu mới:
    Outlook = Rain
    Windy = False
Đi qua cây:
    Outlook = Rain
            ↓
    Windy = False
            ↓
    Play = Yes

Workflow của ID3
    Dataset
       |
       v
    Tính Entropy hiện tại
       |
       v
    Thử từng thuộc tính
       |
       v
    Tính Information Gain
       |
       v
    Chọn Gain lớn nhất
       |
       v
    Tạo node mới
       |
       v
    Chia dữ liệu thành các tập con
       |
       v
    Lặp lại trên từng tập con
       |
       v
    Dừng khi:
    - Tất cả mẫu cùng nhãn
    hoặc
    - Không còn thuộc tính
```
# Kiểm định giả thuyết (Hypothesis Testing)
```bash
Là cách dùng dữ liệu để quyết định một điều “đúng hay sai” có thật sự đáng tin không.

Hiểu đơn giản:
    Bạn có 1 “ý đoán” (giả thuyết), rồi bạn dùng dữ liệu để kiểm tra:
        “Có bằng chứng đủ mạnh để tin điều đó không?”

Luôn có 2 giả thuyết:
- H0 (giả thuyết gốc): “không có gì đặc biệt / không thay đổi”
- H1 (giả thuyết mới): “có thay đổi / có tác động”
```
**Ex**
```bash
🎯 Bạn muốn biết: “Uống cà phê có giúp tỉnh táo hơn không?”
    - H0: Cà phê không làm bạn tỉnh hơn
    - H1: Cà phê làm bạn tỉnh hơn

👉 Bạn thu thập dữ liệu (test nhiều người uống cà phê)

Sau đó:
    - Nếu kết quả đủ mạnh → bác bỏ H0 → tin H1
    - Nếu không đủ mạnh → giữ H0
```
# Evaluation (đánh giá)
## K-Fold Cross Validation
📌 Ý tưởng:

Chia dữ liệu thành K phần (folds)

Ví dụ K = 5:

Lần 1: train 1-4, test 5
Lần 2: train 1-3,5 test 4
…

👉 Lặp lại 5 lần → lấy trung bình kết quả

💡 Hiểu dễ:

“Không test 1 lần mà test nhiều lần cho chắc”

## Stratified K-Fold

👉 Giống K-Fold nhưng giữ tỷ lệ lớp giống nhau

📌 Ví dụ:

Dữ liệu:

90% class A
10% class B

Stratified K-Fold đảm bảo:

mỗi fold vẫn ~90/10
💡 Hiểu dễ:

“Chia đều để không bị lệch dữ liệu”

## TimeSeriesSplit

👉 Dùng cho dữ liệu theo thời gian

📌 Nguyên tắc:

❌ Không được dùng tương lai để dự đoán quá khứ

Ví dụ:
Train: tháng 1–3
Test: tháng 4

Sau đó:

Train: 1–4
Test: 5
💡 Hiểu dễ:

“Học quá khứ → đoán tương lai (không được nhìn trước)”

⚖️ So sánh nhanh:
Cách	Dùng cho	Ý tưởng
K-Fold	dữ liệu thường	chia đều nhiều lần
Stratified K-Fold	classification lệch lớp	giữ tỷ lệ class
TimeSeriesSplit	dữ liệu thời gian	không dùng tương lai
❓ Có phải hàm không?

👉 Trong thư viện (scikit-learn):
✔ đúng, chúng là class / function hỗ trợ

Ví dụ:

KFold()
StratifiedKFold()
TimeSeriesSplit()
# Ask
## thế phương sai cũng dùng để xem mức độ phân tán, độ lệch chuẩn cũng thế thì 2 cái này khác gì nhau
Đúng rồi! Bạn đã nhận ra một điểm rất quan trọng: Phương sai (Variance) và độ lệch chuẩn (Standard Deviation) đều đo lường mức độ phân tán của dữ liệu quanh giá trị trung bình.

Vậy tại sao chúng ta cần cả hai? Tại sao không dùng một cái là đủ?

Câu trả lời nằm ở cách biểu diễn mức độ phân tán và đơn vị đo lường của chúng.
1. Phương sai và độ lệch chuẩn khác nhau thế nào?
Về bản chất, độ lệch chuẩn chính là căn bậc hai của phương sai.
\[
\boxed{SD = \sqrt{Variance}}
\]
Và ngược lại:
\[
\boxed{Variance = SD^2}
\]
Cả hai đều được tính dựa trên khoảng cách giữa từng giá trị và giá trị trung bình.

Ví dụ, có tập dữ liệu:
\[
X = [10,20,30,40,50]
\]
Mean = 30.
Giá trị	Khoảng cách đến Mean	Bình phương khoảng cách
10	-20	400
20	-10	100
30	0	0
40	10	100
50	20	400
Phương sai mẫu:
\[
s^2 = \frac{400+100+0+100+400}{5-1}=250
\]
Độ lệch chuẩn mẫu:
\[
s = \sqrt{250} \approx 15.81
\]
Variance
250
Đơn vị bình phương
Standard Deviation
15.81
Cùng đơn vị với dữ liệu
Mối quan hệ giữa hai đại lượng
√250 = 15.81
2. Điểm khác biệt quan trọng nhất: Đơn vị đo lường
Đây chính là lý do chúng ta cần phân biệt hai đại lượng này.

Giả sử bạn đang đo mức tiêu thụ điện với đơn vị kWh.
- Mean có đơn vị: kWh.
- Standard Deviation có đơn vị: kWh.
- Variance có đơn vị: kWh².
Ví dụ:

Bạn có một hệ thống đo nhiệt độ:
- Variance = 100 °C².
- Standard Deviation = 10 °C.
Nếu nói nhiệt độ có độ lệch chuẩn 10°C, chúng ta dễ dàng hình dung mức độ biến động.

Nhưng nếu nói phương sai là 100°C² thì khó diễn giải hơn rất nhiều.

Vì vậy, độ lệch chuẩn thường trực quan và dễ giải thích hơn khi phân tích dữ liệu thực tế.
3. Vậy tại sao vẫn cần phương sai?
Nếu độ lệch chuẩn dễ hiểu hơn thì tại sao trong thống kê và Machine Learning vẫn sử dụng phương sai rất nhiều?

Có 3 lý do chính.

Lý do 1: Phương sai là nền tảng của nhiều phương pháp thống kê

Ví dụ:
- ANOVA (Analysis of Variance).
- PCA (Principal Component Analysis).
- Covariance (Hiệp phương sai).
- Gaussian Distribution (Phân phối chuẩn).
Đặc biệt trong PCA, chúng ta quan tâm đến phương sai để xác định những hướng dữ liệu có mức biến thiên lớn nhất.

Lý do 2: Bình phương giúp nhấn mạnh những sai lệch lớn

Giả sử có hai sai lệch:
- Sai lệch 2 → bình phương = 4.
- Sai lệch 10 → bình phương = 100.
Sai lệch 10 lớn gấp 5 lần sai lệch 2, nhưng bình phương của nó lớn gấp 25 lần.

Điều này khiến phương sai nhạy cảm với những giá trị nằm xa trung bình.

Lý do 3: Phương sai có tính chất toán học thuận tiện

Ví dụ, nếu hai biến ngẫu nhiên độc lập:
\[
Var(X+Y)=Var(X)+Var(Y)
\]
Trong khi đó, độ lệch chuẩn không thể cộng trực tiếp theo cách này:
\[
SD(X+Y) \neq SD(X)+SD(Y)
\]
Tính chất này khiến phương sai rất hữu ích trong việc xây dựng các mô hình xác suất và thống kê.
4. Khi nào nên sử dụng cái nào?
Mục đích	Nên sử dụng
Mô tả mức độ biến động dữ liệu	Std
Giải thích dữ liệu cho người khác	Std
So sánh độ phân tán giữa các nhóm cùng đơn vị	Std hoặc Variance
PCA	Variance
ANOVA	Variance
Phân tích xác suất, thống kê	Cả hai
Standardization	Std
5. Thử nghiệm trực tiếp bằng Pandas
Bạn có thể tự tính cả hai trên dataset Electricity Load Diagrams:
# Tính phương sai mẫuvariance = raw.var()# Tính độ lệch chuẩn mẫustd = raw.std()# Kiểm tra mối quan hệprint("Variance:")print(variance.head())print("\nStandard Deviation:")print(std.head())# Kiểm tra SD = sqrt(Variance)import numpy as npprint(    np.allclose(        std,        np.sqrt(variance)    ))
Kết quả cuối cùng sẽ là:
True
Vì mặc định cả var() và std() của Pandas đều sử dụng ddof=1.
6. Điều cần ghi nhớ
Hãy hình dung như thế này:
- Variance: Đo mức độ phân tán bằng bình phương khoảng cách đến trung bình. Rất hữu ích trong toán học và các thuật toán thống kê.
- Standard Deviation: Lấy căn bậc hai của phương sai để đưa kết quả về đơn vị ban đầu, giúp con người dễ hiểu và diễn giải.
Hai đại lượng không cạnh tranh với nhau mà bổ trợ cho nhau.

Một kiến thức tiếp theo rất đáng tìm hiểu là Covariance và Correlation. Chúng giúp bạn trả lời một câu hỏi khác: Không chỉ biết từng biến phân tán như thế nào, mà còn biết hai biến có xu hướng thay đổi cùng nhau hay ngược chiều nhau hay không. Đây là kiến thức đặc biệt hữu ích khi phân tích nhiều công tơ điện trong dataset của bạn.