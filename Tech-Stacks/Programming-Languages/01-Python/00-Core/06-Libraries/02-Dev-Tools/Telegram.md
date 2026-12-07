- [Thư viện Telegram trong Python là gì? Cách sử dụng và các lệnh thường gặp](#thư-viện-telegram-trong-python-là-gì-cách-sử-dụng-và-các-lệnh-thường-gặp)
---
# Python-telegram-bot Introduction (dùng để lập trình bot Telegram giúp Python có thể tự động gửi tin nhắn nhận tin nhắn trả lời người dùng gửi ảnh tài liệu và thực hiện các công việc tự động khác thông qua Telegram)
**Ex**
```bash
- Bạn nhắn /start cho bot → bot tự động chào bạn.
- Bạn nhắn hello → bot trả lời Xin chào!.
- Bạn gửi một file Excel → bot nhận file và xử lý bằng Python.
- Bạn chạy một chương trình Python → chương trình tự động gửi thông báo đến Telegram của bạn.
- Bạn xây dựng AI chatbot → người dùng nhắn tin trên Telegram và AI trả lời.
```
# Installation
**Mở Terminal hoặc CMD:**
```bash
pip install python-telegram-bot
```
# .__version__
**Ex**
```py
import telegram
print(telegram.__version__) # 22.5
```
# Ask
## Tạo Telegram Bot và lấy Token
```bash
Trước khi viết Python, bạn cần tạo một bot.
```
**Thực hiện**
```bash
1. Mở Telegram.
2. Tìm tài khoản @BotFather.
3. Gửi lệnh /start.
4. Gửi lệnh /newbot.
5. Nhập tên bot, ví dụ My Python Bot.
6. Nhập username, ví dụ my_python_demo_bot.
7. BotFather trả về một chuỗi Token.
```
```bash
Token có dạng: 123456789:AAExample_Token_Your_Bot
Chú ý: Token giống như mật khẩu của bot. Không chia sẻ hoặc đưa lên GitHub công khai.
```
## Cách hoạt động của Telegram Bot
```bash
Người dùng Gửi tin nhắn: hello
Telegram chuyển tin nhắn
Telegram Bot API

Nhận và chuyển dữ liệu cho chương trình Python
Chương trình Python

Phân tích tin nhắn, chạy logic xử lý
Bot trả lời

Gửi kết quả về Telegram
Ví dụ: Bạn gửi hello, Python nhận được nội dung đó, kiểm tra và gửi lại Xin chào bạn!.

Có hai khái niệm cần nhớ:
- Update: Dữ liệu Telegram gửi đến bot, chẳng hạn tin nhắn, ảnh hoặc tài liệu.
- Handler: Thành phần trong Python dùng để xác định loại dữ liệu nào cần xử lý và gọi hàm tương ứng.
```
5. Những cú pháp và thành phần thường dùng
Đây là những thành phần bạn sẽ sử dụng thường xuyên nhất.
5.1. Application
Dùng để tạo và quản lý bot.

Cú pháp:
from telegram.ext import Applicationapp = Application.builder().token("TOKEN").build()
Giải thích:
Thành phần	Ý nghĩa
Application	Quản lý hoạt động của bot
builder()	Bắt đầu tạo bot
token()	Truyền Token của bot
build()	Hoàn thành việc khởi tạo
Bạn có thể hiểu Application giống như bộ điều khiển trung tâm của bot.
5.2. CommandHandler
Dùng để xử lý các lệnh bắt đầu bằng dấu /.

Ví dụ:
CommandHandler("start", start)
Nghĩa là:
- Khi người dùng gửi /start.
- Python gọi hàm start().
Một số lệnh bạn có thể tự xây dựng:
Lệnh	Công dụng
/start	Bắt đầu sử dụng bot
/help	Hiển thị hướng dẫn
/info	Hiển thị thông tin
/status	Kiểm tra trạng thái
/stop	Dừng một chức năng
Đây là những lệnh do bạn tự định nghĩa, không phải tất cả đều có sẵn.
5.3. MessageHandler
Dùng để xử lý tin nhắn thông thường, không nhất thiết phải bắt đầu bằng /.

Cú pháp:
MessageHandler(filters.TEXT, handle_message)
Giải thích:
- MessageHandler: Đăng ký bộ xử lý tin nhắn.
- filters.TEXT: Chỉ nhận tin nhắn dạng văn bản.
- handle_message: Hàm được gọi khi có tin nhắn phù hợp.
Ví dụ:
async def handle_message(update, context):    text = update.message.text    await update.message.reply_text(        f"Bạn vừa gửi: {text}"    )
Kết quả:
Xin chào Python
Bạn vừa gửi: Xin chào Python
Minh họa cuộc trò chuyện với bot.
5.4. filters
Dùng để lọc loại tin nhắn mà bot muốn nhận.

Các filter thường dùng:
Cú pháp	Ý nghĩa
filters.TEXT	Tin nhắn văn bản
filters.COMMAND	Tin nhắn dạng lệnh
filters.PHOTO	Tin nhắn có ảnh
filters.Document.ALL	Tin nhắn có tài liệu
filters.VIDEO	Tin nhắn có video
filters.VOICE	Tin nhắn có giọng nói
filters.LOCATION	Tin nhắn có vị trí
Ví dụ:
MessageHandler(filters.PHOTO, handle_photo)
Nghĩa là chỉ xử lý khi người dùng gửi ảnh.
5.5. update
Đây là đối tượng chứa thông tin về sự kiện Telegram gửi đến bot.

Ví dụ:
update.message.text
Lấy nội dung tin nhắn.
update.message.chat_id
Lấy ID cuộc trò chuyện.
update.effective_user.id
Lấy ID người dùng gửi sự kiện.
update.effective_user.first_name
Lấy tên hiển thị của người dùng.

Ví dụ:
async def handle_message(update, context):    name = update.effective_user.first_name    message = update.message.text    print("Tên:", name)    print("Tin nhắn:", message)
Nếu người dùng tên An gửi Hello, kết quả ở Terminal có thể là:
Tên: An
Tin nhắn: Hello
5.6. context
context chứa các thông tin và công cụ phục vụ quá trình xử lý bot.

Ví dụ:
context.bot.send_message(...)
Gửi tin nhắn thông qua bot.
context.args
Lấy các tham số đứng sau lệnh Telegram.

Ví dụ người dùng gửi:
/info An 20
Code:
async def info(update, context):    print(context.args)
Kết quả:
["An", "20"]
Bạn cũng có thể gửi phản hồi:
async def info(update, context):    name = context.args[0]    age = context.args[1]    await update.message.reply_text(        f"Tên: {name}, Tuổi: {age}"    )
Kết quả trên Telegram:
Tên: An, Tuổi: 20
Lưu ý: Ví dụ này giả sử người dùng nhập đủ hai tham số. Khi viết ứng dụng thật, nên kiểm tra số lượng tham số trước khi truy cập.
5.7. reply_text() và send_message()
Đây là hai cách gửi tin nhắn rất phổ biến.

Cách 1: reply_text()

Trả lời trực tiếp tin nhắn của người dùng.
await update.message.reply_text("Xin chào!")
Cách 2: send_message()

Gửi tin nhắn đến một cuộc trò chuyện thông qua ID.
await context.bot.send_message(    chat_id=update.effective_chat.id,    text="Xin chào!")
Điểm khác biệt:
- reply_text() thuận tiện khi đang xử lý một tin nhắn.
- send_message() linh hoạt hơn khi muốn gửi đến một chat_id cụ thể.
Các phương thức này là bất đồng bộ nên cần sử dụng await.
5.8. add_handler()
Đăng ký các chức năng cho bot.
app.add_handler(    CommandHandler("start", start))
Có thể đăng ký nhiều handler:
app.add_handler(CommandHandler("start", start))app.add_handler(CommandHandler("help", help_command))app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, handle_message))
5.9. run_polling()
Dùng để chạy bot và liên tục kiểm tra tin nhắn mới.
app.run_polling()
Nếu không chạy chương trình, bot sẽ không có tiến trình Python đang hoạt động để xử lý các tin nhắn theo cách này.
6. Ví dụ hoàn chỉnh: Tạo bot Telegram có thể trò chuyện
Bây giờ kết hợp những kiến thức trên thành một chương trình hoàn chỉnh.

Yêu cầu:
1. Gửi /start → Bot chào người dùng.
2. Gửi /help → Bot hướng dẫn sử dụng.
3. Gửi /info → Bot hiển thị thông tin.
4. Gửi tin nhắn bình thường → Bot phản hồi lại.
5. Gửi /add 10 20 → Bot tính tổng hai số.
from telegram import Updatefrom telegram.ext import (    Application,    CommandHandler,    MessageHandler,    ContextTypes,    filters)TOKEN = "YOUR_BOT_TOKEN"# 1. Xử lý lệnh /startasync def start(update: Update, context: ContextTypes.DEFAULT_TYPE):    name = update.effective_user.first_name    await update.message.reply_text(        f"Xin chào {name}!\n"        "Chào mừng bạn đến với Python Bot."    )# 2. Xử lý lệnh /helpasync def help_command(update: Update, context: ContextTypes.DEFAULT_TYPE):    await update.message.reply_text(        "Các lệnh có sẵn:\n"        "/start - Bắt đầu\n"        "/help - Hướng dẫn\n"        "/info - Thông tin\n"        "/add 10 20 - Tính tổng"    )# 3. Xử lý lệnh /infoasync def info(update: Update, context: ContextTypes.DEFAULT_TYPE):
Kết quả khi chạy
Trong Terminal:
Bot đang chạy...
Trên Telegram:
Python Demo Bot
Online
/start
Xin chào An!

Chào mừng bạn đến với Python Bot.
/add 10 20
10.0 + 20.0 = 30.0
Hello Python
Bạn vừa nhắn: Hello Python
7. Các lệnh gửi ảnh, file và tin nhắn thường dùng
Ngoài việc gửi tin nhắn văn bản, bot còn có thể gửi nhiều loại dữ liệu khác.
7.1. Gửi ảnh
async def send_photo(update, context):    await context.bot.send_photo(        chat_id=update.effective_chat.id,        photo="https://example.com/image.jpg",        caption="Đây là ảnh của tôi"    )
Kết quả: Bot gửi một bức ảnh kèm dòng chữ Đây là ảnh của tôi.

Bạn cũng có thể gửi ảnh từ máy tính:
async def send_photo(update, context):    with open("image.jpg", "rb") as photo:        await context.bot.send_photo(            chat_id=update.effective_chat.id,            photo=photo        )
7.2. Gửi file
async def send_file(update, context):    with open("data.xlsx", "rb") as file:        await context.bot.send_document(            chat_id=update.effective_chat.id,            document=file,            caption="Đây là file Excel"        )
Kết quả: Telegram nhận được file data.xlsx.
7.3. Gửi tin nhắn đến một người dùng
await context.bot.send_message(    chat_id=123456789,    text="Thông báo: Công việc đã hoàn thành!")
Kết quả: Bot gửi thông báo đến cuộc trò chuyện có ID tương ứng, nếu bot có quyền nhắn tin cho cuộc trò chuyện đó.
7.4. Lấy thông tin người gửi ảnh
Ví dụ người dùng gửi ảnh, bạn muốn lấy thông tin ảnh:
async def handle_photo(update, context):    photo = update.message.photo[-1]    print("File ID:", photo.file_id)    print("Chiều rộng:", photo.width)    print("Chiều cao:", photo.height)    await update.message.reply_text(        "Tôi đã nhận được ảnh!"    )
Đăng ký handler:
app.add_handler(    MessageHandler(filters.PHOTO, handle_photo))
photo.file_id rất hữu ích vì bạn có thể dùng ID này để lấy hoặc gửi lại ảnh trên Telegram.
8. Tổng hợp các cú pháp quan trọng cần nhớ
Đây là bảng bạn có thể lưu lại khi lập trình:
Cú pháp	Công dụng
Application.builder()	Tạo ứng dụng bot
.token(TOKEN)	Cung cấp Token
.build()	Hoàn thành khởi tạo
CommandHandler()	Xử lý lệnh /start
MessageHandler()	Xử lý tin nhắn
filters.TEXT	Lọc tin nhắn văn bản
filters.PHOTO	Lọc ảnh
filters.Document.ALL	Lọc tài liệu
update.message.text	Lấy nội dung tin nhắn
update.effective_user.id	Lấy ID người dùng
update.effective_chat.id	Lấy ID cuộc trò chuyện
context.args	Lấy tham số của lệnh
reply_text()	Trả lời tin nhắn
send_message()	Gửi tin nhắn
send_photo()	Gửi ảnh
send_document()	Gửi tài liệu
add_handler()	Đăng ký chức năng
run_polling()	Chạy bot
9. Giải thích một số khái niệm quan trọng: async, await, context, update
Có thể bạn sẽ thắc mắc tại sao các hàm trong ví dụ đều có dạng:
async def start(update, context):    await update.message.reply_text("Hello")
Đây là kiến thức quan trọng.

async def

Khai báo một hàm bất đồng bộ (asynchronous function).

Nó cho phép chương trình xử lý các thao tác chờ như gửi và nhận dữ liệu mạng mà không phải chặn toàn bộ vòng xử lý.

await

Dùng để chờ một thao tác bất đồng bộ hoàn thành.

Ví dụ:
await update.message.reply_text("Hello")
Nghĩa là thực hiện việc gửi tin nhắn và chờ thao tác gửi hoàn tất.

update

Chứa dữ liệu sự kiện mà Telegram gửi đến bot.

Ví dụ:
update.message.text
Lấy nội dung người dùng vừa gửi.

context

Cung cấp các công cụ và thông tin bổ sung cho hàm xử lý.

Ví dụ:
context.botcontext.argscontext.user_datacontext.chat_data
Trong đó:
- context.bot: Truy cập đối tượng bot để gửi tin nhắn, ảnh...
- context.args: Lấy tham số sau lệnh.
- context.user_data: Lưu dữ liệu riêng theo người dùng trong quá trình chạy.
- context.chat_data: Lưu dữ liệu theo cuộc trò chuyện.
10. Có thể ứng dụng Telegram Bot vào những dự án nào?
1. Chatbot AI

Kết nối Telegram với OpenAI API hoặc mô hình AI khác. Người dùng nhắn tin, Python gửi câu hỏi đến AI và trả lời kết quả.
2. Bot thông báo tự động

Theo dõi hệ thống, báo lỗi, gửi thông báo khi một chương trình Python chạy xong.
3. Bot xử lý tài liệu

Người dùng gửi Excel, PDF hoặc Word. Python nhận file, xử lý dữ liệu rồi gửi kết quả lại.
4. Bot điều khiển Automation

Nhận lệnh Telegram để chạy các tác vụ tự động như kiểm tra email, chạy workflow hoặc tạo báo cáo.
Một tài liệu nên đọc: Python Telegram Bot – Documentation chính thức. Đây là tài liệu đầy đủ về Application, Handler, filters, Update và các phương thức gửi dữ liệu. python-telegram-bot v22.8+1

Lời khuyên khi học: Bạn nên nắm chắc 5 thành phần Application, CommandHandler, MessageHandler, Update và Context trước. Khi hiểu được chúng, bạn sẽ dễ dàng đọc các dự án Telegram Bot lớn hơn, kể cả những dự án kết hợp AI, LangChain hoặc LangGraph.

Nếu muốn, mình có thể hướng dẫn tiếp cách xây dựng một Telegram Bot kết nối với AI, trong đó bạn nhắn câu hỏi trên Telegram và bot gọi Python backend để xử lý rồi trả lời tự động.