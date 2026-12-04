- [File (Nhóm xử lý file)](#file-nhóm-xử-lý-file)
  - [Read (Nhóm lấy dữ liệu)](#read-nhóm-lấy-dữ-liệu)
    - [.read\_csv() (lấy dữ liệu từ file)](#read_csv-lấy-dữ-liệu-từ-file)
  - [Ask](#ask)
    - [sao file txt mà vãn dùng được read\_csv trong pandas?](#sao-file-txt-mà-vãn-dùng-được-read_csv-trong-pandas)
- [SQL (Nhóm xử lý sql)](#sql-nhóm-xử-lý-sql)
  - [Read (Nhóm đọc, lấy thông tin)](#read-nhóm-đọc-lấy-thông-tin)
    - [pd.read\_sql()](#pdread_sql)
  - [Write (Nhóm ghi dữ liệu)](#write-nhóm-ghi-dữ-liệu)
    - [DataFrame.to\_sql()](#dataframeto_sql)
- [set\_option](#set_option)
- [Series (Cấu trúc dữ liệu 1 chiều)](#series-cấu-trúc-dữ-liệu-1-chiều)
- [DataFrame (tao dữ liêụ 2 chiều dạng bảng)](#dataframe-tao-dữ-liêụ-2-chiều-dạng-bảng)
- [Display (Nhóm cung cấp thông tin)](#display-nhóm-cung-cấp-thông-tin)
  - [.head()](#head)
  - [.shape](#shape)
  - [.columns (Lấy danh sách tên các cột của dataframe)](#columns-lấy-danh-sách-tên-các-cột-của-dataframe)
  - [.tail()](#tail)
  - [.value\_counts() (đếm tần suât xuất hiện của các các giá trị trong một Series hoặc cột Dataframe)](#value_counts-đếm-tần-suât-xuất-hiện-của-các-các-giá-trị-trong-một-series-hoặc-cột-dataframe)
  - [pd.options.display.max\_rows](#pdoptionsdisplaymax_rows)
  - [unique() (Dùng để lấy các giá trị không trùng lặp trong một Series/cột)](#unique-dùng-để-lấy-các-giá-trị-không-trùng-lặp-trong-một-seriescột)
  - [.nunique() (Để đếm tổng số lượng các giá trị khác nhau trong một cột nào đó)](#nunique-để-đếm-tổng-số-lượng-các-giá-trị-khác-nhau-trong-một-cột-nào-đó)
  - [.index()](#index)
  - [.info() (xem nhanh cấu trúc tổng quan của dữ liệu)](#info-xem-nhanh-cấu-trúc-tổng-quan-của-dữ-liệu)
  - [.describe() (mô tả dữ liệu)](#describe-mô-tả-dữ-liệu)
  - [.dtype (Xem kiểu dữ liệu 1 series)](#dtype-xem-kiểu-dữ-liệu-1-series)
  - [.dtypes (Xem kiểu dữ liệu của tất cả các cột bằng)](#dtypes-xem-kiểu-dữ-liệu-của-tất-cả-các-cột-bằng)
  - [.isin() (kiểm tra một giá trị có nằm trong một danh sách/tập hợp giá trị hay không)](#isin-kiểm-tra-một-giá-trị-có-nằm-trong-một-danh-sáchtập-hợp-giá-trị-hay-không)
  - [.empty (kiểm tra xem một DataFrame hoặc Series có rỗng hay không)](#empty-kiểm-tra-xem-một-dataframe-hoặc-series-có-rỗng-hay-không)
- [Tạo thêm cột mới trong dataframe](#tạo-thêm-cột-mới-trong-dataframe)
  - [pd.notnull()](#pdnotnull)
  - [.isna() (tìm giá trị NaN trong một cột dữ liệu, thường để lọc data)](#isna-tìm-giá-trị-nan-trong-một-cột-dữ-liệu-thường-để-lọc-data)
  - [.isnull()](#isnull)
- [Search (nhóm tìm kiếm, lọc)](#search-nhóm-tìm-kiếm-lọc)
  - [\[\]](#)
  - [loc (Chọn theo nhãn hoặc theo điều kiện)](#loc-chọn-theo-nhãn-hoặc-theo-điều-kiện)
  - [iloc (integer location) (dùng để truy cập dữ liệu theo vị trí chỉ số)](#iloc-integer-location-dùng-để-truy-cập-dữ-liệu-theo-vị-trí-chỉ-số)
  - [.notna()](#notna)
  - [.where()](#where)
  - [.sample() (Lấy mẫu ngẫu nhiên)](#sample-lấy-mẫu-ngẫu-nhiên)
- [Process (thao tác xử lý)](#process-thao-tác-xử-lý)
  - [Basic Process (xử lý dữ liệu cơ bản)](#basic-process-xử-lý-dữ-liệu-cơ-bản)
    - [.drop() \& .dropna()](#drop--dropna)
  - [Duplicate Process (xử lý dữ liệu trùng)](#duplicate-process-xử-lý-dữ-liệu-trùng)
    - [.duplicated() (Để phát hiện dòng trùng lặp trong DataFrame)](#duplicated-để-phát-hiện-dòng-trùng-lặp-trong-dataframe)
    - [.drop\_duplicates() (xóa dòng trùng)](#drop_duplicates-xóa-dòng-trùng)
  - [.apply() (Áp dụng function lên Series hoặc DataFrame)](#apply-áp-dụng-function-lên-series-hoặc-dataframe)
  - [.map()](#map)
  - [replace() (Thay thế giá trị cũ bằng giá trị mới trong Series hoặc DataFrame)](#replace-thay-thế-giá-trị-cũ-bằng-giá-trị-mới-trong-series-hoặc-dataframe)
- [Time (Nhóm xử lý ngày giờ)](#time-nhóm-xử-lý-ngày-giờ)
  - [Display (Nhóm cung cấp thông tin)](#display-nhóm-cung-cấp-thông-tin-1)
    - [.dt](#dt)
      - [.month](#month)
      - [.year](#year)
      - [.weekday](#weekday)
    - [.dt.date (dùng để lấy phần ngày (date) từ cột datetime, bỏ giờ phút giây)](#dtdate-dùng-để-lấy-phần-ngày-date-từ-cột-datetime-bỏ-giờ-phút-giây)
    - [.dt.hour](#dthour)
    - [.dt.minute (Dùng để lấy ra phần phút (0–59) từ một cột có kiểu datetime)](#dtminute-dùng-để-lấy-ra-phần-phút-059-từ-một-cột-có-kiểu-datetime)
    - [.dt.day\_name() (Lấy tên thứ)](#dtday_name-lấy-tên-thứ)
    - [.dt.dayofweek (Lấy số thứ trong tuần)](#dtdayofweek-lấy-số-thứ-trong-tuần)
  - [Transform (Nhóm biển đổi dữ liệu, cấu trúc dữ liệu)](#transform-nhóm-biển-đổi-dữ-liệu-cấu-trúc-dữ-liệu)
    - [.to\_datetime() (chuyển dữ liệu thành kiểu ngày giờ (datetime))](#to_datetime-chuyển-dữ-liệu-thành-kiểu-ngày-giờ-datetime)
    - [resample() (đổi tần suất thời gian)](#resample-đổi-tần-suất-thời-gian)
    - [pd.Timedelta()](#pdtimedelta)
- [Compare Function (Nhóm chức năng so sánh)](#compare-function-nhóm-chức-năng-so-sánh)
  - [.eq() (dùng để so sánh bằng == giữa các phần tử)](#eq-dùng-để-so-sánh-bằng--giữa-các-phần-tử)
- [shift() — lấy giá trị trong quá khứ (lag)](#shift--lấy-giá-trị-trong-quá-khứ-lag)
- [rolling() (cửa sổ trượt)](#rolling-cửa-sổ-trượt)
- [autocorrelation\_plot()](#autocorrelation_plot)
- [.agg() (Cho phép áp dụng nhiều hàm cùng lúc)](#agg-cho-phép-áp-dụng-nhiều-hàm-cùng-lúc)
- [.count() (Đếm số giá trị không null)](#count-đếm-số-giá-trị-không-null)
- [.applymap() (Áp dụng lên từng phần tử DataFrame)](#applymap-áp-dụng-lên-từng-phần-tử-dataframe)
- [str](#str)
  - [.contains()](#contains)
  - [.lower()](#lower)
  - [.upper()](#upper)
  - [.strip() (Xóa khoảng trắng)](#strip-xóa-khoảng-trắng)
  - [.replace()](#replace)
  - [.split()](#split)
  - [.extract()](#extract)
  - [cut() (Chia khoảng theo ngưỡng)](#cut-chia-khoảng-theo-ngưỡng)
- [.fillna()](#fillna)
- [.interpolate() (Nội suy)](#interpolate-nội-suy)
- [.rank() (Xếp hạng)](#rank-xếp-hạng)
- [.nlargest() (Top N)](#nlargest-top-n)
- [.nsmallest() (Bottom N)](#nsmallest-bottom-n)
- [stack()](#stack)
- [unstack() (chuyển một cấp của Index thành cột pivot dữ liệu)](#unstack-chuyển-một-cấp-của-index-thành-cột-pivot-dữ-liệu)
  - [.eval() (Đánh giá biểu thức)](#eval-đánh-giá-biểu-thức)
  - [.format()](#format)
- [.sum() (tính tổng)](#sum-tính-tổng)
- [.cumsum() (cumulative sum) (Là tổng tích lũy / cộng dồn)](#cumsum-cumulative-sum-là-tổng-tích-lũy--cộng-dồn)
- [.mean() (Dùng để tính giá trị trung bình)](#mean-dùng-để-tính-giá-trị-trung-bình)
- [.median() (Trung vị)](#median-trung-vị)
- [.std() (Độ lệch chuẩn)](#std-độ-lệch-chuẩn)
- [.var() (Phương sai)](#var-phương-sai)
- [.quantile() (Lấy percentile)](#quantile-lấy-percentile)
- [.round() (làm tròn sau dấu thập phân)](#round-làm-tròn-sau-dấu-thập-phân)
- [ewm() (Trung bình động có trọng số)](#ewm-trung-bình-động-có-trọng-số)
- [.expanding() (Tính từ đầu đến hiện tại)](#expanding-tính-từ-đầu-đến-hiện-tại)
- [.pct\_change() (Tính phần trăm thay đổi)](#pct_change-tính-phần-trăm-thay-đổi)
- [.diff() (Sai phân)](#diff-sai-phân)
---
# File (Nhóm xử lý file)
## Read (Nhóm lấy dữ liệu)
### .read_csv() (lấy dữ liệu từ file)
```bash
Nó đọc delimited text files (file văn bản có cột ngăn cách bằng ký tự phân tách)

ví dụ:
    + .csv → phân tách bởi dấu phẩy ,
    + .tsv → phân tách bởi tab \t
    + .txt → có thể phân tách bởi ;, |, tab,... miễn là chỉ rõ sep=...
```
**Syn**
```bash
import pandas as pd

li = pd.read_csv(
    "danhSach.csv", 
    header=0,
    name['id', 'fullname']
    sep=',',
    decimal=','
    index=[], 
    encoding=’utf-8’,
    dtype=str,
    na_values=["", "NULL", "None"],
    parse_dates=[0]
) # dữ liệu hiển thị dưới dạng dataframe

- Input:
    + header=           : chỉ định dòng nào trong file được dùng làm tiêu đề cột. 0 là mặc định
    + name=             : cho phép tự định nghĩa tên cột
    + sep=';'           : Phân cách
    + decimal=','       : Nói cho Pandas dấu "," là dấu thập phân
    + parse_dates=[0]   : Bảo Pandas cột số 0 (cột đầu tiên) hãy chuyển thành kiểu ngày giờ.
    + low_memory=False: Hạn chế Pandas suy luận kiểu dữ liệu theo từng phần nhỏ của file, giúp việc xác định kiểu dữ liệu nhất quán hơn
    + index_col=int : dùng để chỉ định cột nào được sử dụng làm chỉ mục của DataFrame thay vì tạo index mặc định từ 0, 1, 2, 3....
```
## Ask
### sao file txt mà vãn dùng được read_csv trong pandas?
```bash
Vì pandas.read_csv() không bắt buộc file phải có đuôi .csv nhé. Nó có thể đọc cả file .txt, miễn là nội dung bên trong có cấu trúc dữ liệu dạng bảng và được phân tách bằng ký tự phù hợp.
```
**Ex: Ví dụ file TXT**
*Giả sử bạn có file data.txt*
```txt
name,age,salary
An,25,1000
Binh,30,1500
Cuong,28,2000
```
```py

import pandas as pd

df = pd.read_csv("data.txt")
print(df)

Kết quả:

name

age

salary

An

25

1000

Binh

30

1500

Cuong

28

2000

1. Nếu file TXT sử dụng dấu phân cách khác
Ví dụ dữ liệu phân cách bằng dấu cách:

name age salary
An 25 1000
Binh 30 1500
Đọc bằng:

df = pd.read_csv("data.txt", sep=r"\s+")

Nếu phân cách bằng dấu ;:

df = pd.read_csv("data.txt", sep=";")

Nếu phân cách bằng dấu tab:

df = pd.read_csv("data.txt", sep="\t")

3. Vậy tại sao lại có tên read_csv()?
CSV là viết tắt của Comma-Separated Values (các giá trị được phân tách bằng dấu phẩy).

Tuy nhiên, read_csv() thực chất là hàm đọc dữ liệu dạng bảng có cấu trúc phân tách, chứ không kiểm tra bắt buộc phần mở rộng file phải là .csv.

Ghi nhớ:

.csv, .txt là phần mở rộng của file.

sep quy định ký tự phân cách dữ liệu.

Nội dung và cấu trúc dữ liệu mới quyết định cách đọc bằng Pandas.

Bạn có thể dùng pd.read_csv("file.txt", sep=None, engine="python") để Pandas thử tự nhận diện dấu phân cách khi chưa biết dữ liệu sử dụng ký tự nào.
## Write (Nhóm ghi dữ liệu)
### .to_csv() (Ghi dữ liệu vào file csv)
**Syn**
```bash
df.to_csv(
    "file.csv",
    index=True
)

- Input:
    + index: Có ghi cột index của DataFrame ra file CSV hay không.
```
# SQL (Nhóm xử lý sql)
## Read (Nhóm đọc, lấy thông tin)
### pd.read_sql()
```bash
- pandas.read_sql dùng để chạy SQL và trả kết quả về DataFrame.
- Nó là cầu nối giữa:
    + SQL (MariaDB / MySQL / PostgreSQL…)
    + Pandas (DataFrame)
- Rất hay dùng cho:
    + Data analysis
    + Report
    + ETL
    + Export CSV / Excel
    + Test nhanh DB
- read_sql:
    + Mở connection
    + Execute
    + Fetch all
    + Build DataFrame
```
**Khi nào NÊN dùng read_sql?**
```bash
- NÊN:
    + Làm data analysis
    + Tool admin
    + Export dữ liệu
    + Notebook / script
    + Báo cáo
KHÔNG NÊN:
    + API backend realtime
    + CRUD business logic
    + Query lớn streaming (vì load hết vào RAM)
```
**So sánh read_sql vs SQLAlchemy Core**
```bash
Tiêu chí	    read_sql	Core
Output	        DataFrame	Row / Mapping
Hiệu năng	    Trung bình	Cao
Memory	        Load all	Có thể stream
Dùng cho API	❌	        ✅
Dùng cho report	✅	        ⚠️
```
**Syn**
```bash
pandas.read_sql(
    sql,
    con,
    params=None,
    index_col=None,
    parse_dates=None
)

- sql	        : Câu SQL string hoặc SQLAlchemy Select
- con	        : DB connection / engine
- params	    : Bind parameter
- index_col	    : Cột làm index
- parse_dates	: Parse cột ngày
```
**Ex1: Dùng SQL STRING (đơn giản nhất)**
```python
import pandas as pd

query = """
SELECT id, name, city
FROM districts
LIMIT 10
"""

df = pd.read_sql(query, con=engine)

print(df)

#    id        name      city
# 0   1     District A   Hanoi
# 1   2     District B   Hanoi
...

```
**Ex2: Bind parameter (RẤT QUAN TRỌNG)**
```python
query = """
SELECT id, name
FROM districts
WHERE city = %(city)s
LIMIT %(limit)s
"""

df = pd.read_sql(
    query,
    con=engine,
    params={
        "city": "Hanoi",
        "limit": 5
    }
)

# An toàn
```
**Ex3: Dùng SQLAlchemy Table + select (chuẩn hơn)**
```python
from sqlalchemy import select
import pandas as pd

districts = table_factory.get("districts")

stmt = (
    select(
        districts.c.id,
        districts.c.name,
        districts.c.city
    )
    .limit(10)
)

df = pd.read_sql(stmt, con=engine)

print(df.head())


# read_sql nhận trực tiếp Select object
# Không cần convert sang string
```
## Write (Nhóm ghi dữ liệu)
### DataFrame.to_sql()
```bash
- to_sql dùng để:
    + Tạo bảng mới trong database từ DataFrame
    + Hoặc ghi thêm / ghi đè dữ liệu vào bảng đã có
    + Tự động ánh xạ kiểu dữ liệu Pandas → SQL
    + Thường dùng trong:
ETL (Extract – Transform – Load)
    + Data analysis
    + Machine learning pipeline
    + Báo cáo, dashboard
```
**Syn**
```bash
DataFrame.to_sql(
    name,
    con,
    if_exists='fail',
    index=True,
    index_label=None
)

- name	    : Tên bảng SQL
- con	    : Kết nối database (SQLAlchemy engine hoặc connection)
- if_exists	: Cách xử lý nếu bảng đã tồn tại. if_exists có 3 giá trị:
    + 'fail' → báo lỗi (mặc định)
    + 'replace' → xóa bảng cũ, tạo lại
    + 'append' → ghi thêm dữ liệu
- index 	: Có ghi index của DataFrame vào DB không
```
**Ex1: SQLite – đơn giản nhất**
```python
# Bước 1: Tạo DataFrame
import pandas as pd

df = pd.DataFrame({
    "id": [1, 2, 3],
    "name": ["An", "Bình", "Chi"],
    "age": [20, 21, 22]
})

# Bước 2: Kết nối database (SQLite)
from sqlalchemy import create_engine

engine = create_engine("sqlite:///students.db") # File students.db sẽ được tạo nếu chưa tồn tại.

# Bước 3: Ghi DataFrame vào SQL bằng to_sql
df.to_sql(
    name="students",
    con=engine,
    if_exists="replace",
    index=False
)

# Bảng students được tạo: SELECT * FROM students;
```
# set_option
import pandas as pd

pd.set_option("display.max_columns", None)
pd.set_option("display.expand_frame_repr", False)

df = pd.read_csv("data.csv", index_col=0)

display(df)
Vì None và False là hai giá trị đặc biệt trong Python, dùng để điều khiển cách Pandas hiển thị dữ liệu.
1. None là gì?
pd.set_option("display.max_columns", None)



- None nghĩa là không giới hạn.
- Pandas mặc định giới hạn số cột được hiển thị.
- Đặt None nghĩa là yêu cầu hiển thị tất cả các cột.
Ví dụ:
- display.max_columns = 10: Hiển thị tối đa 10 cột.
- display.max_columns = 50: Hiển thị tối đa 50 cột.
- display.max_columns = None: Hiển thị tất cả cột.
2. False là gì?
pd.set_option("display.expand_frame_repr", False)



- True: Cho phép Pandas chia DataFrame thành nhiều khối khi quá rộng.
- False: Không chia thành nhiều khối, cố gắng hiển thị trên một dòng dài.
3. Phân biệt nhanh
Giá trị	Ý nghĩa
True	Bật
False	Tắt
None	Không có giá trị / không giới hạn (tùy tham số)

Bạn chỉ cần nhớ:
pd.set_option("display.max_columns", None)pd.set_option("display.expand_frame_repr", False)



Hai cấu hình này giúp DataFrame hiển thị đủ cột và không chủ động chia thành nhiều khối. Bạn có thể thử đổi False thành True để quan sát sự khác biệt.
# Series (Cấu trúc dữ liệu 1 chiều)
**Ex**
```python
s = pd.Series([0,1,2,3], index=["a","b","c","d"])

# a    0
# b    1
# c    2
# d    3
# dtype: int64
```
# DataFrame (tao dữ liêụ 2 chiều dạng bảng)
**Syn: DataFrame**
```bash
df = pd.DataFrame(
    data, 
    index=None, 
    columns=None, 
    dtype=None, 
    copy=False
)

- Input:
    + data=dict, list, numpy array, … : Dữ liệu gốc tạo nên bảng.
    + index=list|array: Nhãn cho các dòng, mặc định là 0,1,2, …
    + columns=list|array: Tên cho các cột (nếu không sẽ tự động lấy từ data).
    + dtype: Ép kiểu dữ liệu cho toàn bộ bảng.
    + copy=bool: Nếu True tạo bản sao của dữ liệu gốc.
```
**Ex1: DataFrame**
```python
data = {
        "fullName": ["John", "Duo", "Chicago"],
        "address": ["New York", "Hanoi", "Tokyo"]
}
li = pd.DataFrame(data)
print(li)

#    fullName   address
# 0     John  New York
# 1      Duo     Hanoi
# 2  Chicago     Tokyo
```
**Ex2: list of dict**
```python
import pandas as pd

data = [
    {
        "fullName": "John",
        "address": "New York",
        "age": 12
    },
    {
        "fullName": "Duo",
        "address": "Hanoi",
        "age": 13
    },
    {
        "fullName": "Chicago",
        "address": "Tokyo",
        "age": 14
    }
]

df = pd.DataFrame(data)
print(df)
#   fullName   address  age
# 0     John  New York   12
# 1      Duo     Hanoi   13
# 2  Chicago     Tokyo   14
```
**Ex: Tạo tên cột cho dataframe**
```python
import pandas as pd

data = [[1,2,3,4,5]] # 1 dòng, 5 cột

df = pd.DataFrame(
    data,
    columns=['1','2','3','4','5']
)
print(df)

#    1  2  3  4  5
# 0  1  2  3  4  5
```
# Display (Nhóm cung cấp thông tin)
## .head()
```bash
- Một trong những phương pháp được sử dụng nhiều nhất để có được cái nhìn tổng quan nhanh về DataFrame là phương pháp head().
- head() trả về các tiêu đề và số lượng hàng được chỉ định, bắt đầu từ trên cùng hoặc lấy ra n dòng đầu tiên.
```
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
## .shape
```bash
- Trả về số lượng hàng cột có trong dataFrame
```
**Ex**
```python
print(df.shape)
```
## .columns (Lấy danh sách tên các cột của dataframe)
```bash
Dùng để:
    + xem danh sách tên cột
    + đổi tên cột
```
**Ex** 
```python
import pandas as pd

df = pd.DataFrame({
    "name": ['thang', 'minh'],
    "age": [12, 13],
    "address": ["hanoi", "hcm"]
})

cols = df.columns
print(cols) # Index(['name', 'age', 'address'], dtype='object')
```
## .tail()
```bash
Để xem các hàng cuối cùng cùng của DataFrame. Trả về tiêu đề và số lượng hàng được chỉ định bắt đầu từ dưới cùng.
```
**Syn**
```bash
df.tail(n)

- Input:
    + n: số dòng muốn lấy từ cuối lên. Nếu không truyền n, mặc định là 5
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "Tên": ["A","B","C","D","E","F"],
    "Điểm": [7,8,9,6,10,5]
})

print(df)
#   Tên  Điểm
# 0 A    7
# 1 B    8
# 2 C    9
# 3 D    6
# 4 E   10
# 5 F    5

df.tail(2)
#   Tên  Điểm
# 4 E   10
# 5 F    5
```
## .value_counts() (đếm tần suât xuất hiện của các các giá trị trong một Series hoặc cột Dataframe)
**Syn**
```bash
Series.value_counts(
    normalize=False,
    sort=True,
    ascending=False,
    bins=None,
    dropna=True
)

- Input:
    + normalize: True là trả về tỷ lệ (%) thay vì số lượng.
    + sort: 
        - True: (mặc định sắp xếp theo tần suất)
        - False: giữ nguyên thứ tự xuất hiện
    + ascending: True là sắp xếp tăng dần
    + dropna: Có tính NaN không. False là có tính
- Output: Series
```
**Ex**
```python
df = pd.DataFrame({
    "Color": ["Red", "Blue", "Red", "Green", "Blue", "Yellow", "Red"]
})

print(df["Color"].value_counts())
# Red       3
# Blue      2
# Green     1
# Yellow    1
```
## pd.options.display.max_rows
```bash
- Để kiểm tra số hàng tối đa của hệ thống.
```
**Ex**
```python
import pandas as pd

def main():
    pd.options.display.max_rows = 2
    data = {
        "fullName": ["John", "Jane", "Tom"],
        "address": ["New York", "HaNoi", "Tokyo"]
    }
    df = pd.DataFrame(data)
    print(pd.options.display.max_rows)
    print(df)
main()

# 2
#    fullName   address
# 0      John  New York
# ..      ...       ...
# 2       Tom     Tokyo

# [3 rows x 2 columns]
```
## unique() (Dùng để lấy các giá trị không trùng lặp trong một Series/cột)
**Syn**
```python
df["column"].unique()

- Output: list
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "city": [
        "Ha Noi",
        "Da Nang",
        "Ha Noi",
        "HCM",
        "Da Nang"
    ]
})

print(df["city"].unique()) # ['Ha Noi' 'Da Nang' 'HCM']
```
## .nunique() (Để đếm tổng số lượng các giá trị khác nhau trong một cột nào đó)
**Ex**
```python
df = pd.DataFrame({
    "Color": ["Red", "Blue", "Red", "Green", "Blue", "Yellow", "Red"]
})

print(df["Color"].nunique()) # 4
```
## .index()
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    'name': ['thang', 'minh'],
    'age': [12,15]
})

print(df.index)
# RangeIndex(start=0, stop=2, step=1)
```
## .info() (xem nhanh cấu trúc tổng quan của dữ liệu)
```bash
Xem được:
    - Số dòng, số cột.
    - Tên các cột.
    - Kiểu dữ liệu (dtype) của từng cột.
    - Số lượng giá trị không bị thiếu (non-null).
    - Mức sử dụng bộ nhớ
```
```python
import pandas as pd

df = pd.DataFrame({
    'name': ['thinh', 'thang', 'tu'],
    'age': [18,None,21]
})

print(df.info())
<class 'pandas.core.frame.DataFrame'>
RangeIndex: 3 entries, 0 to 2
Data columns (total 2 columns):
 #   Column  Non-Null Count  Dtype  
---  ------  --------------  -----  
 0   name    3 non-null      object 
 1   age     2 non-null      float64
dtypes: float64(1), object(1)
memory usage: 176.0+ bytes
None
```
## .describe() (mô tả dữ liệu)
**Ex**
```python
df = pd.DataFrame({    
    'name': ['thinh', 'thang', 'tu', 'thang', 'thinh'],    
    'age': [18,None,21,20,18]
})
#         age
# count   4.00
# mean   19.25
# std     1.50
# min    18.00
# 25%    18.00
# 50%    19.00
# 75%    20.25
# max    21.00

# count = 4 → có 4 giá trị hợp lệ (bỏ qua None)
# mean = 19.25 → trung bình: (18 + 21 + 20 + 18) / 4
# std = 1.50 → độ lệch chuẩn (mức độ phân tán)
# min = 18 → nhỏ nhất
# 25% = 18 → Q1 (phần tư thứ 1)
# 50% = 19 → median (trung vị)
# 75% = 20.25 → Q3
# max = 21 → lớn nhất
```
## .dtype (Xem kiểu dữ liệu 1 series)
**Syn**
```bash
df["ten_cot"].dtype
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "ten": ["An", "Bình", "Chi"],
    "tuoi": [20, 21, 22],
    "diem": [8.5, 9.0, 7.5]
})

print(df["tuoi"].dtype) # int64
```
## .dtypes (Xem kiểu dữ liệu của tất cả các cột bằng)
**Syn**
```bash
df.dtypes
```
**Ex**
```python
print(df.dtypes)
# ten      object
# tuoi      int64
# diem    float64
# dtype: object
```
## .isin() (kiểm tra một giá trị có nằm trong một danh sách/tập hợp giá trị hay không)
**Ex: Lọc dữ liệu**
```python
df = pd.DataFrame({
    "city": ["HN", "HCM", "DN", "HP"]
})

mask = df["city"].isin(["HN", "DN"])

print(mask)
# 0     True
# 1    False
# 2     True
# 3    False
# Name: city, dtype: bool
```
## .empty (kiểm tra xem một DataFrame hoặc Series có rỗng hay không)
**Syn**
```bash
df | series.empty # Lưu ý: Không có dấu ngoặc () vì đây là thuộc tính.
```
**Ex1: DataFrame rỗng**
```python
import pandas as pd

df = pd.DataFrame()

print(df.empty) # True
```
**Ex2: DataFrame có dữ liệu**
```python
import pandas as pd

df = pd.DataFrame({
    "A": [1, 2],
    "B": [3, 4]
})

print(df.empty) # False
```
**Ex3: Sau khi lọc dữ liệu**
```python
import pandas as pd

df = pd.DataFrame({
    "Age": [20, 25, 30]
})

result = df[df["Age"] > 40]

print(result)
# Empty DataFrame
# Columns: [Age]
# Index: []

if result.empty:
    print("Không tìm thấy dữ liệu")
else:
    print(result)
# Không tìm thấy dữ liệu
```
# Tạo thêm cột mới trong dataframe
```python
import pandas as pd

data = {
    "full_name": ["John", "Duo", "Chicago"],
    "address": ["New York", "Hanoi", "Tokyo"]
}

df = pd.DataFrame(data)
df['sum'] = df['full_name'] + ' ' + df['address']

print(df)

#   full_name   address            sum
# 0      John  New York  John New York
# 1       Duo     Hanoi      Duo Hanoi
# 2   Chicago     Tokyo  Chicago Tokyo
```
## pd.notnull() 
```bash
- Là hàm kiểm tra dữ liệu KHÔNG bị thiếu trong pandas.
- pd.notnull(df) = giá trị có dữ liệu → True, bị thiếu → False
- Pandas coi các giá trị sau là missing:
    + NaN
    + None
    + NaT (thời gian)
    + pd.NA
```
**Syn**
```bash
pd.notnull(obj)

- obj có thể là: scalar, Series, DataFrame
```
**Ex**
```python
iimport pandas as pd
import numpy as np

df = pd.DataFrame({
    'name': ['An', None, 'Chi'],
    'age': [20, np.nan, 25]
})
check = pd.notnull(df)

print(df)
print(check)

   name   age
0    An  20.0
1  None   NaN
2   Chi  25.0
    name    age
0   True   True
1  False  False
2   True   True
```
## .isna() (tìm giá trị NaN trong một cột dữ liệu, thường để lọc data)
**Ex1: dùng với series**
```python
import pandas as pd

data = {
    'name': ['thang', 'minh', 'nghia', 'thinh', 'thanh', 'tu'],
    'salary': [20, 12, 10, None , 7, 5],
    'city': ['hanoi', 'hcm', 'danang', 'canthoi', 'hanoi', 'haiphong']
}
df = pd.DataFrame(data)
non_salary = df['salary'].isna() # df['salary'].isnull()

print(non_salary)

# 0    False
# 1    False
# 2    False
# 3     True
# 4    False
# 5    False
# Name: salary, dtype: bool
```
## .isnull()
**Ex2: Dùng với Dataframe**
```python
import pandas as pd

data = {
    'name': ['thang', 'minh', 'nghia', 'thinh', 'thanh', 'tu'],
    'salary': [20, 12, 10, None , 7, 5],
    'city': ['hanoi', 'hcm', 'danang', 'canthoi', 'hanoi', 'haiphong']
}
df = pd.DataFrame(data)
non_salary = df.isnull()

print(non_salary)
#     name  salary   city
# 0  False   False  False
# 1  False   False  False
# 2  False   False  False
# 3  False    True  False
# 4  False   False  False
# 5  False   False  False
```
# Search (nhóm tìm kiếm, lọc)
## []
**Ex**
```python
col_names = (
    df[["col_index", "type"]]
    .drop_duplicates(subset="col_index")
    .sort_values("col_index")
)
# row_index	col_index	text	type
# 0	2	Táo	fruit
# 0	0	An	name
# 0	1	20	age
# 1	2	Cam	fruit
# 1	0	Bình	name
# 1	1	25	age

# Ở đây:
# col_index = 0 luôn có type = name
# col_index = 1 luôn có type = age
# col_index = 2 luôn có type = fruit
# Bước 1: Chỉ lấy 2 cột cần thiết
# df[["col_index", "type"]]

# col_index	type
# 2	fruit
# 0	name
# 1	age
# 2	fruit
# 0	name
# 1	age

# Bước 2: Xóa các dòng trùng col_index
# Kết quả:
# col_index	type
# 2	fruit
# 0	name
# 1	age

# Vì:
# col_index = 2 xuất hiện 2 lần → giữ lần đầu.
# col_index = 0 xuất hiện 2 lần → giữ lần đầu.
# col_index = 1 xuất hiện 2 lần → giữ lần đầu.

# Bước 3: Sắp xếp theo col_index
# .sort_values("col_index")

# Kết quả:
# col_index	type
# 0	name
# 1	age
# 2	fruit
```
## loc (Chọn theo nhãn hoặc theo điều kiện)
**Ex1: Lấy ra một hàng theo index**
```python
import pandas as pd

data = {
    "full_name": ["John", "Jane", "Tom", 'Quoc'],
    "address": ["New York", "HaNoi", "Tokyo", 'HCM'],
    'country': ['USA', 'Viet Nam', 'Japan', 'Viet Nam']
    }
df = pd.DataFrame(data)

print(df.loc[1])
print(list(df.loc[1]))

# full_name        Jane
# address         HaNoi
# country      Viet Nam
# Name: 1, dtype: object
# ['Jane', 'HaNoi', 'Viet Nam']
```
**Ex2: lấy nhiều hàng theo nhiều index**
```python
import pandas as pd

data = {
    "full_name": ["John", "Jane", "Tom", 'Quoc'],
    "address": ["New York", "HaNoi", "Tokyo", 'HCM'],
    'country': ['USA', 'Viet Nam', 'Japan', 'Viet Nam']
    }
df = pd.DataFrame(data)

print(df.loc[[1, 2]])
```
**Ex3: Lấy theo điều kiện**
```python
import pandas as pd

data = {
    "full_name": ["John", "Jane", "Tom", 'Quoc'],
    "address": ["New York", "HaNoi", "Tokyo", 'HCM'],
    'country': ['USA', 'Viet Nam', 'Japan', 'Viet Nam']
    }
df = pd.DataFrame(data)

print(df.loc[df['country'] == 'Viet Nam'])
```
**Ex4: lấy theo điều kiện đồng thời thay đổi theo điều kiện**
```python
import pandas as pd

data = {
    "full_name": ["John", "Jane", "Tom", 'Quoc'],
    "address": ["New York", "HaNoi", "Tokyo", 'HCM'],
    'country': ['USA', 'Viet Nam', 'Japan', 'Viet Nam'],
    'salary': [10, 20, 30, 10]
    }
df = pd.DataFrame(data)
df.loc[df['country'] == 'Viet Nam', 'salary'] += 10
print(df)
```
## iloc (integer location) (dùng để truy cập dữ liệu theo vị trí chỉ số)
**Syn**
```bash
df.iloc[hàng, cột]
```
**Ex1: Lấy 1 ô**
```python
import pandas as pd

data = {
    'name': ['thang', 'minh', 'long', 'quyen', 'hue'],
    'age': [18,19,20,21,22]
}
df = pd.DataFrame(data)

print(df.iloc[0,1]) # lấy hàng 0 cột 1
# 18

print(df.iloc[0:3,0:1]) # lấy hàng 0 -> 2, cột 0
#     name
# 0  thang
# 1   minh
# 2   long

print(df.iloc[::2]) # lấy theo hàng bước nhảy 2. nó bằng với print(df.iloc[::2, :])
#     name  age
# 0  thang   18
# 2   long   20
# 4    hue   22
```
## .notna()
**Ex: tìm người đã có lương**
```python
has_salary = df[df['salary'].notna()]
```
## .where()
```bash
- Trong pandas, hàm where() dùng để giữ giá trị khi điều kiện đúng, còn khi sai thì thay bằng giá trị khác (thường là NaN).
- where = “nếu đúng thì giữ, nếu sai thì thay”
```
**Syn**
```bash
DataFrame.where(
    cond,
    other=nan,
    inplace=False,
    axis=None,
    level=None,
    errors='raise',
    try_cast=False
)

- cond      : (bắt buộc). Kiểu: bool, DataFrame/Series boolean, hoặc hàm
- other     : Giá trị thay thế khi điều kiện sai. Mặc định: NaN
- inplace   : False (mặc định): trả về DataFrame mới. True: sửa trực tiếp DataFrame
- axis      : Xác định áp dụng điều kiện theo hàng hay cột. Thường không cần dùng
- level     : Dùng cho MultiIndex. Ít gặp
- error
    + 'raise': báo lỗi nếu cond không khớp shape
    + 'ignore': bỏ qua lỗi
- try_cast  : Cố gắng giữ kiểu dữ liệu cũ. Hiếm khi dùng
```
**Ex**
**Topic**
```bash
Giữ lại lương ≥ 10 triệu, còn lại thay bằng 0
```
**Answer**
```python
import pandas as pd

df = pd.DataFrame({
    'name': ['An', 'Bình', 'Chi'],
    'salary': [8_000_000, 12_000_000, 15_000_000]
})

print(df)

#    name   salary
# 0   An   8000000
# 1  Bình 12000000
# 2  Chi  15000000

df_new = df.where(df['salary'] >= 10_000_000, other=0)

print(df_new)

#    name   salary
# 0   0        0
# 1  Bình 12000000
# 2  Chi  15000000
```
## .sample() (Lấy mẫu ngẫu nhiên)
**Syn**
```bash
df.sample(5)
```
# Process (thao tác xử lý)
## Basic Process (xử lý dữ liệu cơ bản)
### .drop() & .dropna()
```bash
- drop              : Xóa hàng (row) hoặc cột (column) khỏi DataFrame.
- dropna            : xóa dòng có giá trị thiếu.
```
**Syn: drop**
```bash 
DataFrame.drop(labels=None, axis=0, inplace=False)

- labels: Tên hàng hoặc cột cần xóa.
- axis: Xác định loại đối tượng cần xóa. 0 hoặc index – xóa theo hàng, 1 hoặc columns – xóa theo cột.
- inplace: False (mặc định) trả về một bản sao mới của dataframe. True là thay đổi trực tiếp trên DataFrame gốc.
```
**Syn: dropna**
```bash
df = df.dropna(
    subset=['Age'],
    how='all',
    thresh=3
)

- subset    : chỉ cần cột Age thiếu là bỏ dòng đó
- how       : xóa dòng nếu thiếu tất cả các cột
- thresh    : xóa dòng nếu thiếu >= N cột
```
**Ex1: drop**
```python
import pandas as pd

# dữ liệu gốc dạng chuỗi
df = pd.DataFrame({
    'name': ['Lan', 'Mai', 'Huy'],
    'age': [19, 20, 21]}
)

print("DataFrame ban đầu\n", df)

newDf = df.drop('age', axis=1) # xóa cột age
print(newDf)

newDf1 = df.drop(0, axis=0) # xóa hàng đầu tiên
print(newDf1)

# DataFrame ban đầu
# name  age
# 0  Lan   19
# 1  Mai   20
# 2  Huy   21
#  name
# 0  Lan
# 1  Mai
# 2  Huy
# name  age
# 1  Mai   20
# 2  Huy   21
```
## Duplicate Process (xử lý dữ liệu trùng)
### .duplicated() (Để phát hiện dòng trùng lặp trong DataFrame)
**Syn**
```bash
df.duplicated(subset=None, keep='first')

- Input:
    + subset: cột hoặc danh sách cột để kiểm tra trùng. mặc định kiểm tất cả cột.
    + keep:
        - 'first': đánh dấu True từ dòng trùng thứ 2 trở đi
        - 'last': đánh dấu True trừ dòng cuối cùng
        - False: tất cả các dòng trùng đều được đánh dấu True
- Output: bool
```
**Ex**
```python
import pandas as pd

# Tạo DataFrame mẫu
df = pd.DataFrame({
    'ID': [1, 2, 2, 3, 4, 4, 4, 5, 6, 6, 6],
    'Name': ['An', 'Bình', 'Bình', 'Cường', 'Dũng', 'Dũng', 'Dũng', 'Hà', "Ha", "Ha", "Ha"]
})

print("=== Dataset gốc ===")
print(df)

# 1️⃣ Phát hiện dòng trùng (toàn bộ cột)
print("\nDuplicated toàn bộ cột:")
print(df.duplicated())

# 2️⃣ Phát hiện trùng theo cột 'ID'
print("\nDuplicated theo cột ID:")
print(df.duplicated(subset='ID'))

# 3️⃣ Giữ dòng cuối cùng thay vì dòng đầu
print("\nDuplicated (keep='last'):")
print(df.duplicated(subset='ID', keep='last'))

# 4️⃣ Đánh dấu tất cả các dòng trùng
print("\nDuplicated (keep=False):")
print(df.duplicated(subset='ID', keep=False))

# 5️⃣ Lọc ra các dòng trùng
print("\nCác dòng trùng lặp:")
print(df[df.duplicated(subset='ID', keep=False)])

=== Dataset gốc ===
    ID   Name
0    1     An
1    2   Bình
2    2   Bình
3    3  Cường
4    4   Dũng
5    4   Dũng
6    4   Dũng
7    5     Hà
8    6     Ha
9    6     Ha
10   6     Ha

Duplicated toàn bộ cột:
0     False
1     False
2      True
3     False
4     False
5      True
6      True
7     False
8     False
9      True
10     True
dtype: bool

Duplicated theo cột ID:
0     False
1     False
2      True
3     False
4     False
5      True
6      True
7     False
8     False
9      True
10     True
dtype: bool

Duplicated (keep='last'):
0     False
1      True
2     False
3     False
4      True
5      True
6     False
7     False
8      True
9      True
10    False
dtype: bool

Duplicated (keep=False):
0     False
1      True
2      True
3     False
4      True
5      True
6      True
7     False
8      True
9      True
10     True
dtype: bool

Các dòng trùng lặp:
    ID  Name
1    2  Bình
2    2  Bình
4    4  Dũng
5    4  Dũng
6    4  Dũng
8    6    Ha
9    6    Ha
10   6    Ha
```
### .drop_duplicates() (xóa dòng trùng)
**Syn**
```bash
df_no_dup = df.drop_duplicates(subset='ID', keep='first')
```
**Ex**
```python
# Tạo DataFrame mẫu
df = pd.DataFrame({
    'ID': [1, 2, 2, 3, 4, 4, 4, 5],
    'Name': ['An', 'Bình', 'Bình', 'Cường', 'Dũng', 'Dũng', 'Dũng', 'Hà']
})

df = df.drop_duplicates(subset=['ID'], keep='first')
print(df)

#    ID   Name
# 0   1     An
# 1   2   Bình
# 3   3  Cường
# 4   4   Dũng
# 7   5     Hà
```
## .apply() (Áp dụng function lên Series hoặc DataFrame)
**Ex1: Dùng apply() trên một cột**
```python
import pandas as pd

df = pd.DataFrame({
    "name": ["alice", "bob", "charlie"]
})

print(df)
#       name
# 0    alice
# 1      bob
# 2  charlie

df["name"] = df["name"].apply(lambda x: x.capitalize())

print(df)
#       name
# 0    Alice
# 1      Bob
# 2  Charlie
```
## .map()
## replace() (Thay thế giá trị cũ bằng giá trị mới trong Series hoặc DataFrame)
**Syn**
```bash
df = df.replace(options)

- options: thường là dict
```
**Ex: Thay thế trong nhiều cột**
```python
df = pd.DataFrame({
    "status": [0, 1, 1, 0],
    "gender": ["M", "F", "M", "F"]
})

df = df.replace({
    "status": {0: "Inactive", 1: "Active"},
    "gender": {"M": "Male", "F": "Female"}
})

print(df)
     status  gender
0  Inactive    Male
1    Active  Female
2    Active    Male
3  Inactive  Female
```
# Time (Nhóm xử lý ngày giờ)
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
## Transform (Nhóm biển đổi dữ liệu, cấu trúc dữ liệu)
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
Ví dụ:
    + dữ liệu 15 phút → theo giờ
    + theo ngày
    + theo tháng
- Giống groupby cho thời gian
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
# Compare Function (Nhóm chức năng so sánh)
## .eq() (dùng để so sánh bằng == giữa các phần tử)
**Syn**
```bash
df['col'].eq(value) # 👉 Tương đương: df['col'] == value
```
**Ex1**
```python
import pandas as pd

df = pd.DataFrame({    
    'A': [1, 2, 3, 2]
})

df['A'].eq(2)
# 0    False
# 1     True
# 2    False
# 3     True
# Name: A, dtype: bool
```
**Ex2: So sánh giữa 2 cột**
```python
df = pd.DataFrame({    
    'A': [1, 2, 3],    
    'B': [1, 0, 3]
})

df['A'].eq(df['B'])
# 0     True
# 1    False
# 2     True
```
# shift() — lấy giá trị trong quá khứ (lag)
```bash
Ý tưởng: “Lấy giá trị của n bước trước”
```
**Ex**
```bash
time        power
00:00       10
01:00       20
02:00       30
```
```python
df['shift_1'] = df['power'].shift(1)
# time        power   shift_1
# 00:00       10      NaN
# 01:00       20      10
# 02:00       30      20
```
# rolling() (cửa sổ trượt)
```bash
Ý tưởng: “Nhìn lại N điểm gần nhất rồi tính toán”
```
**Ex**
```bash
time        power
00:00       10
01:00       20
02:00       30
03:00       40
```
```python
df['roll_mean'] = df['power'].rolling(3).mean()
# time        power   roll_mean
# 00:00       10      NaN
# 01:00       20      NaN
# 02:00       30      20   (10+20+30)/3
# 03:00       40      30   (20+30+40)/3
```
# autocorrelation_plot() 
```bash
- Là một hàm trong thư viện pandas dùng để vẽ đồ thị tự tương quan (autocorrelation) của chuỗi thời gian (time series).
- Autocorrelation (tự tương quan) đo mức độ tương quan giữa:
    + X(t) và X(t-k)
        - t: thời điểm hiện tại
        - k: độ trễ (lag)
- Dùng để làm gì?
    + Phát hiện seasonality
        - Ví dụ doanh số:
            + Mỗi thứ Hai đều bán cao
            + thì: lag = 7 sẽ có tương quan mạnh.
    + Kiểm tra dữ liệu có phụ thuộc quá khứ không
        - Ví dụ: x(t) ≈ x(t-1) thì lag 1 sẽ có autocorrelation cao.
    + Hỗ trợ xây dựng mô hình ARIMA Trong phân tích chuỗi thời gian:
        - ACF (AutoCorrelation Function)
        - PACF (Partial AutoCorrelation Function)
        - được dùng để chọn tham số của mô hình.
- Tóm lại:
    + Sóng lặp lại đều đặn → có chu kỳ/seasonality.
    + Sóng lặp lại nhưng đỉnh thấp dần → có chu kỳ nhưng bị nhiễu hoặc mất dần ảnh hưởng.
    + Chỉ giảm dần về 0, không có sóng → phụ thuộc quá khứ nhưng không có chu kỳ rõ.
    + Quanh 0 ngay từ đầu → gần như ngẫu nhiên.
- Đây cũng là lý do khi nhìn ACF, người làm time series thường quan tâm:
    + Có đỉnh lặp lại theo chu kỳ nào không?
    + ACF giảm nhanh hay chậm?
    + Có đổi dấu (+/-) theo dạng sóng không?
    + Ba đặc điểm đó cho biết rất nhiều về cấu trúc của chuỗi thời gian.
```
**Ex**
```bash
Ngày hôm nay ↔ ngày hôm qua      (lag = 1)
Ngày hôm nay ↔ 7 ngày trước      (lag = 7)
Ngày hôm nay ↔ 30 ngày trước     (lag = 30)

Nếu dữ liệu có tính chu kỳ hoặc mùa vụ thì autocorrelation thường cao ở một số lag nhất định.
```
**Syn**
```bash
from pandas.plotting import autocorrelation_plot

autocorrelation_plot(series)

- Input:
    + series: là một pandas series
```
# .agg() (Cho phép áp dụng nhiều hàm cùng lúc)
```bash
Dùng khi:
    - Tổng hợp dữ liệu
    - Thay thế nhiều lệnh thống kê riêng lẻ
```
**Ex**
```python
df["salary"].agg(["mean", "max", "min"])

df.groupby("department").agg({
    "salary": ["mean", "max"],
    "age": "median"
})
```
# .count() (Đếm số giá trị không null)
```bash
df.count()
```
# .applymap() (Áp dụng lên từng phần tử DataFrame)
```bash
Hiện nay thường dùng: df.map(...)
```
# str
## .contains()
**Ex**
```python
df["email"].str.contains("@gmail")
```
## .lower()
**Ex**
```bash
df["name"].str.lower()
```
## .upper()
```bash
df["name"].str.upper()
```
## .strip() (Xóa khoảng trắng)
```bash
df["name"].str.strip()
```
## .replace()
```bash
df["phone"].str.replace("-", "")
```
## .split()
```bash
df["fullname"].str.split(" ")
```
## .extract()
## cut() (Chia khoảng theo ngưỡng)
```bash
pd.cut(
    df["age"],
    bins=[0,18,60,100],
    labels=["Child","Adult","Senior"]
)
```
# .fillna()
# .interpolate() (Nội suy)
```bash
df["temperature"].interpolate()

Rất hữu ích cho time series.
```
# .rank() (Xếp hạng)
```bash
df["salary"].rank(ascending=False)
```
# .nlargest() (Top N)
```bash
df.nlargest(5, "salary")
```
# .nsmallest() (Bottom N)
```bash
df.nsmallest(5, "salary")
```
# stack()
# unstack() (chuyển một cấp của Index thành cột pivot dữ liệu)
```bash
Trong bài toán của bạn, nó biến dữ liệu từ dạng danh sách các ô (cell) thành bảng (table).
```
**Syn**
```bash

- Input:
    + fill_value trong unstack() dùng để điền giá trị vào những ô không có dữ liệu sau khi chuyển từ dạng hàng sang dạng bảng.
```
**Ex1: Không dùng fill_value**
```bash
import pandas as pd

df = pd.DataFrame({
    "row_index": [0, 0, 1],
    "col_index": [0, 2, 1],
    "text": ["A", "B", "C"]
})
print(df)
# row_index	col_index	text
# 0	        0	        A
# 0	        2	        B
# 1	        1	        C

table = (
    df.groupby(["row_index", "col_index"])["text"]
      .apply(" ".join)
      .unstack()
)
print(table)
# row_index	0	1	2
# 0	        A	NaN	B
# 1	        NaN	C	NaN
# Các vị trí không có dữ liệu sẽ là NaN.
```
**Ex2: Dùng fill_value**
```python
table = (
    df.groupby(["row_index", "col_index"])["text"]
      .apply(" ".join)
      .unstack(fill_value="")
)
# row_index	0	1	2
# 0	        A		B
# 1	        	C	
# Thay vì NaN sẽ là chuỗi rỗng "".
```
**Ex3: Dùng fill_value="N/A"**
```python
table = (
    df.groupby(["row_index", "col_index"])["text"]
      .apply(" ".join)
      .unstack(fill_value="N/A")
)
# row_index	0	1	2
# 0	        A	N/A	B
# 1	        N/A	C	N/A
```
**Ex**:
```bash
import pandas as pd

df = pd.DataFrame({
    "row_index": [0, 0, 1, 1],
    "col_index": [0, 1, 0, 1],
    "text": ["A", "B", "C", "D"]
})

print(df)
#    row_index  col_index text
# 0          0          0    A
# 1          0          1    B
# 2          1          0    C
# 3          1          1    D

# Bước 1: Group
s = (
    df.groupby(["row_index", "col_index"])["text"]
      .apply(" ".join)
)

print(s)
row_index  col_index
# 0          0            A
#            1            B
# 1          0            C
#            1            D
# Kết quả là một Series có MultiIndex:

table = s.unstack()
print(table)
# col_index  0  1
# row_index
# 0          A  B
# 1          C  D
```
```python
import pandas as pd

s = pd.Series(
    [100,200,300,400],
    index=pd.MultiIndex.from_tuples([
        (0,0),
        (0,1),
        (1,0),
        (1,1)
    ])
)

print(s)
# 0 0    100
#   1    200
# 1 0    300
#   1    400

# print(s.unstack())
#       0    1

# 0   100  200

# 1   300  400
```
## .eval() (Đánh giá biểu thức)
```bash
Nhanh hơn trên DataFrame lớn.
```
```bash
df.eval("profit = revenue - cost")
```
## .format()
```python
df = pd.DataFrame({
    "rate": [0.1234, 0.5678]
})

df["rate"] = df["rate"].apply(
    lambda x: "{:.1%}".format(x)
)
#     rate
# 0  12.3%
# 1  56.8%
```
- [.sum() (tính tổng)](#sum-tính-tổng)
- [.cumsum() (cumulative sum) (Là tổng tích lũy / cộng dồn)](#cumsum-cumulative-sum-là-tổng-tích-lũy--cộng-dồn)
- [.mean() (Dùng để tính giá trị trung bình)](#mean-dùng-để-tính-giá-trị-trung-bình)
- [.median() (Trung vị)](#median-trung-vị)
- [.std() (Độ lệch chuẩn)](#std-độ-lệch-chuẩn)
- [.var() (Phương sai)](#var-phương-sai)
- [.quantile() (Lấy percentile)](#quantile-lấy-percentile)
- [.round() (làm tròn sau dấu thập phân)](#round-làm-tròn-sau-dấu-thập-phân)
---
# .sum() (tính tổng)
**Syn**
```bash
df.sum()

Input: Dataframe | Series
    + axis=:
        - 0: tính theo cột
        - 1: tính theo hàng
Output: Series
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "A": [1,2,3],
    "B": [4,5,6]
})

print(df.sum())
# A     6
# B    15
```
# .cumsum() (cumulative sum) (Là tổng tích lũy / cộng dồn)
```bash
Nó không cộng tất cả một lần như sum(), mà cộng dồn từng bước.
```
**Syn**
```bash
series.cumsum() hoặc df.cumsum(axis=0)

- Input:
    + axis=0 (mặc định): cộng dồn theo cột
    + axis=1: cộng dồn theo hàng
```
**Ex1: cumsum với series**
```python
import pandas as pd

s = pd.Series([2, 4, 6, 8])

print(s.cumsum())
# 0     2
# 1     6
# 2    12
# 3    20
```
**Ex2: Với dataframe**
```python
df = pd.DataFrame({
    'A':[1,2,3],
    'B':[4,5,6]
})

print(df.cumsum())
#    A   B
# 0  1   4
# 1  3   9
# 2  6  15
```
# .mean() (Dùng để tính giá trị trung bình)
**Ex1: mean với series**
```python
import pandas as pd

scores = pd.Series([8, 7, 9, 6, 10])

print(scores.mean()) # 8.0
```
**Ex2: mean với Dataframe**
```python
import pandas as pd

df = pd.DataFrame({
    'Math': [8, 7, 9],
    'English': [6, 8, 7]
})

print(df.mean())
# Math       8.0
# English    7.0
# dtype: float64
```
# .median() (Trung vị)
```bash
Rất hay dùng khi dữ liệu có outlier
```
**Syn**
```bash
import pandas as pd
Dataframe | Series.median(
    axis=
) 
```
**Ex**
```python
import pandas as pd

df = pd.DataFrame({
    "A": [1,2,3],
    "B": [4,5,6]
})
print(f"{df}\n")

df.loc[len(df)] = df.median(axis=0)
df.rename(index={3: "Median"}, inplace=True)
print(df)
#    A  B
# 0  1  4
# 1  2  5
# 2  3  6

#           A    B
# 0       1.0  4.0
# 1       2.0  5.0
# 2       3.0  6.0
# Median  2.0  5.0
```
# .std() (Độ lệch chuẩn)
```bash
df["salary"].std()
```
# .var() (Phương sai)
```bash
df["salary"].var()
```
# .quantile() (Lấy percentile)
```bash
Dùng nhiều trong phát hiện outlier.
```
```bash
df["salary"].quantile(0.25)
df["salary"].quantile([0.25,0.5,0.75])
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
# ewm() (Trung bình động có trọng số)
```python
Dùng nhiều trong tài chính.
```
**Syn**
```python
df["sales"].ewm(span=5).mean()
```
# .expanding() (Tính từ đầu đến hiện tại)
**Ex**
```bash
df["sales"].expanding().mean()
```
# .pct_change() (Tính phần trăm thay đổi)
```python
df["sales"].pct_change()
```
# .diff() (Sai phân)
```python
df["sales"].diff()
```