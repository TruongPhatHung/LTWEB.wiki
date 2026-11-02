[🇬🇧 English](Contributing) | [🇻🇳 Tiếng Việt](Contributing-VI)

# Đóng góp cho dự án

Chúng tôi hoan nghênh mọi đóng góp. Hãy tập trung vào thay đổi cần thiết và đảm bảo website vẫn hoạt động như một dự án front-end tĩnh.

## Quy trình

1. Fork repository.
2. Clone bản fork về máy.
3. Tạo một feature branch.
4. Thực hiện thay đổi cần thiết.
5. Kiểm tra trang bị ảnh hưởng trên trình duyệt.
6. Commit và push thay đổi.
7. Tạo Pull Request mô tả nội dung đã thay đổi.

## Ví dụ lệnh Git

```bash
git switch -c feature/your-change

git add .
git commit -m "Add your change description"

git push -u origin feature/your-change
```

## Hướng dẫn

- Giữ cấu trúc HTML / CSS / JavaScript hiện tại trừ khi cần refactor.
- Sử dụng đường dẫn tương đối cho hình ảnh, âm thanh, stylesheet và script cục bộ.
- Giữ tên nhất quán giữa HTML ID, CSS selector và JavaScript.
- Tránh thêm các tệp media dung lượng lớn nếu dự án không cần.
- Kiểm tra điều hướng, phát nhạc và responsive layout trước khi gửi thay đổi.
- Cập nhật changelog và Wiki khi hành vi hoặc cấu trúc dự án thay đổi.

## Báo cáo lỗi

Một báo cáo lỗi hữu ích nên bao gồm trình duyệt, các bước tái hiện, kết quả mong đợi, kết quả thực tế và lỗi trong Console (nếu có).
