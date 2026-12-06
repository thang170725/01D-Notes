- [.quantile() (dùng để tính phân vị Quantile của dữ liệu)](#quantile-dùng-để-tính-phân-vị-quantile-của-dữ-liệu)
- [.round() (làm tròn sau dấu thập phân)](#round-làm-tròn-sau-dấu-thập-phân)
---
# .quantile() (dùng để tính phân vị Quantile của dữ liệu)
**Quantile giúp ích gì trong Data Science?**
```bash
Có 4 ứng dụng quan trọng:
    1. Hiểu phân phối dữ liệu: Biết dữ liệu tập trung ở vùng nào, phân tán ra sao.
    2. Phát hiện Outlier
    3. Chia dữ liệu thành các nhóm
    4. Phân tích dữ liệu mất cân bằng hoặc nhiều giá trị 0
```
**Ex: Giả sử bạn có điểm thi của 10 sinh viên**
```py
import pandas as pd

scores = pd.Series([10, 20, 30, 40, 50, 60, 70, 80, 90, 100])
print(scores.quantile(0.25)) # 32.5
print(scores.quantile(0.50)) # 55.0
print(scores.quantile(0.75)) # 77.5
```
# .round() (làm tròn sau dấu thập phân)
```python
df = pd.DataFrame({
    "A": [1.2345, 2.3456],
    "B": [3.4567, 4.5678]
})

df = df.round(2)
#       A     B
# 0  1.23  3.46
# 1  2.35  4.57
```