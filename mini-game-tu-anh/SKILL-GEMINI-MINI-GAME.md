# Skill Gemini: Tạo mini game từ ảnh thành HTML

Dùng cho tính năng Premium trong Gia Sư AI Mini Titi. Phụ huynh/bé úp ảnh kèm câu lệnh, Gemini tạo 1 file HTML chơi được ngay, lưu trên thiết bị.

## Đầu vào
- Ảnh bài tập/tranh/nhân vật do người dùng úp, chỉ gửi khi bấm Tạo game.
- Câu lệnh yêu cầu, lớp, môn, độ tuổi.
- Dạng game gợi ý: ghép cặp trí nhớ, chạm đúng đáp án, xếp hình, đố vui, nối cặp, đếm số.

## Đầu ra bắt buộc
- Đúng 1 file HTML tự chứa, chơi offline, không thư viện ngoài, không khóa giá trong file game.
- Ảnh người dùng nhúng base64 trong HTML, giữ đúng ảnh gốc, không đổi màu, chỉ ghép hiệu ứng/game lên ảnh.
- Tiếng Việt dễ hiểu cho mẹ và bé, chữ lớn, nút lớn, chơi bằng chạm trên điện thoại dọc và ngang.
- Màn đầu hiện tên game, cách chơi 1 câu, nút Chơi ngay lớn nhất; có nút chơi lại, về thư viện, điểm/sao, âm thanh chạm/đúng/sai/thắng bằng WebAudio nhẹ, tắt tiếng được.
- Không bài/câu/số mẫu bịa ngoài ảnh; nội dung học lấy từ ảnh và câu lệnh, không cho đáp án ngay nếu là bài tập, gợi ý từng bước.
- Kiểm tra trước khi xuất: mở file, bấm mọi nút, hoàn thành 1 lượt chơi, không tràn ngang, không nút bị che bởi thanh hệ thống, game kết thúc có khen và chơi lại.

## Lưu trữ thiết bị
App lưu file HTML + ảnh thu nhỏ + tên game + câu lệnh + ngày tạo trong bộ nhớ thiết bị, thư viện chơi lại/xóa được, phụ huynh xóa toàn bộ được. Không lưu khóa API trong file game; khóa Gemini nằm phía server trung gian, mỗi gia đình có hạn mức tạo game Premium riêng.
