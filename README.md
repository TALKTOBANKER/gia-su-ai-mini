# Gia Sư AI Mini Cho Bé — BẢN CUỐI DUY NHẤT

Đây là repo app duy nhất Aistudio đọc để đóng gói. Mọi bản cũ, ghi chú cũ,
đặc tả cũ mâu thuẫn với file này và `DAC-TA-KHOA-CHAT.md` đều đã bỏ.
Không đọc repo cũ nào khác cho app này.

## Bố cục vận hành duy nhất (chốt 30/12/2026)

```
App Gia Sư AI Mini Cho Bé
├── Cô Titi = Gemini
│   └── Đường gọi DUY NHẤT: https://titi-proxy.cygnus-gia-su.workers.dev
│       (chữ / ảnh / file / mini game / gọi thoại Live qua proxy này)
│       API key Gemini do khách tự gắn trong Cài đặt, lưu trên máy khách.
│       App KHÔNG gọi thẳng generativelanguage.googleapis.com.
├── Thầy Toto = VietBot / server Toto riêng
│   └── Tách riêng tuyệt đối với Titi. Không gắn Gemini/API key Gemini vào Toto.
│       Chưa nối được thì hiện "Đang kết nối VietBot", không giả Gemini.
└── MCP Hub 25 công cụ (hạ tầng phía sau, ẩn khỏi giao diện)
    ├── https://gia-su-mcp.cygnus-gia-su.workers.dev (VietBot/Toto)
    └── https://gia-su-mcp-web.cygnus-gia-su.workers.dev/mcp (web/app)
```

- MCP Hub là hạ tầng vận hành chính thức, giữ nguyên. Mã nguồn MCP nằm ở
  repo hạ tầng `TALKTOBANKER/gia-su-mcp` (chỉ để triển khai worker, Aistudio
  KHÔNG đọc repo đó để đóng gói app). Đặc tả app chỉ nằm ở repo này.
- Không ghi chú kỹ thuật/MCP/token/API key trên giao diện. Chỉ hướng dẫn
  sử dụng đơn giản cho phụ huynh/bé.
- Tuyệt đối không bài/câu/số mẫu. Khoan khóa gói phí, bản test mở hết.
- Giữ package/chữ ký cũ, chỉ tăng versionCode. Không Publish — chị tự xuất bản.

## Cấu trúc app (chốt 19:04 30/12/2026)

Chi tiết khóa chặt: `DAC-TA-KHOA-CHAT.md`. Tóm tắt:

- Mở app vào thẳng trang chủ như cũ. Bỏ hologram mở đầu, bỏ ba chấm/menu
  mở rộng, bỏ chỗ "cô giáo Titi sẵn sàng". Không đăng nhập/thông báo.
- Lớp/môn/vai trò chọn ở trang chủ ngoài khung chat; chụp ảnh/gửi file
  trong từng AI riêng.
- Cài đặt chỉ 3 mục: cài vai trò, khóa API Gemini khách tự gắn, gói phí.
- Trang Hướng dẫn (thuộc khu Cài đặt): quy tắc sử dụng + nghe và text đủ
  7 bước, nút **Nghe hướng dẫn**, không ghi tên giọng/ghi chú kỹ thuật.
  File giọng: `huong-dan-bao-ngoc/hd_1.mp3` … `hd_7.mp3`.
- Mini game: nút trong khung chat Titi, cô tự đề xuất + tạo theo
  `SKILL-TAO-MINI-GAME.md`, mục Mini game chỉ chơi game đã tạo, bé không tự tạo.
- Quản lý giờ học: `QUAN-LY-GIO-HOC.md` (Phụ huynh/Bé, PIN, bỏ Zalo).
- Logo: `logo.png`. Ảnh mẫu giao diện/model: `giao-dien-mau/`, `mau-model-titi/`
  (chỉ tham chiếu hình ảnh, hologram không hiện khi mở app).

## Đường Gemini chống văng app (bắt buộc)

- Xóa sạch mọi code gọi Gemini trực tiếp cũ trong app. Chỉ còn 1 đường qua
  `titi-proxy` cho chữ/ảnh/file/mini game/gọi thoại.
- App tự nén ảnh mọi máy xuống dưới 1 MB, tự đổi JPEG/PNG, giữ chữ rõ,
  trước khi gửi. PDF/file lớn báo giới hạn rõ ràng, không crash.
- Mọi lỗi mạng/API hiện thông báo tiếng Việt trong app, tuyệt đối không
  văng ra màn hình chính. Gọi Live rớt tự nối lại giữ ngữ cảnh, phụ đề
  Việt hai chiều, giấu thinking tiếng Anh.
- Không key cứng, không ghi giá trị key vào app/repo/log.
