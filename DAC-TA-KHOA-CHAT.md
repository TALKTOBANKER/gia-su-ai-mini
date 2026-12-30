# ĐẶC TẢ KHÓA CHẶT GIA SƯ AI MINI — chốt mới chị 30/12/2026 17:44

Sửa phía mình, không gửi Aistudio. File này là chuẩn duy nhất khi đóng gói app.
Mâu thuẫn với file cũ thì file này thắng.

## 1. Mở app lần đầu — hologram → setup vai trò → thẳng khung gia sư
- Mở app lần đầu: hiện ngay hướng dẫn hologram cô Titi (đúng ảnh `mau-model-titi/cai-dat-titi-hologram.jpg`, chỉ model + hiệu ứng hologram) kèm giọng Bảo Ngọc hướng dẫn dễ hiểu.
- Sau hướng dẫn: chọn setup vai trò luôn (lớp / môn / vai trò Phụ huynh-Bé), lưu lại.
- Setup xong: vào thẳng khung gia sư. Không trang chủ trung gian thừa.
- Lần mở sau: vào thẳng giao diện đã chọn, không hiện lại hướng dẫn lần đầu (xem lại trong Cài đặt).
- Không trang đăng nhập, không trang thông báo. Không nút thông báo/đăng nhập.

## 2. Menu ba gạch một bên — thứ tự khóa chặt
1. **Gia sư thứ 1** — khung gia sư chính (Titi Gemini / thầy Toto VietBot tách riêng).
2. **AI kho dữ liệu sách game của app** — Sách Côn Trùng 39.000đ gắn link Play https://play.google.com/store/apps/details?id=com.aistudio.sachcontrung.kxz , Sách Rau Củ gắn link Play https://play.google.com/store/apps/details?id=com.aistudio.betapnoisachraucu.xkqzm , game của app... Chỉ logo + link, không nhúng app sách/game vào Gia Sư.
3. **Mini game** — bé chat học trước, Gemini dựa nội dung chat/kết quả học tự phác thảo + prompt theo MCP skill, bé chọn mô hình mẫu chơi ngay, đúng lớp/môn.
4. **Quản lý giờ học** — 1 app vai trò Phụ huynh/Bé mã gia đình 1-1 hoặc 1-2, PIN phụ huynh, bé xin thêm giờ phụ huynh duyệt/từ chối trong app, bỏ Zalo hoàn toàn.
5. **Khung chat bộ nhớ đã lưu** — các khung chat/bộ nhớ học tập đã lưu trên máy, bé/phụ huynh xóa được.
Cuối cùng: **Cài đặt** — lưu vai trò đã setup + hướng dẫn hologram xem lại + gói phí + nơi nhập API key Gemini cho khách.

## 3. Bên ngoài / bên dưới từng giao diện
- Bên ngoài hiển thị giao diện đã chọn (khung gia sư / kho sách game / mini game / quản lý giờ học / bộ nhớ / cài đặt), chữ trọn không cắt, không tràn ngang mọi máy, mục nào ra mục đó.
- Bên dưới mỗi giao diện là tính năng mở rộng của giao diện đó nếu có: khung Gemini/VietBot có đính kèm file, chụp camera, gọi thoại, mini game...; giao diện khác chỉ hiện tính năng của nó, không lẫn.
- Lớp/môn/vai trò chọn ở setup ngoài khung chat, vào khung Titi/Toto không chọn lại. Chụp ảnh/gửi file trong từng AI riêng.

## 4. API key Gemini — khách tự nhập, xóa key của chị
- Cài đặt có nơi nhập API key Gemini cho khách tự gắn, key lưu trên máy khách.
- Xóa API key của chị khỏi mọi file/repo/app spec. Không ghi giá trị key ở bất cứ đâu, không key cứng trong app.
- Titi = Gemini bằng key khách tự quản/tự nạp, chị không gánh token. Thầy Toto = VietBot/server Toto riêng, chưa nối hiện "Đang kết nối VietBot", không giả Gemini, không lẫn khung chat/API key Gemini vào Toto.

## 5. Ảnh / tài liệu / camera / gọi Live
- Lỗi thật máy chị: HTTP 400 "User location is not supported for the API use" khi gọi trực tiếp. Đường gửi ảnh/tài liệu/camera/chat/mini game phải qua server trung gian/proxy vùng Gemini hỗ trợ hoặc key khách qua đường hợp lệ, app tự nén ảnh mọi máy giữ chữ rõ, tự đổi JPEG/PNG, PDF lớn báo giới hạn/chia nhỏ, người dùng chỉ chụp/chọn bấm Gửi, lỗi báo đúng nguyên nhân.
- Gõ chữ thường không HTTP 400, tự rút gọn lịch sử dài/công thức. Công thức hiện đẹp (A+B)² = A² + 2AB + B², không mã thô.
- Gọi Titi Live không văng app ra màn hình chính, rớt tự nối lại giữ ngữ cảnh, phụ đề Việt hai chiều, giấu thinking tiếng Anh.
- Không bài/câu/số mẫu. Không ghi chú kỹ thuật/MCP trên giao diện, chỉ hướng dẫn đơn giản.

## 6. Đóng gói
- Giữ package/chữ ký cũ, chỉ tăng versionCode, SDK/Billing/AdMob mới nhất, keep R8 cầu nối Billing, tệp gỡ rối FULL + mapping, Billing tự kết nối lại, khoan khóa bản test mở hết, không mở khóa giả.
- Không Publish. Chị tự xuất bản sau test máy thật.
