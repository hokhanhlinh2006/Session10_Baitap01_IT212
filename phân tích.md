# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa

## Phương án được chọn

**Phương án B**

## Lý do chọn

* Antigravity index toàn bộ dự án nên hiểu được **toàn bộ ngữ cảnh (global context)**.
* Có thể tự động phân tích luồng từ **Controller → Service → Repository → Security Filter**.
* Tự tổng hợp thành tài liệu **SRS** với đầy đủ **Pre-conditions, Main Flow, Exceptions**.
* Giảm thất thoát ngữ cảnh, tiết kiệm thời gian và cho kết quả nhất quán.

## Lý do không chọn Phương án A

* Copilot chủ yếu phân tích **từng file hoặc từng đoạn code**.
* Người dùng phải tự ghép thông tin giữa nhiều file.
* Dễ bỏ sót luồng nghiệp vụ và mất ngữ cảnh tổng thể.

## Lý do không chọn Phương án C

* Phải sao chép thủ công nhiều file, tốn thời gian.
* Dễ thiếu file hoặc thiếu mối liên hệ giữa các thành phần.
* ChatGPT/Gemini không có toàn bộ cấu trúc dự án nên dễ xảy ra **context loss**, làm tài liệu SRS thiếu chính xác.
