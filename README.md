# PET PH Trame

App điện thoại tinh gọn chỉ gồm **Xóa nền** và **Tạo trame** cho in DTF.

- Xử lý ảnh hoàn toàn trên trình duyệt của người dùng; không tải ảnh lên server.
- Xóa nền: preset 300 LPI, 22,5°, hạt tròn.
- Tạo trame: chỉnh LPI, góc và dạng hạt theo thời gian thực.
- Hiện nền áo để xem kết quả; nền áo không xuất kèm.
- Xuất PNG full-resolution, tự trim, nền trong suốt, 300 DPI.

## Deploy GitHub Pages

Repository này là website tĩnh. Trong GitHub: **Settings → Pages → Build and deployment → Deploy from a branch → main / (root)**.

File `index.html` cũng có thể mở trực tiếp trên máy để dùng offline (font sẽ dùng font hệ thống nếu không có mạng).

## Cài như app trên điện thoại (PWA, dùng offline)

- iPhone: mở link bằng Safari → **Chia sẻ → Thêm vào Màn hình chính**. Icon PET PH sẽ hiện như app, mở toàn màn hình.
- Android: mở bằng Chrome → menu **⋮ → Cài đặt ứng dụng / Thêm vào màn hình chính**.
- Mở lần đầu cần mạng để app tự lưu vào máy; từ lần sau mở và xử lý ảnh được cả khi mất mạng, không phụ thuộc Muse hay GitHub.
- Khi cập nhật `index.html`, tăng số `VERSION` trong `sw.js` (ví dụ `pet-ph-trame-v2`) để điện thoại lấy bản mới ở lần mở có mạng tiếp theo.


## Khổ in

- Chọn **Khóa ngang** hoặc **Khóa cao**, nhập kích thước cm cho cạnh bị khóa.
- Cạnh còn lại tự tính theo tỉ lệ hình sau autocrop sát biên.
- PNG xuất ra đúng khổ in ở 300 DPI, nền trong suốt.
