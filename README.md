# Gia Sư AI Mini Cho Bé

App vỏ hướng dẫn kết nối VietBot + MCP Hub. Mọi trao đổi hỏi bài nằm trực tiếp
trên giao diện VietBot. VietBot không cho gửi dữ liệu từ app qua; vai trò thầy cô
bộ môn được train qua MCP Hub, người dùng chọn đúng rule/agent để giảng đúng chuyên môn.

- MCP Hub: https://github.com/TALKTOBANKER/gia-su-mcp (Cloudflare miễn phí 24/7)
- 5 môn/agent: Toán, Tiếng Việt/Văn, Tiếng Anh, Khoa học tự nhiên, Lịch sử/Địa lý
- Ghi chú: "Bé được hỏi miễn phí 50 câu mỗi ngày. Hỏi hết 50 câu thì mai bé vào hỏi tiếp nhé!"
- Khoan khóa gói phí, bản test mở hết. Test ok mới nâng cấp khóa sau.
- Xuất bản vẫn dùng tên/chữ ký cũ, không tạo app mới.
- Không bài mẫu, không số mẫu, không AI gắn khóa trong app.

## Bộ nhớ local trên máy khách (28/12)
- App lưu trên máy khách: lớp, môn, bài đã học, điểm yếu, tóm tắt buổi học. Không lưu trên máy chủ chị.
- Khi bé hỏi, app gửi kèm tóm tắt ngắn qua MCP để bot nhớ ngữ cảnh.
- Bé xóa được bộ nhớ trong app.

## Cô giáo Titi Gemini (28/12)
- Trang chủ 2 nút: Hỏi VietBot, Hỏi cô giáo Titi.
- Vẫn chọn role môn học, chọn trình độ cho Titi như VietBot.
- Titi có gọi giọng như VietBot, khung chat, chụp camera, đính kèm tài liệu.
- Chỉ gửi ảnh/file khi user gửi, AI tự tạo khi user yêu cầu.
- Quy định trong app, lưu ngữ cảnh bộ nhớ local trên máy khách.
- Không khóa phí, hết lượt thông báo cho user.
- Khóa Gemini gắn phía máy chủ, không gắn trong app, không ghi khóa vào repo.

## Role Tiếng Anh Titi luyện nói 20 phút
- 3 phút kể chuyện trong ngày, 12 phút nhập vai tình huống thật, 5 phút sửa 3 câu rồi nói lại.
- Titi trả lời ngắn 2-3 câu, mỗi lượt hỏi 1 câu, không chen ngang, cuối buổi mới sửa lỗi.
- Lưu 3 lỗi, 3 cụm từ, 3 câu mở chuyện vào bộ nhớ local để buổi sau ôn.

## Kế hoạch server trung gian Titi (chị chốt 29/12/2026)
- Hiện server trung gian của mình chưa xây xong. Trước mắt xây kết nối Gemini Live thật cho khách trải nghiệm cô giáo Titi, không giới hạn phút trong app vì đang test thực tế, chưa bán.
- Khi Gemini Live gắn ok, chạy tốt, lấy đó làm chuẩn cơ bản cho trải nghiệm gọi hai chiều real-time.
- Sau này chị xây server trung gian của mình giống Gemini Live để gắn vào app thay Gemini; app giữ chuẩn kết nối của mình, chỉ đổi phía sau server.
- Thông tin server tương lai cần có để gắn được vào app: địa chỉ WebSocket wss của mình; xác thực phiên bằng token ngắn hạn cấp từ server, không gắn khóa gốc trong app; gói bắt đầu phiên gồm lớp, môn/role, trình độ, tóm tắt bộ nhớ local, quy định an toàn; âm thanh vào PCM 16-bit 16kHz gửi theo mẩu nhỏ liên tục; âm thanh ra PCM 16-bit 24kHz phát ngay khi nhận; chữ phụ đề hai chiều; chen ngang được khi bé nói lúc cô giáo đang nói; gửi ảnh/file chỉ khi user bấm Gửi kèm xác nhận đã nhận; trạng thái đang nghe/đang nghĩ/đang nói/lỗi hết lượt; heartbeat, mất mạng nối lại phiên, kết thúc phiên rõ ràng; phiên bản giao thức để app cũ vẫn nối được.
- Chị chốt 29/12 sau test máy thật: Titi đơn giản như VietBot, chỉ khung chat + gọi hiện text phụ đề hai chiều, gửi ảnh/file trả lời ngay trên khung chat, bỏ nhiều chức năng thừa hiện tại. Thống nhất đủ lỗi rồi mới gửi một prompt full sửa tất cả, không sửa lẻ.
- Chị chốt 29/12: chọn lớp/môn/role ở trang chủ bên ngoài luôn, vào khung chat Titi/VietBot không chọn lại role trong khung chat.

## Thống nhất sửa Titi đơn giản như VietBot (29/12/2026)
- Chọn lớp/môn/role ở trang chủ bên ngoài; vào khung chat không chọn lại.
- Một khung chat duy nhất: chat chữ, nút gọi, call hiện text phụ đề tiếng Việt hai chiều, giấu thinking tiếng Anh.
- Gửi ảnh/file trả lời ngay trên khung chat; ảnh nén đúng định dạng/dung lượng trước khi gửi, lỗi báo rõ nguyên nhân.
- Loa ngoài to, tăng gain chống vỡ; ẩn bàn phím khi gọi; xóa banner lỗi cũ; bỏ chức năng thừa.
- Chị chốt 29/12 phương án lai: server trung gian của chị là chuẩn cố định, việc nhẹ AI local free, việc khó/giọng/ảnh gọi AI mạng; app không sửa khi đổi backend. Đề xuất server local thử RK3576 8GB, thiết bị bé Android, KidGuard nhẹ trong app, phụ huynh trong app, bỏ Zalo.

## Nhắc mai 2026-12-30 trước khi làm Aistudio
Chị dặn 2026-12-29 23:17: đóng Aistudio, mai nhắc lại trước khi làm. Bản app chờ fix HTTP 400 gửi ảnh/file, app tự nén ảnh mọi máy. Mini game theo chốt mới: chỉ chơi game Gemini đã tạo sẵn, không cho bé tạo. Không gửi prompt khi chưa nhắc chị.


## Đặc tả khóa chặt chốt chị 30/12/2026 19:04
Xem `DAC-TA-KHOA-CHAT.md` (chuẩn thắng, thay chốt 17:44): bỏ hologram trang hướng dẫn mở đầu; giữ nguyên trang chủ như cũ, mở app vô trang chủ; bỏ ba chấm/menu các màn hình mở rộng; bỏ chỗ cô giáo Titi sẵn sàng ở trang chủ. Trang Cài đặt chỉ chứa cài vai trò, khóa API Gemini cho khách tự gắn, gói phí — còn lại bỏ. Quy tắc sử dụng bỏ khỏi trang chủ, nằm trong trang Hướng dẫn thuộc khu Cài đặt. Trang Hướng dẫn có cả nghe và text đủ 7 bước: mỗi bước hiện text đầy đủ kèm giọng đọc khớp nội dung, nút Nghe hướng dẫn phát giọng, text vẫn hiện để đọc khi không nghe; xóa ghi chú giọng Bảo Ngọc/mọi ghi chú, chỉ ghi nút Nghe hướng dẫn, không ghi tên giọng. Không trang đăng nhập/thông báo. Xóa API key của chị khỏi mọi file/repo/app spec, không key cứng, không ghi giá trị key. Titi Gemini/Toto VietBot riêng, gửi ảnh qua proxy, mini game, quản lý giờ học, khoan khóa, không Publish.
- Nút Mini game nằm trong khung chat Gemini/Titi: bé bấm, cô đề xuất và tạo game theo chat/kết quả học, xong báo bé vào mục Mini game chơi. Mục Mini game chỉ chơi game Gemini đã tạo, lưu danh sách (tên, môn/lớp, ngày tạo), bé bấm chơi ngay/chơi lại. KHÔNG cho bé tự tạo/nhập prompt.

- Prompt/skill cô Titi tạo mini game: xem `SKILL-TAO-MINI-GAME.md` — bé bấm nút Mini game trong chat, cô dựa chat/kết quả học + lớp/môn đề xuất 1 game, tự tạo khung chạm đáp án/gợi ý/điểm sao, lưu danh sách, báo bé vào mục Mini game chơi. Bé không nhập prompt.
