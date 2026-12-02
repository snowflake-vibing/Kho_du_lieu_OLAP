# Đánh giá 15 truy vấn MDX và độ phủ thuộc tính Results.csv

## Kết quả kiểm chứng

Cả 15 truy vấn MDX ở mục 2.3 của từng tệp khớp T-SQL theo khóa nghiệp vụ và giá trị kết quả trên kho `DW_Football_Transfermarkt`. Project SSAS được build và xử lý toàn bộ trên catalog kiểm thử. Q10 dùng `Year` và `Quarter`, Q12 dùng `Year` và `Month`. Hai truy vấn đưa năm và kỳ ra các cột riêng. [Project SSAS](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.sln) · [Hướng dẫn triển khai](../ssas/ssas_deploy_mdx.md)

`Results.csv` có 210.747 lượt ra sân và 6.965 mã trận phân biệt. Kho SQL có 7.280 trận. Cấp lượt ra sân trong CSV thiếu 315 trận, nên Q11 và Q14 dùng kho SQL để kiểm tra đủ số trận. [Phiên bản được kiểm tra trước khi sửa](https://github.com/snowflake-vibing/Kho_du_lieu_OLAP/tree/0927da5997f684c5974e11185ed18ec1eb3b8d5e/mdx)

## Phân loại thao tác OLAP

- **Roll-up** tổng hợp dữ liệu ở mức cao hơn, chẳng hạn gộp các trận theo quý. Các câu có Roll-up trong bảng đều trả kết quả ở một cấp tổng hợp cố định.
- **Drill-down** mở từ cấp tổng hợp xuống cấp con trong cùng phân cấp, chẳng hạn từ năm xuống quý. Khối chính của 15 câu chọn cấp cần báo cáo ngay từ đầu. Ví dụ ở phần dưới thực hiện thao tác mở cấp và thu cấp trực tiếp. [DrilldownLevel](https://learn.microsoft.com/en-us/sql/mdx/drilldownlevel-mdx) · [DrillupLevel](https://learn.microsoft.com/en-us/sql/mdx/drilluplevel-mdx)
- **Slice** cố định một giá trị của một chiều, như năm 2023 ở Q04. **Dice** giới hạn đồng thời nhiều chiều để lấy một phần của cube, như giải đấu và mùa ở Q01.
- **Pivot** bố trí thuộc tính ở trục hàng hoặc cột để so sánh chéo. Q05 đặt chân thuận trên cột, Q09 đặt vai trò sân nhà/sân khách trên cột. [Trục lát cắt trong MDX](https://learn.microsoft.com/en-us/analysis-services/multidimensional-models/mdx/mdx-query-and-slicer-axes-specify-the-contents-of-a-slicer-axis)

Top-N, xếp hạng, lọc ngưỡng và Pareto là các kỹ thuật phân tích trong từng nhóm OLAP. `WHERE`, `NON EMPTY` và `WITH SET` là cấu trúc MDX. `.MEMBERS`, `.CURRENTMEMBER` và `.MEMBER_VALUE` truy cập tập hoặc thuộc tính của chiều. [Tham chiếu hàm MDX](https://learn.microsoft.com/en-us/sql/mdx/mdx-function-reference-mdx)

| Câu | Thao tác OLAP | Phân tích dữ liệu và hàm MDX chính | Kết quả đối chiếu |
| --- | --- | --- | --- |
| [Q01](query_01.md) | **Roll-up, Dice.** Gộp bàn từ lượt ra sân theo cầu thủ trong giải GB1 và mùa 2023/2024. | Top-N theo bàn thắng dùng `TOPCOUNT`, `NONEMPTY`. `EXISTS` tra tên giải theo mã. | 10 cầu thủ. Haaland dẫn đầu với 27 bàn. |
| [Q02](query_02.md) | **Roll-up, Dice.** Gộp kiến tạo theo cầu thủ, trong tuyến tiền vệ và nhóm giải VĐQG. | Top-N theo kiến tạo dùng `TOPCOUNT`, `NONEMPTY`. | 10 cầu thủ. De Bruyne dẫn đầu với 28 kiến tạo. |
| [Q03](query_03.md) | **Roll-up, Slice.** Gộp theo cầu thủ trong mùa 2023/2024. | Lọc G+A > 20 bằng `FILTER`, `NONEMPTY`; xếp giảm dần bằng `ORDER`. | 99 cầu thủ. Harry Kane dẫn đầu với 56 lần góp công. |
| [Q04](query_04.md) | **Roll-up, Slice.** Gộp lượt ra sân theo tuổi tại trận trong năm dương lịch 2023. | Thống kê tổng và trung bình. Dùng `EXCEPT`, `FILTER`, `ISEMPTY`, `NONEMPTY`, `ORDER`. | 28 độ tuổi, từ 15 đến 42. |
| [Q05](query_05.md) | **Roll-up, Pivot.** Gộp bàn theo vị trí chi tiết trên hàng và chân thuận trên cột. | So sánh chéo bằng `SUM`, `EXCEPT`, `ORDER` và `NON EMPTY`. | 13 vị trí × 3 nhóm chân thuận. |
| [Q06](query_06.md) | **Roll-up.** Tổng hợp chiều cao của cầu thủ duy nhất và chỉ số thi đấu theo tuyến. | Thống kê mô tả. MDX chính dùng `EXCEPT`, `ORDER`. Độ đo chiều cao dùng `AVG`, `MAX`, `MIN` trên tập cầu thủ hợp lệ. | 4 tuyến. Thủ môn cao trung bình 190,53 cm. |
| [Q07](query_07.md) | **Roll-up, Slice.** Gộp bàn theo quốc tịch, giới hạn ở các giải đấu tại Anh. | Tỷ trọng và Pareto dùng `EXCEPT`, `NONEMPTY`, `ORDER`, `SUM`, `RANK`, `HEAD` và `IIF`. | 75 quốc tịch hợp lệ. 18 quốc tịch đầu chiếm 80,43%. |
| [Q08](query_08.md) | **Roll-up, Slice.** Gộp bàn và phút theo cầu thủ trong mùa 2023/2024. | Top-N theo bàn/90 phút sau ngưỡng ≥ 900 phút. Dùng `FILTER`, `NONEMPTY`, `TOPCOUNT`. | 10 cầu thủ đứng đầu trong 2.960 người đủ ngưỡng. |
| [Q09](query_09.md) | **Roll-up, Slice, Pivot.** Gộp theo CLB, cắt cuối tuần, đặt hai vai trò sân trên cột. | So sánh tổng, số trận và tỷ lệ mỗi trận. Dùng `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER`. | 207 CLB, tương đương 414 cặp CLB–vai trò trong SQL. |
| [Q10](query_10.md) | **Roll-up, Slice.** Gộp từ đội–trận lên năm–quý–đối thủ cho Real Madrid. | Tổng hợp bàn chính thức và số trận. Dùng `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER`. | 92 nhóm, 101 trận, 216 bàn. |
| [Q11](query_11.md) | **Roll-up.** Gộp số trận sân nhà lên CLB chủ nhà. | Lọc theo sức chứa > 60.000 chỗ. Dùng `FILTER`, `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER`. | 23 CLB, 993 trận sân nhà. |
| [Q12](query_12.md) | **Roll-up.** Gộp từ lượt ra sân lên CLB–HLV–năm–tháng. | Phân tích thẻ phạt và tỷ lệ mỗi trận. Dùng `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER`; số trận đếm mã phân biệt trong từng nhóm. | 3.967 tổ hợp. |
| [Q13](query_13.md) | **Roll-up.** Gộp lượt ra sân theo CLB và quy mô đội hình. | Đếm lượt và cầu thủ duy nhất. Dùng `CROSSJOIN`, `EXCEPT`, `NONEMPTY`, `ORDER`. `DistinctCount` là kiểu tổng hợp của độ đo. | 235 CLB, trong đó 8 CLB thiếu quy mô đội hình. |
| [Q14](query_14.md) | **Xem chi tiết ở cấp trận.** Mỗi hàng là một trận và giữ nguyên cấp của nhóm độ đo trận. | Lọc tổng tỷ số ≥ 5 bằng `FILTER`, gắn vòng, sân và hai đội qua tích tập `*` và `NONEMPTY`, sau đó `ORDER`. | 1.196 trận. Tỷ số lớn nhất theo tổng hai đội là 10 bàn. |
| [Q15](query_15.md) | **Roll-up, Slice.** Gộp lượt ra sân theo ngày, cắt nhóm cầu thủ theo cờ ngày sinh. | Thống kê một nhóm cầu thủ sinh từ 01/01/2004. Dùng `NONEMPTY`, `ORDER`. | 441 ngày, 6.566 lượt ra sân và 403 bàn. |

## Ví dụ Drill-down và Drill-up trên phân cấp lịch

Dùng cùng độ đo bàn thắng chính thức và cùng lát cắt Real Madrid như Q10. `DrilldownLevel` mở cấp năm xuống quý và giữ dòng tổng năm. Để thu kết quả về cấp năm, thay `[YearsAndQuarters]` trên trục hàng bằng `DrillupLevel([YearsAndQuarters], [DIM Time].[Hierarchy].[Year])`. Hai thao tác cùng dùng phân cấp `Year → Quarter → Month → Day` trong project. Trên dữ liệu kiểm thử, năm 2023 có 106 bàn, chia lần lượt theo bốn quý là 22, 29, 17 và 38 bàn.

```mdx
WITH
    SET [Years] AS [DIM Time].[Hierarchy].[Year].MEMBERS
    SET [YearsAndQuarters] AS
        DrilldownLevel([Years], [DIM Time].[Hierarchy].[Year])
SELECT
    { [Measures].[Official Team Goals] } ON COLUMNS,
    NON EMPTY [YearsAndQuarters] ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [DIM Club].[Club ID].&[418] );
```

## Thuộc tính truy vấn không có cột trùng tên trong Results.csv

So tên cột với danh sách `[Thuộc tính: …]` trong 15 tệp và bỏ trùng giữa các câu. **43 tên khai báo gồm 40 tên trùng và 3 tên ngoài CSV**. `Year`, `Quarter` và `Month` đều có trong CSV và được đối chiếu trực tiếp ở Q10 hoặc Q12.

| Thuộc tính | Câu | Cách đối chiếu |
| --- | --- | --- |
| `Date` | Q10 | Ngày trận là `DIM_Game.Date`. CSV dùng `Full_Date` cho ngày tương ứng. |
| `Home_Club_Manager_Name` | Q12 | CSV có `Coach_Name` cho CLB của lượt ra sân, thay vì một cột riêng cho đội nhà. |
| `Away_Club_Manager_Name` | Q12 | CSV có `Coach_Name` cho CLB của lượt ra sân, thay vì một cột riêng cho đội khách. |

## Cột Results.csv không xuất hiện trong danh sách thuộc tính

**48 cột CSV gồm 40 cột trùng và 8 cột dưới đây**. Một số cột được đối chiếu theo nghĩa nghiệp vụ dù tên khai báo khác.

| Cột CSV | Vai trò khi đối chiếu |
| --- | --- |
| `Coach_Name` | Đối chiếu với HLV tại trận trong Q12. Dùng trường này và bỏ nhãn `Unknown Coach` cho đúng 3.967 tổ hợp CLB–HLV–năm–tháng. |
| `Opponent_Club_ID` | Cùng ý nghĩa với mã đối thủ Q10, được suy ra từ đội nhà hoặc đội khách ở cấp trận. |
| `Opponent_Club_Name` | Cùng ý nghĩa với `Opponent_Name` trong T-SQL Q10 và tên hiển thị của chiều đối thủ trong MDX. |
| `Club_Country` | Không được dùng. Q07 lọc theo quốc gia giải đấu `Country_Name`. |
| `Match_Venue` | Nhãn sân nhà/sân khách tương ứng với cờ `Is_Home_Game` mà Q09 dùng. |
| `Day` | Q15 dùng `Full_Date`. Q04 và Q10 lấy thành phần ngày qua hàm SQL `DAY` từ ngày gốc. |
| `Day_Of_Week` | Q09 đọc trực tiếp cờ `Is_Weekend`. |
| `Appearances` | Mọi lượt ra sân trong CSV có giá trị 1. Tương ứng số lượt đếm từ bảng fact. |

Các số đo như `Goals Per 90`, `Covered Match Count`, `Pct Of Country Goals` và `Total Match Goals` được tính từ dữ liệu nguồn hoặc từ cube. Phép đếm thuộc tính ở trên chỉ dùng tên cột khai báo. [Định nghĩa các độ đo](../ssas/ssas_cube_measures.md)
