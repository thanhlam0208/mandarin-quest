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


## 5. Mandarin Quest 3.2 — HSK 2.0 Learning Engine

### Chuẩn chương trình

Bản học tập này giữ đúng hệ **HSK 2.0 / hệ 6 cấp (danh mục 2009)**, không trộn với HSK 3.0 hoặc 《国际中文教育中文水平等级标准》.

- Danh mục cấp 1–4 có 1.200 mục từ tích lũy.
- Dữ liệu được gộp thành 1.193 thẻ từ duy nhất; 7 dạng chữ trùng nhau được gộp để giữ các cách đọc/từ loại trong phần senses.
- HSK4 có 600 mục từ mới theo bộ dữ liệu.
- Lọc riêng HSK1, HSK2, HSK3, HSK4; tìm kiếm chữ Hán, pinyin và nghĩa.
- Phân trang 36 thẻ mỗi lượt để tránh render hàng nghìn phần tử cùng lúc trên iPhone.
- Từ mới được đưa vào kho trước, không tự động biến toàn bộ 1.193 thẻ thành từ đến hạn ôn. Người học chủ động chọn “Học 1 từ mới / ôn tự do”, sau đó SRS mới lập lịch cho thẻ đó.
- Khi đồng bộ danh mục, dữ liệu SRS, từ tự tạo và ví dụ đã có được giữ lại; không xóa các mục cá nhân.

### Bài học HSK4

Có 12 bài học gốc do Mandarin Quest biên soạn, bám theo chủ đề giao tiếp và điểm ngữ pháp trung cấp:

1. Kế hoạch và quản lý thời gian
2. Học tập và hiệu suất công việc
3. Sức khỏe và thói quen
4. Du lịch và giao thông
5. Quan hệ và giao tiếp
6. Môi trường và trách nhiệm
7. Công nghệ trong đời sống
8. Mua sắm và lựa chọn
9. Giáo dục và trưởng thành
10. Văn hóa và nghệ thuật
11. Trao đổi và phối hợp công việc
12. Tổng ôn HSK4 2.0

Mỗi bài gồm mục tiêu, từ khóa, giải thích cấu trúc, câu mẫu có pinyin và dịch Việt, hội thoại, đoạn đọc và câu hỏi đọc hiểu. Tiến độ và số lần làm bài được lưu trong hồ sơ học tập; phần thưởng chỉ nhận một lần cho mỗi bài.

### Nguồn từ vựng và giới hạn dịch nghĩa

Danh mục HSK 2.0 được lấy từ bản dữ liệu có đối chiếu của **marpalo/hsk-vocabulary-dataset**, dựa trên danh sách HSK chính thức từ chinesetest.cn. Dữ liệu danh mục được phát hành theo CC BY 4.0; Mandarin Quest giữ thông tin nguồn và ghi công tại đây.

- Dataset: https://github.com/marpalo/hsk-vocabulary-dataset
- Nguồn đề cương HSK: https://www.chinesetest.cn/HSK
- Attribution: Data: https://chinese-typing-practice.com/data/ · CC BY 4.0

**Minh bạch về bản dịch:** dữ liệu định nghĩa gốc cung cấp chú giải tiếng Anh và pinyin chính thức; chưa phải bộ dịch tiếng Việt đã được biên tập đầy đủ. Vì vậy app hiển thị rõ chú giải Anh ngữ tham khảo thay vì tự tạo bản dịch Việt không kiểm chứng. Có thể mở từng thẻ để nhập/chỉnh nghĩa Việt. Các bài học gốc trong Mandarin Quest đã có phần giải thích và dịch Việt. Bản nâng cấp tiếp theo nên bổ sung bản dịch Việt được rà soát theo từng từ, không dùng bản dịch máy chưa kiểm tra làm đáp án chuẩn.

### Offline và dữ liệu

Service Worker precache hai tệp dữ liệu HSK để có thể học offline sau khi lần đầu tải thành công. Danh mục được nhập vào state hiện có theo hanzi, giữ nguyên SRS và từ do người học thêm. Không có thao tác reset database hoặc ghi đè toàn bộ tiến độ.
