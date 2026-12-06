- [.describe() (mô tả dữ liệu)](#describe-mô-tả-dữ-liệu)
---
## .head() (hiển thị n dòng đầu)
**Ex**
```python
import pandas as pd

df = pd.read_csv('data.csv')

print(df.head(10)) # lấy ra 10 dòng dầu tiên
print(df.head()) # tự động lấy ra 5 dòng đầu tiên (mặc địch)

#    Duration  Pulse  Maxpulse  Calories
# 0        60    110       130     409.1
# 1        60    117       145     479.0
# 2        60    103       135     340.0
# 3        45    109       175     282.4
# 4        45    117       148     406.0
# 5        60    102       127     300.5
# 6        60    110       136     374.0
# 7        45    104       134     253.3
# 8        30    109       133     195.1
# 9        60     98       124     269.0
#    Duration  Pulse  Maxpulse  Calories
# 0        60    110       130     409.1
# 1        60    117       145     479.0
# 2        60    103       135     340.0
# 3        45    109       175     282.4
# 4        45    117       148     406.0
```
## .shape (Trả về số lượng hàng cột có trong dataFrame)
**Ex**
```python
print(df.shape)
```
# .describe() (mô tả dữ liệu)
**Ex**
```python
df = pd.DataFrame({    
    'name': ['thinh', 'thang', 'tu', 'thang', 'thinh'],    
    'age': [18,None,21,20,18]
})
#         age
# count   4.00
# mean   19.25 -> trung bình: (18 + 21 + 20 + 18) / 4
# std     1.50 -> độ lệch chuẩn (mức độ phân tán)
# min    18.00 -> giá trị nhỏ nhất
# 25%    18.00 -> Q1 (phần tư thứ 1)
# 50%    19.00 -> median (trung vị)
# 75%    20.25 -> Q3
# max    21.00 -> giá trị lớn nhất
```