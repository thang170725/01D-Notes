- [Transform (Nhóm biển đổi dữ liệu, cấu trúc dữ liệu)](#transform-nhóm-biển-đổi-dữ-liệu-cấu-trúc-dữ-liệu)
    - [.to\_datetime() (chuyển dữ liệu thành kiểu ngày giờ (datetime))](#to_datetime-chuyển-dữ-liệu-thành-kiểu-ngày-giờ-datetime)
    - [resample() (đổi tần suất thời gian)](#resample-đổi-tần-suất-thời-gian)
    - [pd.Timedelta()](#pdtimedelta)
---
## Display (Nhóm cung cấp thông tin)
### .dt
#### .month
df["date"].dt.month
#### .year
df["date"].dt.year
#### .weekday
df["date"].dt.weekday
### .dt.date (dùng để lấy phần ngày (date) từ cột datetime, bỏ giờ phút giây)
**Syn**
```bash
df["col"].dt.date
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "time": pd.to_datetime([
        "2024-01-10 08:30:00",
        "2024-01-10 14:45:00",
        "2024-01-11 09:15:00"
    ])
})

df["date_only"] = df["time"].dt.date

print(df)
#                  time   date_only
# 0 2024-01-10 08:30:00  2024-01-10
# 1 2024-01-10 14:45:00  2024-01-10
# 2 2024-01-11 09:15:00  2024-01-11
```
### .dt.hour
```bash
Lấy giờ
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "time": [
        "2024-05-01 08:30:00",
        "2024-05-02 14:45:00",
        "2024-05-03 21:15:00"
    ]
})

df["time"] = pd.to_datetime(df["time"])
df["hour"] = df["time"].dt.hour

print(df)
#                  time  hour
# 0 2024-05-01 08:30:00     8
# 1 2024-05-02 14:45:00    14
# 2 2024-05-03 21:15:00    21
```
### .dt.minute (Dùng để lấy ra phần phút (0–59) từ một cột có kiểu datetime)
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "thoi_gian": [
        "2026-06-17 08:15:30",
        "2026-06-17 12:45:10",
        "2026-06-17 21:05:50"
    ]
})

# Chuyển sang kiểu datetime
df["thoi_gian"] = pd.to_datetime(df["thoi_gian"])

# Lấy phút
df["phut"] = df["thoi_gian"].dt.minute

print(df)
#            thoi_gian  phut
# 0 2026-06-17 08:15:30    15
# 1 2026-06-17 12:45:10    45
# 2 2026-06-17 21:05:50     5
```
### .dt.day_name() (Lấy tên thứ)
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "time": [
        "2024-05-01 08:30:00",
        "2024-05-02 14:45:00",
        "2024-05-03 21:15:00"
    ]
})

df["time"] = pd.to_datetime(df["time"])
df["day_name"] = df["time"].dt.day_name()

print(df)
#                  time   day_name
# 0 2024-05-01 08:30:00  Wednesday
# 1 2024-05-02 14:45:00   Thursday
# 2 2024-05-03 21:15:00     Friday
```
### .dt.dayofweek (Lấy số thứ trong tuần)
**Syn**
```bash
df["time"].dt.dayofweek

- Output:
    + Monday    = 0
    + Tuesday   = 1
    + Wednesday = 2
    + Thursday  = 3
    + Friday    = 4
    + Saturday  = 5
    + Sunday    = 6
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "time": [
        "2024-05-01 08:30:00",
        "2024-05-02 14:45:00",
        "2024-05-03 21:15:00"
    ]
})

df["time"] = pd.to_datetime(df["time"])
df["day_num"] = df["time"].dt.dayofweek

print(df)
#                  time  day_num
# 0 2024-05-01 08:30:00        2
# 1 2024-05-02 14:45:00        3
# 2 2024-05-03 21:15:00        4
```
# Transform (Nhóm biển đổi dữ liệu, cấu trúc dữ liệu)
### .to_datetime() (chuyển dữ liệu thành kiểu ngày giờ (datetime))
```bash
- Rất hay dùng khi cột ngày đang là string: "2024-01-15"
    + chuyển thành datetime để:
        - lọc theo ngày
        - resample time series
        - trích xuất năm/tháng/ngày
        - vẽ time series
        - forecast
```
**Syn**
```bash
pd.to_datetime(
    arg,
    format=None,
    errors='raise',
    dayfirst=False
)

- Input: 
    + arg           : Dữ liệu đầu vào (string, list, series, cột dataframe)
    + format        : Định dạng ngày, ví dụ "%Y-%m-%d"
        | `%Y` | năm 4 số |
        | `%m` | tháng    |
        | `%d` | ngày     |
        | `%H` | giờ      |
        | `%M` | phút     |
        | `%S` | giây     |
    + error         : Xử lý lỗi, sai thì thành NaT
    + dayfirst=True : Cho định dạng kiểu 15/01/2024
```
**Ex1: chuyển cột dataframe**
```python
df = pd.DataFrame({"date":["2024-01-01", "2024-01-02"]})

df["date"] = pd.to_datetime(df["date"])

# print(df)

#         date
# 0 2024-01-01
# 1 2024-01-02
```
**Ex2: Có format**
```python
print(pd.to_datetime(
    "26-04-2026",
    format="%d-%m-%Y"
)) # 2026-04-26
```
### resample() (đổi tần suất thời gian)
```bash
Giống groupby cho thời gian
```
**Syn**
```bash
df.resample(rule).mean()

- Input:
    + rule:
        - "D": ngày
        - "H" giờ
        - "W" tuần
        - "M" tháng
    + closed=str: quyết định lấy những dòng nào
        - "right": Có nghĩa là lấy dữ liệu theo khoảng(00:00, 01:00]
    + label=str: quyết định đặt tên cho dòng kết quả
        - "right": dòng kết quả được đặt thời gian là 01:00.
        - "left": Thì dòng kết quả được đặt thời gian là 00:00.
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame(
    {
      "load":[10,20,30,40]
    },
    index=pd.date_range(
       "2024-01-01",
       periods=4,
       freq="H"
    )
)

print(df)
#                      load
# 2024-01-01 00:00      10
# 2024-01-01 01:00      20
# 2024-01-01 02:00      30
# 2024-01-01 03:00      40

df.resample("2H").sum()
#                      load
# 00:00                30
# 02:00                70
```
### pd.Timedelta()
```bash
- pd.Timedelta trong pandas rất giống timedelta của module datetime, nhưng được tối ưu để làm việc với:
    + Series
    + DataFrame
    + Timestamp
    + vectorized operation trong pandas.
```
**Syn**
```bash
pd.Timedelta(
    days=1,
    hours=2,
    minutes=30,
    seconds=, # giây
    milliseconds=, # mili giây
    microseconds=, # micro giây
    weeks=, # tuần
)
```
**Ex1**
```python
import pandas as pd

delta = pd.Timedelta(hours=1)
print(delta) # 01:00:00
```
**Ex2: có thể parse string, Đây là điểm mạnh của pandas**
```python
import pandas as pd

print(pd.Timedelta("1D"))
print(pd.Timedelta("2H"))
print(pd.Timedelta("30min"))
# 1 days 00:00:00
# 0 days 02:00:00
# 0 days 00:30:00
```
