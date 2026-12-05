# Checklist kiểm định 15 truy vấn MDX

[Bảng đối chiếu và đánh giá](danh_gia_15_truy_van.md) có phân loại từng câu theo mức sửa đổi, độ khó, dạng OLAP, hàm và kết quả đối chiếu.

- **Đúng nguồn và cấp dữ liệu.** Dùng lượt ra sân cho bàn, kiến tạo và thẻ của cầu thủ. Dùng `DIM Game` cho tỷ số và chỉ số cấp trận. Q10 dùng lượt ra sân để gắn quý và đối thủ với mỗi mã trận của Real Madrid.
- **Đúng định danh.** Kiểm tra cầu thủ và CLB bằng mã nghiệp vụ. Dùng tên làm nhãn hiển thị và đối chiếu kết quả qua mã.
- **Đúng mẫu số.** Q04 chia phút trung bình theo tổng lượt ra sân và tính tỷ lệ lợi thế sân nhà trên tổng bàn sân khách; `STDEV` chỉ tính cho loại giải có từ 2 giải con trở lên, Q07 dùng tổng bàn có quốc tịch hợp lệ, Q09 dùng số trận phân biệt trong từng nhóm, còn Q12 đếm số trận sân nhà phân biệt trong từng nhóm và tính trung bình trượt 3 tháng bằng `AVG(LASTPERIODS(3, ...))` (tự loại tháng không có dữ liệu).
- **Đúng kỳ thời gian.** Q02 dùng phân cấp năm–quý để tìm kỳ liền trước. Q10 trả năm và quý từ hai phần khóa của thuộc tính `Quarter`. Q12 chọn tháng cao điểm trong từng năm qua phân cấp `DIM Time → Hierarchy` và dùng `LASTPERIODS(3, ...)` xuyên quý/năm trên 24 tháng liên tục của `DIM_Time`.
- **Đúng quy tắc xếp hạng.** Q02 và Q09 ưu tiên mã CLB nhỏ hơn khi bằng bàn. Q12 ưu tiên tháng sớm hơn khi bằng tổng thẻ vàng.
- **Đúng cách xử lý giá trị thiếu.** Bỏ quốc tịch hoặc HLV chưa xác định ở các bài cần phân nhóm theo những thuộc tính đó. Q04 tự loại giải chưa có lượt ra sân (`UCOL`) bằng `NONEMPTY`. Q13 giữ nhóm chưa có quy mô đội hình để phản ánh đầy đủ CLB có lượt ra sân.
- **Đúng phân loại OLAP.** Phân biệt tổng hợp theo một cấp với việc mở cấp con bằng `DRILLDOWNLEVEL` như Q02 hoặc duyệt toàn bộ phân cấp bằng `DESCENDANTS` như Q04.
- **Đối chiếu bằng dữ liệu thực tế.** Chạy MDX trong SSMS trên SSAS và T-SQL trên SQL Server. Kiểm tra khóa, số dòng và độ đo. Dùng hướng dẫn Cube Browser và Excel trong từng câu để xem các trường và trình bày kết quả.
