- [CSDLTestEntites() (Mở một "cửa kết nối" đại diện cho CSDL qua Entity Framework, sau đó dùng db.TenBang để đọc/thêm/sửa/xóa mà không cần viết SQL tay)](#csdltestentites-mở-một-cửa-kết-nối-đại-diện-cho-csdl-qua-entity-framework-sau-đó-dùng-dbtenbang-để-đọcthêmsửaxóa-mà-không-cần-viết-sql-tay)
  - [.ToList() (Chuyển dữ liệu truy vấn từ bảng trong Entity Framework thành danh sách List để trả về hoặc duyệt từng phần tử (nhớ using System.Linq; nếu cần))](#tolist-chuyển-dữ-liệu-truy-vấn-từ-bảng-trong-entity-framework-thành-danh-sách-list-để-trả-về-hoặc-duyệt-từng-phần-tử-nhớ-using-systemlinq-nếu-cần)
  - [.Where() (Lọc lấy nhiều dòng trong bảng thỏa mãn điều kiện (thường ghép thêm .ToList() ở cuối))](#where-lọc-lấy-nhiều-dòng-trong-bảng-thỏa-mãn-điều-kiện-thường-ghép-thêm-tolist-ở-cuối)
  - [.FirstOrDefault() (Tìm và trả về 1 dòng đầu tiên khớp điều kiện; nếu không tìm thấy dòng nào thì trả về null)](#firstordefault-tìm-và-trả-về-1-dòng-đầu-tiên-khớp-điều-kiện-nếu-không-tìm-thấy-dòng-nào-thì-trả-về-null)
  - [.Add() (Đưa một bản ghi mới tạo vào bộ nhớ theo dõi của Entity Framework)](#add-đưa-một-bản-ghi-mới-tạo-vào-bộ-nhớ-theo-dõi-của-entity-framework)
  - [.SaveChanges() (Chốt và lưu thật sự mọi thay đổi đang chờ trong bộ nhớ Entity Framework (Thêm, Sửa, Xóa) xuống SQL Server. Không gọi lệnh này thì dữ liệu trong bảng không đổi.)](#savechanges-chốt-và-lưu-thật-sự-mọi-thay-đổi-đang-chờ-trong-bộ-nhớ-entity-framework-thêm-sửa-xóa-xuống-sql-server-không-gọi-lệnh-này-thì-dữ-liệu-trong-bảng-không-đổi)
  - [.Remove() (Đánh dấu một bản ghi đã tìm được để xóa khỏi bảng trong Entity Framework)](#remove-đánh-dấu-một-bản-ghi-đã-tìm-được-để-xóa-khỏi-bảng-trong-entity-framework)
- [HttpGet (Đánh dấu hàm API chỉ nhận yêu cầu đọc / lấy dữ liệu qua HTTP GET)](#httpget-đánh-dấu-hàm-api-chỉ-nhận-yêu-cầu-đọc--lấy-dữ-liệu-qua-http-get)
- [HttpPost (Đánh dấu hàm API nhận yêu cầu thêm dữ liệu mới qua HTTP POST)](#httppost-đánh-dấu-hàm-api-nhận-yêu-cầu-thêm-dữ-liệu-mới-qua-http-post)
- [HttpPut (Đánh dấu hàm API nhận yêu cầu cập nhật / sửa dữ liệu qua HTTP PUT)](#httpput-đánh-dấu-hàm-api-nhận-yêu-cầu-cập-nhật--sửa-dữ-liệu-qua-http-put)
- [HttpDelete (Đánh dấu hàm API nhận yêu cầu xóa dữ liệu qua HTTP DELETE)](#httpdelete-đánh-dấu-hàm-api-nhận-yêu-cầu-xóa-dữ-liệu-qua-http-delete)
# CSDLTestEntites() (Mở một "cửa kết nối" đại diện cho CSDL qua Entity Framework, sau đó dùng db.TenBang để đọc/thêm/sửa/xóa mà không cần viết SQL tay)
**Ex**
```c#
CSDLTestEntities db = new CSDLTestEntities();
var ds = db.SanPhams.ToList(); // [ { Ma: 1, Ten: "Quạt trần nhật", DonGia: 2000000, MaDanhMuc: 1 } ]
```
## .ToList() (Chuyển dữ liệu truy vấn từ bảng trong Entity Framework thành danh sách List<T> để trả về hoặc duyệt từng phần tử (nhớ using System.Linq; nếu cần))
**Ex**
```c#
List<DanhMuc> ds = db.DanhMucs.ToList(); // [{ MaDanhMuc: 1, TenDanhMuc: "Điện tử" }, { MaDanhMuc: 2, TenDanhMuc: "Gia dụng" }]
```
## .Where() (Lọc lấy nhiều dòng trong bảng thỏa mãn điều kiện (thường ghép thêm .ToList() ở cuối))
**Syn**
```bash
db.TênBảng.Where(x => điều_kiện).ToList()
```
**Ex**
```C#
List<SanPham> ds = db.SanPhams.Where(x => x.MaDanhMuc == 2).ToList();
// [{"Ma":3,"Ten":"Chảo chiên","DonGia":120000,"MaDanhMuc":2},{"Ma":4,"Ten":"Thùng đựng rác","DonGia":200000,"MaDanhMuc":2}].   
```
## .FirstOrDefault() (Tìm và trả về 1 dòng đầu tiên khớp điều kiện; nếu không tìm thấy dòng nào thì trả về null)
**Syn**:
```bash
db.TênBảng.FirstOrDefault(x => điều_kiện)
```
**Ex**
```C#
SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == 1);
// Kết quả giả định:Nếu có sản phẩm mã 1: sp là { Ma: 1, Ten: "Quạt trần nhật", DonGia: 2000000, MaDanhMuc: 1 }.Nếu không có mã 999: sp là null.
```
## .Add() (Đưa một bản ghi mới tạo vào bộ nhớ theo dõi của Entity Framework)
**Syn**
```bash
db.TênBảng.Add(đối_tượng_mới);
```
**Ex**
```C#
SanPham sp1 = new SanPham();
sp1.Ma = 111;
sp1.Ten = "abc";
sp1.DonGia = 400;
sp1.MaDanhMuc = 1;
db.SanPhams.Add(sp1);
// Kết quả giả định: sp1 nằm trong hàng chờ thêm của db.SanPhams; sau khi gọi db.SaveChanges() thì bảng SanPham có thêm 1 dòng Ma = 111.
```
## .SaveChanges() (Chốt và lưu thật sự mọi thay đổi đang chờ trong bộ nhớ Entity Framework (Thêm, Sửa, Xóa) xuống SQL Server. Không gọi lệnh này thì dữ liệu trong bảng không đổi.)
**Syn**
```bash
db.SaveChanges();
```
**Ex**
```C#
db.SanPhams.Add(sp1);
int soDong = db.SaveChanges();
// Kết quả giả định: soDong bằng 1 (1 dòng mới được ghi vào bảng SanPham trong SQL Server).   
```
## .Remove() (Đánh dấu một bản ghi đã tìm được để xóa khỏi bảng trong Entity Framework)
**Syn**
```bash
db.TênBảng.Remove(đối_tượng_cần_xóa);
```
**Ex**
```C#
SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == 111);
if (sp != null)
{
    db.SanPhams.Remove(sp);
    db.SaveChanges();
}
// Kết quả giả định: Dòng có Ma = 111 bị xóa khỏi bảng SanPham và SaveChanges() trả về
```
# HttpGet (Đánh dấu hàm API chỉ nhận yêu cầu đọc / lấy dữ liệu qua HTTP GET)
**Ex**
```c#
[HttpGet]
public List<SanPham> LaySP()
{
    return db.SanPhams.ToList();
}
// Gọi GET .../api/sanpham trả về danh sách sản phẩm (dạng XML/JSON), ví dụ: [{"Ma":1,"Ten":"Quạt trần nhật","DonGia":2000000,"MaDanhMuc":1}].
```
# HttpPost (Đánh dấu hàm API nhận yêu cầu thêm dữ liệu mới qua HTTP POST)
**Syn**
```bash
[HttpPost]
public KiểuTrảVề TênHàm(...)
```
**Ex**
```C#
[HttpPost]
public bool ThemMoi(int ma, string ten, int gia, int madm)
{
    db.SanPhams.Add(new SanPham { Ma = ma, Ten = ten, DonGia = gia, MaDanhMuc = madm });
    db.SaveChanges();
    return true;
}
// Kết quả giả định: Gọi POST .../api/sanpham/?ma=111&ten=abc&gia=400&madm=1 trả về true (hoặc false nếu mã đã tồn tại).   
```
# HttpPut (Đánh dấu hàm API nhận yêu cầu cập nhật / sửa dữ liệu qua HTTP PUT)
**Syn**
```bash
[HttpPut]
public KiểuTrảVề TênHàm(...)
```
**Ex**
```C#
[HttpPut]
public bool CapNhat(int ma, string ten, int gia, int madm)
{
    SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == ma);
    if (sp != null) { sp.Ten = ten; sp.DonGia = gia; db.SaveChanges(); return true; }
    return false;
}
// Kết quả giả định: Gọi PUT .../api/sanpham/?ma=111&ten=xyz&gia=800&madm=1 trả về true (nếu không tìm thấy mã thì trả về false).   
```
# HttpDelete (Đánh dấu hàm API nhận yêu cầu xóa dữ liệu qua HTTP DELETE)
**Syn**
```bash
[HttpDelete]
public KiểuTrảVề TênHàm(...)
```
**Ex**
```C#
[HttpDelete]
public bool xoa(int id)
{
    SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == id);
    if (sp != null) { db.SanPhams.Remove(sp); db.SaveChanges(); return true; }
    return false;
}
// Kết quả giả định: Gọi DELETE .../api/sanpham?id=111 trả về true (nếu không tìm thấy id thì trả về false).   
```