- [Decision Tree](#decision-tree)
- [Random Forest](#random-forest)
- [CatBoost](#catboost)
---
# Decision Tree
```bash
- Decision Tree (ví dụ: CART) là một cây duy nhất chia dữ liệu theo rule.
- Ưu điểm
    + Rất dễ hiểu và dễ giải thích
    + Trực quan (có thể vẽ cây)
    + Chạy nhanh
Phù hợp khi:
    + Dataset nhỏ
    + Cần explainability cao (y tế, tài chính, luật)
    + Prototype nhanh
    + Nhược điểm
    + Dễ overfit
    + Độ chính xác thường thấp hơn ensemble methods
    + Nhạy với nhiễu
```
# Random Forest
```bash
Random Forest là bagging ensemble:
    + Train nhiều cây độc lập song song
    + Mỗi cây dùng bootstrap sample
    + Random subset features mỗi split
    + Kết quả = average / majority vote
    → Mục tiêu: giảm variance
Random Forest tốt cho:
    1. Dataset nhỏ – vừa
    2. Data noisy: RF trung bình hóa → ổn định hơn
    3. Muốn model ổn định, ít tuning
        RF: Chỉ cần chỉnh n_estimators. Ít nhạy hyperparameter
    4. Cần train nhanh & song song
        RF tận dụng multi-core rất tốt.
```


# CatBoost
CatBoost là gì?

CatBoost là thư viện gradient boosting do Yandex phát triển, đặc biệt mạnh khi:

Có nhiều categorical feature

Không muốn encoding thủ công

Dataset không quá lớn

🎯 CatBoost khác XGBoost & LightGBM ở đâu?

Nó giải quyết 2 vấn đề lớn của boosting:

1️⃣ Xử lý categorical thông minh

Trong:

XGBoost

LightGBM

Bạn thường phải:

One-hot encoding

Target encoding

Hoặc label encoding

CatBoost:

Encode nội bộ bằng kỹ thuật ordered target encoding

Giảm leakage

Ít overfit hơn

👉 Nếu dataset bạn có nhiều cột dạng category → CatBoost rất đáng thử.

2️⃣ Ít overfit hơn trong dataset nhỏ – vừa

Với 10k sample:

LightGBM (leaf-wise) có thể hơi aggressive

XGBoost ổn định

CatBoost thường khá “smooth”

📊 So sánh nhanh cho dataset 10k tabular
	XGBoost	LightGBM	CatBoost
Ổn định	✅	⚠️	✅
Tốc độ	Trung bình	Nhanh	Trung bình
Categorical	Cần encode	Cần encode	⭐ Tốt nhất
Dễ tuning	Trung bình	Khó hơn	Dễ
Overfit	Trung bình	Dễ hơn	Thấp