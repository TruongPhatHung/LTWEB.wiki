[🇬🇧 English](Features) | [🇻🇳 Tiếng Việt](Features-VI)

# Các chức năng

## Trình phát nhạc

Giao diện trình phát nhạc hiện tại bao gồm:

- Hiển thị tên bài hát và nghệ sĩ.
- Khu vực hiển thị ảnh bìa / đĩa nhạc.
- Phát âm thanh bằng HTML Audio.
- Điều khiển phát / tạm dừng.
- Điều khiển chuyển bài trước và bài tiếp theo.
- Thanh tua cùng thời gian hiện tại / tổng thời lượng.
- Tự động chuyển sang bài tiếp theo khi bài hiện tại kết thúc.

Logic phát nhạc trong `jscript.js` đọc danh sách phát từ `song.js` thông qua mảng `songs`.

## Điều hướng website

Thanh điều hướng trong `index.html` liên kết đến:

- `index.html` — Trình phát nhạc.
- `maintenance.html` — Bảo trì & Báo lỗi.
- `changelog.html` — Nhật ký phiên bản.

## Điều khiển giao diện

Thanh điều hướng chính có nút **Dark Mode** với ID `changeColorBtn`. Hành vi giao diện được triển khai thông qua các tệp JavaScript / CSS liên quan đến trang bảo trì. Khi chỉnh sửa, hãy kiểm tra phần triển khai hiện tại trong `maint.js` và `maint.css`.

## Phạm vi chức năng

Wiki này không khẳng định các chức năng tài khoản người dùng, lưu trữ phía máy chủ, dịch vụ streaming, tìm kiếm hoặc chỉnh sửa playlist đã được triển khai. Chỉ bổ sung các chức năng đó vào trang này khi chúng thực sự tồn tại trong mã nguồn.
