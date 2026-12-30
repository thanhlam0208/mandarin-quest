# Study Quest — Personal Study Planner

Study Quest là ứng dụng web/PWA giúp quản lý **thời gian học tập và mục tiêu cá nhân**. Ứng dụng không cung cấp nội dung dạy học, từ điển, flashcard, khóa học hay bài luyện tập.

## Tính năng

- **Tổng quan:** lịch trình hôm nay, thời gian tập trung, nhiệm vụ hoàn thành, mục tiêu và kế hoạch tuần.
- **Lịch học:** tạo hoạt động theo ngày, giờ, thời lượng, nhóm hoạt động và ghi chú; xem lịch theo tháng.
- **Mục tiêu:** thiết lập mục tiêu, ngày bắt đầu, hạn hoàn thành, đơn vị đo và cập nhật tiến độ.
- **Tập trung:** bộ đếm phiên tập trung/nghỉ có thể tùy chỉnh; ghi nhận phiên hoàn tất vào lịch sử.
- **Thống kê:** tổng thời gian, phiên tập trung, tỷ lệ hoàn thành và biểu đồ 7 ngày.
- **Sao lưu:** xuất/khôi phục dữ liệu JSON.
- **PWA:** có thể cài lên màn hình chính; cache app shell để mở offline sau lần tải đầu tiên.

## Dữ liệu và quyền riêng tư

Dữ liệu được lưu cục bộ trong trình duyệt bằng `localStorage`, không gửi lên máy chủ. Dữ liệu giữa các thiết bị không tự đồng bộ. Hãy xuất file sao lưu định kỳ trước khi xóa dữ liệu trình duyệt hoặc đổi thiết bị.

Lưu ý: bản tái thiết kế dùng kho dữ liệu mới `study-quest-planner-v1`. Dữ liệu cũ của Mandarin Quest không được tự động chuyển đổi hoặc xóa; nếu trình duyệt còn giữ dữ liệu cũ, ứng dụng mới không đọc hoặc ghi đè lên kho đó.

## Công nghệ

HTML, CSS và JavaScript thuần; không cần build step, backend hoặc API key. Có thể triển khai trực tiếp trên GitHub Pages từ thư mục gốc của nhánh `main`.

## Chạy cục bộ

Mở bằng máy chủ HTTP tĩnh (ví dụ VS Code Live Server). Service Worker/PWA cần HTTPS hoặc localhost.

## Phiên bản

- **1.0.0 — Study Planner rebuild:** thay thế trải nghiệm học tiếng Trung bằng bộ công cụ quản lý lịch, mục tiêu, phiên tập trung và thống kê.
