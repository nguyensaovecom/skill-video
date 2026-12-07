# Dựng lại video mẫu thành video của mình: OpenMotion và Motion.md

Cập nhật: 22/11/2026 · Hệ chuyên môn: Video AI
Dùng cho skill: dung-lai-video-mau
Nguồn: repo nexu-io/openmotion tại commit aefe22e, giấy phép Apache 2.0

## Kết luận

OpenMotion là studio video chạy trên máy, video được viết bằng HTML, CSS và JavaScript rồi render ra MP4. Agent đọc một video tham chiếu, tách từng shot, nhịp và chuyển cảnh, dựng lại bằng code với thương hiệu và lời của mình, tạo phần còn thiếu bằng model ảnh, video, nhạc, giọng qua khóa API của mình.

Thứ đáng lấy nhất là **Motion.md**: một tài liệu Markdown ghi lại vì sao một video hiệu quả, theo từng shot, để lần sau dựng video mới cùng cấu trúc với nội dung khác.

Dùng cho: video giới thiệu sản phẩm, video TikTok Shop và affiliate, video thương hiệu, video người dẫn có chữ chạy và hình chèn, chuyển một mẫu video đang chạy tốt thành mẫu dùng lại cho nhiều khách.

## Quy trình đảo ngược một video

1. **Lấy tham chiếu:** bản tải về trên máy, link gốc, mã kiểm tệp. Ghi tác giả và nguồn.
2. **Đọc tham chiếu:** tách shot, mốc thời gian, cỡ cảnh, chuyển động máy, chuyển cảnh, nhịp chữ, chỗ âm thanh nhấn ý.
3. **Viết Motion.md** theo bảng dưới, phân biệt điều quan sát được, điều suy luận, và điều cố ý làm khác.
4. **Dựng lại bằng code** mọi thứ code làm được: chữ, giao diện, biểu đồ, logo, phụ đề, hình khối, chuyển động lớp và máy. Phần code không dựng được như người thật, ảnh sản phẩm, cảnh quay thật thì dùng tư liệu của mình hoặc tạo bằng model.
5. **So cặp:** render bản gốc và bản mới ở cùng mốc thời gian, so từng điểm then chốt, ghi chỗ còn lệch.
6. **Sửa trong Studio:** chỉnh thời gian trên timeline, render MP4 từ cùng một dự án.
7. **Đóng gói mẫu:** tách phần giữ nguyên và phần thay được để lần sau chỉ thay nội dung.

## Motion.md ghi gì

| Mục | Ghi | Làm sao cho dùng được |
| --- | --- | --- |
| Danh tính và nguồn | Tên, phiên bản, tác giả và link tham chiếu, quyền sử dụng | Ghi đúng nguồn gốc |
| Bộ thương hiệu | Tên, sự thật về sản phẩm, logo, màu, chữ, giọng, tư liệu đã duyệt | Đổi thương hiệu không bịa thông tin |
| Ngữ pháp kể chuyện | Khán giả, hook, thứ tự hé lộ, bằng chứng, nhịp kết | Mỗi cảnh mang ý nào |
| Phân cấp hình ảnh | Khung hình, cỡ chữ, chiều sâu, tương phản, khoảng trống | Điểm nhìn chính của mỗi lần dừng |
| Thời gian và chuyển động | Ranh giới shot, thời gian dừng, easing, đường máy, mặt nạ, chuyển cảnh | Ghi quan hệ và mốc, không ghi "làm cho điện ảnh" |
| Chất liệu và âm thanh | Cảnh quay, ảnh chụp màn hình, font, vai trò giọng và nhạc, điểm khớp | Ghi cái gì phải cung cấp, cái gì được tạo; không bịa tư liệu thiếu |
| Bất biến | Quyết định sáng tạo phải giữ khi đổi nội dung | Ví dụ: giữ đường máy, giữ lần dừng đọc cuối |
| Phần thay được | Chữ, chủ thể, số liệu, thương hiệu, tỷ lệ khung, sức chứa thật | Ví dụ: tiêu đề tối đa 18 ký tự; lời dài hơn thì tách cảnh, không thu nhỏ chữ |
| Kiểm | Mốc so sánh, kiểm kỹ thuật và hình ảnh | Ghi khoảng lệch quan sát được |

Motion.md có thể trỏ tới một `DESIGN.md` riêng cho nhận diện thị giác, dùng chung với web, theo `thiet-ke-giao-dien/01`.

## Luật cho Sao

- **Lấy cấu trúc, không lấy nội dung.** Được học nhịp, thứ tự hé lộ, kiểu chuyển cảnh của video tham chiếu. Không lấy lại cảnh quay, nhạc, hình người, logo, lời của người khác vào video đăng.
- **Không mạo danh người làm video gốc**, không làm người dẫn trông như người thật khác khi họ không đồng ý.
- **Thông tin sản phẩm, giá, cam kết trong video lấy từ khách**, thiếu thì để chỗ trống đánh dấu.
- **Mỗi mẫu thắng thành một gói dùng lại:** Motion.md, mã dự án, bộ tham số thay thế, bản xem trước, bằng chứng đã render. Lưu theo khách và ngành.

## Dùng trong app và bộ máy video

- Bộ máy video ngắn NEC và app AI Affiliate Video dùng Motion.md làm "công thức video": mỗi công thức gắn ngành hàng, mục tiêu, chỉ số thật sau khi đăng.
- Phân hệ Studio video trong `build-app/10` thêm loại dự án "Dựng lại từ mẫu": đầu vào là video tham chiếu và bộ thương hiệu, đầu ra là dự án sửa được và MP4.
- Video viết bằng HTML nên render được trên máy chủ, đổi chữ và số liệu hàng loạt cho nhiều sản phẩm.

## Cài an toàn

- Chạy từ mã nguồn đã kiểm tại commit `aefe22e` theo README: `npm ci`, `npm run build:studio`, `npm start`. Cần Node.js bản README yêu cầu.
- **Tắt telemetry trước lần chạy đầu:** đặt `OPENMOTION_TELEMETRY=0` và `DO_NOT_TRACK=1` trong môi trường, rồi tắt thêm trong mục Privacy của Studio. Mặc định ứng dụng gửi dữ liệu sử dụng và vùng địa lý thô về PostHog.
- **Không dùng trình cài tự động**, vì nó ghi MCP server vào tệp cấu hình chung của Claude Code. Nối MCP bằng tệp `.mcp.json` trong thư mục dự án, trỏ tới lệnh `npm run mcp` của bản mã đã kiểm.
- Không dùng bản cài qua ChatGPT Marketplace hay bản npm phát hành sẵn, vì chúng tải danh mục trực tuyến và có thể chậm hơn bản đã kiểm.
- Khóa API cho model ảnh, video, nhạc, giọng do Sao tự nhập trong mục cài đặt nhà cung cấp; ứng dụng lưu trong tệp trên máy, không dùng keychain hệ điều hành.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| nexu-io/openmotion @ aefe22e | Vàng | Apache 2.0, khoảng 13.800 tệp. Hai phát hiện nghiêm trọng đã đọc: lệnh PowerShell mã hóa để mở cửa sổ terminal cho agent trên Windows, và một lệnh cài trong trang HTML mẫu. Vàng vì: telemetry bật mặc định, tắt được; trình cài ghi vào cấu hình chung của Claude Code; có tài khoản và danh mục trực tuyến tùy chọn; quảng cáo gói model trả phí của tác giả. Chưa đọc hết mã nguồn |
