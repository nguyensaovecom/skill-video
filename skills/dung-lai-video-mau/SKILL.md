---
name: "dung-lai-video-mau"
description: "Đảo ngược một video tham chiếu thành video của mình bằng OpenMotion: tách shot và nhịp, viết Motion.md, dựng lại bằng HTML với thương hiệu và lời mới, render MP4, đóng gói thành công thức dùng lại. Dùng khi Sao nói làm lại video này, video mẫu, remake, reverse engineer video, Motion.md, OpenMotion, công thức video, video TikTok Shop theo mẫu."
---

# Dựng lại video mẫu

## Luật trước hết

- **Lấy cấu trúc, không lấy nội dung.** Học nhịp, thứ tự hé lộ, kiểu chuyển cảnh. Không đưa cảnh quay, nhạc, hình người, logo, lời của người khác vào video đăng.
- Không mạo danh người làm video gốc.
- Giá, công dụng, cam kết lấy từ khách; thiếu thì để chỗ trống đánh dấu.

## Quy trình

1. Lấy tham chiếu: bản trên máy, link gốc, mã kiểm tệp, tác giả.
2. Đọc tham chiếu: shot, mốc thời gian, cỡ cảnh, chuyển động máy, chuyển cảnh, nhịp chữ, điểm âm thanh nhấn ý.
3. Viết Motion.md: nguồn và quyền; bộ thương hiệu; ngữ pháp kể chuyện gồm khán giả, hook, thứ tự hé lộ, bằng chứng, kết; phân cấp hình ảnh; thời gian và chuyển động theo mốc; chất liệu và âm thanh, ghi cái gì phải cung cấp và cái gì được tạo; bất biến; phần thay được kèm sức chứa thật; cách kiểm. Phân biệt điều quan sát, điều suy luận, điều cố ý làm khác. Nhận diện thị giác trỏ sang một `DESIGN.md` theo `he-thiet-ke-giao-dien`.
4. Dựng lại bằng code mọi thứ code làm được: chữ, giao diện, biểu đồ, logo, phụ đề, chuyển động. Người thật, ảnh sản phẩm, cảnh quay thật dùng tư liệu của mình hoặc tạo bằng model.
5. So cặp bản gốc và bản mới ở cùng mốc thời gian, ghi chỗ lệch.
6. Chỉnh trên timeline của Studio, render MP4.
7. Đóng gói công thức: Motion.md, mã dự án, bộ tham số thay thế, bản xem trước, bằng chứng render. Lưu theo khách và ngành, gắn chỉ số thật sau khi đăng.

Lời dài hơn sức chứa thì tách hoặc thiết kế lại cảnh, không thu nhỏ chữ.

## Cài và chạy OpenMotion an toàn

- Chạy từ mã nguồn đã kiểm tại commit `aefe22e`: `npm ci`, `npm run build:studio`, `npm start`.
- **Tắt telemetry trước lần chạy đầu:** `OPENMOTION_TELEMETRY=0` và `DO_NOT_TRACK=1`, rồi tắt trong mục Privacy của Studio.
- Không dùng trình cài tự động vì nó ghi vào cấu hình chung của Claude Code. Nối MCP bằng `.mcp.json` trong dự án, trỏ tới `npm run mcp` của bản đã kiểm.
- Không dùng bản ChatGPT Marketplace hay bản npm phát hành sẵn.
- Khóa API model ảnh, video, nhạc, giọng do Sao tự nhập trong mục cài đặt nhà cung cấp.
- Bản mới hơn commit đã kiểm phải qua `kiem-tra-repo` trước khi nâng.

## Nối với hệ khác

- Bộ máy video ngắn NEC và app AI Affiliate Video dùng Motion.md làm công thức video theo ngành hàng.
- `phan-he-studio-video` thêm loại dự án "Dựng lại từ mẫu"; video viết bằng HTML nên đổi chữ và số liệu hàng loạt cho nhiều sản phẩm.
- Cần thay người hoặc đổi sản phẩm trong cảnh quay thật thì chuyển sang `ghep-mat-video`.

## Kho kiến thức

Đọc `kien-thuc/02-dung-lai-video-mau.md` trong repo `nguyensaovecom/skill-video`; không được thì tìm Google Doc "Video AI 02 · Dựng lại video mẫu" trong thư mục Video AI trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).