# VNC CCM Portal 1.2 PWA

## Nội dung
- `index.html`: ứng dụng VNC CCM Portal 1.1 đã bổ sung khả năng PWA.
- `manifest.webmanifest`: tên, biểu tượng và cấu hình cài đặt.
- `sw.js`: Service Worker lưu bộ khung ứng dụng để mở lại khi ngoại tuyến.
- `icons/`: biểu tượng ứng dụng 192px và 512px.

## Cách triển khai
PWA cần được chạy qua HTTPS (hoặc localhost). Không mở `index.html` trực tiếp bằng `file://` nếu muốn cài đặt PWA/offline.

1. Giải nén toàn bộ thư mục.
2. Đưa toàn bộ nội dung trong thư mục này lên một static host hỗ trợ HTTPS (ví dụ GitHub Pages hoặc Cloudflare Pages).
3. Mở URL HTTPS trên thiết bị.
4. Android/Chrome: chọn nút Cài đặt nếu trình duyệt hiển thị, hoặc menu ⋮ → Cài đặt ứng dụng/Thêm vào màn hình chính.
5. iPhone/iPad: mở URL bằng Safari → Chia sẻ → Thêm vào màn hình chính.
6. Máy tính: Chrome/Edge thường hiển thị biểu tượng Cài đặt trên thanh địa chỉ hoặc trong menu trình duyệt.

## Lưu ý dữ liệu quan trọng
- PWA và Service Worker giúp cài ứng dụng và lưu bộ khung để mở lại khi ngoại tuyến.
- Dữ liệu hợp đồng vẫn dùng cơ chế lưu cục bộ hiện có của bản 1.1 trên từng trình duyệt/thiết bị.
- Cài PWA KHÔNG đồng bộ dữ liệu giữa máy tính và điện thoại. Muốn chuyển dữ liệu, dùng chức năng sao lưu/khôi phục JSON hiện có.
- Muốn đồng bộ đa thiết bị cần cấu hình backend và xác thực; không có backend/API key nào được thêm trong bản này.
- Không đưa hợp đồng mật hoặc dữ liệu thương mại nhạy cảm lên dịch vụ lưu trữ/AI công cộng khi chưa được tổ chức cho phép.

## Kiểm thử
Bản này đã được đóng gói và kiểm tra cấu trúc tệp/cú pháp cơ bản. Cần triển khai trên HTTPS để kiểm tra cài đặt PWA thực tế trên từng trình duyệt/thiết bị.
