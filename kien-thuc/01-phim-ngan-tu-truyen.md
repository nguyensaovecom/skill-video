# Phim ngắn AI từ truyện: quy trình 7 bước có cổng kiểm bằng code

Cập nhật: 22/11/2026 · Hệ chuyên môn: Video AI
Dùng cho skill: phim-ngan-tu-truyen
Nguồn: repo eternityspring/shuohao-skills tại commit 8af10e0, giấy phép Apache 2.0

## Kết luận

shuohao-skills biến một cuốn truyện hoặc một câu chuyện tự viết thành bộ tư liệu sẵn để quay bằng AI: dàn ý chuyển thể, hồ sơ nhân vật, hồ sơ bối cảnh và đạo cụ, kịch bản, vị trí đứng mở cảnh, phân cảnh có prompt cho model video. Điểm đáng học nhất: **mọi luật chất lượng là code kiểm, không phải lời dặn model**. Model viết JSON, script kiểm cổng, script vẽ báo cáo HTML mở được không cần mạng.

Dùng cho: phim ngắn nhiều tập, video kể chuyện cho thương hiệu, series nhân vật cho kênh TikTok, nội dung đào tạo dạng tình huống.

## Bảy bước

```
Truyện gốc → Dàn ý → (Nhân vật ⇄ Bối cảnh ⇄ Kịch bản) → Vị trí mở cảnh → Phân cảnh → Gói sản xuất video
                         Nhân vật → Ảnh tham chiếu nhân vật ┘
```

| Bước | Ra gì | Cổng kiểm chính |
| --- | --- | --- |
| Dàn ý | Ghi chú chuyển thể giữ, cắt, gộp; bảng vai; bảng nhịp truyện ghim vào tập; tóm tắt từng tập có hook và điểm treo; danh sách tài sản do script tính | 14 cổng: vai chính tối đa 5, phụ có tên tối đa 10, vai chức năng tối đa 10; khoảng trống giữa các nhịp lớn không quá 3 tập; mỗi tập đủ tóm tắt, hook, điểm treo |
| Nhân vật | Hồ sơ, prompt thiết kế, prompt giọng, bảng tạo hình | Nhân vật lấy từ dàn ý, không tự thêm |
| Ảnh tham chiếu nhân vật | Một ảnh chính diện toàn thân làm mỏ neo, các góc khác chỉ tham chiếu ảnh mỏ neo đó | Mỗi ảnh có mã; tạo lại một ảnh thì tự đánh dấu các ảnh phụ thuộc đã cũ |
| Bối cảnh và đạo cụ | Mỏ neo nhất quán, biến thể ánh sáng và trạng thái, thước tỷ lệ, ảnh nền không người | 10 cổng |
| Kịch bản | Cảnh gồm nhịp hành động xen câu thoại; thời lượng mỗi tập tính theo tốc độ đọc | 10 cổng: thời lượng lệch không quá 15%; câu thoại ngắn đủ nói một hơi; người nói phải có trong cảnh; hook nằm trong 3 nhịp đầu; mỗi cảnh ít nhất một nhịp hành động; ánh sáng phải có trong hồ sơ bối cảnh |
| Vị trí mở cảnh | Mỗi nhân vật đứng hay ngồi ở đâu, quay mặt hướng nào, có sơ đồ nhìn từ trên kéo thả được | 8 cổng |
| Phân cảnh | Đoạn tối đa 15 giây mỗi lần tạo, cắt 2 tới 5 giây, khung hình chính, prompt cho model video | 18 cổng: phủ đủ mọi nhịp kịch bản đúng thứ tự; tối đa 3 nhân vật mỗi cắt; câu thoại xuất hiện nguyên văn trong prompt; prompt video không chứa tên nhân vật, nhân vật được chỉ bằng ảnh tham chiếu đính kèm |

## Các luật đáng mang vào mọi dự án video của Sao

1. **Model viết dữ liệu, code kiểm luật, code vẽ báo cáo.** Không để model tự viết số thống kê hay danh sách tài sản; script tính.
2. **Hook là nhịp đầu tiên, không phải một nhãn.** Hook phải là hình ảnh cụ thể nằm trong 3 nhịp đầu của tập.
3. **Thời lượng tính được trước khi quay:** thoại đổi theo tốc độ đọc, hành động theo số giây cố định mỗi nhịp, tổng tập phải nằm trong khoảng mục tiêu.
4. **Một ảnh mỏ neo cho mỗi nhân vật**, mọi góc khác suy ra từ ảnh đó để giữ khuôn mặt nhất quán.
5. **Khung hình là ghép từ tài sản có sẵn**, không bịa: mỗi khung ghi rõ phải dùng ảnh bối cảnh, nhân vật, đạo cụ nào.
6. **Cổng hỏng được ghi lại** vào tệp `.gates.jsonl`; lệnh `stats` cho biết model hay sai luật nào nhất để sửa prompt đúng chỗ.
7. **Báo cáo HTML xuất ngược ra JSON**: sửa trên báo cáo, nạp lại vào kiểm cổng.

## Điều chỉnh cho tiếng Việt

- Repo đếm thời lượng theo số chữ Hán, mỗi chữ là một âm tiết. Với tiếng Việt, **đếm theo âm tiết**, tức số từ cách nhau bởi dấu cách. Tốc độ đọc mặc định 4,5 âm tiết mỗi giây là điểm khởi đầu; đo lại bằng giọng lồng tiếng thật và chỉnh tham số `params`.
- Giới hạn độ dài câu thoại cũng đổi sang âm tiết, kiểm bằng cách đọc to: một câu phải nói được trong một hơi.
- Báo cáo mặc định giao diện tiếng Trung; chạy `render` với `--lang en`. Nội dung dữ liệu vẫn là tiếng Việt như khi viết.
- Prompt cho model video theo hướng dẫn chính thức của model: repo viết prompt tiếng Anh, mỗi cắt một dòng, câu thoại giữ nguyên ngôn ngữ gốc.

## Bản quyền và dữ liệu

- Chỉ chuyển thể truyện Sao hoặc khách có quyền chuyển thể, truyện đã hết bảo hộ, hoặc truyện tự viết.
- Nhân vật dựa trên người thật phải có sự đồng ý của người đó, theo luật ở `video-ai/03`.
- Bước ảnh tham chiếu gọi model tạo ảnh qua khóa API của Sao, ComfyUI tự host, hoặc lệnh tùy chỉnh. Khóa đặt trong tệp môi trường do Sao tự nhập, không dán vào chat.
- Khi đóng gói lại cho khách, giữ tệp `LICENSE` và `NOTICE` theo Apache 2.0.

## Dùng trong app của Sao

Phân hệ Studio video trong `10-phan-he-studio-video.md` nhận các tệp `outline.json`, `cast.json`, `art.json`, `script.json`, `staging.json`, `storyboard.json` làm đầu vào cho bước tạo ảnh và video. Bảy bước trên thành bảy màn có duyệt, mỗi màn hiện báo cáo và trạng thái cổng; chỉ khi cổng xanh mới sang bước sau.

## Cài trên Claude Code khi cần

Chép thư mục `skills/<tên-skill>` tại commit `8af10e0` vào `.claude/skills/` của dự án. Chỉ cần Node.js 18 trở lên, không có thư viện ngoài. Không chạy lệnh cài toàn máy.

## Kết quả kiểm

| Repo | Kết luận | Ghi chú |
| --- | --- | --- |
| eternityspring/shuohao-skills @ 8af10e0 | Xanh | Apache 2.0. 135 tệp, không hook, không script tự chạy. Hai phát hiện cao là `new Function` trong test tự kiểm. Mạng chỉ gọi tới API tạo ảnh do người dùng cấu hình. README có quảng cáo nhà tài trợ và sản phẩm trả phí của tác giả |
