---
name: "phim-ngan-tu-truyen"
description: "Chuyển truyện hoặc câu chuyện tự viết thành phim ngắn AI nhiều tập qua 7 bước có cổng kiểm bằng code: dàn ý, nhân vật, ảnh tham chiếu, bối cảnh, kịch bản, vị trí mở cảnh, phân cảnh. Dùng khi Sao nói phim ngắn AI, short drama, chuyển thể truyện, kịch bản video, phân cảnh, storyboard, hồ sơ nhân vật, series nhân vật, shuohao-skills."
---

# Phim ngắn AI từ truyện

Phương pháp từ shuohao-skills. Luật lõi: **model viết dữ liệu JSON, code kiểm luật, code vẽ báo cáo**. Không để model tự viết số thống kê hay danh sách tài sản.

## Trước khi làm

- Hỏi quyền: truyện của Sao, của khách có quyền chuyển thể, hết bảo hộ, hoặc tự viết. Không chuyển thể truyện không có quyền.
- Nhân vật dựa trên người thật cần đồng ý của họ, theo skill `ghep-mat-video`.
- Chốt: số tập, thời lượng mục tiêu mỗi tập, tỷ lệ khung, model video sẽ dùng.

## Bảy bước và cổng

1. **Dàn ý:** ghi chú giữ, cắt, gộp; bảng vai chia tầng, vai chính tối đa 5, phụ có tên tối đa 10, vai chức năng tối đa 10; nhịp truyện ghim vào tập, khoảng trống không quá 3 tập; mỗi tập có tóm tắt, hook, điểm treo; danh sách tài sản do script tính.
2. **Nhân vật:** hồ sơ, prompt thiết kế, prompt giọng, lấy từ dàn ý, không tự thêm.
3. **Ảnh tham chiếu:** một ảnh chính diện toàn thân làm mỏ neo, mọi góc khác chỉ tham chiếu ảnh mỏ neo; tạo lại một ảnh thì đánh dấu ảnh phụ thuộc đã cũ.
4. **Bối cảnh và đạo cụ:** mỏ neo nhất quán, biến thể ánh sáng và trạng thái, thước tỷ lệ, ảnh nền không người.
5. **Kịch bản:** nhịp hành động xen câu thoại; thời lượng tập lệch không quá 15%; câu thoại nói được trong một hơi; người nói có trong cảnh hoặc là lời dẫn; hook là hình ảnh cụ thể trong 3 nhịp đầu; mỗi cảnh ít nhất một nhịp hành động; ánh sáng phải có trong hồ sơ bối cảnh.
6. **Vị trí mở cảnh:** mỗi nhân vật đứng ngồi ở đâu, quay hướng nào; chép câu mô tả vị trí vào đoạn đầu của cảnh trong phân cảnh.
7. **Phân cảnh:** đoạn tối đa 15 giây mỗi lần tạo, cắt 2 tới 5 giây; phủ đủ mọi nhịp đúng thứ tự; tối đa 3 nhân vật mỗi cắt; thoại nguyên văn trong prompt; prompt video không chứa tên nhân vật, nhân vật chỉ bằng ảnh tham chiếu; mỗi khung ghi rõ dùng ảnh bối cảnh, nhân vật, đạo cụ nào; từ ngữ chuyển động máy theo hướng dẫn chính thức của model.

Mỗi bước ra một tệp JSON và một báo cáo HTML mở không cần mạng, có nút xuất ngược JSON. Cổng chưa xanh thì không sang bước sau. Ghi cổng hỏng vào `.gates.jsonl` để biết model hay sai luật nào.

## Tiếng Việt

- Đếm thời lượng theo âm tiết, tức số từ cách nhau bởi dấu cách. Bắt đầu với 4,5 âm tiết mỗi giây, đo lại bằng giọng lồng tiếng thật rồi chỉnh tham số.
- Báo cáo của công cụ gốc dùng `--lang en`.
- Khóa API tạo ảnh do Sao tự nhập vào tệp môi trường, không dán vào chat.

## Nối với hệ khác

- Đầu ra đưa vào `phan-he-studio-video` cho bước tạo ảnh, video, lồng tiếng, ghép.
- Giọng nhân vật tự host theo `tu-host-phan-he`, nhân bản giọng cần đồng ý.
- Khi cài công cụ gốc: chép thư mục skill tại commit `8af10e0` vào `.claude/skills/` của dự án, chỉ cần Node.js 18; giữ `LICENSE` và `NOTICE` khi đóng gói lại.

## Kho kiến thức

Đọc `kien-thuc/01-phim-ngan-tu-truyen.md` trong repo `nguyensaovecom/skill-video`; không được thì tìm Google Doc "Video AI 01 · Phim ngắn AI từ truyện" trong thư mục Video AI trên Drive. Cập nhật kiến thức: theo `sao-home/docs/cap-nhat-skill.md` (sửa trong repo GitHub, không cập nhật thẻ skill trên claude.ai hay Google Doc).