# Ghi chú bản rà soát và sửa lỗi

## Đã sửa trong bản này

1. Bỏ chức năng lưu mật khẩu Admin/Giáo viên dưới dạng văn bản trong `localStorage`.
2. Khi tải bản mới, xóa dữ liệu mật khẩu cũ `SAVED_LOGIN_PASSWORDS` khỏi trình duyệt và không tự điền mật khẩu nữa.
3. Không còn ghi Gemini API Key vào `localStorage`; key chỉ được lấy từ ô nhập trong phiên hiện tại. Dữ liệu key cũ được xóa khi tải bản mới.
4. Không còn ghi GitHub Personal Access Token vào `localStorage`; chỉ lưu tên repository. Token cũ trong cấu hình trình duyệt được xóa khi tải bản mới.
5. Sửa chấm câu trả lời ngắn: chỉ chấp nhận chuỗi số hợp lệ hoàn chỉnh, không để `parseFloat` nhận nhầm đầu chuỗi như `12abc` thành `12`. Có dung sai số học rất nhỏ cho sai số dấu phẩy động.
6. Sửa thông báo sau khi gửi điểm qua `no-cors`: không còn tuyên bố máy chủ đã lưu thành công khi trình duyệt không đọc được phản hồi xác nhận.
7. Vô hiệu hóa tính năng tự sinh bài giảng mẫu mỗi ngày vì nội dung trước đó chỉ là văn bản mẫu, không phải bài giảng được AI biên soạn/thẩm định.
8. Bỏ mật khẩu mặc định khỏi thông báo lỗi đăng nhập.

## Các giới hạn bảo mật chưa thể giải quyết chỉ bằng mã nguồn tĩnh

- Xác thực Admin/Giáo viên hiện vẫn dựa trên mật khẩu kiểm tra ở JavaScript phía trình duyệt. Người có quyền xem mã nguồn có thể tìm được quy tắc/mật khẩu hoặc sửa JavaScript trên máy của họ để vượt qua kiểm tra. **Không thể biến xác thực này thành an toàn chỉ bằng cách mã hóa/ẩn chuỗi trong `index.html`.** Cần chuyển xác thực và phân quyền sang backend (ví dụ Firebase Authentication + Firestore Security Rules, hoặc server riêng) trước khi dùng cho dữ liệu thật.
- Các thao tác lưu/xóa Google Sheets dùng `mode: no-cors`; trình duyệt chỉ biết request đã được gửi, không xác minh được server đã ghi/xóa dữ liệu. Muốn xác nhận chính xác cần chỉnh Google Apps Script trả CORS/JSON phù hợp và dùng request có thể đọc response.
- Gemini API Key và GitHub token vẫn có thể bị lộ trong lúc người dùng nhập/chạy nếu máy hoặc trình duyệt đã bị xâm nhập. Với website công khai, giải pháp an toàn là proxy/backend giữ secret; không nên cấp token GitHub có quyền ghi rộng cho người dùng cuối.
- Dữ liệu `localStorage` vẫn gắn với từng trình duyệt/thiết bị; bản sửa này không tự tạo hệ thống đồng bộ nhiều thiết bị.

## Kiểm tra đã chạy

- Đã giải nén và rà soát toàn bộ các tệp trong gói ZIP được cung cấp.
- Các tệp JavaScript trong dự án vượt qua `node --check`.
- Khối JavaScript inline trong `index.html` vượt qua `node --check`.
- `danh_sach_de_thi.json` parse hợp lệ.
- Đây là kiểm tra tĩnh và kiểm tra cú pháp; chưa phải kiểm thử trình duyệt end-to-end hoặc kiểm thử backend/Google Apps Script.
