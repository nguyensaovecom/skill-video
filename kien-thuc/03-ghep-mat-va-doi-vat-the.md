# Thay người, đổi vật thể trong video chạy trên máy: Openjutsu và luật đồng ý

Cập nhật: 22/11/2026 · Hệ chuyên môn: Video AI
Dùng cho skill: ghep-mat-video
Nguồn: repo d3voz/openjutsu tại commit 7fe118b, giấy phép MIT

## Kết luận

Openjutsu là giao diện web nhỏ chạy trên ComfyUI trong máy. Đưa vào một video và một ảnh nhân vật, người chính trong video được thay bằng nhân vật đó, giữ nguyên máy quay, cắt cảnh, chuyển động và âm thanh. Ngoài thay người còn đổi tóc, quần áo, sản phẩm, xóa vật, thay nền, thêm vật vào cảnh, chỉnh ánh sáng, sửa mặt nhỏ.

Công cụ mạnh và rủi ro cao. **Mọi lần dùng phải qua luật đồng ý bên dưới**. Ưu tiên các việc không đụng tới khuôn mặt người thật: đổi sản phẩm, đổi trang phục, thay nền, nhân vật hư cấu do AI tạo.

## Luật bắt buộc

**1. Có đồng ý bằng văn bản trước khi làm**, của:

- người trong ảnh nhân vật, nếu là người thật;
- người bị thay trong video gốc;
- nếu là người dưới 18 tuổi: không làm.

Biên bản đồng ý ghi: ai, dùng ảnh nào, cho video nào, đăng ở kênh nào, trong bao lâu, có được dùng cho quảng cáo không, cách rút lại đồng ý. Lưu biên bản cùng dự án.

**2. Không làm**, dù có yêu cầu:

- dùng mặt người nổi tiếng, chính khách, KOL, KOC khi họ không ký đồng ý;
- nội dung tình dục hoặc khỏa thân;
- giả lời chứng thực, giả người thật nói hay làm điều họ không làm;
- video để lừa đảo, bôi nhọ, hoặc khiến người xem tin là cảnh thật trong tin tức;
- đổi sản phẩm làm sai công dụng, kích thước, màu thật của sản phẩm trong quảng cáo.

**3. Ghi nhãn nội dung AI** khi đăng, theo chính sách của nền tảng như TikTok, Facebook, YouTube.

**4. Dữ liệu khuôn mặt chỉ xử lý trên máy.** Không tải ảnh mặt hay video có mặt người lên dịch vụ AI miễn phí có dùng dữ liệu để huấn luyện. Hết hạn đồng ý thì xóa ảnh gốc, ảnh trung gian, video trung gian trong thư mục đầu ra của ComfyUI.

**Cơ sở pháp lý tại Việt Nam:** Luật Bảo vệ dữ liệu cá nhân 2025, số 91/2025/QH15, cùng Nghị định 356/2025/NĐ-CP có hiệu lực từ 01/01/2026. Hình ảnh của cá nhân là dữ liệu cá nhân cơ bản. Dữ liệu sinh trắc học như nhận dạng khuôn mặt và giọng nói là dữ liệu nhạy cảm. Doanh nghiệp nhỏ được hoãn một số nghĩa vụ trong 5 năm đầu, nhưng không được hoãn nếu trực tiếp xử lý dữ liệu sinh trắc học. Đây là thông tin tham khảo, không phải tư vấn pháp lý. Hợp đồng dùng hình ảnh cho khách nên qua luật sư.

## Việc nên dùng

| Việc | Chế độ | Ghi chú |
| --- | --- | --- |
| Đổi sản phẩm trong video mẫu cho nhiều mã hàng | Object swap, Change | Ảnh sản phẩm thật của khách; kiểm màu và kích thước đúng |
| Thử trang phục, kiểu tóc cho người mẫu đã ký hợp đồng | Object swap, Change | Ghi rõ trong hợp đồng người mẫu |
| Thay nền, đổi bối cảnh | Object swap, Background | Không cần đồng ý thêm nếu không đổi người |
| Xóa logo lạ, vật thừa | Object swap, Remove | Không xóa watermark, dấu bản quyền của người khác |
| Nhân vật hư cấu do AI tạo thay người mẫu tham chiếu | Motion transfer | Người trong video gốc vẫn phải đồng ý, vì chuyển động và dáng của họ được dùng |
| KOC đã ký cho phép nhân bản hình ảnh, làm nhiều phiên bản video | Motion transfer | Phạm vi và thời hạn ghi trong hợp đồng |

## Phần cứng và thời gian

- Cần GPU NVIDIA. Tác giả thử trên RTX 4060 Ti 16 GB với 64 GB RAM.
- Một đoạn 6 giây ở 480p mất khoảng 6 tới 13 phút. 1080p chậm khoảng 2,5 lần so với 736p.
- Không chạy được trên Cloudflare hay máy chủ không có GPU. Trong app đóng gói, đây là một máy xử lý riêng nhận việc qua hàng đợi.

## Cài an toàn

1. **ComfyUI và Openjutsu chỉ nghe ở 127.0.0.1.** Ứng dụng tự dừng nếu mở ra mạng mà không đặt mật khẩu. Khi buộc phải mở trong mạng nội bộ, đặt `OPENJUTSU_PASSWORD` đủ dài và không mở cổng ra Internet.
2. **11 gói custom node của ComfyUI là rủi ro lớn nhất:** mỗi gói chạy Python với toàn quyền trên máy. Chạy `kiem-tra-repo` cho từng gói, ghim commit, không cài gói ngoài danh sách README.
3. **Tệp model:** ưu tiên `.safetensors`. Các tệp `.pt` và `.pth` như `face_yolov8m.pt`, `sam_vit_b_01ec64.pth` có thể chạy mã khi nạp; chỉ tải từ nguồn gốc ghi trong README và kiểm mã hash.
4. Script `patch_proxy.py` sửa gói `comfy-api-proxy` 0.1.6 đã cài; cài proxy trong môi trường Python riêng như tệp khởi động trên Windows làm.
5. Ứng dụng web chỉ gọi tới ComfyUI và proxy trên máy, không gửi dữ liệu ra ngoài. Mô hình mô tả ảnh Qwen3-VL hoặc Gemma chạy trong ComfyUI.

## Dùng trong app của Sao

- Phân hệ Studio video thêm bước "Đổi vật thể và thay người" sau bước tạo cảnh. Bước này bị khóa cho tới khi dự án có biên bản đồng ý hợp lệ cho từng người xuất hiện.
- Mỗi job ghi nhật ký: ai chạy, ảnh nào, biên bản đồng ý nào, đầu ra nào. Hub giám sát cảnh báo job thiếu biên bản.
- Chế độ không đụng người, gồm đổi sản phẩm, thay nền, xóa vật, mở mặc định. Chế độ thay người chỉ bật cho tài khoản được cấp quyền.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| d3voz/openjutsu @ 7fe118b | Vàng | MIT, 103 tệp. Phát hiện chỉ là địa chỉ 127.0.0.1 trong test và tệp khởi động. Ứng dụng tự chặn khi mở ra mạng mà không có mật khẩu. Vàng vì: phụ thuộc 11 gói custom node chưa kiểm, tệp model dạng có thể chạy mã, script sửa gói đã cài, và rủi ro lạm dụng cao nên bắt buộc luật đồng ý. Ứng dụng không có cơ chế đồng ý hay ghi nhãn AI; app của Sao phải tự thêm |
