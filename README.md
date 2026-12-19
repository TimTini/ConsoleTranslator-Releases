# Console Translator — bản rebuild cá nhân

**Đây là bản không chính thức.** Kyozx là tác giả Console Translator. Tôi chỉnh sửa ứng dụng theo nhu cầu sử dụng của mình và chia sẻ bản portable tại đây.

[Tải bản portable mới nhất và xem ghi chú phát hành](https://github.com/TimTini/ConsoleTranslator-Releases/releases/latest)

## Những thay đổi tôi đã chia sẻ trong [v1.3.9-portable.4](https://github.com/TimTini/ConsoleTranslator-Releases/releases/tag/v1.3.9-portable.4)

Tôi giữ nền 1.3.9 và tích hợp một số tính năng từ bản PC 2.0.0.

- **Dịch bằng API riêng.** Có thể chọn DeepSeek, OpenAI, OpenRouter, LM Studio, Ollama hoặc cấu hình máy chủ tương thích OpenAI. Ứng dụng lưu khóa theo máy chủ trong Windows Credential Manager.
- **Nhận dạng chữ.** Có thể chọn Tự động, OneOCR, PaddleOCR hoặc Windows OCR. Mở lại ứng dụng để áp dụng. Nếu bộ đã chọn không khả dụng, ứng dụng sẽ thử bộ khác.
- **Đọc lời thoại.** Thêm Google Cloud Text-to-Speech và ElevenLabs, cho phép chọn giọng, nghe thử và dừng cả yêu cầu đang chờ.
- **Xử lý giới hạn dịch.** Khi gặp lỗi 429, ứng dụng ngừng thử các khóa khác của cùng nhà cung cấp cho câu hiện tại. Nếu có AI dự phòng, ứng dụng chờ tối đa 1,2 giây từ lúc nhận lỗi trước khi chuyển sang Bing.
- **Bộ lọc và cấu hình.** Giữ bộ lọc **Chỉ dịch thoại** khi chuyển sang Bing, lưu lựa chọn **Dịch menu** sau khi đóng ứng dụng và sửa lỗi khôi phục cấu hình.
- **Nhật ký.** Gộp lỗi lặp, giữ lỗi tối đa 7 ngày và cho phép xóa trong cài đặt.

## Những thay đổi riêng của tôi đến ngày 17/12/2026

**Các thay đổi dưới đây chưa có trong file ZIP v1.3.9-portable.4.**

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
