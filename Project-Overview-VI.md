[🇬🇧 English](Project-Overview) | [🇻🇳 Tiếng Việt](Project-Overview-VI)

# Tổng quan dự án

## Mục đích

LTWEB là một website front-end dạng demo, tập trung vào chức năng phát nhạc. Trang chính hiển thị tên bài hát, nghệ sĩ, khu vực đĩa / ảnh bìa, tiến trình phát và các nút bài trước / phát-tạm dừng / bài tiếp theo.

Giao diện cũng liên kết đến hai trang hỗ trợ:

1. **Bảo trì & Báo lỗi** — cung cấp thông tin bảo trì và báo lỗi.
2. **Nhật ký phiên bản** — ghi lại lịch sử cập nhật của dự án.

## Công nghệ sử dụng

| Công nghệ | Vai trò |
|---|---|
| HTML5 | Cấu trúc trang và phần tử `<audio>` tích hợp |
| CSS3 | Bố cục, giao diện trình phát và trạng thái hiển thị |
| JavaScript | Chọn bài hát và điều khiển phát nhạc |
| Font Awesome 4.7 | Biểu tượng phát nhạc và thông tin |
| GitHub Pages (nếu được bật) | Lưu trữ website tĩnh |

Theo cấu trúc repository hiện tại, dự án chưa thể hiện việc sử dụng framework front-end hoặc hệ thống build.

## Tệp khởi chạy chính

`index.html` là trang trình phát nhạc. Tệp này tải `style.css`, `maint.css`, `song.js`, `jscript.js` và `maint.js`.
