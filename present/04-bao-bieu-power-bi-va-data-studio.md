# Chương 4 — Báo biểu Power BI và Google Data Studio

Xem slide 24–29 và mục 4.1–4.3 của báo cáo Word. Khi cô yêu cầu so hai báo biểu, em xóa bộ lọc để đối chiếu số gốc, rồi chọn cùng giải hoặc CLB trên hai công cụ.

### 1. Vì sao dùng CSV cho báo biểu khi đã có kho SQL và cube?

**Trả lời khi bảo vệ.** Dạ cô, em xuất một bản dữ liệu từ kho để Power BI và Data Studio bắt đầu từ cùng đầu vào. Tệp `Football_Report_Data.csv` có 210.747 dòng và 50 cột. Mỗi dòng là một lượt ra sân. Power BI đọc qua Text/CSV và Power Query, còn Data Studio dùng File Upload. Khi số hiển thị lệch, em có thể kiểm bộ lọc và công thức trên cùng dữ liệu.

**Nếu cô hỏi cập nhật khi kho thay đổi thế nào.** Em phải xuất lại tệp và xác nhận hai công cụ đã dùng cùng bản mới. Ví dụ, em so số `Appearance_ID` duy nhất, số mã trận và tổng bàn trước khi xem từng biểu đồ. **Xem** mục 4.1.1, 4.2.1 và slide 29.

### 2. Vì sao báo biểu có 6.965 trận? Vì sao tổng trong Matrix có thể nhỏ hơn cộng các dòng CLB?

**Trả lời khi bảo vệ.** Em đếm `Game_ID` khác nhau trên các lượt ra sân, nên báo biểu có 6.965 trận. Ví dụ trận `3836749` có lượt của SC Heerenveen và Sparta Rotterdam. Khi cô xem theo CLB, trận đó xuất hiện một lần ở mỗi đội. Khi cô xem dòng tổng, em đếm lại mã trận trên cả hai nhóm và chỉ tính trận đó một lần.

**Nếu cô hỏi chỉ số nào cộng được.** Em cộng bàn, kiến tạo hoặc phút trên các lượt thuộc nhóm đang xem. Số trận và số HLV theo tên là phép đếm phân biệt, nên phải tính lại ở từng cấp và theo bộ lọc. Power BI dùng `DISTINCTCOUNT` cho mã trận, còn Data Studio dùng `COUNT_DISTINCT`. **Xem** mục 4.1.1, 4.1.2.2 và slide 25.

### 3. Chỉ số 490 HLV được tính từ đâu? Có phải đúng 490 người khác nhau?

**Trả lời khi bảo vệ.** Với mỗi lượt ra sân, em xem CLB của cầu thủ là đội nhà hay đội khách rồi lấy tên HLV tương ứng ở trận đó. Tên đến từ hai cột `home_club_manager_name` và `away_club_manager_name` trong `games.csv`. Sau khi loại tên trống và `Unknown Coach`, em đếm được **490 giá trị tên khác nhau**. [Tải đúng games.csv bản 679](https://api.kaggle.com/v1/datasets/download/davidcariboo/player-scores/games.csv?datasetVersionNumber=679)

**Nếu cô hỏi vì sao em nói giá trị tên.** Một HLV có thể được viết tên theo nhiều cách và hai HLV có thể trùng tên. Muốn đếm theo người, em cần mã HLV đáng tin cậy hoặc bảng đối chiếu danh tính. Khi cô xem đội đổi HLV giữa mùa, phép tính theo trận có thể nhận ra cả HLV cũ và mới nếu tệp đã ghi đủ tên. **Xem** mục 4.1.2.2 và 4.2.2.2.

### 4. Thẻ 211K có phải đúng 211.000? Biểu đồ chân thuận đang đếm lượt hay đếm người?

**Trả lời khi bảo vệ.** Dạ cô, số gốc là **210.747 lượt**. Thẻ rút gọn thành 211K. Trên biểu đồ chân thuận, em cộng 1 cho mỗi lượt. Ví dụ, một hậu vệ thuận chân trái đá 20 trận sẽ cộng 20 lượt vào nhóm đó. Trong tệp có 25.426 lượt hậu vệ thuận chân trái. Tổng ba nhóm chân thuận đã biết của hậu vệ là 70.518 lượt.

**Nếu cô hỏi mẫu số của tỷ lệ.** Nếu em tính tỷ lệ trong nhóm đã biết chân thuận, em chia `25.426 / 70.518`. Có 152 lượt hậu vệ thiếu thông tin bị loại khỏi biểu đồ này. Nếu cô muốn biết số **người**, em chuyển sang đếm `Player_ID` duy nhất sau khi lọc. **Xem** mục 4.1.3.2–4.1.3.3 và slide 26.

### 5. Vì sao cùng một cầu thủ hiện hai dòng trong bảng hồ sơ?

**Trả lời khi bảo vệ.** Em hiển thị bảng theo tên, tuổi lúc thi đấu và mùa giải. Ví dụ Aaron Appindangoyé mùa 2022/2023 có 10 lượt, 600 phút ở tuổi 30 và 8 lượt, 720 phút ở tuổi 31. Sinh nhật trong mùa làm các lượt rơi vào hai nhóm tuổi.

**Nếu cô muốn mỗi cầu thủ chỉ có một dòng.** Em nhóm theo `Player_ID` để tránh trùng tên, rồi chọn tuổi tại một mốc cố định, chẳng hạn ngày đầu mùa. Số lượt và phút vẫn được cộng cho toàn mùa. **Xem** mục 4.1.3.5.

### 6. Tháng 10 nhiều lượt nhất, tháng 6–7 ít nhất. Có thể kết luận là do nghỉ hè không?

**Trả lời khi bảo vệ.** Tháng 10 có 27.327 lượt, tháng 6 có 1.466 và tháng 7 có 957. Lịch nghỉ hè là một lý do em có thể kiểm tra. Dữ liệu lại chỉ bao phủ một phần năm 2022 và 2024, nên số lượt theo tháng còn phụ thuộc có bao nhiêu tháng cùng tên được thu thập và có bao nhiêu trận trong đó.

**Nếu cô hỏi cách kiểm công bằng hơn.** Em so cùng tháng, cùng giải ở các mùa có đủ dữ liệu, rồi xem số trận và số lượt mỗi trận. Nếu cô đối chiếu hai biểu đồ, em cũng kiểm đúng chỉ số và trục. Hình ở mục 4.2.3.4 hiển thị phút theo năm, còn slide 26 trình bày lượt theo tháng. **Xem** mục 4.1.3 và 4.2.3.4.

### 7. Con số 1,61 bàn sân nhà và 1,26 bàn sân khách đang chia cho số lượt hay số trận?

**Trả lời khi bảo vệ.** Thẻ hiện lấy trung bình trực tiếp trên **210.747 dòng lượt ra sân**. Tỷ số của một trận được lặp ở mọi lượt của trận đó. Ví dụ, trận có 30 lượt được tính trọng số gấp đôi trận có 15 lượt. Vì vậy em tính được khoảng 1,6098 bàn nhà và 1,2628 bàn khách theo cách tính của thẻ.

**Nếu cô yêu cầu trung bình đúng theo trận.** Em giữ một dòng tỷ số cho mỗi `Game_ID`, rồi mới chia cho 6.965 trận. Khi đó kết quả khoảng 1,6036 và 1,2613. Điểm em cần nói rõ là hai con số khác nhau vì một cách đặt trọng số theo lượt, còn cách kia cho mỗi trận trọng số bằng nhau. **Xem** mục 4.1.4.2, 4.1.4.9 và slide 27.

### 8. Khi lọc `Match_Venue = Home`, vì sao thẻ bàn đội khách vẫn có số?

**Trả lời khi bảo vệ.** Với bộ lọc này, em giữ **lượt của cầu thủ đội chủ nhà**. Mỗi dòng được giữ vẫn mang tỷ số đầy đủ. Ví dụ, nếu A thắng B 2–1, một dòng của cầu thủ A vẫn có hai bàn nhà và một bàn khách. Vì vậy hai cột tỷ số đều còn giá trị.

**Nếu cô hỏi biểu đồ phân tán đang phản ánh gì.** Trục ngang và dọc lấy trung bình bàn nhà và bàn khách trên các dòng đang được giữ. Kích thước điểm tính theo số lượt. Em có thể lọc một trận rồi mở dòng dữ liệu để chỉ cho cô sự khác nhau giữa vai trò của cầu thủ và hai cột tỷ số. **Xem** mục 4.1.4.1–4.1.4.3.

### 9. HLV đứng đầu với trung bình 5 bàn có phải giỏi nhất? Phần trăm trên donut được tính thế nào?

**Trả lời khi bảo vệ.** Em xếp hạng theo mức ghi bàn trung bình của đội ở phía nhà hoặc khách. Ví dụ, nếu một HLV mới có một trận và đội ghi năm bàn, trung bình đã là 5. Phần trăm trên donut lấy trung bình của HLV đó chia cho tổng các giá trị trung bình đang vẽ, nên cho biết kích thước lát trên biểu đồ.

**Nếu cô hỏi xếp hạng thế nào để dễ tin hơn.** Em sẽ hiện số trận bên cạnh từng HLV, tính mỗi trận một lần nếu yêu cầu trung bình theo trận, và đặt ngưỡng số trận tối thiểu. Khi hiểu kết quả, em cũng xét đội, đối thủ và giải đấu mà HLV đã gặp. **Xem** mục 4.1.4.4–4.1.4.9.

### 10. Nếu Power BI và Data Studio khác số, em kiểm ở đâu trước?

**Trả lời khi bảo vệ.** Đầu tiên em xóa bộ lọc, so bốn mốc **6.965 trận, 490 tên HLV hợp lệ, 19.173 bàn và 14.739 kiến tạo**. Nếu chúng khớp, em áp lại một bộ lọc tại một thời điểm. Khi lệch ở bước nào, em kiểm hai bên có cùng trường lọc, cùng cấp nhóm và cùng phép tính không.

**Nếu cô cho ví dụ số trận đúng nhưng số bàn bị gấp đôi.** Em sẽ kiểm đầu vào có lặp `Appearance_ID`, chẳng hạn upload cùng một CSV hai lần. Khi đó `COUNT_DISTINCT(Game_ID)` vẫn ra số cũ, còn tổng bàn có thể gấp đôi. Nếu chỉ cách hiển thị khác, em so giá trị gốc thay vì so số đã rút gọn. **Xem** mục 4.2.1–4.2.4 và slide 28–29.
