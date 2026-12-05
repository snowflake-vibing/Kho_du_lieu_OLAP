# Kế hoạch nâng cấp solution SSIS Football TransferMarkt

Có thể nâng cấp solution hiện tại trong SSIS Designer. Giữ solution, project và sáu Data Flow Task. Chỉnh Connection Managers, Control Flow và metadata trong package để đọc bộ CSV mới và nạp theo lược đồ hiện tại.

## 1. Phạm vi chỉnh sửa

| Tệp trong workspace | Vai trò |
| --- | --- |
| §SSIS_Football_TransferMarkt/SSIS_Football_TransferMarkt.slnx§ | Mở project SSIS trong Visual Studio. Giữ tham chiếu project hiện có. |
| §SSIS_Football_TransferMarkt/SSIS_Football_TransferMarkt/SSIS_Football_TransferMarkt.dtproj§ | Project Deployment Model. Cấu hình Development đang đặt §TargetServerVersion = SQLServer2025§. |
| §SSIS_Football_TransferMarkt/SSIS_Football_TransferMarkt/Package.dtsx§ | Package nguồn và entry point của project. Thực hiện thay đổi ở đây qua Designer. |
| §SSIS_Football_TransferMarkt/SSIS_Football_TransferMarkt/Project.params§ | Hiện chưa có tham số project. Khai báo §InputFolder§ ở tab Parameters của package nếu dùng biểu thức §@[$Package::InputFolder]§ dưới đây. |

Tạo một bản sao của project để thử nghiệm trước. Mở §.slnx§ bằng Visual Studio có tiện ích SQL Server Integration Services Projects phù hợp với target đang chọn, rồi mở §Package.dtsx§ từ Solution Explorer. Dùng §obj/Development§ để đọc kết quả build khi cần. Các chỉnh sửa thực hiện trên package nguồn.

## 2. Những điểm đã xác nhận trong package

| Khu vực | Hiện trạng | Việc cần làm |
| --- | --- | --- |
| Kết nối OLE DB | Trỏ cứng tới một máy và instance, dùng §SQLOLEDB.1§. | Tạo một kết nối dùng instance test, đặt tên §CM_DW_Football§ và trỏ cả Execute SQL Task, Lookup, Destination tới kết nối này. |
| Nguồn CSV | Sáu kết nối §FF_*§ trỏ tới §cleaned_*.csv§. Các cột đọc dạng §DT_STR§ rồi qua Data Conversion. §FF_Game§ chỉ khai báo 7 cột. §FF_Time§ khai báo §date, season§. | Dùng sáu tệp §pre_*.csv§. Khai báo lại §FF_Game§ với 14 cột và §FF_Time§ với §date, Time_ID§. Định kiểu ở đầu nguồn cho cả sáu luồng. |
| Control Flow | Có chuỗi §Drop All Tables → Create All Tables → Sequence Container → fact§. Năm chiều cùng nằm trong container, chưa có ràng buộc giữa các chiều. Cả hai tác vụ SQL đều chứa lệnh xóa bảng. §Drop All Tables§ còn gọi §sp_msforeachtable§ để tắt constraint. | Khoanh hai tác vụ DDL vào chế độ dựng lại trên database test. Sửa thứ tự nạp và bật kiểm tra khóa ngoại trong lược đồ mới. |
| Luồng chiều | Các nguồn đều có §RetainNulls = false§. Destination của sáu luồng đang tắt §Keep nulls§. | Giữ §NULL§ từ lúc đọc đến lúc nạp. Sửa biểu thức, cột đích và đường lỗi theo lược đồ mới. |
| Luồng fact | `Lookup_Player → Lookup_Club → Lookup_Competition → Lookup_Game`. Package thực tế nối `dc_competition_id → Competition_ID` ở Lookup Competition. `Time_ID` được tính từ ngày lượt ra sân, cùng các cột dẫn xuất `Goal_Contributions` và `Is_Starter`. | Đưa Lookup Game lên trước Lookup Competition, lấy ngày và giải từ trận rồi thêm Lookup Time. Dùng mã lượt ra sân gốc làm PK. |

## 3. Chuẩn bị kết nối và kiểu cột

1. Tạo database test riêng, ví dụ `DW_Football_Transfermarkt_SSIS_Test`. Dùng DDL hiện hành ở `football/cleaned_data/new_version/schema_warehouse.sql` trong workspace để tạo bảng một lần, bằng SSMS hoặc tác vụ Create All Tables. Nếu partner đã import `DW_Football_Transfermarkt.bacpac`, dùng dữ liệu đó để đối chiếu sau khi nạp thử.
2. Đặt package parameter `InputFolder` trỏ tới `football/cleaned_data/ssis_input`. Ví dụ với `FF_Game`, chọn một file mẫu hợp lệ trong General, sau đó đặt expression cho `ConnectionString` là `@[$Package::InputFolder] + "\\pre_games.csv"`. Áp dụng tương tự cho năm kết nối còn lại và đặt `DelayValidation = True` cho kết nối có đường dẫn động.
3. Trong mỗi Flat File Connection Manager, chọn General với `Delimited`, UTF-8 `65001`, text qualifier là dấu ngoặc kép và tên cột ở dòng đầu. Bỏ chọn hộp `Unicode` để chọn code page UTF-8. Trong Columns, chọn dấu phẩy cho cột và `{CR}{LF}` cho dòng.
4. **Định kiểu trong Advanced trước Preview và trước khi nối downstream.** Với `FF_Game` và `FF_Time`, cập nhật danh sách và thứ tự cột từ header mới rồi đặt kiểu. Nếu metadata vẫn giữ header cũ, tạo lại Flat File Connection Manager hoặc Flat File Source tương ứng và gán lại kết nối.
5. Kiểm tra Preview với đủ cột, tên có dấu, ô trống và ngày. Mở Flat File Source Editor, đồng bộ metadata, bật `Retain null values` và đặt `Error`, `Truncation` thành `Redirect row`. Nối nhánh lỗi sang đích ghi nguồn, khóa hoặc dòng thô, `ErrorCode` và `ErrorColumn`.
6. Tháo `Data Conversion` sau khi xác nhận metadata đầu nguồn. Nối lại từng thành phần và chọn lại cột trong Conditional Split, Sort, Derived Column, Lookup và Destination. Giữ tên cột CSV ở đầu ra và dùng `Keep nulls` cùng `Check constraints` ở các điểm nạp.

[Microsoft Learn về Flat File Connection Manager](https://learn.microsoft.com/en-us/sql/integration-services/connection-manager/flat-file-connection-manager)

| Connection Manager | CSV | Kiểu đầu nguồn cần kiểm tra |
| --- | --- | --- |
| `FF_Competition` | `pre_competitions.csv`, 4 cột | `competition_id` và `type` dùng `DT_WSTR(100)`. `name`, `country_name` dùng `DT_WSTR(200)`. |
| `FF_Club` | `pre_clubs.csv`, 6 cột | `club_id`, `stadium_seats` và `squad_size` dùng `DT_I4`. `name`, `stadium_name`, `coach_name` dùng `DT_WSTR(200)`. `coach_name` ngoài ánh xạ đích. |
| `FF_Player` | `pre_players.csv`, 8 cột | `player_id` và `height_in_cm` dùng `DT_I4`. `date_of_birth` dùng `DT_DBTIMESTAMP` vì CSV có phần giờ. Tên và quốc tịch dùng `DT_WSTR(200)`, vị trí và chân thuận dùng `DT_WSTR(100)`. |
| `FF_Game` | `pre_games.csv`, 14 cột | `game_id`, hai mã đội, hai tỷ số dùng `DT_I4`. `date` dùng `DT_DBDATE`. `season` dùng `DT_WSTR(9)` cho `2022/2023` hoặc `2023/2024`. `competition_id` và `round` dùng `DT_WSTR(100)`. Tên đội, sân và HLV dùng `DT_WSTR(200)`. |
| `FF_Time` | `pre_time.csv`, 2 cột | `date` dùng `DT_DBDATE`. `Time_ID` dùng `DT_I4`. |
| `FF_Appearances` | `pre_appearances.csv`, 11 cột | `appearance_id` và `competition_id` dùng `DT_WSTR(100)`. `date` dùng `DT_DBDATE`. Các mã số và năm độ đo dùng `DT_I4`. |

Giữ kiểu và độ rộng `competition_id` nhất quán ở nguồn, Lookup và cột `NVARCHAR(100)`. Max length đo được là 3–4 ký tự, tùy tệp. `appearance_id` dài tối đa 15 ký tự và nạp vào `Appearance_ID NVARCHAR(100)`. Tên CLB dài tối đa 55 ký tự. Tên sân dài tối đa 50 ký tự hoặc 54 byte UTF-8.

## 4. Chỉnh Control Flow trước khi chạy

1. Mặc định chuyển vào nhánh nạp giữ dữ liệu. Có thể thêm tham số Boolean `RebuildWarehouse` mặc định `False` để chỉ kích hoạt hai tác vụ DDL khi chủ động dựng lại trên database test.
2. Tách chức năng hai Execute SQL Task. `Drop All Tables` chỉ chạy trong chế độ dựng lại và xóa theo thứ tự fact → `DIM_Game` → các chiều còn lại, dùng `DROP TABLE IF EXISTS`. Bỏ `sp_msforeachtable`. `Create All Tables` chỉ chạy DDL hiện hành và tạo bảng theo thứ tự khóa ngoại. Trên database test trống, bắt đầu trực tiếp từ bước tạo bảng.
3. Đổi tên container thành `Load Dimensions`. Chạy `DIM_Club → DIM_Club_Supplement → DIM_Game` và `DIM_Competition → DIM_Game`. Cả hai đường đến `DIM_Game` dùng `Success` và `Logical AND`. `DIM_Player`, `DIM_Time` có thể chạy độc lập trong container.
4. Nối đầu ra `Success` của cả `Load Dimensions` sang `FACT_Player_Match_Perf`. Kiểm tra trong Progress hoặc Execution Results rằng fact chạy sau khi tất cả các chiều đã nạp.

## 5. Chỉnh từng Data Flow và kiểm tra tại chỗ

| Thứ tự làm | Thay đổi trong Designer | Mốc khi chạy thử |
| --- | --- | ---: |
| 1. `DIM_Competition` | Kiểm tra mã giải có giá trị. Cho phép thiếu `country_name`. Ánh xạ bốn cột và giữ mã dạng Unicode. | 13 giải |
| 2. `DIM_Club` và `DIM_Club_Supplement` | Ánh xạ 5 cột hồ sơ. Sau khi nạp hồ sơ chuẩn, chạy một task riêng để hợp nhất mã và tên đội nhà/đội khách từ `pre_games.csv`, giữ một hồ sơ cho mỗi mã, rồi dùng Lookup No Match vào `DIM_Club` để bổ sung. Ưu tiên tên có dữ liệu và bản ghi trận gần nhất. Thuộc tính sân và quy mô của dòng bổ sung giữ `NULL`. | 247 + 25 = 272 CLB |
| 3. `DIM_Player` | Bỏ biểu thức `Age`, dùng biểu thức SSIS `(DT_DBDATE)date_of_birth` để lấy phần ngày trong Derived Column. Ánh xạ 8 cột và giữ `NULL` cho ngày sinh hoặc chiều cao thiếu. | 7.069 cầu thủ |
| 4. `DIM_Time` | Kiểm tra `Time_ID` khớp với ngày, gộp cặp `date, Time_ID` lặp rồi tạo thuộc tính lịch. Thứ Hai là 1, cuối tuần là 6 hoặc 7. Ánh xạ 8 cột SQL. Hai khóa quý/tháng theo năm được tạo trong DSV của SSAS. | 488 ngày từ 7.280 dòng |
| 5. `DIM_Game` | Kiểm tra trường bắt buộc và hai đội khác nhau. Dùng ba Lookup kiểm tra mã giải, đội nhà, đội khách. Ánh xạ `season` vào `NVARCHAR(9)`, ngày vào `DATE`, và đủ 12 cột đích. Hai cột tên đội dùng cho task bổ sung CLB. | 7.280 trận |
| 6. `FACT_Player_Match_Perf` | Kiểm tra khóa bắt buộc và độ đo không âm. Gộp bản ghi giống hoàn toàn, chuyển nhóm có cùng `appearance_id` nhưng khác nội dung sang rà soát. Đấu lại các Lookup theo thứ tự dưới đây rồi ánh xạ 13 cột. | 210.747 lượt ra sân |

Sau Sort, khi xử lý nhóm cùng khóa, giữ riêng dòng lặp hoàn toàn và nhóm cùng khóa nhưng khác nội dung. Với Script Component gom theo thứ tự, xử lý cả nhóm cuối khi luồng kết thúc.

Luồng fact dùng các phép nối sau:

| Lookup | Cột đầu vào | Cột tra cứu và dữ liệu lấy thêm |
| --- | --- | --- |
| Player | `player_id` | `DIM_Player.Player_ID` |
| Club | `player_club_id` | `DIM_Club.Club_ID` |
| Game | `game_id` | `DIM_Game.Game_ID`. Lấy mã giải, ngày, mùa và hai mã đội của trận. |
| Competition | Mã giải từ Lookup Game | `DIM_Competition.Competition_ID` |
| Time | Ngày từ Lookup Game | `DIM_Time.Full_Date`. Lấy `Time_ID`. |

Chuyển `No Match Output` của từng Lookup sang nhánh ghi lỗi. Ghi riêng các ca ngày hoặc giải từ CSV lượt ra sân lệch với thông tin của trận. Tính đối thủ và cờ sân nhà dựa trên hai đội trong trận. Nếu CLB cầu thủ không thuộc cặp đội, giữ hai giá trị dẫn xuất là `NULL` và ghi đối soát. Ánh xạ `appearance_id` trực tiếp sang PK `Appearance_ID`. Rà lại các cột dẫn xuất đã bỏ và các cột đích trước Build.

## 6. Điều kiện hoàn tất

- [ ] Build thành công với target SSIS đã chọn. Các luồng xác nhận metadata, không còn tham chiếu `dc_*`, lệch số cột hoặc lỗi Unicode.
- [ ] Chạy từng chiều trên database test để xác nhận luồng. Sau đó dùng database test trống hoặc chế độ dựng lại để kiểm tra toàn bộ package từ đầu. Đối chiếu số dòng bảng đích, số dòng lỗi, số dòng trùng đã gộp và số dòng đưa sang rà soát.
- [ ] Kiểm tra `DIM_Game` có 3.691 trận mùa `2022/2023` và 3.589 trận mùa `2023/2024`. Kiểm tra `DIM_Time` có 488 ngày và `Appearance_ID` có 210.747 mã duy nhất.
- [ ] Đối soát fact theo giải và mùa. Tổng mốc là 13.562.727 phút, 19.173 bàn, 14.739 kiến tạo, 28.694 thẻ vàng và 827 thẻ đỏ.
- [ ] Chạy lại cùng lô ở chế độ giữ dữ liệu. Chiều tra theo PK để áp dụng chính sách cập nhật. Fact tra theo `Appearance_ID` và chỉ chèn mã chưa có. Đối chiếu lần hai có 0 lượt chèn thêm và tổng độ đo giữ nguyên.

Phần hiện trạng được xác nhận từ XML của solution, project và package nguồn. Các mục chạy thử là tiêu chí nghiệm thu khi thực hiện nâng cấp.
