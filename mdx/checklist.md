# Checklist kiểm định 15 truy vấn MDX

[Bảng đối chiếu và đánh giá](danh_gia_15_truy_van.md) có phân loại từng câu theo mức sửa đổi, độ khó, dạng OLAP, hàm và kết quả đối chiếu.

- **Đúng nguồn và cấp dữ liệu.** Dùng lượt ra sân cho bàn, kiến tạo và thẻ của cầu thủ. Dùng nhóm cấp trận hoặc đội–trận cho số trận và tỷ số chính thức.
- **Đúng định danh.** Kiểm tra cầu thủ và CLB bằng mã nghiệp vụ. Dùng tên làm nhãn hiển thị và đối chiếu kết quả qua mã.
- **Đúng mẫu số.** Q04 chia theo số lượt có dữ liệu phút, Q07 dùng tổng bàn có quốc tịch hợp lệ, Q09 và Q12 dùng số trận phân biệt trong từng nhóm.
- **Đúng kỳ thời gian.** Q02 dùng phân cấp năm–quý để tìm kỳ liền trước. Q10 đưa năm và quý ra hai thuộc tính. Q12 chọn tháng cao điểm trong từng năm.
- **Đúng quy tắc xếp hạng.** Q02 và Q09 ưu tiên mã CLB nhỏ hơn khi bằng bàn. Q12 ưu tiên tháng sớm hơn khi bằng tổng thẻ vàng.
- **Đúng cách xử lý giá trị thiếu.** Bỏ tuổi, quốc tịch hoặc HLV chưa xác định ở các bài cần phân nhóm theo những thuộc tính đó. Q13 giữ nhóm chưa có quy mô đội hình để phản ánh đầy đủ CLB có lượt ra sân.
- **Đúng phân loại OLAP.** Phân biệt tổng hợp theo một cấp với việc mở cấp con bằng `DRILLDOWNLEVEL` như Q02.
- **Đối chiếu bằng dữ liệu thực tế.** Chạy MDX trong SSMS trên SSAS và T-SQL trên SQL Server. Kiểm tra khóa, số dòng và độ đo. Dùng hướng dẫn Cube Browser và Excel trong từng câu để xem các trường và trình bày kết quả.
