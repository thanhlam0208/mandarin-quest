# Mandarin Quest — PWA Học Tiếng Trung & Tập Trung

Bộ mã nguồn sẵn sàng đưa lên **GitHub Pages** và cài đặt như ứng dụng (PWA) trên iPhone / Android / Desktop.

## 1. Đưa lên GitHub Pages (2 phút)

1. Tạo một repository mới trên GitHub (ví dụ: `mandarin-quest`).
   - Có thể để **Private** (nếu dùng GitHub Pro) hoặc **Public** (an toàn vì dữ liệu học tập của bạn **không** nằm trong repo, mà lưu trên thiết bị).
2. Tải toàn bộ 5 file trong thư mục này lên repo (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `.gitignore`, `README.md`).
   - Hoặc dùng lệnh Git:
     ```bash
     git init
     git add .
     git commit -m "Initial Mandarin Quest PWA v3.0"
     git branch -M main
     git remote add origin https://github.com/<tai-khoan>/mandarin-quest.git
     git push -u origin main
     ```
3. Trên GitHub, vào **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**.
4. Chờ ~1 phút, GitHub sẽ cấp link `https://<tai-khoan>.github.io/mandarin-quest/`.
5. Trên iPhone (Safari): mở link đó → nhấn nút **Chia sẻ (Share)** → **Thêm vào Màn hình chính (Add to Home Screen)**.

## 2. Lưu trữ dữ liệu an toàn

- **Mặc định (Local-first):** Toàn bộ tiến độ học, phiên Focus, lịch học, từ vựng tùy chỉnh, công trình thế giới và nhật ký được lưu bằng **IndexedDB** (dự phòng `localStorage`) ngay trên thiết bị của bạn. Không gửi dữ liệu cá nhân lên GitHub.
- **Sao lưu định kỳ (Khuyên dùng):** Vào **Profile → Xuất JSON** để lưu file `mandarin-quest-backup-YYYY-MM-DD.json` lên iCloud Drive / Google Drive. Khi đổi máy chỉ cần nhấn **Khôi phục JSON**.
- **Lưu ý bảo mật:** File `.gitignore` đã chặn sẵn `mandarin-quest-backup-*.json` để bạn không vô tình commit dữ liệu cá nhân lên GitHub public.

## 3. Nâng cấp đồng bộ nhiều thiết bị (Tùy chọn: Firebase Firestore)

Nếu muốn đồng bộ tự động giữa iPhone và máy tính:
1. Tạo project miễn phí tại [Firebase Console](https://console.firebase.google.com/).
2. Bật **Authentication** (Google Sign-In hoặc Email/Password) và **Cloud Firestore**.
3. Đặt **Firestore Security Rules** như sau để chỉ mình bạn đọc/ghi được dữ liệu:
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```
4. Không bao giờ commit mật khẩu hoặc service-account key vào repo GitHub.


## 4. Bản nâng cấp 3.1.0 — Reliability & Premium UX

Bản 3.1.0 tập trung củng cố nền tảng hiện có, không thay thế cấu trúc dữ liệu hoặc xóa tiến độ học:

- IndexedDB ghi tuần tự để giảm nguy cơ các lần lưu chồng lấn.
- Giữ snapshot gần nhất làm bản dự phòng trong IndexedDB và localStorage.
- Khi khởi động, chọn snapshot hợp lệ có `updatedAt` mới nhất giữa các bản lưu.
- Khôi phục JSON có kiểm tra cấu trúc, giới hạn file 10 MB, hiển thị thông tin bản sao lưu và yêu cầu xác nhận.
- Cảnh báo nếu bản sao lưu cũ hơn dữ liệu hiện tại; giữ bản hiện tại trước khi khôi phục.
- Hỗ trợ giao diện Theo thiết bị / Sáng / Tối; dữ liệu phiên bản cũ được ánh xạ tương thích.
- Tôn trọng cài đặt giảm chuyển động của hệ điều hành, bổ sung focus-visible và cho phép phóng to trang trên iPhone.
- Service Worker ưu tiên mạng cho trang điều hướng, giúp nhận phiên bản mới; chỉ dọn cache thuộc Mandarin Quest, không xóa cache của ứng dụng khác cùng origin.
- GitHub Actions kiểm tra cú pháp JavaScript nội tuyến, service worker và manifest.

### Lưu ý về dữ liệu

Bản dự phòng tự động là lớp phục hồi bổ sung, không thay thế việc xuất JSON định kỳ ra iCloud Drive hoặc nơi lưu trữ riêng. IndexedDB/localStorage vẫn nằm trong phạm vi dữ liệu trình duyệt của từng thiết bị; phiên bản này chưa đồng bộ tự động giữa iPhone và máy tính.
