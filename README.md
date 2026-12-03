# QR APK

Website tĩnh bằng HTML, CSS và JavaScript thuần để tạo mã QR từ liên kết tải APK.

## Sử dụng

1. Đưa file APK lên GitHub Releases (khuyến nghị) hoặc một nơi lưu trữ đáng tin cậy.
2. Sao chép liên kết tải APK, mở website và dán URL vào ô nhập.
3. Nhấn **Tạo mã QR**. Quét thử mã trước khi chia sẻ; có thể tải QR về dạng PNG.

Website không chứa APK. Mỗi liên kết được nhập sẽ được mã hóa vào QR trên trình duyệt; thư viện QR được tải từ CDNJS.

## Chạy website trên GitHub Pages

1. Mở **Settings → Pages** của repository.
2. Trong **Build and deployment**, chọn **Deploy from a branch**.
3. Chọn nhánh `main` và thư mục `/(root)`, rồi nhấn **Save**.
4. Sau khi GitHub Pages triển khai xong, mở URL được hiển thị trong phần Pages.

Không cần build step hay backend.
