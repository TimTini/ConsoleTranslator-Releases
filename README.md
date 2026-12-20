# Console Translator Portable 1.3.9-portable.6 (không chính thức) — các chỉnh sửa so với bản gốc

## Dịch phụ đề

- **Codex CLI.** Dịch bằng tài khoản Codex đã đăng nhập trên máy. Ứng dụng gửi câu cần dịch, ngữ cảnh và hướng dẫn dịch qua Codex CLI với mức suy luận `low`. Mỗi câu có tối đa 6 giây, kể cả thời gian xếp hàng.
- **Chỉ dịch thoại.** Một công tắc chung áp dụng bộ lọc cho tất cả vùng OCR đã chọn và chặn dịch menu, dịch toàn màn hình. Chữ giao diện nằm trong vùng phụ đề vẫn có thể lọt qua bộ lọc.
- **Đổi chế độ.** Ứng dụng nhớ lựa chọn **Chỉ dịch thoại** khi mở lại. Đổi chế độ sẽ bỏ kết quả dịch và câu đọc đang chờ của chế độ cũ. Tắt **Dịch menu** sẽ dừng cả lượt dịch menu đang chạy.
- **Hàng đợi theo hồ sơ game.** Áp dụng đúng giới hạn dương trong hồ sơ, kể cả khi thấp hơn mức tối thiểu của bản gốc (4 tác vụ dịch đồng thời và 8 câu chờ). Mặc định là 2 tác vụ và 4 câu chờ.
- **Câu bị bỏ qua.** Nếu hàng đợi đầy và một câu bị loại, ứng dụng cho phép dịch lại khi câu đó xuất hiện lần nữa.
- **Bản dịch có sẵn.** Nếu máy chủ trả về bản dịch đã lưu trước khi AI dịch xong, ứng dụng dùng ngay bản đó. Yêu cầu AI dùng chung chỉ bị hủy khi không còn lượt dịch nào cần kết quả.

## Khóa API và dịch dự phòng

- **Gemini.** Mỗi khóa có nút kiểm tra riêng theo mô hình đang chọn. Khi đổi mô hình, kết quả kiểm tra cũ không ghi đè kết quả mới. Giao diện không còn hiển thị bộ đếm lượt gửi và hạn mức ước tính.
- **Groq.** Hiển thị hạn mức còn lại và thời điểm đặt lại khi dịch vụ cung cấp các số liệu này.
- **Khi gặp lỗi 429.** Ứng dụng phân lượt giữa các khóa có tính đến những câu đang dịch đồng thời. Ứng dụng đọc thời gian chờ từ Gemini và Groq, rồi tăng dần khoảng chờ sau mỗi lần thử thất bại nếu dịch vụ không cho biết thời điểm thử lại.
- **Khi các khóa AI đều phải chờ.** Bộ lọc **Chỉ dịch thoại** vẫn hoạt động khi chuyển sang Bing. Khi có câu mới, ứng dụng thử lại một khóa đã đến hạn ở chế độ nền, kể cả khi khóa khác vẫn đang dịch.
- **Khi chọn Bing và gặp lỗi 403.** Ứng dụng tạm ngừng gửi yêu cầu đến Bing ít nhất 60 giây, hoặc lâu hơn nếu máy chủ yêu cầu. Nếu có nguồn AI khả dụng, **SmartAI có thể nhận ngay câu bị từ chối và các câu tiếp theo** trong thời gian này. Những câu đó có thể tiêu tốn hạn mức AI.
- **Thời gian chờ SmartAI khi dịch trực tiếp.** Mỗi lượt có tối đa 1,5 giây khi Bing khả dụng và 2,5 giây khi Bing đang tạm ngừng vì lỗi 403.

## Giọng đọc

- Mục **Tải thêm** nhận diện và cập nhật bộ VieNeu Turbo cũ. Có hai lựa chọn **Trúc Ly** và **Trúc Ly (bản gốc)**.
- Dịch vụ giọng đọc chạy trên cổng trống do Windows tự chọn trên máy. Nếu dịch vụ dừng hoặc mất kết nối với cổng đang dùng, ứng dụng có thể khởi động lại trên một cổng trống khác mà không dừng các ứng dụng khác.
- Chờ tối đa khoảng 45 giây để Turbo khởi động bình thường. Trong lúc phục hồi, một câu đang chờ có thể đợi tối đa 180 giây.
- Nếu luồng âm thanh bị ngắt, ứng dụng thử lấy lại phần còn thiếu từ mẫu âm thanh cuối cùng đã nhận đủ.
- Dừng tác vụ đọc nếu chờ quá 30 giây cho một khối âm thanh. Nếu chưa nhận được khối đầu tiên, dịch vụ trả lỗi thay vì báo thành công với âm thanh rỗng.
- Khi tắt đọc cho một vùng, ứng dụng dừng câu đang phát và bỏ các câu đang chờ của riêng vùng đó. Tắt đọc toàn cục áp dụng cho mọi vùng.
- Sửa lỗi giọng Turbo bổ sung xuất hiện lại sau khi đã xóa. Dịch vụ đọc kiểm tra cả dung lượng thực nhận khi tải dữ liệu lên và báo trạng thái chưa sẵn sàng khi bộ đọc chưa nạp xong.
- Khắc phục lỗi treo trang cài đặt giọng đọc khi giao diện cập nhật nhiều lần.

**Giới hạn của bản portable** — Chưa hỗ trợ hai bộ đọc Piper và Supertonic.

## Bản portable và dữ liệu

- Chạy `Run-ConsoleTranslator.cmd` để dùng thư mục `Data` riêng. Thông tin trong Windows Credential Manager vẫn gắn với tài khoản Windows.
- Thêm `Copy-OriginalConfig.cmd` để chép cài đặt, hồ sơ và danh mục game nếu có từ bản gốc. Công cụ kiểm tra dữ liệu và sao lưu các tệp đích trước khi ghi đè.
- Kiểm tra thay đổi từ phiên khác trước khi lưu cài đặt hoặc hồ sơ game. Giữ dữ liệu hiện có khi tệp JSON bị lỗi và thông báo nếu không đọc hoặc ghi được.
- Tự sửa đường dẫn Python khi di chuyển thư mục portable.
- Chuyển sang cập nhật thủ công. Nút cập nhật trong mục **Hỗ trợ** mở trang phát hành của bản portable.

## Giao diện và nhật ký

- Hiển thị lựa chọn chia sẻ dữ liệu dịch theo cài đặt đã lưu. Ghi rõ số tác vụ dịch và hàng đợi giọng đọc chỉ hiện ở chế độ đầy đủ.
- Tách **Kiểm tra giọng** thành nút riêng. Mở hoặc xóa nhật ký không còn tự tạo câu đọc thử.
- Sắp xếp các nút trong **Nhật ký** để vừa cửa sổ hẹp. Làm nổi bật mục đang được chọn bằng bàn phím, trả lại vị trí chọn khi đóng hộp thoại và bổ sung nhãn cho trình đọc màn hình.
- Che thêm thông tin xác thực khi xuất báo cáo chẩn đoán. **Hãy kiểm tra báo cáo trước khi chia sẻ** vì bộ lọc có thể bỏ sót dữ liệu riêng.

## TV và Xbox

- Giới hạn thời gian kiểm tra Node.js ở 5 giây khi chuẩn bị công cụ cài TV. Khóa lựa chọn TV trong lúc cài công cụ.
- Nút **Ngắt TV** giữ thông tin ghép nối và tạm dừng tự kết nối lại trong phiên cho đến khi người dùng chủ động kết nối. Tách trạng thái kết nối TV Samsung theo từng phiên.
- Màn hình xem trước trên TV bỏ qua mục phụ đề trống hoặc sai định dạng và vẫn hiển thị các mục hợp lệ.
- Ghép âm thanh và hình ảnh Xbox vào cùng một luồng phát kể cả khi hai tín hiệu đến riêng hoặc theo thứ tự khác nhau.
