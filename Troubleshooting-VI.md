[🇬🇧 English](Troubleshooting) | [🇻🇳 Tiếng Việt](Troubleshooting-VI)

# Khắc phục sự cố

## Trang web trống hoặc không có giao diện CSS

- Xác nhận `style.css` và `maint.css` nằm đúng vị trí.
- Kiểm tra Developer Console của trình duyệt để tìm lỗi 404.
- Kiểm tra tên tệp và chữ hoa / chữ thường có khớp với đường dẫn trong HTML không.

## Không phát được âm thanh

- Xác nhận tệp âm thanh tồn tại trong `music/`.
- Kiểm tra giá trị `path` trong `song.js`.
- Thử định dạng âm thanh được hỗ trợ như MP3.
- Kiểm tra Console và tab Network của trình duyệt để tìm các yêu cầu tải tệp thất bại.

## Không hiển thị tên bài hát hoặc nghệ sĩ

- Xác nhận `song.js` được tải trước `jscript.js` trong `index.html`.
- Xác nhận biến playlist có tên `songs`.
- Kiểm tra mỗi object bài hát có `name` và `artist`.

## Thanh tua hoặc thời lượng không chính xác

- Xác nhận tệp âm thanh hợp lệ và có metadata có thể đọc được.
- Thử chạy bằng local web server thay vì mở trực tiếp tệp HTML.
- Kiểm tra Console của trình duyệt để tìm lỗi JavaScript.

## Nút Dark Mode không hoạt động

- Xác nhận `maint.js` đã được tải.
- Xác nhận ID của nút là `changeColorBtn`.
- Xác nhận các CSS selector trong `maint.css` khớp với class hoặc attribute được JavaScript thay đổi.

## Vẫn chưa khắc phục được?

Tạo Issue trong repository và cung cấp:
- Trình duyệt và hệ điều hành.
- Các bước để tái hiện lỗi.
- Kết quả mong đợi và kết quả thực tế.
- Lỗi trong Console (nếu có).
- Ảnh chụp màn hình nếu cần thiết.
