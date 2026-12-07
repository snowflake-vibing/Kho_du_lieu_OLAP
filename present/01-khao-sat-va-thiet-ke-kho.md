# Chương 1 — Khảo sát dữ liệu và thiết kế kho

Xem slide 2–7 và mục 1.1–1.3 của báo cáo Word. Phần trả lời dưới đây viết theo cách em có thể nói trực tiếp với cô khi bảo vệ.

### 1. Vì sao nhóm em chọn 5 tệp trong bộ dữ liệu? Năm tệp còn lại dùng để làm gì?

**Trả lời khi bảo vệ.** Dạ cô, nhóm em chọn tệp dựa trên các câu hỏi cần trả lời. Đề tài xem cầu thủ đã thi đấu thế nào theo trận, CLB, giải và thời gian. `appearances.csv` cho em số phút, bàn, kiến tạo và thẻ của từng lượt ra sân. `games.csv` cho em ngày, mùa, vòng, đội nhà, đội khách và tỷ số. Ba tệp `players.csv`, `clubs.csv` và `competitions.csv` bổ sung hồ sơ cầu thủ, CLB và giải đấu. Chiều thời gian được tạo từ ngày thi đấu trong `games.csv`.

**Nếu cô hỏi vì sao bỏ từng tệp.**

- `club_games.csv` mô tả trận từ góc nhìn từng CLB, có thêm thông tin như sơ đồ và vị trí trên bảng xếp hạng. Phần em cần về hai đội và tỷ số đã có trong `games.csv`. Một trận có thể có hai dòng trong `club_games.csv`, nên nếu chỉ nối theo mã trận thì một lượt ra sân có thể bị ghép lặp.
- `game_events.csv` cho biết sự kiện xảy ra ở phút nào, ví dụ bàn thắng, thẻ và thay người. Câu hỏi của em dùng **tổng** bàn và thẻ của mỗi cầu thủ trong trận. Những số đó có sẵn trong `appearances.csv`. Em sẽ cần tệp sự kiện nếu cô yêu cầu phân tích bàn thắng hoặc thay người theo phút.
- `game_lineups.csv` cho biết đội hình xuất phát và danh sách dự bị. Nhóm em phân tích các cầu thủ đã vào sân. Vì vậy em dùng lượt ra sân thực tế, còn câu hỏi ai đá chính hay ai dự bị mà không vào sân cần bổ sung tệp đội hình.
- `player_valuations.csv` theo dõi **giá trị thị trường ước tính** của cầu thủ qua thời gian. Đồ án chưa đặt câu hỏi giá trị cầu thủ thay đổi thế nào theo phong độ.
- `transfers.csv` ghi các vụ chuyển nhượng như ngày, đội đi, đội đến và phí. Muốn biết cầu thủ đại diện CLB nào ở từng trận, em đã có mã đội ngay trong lượt ra sân. Tệp chuyển nhượng sẽ cần nếu cô yêu cầu phân tích chi phí hoặc hiệu suất trước và sau một thương vụ.

**Xem** slide 2 và bảng 1.7.

### 2. Vì sao scope chỉ gồm hai mùa giải và chỉ chọn các giải châu Âu?

**Trả lời khi bảo vệ.** Nhóm em chọn hai mùa liên tiếp, **2022/2023 và 2023/2024**, để có hai mốc so sánh hiệu suất cầu thủ và CLB. Đây là phạm vi nhóm có thể kiểm tra xuyên suốt từ tệp nguồn đến kho, cube và báo biểu. Hai mùa cho nhóm **7.280 trận và 210.747 lượt ra sân**, đồng thời có dữ liệu ở các giai đoạn trước và sau để chia tập khai phá theo thời gian.

Về khu vực, câu hỏi của đề tài tập trung vào bóng đá châu Âu. Em chọn **10 giải vô địch quốc gia và 3 cúp châu Âu** để có cả bối cảnh thi đấu quốc nội lẫn thi đấu cúp giữa các CLB. Khi trả lời từng câu nghiệp vụ, em vẫn lọc đúng giải hoặc loại giải mà cô hỏi.

**Nếu cô hỏi tiếp.** Nếu cô muốn kết luận về xu hướng nhiều năm, em cần thêm mùa. Nếu cô muốn so với ngoài châu Âu, em cần thêm các giải phù hợp và kiểm tra xem cách tổ chức mùa và độ phủ dữ liệu có so sánh được không. Kết quả hiện tại mô tả 13 giải được chọn trong hai mùa. **Xem** mục 1.1.1, bảng 1.6 và mục 5.3.

### 3. Mùa 2023/2024 khác năm 2023 như thế nào trong dữ liệu?

**Trả lời khi bảo vệ.** Dạ cô, `season` trong `games.csv` là **năm bắt đầu mùa**. Giá trị 2022 ứng với mùa 2022/2023, còn 2023 ứng với mùa 2023/2024. Năm dương lịch lấy từ ngày thi đấu. Ví dụ, một trận tháng 3/2024 có mùa là 2023/2024 và năm dương lịch là 2024.

**Nếu cô hỏi tiếp.** Khi cô hỏi ai ghi nhiều bàn nhất ở Ngoại Hạng Anh mùa 2023/2024, em lọc theo `Season`. Khi cô hỏi CLB ghi bao nhiêu bàn theo quý trong năm 2023, em lọc theo `Year = 2023`. Nếu đổi hai bộ lọc cho nhau, trận tháng 3/2024 sẽ bị tính sai phạm vi. **Xem** slide 3, 7 và mục 1.3.

### 4. Vì sao lọc trận trước rồi mới lọc lượt ra sân? Các dòng ngoài phạm vi có phải lỗi ETL?

**Trả lời khi bảo vệ.** Nhóm em xác định phạm vi bằng giải và mùa trong `games.csv`. Sau khi có danh sách 7.280 mã trận, em giữ các lượt trong `appearances.csv` có `game_id` thuộc danh sách đó. Như vậy, khi một trận nằm ngoài phạm vi thì em loại toàn bộ lượt ra sân của trận đó theo cùng một quy tắc.

**Nếu cô hỏi tiếp.** Từ 1.894.350 lượt ban đầu, em giữ 210.747 lượt và loại 1.683.603 lượt theo phạm vi. Nếu một lượt đã qua bộ lọc mà thiếu mã cầu thủ hoặc lỗi lúc ghi vào kho, lúc đó em mới kiểm tra như một vấn đề trong khâu ETL. Hai nhóm cần được đếm riêng để cô đối chiếu số liệu. **Xem** bảng 1.6–1.7.

### 5. Một dòng fact là gì? Cầu thủ đổi CLB giữa mùa được tính thế nào?

**Trả lời khi bảo vệ.** Dạ cô, mỗi dòng fact là **một lượt ra sân của một cầu thủ trong một trận**, nhận diện bằng `Appearance_ID`. `Player_ID` cho em biết đó là cầu thủ nào. `Club_ID` lấy theo đội cầu thủ đại diện tại trận đó. Ví dụ, một cầu thủ ghi hai bàn cho A rồi chuyển sang B và ghi thêm một bàn. Khi cô xem theo cầu thủ, em cộng đủ ba bàn. Khi cô xem theo CLB, em tính hai bàn cho A và một bàn cho B.

**Nếu cô hỏi tiếp.** Nhiều cầu thủ cùng ra sân trong một trận có chung `Game_ID`. Đếm dòng fact cho em số lượt. Muốn đếm số trận có dữ liệu lượt ra sân, em đếm `Game_ID` duy nhất. Khi đếm người hay xếp hạng theo người, em dùng `Player_ID` để tách các cầu thủ trùng tên. **Xem** slide 6 và bảng 1.13.

### 6. Đây là Star Schema hay Snowflake? Vì sao nhóm em dùng khóa tự nhiên?

**Trả lời khi bảo vệ.** Khi nhìn từ fact, cô sẽ thấy các bảng chiều như cầu thủ, CLB, trận và thời gian nối trực tiếp với bảng trung tâm. Đây là phần có cấu trúc hình sao. Trong thiết kế SQL Server, `DIM_Game` còn tham chiếu CLB, giải và ngày, nên có thêm các nhánh snowflake. Nhóm em giữ mã gốc như `Player_ID` và `Game_ID` để có thể theo cùng một cầu thủ hoặc trận từ CSV đến kho và cube.

**Nếu cô hỏi tiếp.** Với một nguồn chính và mã nguồn ổn định, giữ khóa tự nhiên giúp em dễ dò số liệu. Nếu sau này em ghép nhiều nguồn có thể trùng mã, hoặc cần nhiều phiên bản hồ sơ của một thực thể, em sẽ cân nhắc thêm khóa thay thế và quy tắc ánh xạ. **Xem** hình 1.16 và bảng 1.8–1.13.

### 7. Vì sao `DIM_Time` chỉ có 488 ngày dù dữ liệu trải qua hai mùa?

**Trả lời khi bảo vệ.** Dạ cô, **488 là số ngày có ít nhất một trận trong phạm vi**, vì chiều thời gian của đồ án được sinh từ tệp trận. Từ 22/07/2022 đến 02/06/2024 có 682 ngày lịch. Trong 194 ngày còn lại, tệp sau khi lọc không ghi nhận trận nào. Trong `pre_games.csv` có 7.280 trận, nhưng nhiều trận diễn ra cùng ngày. Ví dụ 08/04/2023 có 49 trận. Cả 49 trận cùng dùng `Time_ID = 20230408`, nên chiều thời gian chỉ tạo một dòng cho ngày đó.

**Nếu cô hỏi cách thiết kế lại.** Với báo cáo theo tháng hoặc mùa trên các trận đã thu thập, em dùng 488 ngày này để nhóm số liệu. Nếu cô yêu cầu trục ngày liên tục hoặc tính trung bình trên 7 **ngày lịch** liên tiếp, em sẽ tạo bảng lịch đủ 682 ngày cho khoảng trên và nối trận vào đó. Em chỉ điền 0 khi xác định ngày đó thực sự không có hoạt động trong phạm vi. Trường hợp nguồn chưa thu thập đủ thì giữ trống để người xem biết dữ liệu còn thiếu. **Xem** mục 1.1.3 và bảng 1.12.

### 8. Tại sao báo cáo có cả 7.280 trận và 6.965 trận?

**Trả lời khi bảo vệ.** Dạ cô, **7.280 là số trận có hồ sơ trong kho**, còn **6.965 là số trận có ít nhất một lượt ra sân được ghi nhận**. Em lấy danh sách mã trận trong `pre_games.csv` rồi so với mã có trong `pre_appearances.csv`. Kết quả có 315 trận chưa có lượt ra sân tương ứng, gồm 282 trận UCOL, 29 trận TR1 và 4 trận EL.

**Nếu cô hỏi tiếp.** Một trận thiếu lượt ra sân vẫn có thể có tỷ số. Nếu cô hỏi số trận theo giải hoặc tỷ số chung cuộc, em tra bảng trận. Nếu cô hỏi ai ghi bàn hoặc cầu thủ đá bao nhiêu phút, em chỉ tính từ lượt đã được ghi nhận và nêu phạm vi đó khi đọc kết quả. **Xem** mục 1.1.3, 3.6 và 4.1.1.

### 9. Nếu cô yêu cầu tìm 10 cầu thủ ghi nhiều bàn nhất ở Ngoại Hạng Anh mùa 2023/2024, em dùng những bảng nào?

**Trả lời khi bảo vệ.** Trước hết, em chọn giải Ngoại Hạng Anh bằng `Competition_ID = GB1` và chọn mùa 2023/2024 trong `DIM_Game`. Từ các trận đã chọn, em lấy lượt ra sân trong fact, cộng `Goals` theo `Player_ID`, rồi nối `DIM_Player` để hiển thị tên. Cuối cùng em sắp xếp giảm dần theo tổng bàn và lấy 10 người đầu. Đây là cách thiết kế kho trả lời được Q01.

**Nếu cô hỏi vì sao phải dùng fact.** `DIM_Game` cho em biết tỷ số hai đội, còn fact cho em biết từng bàn được ghi nhận cho cầu thủ nào. Ví dụ, đáp án Q01 có Haaland 27 bàn. Em có thể kiểm lại bằng cách lọc đúng mã của Haaland rồi cộng bàn của từng lượt thuộc GB1 trong mùa đó. **Xem** slide 6, 15 và mục 3.7.1.

### 10. Nếu nạp thêm mùa mới, làm sao giữ đúng thông tin của các mùa cũ?

**Trả lời khi bảo vệ.** Dạ cô, trước hết em phân biệt **dữ liệu đã xảy ra trong trận** với **hồ sơ có thể thay đổi**. Nếu một cầu thủ từng đá cho A rồi chuyển sang B, các lượt cũ vẫn ghi `Club_ID` của A, nên bàn thắng ở trận cũ vẫn thuộc A. Nhưng nếu kho chỉ lưu một `Squad_Size` cho mỗi CLB và em ghi đè 25 thành 30 khi nạp mùa mới, báo cáo lọc mùa cũ cũng có thể hiện 30. Lọc theo ngày trận tự nó chưa khôi phục được giá trị 25 của hồ sơ cũ.

**Nếu cô hỏi cách xử lý.** Nếu em có hồ sơ theo từng thời điểm, em lưu hai phiên bản của CLB, một phiên bản 25 người có hiệu lực đến lúc thay đổi, và một phiên bản 30 người có hiệu lực từ lúc thay đổi. Mỗi lượt sẽ tham chiếu phiên bản ứng với ngày trận. Đó là cách lưu lịch sử chiều kiểu 2, thường gọi là SCD Type 2. Nếu nguồn chỉ cung cấp hồ sơ hiện tại, em ghi rõ `Squad_Size` là số theo bản chụp nguồn và tránh dùng nó để kết luận về quy mô CLB ở các mùa cũ. **Xem** bảng 1.8–1.11 và mục 3.7.13.
