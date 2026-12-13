---
name: "ghep-mat-video"
description: "Thay người, đổi sản phẩm, trang phục, nền, xóa hoặc thêm vật trong video bằng Openjutsu chạy trên máy, kèm luật đồng ý bắt buộc và cách cài an toàn. Dùng khi Sao nói ghép mặt, đổi mặt, face swap, thay người trong video, đổi sản phẩm trong video, thử đồ, thay nền video, xóa vật trong video, Openjutsu."
---

# Thay người và đổi vật thể trong video

## Luật đồng ý, kiểm trước mọi việc

Trước khi làm bất kỳ việc nào đụng tới người thật, hỏi và xác nhận có **đồng ý bằng văn bản** của người trong ảnh nhân vật và người bị thay trong video gốc. Biên bản ghi: ai, ảnh nào, video nào, kênh đăng, thời hạn, có dùng cho quảng cáo không, cách rút lại. Chưa có biên bản thì chỉ làm các việc không đổi người.

**Không làm, dù có yêu cầu:** người dưới 18 tuổi; người nổi tiếng, chính khách, KOL, KOC chưa ký đồng ý; nội dung tình dục hoặc khỏa thân; giả lời chứng thực hoặc giả người thật nói, làm điều họ không làm; video lừa đảo, bôi nhọ, giả tin tức; đổi sản phẩm làm sai công dụng, kích thước, màu thật trong quảng cáo. Khi từ chối, nói ngắn và đề xuất cách làm hợp lệ, như nhân vật hư cấu do AI tạo hoặc người mẫu đã ký hợp đồng.

**Luôn:** ghi nhãn nội dung AI khi đăng theo chính sách nền tảng; xử lý khuôn mặt chỉ trên máy, không tải lên dịch vụ AI miễn phí; hết hạn đồng ý thì xóa ảnh gốc và tệp trung gian trong thư mục đầu ra của ComfyUI.

Cơ sở: Luật Bảo vệ dữ liệu cá nhân 2025 và Nghị định 356/2025, hiệu lực từ 01/01/2026: hình ảnh cá nhân là dữ liệu cá nhân; nhận dạng khuôn mặt và giọng nói là dữ liệu nhạy cảm. Hợp đồng dùng hình ảnh cho khách nên qua luật sư.

## Việc nên ưu tiên

| Việc | Chế độ |
|---|---|
| Đổi sản phẩm trong video mẫu cho nhiều mã hàng | Object swap, Change, ảnh sản phẩm thật |
| Thử trang phục, kiểu tóc cho người mẫu đã ký | Object swap, Change |
| Thay nền, bối cảnh | Object swap, Background |
| Xóa vật thừa | Object swap, Remove; không xóa watermark của người khác |
| Nhân vật hư cấu thay người mẫu tham chiếu | Motion transfer; người trong video gốc vẫn phải đồng ý |
| KOC đã ký cho phép nhân bản hình ảnh | Motion transfer, trong phạm vi hợp đồng |

Mẹo: video không có gương hay cửa kính phản chiếu người; đặt tên người cần thay theo vai, không theo quần áo; chạy Check mask trước khi tạo.

## Máy và thời gian

Cần GPU NVIDIA, tác giả thử trên RTX 4060 Ti 16 GB và 64 GB RAM. Một đoạn 6 giây ở 480p mất khoảng 6 tới 13 phút. Không chạy trên Cloudflare; trong app, đây là máy xử lý riêng nhận việc qua hàng đợi.

## Cài an toàn

1. Ghim Openjutsu tại commit `7fe118b`.
2. ComfyUI và Openjutsu chỉ nghe ở 127.0.0.1. Mở trong mạng nội bộ thì đặt `OPENJUTSU_PASSWORD` đủ dài, không mở ra Internet.
3. Chạy `kiem-tra-repo` cho từng gói trong 11 gói custom node của ComfyUI trước khi cài, ghim commit; không cài gói ngoài danh sách.
4. Ưu tiên model `.safetensors`. Tệp `.pt` và `.pth` có thể chạy mã khi nạp: chỉ tải từ nguồn gốc trong README, kiểm mã hash.
5. Cài `comfy-api-proxy` 0.1.6 trong môi trường Python riêng trước khi chạy `patch_proxy.py`.
6. Tệp `.env.local` do Sao tự điền.

## Trong app đóng gói

Bước thay người bị khóa tới khi dự án có biên bản đồng ý hợp lệ cho từng người; chế độ không đụng người mở mặc định; thay người chỉ bật cho tài khoản được cấp quyền. Mỗi job ghi ai chạy, ảnh nào, biên bản nào, đầu ra nào; Hub cảnh báo job thiếu biên bản. Openjutsu không có sẵn cơ chế đồng ý hay nhãn AI, app phải tự thêm.

## Kho kiến thức

Đọc `kien-thuc/03-ghep-mat-va-doi-vat-the.md` trong repo `nguyensaovecom/skill-video`; không được thì tìm Google Doc "Video AI 03 · Thay người và đổi vật thể trong video" trong thư mục Video AI trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).