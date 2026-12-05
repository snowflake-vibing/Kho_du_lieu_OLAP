# Bảng đối chiếu và đánh giá 15 truy vấn MDX

## Bảng đối chiếu

So với `Bài tập (1).docx`, bộ truy vấn giữ nguyên **5 đề bài**, chỉnh nhẹ **4 đề bài**, thay mới **1 đề bài** (Q04) và bổ sung **5 câu** đã có trên GitHub. So với bản GitHub trước cập nhật, giữ nguyên **8 câu**, chỉnh **4 câu** và thay **3 câu** (Q02, Q04, Q09). Các so sánh đề bài trong bảng giữ mốc lịch sử. Mã MDX hiện dùng mô hình SSAS local. [Bản GitHub trước cập nhật](https://github.com/snowflake-vibing/Kho_du_lieu_OLAP/tree/1406e5ade4992053dc08acba0fe72bc358b292d3/mdx)

| Câu và nghiệp vụ | Loại thay đổi so với file Word | Loại thay đổi so với GitHub | Độ khó | Dạng OLAP | Kỹ thuật phân tích dữ liệu | Hàm MDX dùng trực tiếp | Mốc đối chiếu |
| --- | --- | --- | --- | --- | --- | --- | --- |
| [Q01](query_01.md) — Top 10 ghi bàn Ngoại Hạng Anh mùa 2023/2024 | Giữ đề bài (câu 1) | Giữ nguyên | Cơ bản | Roll-up, Dice | Top-N theo bàn thắng | `TOPCOUNT`, `NONEMPTY`, `EXISTS` | 10 cầu thủ, Haaland 27 bàn |
| [Q02](query_02.md) — Top 10 CLB năm 2023 và tăng trưởng theo quý | Giữ đề bài (câu 8) | Thay câu — khôi phục câu cũ | Khó | Drill-down, Roll-up, Slice | Top-N cố định theo năm và tăng trưởng quý liền trước | `DRILLDOWNLEVEL`, `TOPCOUNT`, `NONEMPTY`, `EXCEPT`, `CROSSJOIN`, `IIF`, `ISEMPTY` | 10 dòng năm + 40 dòng quý |
| [Q03](query_03.md) — Cầu thủ có hơn 20 lần góp công vào bàn thắng | Giữ đề bài (câu 2) | Giữ nguyên | Cơ bản | Roll-up, Slice | Lọc và xếp hạng tổng bàn + kiến tạo | `FILTER`, `NONEMPTY`, `ORDER` | 99 cầu thủ, Harry Kane dẫn đầu với 56 |
| [Q04](query_04.md) — Lợi thế sân nhà–sân khách theo phân cấp loại giải đấu | Thay đề bài (câu 3 cũ) | Thay câu — khai thác thuộc tính chưa dùng | Khó | Drill-down, Roll-up, Pivot | Duyệt phân cấp giải đấu, tỷ lệ lợi thế sân nhà, độ lệch chuẩn giải con và phân hạng | `DESCENDANTS`, `NONEMPTY`, `ISLEAF`, `STDEV`, `COUNT`, `IIF`, `CASE WHEN` | 15 dòng (3 loại giải + 12 giải), STDEV VĐQG 5,82% |
| [Q05](query_05.md) — Bàn thắng theo chân thuận và năm vị trí tấn công | Chỉnh nhẹ (câu 4) | Chỉnh nhẹ | Trung bình | Roll-up, Pivot | Bảng chéo vị trí × chân thuận | `ORDER`, `SUM`, `COALESCEEMPTY` | 5 vị trí × 3 nhóm chân thuận |
| [Q06](query_06.md) — Chiều cao, bàn và thẻ vàng theo tuyến | Giữ đề bài (câu 5) | Giữ nguyên | Trung bình | Roll-up | Thống kê mô tả chiều cao trên cầu thủ duy nhất | `EXCEPT`, `ORDER` | 4 tuyến, thủ môn cao trung bình 190,53 cm |
| [Q07](query_07.md) — Pareto 80% bàn thắng theo quốc tịch tại Anh | Chỉnh nhẹ (câu 6) | Chỉnh nhẹ | Khó | Roll-up, Slice | Tỷ trọng và điểm cắt tích lũy | `TOPPERCENT`, `ORDER`, `NONEMPTY`, `FILTER`, `SUM`, `RANK`, `HEAD`, `IIF` | 18 quốc tịch, chiếm 80,43% |
| [Q08](query_08.md) — Top 10 bàn/90 phút, tối thiểu 900 phút | Bổ sung từ GitHub | Giữ nguyên | Trung bình | Roll-up, Slice | Tỷ lệ chuẩn hóa và ngưỡng đủ phút | `TOPCOUNT`, `FILTER`, `NONEMPTY` | 10 trong 2.960 cầu thủ đủ điều kiện |
| [Q09](query_09.md) — Giao Top 30 CLB ngày thường và cuối tuần | Giữ đề bài (câu 7) | Thay câu — khôi phục câu cũ | Khó | Roll-up, Slice, Pivot | Giao hai bảng xếp hạng và so sánh tỷ lệ mỗi trận | `TOPCOUNT`, `INTERSECT`, `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER` | 16 CLB × 2 nhóm ngày |
| [Q10](query_10.md) — Bàn chính thức Real Madrid theo quý và đối thủ | Bổ sung từ GitHub | Giữ nguyên | Trung bình | Roll-up, Slice | Tổng hợp số trận và bàn chính thức | `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER` | 92 nhóm, 101 trận và 216 bàn |
| [Q11](query_11.md) — Số trận và bàn tại sân từ 60.000 chỗ | Chỉnh nhẹ (câu 9) | Chỉnh nhẹ | Khó | Roll-up | Đối chiếu tên sân, lọc sức chứa và tổng hợp cấp trận | `CROSSJOIN`, `FILTER`, `EXCEPT`, `MAX`, `NONEMPTY`, `ORDER` | 20 sân, 27 cặp sân–CLB, 904 trận và 2.830 bàn |
| [Q12](query_12.md) — Tháng nhiều thẻ vàng nhất trên sân nhà theo CLB, HLV và năm | Chỉnh nhẹ (câu 10) | Chỉnh nhẹ | Khó | Roll-up, Slice | Top 1 theo từng nhóm, chuẩn hóa theo số trận và trung bình trượt 3 tháng | `GENERATE`, `DESCENDANTS`, `TOPCOUNT`, `LASTPERIODS`, `AVG`, `COUNT`, `NONEMPTY`, `FILTER`, `ORDER`, `IIF` | 894 tổ hợp CLB–HLV sân nhà–năm (Sevilla FC – Mendilibar 2023–05: 16 vàng, TB trượt 3T: 12,00) |
| [Q13](query_13.md) — Lượt ra sân và cầu thủ duy nhất theo quy mô đội hình | Bổ sung từ GitHub | Giữ nguyên | Trung bình | Roll-up | Đếm phân biệt | `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER` | 235 CLB, 8 thiếu quy mô đội hình |
| [Q14](query_14.md) — Chi tiết các trận có ít nhất 5 bàn | Bổ sung từ GitHub | Giữ nguyên | Trung bình | Xem chi tiết cấp trận | Lọc ngưỡng tỷ số chính thức | `FILTER`, `NONEMPTY`, `ORDER` | 1.196 trận, cao nhất 10 bàn |
| [Q15](query_15.md) — Bàn và thẻ theo ngày của nhóm cầu thủ sinh từ 01/01/2004 | Bổ sung từ GitHub | Giữ nguyên | Cơ bản | Roll-up, Slice | Phân tích một nhóm theo ngày sinh | `NONEMPTY`, `ORDER` | 441 ngày, 6.566 lượt ra sân và 403 bàn |

**Độ khó**. Cơ bản gồm lọc, nhóm hoặc Top-N ở một cấp. Trung bình có thêm ma trận chéo, tỷ lệ, đếm phân biệt, vai trò dimension hoặc thống kê trên tập cầu thủ duy nhất. Khó gồm điều hướng kỳ, duyệt phân cấp kết hợp độ lệch chuẩn và phân hạng, giao hai tập xếp hạng, cộng dồn Pareto, tra sức chứa giữa hai chiều hoặc xếp hạng trong từng nhóm.

**Hàm và độ đo dùng trong cube**. Bảng liệt kê hàm gọi trực tiếp trong truy vấn SSMS ở mục 2.3. Q02 còn dùng `.PREVMEMBER` và `.PARENT` để điều hướng kỳ. Q04 còn dùng `.CHILDREN` trên phân cấp giải đấu để tính độ lệch chuẩn lợi thế sân nhà giữa các giải con. Q06 dùng các độ đo chiều cao có `AVG`, `MAX`, `MIN`. Q09 đếm mã trận theo CLB và loại ngày. Q12 đếm qua chiều fact `Game` trên lát cắt sân nhà theo CLB và HLV sân nhà, đồng thời dùng `LASTPERIODS(3, ...)` kết hợp `AVG` để tính trung bình trượt 3 tháng. Q13 đếm các khóa cầu thủ có lượt ra sân trong từng CLB. Toán tử tích tập `*` xuất hiện trong Q14.  [Tham chiếu hàm MDX](https://learn.microsoft.com/en-us/sql/mdx/mdx-function-reference-mdx)

## Dạng phân tích OLAP
- **Roll-up** gộp lượt ra sân, đội–trận hoặc trận lên cấp tổng hợp. Q10 gộp bàn chính thức theo quý và đối thủ.
- **Drill-down** mở cấp cha xuống cấp con trong phân cấp. Q02 dùng `DRILLDOWNLEVEL` để mở năm 2023 xuống quý và giữ dòng tổng năm; Q04 dùng `DESCENDANTS(..., , SELF_AND_AFTER)` để mở `Competition Type` xuống `Competition ID` và giữ dòng tổng loại giải. [Microsoft Learn – DrilldownLevel](https://learn.microsoft.com/en-us/sql/mdx/drilldownlevel-mdx)
- **Slice** cố định một giá trị của một chiều. Q07 chọn quốc gia giải đấu England. Q09 dùng hai lát cắt `Is Weekend` để lập hai bảng xếp hạng.
- **Dice** giới hạn nhiều chiều cùng lúc. Q01 chọn giải Ngoại Hạng Anh và mùa 2023/2024.
- **Pivot** đặt các nhóm lên trục hàng và cột để so sánh. Q05 đặt chân thuận trên cột. Q09 đặt hai nhóm ngày trên cột.
- **Xem chi tiết cấp trận** ở Q14 giữ một dòng cho mỗi trận đáp ứng điều kiện. Top-N, Pareto, lọc ngưỡng và giao tập là kỹ thuật phân tích trong bảng.

## Kiểm chứng trên cơ sở dữ liệu mới

Đã chạy cả **15/15 câu** bằng MDX trên catalog SSAS local `SSAS_Football_Transfermarkt` của cube `DW Football Transfermarkt` và đối chiếu khóa nghiệp vụ cùng các số liệu với T-SQL trên SQL Server `DW_Football_Transfermarkt`. Q09 đối chiếu 16 dòng MDX, mỗi dòng có hai nhóm cột, với 32 dòng T-SQL ở cấp CLB–loại ngày. Q02 dùng phân cấp lịch hiện có, Q10 dùng khóa ghép năm–quý của `Quarter`, Q12 dùng phân cấp lịch `Year → Month` trên lát cắt sân nhà và hàm `LASTPERIODS(3, ...)`. [Project SSAS](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.slnx) · [Hướng dẫn triển khai](../ssas/ssas_deploy_mdx.md)

## Độ phủ cột Results.csv

So tên các cột khai báo ở mục **Thuộc tính** của 15 câu với bản `Results.csv` trong thư mục làm việc `data-mining`. Bản này có **50 cột**, **210.747 lượt ra sân** và **6.965 mã trận**. Kho SQL có 7.280 trận, hơn CSV 315 trận. Các câu cấp trận Q11 và Q14 đối chiếu bằng kho SQL. Có **40 tên trùng** trong **41 thuộc tính khai báo**.

### Thuộc tính khai báo không có cột trùng tên trong CSV

| Thuộc tính | Câu | Cách đối chiếu |
| --- | --- | --- |
| `Date` | Q10 | Ngày thi đấu trong `DIM_Game.Date`. CSV dùng `Full_Date` cho ngày tương ứng. |

### Cột CSV không xuất hiện trong danh sách thuộc tính

| Cột CSV | Vai trò khi đối chiếu |
| --- | --- |
| `Age` | Kho không lưu cột tuổi tĩnh trong `DIM_Player`; nhóm cầu thủ trẻ được phân tích qua `Date_Of_Birth` ở Q15. |
| `Appearances` | Mỗi dòng CSV là một lượt ra sân. Cube dùng độ đo `FACT Player Match Perf Count`. |
| `Away_Club_Manager_Name` | Q12 tập trung phân tích HLV sân nhà qua `Home_Club_Manager_Name` với `Is_Home_Game = 1` để tinh gọn truy vấn và chạy trực tiếp trên Cube Browser/Excel. |
| `Club_Country` | Q07 cắt theo quốc gia của giải đấu (`Country_Name`). |
| `Coach_Name` | Q12 xác định HLV sân nhà từ `Home_Club_Manager_Name` trên lát cắt `Is_Home_Game = 1`. |
| `Day` | Q15 dùng `Full_Date`, các kỳ khác lấy theo `Year`, `Quarter` hoặc `Month`. |
| `Day_Of_Week` | Q09 dùng trực tiếp `Is_Weekend`. |
| `Match_Venue` | Nhãn văn bản tương ứng với `Is_Home_Game` ở Q04; Q11 dùng tên sân thực tế `Stadium`. |
| `Opponent_Club_ID` | Q10 suy ra mã đối thủ ở cấp đội–trận từ hai mã đội của trận. |
| `Opponent_Club_Name` | Tên hiển thị trong chiều đối thủ của Q10. |

Các chỉ số tính toán như bàn/90 phút, tỷ trọng tích lũy và thẻ/trận lấy từ các độ đo của cube hoặc biểu thức trong truy vấn.
