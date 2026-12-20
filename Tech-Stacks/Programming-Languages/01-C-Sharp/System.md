- [System Introduction (là thư viện chứa các chức năng cơ bản có sẵn trong C sharp giúp lập trình viên không phải tự viết lại từ đầu)](#system-introduction-là-thư-viện-chứa-các-chức-năng-cơ-bản-có-sẵn-trong-c-sharp-giúp-lập-trình-viên-không-phải-tự-viết-lại-từ-đầu)
- [Xml (là namespace dùng để đọc ghi tạo và xử lý dữ liệu XML)](#xml-là-namespace-dùng-để-đọc-ghi-tạo-và-xử-lý-dữ-liệu-xml)
  - [XmlDocument (đại diện cho toàn bộ tài liệu XML)](#xmldocument-đại-diện-cho-toàn-bộ-tài-liệu-xml)
    - [.Load()	(Đọc XML từ file)](#loadđọc-xml-từ-file)
      - [Save()	(Lưu XML xuống file)](#savelưu-xml-xuống-file)
      - [CreateElement() (Tạo phần tử XML)](#createelement-tạo-phần-tử-xml)
        - [InnerText (Lấy hoặc gán nội dung văn bản)](#innertext-lấy-hoặc-gán-nội-dung-văn-bản)
        - [InnerXml (Lấy hoặc gán nội dung XML bên trong)](#innerxml-lấy-hoặc-gán-nội-dung-xml-bên-trong)
        - [Attributes (Truy cập các thuộc tính của phần tử)](#attributes-truy-cập-các-thuộc-tính-của-phần-tử)
        - [Name (Lấy tên phần tử)](#name-lấy-tên-phần-tử)
      - [CreateAttribute() (Tạo thuộc tính XML)](#createattribute-tạo-thuộc-tính-xml)
      - [DocumentElement (Lấy phần tử gốc)](#documentelement-lấy-phần-tử-gốc)
      - [XmlElement (Đại diện cho một phần tử XML)](#xmlelement-đại-diện-cho-một-phần-tử-xml)
      - [XmlAttribute (Tạo và quản lý thuộc tính của phần tử XML)](#xmlattribute-tạo-và-quản-lý-thuộc-tính-của-phần-tử-xml)
  - [XmlNode (Đại diện cho một nút trong tài liệu XML)](#xmlnode-đại-diện-cho-một-nút-trong-tài-liệu-xml)
  - [XmlNodeList (Đại diện cho danh sách nút trong tài liệu XML)](#xmlnodelist-đại-diện-cho-danh-sách-nút-trong-tài-liệu-xml)
      - [AppendChild() (Thêm nút con)](#appendchild-thêm-nút-con)
      - [RemoveChild() (Xóa nút con)](#removechild-xóa-nút-con)
      - [ReplaceChild() (Thay nút cũ bằng nút mới)](#replacechild-thay-nút-cũ-bằng-nút-mới)
      - [SelectSingleNode() (Tìm một nút theo XPath)](#selectsinglenode-tìm-một-nút-theo-xpath)
      - [SelectNodes() (Tìm nhiều nút theo XPath)](#selectnodes-tìm-nhiều-nút-theo-xpath)
  - [DataSource, DisplayMember,](#datasource-displaymember)
  - [ValueMember (ComboBox \& DataGridView)](#valuemember-combobox--datagridview)
  - [cboDanhMuc.SelectedValue](#cbodanhmucselectedvalue)
  - [dataGridView1\_CellClick \& Rows\[d\].Cells\[i\].ValueCú pháp:C#private void dataGridView1\_CellClick(object sender, DataGridViewCellEventArgs e)](#datagridview1_cellclick--rowsdcellsivaluecú-phápcprivate-void-datagridview1_cellclickobject-sender-datagridviewcelleventargs-e)
- [Runtime](#runtime)
  - [Serialization](#serialization)
    - [DataContractJsonSerializer (Tạo bộ đọc/chuyển dữ liệu JSON trả về từ Web API thành đối tượng, mảng hoặc kiểu bool trong C# WinForms)](#datacontractjsonserializer-tạo-bộ-đọcchuyển-dữ-liệu-json-trả-về-từ-web-api-thành-đối-tượng-mảng-hoặc-kiểu-bool-trong-c-winforms)
      - [.ReadObject(...) (Đọc luồng dữ liệu trả về từ API (thông qua GetResponseStream()) và biến nó thành đối tượng C# theo kiểu đã khai báo ở DataContractJsonSerializer.)](#readobject-đọc-luồng-dữ-liệu-trả-về-từ-api-thông-qua-getresponsestream-và-biến-nó-thành-đối-tượng-c-theo-kiểu-đã-khai-báo-ở-datacontractjsonserializer)
      - [.GetResponseStream() (Mở luồng dữ liệu (stream) từ phản hồi HTTP trả về của Web API để truyền thẳng cho ReadObject(...) đọc.)](#getresponsestream-mở-luồng-dữ-liệu-stream-từ-phản-hồi-http-trả-về-của-web-api-để-truyền-thẳng-cho-readobject-đọc)
---
# System Introduction (là thư viện chứa các chức năng cơ bản có sẵn trong C sharp giúp lập trình viên không phải tự viết lại từ đầu)
**Ex** 
```bash
nhập dữ liệu, in ra màn hình, xử lý chuỗi, tính toán, lấy ngày giờ và xử lý lỗi.
```
# Xml (là namespace dùng để đọc ghi tạo và xử lý dữ liệu XML)
**Ex**
```bash
- Đọc dữ liệu từ file XML.
- Tạo và chỉnh sửa file XML.
- Tìm kiếm dữ liệu trong XML.
- Phân tích cấu trúc XML.
```
## XmlDocument (đại diện cho toàn bộ tài liệu XML)
**Syn**
```bash
XmlDocument doc = new XmlDocument();
```
### .Load()	(Đọc XML từ file)
**Ex**
```c#
XmlDocument doc = new XmlDocument();
string duongDanFile = @"D:\HanoiUniversityOfIndustryCourse\HK7\tich_hop_htpm\Tx2\XMLFile1.xml";

private void HienThi(object sender, EventArgs e)
{
    // 1. load file xml
    doc.Load(duongDanFile);
}
```
#### Save()	(Lưu XML xuống file)
#### CreateElement() (Tạo phần tử XML)
**Ex**
```c#
XmlElement ho = doc.CreateElement("ho");

ho.InnerText = "Nguyen Van";

MessageBox.Show(ho.InnerText); // Nguyen Van
```
##### InnerText (Lấy hoặc gán nội dung văn bản)
**Ex**
```csharp
XmlElement ho = doc.CreateElement("ho");

ho.InnerText = "Nguyen Van";

MessageBox.Show(ho.InnerText); // Nguyen Van
```
##### InnerXml (Lấy hoặc gán nội dung XML bên trong)
##### Attributes (Truy cập các thuộc tính của phần tử)
##### Name (Lấy tên phần tử)
#### CreateAttribute() (Tạo thuộc tính XML)
#### DocumentElement (Lấy phần tử gốc)
**Ex**
```xml
<ds>
    <nhanvien manv="NV01"/>
</ds>
```
```csharp
XmlElement theGoc = doc.DocumentElement; // theGoc đại diện cho thẻ <ds>.
```
#### XmlElement (Đại diện cho một phần tử XML)
**Syn**
```csharp
XmlElement nhanVien = doc.CreateElement("nhanvien"); // Kết quả tạo ra phần tử: <nhanvien />
```
#### XmlAttribute (Tạo và quản lý thuộc tính của phần tử XML)
**Ex**
```xml
<nhanvien manv="NV01"/>
```
```csharp
XmlAttribute maNV = doc.CreateAttribute("manv"); // Tạo thuộc tính tên manv.

maNV.InnerText = "NV01"; // Gán giá trị thuộc tính.
```
## XmlNode (Đại diện cho một nút trong tài liệu XML)
## XmlNodeList (Đại diện cho danh sách nút trong tài liệu XML)
#### AppendChild() (Thêm nút con)
#### RemoveChild() (Xóa nút con)
#### ReplaceChild() (Thay nút cũ bằng nút mới)
#### SelectSingleNode() (Tìm một nút theo XPath)
**Syn**
XmlNode node = doc.SelectSingleNode("đường_dẫn_XPath");
#### SelectNodes() (Tìm nhiều nút theo XPath)
**Syn**
```bash
XmlNodeList danhSach = doc.SelectNodes("đường_dẫn_XPath");
```
**Ex**
```xml
<ds>
    <nhanvien manv="NV01">
        <hoten>
            <ho>Nguyen</ho>
            <ten>An</ten>
        </hoten>
        <diachi>Ha Noi</diachi>
    </nhanvien>

    <nhanvien manv="NV02">
        <hoten>
            <ho>Tran</ho>
            <ten>Binh</ten>
        </hoten>
        <diachi>Da Nang</diachi>
    </nhanvien>
</ds>
```
```c#
XmlNodeList danhSach = doc.SelectNodes("/ds/nhanvien");

foreach (XmlNode nv in danhSach)
{
    MessageBox.Show(nv.Attributes["manv"].Value);
}

// Kết quả:
// NV01
// NV02
```

4. Lấy dữ liệu bên trong thẻ XML
Ví dụ:
<nhanvien manv="NV01">
    <hoten>
        <ho>Nguyen</ho>
        <ten>An</ten>
    </hoten>
    <diachi>Ha Noi</diachi>
</nhanvien>


Cách 1: Dùng SelectSingleNode()
XmlNode nv = doc.SelectSingleNode(
    "/ds/nhanvien[@manv='NV01']"
);

if (nv != null)
{
    string diaChi = nv.SelectSingleNode("diachi").InnerText;

    MessageBox.Show(diaChi);
}


Kết quả:
Ha Noi


Ở đây:
- nv: Nút nhân viên.
- SelectSingleNode("diachi"): Tìm thẻ địa chỉ bên trong nhân viên.
- InnerText: Lấy nội dung của thẻ.
Cách 2: Dùng Attributes
Lấy mã nhân viên:
string ma = nv.Attributes["manv"].Value;


Kết quả:
NV01


So sánh hai cách:
// Lấy nội dung thẻ
string diaChi = nv.SelectSingleNode("diachi").InnerText;

// Lấy giá trị thuộc tính
string ma = nv.Attributes["manv"].Value;


Đây là hai cách rất hay gặp trong đề thi.

5. Kết hợp XML với DataGridView
Đây là ví dụ thực tế để đưa dữ liệu XML lên bảng.
private void HienThi()
{
    doc.Load(duongDanFile);

    table.Rows.Clear();

    XmlNodeList danhSach = doc.SelectNodes("/ds/nhanvien");

    foreach (XmlNode nv in danhSach)
    {
        string ma = nv.Attributes["manv"].Value;

        string ho = nv.SelectSingleNode("hoten/ho").InnerText;

        string ten = nv.SelectSingleNode("hoten/ten").InnerText;

        string diaChi = nv.SelectSingleNode("diachi").InnerText;

        table.Rows.Add(ma, ho, ten, diaChi);
    }
}


Giải thích luồng chạy:
1. Đọc file XML bằng Load().
2. Xóa dữ liệu cũ trên DataGridView bằng Rows.Clear().
3. Lấy danh sách nhân viên bằng SelectNodes().
4. Dùng foreach duyệt từng nhân viên.
5. Lấy mã, họ, tên và địa chỉ.
6. Dùng Rows.Add() đưa dữ liệu lên bảng.
Kết quả hiển thị:
Danh sách nhân viên
Mã NV	Họ	Tên	Địa chỉ
NV01	Nguyen	An	Ha Noi
NV02	Tran	Binh	Da Nang


Lưu ý: Ví dụ trên giả sử XML có đầy đủ các thẻ và thuộc tính cần thiết. Nếu dữ liệu có thể thiếu, cần kiểm tra null trước khi gọi .InnerText hoặc .Value.

## DataSource, DisplayMember, 
## ValueMember (ComboBox & DataGridView)
Cú pháp:

C#
dataGridView1.DataSource = mảng_hoặc_list;
cboDanhMuc.DataSource = mảng_hoặc_list;
cboDanhMuc.DisplayMember = "TênCộtHiểnThị";
cboDanhMuc.ValueMember = "TênCộtGiáTrị";
Cách dùng: Đổ dữ liệu đã nhận từ API lên lưới DataGridView hoặc danh sách thả xuống ComboBox (hiển thị tên cho người dùng nhìn, nhưng lấy mã qua SelectedValue để gửi API).

Ví dụ:

C#
cboDanhMuc.DataSource = arr1;
cboDanhMuc.DisplayMember = "TenDanhMuc";
cboDanhMuc.ValueMember = "MaDanhMuc";
Kết quả giả định: cboDanhMuc hiện "Điện tử", "Gia dụng"; khi chọn "Gia dụng" thì cboDanhMuc.SelectedValue trả về
valueMember, displayMenber dùng như thế nào, không hiểu
Hãy tưởng tượng ComboBox giống như một cuốn danh bạ / menu có 2 mặt:

Mặt trước (người dùng nhìn thấy): chữ dễ đọc → DisplayMember

Mặt sau (code dùng để lưu/gửi API): mã số định danh → ValueMember

Khi thêm sản phẩm, SQL Server / Web API thường cần MaDanhMuc (ví dụ 1, 2), chứ không lưu chuỗi "Gia dụng". Hai thuộc tính này giúp tách biệt 2 việc đó.

Ví dụ dữ liệu từ API
Giả sử API trả về mảng DanhMuc[]:

MaDanhMuc	TenDanhMuc
1	Điện tử
2	Gia dụng
Cách gán trong WinForms
C#
cboDanhMuc.DataSource = arr;               // 1. Nạp nguồn dữ liệu
cboDanhMuc.DisplayMember = "TenDanhMuc"; // 2. Hiện cột này lên danh sách
cboDanhMuc.ValueMember = "MaDanhMuc";     // 3. Lấy cột này làm giá trị ngầm
Lúc chọn "Gia dụng" trên giao diện:

cboDanhMuc.Text → "Gia dụng"

cboDanhMuc.SelectedValue → 2 (đây là thứ đem ghép vào ?madm=...)

3 lỗi khiến hay bị nhầm / không ra giá trị
Gõ sai tên cột (phân biệt chữ hoa/thường trong chuỗi): Nếu model có MaDanhMuc mà gõ "maDanhMuc" hoặc "MaDM" thì SelectedValue dễ bị null hoặc lỗi.

Gán DisplayMember / ValueMember trước khi DataSource (hoặc gán lại DataSource nhiều lần): Luôn đặt DataSource xong rồi mới gán 2 thuộc tính kia cho ổn định.

Nhầm SelectedItem với SelectedValue: SelectedValue trả về giá trị cột khóa (2), còn SelectedItem trả về cả object DanhMuc.

Lưu ý nhỏ: khi đi thi, nếu DataSource vừa đổ xong ở Form_Load, SelectedValue có lúc chưa kịp ép kiểu ngay lúc đầu; lúc bấm nút Thêm/Sửa thì thường đã ổn định.
## cboDanhMuc.SelectedValue
Cú pháp:

C#
cboDanhMuc.SelectedValue
Cách dùng: Lấy giá trị mã (đã khai báo ở ValueMember) của mục đang được chọn trong ComboBox để ghép tham số gọi API Thêm/Sửa.

Ví dụ:

C#
string postString = string.Format("?ma={0}&ten={1}&gia={2}&madm={3}",
    txtMaSP.Text, txtTenSP.Text, txtDonGia.Text, cboDanhMuc.SelectedValue);
Kết quả giả định: Nếu trên ComboBox đang chọn "Gia dụng" (có MaDanhMuc = 2), cboDanhMuc.SelectedValue trả về 2, tạo chuỗi "...&madm=2".
## dataGridView1_CellClick & Rows[d].Cells[i].ValueCú pháp:C#private void dataGridView1_CellClick(object sender, DataGridViewCellEventArgs e)
{
    int d = e.RowIndex;
    txtMaSP.Text = dataGridView1.Rows[d].Cells[0].Value.ToString();
}
Cách dùng: Đổ dữ liệu của dòng người dùng vừa bấm trên lưới DataGridView ngược lên các ô nhập (TextBox, ComboBox) để tiện Sửa hoặc Xóa (nhớ kiểm tra e.RowIndex >= 0 khi đi thi để tránh bấm nhầm tiêu đề cột bị lỗi).Ví dụ:C#int d = e.RowIndex;
txtMaSP.Text = dataGridView1.Rows[d].Cells[0].Value.ToString();
txtTenSP.Text = dataGridView1.Rows[d].Cells[1].Value.ToString();
txtDonGia.Text = dataGridView1.Rows[d].Cells[2].Value.ToString();
cboDanhMuc.SelectedValue = dataGridView1.Rows[d].Cells[3].Value;
Kết quả giả định: Bấm vào dòng Quạt trần nhật (Ma = 1, DonGia = 2000000, MaDanhMuc = 1) thì txtMaSP hiện "1", txtTenSP hiện "Quạt trần nhật", txtDonGia hiện "2000000", cboDanhMuc chọn đúng danh mục 1.   
MessageBox.Show(...) & gọi lại hàm nạp dữ liệu (ví dụ HienThi())
Cú pháp:

C#
MessageBox.Show("Nội dung thông báo");
TenHamLoadLaiDuLieu();
Cách dùng: Báo kết quả Thêm / Sửa / Xóa cho người dùng trên WinForms, rồi gọi lại hàm lấy dữ liệu (GET) để lưới DataGridView cập nhật ngay dòng mới.

Ví dụ:

C#
if (kq == true)
{
    MessageBox.Show("Thêm thành công!");
    HienThiSanPham();
}
else
{
    MessageBox.Show("Thêm thất bại!");
}
Kết quả giả định: Hiện hộp thoại "Thêm thành công!"; sau khi bấm OK, DataGridView tự hiển thị thêm sản phẩm vừa tạo.
# Runtime
## Serialization
### DataContractJsonSerializer (Tạo bộ đọc/chuyển dữ liệu JSON trả về từ Web API thành đối tượng, mảng hoặc kiểu bool trong C# WinForms)
**Syn**
```bash
DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(KiểuDữLiệu));
```
**Ex**
```c#
DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(SanPham[]));
// Kết quả giả định: js sẵn sàng đọc chuỗi JSON [{"Ma":1,"Ten":"Quạt trần nhật"}] thành mảng SanPham[] (hoặc đọc true thành bool).
```
#### .ReadObject(...) (Đọc luồng dữ liệu trả về từ API (thông qua GetResponseStream()) và biến nó thành đối tượng C# theo kiểu đã khai báo ở DataContractJsonSerializer.)
**Syn**
```bash
object data = js.ReadObject(stream);

```
**Ex**
```python
object data = js.ReadObject(response.GetResponseStream());
SanPham[] arr = data as SanPham[];
# Kết quả giả định: data chứa mảng 2 sản phẩm và ép kiểu as SanPham[] thành arr có arr.Length == 2 (với bool thì ép (bool)data ra true).
```
#### .GetResponseStream() (Mở luồng dữ liệu (stream) từ phản hồi HTTP trả về của Web API để truyền thẳng cho ReadObject(...) đọc.)
**Syn**
```bash
Stream stream = response.GetResponseStream();
```
**Ex**
```C#
WebResponse response = request.GetResponse();
DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(SanPham[]));
SanPham[] arr = js.ReadObject(response.GetResponseStream()) as SanPham[];
// Kết quả giả định: arr nhận được mảng sản phẩm từ API, ví dụ arr[0].Ten là "Quạt trần nhật" (hoặc khi gọi POST/PUT/DELETE trả về bool thì ép (bool) ra true).
```