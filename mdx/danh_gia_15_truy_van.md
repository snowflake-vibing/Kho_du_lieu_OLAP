# Đánh giá 15 truy vấn MDX và độ phủ thuộc tính Results.csv

## Kết quả sau khi sửa

Project SSAS đã được build bằng Visual Studio và Process Full trên catalog kiểm thử đọc từ kho SQL Server `DW_Football_Transfermarkt`. **Cả 15 khối MDX ở mục 2.3 đều chạy thành công và khớp T-SQL theo khóa nghiệp vụ cùng các giá trị xuất tương ứng.** Số dòng MDX của Q01–Q15 lần lượt là 10, 10, 99, 28, 13, 4, 75, 10, 207, 92, 23, 3.967, 235, 1.196 và 441. Q09 có 207 hàng CLB với hai vai trò trên cột, tương đương 414 dòng CLB–vai trò trong SQL.

Bản sửa bổ sung các chiều và nhóm độ đo cần thiết trong [project SSAS](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.sln), chuẩn hóa khóa mùa ở Q01/Q03/Q08, chọn rõ bàn thắng ở Q05, đồng bộ tỷ trọng và tỷ trọng tích lũy ở Q07, và lọc bằng cờ ngày sinh ở Q15. [Hướng dẫn triển khai](../ssas/ssas_deploy_mdx.md)

## Kết quả trước khi sửa

Trên cube SSAS đang chạy, **Q02 khớp khi chạy nguyên văn**. Q01 trả về rỗng, Q05 trả số trận thay vì bàn thắng, và 12 câu báo lỗi. Các lỗi gồm cả lỗi trong mã truy vấn lẫn lỗi do cube đang chạy thiếu chiều hoặc độ đo mà tài liệu yêu cầu. Vì vậy, cần kiểm tra lại trên cube được cấu hình đầy đủ trước khi xác nhận cả bộ MDX.

- **Q01, Q03, Q08** dùng khóa mùa `2023`, trong khi SQL Server, SSAS và CSV lưu `2023/2024`. Cả ba truy vấn T-SQL nguyên văn lỗi chuyển kiểu. Sau khi dùng đúng khóa mùa, T-SQL trả lần lượt 10, 99 và 10 dòng. Bản MDX kiểm tra khớp theo mã cầu thủ và số liệu sau khi bổ sung độ đo cục bộ cho Q03 và Q08.
- **Q05** cần chỉ rõ `[Measures].[Goals]`. **Q07** cần thống nhất cách loại quốc tịch thiếu và mẫu số tính tỷ trọng. **Q15** cần sửa phạm vi tập lọc ngày sinh trong truy vấn con.
- Trong **48 cột CSV**, **38 cột** xuất hiện trong danh sách `[Thuộc tính: …]` của 15 câu. Có **5 tên khai báo ngoài CSV** và **10 cột CSV không được khai báo**. Một số cột trong nhóm 10 vẫn có vai trò trực tiếp hoặc tương đương khi tính kết quả.

## Phạm vi kiểm tra

Kiểm tra các tệp `query_01.md` đến `query_15.md` tại commit [0927da5](https://github.com/snowflake-vibing/Kho_du_lieu_OLAP/tree/0927da5997f684c5974e11185ed18ec1eb3b8d5e/mdx). Chạy khối MDX ở mục **2.3** trên SSAS 17.0.25.223 và khối T-SQL trên `DW_Football_Transfermarkt`. Các bản kiểm tra MDX dùng calculated member trong phạm vi một truy vấn để kiểm tra riêng công thức khi cần. Đối chiếu độc lập trên CSV theo khóa cầu thủ, CLB, trận hoặc kỳ tương ứng và so tỷ lệ theo độ chính xác hiển thị. [Hướng dẫn cấu hình Cube](../ssas/ssas_cube_measures.md)

CSV có **210.747 lượt ra sân**, **7.069 cầu thủ**, **235 CLB có lượt ra sân** và **6.965 trận phân biệt**. Kho SQL có **7.280 trận**, hơn 315 trận so với CSV, gồm 282 trận UCOL, 29 trận TR1 và 4 trận EL. Vì vậy, dùng kho SQL cho các phép đếm cần đủ trận. CSV đối chiếu được phần trận có lượt ra sân. Hai trường ngày của CSV dùng định dạng `YYYYMMDD`.

## Hàm MDX, nhóm phân tích và kết quả từng câu trước khi sửa

Bảng ghi các hàm xuất hiện trong khối MDX chính. Những hàm chạy trong calculated measure hoặc chỉ có ở Cube Browser được chỉ rõ. `.MEMBERS`, `.CURRENTMEMBER`, `.MEMBER_VALUE`, `WHERE`, `NON EMPTY` và `WITH SET` là thuộc tính, mệnh đề hoặc cấu trúc MDX. `*` là toán tử tích tập khi áp dụng lên hai tập. Vai trò của chiều (role-playing) thuộc thiết kế cube. [Tham chiếu hàm MDX](https://learn.microsoft.com/en-us/sql/mdx/mdx-function-reference-mdx) · [Trục và lát cắt MDX](https://learn.microsoft.com/en-us/analysis-services/multidimensional-models/mdx/mdx-query-and-slicer-axes-specify-the-contents-of-a-slicer-axis)

| Câu | Nhóm phân tích dữ liệu và thao tác OLAP | Hàm và kỹ thuật | Kết quả kiểm tra |
| --- | --- | --- | --- |
| [Q01](query_01.md) | Xếp hạng vua phá lưới. Cắt lát theo giải `GB1` và mùa, Top-N theo cầu thủ. | `TOPCOUNT` xếp hạng, `NONEMPTY` giữ cầu thủ có ô dữ liệu, `WHERE` đặt ngữ cảnh. | **Sai khóa mùa.** MDX nguyên văn 0 dòng. Đổi sang `&[2023/2024]` trả 10 cầu thủ khớp SQL sửa điều kiện, Haaland dẫn đầu 27 bàn. Ba cầu thủ cùng 16 bàn ở ngưỡng Top 10. `Competition_Name` không được xuất trong MDX chính. |
| [Q02](query_02.md) | Xếp hạng kiến tạo. Cắt theo nhóm giải quốc nội và tuyến tiền vệ, Top-N. | `TOPCOUNT`, `NONEMPTY`, lát cắt hai chiều. | **Khớp nguyên văn** 10 mã cầu thủ và số kiến tạo với SQL. CSV xác nhận De Bruyne 28 và có 7 cầu thủ đồng hạng ở mốc 18. Nếu cần quy tắc đồng hạng nhất quán giữa công cụ, ghi rõ khóa phụ `Player_ID` như T-SQL. |
| [Q03](query_03.md) | Lọc ngưỡng hiệu suất tấn công theo mùa, xếp giảm dần. | `FILTER` giữ G+A > 20, `NONEMPTY`, `ORDER(..., BDESC)`. `Goal Contributions` tính `Goals + Assists` ở cube. | **Sai khóa mùa và thiếu độ đo trên cube đang chạy.** Bản kiểm tra với khóa mùa đúng và công thức cục bộ khớp toàn bộ 99 cầu thủ. Harry Kane dẫn đầu với 56 lần góp công. |
| [Q04](query_04.md) | Phân nhóm tuổi tại ngày thi đấu, tổng hợp bàn/kiến tạo và trung bình phút trong năm dương lịch. | `EXCEPT` loại thành viên thiếu, `NONEMPTY`, `FILTER`, `ISEMPTY`, `ORDER(..., BASC)`; `WITH SET`. `Avg Minutes Played` dùng `IIF` bảo vệ phép chia. | **Chưa xác nhận MDX** vì thiếu `DIM Appearance Context`. SQL và CSV khớp 28 độ tuổi. CSV có 33 lượt năm 2023 thiếu ngày sinh. Phút trung bình tính trên mỗi lượt ra sân. |
| [Q05](query_05.md) | So sánh chéo theo vị trí và chân thuận. Chọn ba nhóm chân, xoay trục hàng/cột. | `EXCEPT`, `ORDER`, `NON EMPTY`. `Goals` nằm trong biểu thức sắp xếp. | **MDX trả sai độ đo.** Cube mặc định `Official Match Count`, nên hàng đầu trả 7.280 ở cả ba cột. Bổ sung `WHERE ([Measures].[Goals])` cho kết quả khớp 13 vị trí × 3 nhóm với SQL/CSV khi quy ô thiếu về 0. Nếu thứ tự phải theo tổng đúng ba nhóm, dùng tổng ba thành viên chân thuận thay cho `Foot.All`. |
| [Q06](query_06.md) | Thống kê mô tả theo tuyến. Chiều cao tính theo cầu thủ duy nhất, bàn và thẻ cộng theo lượt ra sân. | MDX chính dùng `EXCEPT`, `ORDER`. Các độ đo chiều cao dùng `AVG`, `MAX`, `MIN`, `EXISTING`, `CROSSJOIN`, `FILTER` và `NONEMPTY`. | **Phụ thuộc độ đo cube.** Nguyên văn thiếu độ đo. Bản kiểm tra với công thức tài liệu và tên độ đo đếm hiện có khớp bốn tuyến sau khi làm tròn. Thủ môn cao trung bình 190,53 cm. |
| [Q07](query_07.md) | Cơ cấu đóng góp theo quốc tịch, cắt lát tại Anh. Phân tích Pareto tùy chọn. | `ORDER`, `NONEMPTY`, `EXCEPT`. `TOPPERCENT` chỉ có ở bộ lọc tùy chọn Cube Browser. `IIF` nằm trong độ đo tỷ trọng. | **Lệch mẫu số.** SQL/CSV có 75 quốc tịch hợp lệ, 2.233 bàn, nhóm 18 đầu đạt 80,43%. Công thức cube chia cho 2.236 bàn gồm 3 bàn thiếu quốc tịch. Bản kiểm tra còn trả một thành viên tên rỗng trên cube đang chạy. Tỷ trọng Anh là 31,93% thay vì 31,97%. |
| [Q08](query_08.md) | Xếp hạng hiệu suất ghi bàn trên 90 phút. Cắt mùa, lọc tối thiểu 900 phút, Top-N. | `TOPCOUNT`, `FILTER`, `NONEMPTY`. `Goals Per 90` dùng tỷ lệ chưa làm tròn và `IIF` khi mẫu số rỗng hoặc bằng 0. | **Sai khóa mùa và thiếu độ đo trên cube đang chạy.** Bản kiểm tra với khóa đúng và công thức cục bộ khớp Top 10. CSV có 2.960 cầu thủ đủ ngưỡng. Guirassy đứng đầu với khoảng 1,14 bàn/90 phút. |
| [Q09](query_09.md) | So sánh sân nhà/sân khách cuối tuần. Cắt cuối tuần, xoay vai trò sân cạnh các số đo per trận. | `CROSSJOIN`, `ORDER`, `NONEMPTY`, `EXCEPT`. `Covered Match Count` dùng `COUNT` và `NONEMPTY` trên `Game ID`. | **Chưa xác nhận MDX** vì thiếu độ đo đếm trên cube đang chạy và chưa có chiều ngữ cảnh theo cấu hình mới. SQL/CSV khớp 414 cặp CLB–vai trò, 207 CLB, theo số trận phân biệt, bàn và thẻ. Mẫu số cần giữ riêng cho từng CLB và vai trò sân. |
| [Q10](query_10.md) | Tổng hợp bàn chính thức theo quý và đối thủ. Cắt Real Madrid, gộp ở cấp đội–trận, dùng chiều đối thủ. | `CROSSJOIN`, `NONEMPTY`, `EXCEPT`, `ORDER`. Số trận và số bàn có sẵn trong nhóm độ đo đội–trận. | **Chưa xác nhận MDX** vì thiếu nhóm độ đo và khóa quý tương ứng. SQL và CSV khớp 92 cặp quý–đối thủ, 101 trận và 216 bàn sau khi gom theo trận và chọn đúng đội. Việc loại bàn luân lưu phụ thuộc tỷ số đã chuẩn hóa ở nguồn. |
| [Q11](query_11.md) | Phân tích sân nhà ở cấp trận. Lọc sức chứa theo hồ sơ CLB và xếp hạng sức chứa. | `FILTER`, `CROSSJOIN`, `NONEMPTY`, `EXCEPT`, `ORDER`. Độ đo sức chứa dùng `IIF`, `ISEMPTY`, `MAX`, `EXISTING`. | **Phụ thuộc tên chiều và độ đo.** Bản kiểm tra với chiều `Home Club` và công thức tài liệu khớp 23 CLB, 993 trận SQL. CSV chỉ có 984 trận sân nhà của nhóm này. Code dùng đúng điều kiện **lớn hơn** 60.000. |
| [Q12](query_12.md) | Phân tích kỷ luật theo CLB–HLV–tháng. Phân nhóm đa chiều và tính thẻ mỗi trận có dữ liệu. | `WITH SET`, `EXCEPT`, `CROSSJOIN`, `NONEMPTY`, `ORDER`. `COUNT` kết hợp `NONEMPTY` nằm trong độ đo số trận. | **Chưa xác nhận MDX** vì thiếu chiều ngữ cảnh HLV và độ đo. SQL/CSV khớp 3.967 tổ hợp về số trận và số thẻ khi dùng `Coach_Name` theo trận, bỏ nhãn thiếu `Unknown Coach`. |
| [Q13](query_13.md) | Tổng hợp lượt ra sân và đếm cầu thủ duy nhất theo CLB, quy mô đội hình. | `CROSSJOIN`, `NONEMPTY`, `EXCEPT`, `ORDER`. `DistinctCount` là kiểu tổng hợp của độ đo cube, không được gọi trong MDX chính. | **Chưa xác nhận MDX** vì thiếu các độ đo đếm. SQL/CSV khớp 235 CLB về lượt ra sân và số cầu thủ duy nhất. Cần kiểm tra cube giữ 8 CLB thiếu `Squad_Size` với 76 lượt ra sân. |
| [Q14](query_14.md) | Tìm trận có tỷ số tổng ≥ 5. Lọc cấp trận và gắn hai vai trò đội với vòng, sân. | `FILTER`, `NONEMPTY`, `EXCEPT`, `ORDER`, tích tập bằng `*`. | **Chưa xác nhận MDX** vì thiếu các chiều vai trò và độ đo bàn cấp trận. SQL có 1.196 trận (582 + 614), CSV có 1.145 trận và khớp tỷ số tại cả 1.145 mã chung. Tỷ số cần được loại luân lưu ở nguồn. Khi triển khai, đo thời gian thực thi vì tích với hai chiều CLB có thể lớn dù đã lọc `Game ID`. |
| [Q15](query_15.md) | Phân tích cohort ngày sinh theo ngày thi đấu. Lọc ngày sinh, cộng bàn và thẻ theo ngày. | `WITH SET`, `FILTER`, `CDate`, `EXCEPT`, `NONEMPTY`, `ORDER`, truy vấn con `SELECT`. | **Lỗi phạm vi tập lọc.** `[YouthPlayers2004]` khai báo ở ngoài nhưng được gọi trong truy vấn con, và SSAS báo không tìm thấy tên. Bản kiểm tra đưa `FILTER` vào truy vấn con, dùng `.MEMBER_VALUE` cho ngày sinh và dùng tên độ đo đếm có sẵn, khớp SQL từng ngày: 441 ngày, 403 bàn, 682 thẻ vàng, 14 thẻ đỏ. |

## Các lỗi ghi nhận trước khi sửa

1. **Q01, Q03, Q08 — chuẩn hóa mùa giải.** Trên mô hình được kiểm tra, bộ lọc SQL dùng `g.Season = N'2023/2024'`, còn MDX dùng `[DIM Game].[Season].&[2023/2024]`. Khi triển khai trên cube khác, lấy khóa thật từ `MEMBER_UNIQUE_NAME`. Rà lại cả `Season_Label` trong DSV vì công thức `Season + 1` giả định khóa là năm dạng số, trong khi SSIS yêu cầu chuỗi mùa đầy đủ. [SSIS DIM Game](../ssis/ssis_dim_game.md) · [Cấu hình DSV](../ssas/ssas_dsv_dims.md)
2. **Q05 — đặt độ đo bàn thắng trong ngữ cảnh trả kết quả.** Khi không có độ đo đã chọn trên trục hoặc lát cắt, SSAS dùng độ đo mặc định. Việc nhắc `Goals` trong `ORDER` chỉ ảnh hưởng sắp xếp. [DefaultMember trong MDX](https://learn.microsoft.com/en-us/sql/mdx/defaultmember-mdx)
3. **Q07 — đồng bộ tập quốc tịch và mẫu số.** Nếu định nghĩa tỷ trọng theo quốc tịch hợp lệ, mẫu số phải cộng cùng tập hợp lệ dùng cho hàng. Rà cả thành viên rỗng và `Unknown`. Nếu báo cáo cần Pareto từ MDX chính, thêm bước tích lũy hoặc hiển thị nhóm `TOPPERCENT` riêng vì khối hiện tại chỉ trả bàn và tỷ trọng từng quốc tịch. [TopPercent trong MDX](https://learn.microsoft.com/en-us/sql/mdx/toppercent-mdx?view=sql-server-ver17)
4. **Q15 — ưu tiên khóa lọc số `Is Youth 2004` khi đã triển khai.** Với phương án lọc ngày trực tiếp, đặt biểu thức lọc trong chính truy vấn con và dùng giá trị ngày có kiểu. Khi chỉ đưa lọc vào truy vấn con mà vẫn dùng `.NAME`, bản kiểm tra còn báo lỗi kiểu dữ liệu. Tập mẫu dùng khóa mùa cho thấy tập đặt tên ngoài truy vấn con gặp cùng lỗi, còn tập viết trực tiếp trong truy vấn con chạy được. [Truy vấn con trong MDX](https://learn.microsoft.com/en-us/analysis-services/multidimensional-models/mdx/subselects-in-queries?view=sql-analysis-services-2025)
5. **Đồng bộ mô hình và tài liệu.** Cài các dimension, role-playing dimension, measure group và calculated measure được nêu trong cấu hình SSAS. Sau đó chạy lại nguyên văn và đối chiếu cả số dòng lẫn giá trị theo khóa nghiệp vụ, nhất là cấp đội–trận của Q10 và cấp trận của Q14. [Thiết kế độ đo và nhóm độ đo](../ssas/ssas_cube_measures.md)

## Thuộc tính trong câu truy vấn không có tên cột trùng khớp trong Results.csv

Tính trên danh sách `[Thuộc tính: …]` của cả 15 tệp, bỏ trùng giữa các câu. **43 tên khai báo = 38 tên trùng + 5 tên ngoài CSV**. Các độ đo dẫn xuất và bí danh kết quả được ghi riêng ở phần sau.

| Thuộc tính | Câu | Cách đối chiếu |
| --- | --- | --- |
| `Date` | Q10 | Ngày trận lấy từ `DIM_Game.Date`. Trong CSV dùng `Full_Date` để biết ngày tương ứng. |
| `Year_Quarter_Key` | Q10 | Tính từ `Year * 10 + Quarter`, ví dụ quý IV/2023 là `20234`. |
| `Home_Club_Manager_Name` | Q12 | Tên HLV đội nhà ở `DIM_Game`. CSV chứa `Coach_Name` của CLB ở dòng lượt ra sân. |
| `Away_Club_Manager_Name` | Q12 | Tên HLV đội khách ở `DIM_Game`. CSV chứa `Coach_Name` của CLB ở dòng lượt ra sân. |
| `Year_Month_Key` | Q12 | Tính từ `Year * 100 + Month`, ví dụ tháng 10/2022 là `202210`. |

## Cột Results.csv không xuất hiện trong danh sách thuộc tính của 15 câu

**48 cột CSV = 38 cột trùng + 10 cột dưới đây**. So khớp tên cột nguyên văn giúp phân biệt cột có mặt trực tiếp, cột hỗ trợ tính toán và cột diễn đạt cùng ý nghĩa dưới tên khác.

| Cột CSV | Vai trò khi đối chiếu |
| --- | --- |
| `Coach_Name` | Đối chiếu với `Club_Manager_Name` ở Q12. Đã xác nhận bằng 3.967 nhóm CLB–HLV–tháng khớp khi bỏ `Unknown Coach`. |
| `Opponent_Club_ID` | Tương ứng mã đối thủ ở Q10. T-SQL xác định đối thủ từ `Home_Club_ID`/`Away_Club_ID` theo phía của Real Madrid và đặt bí danh `Opponent_Club_ID`. |
| `Opponent_Club_Name` | Tương ứng tên đối thủ ở Q10; đầu ra T-SQL dùng `Opponent_Name`, MDX dùng caption của chiều đối thủ. |
| `Club_Country` | Không dùng trong 15 câu. Q07 lọc quốc gia **giải đấu** `Country_Name`. |
| `Match_Venue` | Nhãn sân nhà/sân khách. Q09 dùng cờ `Is_Home_Game`, các câu cấp trận dùng vai trò theo mã đội. |
| `Quarter` | T-SQL Q10 dùng làm thành phần của `Year_Quarter_Key`. |
| `Month` | T-SQL Q12 dùng làm thành phần của `Year_Month_Key`. |
| `Day` | Không đọc cột này. Các câu cần ngày dùng ngày đầy đủ; T-SQL Q04/Q10 tách thành phần ngày bằng `DAY` khi cần. |
| `Day_Of_Week` | Không đọc cột này. Q09 lọc bằng cờ `Is_Weekend`. |
| `Appearances` | CSV đặt bằng 1 ở mọi lượt ra sân. Tương đương đếm dòng ở Q04/Q13/Q15 và độ đo đếm lượt ra sân dùng để xác định dữ liệu ở Q09/Q12. |

**38 cột chung** gồm `Appearance_ID`, `Player_ID`, `Player_Name`, `Date_Of_Birth`, `Age`, `Main_Position`, `Sub_Position`, `Foot`, `Height_In_Cm`, `Country_Of_Citizenship`, `Club_ID`, `Club_Name`, `Stadium_Name`, `Stadium_Seats`, `Squad_Size`, `Competition_ID`, `Competition_Name`, `Country_Name`, `Competition_Type`, `Game_ID`, `Round`, `Stadium`, `Home_Club_ID`, `Away_Club_ID`, `Home_Club_Goals`, `Away_Club_Goals`, `Time_ID`, `Full_Date`, `Year`, `Season`, `Is_Weekend`, `Minutes_Played`, `Goals`, `Assists`, `Goal_Contributions`, `Yellow_Cards`, `Red_Cards` và `Is_Home_Game`.

## Số đo và trường dẫn xuất ngoài tiêu đề CSV

| Câu | Trường hoặc độ đo cần ánh xạ |
| --- | --- |
| Q01–Q03 | `Total_Goals` và `Total_Assists` là tổng từ `Goals` và `Assists`. `Goal Contributions` ánh xạ `Goal_Contributions`. MDX dùng khóa `Player ID`; tên hiển thị phụ thuộc cấu hình `NameColumn`. |
| Q04 | `Age_At_Match` / `Player Age At Match` tương ứng `Age`. Trên CSV, tất cả 210.687 lượt có tuổi và ngày sinh khớp với phép tính tuổi tròn tại `Full_Date`. `Avg Minutes Played` tính từ phút và lượt ra sân. |
| Q05 | `Left_Goals`, `Right_Goals`, `Both_Goals` và tổng theo vị trí được tổng hợp từ `Sub_Position`, `Foot`, `Goals`. |
| Q06 | Số cầu thủ có chiều cao hợp lệ và `Avg/Max/Min Height Cm` tính từ `Player_ID`, `Height_In_Cm` và `Main_Position`. |
| Q07 | `Pct Of Country Goals`, `Pct_Share`, `Cum_Pct` là tỷ lệ và tỷ lệ tích lũy tính từ bàn thắng. |
| Q08 | `Goals Per 90` tính bằng `90 × SUM(Goals) / SUM(Minutes_Played)` sau khi lọc mùa và đạt ngưỡng phút. |
| Q09 và Q12 | `Covered Match Count` đếm mã trận phân biệt theo nhóm. Các độ đo trên mỗi trận chia số bàn hoặc thẻ cho số trận vừa đếm. `Club Manager Name` của Q12 ánh xạ đến HLV phụ trách CLB tại trận. |
| Q10 | `Official Team Goals` lấy số bàn của phía Real Madrid từ tỷ số mỗi trận. `Official Team Match Count` đếm số trận trên khóa cấp đội–trận. |
| Q11 | `Stadium Seats Value` ánh xạ `Stadium_Seats`. `Official Match Count` / `Home_Games` đếm trận ở vai trò chủ nhà. |
| Q13 | `Appearance Count` đếm lượt ra sân. `Distinct Player Count` đếm `Player_ID` phân biệt trong CLB. |
| Q14 | `Total Match Goals` cộng hai cột bàn chính thức. Tên đội trên MDX là caption của vai trò đội nhà hoặc đội khách; SQL nối mã đội sang `DIM_Club`. |
| Q15 | `Is Youth 2004` / `Is_Youth_2004` là cờ dẫn xuất từ ngày sinh. `Youth_Appearances` đếm lượt ra sân của nhóm này. |
