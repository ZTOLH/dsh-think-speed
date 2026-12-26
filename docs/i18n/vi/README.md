[简体中文](../../../README.md) · [English](../en/README.md) · [한국어](../ko/README.md) · [日本語](../ja/README.md) · [Русский](../ru/README.md) · [Español](../es/README.md) · [Français](../fr/README.md) · [Deutsch](../de/README.md) · [Português](../pt/README.md) · [Italiano](../it/README.md) · [全部 149 种语言 →](../LANGUAGES.md)

# dsh-think-speed — Điều khiển Reasoning & Tốc độ cho DSH

Điều khiển độ sâu tư duy và tốc độ kiểu ChatGPT nhúng trực tiếp vào bộ chọn mô hình DeepSeek Harness. Chuyển đổi từ Microqian2th/dsh-codex-effort-slider (MIT), giữ thanh trượt reasoning và cầu nối DOM, thêm các mức tốc độ thực sự thay đổi yêu cầu cùng thảo luận nhóm Ultra.

## Tính năng chính

- Thanh trượt reasoning phản ánh số reasoning.efforts và defaultEffort của menu chính thức; không chèn gì khi mô hình không có reasoning (fail-open)
- Bốn mức tốc độ thực: Standard, Fast (thấp hơn một effort + nhắc nhở công cụ), Super Fast (effort thấp nhất + công cụ giới hạn write/web_search/web_fetch), Ultra (thảo luận nhóm)
- Từ v1.10 Ultra bắt buộc thảo luận nhóm: Lead phân vai → thành viên trả lời song song → mô hình hiện tại tổng hợp; ý kiến thành viên nằm trong phần reasoning có thể thu gọn
- Effort cơ bản ngăn leo thang dần; kéo thanh trượt thủ công đặt lại tốc độ về Standard; thành viên lỗi được thay thế và theo dõi thời gian chờ, có dự phòng về luồng chính thức

## Bắt đầu nhanh

Cài `dsh-think-speed` từ bảng plugin DSH hoặc chạy `dsh plugin --profile desktop add dsh-think-speed`.
Mở menu mô hình hỗ trợ reasoning để thấy thanh trượt và hàng tốc độ; đặt số lượng/độ chính xác Ultra ở thanh bên More → Group Discussion.
Làn suy luận miễn phí cần Bun cục bộ trên Windows (`~/.bun/bin/bun.exe`), không cần khởi động lại DSH.

## Yêu cầu hệ thống

DeepSeek Harness máy tính để bàn và mô hình hỗ trợ reasoning efforts; Bun cục bộ tùy chọn cho làn thành viên miễn phí.

## Lưu ý

- Lựa chọn tốc độ không gửi OpenAI service_tier (bộ chuyển tiếp DSH không có trường này); Super Fast giới hạn công cụ, nên chuyển lại khi đọc tệp hoặc chạy lệnh shell.
- Chuyển đổi từ Microqian2th/dsh-codex-effort-slider (MIT).

## Giấy phép & Ghi công

[MIT](../../../LICENSE); nguồn Microqian2th/dsh-codex-effort-slider theo MIT.

---

Để xem chi tiết, ảnh chụp màn hình và ghi chú kỹ thuật, hãy xem [Tài liệu đầy đủ bằng tiếng Trung](../../../README.md)

