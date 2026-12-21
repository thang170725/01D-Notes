Tổng hợp các lệnh / quan trọng trong Google Antigravity
Trong Google Antigravity, các lệnh bắt đầu bằng / thường được gọi là Slash Commands. Chúng giúp bạn yêu cầu AI Agent thực hiện một thao tác nhanh mà không cần viết prompt dài.

Có một điểm cần phân biệt:
- Slash Commands (/): Lệnh gọi nhanh một hành động hoặc quy trình.
- Rules: Các quy tắc hướng dẫn AI phải tuân thủ.
- Workflows: Quy trình nhiều bước có thể tái sử dụng.
- Skills: Các kỹ năng chuyên biệt mà Agent có thể sử dụng.
Không nên nhầm tất cả những thứ trên là plugin. Cú pháp và danh sách lệnh còn phụ thuộc phiên bản Antigravity, Agent và các tiện ích được cài đặt.
1. Nhóm lệnh quan trọng nhất nên biết
Đây là những lệnh tôi khuyên bạn nên học trước, đặc biệt khi dùng Antigravity để lập trình, sửa lỗi và phát triển dự án.
A. Lập kế hoạch và phân tích yêu cầu
Lệnh	Chức năng	Khi nào dùng
# /plan (Phân tích dự án và lập kế hoạch trước khi sửa code	Công việc lớn)
**Ex**
```bash
/plan Phân tích dự án hiện tại và đề xuất
cách xây dựng chức năng đăng nhập bằng JWT.
Chưa sửa code, chỉ lập kế hoạch.
Kết quả mong đợi:
- Đọc cấu trúc dự án.
- Xác định file cần thay đổi.
- Đề xuất phương án triển khai.
- Đưa ra các bước thực hiện.
- Chờ bạn xem xét kế hoạch trước khi triển khai.
```
**Ex2**
```bash
Ví dụ 3: Kết hợp hai lệnh
/plan /grill-me
Xây dựng hệ thống quản lý kho hàng.
Đây là cách rất hữu ích: làm rõ yêu cầu trước, sau đó mới lập kế hoạch triển khai. Google Antigravity Docs+1
```
# /grill-me (Hỏi bạn từng câu để làm rõ yêu cầu	Khi yêu cầu chưa rõ)
**Ex**
```bash
/grill-me Tôi muốn xây dựng chức năng
quản lý nhân viên, bao gồm thêm, sửa, xóa,
tìm kiếm và phân quyền.
Agent sẽ hỏi lần lượt các câu như:
- Có những nhóm người dùng nào?
- Nhân viên có những trường dữ liệu gì?
- Ai được phép xóa nhân viên?
- Có cần lưu lịch sử thay đổi không?
```
# /btw (Hỏi câu phụ mà không làm gián đoạn công việc chính	Khi Agent đang chạy)
/antigravity-guide	Hỏi hướng dẫn sử dụng Antigravity	Khi chưa biết cách dùng


B. Thực thi công việc và tự động hóa
Lệnh	Chức năng	Khi nào dùng
# /goal (Tự thực hiện cho đến khi đạt mục tiêu và kiểm chứng kết quả	Muốn Agent làm trọn một nhiệm vụ)
/swarm	Chia công việc cho nhiều Agent song song	Dự án lớn, nhiều phần độc lập
/boost	Tăng cường suy luận bằng nhiều Agent	Bug khó, thuật toán phức tạp
/teamwork	Tổ chức nhóm Agent cho công việc dài hạn	Migration, dự án nhiều giai đoạn
/run-workflow	Chạy quy trình điều phối nhiều Agent	Tác vụ phức tạp nhiều bước
Ví dụ 4: /goal
/goal Sửa toàn bộ lỗi trong chức năng đăng nhập.
Sau khi sửa:
- Chạy kiểm thử.
- Kiểm tra các trường hợp sai mật khẩu.
- Kiểm tra đăng nhập thành công.
- Kiểm tra bảo mật cơ bản.
- Chỉ kết thúc khi xác minh được kết quả.
Khác biệt quan trọng: /goal hướng Agent đến mục tiêu hoàn chỉnh thay vì chỉ trả lời hoặc thực hiện một bước rồi dừng.

Ví dụ 5: /swarm
/swarm Phân tích và cải thiện dự án quản lý kho hàng.

Agent 1: Kiểm tra và cải thiện Backend.
Agent 2: Kiểm tra và cải thiện Frontend.
Agent 3: Kiểm tra cơ sở dữ liệu.
Agent 4: Kiểm thử tích hợp và xác minh kết quả.

Các Agent cần phối hợp, tránh sửa trùng file.
Dùng khi có nhiều phần việc có thể phân chia tương đối độc lập.

Ví dụ 6: /boost
/boost Tìm nguyên nhân gây race condition
trong chức năng xử lý nhiều yêu cầu cập nhật
số lượng tồn kho đồng thời.
Dùng cho những vấn đề khó cần phân tích sâu. Lệnh này yêu cầu gói trả phí.

Ví dụ 7: /teamwork
/teamwork Lập kế hoạch chuyển đổi hệ thống
Backend từ kiến trúc monolith sang modular.
Chia thành các giai đoạn, phân công Agent,
review và kiểm thử từng giai đoạn.
Lệnh này cũng yêu cầu gói trả phí. Google Antigravity Docs+1

C. Kiểm thử và tương tác với trình duyệt
Lệnh	Chức năng	Khi nào dùng
/browser	Giao việc cho Agent sử dụng trình duyệt	Kiểm tra giao diện, website
/diff	Xem các thay đổi trong code	Review trước khi chấp nhận
/agents	Quản lý Agent và Subagent	Theo dõi công việc song song
Ví dụ 8: /browser
/browser Mở website http://localhost:23176

Kiểm tra:
1. Trang chủ có hiển thị không?
2. Các nút có hoạt động không?
3. Form đăng nhập có hoạt động không?
4. Có lỗi JavaScript trên Console không?
5. Chụp ảnh màn hình kết quả.
Rất hữu ích khi phát triển Frontend vì Agent có thể kiểm tra website thực tế thay vì chỉ đọc code.

Ví dụ 9: /diff
/diff
Xem lại:
- File nào đã bị sửa.
- Nội dung nào được thêm hoặc xóa.
- Các thay đổi giữa những phiên làm việc.
Ví dụ 10: /agents
/agents
Dùng để chuyển đổi custom agent hoặc theo dõi các subagent đang chạy (trên CLI).
Google Antigravity Docs+1
D. Quản lý phiên làm việc và bộ nhớ ngữ cảnh
Lệnh	Chức năng	Khi nào dùng
# /compact (Tóm tắt cuộc hội thoại để giải phóng context	Chat quá dài)
**Ex**
```bash
/compact Giữ lại:
- Kiến trúc dự án.
- Các file đã thay đổi.
- Những lỗi đã xử lý.
- Những lỗi còn tồn tại.
- Các bước tiếp theo.

Sau đó tiếp tục phát triển chức năng quản lý nhân viên.
Đặc biệt hữu ích khi bạn làm một dự án trong nhiều ngày và cuộc hội thoại đã quá dài.
```
# /context (Xem mức sử dụng dung lượng ngữ cảnh)
/resume	Mở lại phiên làm việc cũ	Tiếp tục công việc trước đó


Ví dụ 12: /resume
/resume
Dùng trên CLI để tìm và mở lại phiên làm việc trước đó.
Google Antigravity Docs+1
E. Tùy chỉnh Agent và plugin
Lệnh	Chức năng	Khi nào dùng
/plugin	Quản lý plugin, tìm và cài plugin	Muốn mở rộng khả năng
/learn	Đề xuất chuyển kinh nghiệm thành Rule hoặc Skill	Muốn Agent học quy tắc làm việc
/agy-customizations	Hướng dẫn tạo và quản lý tùy chỉnh	Xây dựng hệ thống Agent riêng
/theme	Tùy chỉnh giao diện/theme	Muốn thay đổi giao diện
Ví dụ 13: /plugin
/plugin
Mở chức năng quản lý plugin và Marketplace.

Ví dụ 14: /learn
/learn Từ nay khi sửa code:
- Không tự ý xóa chức năng đang hoạt động.
- Ưu tiên tái sử dụng code hiện có.
- Phải kiểm tra các chức năng liên quan.
- Phải chạy test sau khi sửa.
Agent sẽ đề xuất cách lưu những kinh nghiệm này thành Rule hoặc Skill để tái sử dụng. Bạn có thể xem xét đề xuất trước khi chấp nhận.

Ví dụ 15: /agy-customizations
/agy-customizations
Tạo một Skill chuyên kiểm tra chất lượng
code Python và FastAPI.
Dùng khi bạn muốn xây dựng quy trình làm việc có thể tái sử dụng thay vì phải viết lại prompt mỗi lần. Google Antigravity Docs+1

F. Lên lịch và tạo giao diện tương tác
Lệnh	Chức năng	Khi nào dùng
/schedule	Lên lịch thực hiện nhiệm vụ một lần hoặc định kỳ	Tự động kiểm tra công việc
/automation	Tạo tác vụ tự động chạy nền	Công việc lặp lại
/generative_ui	Tạo biểu đồ, sơ đồ hoặc widget tương tác	Minh họa dữ liệu, quy trình
Ví dụ 16: /schedule
/schedule "0 9 * * 1-5"
Kiểm tra các lỗi còn tồn tại trong dự án,
tổng hợp tiến độ và báo cáo những việc cần xử lý.
Ví dụ trên đặt lịch 9 giờ sáng từ thứ Hai đến thứ Sáu (theo múi giờ cấu hình của hệ thống).

Ví dụ 17: /automation
/automation
Tạo automation kiểm tra tình trạng các API
của dự án mỗi ngày và tổng hợp lỗi.
Ví dụ 18: /generative_ui
/generative_ui
Tạo dashboard tương tác thể hiện:
- Tổng số nhân viên.
- Số lượng sản phẩm tồn kho.
- Biểu đồ nhập xuất kho.
- Biểu đồ doanh thu theo tháng.
Google Antigravity Docs+1
2. Một số lệnh khác ít dùng hơn
Đây là những lệnh bạn có thể gặp trong Antigravity CLI hoặc các môi trường nhất định.
Lệnh	Công dụng
/voice	Nhập lệnh bằng giọng nói
/model	Chọn model AI (CLI)
/effort	Điều chỉnh mức độ suy luận (CLI)
/permissions	Quản lý quyền thực thi công cụ (CLI)
/usage	Kiểm tra mức sử dụng/quota (CLI)
/credits	Xem số credit còn lại (CLI)
/title	Bật/tắt tiêu đề cửa sổ terminal (CLI)
/statusline	Tùy chỉnh thanh trạng thái (CLI)
/changelog	Xem thay đổi phiên bản (CLI)
Lưu ý: Không phải tất cả lệnh trên đều xuất hiện trong Antigravity IDE. Một số dành riêng cho CLI. Google Antigravity Docs+1

3. Cách kết hợp các lệnh để làm việc hiệu quả
Theo tôi, đây mới là phần đáng học nhất. Thay vì nhớ từng lệnh riêng lẻ, hãy nhớ các chuỗi công việc sau.
Quy trình 1: Phát triển chức năng mới
1. /grill-me
   
   Làm rõ yêu cầu, nghiệp vụ, dữ liệu.
2. /plan
   
   Phân tích dự án và lập kế hoạch.
3. /goal
   
   Triển khai chức năng đến khi hoàn thành.
4. /browser
   
   Kiểm tra giao diện thực tế.
5. /diff
   
   Review những thay đổi trước khi chấp nhận.
 Sao chép prompt mẫuQuy trình 2: Sửa lỗi trong dự án
1. /plan – Phân tích nguyên nhân lỗi.
2. /boost – Phân tích sâu nếu lỗi phức tạp.
3. /goal – Sửa lỗi và chạy test.
4. /diff – Kiểm tra các file bị thay đổi.
Quy trình 3: Làm việc dài hạn
1. /plan – Xác định hướng phát triển.
2. /swarm – Chia việc cho nhiều Agent.
3. /compact – Tóm tắt context khi hội thoại dài.
4. /learn – Lưu những quy tắc làm việc hữu ích.
4. Phân biệt Slash Commands, Rules, Skills và Plugins
Đây là bốn khái niệm rất dễ nhầm lẫn.
Thành phần	Bản chất	Ví dụ
Slash Commands	Gọi hành động nhanh	/plan
Rules	Quy định Agent phải tuân thủ	Không tự ý xóa code
Skills	Hướng dẫn chuyên môn có thể tái sử dụng	Skill phân tích SQL
Plugins	Gói mở rộng công cụ và khả năng	Plugin tích hợp dịch vụ bên ngoài
Ví dụ thực tế:

Bạn muốn Agent luôn viết code Python theo chuẩn PEP 8.
- Dùng Rule để quy định điều này.
- Dùng Skill để hướng dẫn Agent quy trình review code Python.
- Dùng Plugin nếu muốn bổ sung công cụ hoặc tích hợp dịch vụ.
- Dùng /learn để đề xuất lưu kinh nghiệm thành Rule hoặc Skill.
Một lưu ý: Skills đã cài đặt cũng có thể xuất hiện trong menu / dưới dạng /<skill-name>. Vì vậy, không phải cứ thấy một lệnh bắt đầu bằng / là lệnh tích hợp sẵn. Google Antigravity Docs+1

5. Cheat sheet – Những lệnh nên nhớ
15 lệnh đáng nhớ nhất
Nên học
/plan
Lập kế hoạch
/grill-me
Làm rõ yêu cầu
/goal
Tự thực hiện đến khi hoàn thành
/browser
Kiểm tra website
/diff
Review code
/swarm
Chia việc nhiều Agent
/boost
Suy luận chuyên sâu
/compact
Thu gọn context
/btw
Hỏi câu phụ
/resume
Tiếp tục phiên cũ
/learn
Lưu kinh nghiệm thành Rule/Skill
/plugin
Quản lý plugin
/agents
Quản lý Agent
/schedule
Lên lịch
/agy-customizations
Tùy chỉnh Agent
 Sao chép toàn bộ cheat sheet
Mẹo quan trọng: Trong Antigravity, bạn chỉ cần gõ / vào ô chat, sau đó gõ tiếp vài ký tự để lọc danh sách lệnh đang thực sự khả dụng. Đây là cách đáng tin cậy nhất để biết lệnh nào được hỗ trợ trong phiên bản và môi trường hiện tại của bạn.

Tài liệu chính thức:
- Slash Commands – Google Antigravity
- Commands & Keyboard Shortcuts
- Antigravity Features
Đề xuất: Nếu mục tiêu của bạn là sử dụng Antigravity để phát triển dự án Python, FastAPI, SQL và Frontend, hãy ưu tiên thành thạo /plan, /grill-me, /goal, /browser, /diff, /compact và /learn trước. Đây là nhóm lệnh có giá trị sử dụng hàng ngày cao nhất.

Đúng! Bạn hiểu gần chính xác rồi. /compact giúp giảm lượng token ngữ cảnh (context tokens) mà Agent phải xử lý khi tiếp tục hội thoại, nhờ đó có thể giảm chi phí token trong những trường hợp tính phí theo lượng token.

Tuy nhiên, có một điểm quan trọng cần hiểu.
1. /compact hoạt động như thế nào?
Giả sử bạn đang làm việc với Antigravity trong dự án Python:
Trước khi compact
Context đã sử dụng (minh họa)
80.000
- Nhiều câu hỏi và câu trả lời cũ.
- Code đã gửi trước đó.
- Các lỗi đã xử lý.
- Những yêu cầu đã hoàn thành.
  
  Sau khi compact
  Context đã sử dụng (minh họa)
  15.000
- Tóm tắt kiến trúc dự án.
- Những file quan trọng.
- Những công việc đã hoàn thành.
- Những lỗi còn tồn tại.
- Nhiệm vụ tiếp theo.
  Số liệu minh họa, không phải mức giảm cố định của Antigravity.
Thay vì giữ toàn bộ lịch sử hội thoại, Agent tạo một bản tóm tắt để tiếp tục làm việc.
2. Có tiết kiệm token không?
Khoản sử dụng	Tác động của compact
Token lịch sử hội thoại	Có thể giảm đáng kể
Token đầu vào ở các lượt sau	Có thể giảm
Token tạo câu trả lời mới	Không tự giảm
Token đọc file, code mới	Vẫn phát sinh
Token suy luận	Vẫn phát sinh
Lưu ý: Compact không đồng nghĩa với xóa toàn bộ lịch sử hay bảo đảm giảm chi phí. Nó chủ yếu tối ưu phần ngữ cảnh được đưa vào các lượt tiếp theo.
3. Cách sử dụng /compact hiệu quả
Tôi khuyên bạn nên yêu cầu Agent giữ lại các thông tin quan trọng khi compact.

Ví dụ:
/compact

Khi tóm tắt, hãy giữ lại:

1. Mục tiêu chính của dự án.
2. Kiến trúc và cấu trúc thư mục.
3. Công nghệ và phiên bản đang sử dụng.
4. Các file đã sửa và nội dung thay đổi.
5. Những lỗi đã xử lý.
6. Những lỗi chưa xử lý.
7. Các quyết định kỹ thuật đã thống nhất.
8. Công việc tiếp theo cần thực hiện.

Loại bỏ các đoạn trao đổi không còn cần thiết.
Không làm mất các thông tin quan trọng để tiếp tục code.
4. Khi nào nên compact?
Tình huống	Khuyến nghị
Mới bắt đầu hội thoại	Chưa cần
Trao đổi ngắn, ít code	Chưa cần
Đã hoàn thành một chức năng lớn	Nên compact
Đã sửa nhiều file, nhiều lỗi	Nên compact
Context gần đầy	Nên compact
Chuyển sang giai đoạn phát triển mới	Nên compact
5. Một mẹo rất hữu ích khi làm dự án dài hạn
Ngoài /compact, bạn nên yêu cầu Agent duy trì một file PROJECT_CONTEXT.md trong thư mục dự án.

File này ghi lại:
# PROJECT CONTEXT

## 1. Mục tiêu dự án

## 2. Tech stack

## 3. Kiến trúc hệ thống

## 4. Cấu trúc thư mục

## 5. Các chức năng đã hoàn thành

## 6. Các lỗi đang tồn tại

## 7. Những quyết định kỹ thuật

## 8. Công việc tiếp theo
Khi bắt đầu một phiên làm việc mới, Agent có thể đọc file này để nắm lại bối cảnh thay vì phải dựa vào toàn bộ lịch sử chat cũ.

Kết luận: /compact rất hữu ích để tối ưu context và có thể tiết kiệm token. Nhưng nếu làm dự án kéo dài nhiều ngày, kết hợp /compact với PROJECT_CONTEXT.md sẽ giúp bạn quản lý ngữ cảnh tốt hơn nhiều.

Bạn nên dùng /context trước /compact để kiểm tra mức sử dụng context hiện tại (nếu phiên bản Antigravity của bạn hỗ trợ lệnh này).

Quy trình:
/context
Kiểm tra lượng context đang sử dụng.

Sau đó:
/compact
Thu gọn lịch sử hội thoại.

Rồi kiểm tra lại:
/context
Để xem mức context sau khi thu gọn.

Lưu ý: /context không nhất thiết phản ánh tổng số token bạn bị tính phí. Context và billing token là hai khái niệm khác nhau. Nếu không tìm thấy /context trong menu khi gõ /, hãy kiểm tra lệnh /usage hoặc bảng thông tin sử dụng của Antigravity.