- [WebRequest.CreateHttp() (Tạo một yêu cầu HTTP từ phía WinForms gửi tới địa chỉ Web API)](#webrequestcreatehttp-tạo-một-yêu-cầu-http-từ-phía-winforms-gửi-tới-địa-chỉ-web-api)
  - [.GetResponse() (Gửi request đi tới Web API và nhận về phản hồi từ server)](#getresponse-gửi-request-đi-tới-web-api-và-nhận-về-phản-hồi-từ-server)
  - [.Method (Chỉ định phương thức HTTP cho HttpWebRequest trước khi gửi lên Web API, vì mặc định CreateHttp tạo yêu cầu kiểu GET.)](#method-chỉ-định-phương-thức-http-cho-httpwebrequest-trước-khi-gửi-lên-web-api-vì-mặc-định-createhttp-tạo-yêu-cầu-kiểu-get)
  - [.GetRequestStream() (Mở luồng gửi dữ liệu từ WinForms lên Web API (thường xuất hiện trong code mẫu POST / PUT của bài thực hành dù tham số đang truyền qua query string).)](#getrequeststream-mở-luồng-gửi-dữ-liệu-từ-winforms-lên-web-api-thường-xuất-hiện-trong-code-mẫu-post--put-của-bài-thực-hành-dù-tham-số-đang-truyền-qua-query-string)
---
# WebRequest.CreateHttp() (Tạo một yêu cầu HTTP từ phía WinForms gửi tới địa chỉ Web API)
**Syn**
```C#
HttpWebRequest request = WebRequest.CreateHttp(link);
```
**Ex**
```C#
string link = "https://localhost:44337/api/sanpham";
HttpWebRequest request = WebRequest.CreateHttp(link);
// Kết quả giả định: request là đối tượng yêu cầu sẵn sàng gửi GET tới .../api/sanpham (hoặc gán thêm request.Method = "POST" / "PUT" / "DELETE").
```
## .GetResponse() (Gửi request đi tới Web API và nhận về phản hồi từ server)
**Syn**
```bash
WebResponse response = request.GetResponse();
```
**Ex**
```c#
HttpWebRequest request = WebRequest.CreateHttp("https://localhost:44337/api/sanpham");
WebResponse response = request.GetResponse();
// Kết quả giả định: response chứa luồng dữ liệu trả về từ API (ví dụ danh sách sản phẩm dạng JSON/XML hoặc giá trị true/false).
```
## .Method (Chỉ định phương thức HTTP cho HttpWebRequest trước khi gửi lên Web API, vì mặc định CreateHttp tạo yêu cầu kiểu GET.)
**Syn**
```bash
request.Method = "POST"; // hoặc "PUT", "DELETE", "GET"
```
**Ex**
```C#
HttpWebRequest request = HttpWebRequest.CreateHttp(link);
request.Method = "POST";
// Kết quả giả định: Yêu cầu gửi tới API được gắn nhãn POST (để chạy đúng hàm [HttpPost] thay vì [HttpGet]).
```
## .GetRequestStream() (Mở luồng gửi dữ liệu từ WinForms lên Web API (thường xuất hiện trong code mẫu POST / PUT của bài thực hành dù tham số đang truyền qua query string).)
**Syn**
```bash
Stream dataStream = request.GetRequestStream();
```
**Ex**
```C#
request.Method = "POST";
Stream dataStream = request.GetRequestStream();
// Kết quả giả định: dataStream được khởi tạo để hoàn tất bước chuẩn bị gửi request (nếu API lỗi hoặc sai method thì dòng này có thể ném ngoại lệ).
```