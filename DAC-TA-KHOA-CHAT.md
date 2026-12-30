# ĐẶC TẢ KHÓA CHẶT GIA SƯ AI MINI — chốt chị 30/12/2026 19:04

Sửa phía mình, không gửi Aistudio. File này là chuẩn duy nhất khi đóng gói app.
Mâu thuẫn với file cũ thì file này thắng. Chốt 17:44 về hologram mở đầu và menu ba gạch đã bỏ, thay bằng chốt này.

## 1. Mở app — vào trang chủ như cũ
- Bỏ hologram trang hướng dẫn mở đầu. Không hiện hologram khi mở app lần đầu hay lần sau.
- Giữ nguyên trang chủ như cũ. Mở app vô thẳng trang chủ.
- Bỏ ba chấm / menu các màn hình mở rộng. Không menu ba gạch, không màn hình mở rộng thừa.
- Bỏ chỗ "cô giáo Titi sẵn sàng" ở trang chủ.
- Không trang đăng nhập, không trang thông báo. Không nút thông báo/đăng nhập.
- Lớp/môn/vai trò chọn ở trang chủ bên ngoài khung chat, vào khung Titi/Toto không chọn lại. Chụp ảnh/gửi file trong từng AI riêng. Chữ trọn không cắt, không tràn ngang mọi máy, mục nào ra mục đó.

## 2. Cài đặt — chỉ 3 mục, còn lại bỏ
Trang Cài đặt chỉ chứa:
1. Cài vai trò (lớp / môn / vai trò Phụ huynh-Bé đã lưu).
2. Khóa API Gemini — nơi nhập API key cho khách tự gắn, key lưu trên máy khách.
3. Gói phí.
- Còn lại bỏ khỏi trang Cài đặt.
- Quy tắc sử dụng bỏ khỏi trang chủ, nằm trong trang Hướng dẫn thuộc khu Cài đặt (mục 3).

## 3. Trang Hướng dẫn — có nghe và text
- Chứa các hướng dẫn sử dụng, quy tắc sử dụng, và **cả nghe lẫn text đủ 7 bước**: mỗi bước hiện text hướng dẫn đầy đủ trên trang, kèm giọng đọc của bước đó.
- Nút **Nghe hướng dẫn** phát giọng đọc; text 7 bước vẫn hiện để đọc khi không nghe. Nghe và text khớp nội dung từng bước, không bước nào chỉ có nghe thiếu text hay chỉ có text thiếu nghe.
- Xóa ghi chú giọng Bảo Ngọc và mọi ghi chú tương tự. Chỉ ghi nút **Nghe hướng dẫn**, không ghi tên giọng/ghi chú giọng nào trên giao diện.
- Không ghi chú kỹ thuật/MCP trên giao diện, chỉ hướng dẫn đơn giản cho phụ huynh/bé.

## 4. Titi / Toto — tách riêng tuyệt đối
- Titi = Gemini bằng API key khách tự quản/tự nạp trong Cài đặt, chị không gánh token.
- Thầy Toto = VietBot/server Toto riêng, chưa nối hiện "Đang kết nối VietBot", không giả Gemini, không lẫn khung chat/API key Gemini vào Toto.
- Xóa API key của chị khỏi mọi file/repo/app spec. Không ghi giá trị key ở bất cứ đâu, không key cứng trong app.

## 5. Ảnh / tài liệu / camera / gọi Live
- Lỗi thật máy chị: HTTP 400 "User location is not supported for the API use" khi gọi trực tiếp, và app văng khi gọi Gemini. Đường gọi Gemini DUY NHẤT là proxy `https://titi-proxy.cygnus-gia-su.workers.dev` cho chữ/ảnh/tài liệu/camera/mini game/gọi thoại Live. Xóa sạch code gọi thẳng `generativelanguage.googleapis.com` cũ, không để hai đường song song. App tự nén ảnh mọi máy dưới 1 MB giữ chữ rõ, tự đổi JPEG/PNG, PDF lớn báo giới hạn/chia nhỏ, người dùng chỉ chụp/chọn bấm Gửi, lỗi báo đúng nguyên nhân bằng tiếng Việt trong app, tuyệt đối không crash/văng ra màn hình chính.
- MCP Hub 25 công cụ là hạ tầng phía sau chính thức (`gia-su-mcp` cho VietBot/Toto, `gia-su-mcp-web` cho web/app), ẩn khỏi giao diện, không ghi chú kỹ thuật/MCP/token trên giao diện.
- Gõ chữ thường không HTTP 400, tự rút gọn lịch sử dài/công thức. Công thức hiện đẹp (A+B)² = A² + 2AB + B², không mã thô.
- Gọi Titi Live không văng app ra màn hình chính, rớt tự nối lại giữ ngữ cảnh, phụ đề Việt hai chiều, giấu thinking tiếng Anh.
- Không bài/câu/số mẫu.

## 6. Mini game và quản lý giờ học
- **Nút Mini game nằm trong khung chat Gemini/Titi:** bé bấm nút Mini game trong khung chat cô Titi, cô dựa nội dung chat/kết quả học đề xuất và tạo game cho bé. Tạo xong cô báo bé vào mục Mini game chơi. Bé không tự nhập yêu cầu/chủ đề/prompt tạo game.
- **Mục Mini game chỉ là nơi chơi các mini game do Gemini đã tạo:** lưu danh sách game Gemini đã tạo cho bé (tên game, môn/lớp, ngày tạo), bé mở mục Mini game bấm game trong danh sách chơi ngay/chơi lại. **KHÔNG cho bé tự tạo game trong mục này**, không nút tạo/nhập prompt ở mục Mini game.
- **Prompt/skill cho cô giáo tạo game:** xem `SKILL-TAO-MINI-GAME.md`. Bé bấm nút Mini game trong chat, cô dựa chat/kết quả học + lớp/môn đã chọn, đề xuất đúng 1 game, tự tạo theo khung cố định chạm đáp án (4 đáp án lớn, nút Gợi ý, điểm/sao, 5–10 câu, chơi ngay), lưu danh sách mục Mini game, xong báo bé vào mục Mini game chơi. Bé không nhập prompt/chủ đề/yêu cầu.
- Quản lý giờ học: 1 app vai trò Phụ huynh/Bé mã gia đình 1-1 hoặc 1-2, PIN phụ huynh, bé xin thêm giờ phụ huynh duyệt/từ chối trong app, bỏ Zalo hoàn toàn. App chỉ nhắc hết giờ/báo cáo, chặn cứng YouTube/app bằng Family Link miễn phí của Google hướng dẫn phụ huynh cài riêng, không hứa app tự chặn được.

## 7. Đóng gói
- Giữ package/chữ ký cũ, chỉ tăng versionCode, SDK/Billing/AdMob mới nhất, keep R8 cầu nối Billing, tệp gỡ rối FULL + mapping, Billing tự kết nối lại, khoan khóa bản test mở hết, không mở khóa giả.
- Không Publish. Chị tự xuất bản sau test máy thật.
