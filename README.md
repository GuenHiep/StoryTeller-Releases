# StoryTeller cho Windows

StoryTeller tạo truyện nhiều tập bằng Gemini, tạo một ảnh bìa chung và đăng toàn bộ bộ truyện lên website đọc truyện NextChapter đi kèm. App dùng Google Sheets để nhận yêu cầu và theo dõi kết quả, còn Google Drive lưu các tập đã tạo.

## Tải và sử dụng

1. Tải tệp `StoryTeller-*.exe` từ [bản Windows mới nhất](https://github.com/GuenHiep/StoryTeller-Releases/releases/latest) và mở ứng dụng. Bản EXE chạy trực tiếp trên Windows mà không cần cài Python.
2. Trong **Cài đặt**, cấu hình Gemini API, Google Apps Script và Drive. Nếu dùng tạo bìa tự động, cài Google Chrome và chọn **Đăng nhập tạo bìa**.
3. Để chạy theo hàng chờ, điền `TITLE` và `CONTENT` trong `input_auto_upload`, tích `STATUS`, rồi vào **Tạo truyện → Chạy tự động từ Sheet**. Theo dõi kết quả trong `output_auto_upload` theo mã `TASK`.

## Công nghệ

Ứng dụng dùng Python và Tkinter cho giao diện Windows, Gemini API để viết truyện, Playwright với Chrome để tạo và tải ảnh từ Gemini Web, cùng Google Apps Script để kết nối Sheets và Drive. PyInstaller đóng gói EXE. Nút **Cập nhật ứng dụng** tải bản mới trực tiếp từ kho này.
