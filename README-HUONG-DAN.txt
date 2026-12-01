LITTLE ENGLISH – PWA

CẤU TRÚC
- index.html: ứng dụng gốc đã được thêm metadata PWA và đăng ký service worker.
- manifest.json: thông tin để trình duyệt nhận diện ứng dụng có thể cài đặt.
- sw.js: lưu bộ khung ứng dụng để mở lại khi ngoại tuyến.
- icons/: biểu tượng ứng dụng.

TRIỂN KHAI GITHUB PAGES (WINDOWS)
1. Giải nén toàn bộ ZIP.
2. Mở repository GitHub của bạn.
3. Chọn Add file > Upload files.
4. Mở thư mục Little-English-PWA trên máy tính, chọn TẤT CẢ nội dung bên trong
   (index.html, manifest.json, sw.js, thư mục icons), kéo vào trang Upload files.
   Lưu ý: không tải riêng thư mục bao ngoài Little-English-PWA.
5. Chọn Commit changes.
6. Vào Settings > Pages.
7. Build and deployment: Deploy from a branch.
8. Branch: main; Folder: /(root); Save.
9. Đợi GitHub Pages phát hành rồi mở URL dạng:
   https://TEN-GITHUB.github.io/TEN-REPOSITORY/

CÀI ĐẶT
- Android: mở URL bằng Chrome > menu ⋮ > Install app / Add to Home screen.
- iPhone/iPad: mở URL bằng Safari > nút Share > Add to Home Screen.
- Windows: mở URL bằng Edge hoặc Chrome, chọn biểu tượng Install trên thanh địa chỉ
  hoặc menu trình duyệt > Install this site as an app.

LƯU TRỮ LOCAL – KEEP
- Ứng dụng tiếp tục dùng localStorage và IndexedDB như bản HTML gốc.
- Dữ liệu được lưu riêng trên từng trình duyệt/thiết bị; không tự đồng bộ qua GitHub.
- Dữ liệu đã lưu khi mở file HTML bằng file:// không tự chuyển sang website HTTPS,
  vì đây là một vùng lưu trữ khác. Nếu đã có tiến độ quan trọng trong bản cũ,
  hãy dùng chức năng Export JSON của ứng dụng cũ và Import JSON trong bản PWA.
- Không xóa dữ liệu trình duyệt hoặc gỡ dữ liệu trang web nếu muốn giữ tiến độ.

GHI CHÚ
- Các tính năng cần window.claude (ví dụ dịch/xếp từ bằng AI) chỉ hoạt động trong
  môi trường Claude có cung cấp API đó. Bản PWA độc lập không tự có dịch vụ AI này.
- Âm thanh đọc từ phụ thuộc giọng đọc mà hệ điều hành/trình duyệt cài sẵn.
- Sau khi cập nhật mã, tăng CACHE_NAME trong sw.js (ví dụ v1 thành v2) để buộc
  trình duyệt tải bộ đệm mới.
