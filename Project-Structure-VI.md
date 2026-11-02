[🇬🇧 English](Project-Structure) | [🇻🇳 Tiếng Việt](Project-Structure-VI)

# Cấu trúc dự án

Danh sách dưới đây phản ánh các tệp và thư mục đang hiển thị trong repository.

```text
LTWEB/
├── .github/
│   └── workflows/
├── images/
├── music/
├── .gitignore
├── LICENSE
├── README.md
├── index.html
├── style.css
├── jscript.js
├── song.js
├── maintenance.html
├── maint.css
├── maint.js
└── changelog.html
```

## Các tệp quan trọng

| Tệp / thư mục | Chức năng |
|---|---|
| `index.html` | Trang trình phát nhạc chính và điều hướng trang |
| `style.css` | Giao diện chính của trình phát |
| `jscript.js` | Điều khiển phát nhạc, chuyển bài, tiến trình và thời gian |
| `song.js` | Dữ liệu playlist được `jscript.js` sử dụng |
| `images/` | Các tài nguyên hình ảnh của website |
| `music/` | Các tệp âm thanh trong playlist |
| `maintenance.html` | Trang bảo trì / báo lỗi |
| `maint.css` | CSS dùng cho các trang liên quan đến bảo trì |
| `maint.js` | Xử lý trang bảo trì và một số hành vi giao diện |
| `changelog.html` | Trang lịch sử phiên bản |
| `.github/workflows/` | Các tệp workflow của GitHub Actions |

Hãy giữ tên tệp và thư mục thống nhất với đường dẫn được tham chiếu trong HTML, CSS và JavaScript. Khi triển khai lên hosting, đường dẫn có thể phân biệt chữ hoa và chữ thường.
