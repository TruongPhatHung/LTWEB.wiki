[🇬🇧 English](Music-Data) | [🇻🇳 Tiếng Việt](Music-Data-VI)

# Quản lý danh sách nhạc

## Dữ liệu playlist nằm ở đâu?

Danh sách phát được khai báo trong `song.js`. Logic trình phát trong `jscript.js` mong đợi một mảng global có tên `songs`.

Mỗi đối tượng bài hát cần cung cấp các trường được hàm `setSong()` sử dụng:

```javascript
{
    name: "Tên bài hát",
    artist: "Tên nghệ sĩ",
    path: "music/ten-bai-hat.mp3",
    image: "images/anh-bia.jpg"
}
```

Hãy sử dụng đúng tên thuộc tính (`name`, `artist`, `path` và `image`) vì `jscript.js` đọc chính xác các thuộc tính này.

## Thêm bài hát

1. Sao chép tệp âm thanh vào thư mục `music/`.
2. Sao chép ảnh bìa vào thư mục `images/`.
3. Thêm một object mới vào mảng `songs` trong `song.js`.
4. Đặt `path` và `image` thành các đường dẫn tương đối chính xác.
5. Lưu tệp và tải lại `index.html`.
6. Kiểm tra phát nhạc và chức năng chuyển bài.

## Ví dụ một phần tử playlist

```javascript
const songs = [
    {
        name: "Example Song",
        artist: "Example Artist",
        path: "music/example-song.mp3",
        image: "images/example-cover.jpg"
    }
];
```

Nếu `song.js` đã khai báo `songs`, hãy chỉnh sửa mảng hiện có thay vì khai báo thêm một mảng thứ hai.

## Một số lỗi thường gặp

- **Không tải được âm thanh:** kiểm tra tên tệp, phần mở rộng, đường dẫn tương đối và chữ hoa / chữ thường.
- **Không hiển thị ảnh bìa:** kiểm tra đường dẫn `image` và xác nhận ảnh tồn tại.
- **Next / Previous hoạt động không đúng:** xác nhận playlist là một mảng và có ít nhất một phần tử hợp lệ.
- **Thời lượng hiển thị sai:** chờ metadata âm thanh tải xong và thử bằng một tệp âm thanh hợp lệ.
