# Chương 1 — Khảo sát dữ liệu và thiết kế kho

Xem slide 2–7 và mục 1.1–1.3 trong báo cáo Word. Khi mở đầu, nêu phạm vi đồ án rồi giải thích khi nào tính theo trận và khi nào tính theo lượt ra sân.

### 1. Bộ dữ liệu có bao nhiêu tệp và vì sao nhóm chọn năm tệp?

**Trả lời khi bảo vệ.** Trong bản dữ liệu được giới thiệu ở slide 2, nguồn Transfermarkt có 10 tệp. Nhóm chọn năm tệp đủ để trả lời các câu hỏi đã đặt ra. `appearances.csv` cho biết ai đã ra sân và thi đấu thế nào. `games.csv` cho biết trận diễn ra khi nào, ở giải nào và tỷ số ra sao. Ba tệp `players.csv`, `clubs.csv` và `competitions.csv` cho biết cầu thủ, CLB và giải đấu là ai. Từ ngày thi đấu, nhóm tạo thêm `pre_time.csv` để phân tích theo lịch.

**Nếu được hỏi tiếp.** Vì không dùng `game_lineups.csv`, nhóm chưa xác định được đầy đủ đội hình xuất phát và các cầu thủ dự bị không vào sân. Vì không dùng `game_events.csv`, nhóm phân tích được tổng bàn và thẻ theo lượt ra sân, còn thời điểm từng sự kiện trong trận nằm ngoài câu hỏi của đồ án. **Xem** slide 2 và bảng 1.7.

### 2. Vì sao scope chỉ gồm hai mùa giải và chỉ chọn các giải châu Âu?

**Trả lời khi bảo vệ.** Nhóm chọn hai mùa liên tiếp, **2022/2023 và 2023/2024**, vì mục tiêu là so sánh hiệu suất cầu thủ và CLB qua các mùa, đồng thời giữ khối lượng dữ liệu đủ gọn để kiểm tra từ CSV đến kho, cube và báo biểu. Một mùa chỉ cho một mốc quan sát theo mùa. Hai mùa cho phép so sánh kỳ trước với kỳ sau và vẫn có dữ liệu để chia huấn luyện–kiểm tra theo thời gian. Sau khi lọc, nhóm còn **7.280 trận và 210.747 lượt ra sân**.

Nhóm tập trung vào các giải châu Âu vì đó là đối tượng của đề tài. **10 giải vô địch quốc gia và 3 cúp châu Âu** cho phép phân tích cả giải quốc nội, chẳng hạn Ngoại Hạng Anh, lẫn các cuộc gặp giữa CLB ở cúp châu Âu. Mỗi câu truy vấn vẫn lọc theo đúng giải hoặc loại giải mà câu hỏi yêu cầu.

**Nếu được hỏi tiếp.** Hai mùa là phạm vi nghiên cứu nhóm chọn, chưa đủ để kết luận về xu hướng dài hạn. Mẫu cũng chỉ gồm 13 giải được chọn. Nếu mở rộng sang mùa khác hoặc khu vực khác, cần kiểm tra độ phủ lượt ra sân, quy ước mùa giải và cách so sánh các giải trước khi gộp kết quả. **Xem** mục 1.1.1, bảng 1.6 và mục 5.3.

### 3. Hai mùa được lưu bằng giá trị nào? Mùa 2023/2024 khác năm 2023 ra sao?

**Trả lời khi bảo vệ.** Trong `games.csv`, `season` là năm bắt đầu mùa. Giá trị `2022` ứng với mùa 2022/2023 và `2023` ứng với mùa 2023/2024. Năm dương lịch lấy từ ngày diễn ra trận. Một trận tháng 3/2024 thuộc mùa 2023/2024, đồng thời thuộc năm dương lịch 2024.

**Nếu được hỏi tiếp.** Q01 tìm vua phá lưới Ngoại Hạng Anh trong mùa 2023/2024, nên dùng `Season`. Q02 và Q10 so bàn thắng theo các quý từ tháng 1 đến tháng 12/2023, nên dùng `Year = 2023`. Đổi nhầm hai bộ lọc sẽ thay đổi tập trận. **Xem** slide 3, 7 và mục 1.3.

### 4. Vì sao lọc trận trước rồi lọc lượt ra sân? Các dòng ngoài phạm vi có phải lỗi ETL?

**Trả lời khi bảo vệ.** Thông tin giải và mùa nằm ở hồ sơ trận. Nhóm lọc `games.csv` trước để xác định 7.280 mã trận hợp lệ, sau đó giữ các dòng `appearances.csv` có `game_id` nằm trong tập đó. Chẳng hạn, nếu một trận nằm ngoài hai mùa khảo sát thì mọi lượt ra sân thuộc trận đó đều được loại theo phạm vi.

**Nếu được hỏi tiếp.** Từ 1.894.350 lượt nguồn còn 210.747 lượt trong phạm vi. 1.683.603 lượt còn lại được loại theo điều kiện nghiên cứu. Với lỗi ETL, cần theo dõi riêng những dòng đã qua lọc nhưng bị lỗi kiểu dữ liệu, thiếu khóa hoặc không ghi được vào kho. **Xem** bảng 1.6–1.7.

### 5. Một dòng fact là gì? Cầu thủ đổi CLB giữa mùa được tính thế nào?

**Trả lời khi bảo vệ.** Mỗi dòng fact là **một cầu thủ ra sân trong một trận**, nhận diện bởi `Appearance_ID`. `Player_ID` cho biết đó là ai, còn `Club_ID` cho biết cầu thủ đại diện đội nào ở chính trận đó. Nếu một cầu thủ đá cho đội A rồi chuyển sang đội B, báo cáo theo cầu thủ cộng được cả hai giai đoạn. Báo cáo theo CLB tính mỗi lượt về đội tương ứng.

**Nếu được hỏi tiếp.** Hai cầu thủ trùng tên vẫn là hai `Player_ID` khác nhau. Nhiều cầu thủ cùng một trận có chung `Game_ID`, nên đếm số dòng cho ra số lượt. Muốn đếm trận có dữ liệu thì đếm `Game_ID` duy nhất. Cộng được bàn, kiến tạo, phút và thẻ trên fact. Tỷ lệ cần tính lại từ tổng tử số và mẫu số của nhóm đang xem. **Xem** slide 6 và bảng 1.13.

### 6. Đây là Star Schema hay Snowflake? Vì sao dùng khóa tự nhiên?

**Trả lời khi bảo vệ.** Nếu nhìn từ fact, các chiều như cầu thủ, CLB, trận và thời gian nối trực tiếp với bảng trung tâm, nên có cấu trúc hình sao. Trong thiết kế SQL Server, `DIM_Game` còn tham chiếu thông tin CLB, giải và ngày, nên lược đồ có các nhánh snowflake. Nhóm dùng mã gốc như `Player_ID` và `Game_ID` để tra cùng một thực thể trong CSV, kho và cube.

**Nếu được hỏi tiếp.** Khóa tự nhiên tiện khi đồ án dùng một nguồn chính và mã nguồn ổn định. Nếu sau này ghép mã của nhiều nguồn hoặc muốn lưu nhiều phiên bản hồ sơ của cùng một CLB, có thể dùng khóa thay thế và ngày hiệu lực để quản lý từng phiên bản. **Xem** hình 1.16 và bảng 1.8–1.13.

### 7. Vì sao `DIM_Time` có 488 ngày dù phạm vi kéo dài hai mùa?

**Trả lời khi bảo vệ.** Chiều hiện tại lưu ngày **có trận trong phạm vi**. `pre_time.csv` theo báo cáo có một dòng mỗi trận, nên hai trận cùng ngày tạo hai dòng đầu vào. Khi nạp chiều, SSIS giữ một dòng cho mỗi `Time_ID` dạng `YYYYMMDD`, kết quả là 488 ngày khác nhau.

**Nếu được hỏi tiếp.** Nếu đề bài yêu cầu hiển thị cả ngày nghỉ hoặc tính một cửa sổ theo lịch liên tục, nhóm cần bảng ngày có đủ ngày trong khoảng khảo sát và quy tắc xử lý kỳ trống. Nhãn mùa vẫn dựa vào hồ sơ trận, vì hai mùa có thể cùng xuất hiện trong một năm dương lịch. **Xem** mục 1.1.3 và bảng 1.12.

### 8. Tại sao báo cáo có cả 7.280 trận và 6.965 trận?

**Trả lời khi bảo vệ.** `DIM_Game` có **7.280 trận** trong phạm vi. Tệp lượt ra sân chỉ có **6.965 mã trận khác nhau**. Phần chênh là 315 trận có hồ sơ trận nhưng thiếu chi tiết cầu thủ ra sân. Đối chiếu hai tệp đầu vào SSIS theo `Game_ID` cho thấy 282 trận UCOL, 29 trận TR1 và 4 trận EL thuộc nhóm này.

**Nếu được hỏi tiếp.** Muốn kiểm tra, lấy các mã trong `pre_games.csv` không tìm thấy trong `pre_appearances.csv` rồi đếm theo giải. Một trận thiếu lượt ra sân vẫn có thể có tỷ số chính thức. Do đó câu hỏi về tỷ số có thể dùng dữ liệu cấp trận, còn số bàn gán cho cầu thủ chỉ tính được từ các lượt hiện có. **Xem** mục 1.1.3, 3.6 và 4.1.1.

### 9. 16 trận luân lưu được xử lý thế nào? Có tính cú sút luân lưu vào tỷ số không?

**Trả lời khi bảo vệ.** Khi phân tích tỷ số thi đấu, nhóm lấy tỷ số sau thời gian thi đấu, kể cả hiệp phụ nếu có, và tách bàn trong loạt luân lưu. Khi đối chiếu 16 mã trận trong bảng hiệu chỉnh, bản `pre_games.csv` ở `football/cleaned_data/ssis_input` giữ tỷ số nguồn như báo cáo Word mô tả. Bản `pre_games.csv` ở `Source/SSIS_Football_TransferMarkt/Input` có đủ 16 tỷ số đã hiệu chỉnh như slide trình bày.

**Nếu được hỏi tiếp.** Ví dụ mã trận `3956719` có cặp tỷ số 6–6 ở tệp nguồn và 2–1 ở bản đã hiệu chỉnh. Khi demo Q11, mở đúng `DIM_Game` mà SSAS sử dụng và kiểm tỷ số của mã trận đó. Kết quả phụ thuộc vào tệp đã nạp. **Xem** slide 5, mục 1.1.3 và 3.7.11.

### 10. Nếu thêm mùa mới, thông tin cầu thủ và CLB có còn đúng theo thời điểm không?

**Trả lời khi bảo vệ.** Fact xác định đội mà cầu thủ thực sự đại diện trong từng trận. Các trường như vị trí, sân đăng ký hay `Squad_Size` mô tả hồ sơ lấy từ bản dữ liệu nguồn. Ví dụ, một CLB có quy mô 25 người ở bản hồ sơ hiện tại có thể đã đăng ký số lượng khác ở mùa trước.

**Nếu được hỏi tiếp.** Với thuộc tính thay đổi theo thời gian, cần lưu các bản hồ sơ có ngày hiệu lực rồi nối theo ngày thi đấu. Tên sân thực tế vẫn nên lấy từ trận, vì đội có thể thi đấu ở sân khác sân đăng ký. **Xem** bảng 1.8–1.11 và mục 3.7.11.
