# Web Đăng Kí Tình Nguyện — Khoa Sinh Học, ĐH Sư Phạm Hà Nội 2

Nền tảng đăng kí tình nguyện nhiều mục, realtime, chống tranh chấp bằng Firestore Transaction.
Chạy miễn phí: GitHub + Vercel + Firebase Spark.

## Cách dùng
- **Sinh viên:** mở web → chọn mục đang mở → đăng nhập Google → bấm "+ Đăng ký" ở ô còn chỗ.
- **Admin** (email khai trong `index.html` / `firestore.rules`): tạo mục mới, dựng bảng tự do kiểu Excel
  (thêm/xóa dòng-cột, gộp ô, đặt ô chữ / ô đăng kí kèm số người tối đa), khóa/mở từng mục,
  xóa đăng kí sai, xuất Excel kết quả từng mục.

## Cấu trúc
- `index.html` — toàn bộ ứng dụng (1 file duy nhất)
- `firestore.rules` — Firestore Security Rules v2 cho collection `events`
- `vercel.json` — cấu hình deploy Vercel (static, không build)

## Dữ liệu (Firestore)
Mỗi mục là 1 document `events/{eventId}`: chứa `grid` (cấu trúc bảng tự do) và 1 field
cho mỗi ô đăng kí `r{row}_c{col}` = `{ cap, regs: { uid: { name, email, time } } }`.
