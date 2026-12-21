Ghép khung 1: Phía Web API (CRUD cơ bản với Entity Framework)
Cú pháp / Khung mẫu:

C#
CSDLTestEntities db = new CSDLTestEntities();

[HttpGet]
public List<SanPham> LayDanhSach() => db.SanPhams.ToList();

[HttpPost]
public bool ThemMoi(int ma, string ten, int gia, int madm)
{
    if (db.SanPhams.FirstOrDefault(x => x.Ma == ma) != null) return false;
    db.SanPhams.Add(new SanPham { Ma = ma, Ten = ten, DonGia = gia, MaDanhMuc = madm });
    db.SaveChanges();
    return true;
}

[HttpPut]
public bool CapNhat(int ma, string ten, int gia, int madm)
{
    SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == ma);
    if (sp == null) return false;
    sp.Ten = ten; sp.DonGia = gia; sp.MaDanhMuc = madm;
    db.SaveChanges();
    return true;
}

[HttpDelete]
public bool Xoa(int id)
{
    SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == id);
    if (sp == null) return false;
    db.SanPhams.Remove(sp);
    db.SaveChanges();
    return true;
}
Cách dùng: Đặt toàn bộ các hàm này trong ApiController (ví dụ SanPhamController), giữ đúng tên tham số khớp với chuỗi truy vấn phía WinForms.

Kết quả giả định: GET trả danh sách JSON; POST trả true khi thêm mã mới (false nếu trùng); PUT và DELETE trả true nếu tìm thấy mã, false nếu không có.

Ghép khung 2: Phía WinForms gọi API GET & đổ ComboBox / DataGridView
Cú pháp / Khung mẫu:

C#
void HienThiSanPham()
{
    string link = "https://localhost:44337/api/sanpham";
    HttpWebRequest request = WebRequest.CreateHttp(link);
    WebResponse response = request.GetResponse();

    DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(SanPham[]));
    SanPham[] arr = js.ReadObject(response.GetResponseStream()) as SanPham[];
    dataGridView1.DataSource = arr;
}

void LoadDanhMuc()
{
    string link = "https://localhost:44337/api/danhmuc";
    HttpWebRequest request = WebRequest.CreateHttp(link);
    WebResponse response = request.GetResponse();

    DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(DanhMuc[]));
    DanhMuc[] arr = js.ReadObject(response.GetResponseStream()) as DanhMuc[];

    cboDanhMuc.DataSource = arr;
    cboDanhMuc.DisplayMember = "TenDanhMuc";
    cboDanhMuc.ValueMember = "MaDanhMuc";
}
Cách dùng: Gọi cả 2 hàm trong Form_Load để nạp danh mục vào ComboBox và nạp bảng sản phẩm lên DataGridView.

Kết quả giả định: cboDanhMuc hiển thị tên danh mục (giá trị ngầm là mã), còn dataGridView1 hiện đầy đủ các dòng sản phẩm từ API.

Ghép khung 3: Phía WinForms gọi API POST (Nút Thêm)
Cú pháp / Khung mẫu:

C#
private void btnThem_Click(object sender, EventArgs e)
{
    string postString = string.Format("?ma={0}&ten={1}&gia={2}&madm={3}",
        txtMaSP.Text, txtTenSP.Text, txtDonGia.Text, cboDanhMuc.SelectedValue);
    string link = "https://localhost:44337/api/sanpham" + postString;

    HttpWebRequest request = WebRequest.CreateHttp(link);
    request.Method = "POST";
    Stream dataStream = request.GetRequestStream();
    dataStream.Close();

    WebResponse response = request.GetResponse();
    DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(bool));
    bool kq = (bool)js.ReadObject(response.GetResponseStream());

    if (kq)
    {
        MessageBox.Show("Thêm thành công!");
        HienThiSanPham();
    }
    else
    {
        MessageBox.Show("Thêm thất bại (trùng mã hoặc lỗi dữ liệu)!");
    }
}
Cách dùng: Ghép tham số từ ô nhập + SelectedValue, gửi POST, đọc bool trả về, báo kết quả và gọi lại HienThiSanPham().

Kết quả giả định: Thêm mã mới trả true, hiện "Thêm thành công!" và cập nhật lưới; trùng mã trả false.

Ghép khung 4: Phía WinForms gọi API PUT (Nút Sửa)
Cú pháp / Khung mẫu:

C#
private void btnSua_Click(object sender, EventArgs e)
{
    string putString = string.Format("?ma={0}&ten={1}&gia={2}&madm={3}",
        txtMaSP.Text, txtTenSP.Text, txtDonGia.Text, cboDanhMuc.SelectedValue);
    string link = "https://localhost:44337/api/sanpham" + putString;

    HttpWebRequest request = WebRequest.CreateHttp(link);
    request.Method = "PUT";
    Stream dataStream = request.GetRequestStream();
    dataStream.Close();

    WebResponse response = request.GetResponse();
    DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(bool));
    bool kq = (bool)js.ReadObject(response.GetResponseStream());

    if (kq)
    {
        MessageBox.Show("Sửa thành công!");
        HienThiSanPham();
    }
    else
    {
        MessageBox.Show("Sửa thất bại (không tìm thấy mã)!");
    }
}
Cách dùng: Y hệt POST nhưng đổi request.Method = "PUT" để khớp với [HttpPut] trên controller.

Kết quả giả định: Có mã trong SQL Server thì trả true, đổi dữ liệu và làm mới DataGridView.

Ghép khung 5: Phía WinForms gọi API DELETE (Nút Xóa)
Cú pháp / Khung mẫu:

C#
private void btnXoa_Click(object sender, EventArgs e)
{
    string link = "https://localhost:44337/api/sanpham?id=" + txtMaSP.Text;

    HttpWebRequest request = WebRequest.CreateHttp(link);
    request.Method = "DELETE";
    Stream dataStream = request.GetRequestStream();
    dataStream.Close();

    WebResponse response = request.GetResponse();
    DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(bool));
    bool kq = (bool)js.ReadObject(response.GetResponseStream());

    if (kq)
    {
        MessageBox.Show("Xóa thành công!");
        HienThiSanPham();
    }
    else
    {
        MessageBox.Show("Xóa thất bại (không tìm thấy mã)!");
    }
}
Cách dùng: Truyền ?id= đúng với tên tham số của [HttpDelete], gửi DELETE, đọc bool và nạp lại danh sách.

Kết quả giả định: Xóa đúng dòng trong bảng, trả true và lưới biến mất dòng đó.

Ghép khung 6: Sự kiện Form_Load & CellClick trên Form WinForms
Cú pháp / Khung mẫu:

C#
private void Form1_Load(object sender, EventArgs e)
{
    LoadDanhMuc();
    HienThiSanPham();
}

private void dataGridView1_CellClick(object sender, DataGridViewCellEventArgs e)
{
    if (e.RowIndex < 0) return;

    int d = e.RowIndex;
    txtMaSP.Text = dataGridView1.Rows[d].Cells[0].Value?.ToString();
    txtTenSP.Text = dataGridView1.Rows[d].Cells[1].Value?.ToString();
    txtDonGia.Text = dataGridView1.Rows[d].Cells[2].Value?.ToString();
    cboDanhMuc.SelectedValue = dataGridView1.Rows[d].Cells[3].Value;
}
Cách dùng: Nạp dữ liệu ngay khi mở form; bấm vào dòng nào thì đẩy dữ liệu dòng đó lên TextBox/ComboBox để Sửa/Xóa nhanh.

Kết quả giả định: Mở form có sẵn danh sách; bấm dòng 0 tự điền 4 ô nhập tương ứng.

Ghép khung 7: Checklist lỗi hay gặp lúc đi thi (30 giây kiểm tra)
Cú pháp / Khung mẫu: Không có code, chỉ là bảng đối chiếu nhanh trước khi nộp bài.

Cách dùng:

Triệu chứng lỗi	Nguyên nhân phổ biến	Cách sửa nhanh
404 Not Found	Sai port HTTPS/HTTP hoặc sai tên controller (api/sanpham)	Copy đúng URL từ trình duyệt lúc chạy Web API
405 Method Not Allowed	Thiếu [HttpPost]/[HttpPut]/[HttpDelete] hoặc sai request.Method	Khớp 1-1 attribute trên API với chuỗi Method ở WinForms
Tham số nhận null / 0	Sai tên query (?id= vs ?ma=)	Đổi tên tham số ở string.Format cho khớp chữ ký hàm API
InvalidCastException ở CellClick	Bấm vào header (e.RowIndex == -1) hoặc ô null	Giữ if (e.RowIndex < 0) return; và dùng ?.ToString()
Không lưu vào SQL Server	Quên db.SaveChanges() hoặc gọi Add/Remove sai DbSet	Kiểm tra lại cuối hàm CRUD có db.SaveChanges()
Kết quả giả định: Giảm tối đa lỗi vặt khi làm bài thực hành giới hạn thời gian.

# Kiểm tra cuối kỳ
**Tạo web API**
```c#
using TaoWebAPI.Models
namespace TaoWebAPI.Controllers
{
    public class SanPhamController : ApiController
    {
        CSDLTestEntrites db = new CSDLTestEntries();

        [HttpGet]
        public List<SanPham> LaySP(){
            return db.SanPhams.ToList();
        }

        [HttpGet]
        public List<SanPham> TimSanPhamTheoDanhMuc(int madm){
            return db.SanPhams.Where(x => x.MaDanhMuc == madm).ToList();
        }

        [HttpGet]
        public SanPham TimSanPhamTheoMa(int ma){
            return db.SanPhams.FirstOrDefault(x => x.Ma == ma);
        }

        [HttpPost]
        public bool ThemMoi(int ma, string ten, int donGia, int madm) {
            SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == ma);
            if(sp == null){
                SanPham sp1 = new SanPham();
                sp1.Ma = ma;
                sp1.Ten = ten;
                sp1.DonGia = donGia;
                sp1.MaDanhMuc = madm;
                db.SanPhams.Add(sp1)
                db.SaveChanges();
                return true;
            }
            return false;
        }

        [HttpPut]
        public bool CapNhat(int ma, string ten, int donGia, int madm) {
            SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == ma);
            if(sp != null){
                sp.Ma = ma;
                sp.Ten = ten;
                sp.DonGia = donGia;
                sp.MaDanhMuc = madm;
                db.SaveChanges();
                return true;
            }
            return false;
        }

        [HttpDelete]
        public bool CapNhat(int ma) {
            SanPham sp = db.SanPhams.FirstOrDefault(x => x.Ma == ma);
            if(sp != null){
                sp.SanPhams.Remove(sp)
                db.SaveChanges();
                return true;
            }
            return false;
        }
    }
}
```
**Sử dụng WebAPI**
```c#
namespace SuDungWebAPI
{
    public partial class Form1 : Form
    {
        public Form1(){
            InitializeComponent();
        }

        public void LoadDataGridView(){
            string link = "https://localhost:44337/api/sanpham";
            HttpWebRequest request = WebRequest.CreateHttp(link);
            DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(SanPham[]));
            object data = js.ReadObject(request.GetResponese().GetResponseStream());

            SanPham[] arr = data as SanPham[];
            dataGridView1.DataSource = arr;
        }

        public void LoadComboBox(){
            string link = "https://localhost:44337/api/danhmuc";
            HttpWebRequest request = WebRequest.CreateHttp(link);
            DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(DanhMuc[]));
            object data = js.ReadObject(request.GetReponse().GetResponseStream());

            DanhMuc[] arr = data as DanhMuc[];
            cbodanhMuc.DataSource = arr;
            cboDanhMuc.ValueMember = "MaDanhMuc";
            cboDanhMuc.DisplayMemer = "TenDanhMuc" 
        }

        public void Form1_Load(object sender, EventArgs e){
            LoadDataGridView();
            LoadCombobox();
        }

        public void btn_TimCkick(object sender, EventArgs e){
            string link = "https://localhost:44337/api/sanpham?madm=" + txtMaDM.Text;
            HttpWebRequest request = WebRequest.CreateHttp(link);
            DataContractJsonSerializer js = new DataContractJsonSerializer(typeof(SanPham[]));
            object data = js.ReadObject(request.GetResponse().GetResponseStream());

            SanPham[] arr = data as SanPham[];
            dataGridView1.DataSource = arr;
        }

        
    }
}
```