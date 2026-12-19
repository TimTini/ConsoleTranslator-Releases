# Console Translator — các chỉnh sửa cá nhân so với bản gốc PC 2.0.0

Đây là bản tùy chỉnh không chính thức.

## Dịch phụ đề

- Thêm **Codex CLI** vào danh sách máy dịch. Cần cài và đăng nhập Codex CLI. Mỗi câu có tối đa 6 giây để dịch, tính cả thời gian chờ trong hàng đợi.
- Thêm tùy chọn **Chỉ dịch thoại** dùng chung cho các vùng OCR đã chọn. Chế độ này chặn dịch menu và toàn màn hình. Chữ giao diện nằm trong vùng phụ đề vẫn có thể lọt vào bản dịch.
- Lưu lựa chọn **Chỉ dịch thoại** khi đóng ứng dụng. Khi đổi chế độ, ứng dụng bỏ kết quả dịch và câu đọc còn chờ của chế độ cũ. Tắt **Dịch menu** cũng dừng lượt dịch menu đang chạy.
- Áp dụng giới hạn trong từng hồ sơ game. Bản gốc đặt mức tối thiểu 4 tác vụ dịch đồng thời và 8 câu chờ. Bản tùy chỉnh nhận cả các giá trị dương thấp hơn, mặc định là 2 tác vụ và 4 câu chờ.
- Cho phép dịch lại câu từng bị loại vì hàng đợi đầy nếu câu đó xuất hiện lần nữa.
- Khi bản dịch lưu trên máy chủ về trước, ứng dụng ngừng chờ AI. Yêu cầu dùng chung chỉ bị hủy khi không còn lượt dịch nào cần kết quả.

## Khóa API và chuyển máy dịch

- **Gemini** có nút kiểm tra riêng cho từng khóa theo mô hình đang chọn. Kết quả kiểm tra của mô hình cũ không hiện trên mô hình mới. Bỏ số lượt gửi và hạn mức ước tính khỏi giao diện.
- **Groq** hiển thị hạn mức còn lại và thời điểm đặt lại khi dịch vụ cung cấp thông tin này.
- Điều chỉnh cách phân lượt giữa các khóa khi nhiều câu đến cùng lúc. Khi gặp lỗi 429, ứng dụng dùng thời gian chờ do Gemini hoặc Groq trả về. Nếu thiếu thông tin, thời gian chờ tăng dần sau mỗi lần thử thất bại.
- Khi các khóa phù hợp đều đang chờ, Bing tiếp tục dịch với bộ lọc **Chỉ dịch thoại**. Khi có câu mới, ứng dụng thử lại khóa đã đến hạn ở chế độ nền.
- Nếu Bing trả lỗi 403, ứng dụng có thể chuyển ngay câu đang dịch sang **SmartAI** khi có nguồn AI khả dụng.

## Giọng đọc

- Nâng VieNeu Turbo từ **3.7.1 lên 3.8.6**. Mục **Tải thêm** nhận diện bộ Turbo cũ để cập nhật. Có hai lựa chọn **Trúc Ly** và **Trúc Ly (bản gốc)**.
- Chờ Turbo khởi động để hạn chế mất câu đầu. Sửa lỗi mất phần cuối câu khi nhận âm thanh theo luồng và lỗi giọng bổ sung xuất hiện lại sau khi xóa.
- Giới hạn mỗi lần chờ một khối âm thanh ở dịch vụ đọc cục bộ trong 30 giây. Bỏ qua yêu cầu đã hết hạn để xử lý câu tiếp theo.
- Khi tắt đọc cho một vùng, ứng dụng dừng câu đang phát của vùng đó và bỏ các câu đang chờ trong vùng. Tắt đọc toàn cục áp dụng cho mọi vùng.

## Bản portable và dữ liệu

- Chạy bằng `Run-ConsoleTranslator.cmd` để dùng thư mục `Data` riêng. Thông tin trong Windows Credential Manager vẫn gắn với tài khoản Windows.
- Thêm `Copy-OriginalConfig.cmd` để chép cài đặt, hồ sơ và danh mục game nếu có từ bản gốc. Công cụ kiểm tra dữ liệu và sao lưu các tệp đích trước khi ghi đè.
- Kiểm tra thay đổi từ phiên khác trước khi lưu cài đặt hoặc hồ sơ game. Giữ dữ liệu hiện có khi tệp JSON bị lỗi và thông báo nếu không đọc hoặc ghi được.
- Tự sửa đường dẫn Python khi di chuyển thư mục portable. Nếu cổng dịch vụ đang bận, ứng dụng chờ và giữ nguyên tiến trình đang dùng cổng.
- Chuyển sang cập nhật thủ công. Nút cập nhật trong mục **Hỗ trợ** mở trang phát hành của bản portable.

## Giao diện và nhật ký

- Hiển thị lựa chọn chia sẻ dữ liệu dịch theo cài đặt đã lưu. Ghi rõ số tác vụ dịch và hàng đợi giọng đọc chỉ hiện ở chế độ đầy đủ.
- Sắp xếp lại các nút trong **Nhật ký** để vừa cửa sổ hẹp. Làm nổi bật mục đang được chọn bằng bàn phím, trả lại vị trí chọn khi đóng hộp thoại và bổ sung nhãn cho trình đọc màn hình.
- Che thêm thông tin xác thực khi xuất báo cáo chẩn đoán. **Hãy kiểm tra báo cáo trước khi chia sẻ** vì bộ lọc có thể bỏ sót dữ liệu riêng.

## TV và Xbox

- Giới hạn thời gian kiểm tra Node.js khi chuẩn bị công cụ cài TV. Khóa lựa chọn TV trong lúc cài công cụ.
- Nút **Ngắt TV** giữ thông tin ghép nối và tạm dừng tự kết nối lại trong phiên cho đến khi người dùng chủ động kết nối. Tách trạng thái kết nối TV Samsung theo từng phiên.
- Ghép âm thanh và hình ảnh Xbox vào cùng một luồng phát kể cả khi hai tín hiệu đến riêng hoặc theo thứ tự khác nhau.
