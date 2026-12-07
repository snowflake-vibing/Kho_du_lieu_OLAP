# Chương 4 — Báo biểu Power BI và Google Data Studio

Xem slide 24–29 và mục 4.1–4.3 trong báo cáo Word. Khi demo, bắt đầu ở trạng thái chưa lọc để so các số gốc. Sau đó chọn cùng một giải hoặc CLB trên hai công cụ và mở đến cùng cấp.

### 1. Vì sao làm báo biểu từ CSV khi đã có kho SQL và cube?

**Trả lời khi bảo vệ.** Nhóm xuất `Football_Report_Data.csv` từ kho để hai công cụ dùng cùng một bản dữ liệu. Tệp có 210.747 dòng và 50 cột, mỗi dòng là một lượt ra sân. Power BI đọc qua Text/CSV và Power Query, còn Data Studio dùng File Upload. Cùng đầu vào thì dễ kiểm xem sự khác biệt có đến từ bộ lọc, cách đếm hay cách trình bày.

**Nếu được hỏi tiếp.** CSV là bản chụp của một lần xuất. Khi dữ liệu kho thay đổi, cần xuất lại rồi xác nhận hai công cụ đang đọc cùng bản. Có thể đối chiếu số dòng, số `Appearance_ID` duy nhất, số trận và tổng bàn. Việc chọn cùng tệp giúp kiểm tính nhất quán của báo biểu. Đồ án chưa đo tốc độ hay khả năng mở rộng của hai công cụ. **Xem** mục 4.1.1, 4.2.1 và slide 29.

### 2. Vì sao báo biểu chỉ có 6.965 trận? Tại sao tổng trong Matrix khác cộng các dòng CLB?

**Trả lời khi bảo vệ.** Tệp báo biểu chỉ chứa các trận có lượt ra sân, nên đếm `Game_ID` duy nhất được 6.965. Power BI dùng `DISTINCTCOUNT` và Data Studio dùng `COUNT_DISTINCT`. Ví dụ A đá với B, trận đó xuất hiện một lần ở dòng CLB A và một lần ở dòng CLB B. Dòng tổng đếm lại trên tập mã trận chung, nên trận đó chỉ được tính một lần.

**Nếu được hỏi tiếp.** Chọn một mã trận làm ví dụ và mở các dòng của hai đội để thấy số đếm khác nhau. Bàn, kiến tạo và thẻ dùng phép cộng trên các dòng lượt ra sân. Số trận và số HLV theo tên cần tính lại khi đổi bộ lọc hoặc cấp phân nhóm. **Xem** mục 4.1.2.2, 4.2.2.2 và slide 25.

### 3. Chỉ số 490 HLV được tính từ đâu? Có phải đúng 490 người khác nhau?

**Trả lời khi bảo vệ.** Với mỗi lượt ra sân, SQL xem cầu thủ thuộc đội nhà hay đội khách rồi lấy tên HLV tương ứng từ hồ sơ trận. Nguồn là hai cột `home_club_manager_name` và `away_club_manager_name` trong `games.csv`. Hai công cụ đếm **490 giá trị tên** khác nhau sau khi bỏ tên trống và `Unknown Coach`. [Tải tệp games.csv bản 679](https://api.kaggle.com/v1/datasets/download/davidcariboo/player-scores/games.csv?datasetVersionNumber=679)

**Nếu được hỏi tiếp.** Một người có thể có nhiều cách viết tên và hai người có thể trùng tên. Muốn đếm người chính xác cần mã HLV hoặc bảng đối chiếu danh tính. Nếu hai công cụ lệch số, hãy kiểm tra cách xử lý chuỗi rỗng, khoảng trắng và bộ lọc hiện tại. **Xem** mục 4.1.2.2 và 4.2.2.2.

### 4. Thẻ 211K có phải đúng 211.000? Biểu đồ chân thuận đang đếm lượt hay đếm người?

**Trả lời khi bảo vệ.** 211K là cách hiển thị rút gọn của 210.747 lượt. Tương tự, 14M là cách rút gọn của 13.562.727 phút. Vì mỗi dòng có `Appearances = 1`, biểu đồ theo chân thuận đang cộng lượt. Hậu vệ có 43.965 lượt thuận chân phải, 25.426 chân trái và 1.127 thuận hai chân. Cộng lại được 70.518 lượt có chân thuận hợp lệ, sau khi 152 lượt thiếu thông tin bị loại khỏi biểu đồ.

**Nếu được hỏi tiếp.** Muốn nói về tỷ lệ thuận chân trái trong nhóm có dữ liệu, lấy `25.426 / 70.518`. Muốn đếm bao nhiêu hậu vệ thuận chân trái, đếm `Player_ID` duy nhất trong nhóm đó. Nếu so với các tuyến khác, mỗi tuyến có mẫu số riêng. **Xem** mục 4.1.3.2–4.1.3.3 và slide 26.

### 5. Vì sao bảng hồ sơ hiển thị cùng một cầu thủ ở hai dòng?

**Trả lời khi bảo vệ.** Bảng đang nhóm theo tên, tuổi tại thời điểm thi đấu và mùa giải. Ví dụ Aaron Appindangoyé có 10 lượt và 600 phút lúc 30 tuổi, rồi 8 lượt và 720 phút lúc 31 tuổi trong mùa 2022/2023. Sinh nhật trong mùa làm hai nhóm tuổi xuất hiện.

**Nếu được hỏi tiếp.** Mở các lượt quanh ngày sinh nhật để đối chiếu tuổi. Nếu yêu cầu mỗi cầu thủ một dòng, nhóm theo `Player_ID` và chọn một mốc tuổi cố định, chẳng hạn ngày đầu mùa, rồi cộng toàn bộ lượt của người đó. **Xem** mục 4.1.3.5.

### 6. Tháng 10 nhiều lượt nhất, tháng 6–7 ít nhất. Có thể kết luận do nghỉ hè không?

**Trả lời khi bảo vệ.** Báo biểu ghi 27.327 lượt vào tháng 10, 1.466 ở tháng 6 và 957 ở tháng 7. Lịch nghỉ hè có thể góp phần tạo chênh lệch, nhưng phạm vi thu thập cũng ảnh hưởng vì dữ liệu chỉ có một phần năm 2022 và 2024.

**Nếu được hỏi tiếp.** So cùng tháng của hai mùa trong cùng giải và xem có bao nhiêu trận. Tỷ số lượt ra sân trên số trận có dữ liệu giúp phân biệt tháng ít trận với tháng có ít lượt mỗi trận. Khi so Power BI với Data Studio, đọc tiêu đề và trục trước. Hình ở mục 4.2.3.4 dùng phút theo năm, còn slide 26 nói về lượt theo tháng. **Xem** mục 4.1.3 và 4.2.3.4.

### 7. Slide ghi 1,61 và 1,26 bàn/trận. Thẻ đang chia cho số trận hay số lượt?

**Trả lời khi bảo vệ.** Thẻ hiện lấy trung bình trực tiếp trên tệp cấp lượt ra sân. Một trận xuất hiện bao nhiêu lượt thì tỷ số của nó xuất hiện bấy nhiêu dòng. Với đội nhà, phép tính là `339.259 / 210.747 ≈ 1,6098`. Với đội khách, phép tính là `266.140 / 210.747 ≈ 1,2628`. Trận có nhiều dòng lượt sẽ có trọng số lớn hơn.

**Nếu được hỏi tiếp.** Nếu muốn tính mỗi trận một lần, gom theo `Game_ID` trước rồi lấy trung bình. Báo cáo Word ghi cách đó cho khoảng 1,6036 và 1,2613 với cùng tập trận. Dù dùng phép nào, nên ghi rõ mẫu số và đọc chênh lệch như kết quả mô tả của dữ liệu quan sát. **Xem** mục 4.1.4.2, 4.1.4.9 và slide 27.

### 8. Lọc `Match_Venue = Home` thì sao thẻ bàn đội khách vẫn có số?

**Trả lời khi bảo vệ.** Bộ lọc giữ lại lượt ra sân của các cầu thủ thuộc đội chủ nhà. Mỗi dòng được giữ vẫn mang tỷ số của cả hai đội. Ví dụ trận A thắng B 2–1, dòng của cầu thủ A vẫn có 2 bàn nhà và 1 bàn khách.

**Nếu được hỏi tiếp.** Hai trục của biểu đồ phân tán lấy trung bình bàn nhà và khách của các dòng sau lọc. Kích thước điểm lấy số lượt. Có thể chọn một trận hoặc một giải rồi mở các dòng bên dưới để xem bộ lọc giữ lại những gì trước khi đọc điểm. **Xem** mục 4.1.4.1–4.1.4.3.

### 9. HLV đứng đầu với trung bình 5 bàn có phải là HLV giỏi nhất? Phần trăm donut có nghĩa gì?

**Trả lời khi bảo vệ.** Bảng Top 10 xếp theo trung bình số bàn của đội ở phía nhà hoặc phía khách. Nếu một HLV chỉ có một trận và đội ghi năm bàn, trung bình đã là 5. Phần trăm trên donut lấy trung bình của một HLV chia cho tổng các giá trị trung bình được vẽ, chỉ phản ánh kích thước lát trong biểu đồ.

**Nếu được hỏi tiếp.** Hãy công bố cả số trận mỗi HLV và dùng một ngưỡng số trận tối thiểu nếu muốn xếp hạng ổn định hơn. So trong những giải có bối cảnh gần nhau, và lấy mỗi trận một lần nếu cần trung bình theo trận. **Xem** mục 4.1.4.4–4.1.4.9.

### 10. Nếu Power BI và Data Studio khác số sau khi lọc thì kiểm tra ở đâu?

**Trả lời khi bảo vệ.** Đầu tiên, xóa lọc rồi so bốn mốc 6.965 trận, 490 tên HLV hợp lệ, 19.173 bàn và 14.739 kiến tạo. Kế đó, áp cùng một bộ lọc trên hai công cụ, mở cùng cấp nhóm và kiểm xem mỗi thẻ đang cộng, đếm phân biệt hay lấy trung bình.

**Nếu được hỏi tiếp.** Kiểm tra tệp đã upload có lặp `Appearance_ID` không. Nếu tải cùng tệp hai lần, số trận đếm phân biệt có thể giữ nguyên trong khi tổng bàn và phút tăng. Cũng cần xem bộ lọc có ảnh hưởng đến cùng visual hay không, kiểu ngày có giống nhau không, và số đang được rút gọn hay hiển thị đầy đủ. **Xem** mục 4.2.1–4.2.4 và slide 28–29.
