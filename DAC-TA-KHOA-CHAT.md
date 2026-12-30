# ĐẶC TẢ KHÓA CHẶT GIA SƯ AI MINI — sửa phía mình 30/12/2026

Chị chốt: sửa phía mình xong báo chị. Aistudio chưa chốt không gửi.
File này là chuẩn duy nhất khi đóng gói app. Mâu thuẫn với file cũ thì file này thắng.

## 1. Trang chủ
- Chữ "Xin chào bé! / Hôm nay bé muốn học gì nào?" hiện trọn, không cắt chữ đầu, không tràn ngang mọi máy.
- Model cô Titi vẫy tay đúng ảnh `mau-model-titi/trang-chu-titi-vay-tay.jpg`, đứng phải, không lệch, không khoảng trống thừa.
- Lớp / môn / vai trò chọn ở ngoài trang chủ. Vào khung chat Titi/Toto không chọn lại.
- Trang chủ KHÔNG có thẻ hướng dẫn 6 bước. Bỏ hẳn thẻ "Cô Titi hướng dẫn bé" khỏi trang chủ.
- Không nút thông báo, không đăng nhập. Mục nào ra mục đó.

## 2. Cài đặt — hướng dẫn + gói phí chỉ ở đây
- Thẻ hướng dẫn 6 bước + giọng Bảo Ngọc hd_1..hd_6 và nút nghe hướng dẫn cài đặt hd_7 chỉ nằm trong Cài đặt.
- Gói phí chỉ trong Cài đặt. Bản test khoan khóa, mở hết.
- Ảnh Cài đặt đúng hologram `mau-model-titi/cai-dat-titi-hologram.jpg` — chỉ model + hiệu ứng hologram, không lấy cả màn hình, không dùng ảnh trang chủ cắt cụt làm ảnh nhỏ hướng dẫn.
- Trang chủ dùng model vẫy tay, Cài đặt dùng hologram, không dùng lẫn hai ảnh.

## 3. Ảnh / tài liệu / camera — qua server trung gian
- Lỗi thật máy chị: HTTP 400 "User location is not supported for the API use" — Gemini từ chối vị trí gọi API trực tiếp từ máy bé, không phải file to/mạng.
- App KHÔNG gọi Gemini trực tiếp từ máy bé. Mọi chat chữ, ảnh, tài liệu, camera, mini game đi qua server trung gian/proxy của chị đặt ở vùng Gemini hỗ trợ: `https://titi-proxy.cygnus-gia-su.workers.dev` (POST / chữ+ảnh+file, POST /live-token cấp token phiên ngắn cho Live). Khóa Gemini chỉ ở server, không trong app/repo/chat.
- App tự nén ảnh mọi máy xuống dưới giới hạn giữ chữ rõ, tự sửa EXIF, tự đổi JPEG/PNG; PDF lớn báo giới hạn/chia nhỏ. Người dùng chỉ chụp/chọn rồi bấm Gửi.
- Gõ chữ thường như "tiếp đi" không HTTP 400: tự rút gọn lịch sử hội thoại dài/công thức trước khi gửi.
- Lỗi báo đúng nguyên nhân, không đổ cho file/mạng chung chung. Chỉ báo xong khi test máy thật JPG/PNG/PDF gửi được.

## 4. Gọi Titi Live không văng app
- Bấm gọi không thoát về màn hình chính điện thoại. Crash cuộc gọi là lỗi đóng gói phải sửa, test máy thật.
- Rớt kết nối thì tự nối lại trong app giữ ngữ cảnh lớp/môn, hiện trạng thái đang nghe/đang nghĩ/đang nói/lỗi rõ ràng, phụ đề Việt hai chiều, giấu thinking tiếng Anh.
- Công thức toán hiện đẹp (A+B)² = A² + 2AB + B², không mã thô $\left(A+B\right)^2$.

## 5. Tách Titi / Toto, mini game, quản lý giờ học
- Titi = Gemini qua proxy trên. Thầy Toto = VietBot riêng, chưa nối hiện "Đang kết nối VietBot", không giả Gemini.
- Mini game: bé chat học Titi trước, bấm Mini game, Gemini dựa nội dung chat/kết quả học tự phác thảo + prompt theo MCP skill, bé chọn mô hình mẫu chơi ngay, đúng lớp/môn, không bắt chụp ảnh/nhập chủ đề/viết prompt.
- Quản lý giờ học bỏ Zalo: 1 app vai trò Phụ huynh/Bé mã gia đình 1-1 hoặc 1-2, PIN phụ huynh, bé xin thêm giờ phụ huynh duyệt/từ chối trong app.
- Không bài/câu/số mẫu. Không ghi chú kỹ thuật/MCP/API key trên giao diện.

## 6. Đóng gói
- Giữ package/chữ ký cũ, chỉ tăng versionCode, SDK/Billing/AdMob mới nhất, keep R8 cầu nối Billing, tệp gỡ rối FULL + mapping, Billing tự kết nối lại, không mở khóa giả.
- Không Publish. Chị tự xuất bản sau test máy thật.
