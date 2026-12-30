# Gắn model Titi + giọng Bảo Ngọc hướng dẫn vào APP Gia Sư AI Mini

Chị chốt 30/12/2026: gắn vào bản APP (không phải bản web). Phải hỏi chị trước khi gửi prompt Aistudio.

## Vị trí gắn
1. Trang chủ app: model cô Titi 3D vẫy tay chào giống ảnh `mau-model-titi/trang-chu-titi-vay-tay.jpg`, kèm thẻ "Cô Titi hướng dẫn bé" 6 bước, bấm Nghe là phát giọng Bảo Ngọc từng bước, có dừng/trước/tiếp, chạm từng tính năng nghe riêng.
2. Trang Cài đặt: model Titi hiệu ứng hologram giống ảnh `mau-model-titi/cai-dat-titi-hologram.jpg` — chỉ lấy model + hiệu ứng, không lấy cả màn hình. Kèm nút nghe hướng dẫn cài đặt (hd_7).
3. Không ghi chú kỹ thuật/MCP/API key trên giao diện; chỉ hướng dẫn sử dụng đơn giản. Titi = Gemini riêng, Thầy Toto = VietBot riêng, không lẫn.

## Giọng Bảo Ngọc phandonggiang (thu 30/12/2026)
- `huong-dan-bao-ngoc/hd_1.mp3` — Chọn lớp, môn (128.640 byte)
- `huong-dan-bao-ngoc/hd_2.mp3` — Hỏi bài Titi (122.496 byte)
- `huong-dan-bao-ngoc/hd_3.mp3` — Gọi thoại (121.728 byte)
- `huong-dan-bao-ngoc/hd_4.mp3` — Thầy Toto (115.776 byte)
- `huong-dan-bao-ngoc/hd_5.mp3` — Mini game (114.432 byte)
- `huong-dan-bao-ngoc/hd_6.mp3` — Giờ học (114.240 byte)
- `huong-dan-bao-ngoc/hd_7.mp3` — Cài đặt (116.352 byte)

## Đóng gói
Aistudio lấy từ repo này đóng gói bản app: giữ nguyên package cũ, chỉ tăng versionCode, không khóa tính năng/gói phí, không Publish (chị tự xuất bản, test máy thật). Hỏi chị trước khi gửi prompt.
