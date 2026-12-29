# MCP cho AI local — ẩn trong app, người dùng không thấy

Người dùng chỉ thấy hướng dẫn đơn giản. Skill và MCP nằm phía sau app/server trung gian, AI local gọi công cụ để làm việc nhẹ, việc khó chuyển AI mạng.

## Công cụ MCP đề xuất
- `tao_mini_game_tu_anh`: nhận ảnh + câu lệnh + lớp/môn/dạng game, trả file HTML chơi offline + ảnh thu nhỏ + tên game. AI local kiểm tra file mở được, nút bấm được, chơi hết 1 lượt; lỗi thì sửa hoặc chuyển AI mạng.
- `luu_game_thiet_bi`: lưu HTML, ảnh thu nhỏ, câu lệnh, ngày tạo vào thư viện thiết bị; liệt kê/chơi lại/xóa.
- `cai_dat_gio_hoc`: nhận giờ học, hạn mức xem phim, phút thưởng, giờ đi ngủ; trả lịch áp dụng và câu hướng dẫn phụ huynh dễ hiểu.
- `cong_phut_thuong`: bé hoàn thành bài thì cộng phút xem phim, ghi nhật ký, gửi báo cáo Zalo.
- `xin_them_gio`: bé xin thêm phút, tạo yêu cầu duyệt 1 chạm cho phụ huynh qua Zalo, nhận duyệt/từ chối.
- `bao_cao_ngay`: tổng hợp phút học, phút xem phim, phút thưởng còn lại, bài đã hoàn thành.

## Nguyên tắc
- Không hiện chữ MCP/skill/token cho người dùng.
- Hướng dẫn trong app chỉ 3-4 bước, lời thường, nút lớn.
- AI local làm việc nhẹ và kiểm tra; tạo game khó, giảng ảnh, gọi giọng dùng AI mạng qua server trung gian.
- Không khóa tính năng trong bản test khi chị chưa chốt.
