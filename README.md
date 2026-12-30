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
