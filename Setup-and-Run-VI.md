[🇬🇧 English](Setup-and-Run) | [🇻🇳 Tiếng Việt](Setup-and-Run-VI)

# Cài đặt và chạy dự án

## Yêu cầu

- Trình duyệt hiện đại (Chrome, Firefox, Edge hoặc Safari).
- Git nếu bạn muốn clone repository.
- Khuyến nghị sử dụng local static web server để kiểm thử. Với cấu trúc front-end tĩnh hiện tại, bạn không cần cài Node.js.

## Clone repository

```bash
git clone https://github.com/TruongPhatHung/LTWEB.git
cd LTWEB
```

## Chạy dự án trên máy tính

### Cách A — mở trực tiếp trang web

Mở tệp `index.html` bằng trình duyệt.

### Cách B — sử dụng Live Server trong Visual Studio Code

1. Mở thư mục repository bằng Visual Studio Code.
2. Cài đặt / bật extension **Live Server**.
3. Nhấn chuột phải vào `index.html`.
4. Chọn **Open with Live Server**.

Sử dụng local server giúp tránh một số giới hạn của trình duyệt có thể ảnh hưởng đến việc tải các tệp media cục bộ.

## Kiểm tra dự án

1. Mở trang chính.
2. Kiểm tra tên bài hát và nghệ sĩ có hiển thị không.
3. Nhấn Play và xác nhận âm thanh bắt đầu phát.
4. Kiểm tra Pause, Previous và Next.
5. Kéo thanh tua và kiểm tra thời gian phát.
6. Mở trang bảo trì và nhật ký phiên bản.
7. Kiểm tra nút đổi giao diện.

Nếu bài hát không phát, hãy kiểm tra đường dẫn trong `song.js` và xác nhận tệp được tham chiếu có tồn tại trong repository.
