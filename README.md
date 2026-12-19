# Console Translator — các chỉnh sửa cá nhân của tôi

Đây là bản tùy chỉnh không chính thức. Tôi chỉ liệt kê những phần mình đã chỉnh sửa đến ngày 17/12/2026.

**Các chỉnh sửa dưới đây chưa có trong [bản ZIP v1.3.9-portable.4](https://github.com/TimTini/ConsoleTranslator-Releases/releases/tag/v1.3.9-portable.4).**

### Dịch phụ đề

- Thêm **Codex CLI** vào danh sách máy dịch. Mỗi câu có tối đa 6 giây, tính cả thời gian chờ trong hàng đợi. Cần cài và đăng nhập Codex CLI để dùng.
- Khi Bing từ chối yêu cầu với lỗi 403, ứng dụng có thể chuyển chính câu đó sang **SmartAI** nếu có nguồn dịch khả dụng.
- Điều chỉnh cách tính hạn mức khi nhiều câu được gửi cùng lúc. Khi hàng đợi đầy, câu bị loại có thể được gửi lại nếu xuất hiện lần nữa.
- Nếu bản dịch đã lưu trên máy chủ về trước, ứng dụng hủy yêu cầu AI khi không còn ai chờ kết quả.

### Giọng đọc và bản portable

- Chờ giọng Turbo khởi động để hạn chế mất câu đầu. Sửa lỗi mất phần cuối câu khi nhận âm thanh theo luồng.
- Giới hạn mỗi lần chờ khối âm thanh ở dịch vụ đọc cục bộ trong 30 giây. Bỏ qua yêu cầu đã hết hạn để xử lý câu tiếp theo.
- Tự sửa đường dẫn Python khi chuyển thư mục portable sang ổ khác. Nếu cổng dịch vụ đang bận, ứng dụng chờ và giữ nguyên tiến trình đang dùng cổng.
- Sửa lỗi giọng Turbo bổ sung đã xóa xuất hiện lại và tách trạng thái kết nối TV Samsung theo từng phiên.

### Giao diện và nhật ký

- Sắp xếp lại các nút Nhật ký để vừa cửa sổ hẹp, làm rõ mục đang được chọn bằng bàn phím và bổ sung nhãn cho trình đọc màn hình.
- Cải thiện việc che thông tin riêng khi xuất báo cáo chẩn đoán. **Hãy kiểm tra nội dung trước khi chia sẻ** vì bộ lọc có thể bỏ sót dữ liệu.
