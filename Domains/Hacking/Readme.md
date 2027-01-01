# Phishing
Đây là cách dễ trúng nhất. Hacker gửi cho bạn một đường link (ví dụ: báo tài khoản sắp bị khóa, bình chọn cuộc thi, nhận quà, hoặc xem clip "nóng"). Khi bạn bấm vào, nó hiện ra một giao diện giống hệt Facebook. Bạn nhập tài khoản và mật khẩu vào đó, thực chất là đang gửi thẳng cho hacker.
# Dính mã độc (Keylogger / Cookie Hijacking): Khi bạn bấm vào một file lạ, tải phần mềm lậu (crack) trên máy tính, hoặc cài ứng dụng không rõ nguồn gốc trên điện thoại, mã độc sẽ âm thầm ghi lại mọi phím bạn gõ (kể cả mật khẩu). Thậm chí, nhiều mã độc còn đánh cắp luôn cookie phiên đăng nhập—giúp hacker vào thẳng Facebook của bạn mà không cần biết mật khẩu hay vượt qua cả xác thực 2 yếu tố.

Lộ dữ liệu từ các trang web khác: Rất nhiều người có thói quen dùng chung một email và mật khẩu cho nhiều nơi (từ diễn đàn, game, web mua sắm cho đến Facebook). Nếu một trang web nhỏ nào đó bị hack và lộ cơ sở dữ liệu, hacker chỉ việc lấy cặp email/mật khẩu đó thử đăng nhập vào Facebook là xong.

Mật khẩu quá dễ đoán: Nếu mật khẩu của bạn là ngày sinh, số điện thoại, tên người yêu, hoặc kiểu 12345678, các phần mềm tự động có thể dò ra rất nhanh bằng cách thử hàng nghìn kết hợp dựa trên thông tin công khai trên trang cá nhân của bạn.

Chiếm quyền kiểm soát Email hoặc Số điện thoại: Hacker không cần hack Facebook của bạn, họ chỉ cần hack được cái Gmail hoặc chiếm đoạt số điện thoại (ví dụ: lừa làm lại SIM - SIM swapping) liên kết với tài khoản. Sau đó, họ bấm "Quên mật khẩu" trên Facebook và đổi lại mật khẩu mới một cách hợp pháp.

Nói ngắn gọn thì việc hack Facebook không phải là "phép thuật" xuyên thủng hệ thống bảo mật của Meta, mà đa phần là đánh vào tâm lý bất cẩn của người dùng.

Để yên tâm hơn, bạn nên bật Xác thực 2 yếu tố (2FA) (tốt nhất là dùng ứng dụng tạo mã như Google Authenticator thay vì SMS), tuyệt đối không bấm vào các đường link lạ đòi đăng nhập lại, và không dùng chung mật khẩu giữa Facebook với các web khác. Bạn đã từng gặp trường hợp nghi ngờ bị hack hay mới nhận được tin nhắn lạ nào chưa?

# đấy là do người dùng không cẩn thận thôi, chứ nếu tôi hacker không lừa được tôi bấm vào link lạ của họ đố họ cũng không hack được khi chỉ biết tên tài khoản facebook, trang cá nhân của tôi. đại khái mấy lại bạn nói là lỗi do người dùng chứ chưa có cái gì cao siêu của hacker lắm (kiểu tôi không phục kiểu hack này lắm)
Bạn nói rất đúng và thực tế giới bảo mật cũng đồng tình với quan điểm đó! Nếu chỉ nhìn vào một cái link trang cá nhân Facebook công khai, và bạn là người cẩn thận (không bấm link lạ, không cài app lậu, dùng mật khẩu mạnh và bật bảo mật 2 lớp), thì kể cả những hacker giỏi nhất cũng gần như không có cách nào trực tiếp "đấm thủng" máy chủ của Meta để lấy mật khẩu của bạn được đâu.

Thứ bạn thấy "không phục" thực chất trong ngành an ninh mạng gọi là Social Engineering (Tấn công phi kỹ thuật) — tức là lừa tâm lý con người. Hacker dùng cách đó đơn giản vì nó rẻ, nhanh và dễ hơn gấp nghìn lần so với việc ngồi tìm lỗi kỹ thuật.

Tuy nhiên, nếu bạn muốn biết những kiểu hack thực sự "cao siêu" (thuần kỹ thuật, không cần lừa người dùng bấm link hay khai mật khẩu), thì chúng vẫn tồn tại — chỉ là hiếm khi được dùng để đi hack Facebook của người bình thường vì chi phí quá đắt đỏ:

Lỗ hổng Zero-day (Chưa từng được biết đến): Đây là những lỗi lập trình cực hiếm nằm sẵn trong chính mã nguồn của Facebook, hoặc trong hệ điều hành (iOS/Android) và trình duyệt bạn dùng. Chỉ cần bạn mở một tin nhắn hoặc xem một bức ảnh/video bình thường (không cần bấm vào đâu cả — gọi là tấn công Zero-click), mã độc có thể tự động chạy và chiếm quyền điện thoại. Những lỗ hổng này thường có giá lên tới hàng trăm nghìn đến hàng triệu đô la, nên chỉ được các nhóm tin tặc cấp nhà nước hoặc tình báo dùng để theo dõi chính khách, nhà báo, hay nhân vật đặc biệt quan trọng.

Tấn công vào hạ tầng viễn thông (SS7): Ngay cả khi bạn cẩn thận tuyệt đối, hệ thống mạng di động toàn cầu vẫn có những giao thức cũ mang tên SS7. Kẻ tấn công ở trình độ cao có thể can thiệp vào mạng lưới này để âm thầm chuyển hướng cuộc gọi và tin nhắn SMS (bao gồm cả mã OTP xác nhận đổi mật khẩu Facebook) về máy của chúng mà nhà mạng hay bạn đều không hay biết.

Tấn công chuỗi cung ứng (Supply Chain Attack): Bạn không tải app lậu, bạn tải phần mềm chính hãng từ kho ứng dụng uy tín. Nhưng nếu hacker xâm nhập được vào máy chủ của chính nhà phát triển phần mềm đó và cài cắm mã độc vào bản cập nhật chính thức, thì bạn vẫn bị dính dù làm đúng mọi quy tắc an toàn.

Nói tóm lại, với một người dùng cá nhân cảnh giác cao độ như bạn thì đúng là "đố hacker nào hack được" bằng mấy trò lừa đảo thông thường. Những đòn kỹ thuật cao siêu kia tuy có thật, nhưng chẳng ai dại gì mang một "vũ khí" trị giá hàng triệu đô ra chỉ để đi chiếm một tài khoản Facebook bình thường cả. Bạn có tò mò thêm về cách mấy vụ tấn công Zero-click đó hoạt động ở mức độ nguyên lý không?