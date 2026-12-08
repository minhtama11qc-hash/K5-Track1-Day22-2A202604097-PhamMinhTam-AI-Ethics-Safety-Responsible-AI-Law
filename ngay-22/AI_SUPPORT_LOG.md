# Nhật ký hỗ trợ AI

Ghi rõ việc AI làm, bạn làm và bạn đã kiểm lại thế nào. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-submission.md#ai-log).

| Việc | AI làm gì? | Bạn làm gì? | Đã kiểm lại và sửa thế nào? |
|---|---|---|---|
| Hiểu đề bài | Claude (Claude Code) đọc README, RUBRIC và docs của repo, tóm tắt việc cần làm, giải thích 8 kiểu lỗi và 4 lớp của system map | Đọc lại hướng dẫn trong `docs/`, chọn ngành Y tế | Đối chiếu phần tóm tắt với RUBRIC.md, khớp |
| Snapshot (mục 2) | Đưa câu hỏi gợi ý và lựa chọn cho từng dòng, viết chi tiết từ ý gạch đầu dòng của tôi. Gợi ý thêm căn cứ QĐ 33/2026 và NĐ 356/2025 | Tự trả lời 4 dòng, chọn nhóm bị hại và loại dữ liệu, đổi mức high stakes từ Trung bình sang Cao sau khi xét trường hợp chatbot trả lời thẳng người dùng | Đọc lại toàn bộ bảng; đối chiếu căn cứ pháp lý với slide trang 34 và 36 |
| Tìm case | Gợi ý 5 case y tế kèm tên nghiên cứu, ghi rõ là viết từ trí nhớ và chưa kiểm | Chọn 2 case: Epic Sepsis Model và thuật toán quản lý sức khỏe (Science 2019) | Không dùng 3 case còn lại. Tên "Optum" Claude gợi ý không có trong Abstract của bài Science, nên tôi không ghi tên công ty mà ghi "bài không nêu tên nhà cung cấp" |
| Đọc nguồn case 1 | Mở bài JAMA Internal Medicine, trích nguyên văn các câu có con số (AUC 0,63; bỏ sót 1.709 ca, 67%; cảnh báo 6.971/38.455 lượt, 18%), bối cảnh và thời gian nghiên cứu | Tự mở link bài JAMA | Đối chiếu từng con số ở mục 5 với Abstract, khớp |
| Đọc nguồn case 2 | Không mở được trang Science (bị chặn). Mở trang PubMed, trích nguyên văn Abstract (17,7% lên 46,5%; "affecting millions of patients") | Mở trang PubMed của bài | Đối chiếu con số 17,7% và 46,5% với Abstract trên PubMed |
| Viết Brief Case và Harm Map case 1, case 2 | Viết 7 mục Brief Case và 11 trường Harm Map từ nguồn đã đọc và các lựa chọn của tôi; đề xuất failure mode, layer, cách ghi Severity | Chọn ý cho phần "Nhận định của tôi", duyệt failure mode, layer, Severity | Đọc lại từng trường; kiểm các trường Severity–Frequency đều có số liệu từ nguồn hoặc ghi "Chưa đủ dữ liệu để đánh giá"; layer không có trong nguồn đều ghi là giả thuyết |
| Mục 6 bảng của bàn | Viết sẵn dòng ngành Y tế ở phần A, gợi ý ý chia sẻ; soát bảng sau khi bàn điền và góp ý thêm case dẫn chứng | Cùng bạn Chu Văn Nhật thảo luận, điền phần A và chốt phần B | Đối chiếu bảng với tiêu chí mục 6 trong RUBRIC.md |
| Kiểm hình thức và commit | Chạy `scripts/kiem_nop_bai.py`, commit và push theo yêu cầu của tôi | Quyết định thời điểm commit, push | Đọc kết quả script, sửa đến khi hết lỗi `✗` |
