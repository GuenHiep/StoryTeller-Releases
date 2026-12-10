# StoryTeller

StoryTeller là ứng dụng Windows tạo và đăng truyện nhiều tập bằng AI. Mỗi bộ có 5 tập và một ảnh bìa chung. App lưu từng tập lên Google Drive và đăng đầy đủ trên web đọc truyện chạy trên máy. Google Sheets nhận tên truyện, đoạn mở đầu và link đọc tiếp.

## Bắt đầu

1. Tải file .exe từ [GitHub Releases](https://github.com/GuenHiep/StoryTeller-Releases/releases/latest) và mở ứng dụng.
2. Trong **Cài đặt**, nhập khóa Gemini API và thông tin kết nối Apps Script, Drive. Đăng nhập Gemini trong Chrome để tạo ảnh bìa.
3. Bấm **Tạo truyện** để chọn ngôn ngữ và chủ đề. Bấm **Mở website truyện** để đọc kết quả.

Để cập nhật, nhập kho `GuenHiep/StoryTeller-Releases` trong **Cài đặt**, rồi bấm **Cập nhật ứng dụng**.

## Công nghệ

- **Python và Tkinter** cho ứng dụng Windows. **PyInstaller** đóng gói thành file .exe.
- **Gemini API** viết truyện. **Playwright và Chrome** tạo ảnh bìa trong Gemini Web. **Pillow** xử lý ảnh.
- **Google Apps Script, Drive và Sheets** lưu tệp và đồng bộ thông tin truyện.
- **Python HTTP server, HTML, CSS và JavaScript** phục vụ web đọc truyện. **GitHub Releases** phân phối bản cập nhật.
