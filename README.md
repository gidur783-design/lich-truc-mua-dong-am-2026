# Lịch trực Mùa Đông Ấm năm 2026

Web đăng ký lịch trực sinh viên — realtime, chống ghi đè bằng Firestore Transaction.
Chạy miễn phí: GitHub + Vercel + Firebase Spark.

## Cấu trúc
- `index.html` — toàn bộ ứng dụng (1 file duy nhất)
- `firestore.rules` — Firestore Security Rules (dán vào Firebase Console → Firestore → Rules)
- `vercel.json` — cấu hình deploy Vercel (static, không build)

## Việc cần làm trước khi deploy
1. Firebase Console: tạo project (Spark), bật Authentication → Google, tạo Firestore Database
2. Đăng ký Web App trong Firebase để lấy `firebaseConfig`, dán vào `index.html`
3. Đổi `ADMIN_EMAIL` trong `index.html` và email trong `firestore.rules` (phải trùng nhau)
4. Thêm domain Vercel vào Firebase Authentication → Settings → Authorized domains

## Deploy Vercel
Import repo GitHub này vào Vercel → Framework: Other → Root: ./ → Deploy (không cần build command).
