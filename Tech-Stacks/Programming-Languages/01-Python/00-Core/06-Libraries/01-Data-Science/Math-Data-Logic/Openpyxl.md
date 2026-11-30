Thư viện openpyxl trong Python dùng để làm gì?
openpyxl là một thư viện Python dùng để đọc, ghi, tạo mới và chỉnh sửa file Excel có định dạng .xlsx và .xlsm.

Nói đơn giản: Thay vì phải mở Excel lên rồi nhập dữ liệu, tạo bảng, chỉnh sửa ô, tô màu, tạo sheet bằng tay, bạn có thể viết code Python để thực hiện tự động.

Ví dụ, bạn có một file Excel chứa danh sách nhân viên:








tutorialspoint.com


Bạn có thể sử dụng openpyxl để:
- Đọc dữ liệu từ Excel.
- Ghi dữ liệu Python vào Excel.
- Tạo file Excel mới.
- Tạo, xóa, đổi tên Sheet.
- Đọc và ghi dữ liệu vào từng ô.
- Định dạng bảng: màu nền, font chữ, đường viền, căn lề.
- Thêm công thức Excel như SUM, AVERAGE, IF.
- Thêm biểu đồ (Chart).
- Tự động điều chỉnh độ rộng cột, chiều cao hàng.
- Lọc, sắp xếp và xử lý dữ liệu Excel thông qua Python (một số thao tác cần tự viết logic).
Ví dụ ứng dụng thực tế:

Giả sử bạn có hệ thống tự động xử lý email và muốn xuất kết quả phân tích email ra Excel. Python có thể tự động tạo file Excel gồm:
Email	Người gửi	Nội dung	Trạng thái
mail1@gmail.com	Nguyễn Văn A	Báo giá sản phẩm	Thành công
mail2@gmail.com	Trần Văn B	Yêu cầu hỗ trợ	Thất bại

Bạn không cần mở Excel để nhập từng dòng.

2. Có phải tải openpyxl về không?
Có. openpyxl không phải thư viện có sẵn trong Python, bạn cần cài đặt trước khi sử dụng.

Mở Terminal hoặc CMD:
pip install openpyxl


Nếu bạn đang sử dụng môi trường ảo .venv trong project Python:
# Windows
.venv\Scripts\activate

# Cài đặt
pip install openpyxl


Kiểm tra đã cài đặt thành công:
import openpyxlprint(openpyxl.__version__)



Output giả định:
3.1.5


Nếu sử dụng VS Code hoặc PyCharm, hãy đảm bảo bạn cài thư viện vào đúng Python Interpreter đang chạy project.

Import thư viện:
import openpyxl



Hoặc import riêng những thành phần thường dùng:
from openpyxl import Workbook, load_workbook



- Workbook: Tạo file Excel mới.
- load_workbook: Mở file Excel đã tồn tại.

3. Hiểu cấu trúc của openpyxl
Trước khi học các hàm, bạn cần hiểu 3 đối tượng quan trọng nhất:
Workbook (wb)

Đại diện cho toàn bộ file Excel

Ví dụ: data.xlsx


Worksheet (ws)

Đại diện cho một Sheet trong Excel

Ví dụ: Sheet1, Employees, Products


Cell (cell)

Đại diện cho một ô trong Sheet

Ví dụ: A1, B2, C3


Ví dụ:
from openpyxl import Workbook# Tạo workbookwb = Workbook()# Lấy sheet đang hoạt độngws = wb.active# Ghi dữ liệu vào ô A1ws["A1"] = "Xin chào"# Lưu filewb.save("demo.xlsx")



Output giả định:
Tạo thành công file demo.xlsx


Bạn sẽ có một file Excel gồm một Sheet và ô A1 chứa nội dung Xin chào.

4. Các hàm và thuộc tính cơ bản của openpyxl
Mình chia thành từng nhóm để bạn dễ học và dễ nhớ.
Nhóm 1: Tạo và mở file Excel
1. Workbook()
Công dụng: Tạo một file Excel mới trong bộ nhớ.

Cú pháp:
wb = Workbook()



Ví dụ:
from openpyxl import Workbookwb = Workbook()print(type(wb))



Output:
<class 'openpyxl.workbook.workbook.Workbook'>


Lưu ý: Lệnh này mới tạo workbook trong bộ nhớ, chưa tạo file trên ổ cứng. Muốn tạo file thật phải gọi save().
2. load_workbook()
Công dụng: Mở một file Excel đã tồn tại.

Cú pháp:
wb = load_workbook(filename)



Ví dụ:
from openpyxl import load_workbookwb = load_workbook("demo.xlsx")print(wb.sheetnames)



Output giả định:
['Sheet']


Một số tham số thường gặp:
Tham số	Công dụng
filename	Đường dẫn file Excel
read_only=True	Mở chỉ để đọc, tiết kiệm bộ nhớ
data_only=True	Đọc giá trị đã được Excel tính từ công thức
keep_vba=True	Giữ lại VBA khi làm việc với file .xlsm

Ví dụ:
wb = load_workbook(    "data.xlsx",    read_only=True,    data_only=True)



Lưu ý: data_only=True không tự tính công thức. Nó đọc giá trị kết quả đã được lưu trong file từ lần Excel tính toán trước đó.
# save()
Công dụng: Lưu workbook thành file Excel.

Cú pháp:
wb.save("ten_file.xlsx")



Ví dụ:
from openpyxl import Workbookwb = Workbook()ws = wb.activews["A1"] = "Python"ws["B1"] = "Openpyxl"wb.save("output.xlsx")



Output:
File output.xlsx được tạo thành công.


Chú ý: Nếu file đã tồn tại, save() có thể ghi đè file cũ.

Nhóm 2: Làm việc với Sheet
1. wb.active
Công dụng: Lấy Sheet đang được chọn (mặc định là Sheet đầu tiên).

Cú pháp:
ws = wb.active



Ví dụ:
wb = Workbook()ws = wb.activeprint(ws.title)



Output:
Sheet


5. wb.create_sheet()
Công dụng: Tạo một Sheet mới.

Cú pháp:
wb.create_sheet(title="Tên Sheet")



Ví dụ:
wb = Workbook()ws1 = wb.activews1.title = "NhanVien"ws2 = wb.create_sheet("SanPham")ws3 = wb.create_sheet("DonHang")print(wb.sheetnames)



Output:
['NhanVien', 'SanPham', 'DonHang']


Bạn cũng có thể chỉ định vị trí:
wb.create_sheet("BaoCao", 0)



Số 0 nghĩa là đặt Sheet ở vị trí đầu tiên.
6. wb.sheetnames
Công dụng: Lấy danh sách tên tất cả Sheet.

Cú pháp:
wb.sheetnames



Ví dụ:
wb = Workbook()wb.create_sheet("NhanVien")wb.create_sheet("SanPham")print(wb.sheetnames)



Output:
['Sheet', 'NhanVien', 'SanPham']


7. wb["Tên Sheet"]
Công dụng: Truy cập một Sheet theo tên.

Ví dụ:
wb = Workbook()ws = wb.activews.title = "NhanVien"ws2 = wb.create_sheet("SanPham")sheet = wb["SanPham"]print(sheet.title)



Output:
SanPham


8. wb.remove()
Công dụng: Xóa một Sheet.

Cú pháp:
wb.remove(ws)



Ví dụ:
wb = Workbook()ws1 = wb.activews1.title = "NhanVien"ws2 = wb.create_sheet("SanPham")wb.remove(ws2)print(wb.sheetnames)



Output:
['NhanVien']


9. ws.title
Công dụng: Lấy hoặc thay đổi tên Sheet.

Ví dụ:
ws = wb.activews.title = "BaoCao"print(ws.title)



Output:
BaoCao



Nhóm 3: Đọc và ghi dữ liệu vào ô Excel
Đây là nhóm hàm bạn sẽ sử dụng thường xuyên nhất.








ototekno.okezone.com


10. ws["A1"]
Công dụng: Truy cập một ô theo địa chỉ Excel.

Cú pháp:
ws["A1"] = gia_tri



Ví dụ:
wb = Workbook()ws = wb.activews["A1"] = "Nguyễn Văn A"ws["B1"] = 25ws["C1"] = 8500000print(ws["A1"].value)print(ws["B1"].value)print(ws["C1"].value)



Output:
Nguyễn Văn A
25
8500000


Ở đây:
- A1: Ô cột A, hàng 1.
- B1: Ô cột B, hàng 1.
- C1: Ô cột C, hàng 1.
- .value: Lấy giá trị bên trong ô.
11. ws.cell()
Công dụng: Truy cập ô theo số hàng và số cột.

Cú pháp:
ws.cell(row=so_hang, column=so_cot)



Ghi dữ liệu trực tiếp:
ws.cell(row=1, column=1, value="Tên")



Ví dụ:
wb = Workbook()ws = wb.activews.cell(row=1, column=1, value="Tên")ws.cell(row=1, column=2, value="Tuổi")ws.cell(row=2, column=1, value="Nam")ws.cell(row=2, column=2, value=22)print(ws.cell(row=2, column=1).value)print(ws.cell(row=2, column=2).value)



Output:
Nam
22


Giải thích:
Tham số	Ý nghĩa
row=1	Hàng thứ nhất
column=1	Cột thứ nhất (A)
column=2	Cột thứ hai (B)
value	Giá trị cần ghi

Lưu ý: Trong openpyxl, chỉ số hàng và cột bắt đầu từ 1, không phải 0 như một số cấu trúc dữ liệu Python.
12. ws.append()
Công dụng: Thêm một dòng dữ liệu vào cuối bảng.

Cú pháp:
ws.append([gia_tri_1, gia_tri_2, gia_tri_3])



Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi", "Lương"])ws.append(["Nam", 22, 8000000])ws.append(["Lan", 25, 10000000])ws.append(["Minh", 30, 12000000])for row in ws.values:    print(row)



Output:
('Tên', 'Tuổi', 'Lương')
('Nam', 22, 8000000)
('Lan', 25, 10000000)
('Minh', 30, 12000000)


Đây là hàm rất hữu ích khi bạn có danh sách dữ liệu và muốn ghi nhiều dòng liên tiếp.
13. ws.iter_rows()
Công dụng: Duyệt dữ liệu theo từng hàng.

Cú pháp:
ws.iter_rows(    min_row=1,    max_row=10,    min_col=1,    max_col=3,    values_only=True)



Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi"])ws.append(["Nam", 22])ws.append(["Lan", 25])ws.append(["Minh", 30])for row in ws.iter_rows(min_row=2, values_only=True):    print(row)



Output:
('Nam', 22)
('Lan', 25)
('Minh', 30)


Giải thích:
- min_row: Hàng bắt đầu.
- max_row: Hàng kết thúc.
- min_col: Cột bắt đầu.
- max_col: Cột kết thúc.
- values_only=True: Chỉ lấy giá trị, không lấy đối tượng Cell.
14. ws.iter_cols()
Công dụng: Duyệt dữ liệu theo từng cột.

Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi"])ws.append(["Nam", 22])ws.append(["Lan", 25])for col in ws.iter_cols(values_only=True):    print(col)



Output:
('Tên', 'Nam', 'Lan')
('Tuổi', 22, 25)


15. ws.max_row và ws.max_column
Công dụng: Lấy số hàng và số cột tối đa đang được sử dụng trong Sheet.

Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi", "Lương"])ws.append(["Nam", 22, 8000000])ws.append(["Lan", 25, 10000000])print(ws.max_row)print(ws.max_column)



Output:
3
3


16. ws.delete_rows()
Công dụng: Xóa một hoặc nhiều hàng.

Cú pháp:
ws.delete_rows(idx, amount=1)



Ví dụ:
wb = Workbook()ws = wb.activews.append(["Nam", 22])ws.append(["Lan", 25])ws.append(["Minh", 30])ws.delete_rows(2, 1)for row in ws.values:    print(row)



Output:
('Nam', 22)
('Minh', 30)


Ở đây idx=2 là xóa từ hàng thứ 2, amount=1 là xóa 1 hàng.
17. ws.delete_cols()
Công dụng: Xóa một hoặc nhiều cột.

Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi", "Lương"])ws.append(["Nam", 22, 8000000])ws.delete_cols(2, 1)for row in ws.values:    print(row)



Output:
('Tên', 'Lương')
('Nam', 8000000)



Nhóm 4: Định dạng dữ liệu trong Excel
Nhóm này giúp file Excel đẹp và dễ đọc hơn.
18. Font()
Công dụng: Định dạng chữ: in đậm, in nghiêng, cỡ chữ, màu chữ...

Cú pháp:
from openpyxl.styles import Fontfont = Font(    name="Arial",    size=12,    bold=True,    italic=False,    color="FF0000")ws["A1"].font = font



Ví dụ:
from openpyxl import Workbookfrom openpyxl.styles import Fontwb = Workbook()ws = wb.activews["A1"] = "BẢNG NHÂN VIÊN"ws["A1"].font = Font(    name="Arial",    size=16,    bold=True,    color="FF0000")print(ws["A1"].font.bold)print(ws["A1"].font.size)



Output:
True
16.0


19. PatternFill()
Công dụng: Tô màu nền cho ô.

Cú pháp:
from openpyxl.styles import PatternFillfill = PatternFill(    fill_type="solid",    fgColor="FFFF00")ws["A1"].fill = fill



Ví dụ:
from openpyxl.styles import PatternFillws["A1"] = "Tên nhân viên"ws["A1"].fill = PatternFill(    fill_type="solid",    fgColor="FFFF00")



Output giả định: Ô A1 có nền màu vàng.
20. Alignment()
Công dụng: Căn chỉnh nội dung trong ô.

Cú pháp:
from openpyxl.styles import Alignmentalignment = Alignment(    horizontal="center",    vertical="center")ws["A1"].alignment = alignment



Ví dụ:
ws["A1"] = "NHÂN VIÊN"ws["A1"].alignment = Alignment(    horizontal="center",    vertical="center")print(ws["A1"].alignment.horizontal)



Output:
center


Các giá trị thường dùng:
Tham số	Giá trị
horizontal	left, center, right
vertical	top, center, bottom
wrap_text	True, False

21. Border() và Side()
Công dụng: Tạo đường viền cho ô.

Cú pháp:
from openpyxl.styles import Border, Sidethin = Side(style="thin", color="000000")border = Border(    left=thin,    right=thin,    top=thin,    bottom=thin)ws["A1"].border = border



Ví dụ:
from openpyxl.styles import Border, Sidews["A1"] = "STT"thin = Side(style="thin", color="000000")ws["A1"].border = Border(    left=thin,    right=thin,    top=thin,    bottom=thin)print(ws["A1"].border.left.style)



Output:
thin


22. ws.column_dimensions
Công dụng: Điều chỉnh độ rộng cột.

Cú pháp:
ws.column_dimensions["A"].width = 20



Ví dụ:
ws["A1"] = "Tên nhân viên"ws.column_dimensions["A"].width = 25print(ws.column_dimensions["A"].width)



Output:
25.0


23. ws.row_dimensions
Công dụng: Điều chỉnh chiều cao hàng.

Ví dụ:
ws.row_dimensions[1].height = 30print(ws.row_dimensions[1].height)



Output:
30.0


24. ws.merge_cells()
Công dụng: Gộp nhiều ô thành một ô.

Cú pháp:
ws.merge_cells("A1:C1")



Ví dụ:
wb = Workbook()ws = wb.activews.merge_cells("A1:C1")ws["A1"] = "BÁO CÁO DOANH THU"print(ws.merged_cells)



Output:
A1:C1


Kết quả trong Excel: Ba ô A1, B1, C1 được gộp thành một ô lớn.
25. ws.unmerge_cells()
Công dụng: Hủy gộp ô.

Ví dụ:
ws.unmerge_cells("A1:C1")



Output giả định:
Các ô A1, B1, C1 đã được tách riêng.



Nhóm 5: Công thức Excel và các tính năng khác
26. Ghi công thức Excel
Công dụng: Ghi công thức vào ô Excel.

Bạn không cần một hàm riêng, chỉ cần gán chuỗi công thức bắt đầu bằng dấu =.

Ví dụ:
wb = Workbook()ws = wb.activews["A1"] = 10ws["A2"] = 20ws["A3"] = 30ws["A4"] = "=SUM(A1:A3)"print(ws["A4"].value)



Output:
=SUM(A1:A3)


Một số công thức thông dụng:
Công thức	Ý nghĩa
=SUM(A1:A5)	Tính tổng
=AVERAGE(A1:A5)	Tính trung bình
=MAX(A1:A5)	Giá trị lớn nhất
=MIN(A1:A5)	Giá trị nhỏ nhất
=COUNT(A1:A5)	Đếm ô chứa số
=IF(A1>=5,"Đạt","Trượt")	Kiểm tra điều kiện

Điểm cần nhớ: openpyxl chỉ ghi công thức, không tự tính toán công thức như Excel. Khi mở file bằng Excel, Excel có thể tính và hiển thị kết quả.
27. ws.auto_filter.ref
Công dụng: Bật bộ lọc dữ liệu trên bảng Excel.

Ví dụ:
wb = Workbook()ws = wb.activews.append(["Tên", "Tuổi"])ws.append(["Nam", 22])ws.append(["Lan", 25])ws.append(["Minh", 30])ws.auto_filter.ref = "A1:B4"print(ws.auto_filter.ref)



Output:
A1:B4


Kết quả: Excel hiển thị nút lọc ở tiêu đề các cột.
28. ws.freeze_panes
Công dụng: Cố định hàng hoặc cột khi cuộn Excel.

Ví dụ:
ws.freeze_panes = "A2"



Output giả định:
Hàng 1 được cố định khi cuộn xuống.


Một số ví dụ:
Cú pháp	Ý nghĩa
A2	Cố định hàng 1
B1	Cố định cột A
B2	Cố định hàng 1 và cột A

29. BarChart()
Công dụng: Tạo biểu đồ cột trong Excel.

Ví dụ:
from openpyxl import Workbookfrom openpyxl.chart import BarChart, Referencewb = Workbook()ws = wb.activews.append(["Tháng", "Doanh thu"])ws.append(["Tháng 1", 100])ws.append(["Tháng 2", 200])ws.append(["Tháng 3", 300])chart = BarChart()data = Reference(    ws,    min_col=2,    min_row=1,    max_row=4)categories = Reference(    ws,    min_col=1,    min_row=2,    max_row=4)chart.add_data(data, titles_from_data=True)chart.set_categories(categories)chart.title = "Doanh thu theo tháng"ws.add_chart(chart, "D1")wb.save("chart.xlsx")



Output giả định: File chart.xlsx chứa bảng doanh thu và biểu đồ cột tại vị trí D1.
30. ws.insert_rows() và ws.insert_cols()
Công dụng: Chèn hàng hoặc cột mới.

Ví dụ:
# Chèn 2 hàng, bắt đầu từ hàng 2ws.insert_rows(2, amount=2)# Chèn 1 cột, bắt đầu từ cột Bws.insert_cols(2, amount=1)



Output giả định:
Đã chèn 2 hàng và 1 cột.


Lưu ý: Các hàm chèn/xóa hàng và cột không tự cập nhật tất cả công thức, biểu đồ hoặc tham chiếu liên quan trong workbook.

5. Ví dụ thực tế tổng hợp: Tạo file Excel quản lý nhân viên
Bây giờ hãy kết hợp các hàm vừa học thành một chương trình hoàn chỉnh.

Yêu cầu:
- Tạo file nhan_vien.xlsx.
- Tạo Sheet NhanVien.
- Ghi danh sách nhân viên.
- Định dạng tiêu đề.
- Căn giữa dữ liệu.
- Tạo đường viền.
- Điều chỉnh độ rộng cột.
- Thêm công thức tính tổng lương.
- Lưu file.
from openpyxl import Workbookfrom openpyxl.styles import Font, PatternFill, Alignment, Border, Side# 1. Tạo workbookwb = Workbook()# 2. Lấy sheet và đổi tênws = wb.activews.title = "NhanVien"# 3. Ghi tiêu đềws.append(["STT", "Họ tên", "Tuổi", "Lương"])# 4. Ghi dữ liệuemployees = [    [1, "Nguyễn Văn A", 25, 10000000],    [2, "Trần Thị B", 23, 12000000],    [3, "Lê Văn C", 30, 15000000]]for employee in employees:    ws.append(employee)# 5. Định dạng tiêu đềfor cell in ws[1]:    cell.font = Font(bold=True, color="FFFFFF", size=12)    cell.fill = PatternFill(        fill_type="solid",        fgColor="4472C4"    )    cell.alignment = Alignment(horizontal="center")# 6. Tạo đường viềnthin = Side(style="thin", color="000000")



Output giả định khi chạy:
Tạo file Excel thành công!










educba.com


File Excel khi mở bằng Microsoft Excel sẽ có dạng:
STT	Họ tên	Tuổi	Lương
1	Nguyễn Văn A	25	10.000.000
2	Trần Thị B	23	12.000.000
3	Lê Văn C	30	15.000.000
		Tổng lương:	37.000.000

Lưu ý: Giá trị tổng lương ở trên là kết quả Excel tính khi mở và tính toán công thức.

6. Bảng tổng hợp các hàm cần nhớ
Đây là bảng mình khuyên bạn lưu lại để tra cứu khi lập trình.
Hàm / Thuộc tính	Công dụng
Workbook()	Tạo file Excel mới
load_workbook()	Mở file Excel có sẵn
wb.save()	Lưu file Excel
wb.active	Lấy Sheet đang hoạt động
wb.create_sheet()	Tạo Sheet mới
wb.sheetnames	Lấy danh sách Sheet
wb.remove()	Xóa Sheet
ws.title	Đổi tên Sheet
ws["A1"]	Truy cập ô theo địa chỉ
ws.cell()	Truy cập ô theo hàng và cột
ws.append()	Thêm dữ liệu vào cuối bảng
ws.iter_rows()	Duyệt theo hàng
ws.iter_cols()	Duyệt theo cột
ws.max_row	Lấy số hàng
ws.max_column	Lấy số cột
ws.delete_rows()	Xóa hàng
ws.delete_cols()	Xóa cột
ws.insert_rows()	Chèn hàng
ws.insert_cols()	Chèn cột
Font()	Định dạng chữ
PatternFill()	Tô màu nền
Alignment()	Căn chỉnh nội dung
Border()	Tạo đường viền
ws.merge_cells()	Gộp ô
ws.unmerge_cells()	Hủy gộp ô
ws.column_dimensions	Điều chỉnh độ rộng cột
ws.row_dimensions	Điều chỉnh chiều cao hàng
ws.auto_filter.ref	Bật bộ lọc
ws.freeze_panes	Cố định hàng/cột
BarChart()	Tạo biểu đồ cột

7. Một số lưu ý quan trọng khi sử dụng
1. openpyxl hỗ trợ những file nào?
Định dạng	Hỗ trợ
.xlsx	Có
.xlsm	Có
.xls	Không hỗ trợ trực tiếp
.csv	Nên dùng thư viện csv hoặc pandas

2. Không cần cài Microsoft Excel

Bạn có thể tạo và chỉnh sửa file Excel bằng Python mà không cần cài Microsoft Excel.

3. Không phải công cụ phân tích dữ liệu chuyên sâu

Nếu bạn cần phân tích dữ liệu lớn, thống kê, lọc dữ liệu phức tạp thì nên kết hợp với pandas.

4. Cẩn thận khi mở rồi lưu lại file Excel có sẵn

Một số thành phần Excel phức tạp như Shapes có thể bị mất khi openpyxl đọc và lưu lại workbook. Nên thử trên bản sao trước. 
openpyxl 3.1.3 documentation+1

8. Tài liệu học chính thức
Bạn có thể tham khảo:
- Openpyxl Tutorial – Hướng dẫn từ cơ bản.
- Openpyxl Simple Usage – Ví dụ thực hành.
- Openpyxl Styles – Định dạng Excel.
- Openpyxl Charts – Tạo biểu đồ.

Lời khuyên về thứ tự học: Nếu mới bắt đầu, bạn nên học theo thứ tự:
1. Workbook() và load_workbook().
2. save().
3. active, create_sheet(), sheetnames.
4. ws["A1"], cell(), append().
5. iter_rows(), iter_cols().
6. Font(), PatternFill(), Alignment(), Border().
7. Công thức Excel, biểu đồ và lọc dữ liệu.
Chỉ cần nắm chắc 6 nhóm đầu tiên, bạn đã có thể xây dựng được khá nhiều chương trình Python tự động đọc, ghi và xuất báo cáo Excel rồi.