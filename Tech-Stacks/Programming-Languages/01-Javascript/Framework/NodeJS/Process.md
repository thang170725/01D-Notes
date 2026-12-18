- [require()](#require)
  - [createServer()](#createserver)
    - [.write()](#write)
    - [.url](#url)
    - [.setHeader()](#setheader)
    - [.readFile()](#readfile)
    - [.end()](#end)
  - [listen()](#listen)
- [EventEmitter (Tạo đối tượng quản lý sự kiện)](#eventemitter-tạo-đối-tượng-quản-lý-sự-kiện)
  - [.on() (Đăng ký lắng nghe sự kiện)](#on-đăng-ký-lắng-nghe-sự-kiện)
  - [.emit() (Phát sự kiện)](#emit-phát-sự-kiện)
  - [.off() (Hủy đăng ký lắng nghe)](#off-hủy-đăng-ký-lắng-nghe)
---
# require()
```bash
Dùng để import module
```
**Syn**
```bash
const http = require("http");

- http: module có sẵn của NodeJS
```
**Ex: Tạo server**
```js
const http = require("http");

// Tạo server
const server = http.createServer((req, res) => {
    res.write("Hello from NodeJS Server!");
    res.end();
});

// Cho server chạy ở cổng 3000
server.listen(3000, () => {
    console.log("Server đang chạy tại http://localhost:3000");
});

// Trong terminal: node server.js
// Kết quả giả định (Terminal): Server đang chạy tại http://localhost:3000
// Mở trình duyệt: http://localhost:3000
// Kết quả giả định (Trình duyệt): Hello from NodeJS Server!
```
## createServer()
```bash
Dùng để  tạo server
```
**Syn**
```bash
http.createServer((req, res) => {})

- req = request (thông tin người gửi lên)
- res = response (thứ mình gửi lại cho người dùng)
```
### .write()
```bash
Gửi nội dung về cho trình duyệt
```
**Ex**
```js
res.write("Hello from NodeJS Server!");
```
### .url
```bash
Lấy URL người dùng truy cập
```
**Ex**
```js
const http = require("http");

const server = http.createServer((req, res) => {

    // Lấy URL người dùng truy cập
    const url = req.url;

    if (url === "/") {
        res.write("Trang chu");
        res.end();
    }
    else if (url === "/about") {
        res.write("Trang gioi thieu");
        res.end();
    }
    else if (url === "/contact") {
        res.write("Trang lien he");
        res.end();
    }
    else {
        res.write("404 - Khong tim thay trang");
        res.end();
    }

});

server.listen(3000, () => {
    console.log("Server dang chay tai http://localhost:3000");
});
```
### .setHeader()
```bash
Báo cho trình duyệt biết đây là gì
```
**Syn**
```bash
res.setHeader("Content-Type", "text/html")

- ("Content-Type", "text/html"): báo cho trình duyệt biết đây là html
```
**Ex**
```js
const http = require("http");

const server = http.createServer((req, res) => {

    const url = req.url;

    // Quan trọng: báo cho trình duyệt biết đây là HTML
    res.setHeader("Content-Type", "text/html");

    if (url === "/") {
        res.write(`
            <html>
                <head>
                    <title>Trang chu</title>
                </head>
                <body>
                    <h1>Trang chu</h1>
                    <p>Chao mung ban den voi NodeJS</p>
                </body>
            </html>
        `);
        res.end();
    }
    else {
        res.write(`
            <html>
                <body>
                    <h1>404 - Khong tim thay trang</h1>
                </body>
            </html>
        `);
        res.end();
    }

});

server.listen(3000, () => {
    console.log("Server dang chay tai http://localhost:3000");
});
```
### .readFile()
```bash
const http = require("http");
const fs = require("fs");

const server = http.createServer((req, res) => {

    res.setHeader("Content-Type", "text/html");

    if (req.url === "/") {

        // Đọc file index.html
        fs.readFile("index.html", (err, data) => {

            if (err) {
                res.write("Loi doc file");
                res.end();
            } else {
                res.write(data);
                res.end();
            }

        });

    } else {
        res.write("<h1>404 - Not Found</h1>");
        res.end();
    }

});

server.listen(3000, () => {
    console.log("Server dang chay tai http://localhost:3000");
});
```
### .end()
```bash
Kết thúc response
```
## listen()
```bash
dùng để  tạo cổng chạy server 
```
# EventEmitter (Tạo đối tượng quản lý sự kiện)
## .on() (Đăng ký lắng nghe sự kiện)
Bạn có thể sử dụng EventEmitter độc lập, không cần Zalo Client, không cần cài thư viện bên ngoài. Node.js đã tích hợp sẵn.

Mình hướng dẫn bạn tạo một file JS và chạy trực tiếp bằng Terminal.
**Ex**
```js
import { EventEmitter } from "node:events";

const client = new EventEmitter();

client.on("message", (msg) => {
    console.log("Có tin nhắn mới!");
    console.log("Nội dung:", msg);
});

client.on("status", (status) => {
    console.log("Trạng thái:", status);
});

client.emit("message", "Xin chào mọi người");
client.emit("status", "Đã đăng nhập");
client.emit("message", "Tôi đang học Node.js");
// Thành công
// Có tin nhắn mới!
// Nội dung: Xin chào mọi người

// Trạng thái: Đã đăng nhập

// Có tin nhắn mới!
// Nội dung: Tôi đang học Node.js
```
## .emit() (Phát sự kiện)
## .off() (Hủy đăng ký lắng nghe)
Ví dụ cú pháp tổng quát:
const { EventEmitter } = require("node:events");

const myEvent = new EventEmitter();

// Đăng ký
myEvent.on("ten_su_kien", (data) => {
    console.log(data);
});

// Phát sự kiện
myEvent.emit("ten_su_kien", "Hello");
1. Thử nghiệm nâng cao: Chờ sự kiện từ Terminal
Ở ví dụ trước, chúng ta tự phát sự kiện bằng emit(). Bây giờ thử làm một chương trình chờ bạn nhập dữ liệu thật từ bàn phím.

Tạo file test_event.js:

const { EventEmitter } = require("node:events");
const readline = require("node:readline");

const client = new EventEmitter();

// Đăng ký lắng nghe
client.on("message", (msg) => {
    console.log("BOT NHẬN:", msg);
});

// Nhận dữ liệu từ Terminal
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

console.log("Nhập tin nhắn (gõ exit để thoát):");

rl.on("line", (input) => {
    if (input === "exit") {
        rl.close();
        return;
    }

    // Phát sự kiện
    client.emit("message", input);
});

rl.on("close", () => {
    console.log("Đã thoát chương trình");
});

Chạy:
node test_event.js
Kết quả giả định:
Nhập tin nhắn (gõ exit để thoát):
Xin chào
BOT NHẬN: Xin chào
Hôm nay thế nào?
BOT NHẬN: Hôm nay thế nào?
Hello Zalo
BOT NHẬN: Hello Zalo
exit
Đã thoát chương trình
Ở ví dụ này, bạn nhập dữ liệu từ bàn phím, readline phát sự kiện line, chương trình lấy dữ liệu đó rồi phát sự kiện message cho client.

Điều cần nhớ: EventEmitter là bộ máy quản lý sự kiện. .on() đăng ký người nghe, .emit() thông báo sự kiện xảy ra. Đây chính là cơ chế mà ZaloClient extends EventEmitter sử dụng trong dự án của bạn.