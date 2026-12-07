# Chương 4 — Báo biểu Power BI và Google Data Studio

Ôn theo slide 24–29 và mục 4.1–4.3 của báo cáo Word. Khi demo, xóa lọc, đối chiếu số gốc trên hai công cụ, rồi áp cùng một lát cắt và mở đến cùng cấp.

### 1. Vì sao làm báo biểu từ CSV khi đã có kho SQL và cube?

**Trả lời miệng.** `Football_Report_Data.csv` là bản xuất phẳng 210.747 dòng × 50 cột ở cấp lượt ra sân. Hai công cụ đọc cùng một bản chụp giúp đối chiếu cách phân nhóm, tổng hợp và lọc. Power BI đọc qua Text/CSV và Power Query, còn Data Studio dùng File Upload trong đồ án.

**Nếu bị vặn.** Đây là so sánh cách làm trên cùng nguồn, chưa đo hiệu năng hai nền tảng. CSV cũng cần quy trình cập nhật và kiểm soát phiên bản. Khi cập nhật nguồn, kiểm tra số dòng, số mã lượt duy nhất, số trận, tổng bàn và mã hóa/kiểu ngày. **Mở:** mục 4.1.1, 4.2.1 và slide 29.

### 2. Vì sao chỉ có 6.965 Matches? Tại sao tổng trong Matrix khác tổng các CLB?

**Trả lời miệng.** Matches là `DISTINCTCOUNT(Game_ID)` trong Power BI và `COUNT_DISTINCT(Game_ID)` trong Data Studio. CSV chỉ có những trận xuất hiện trong fact lượt ra sân, nên toàn bộ báo biểu có 6.965 trận. Một trận có dòng thuộc cả hai CLB, vì vậy có thể xuất hiện ở nhiều dòng con. Dòng tổng tính lại trên tập mã trận của ngữ cảnh hiện tại.

**Nếu bị vặn.** Trận A gặp B có thể được đếm một lần ở A và một lần ở B, nhưng tổng của A và B vẫn là một trận duy nhất. Đối chiếu bằng một giải hoặc một mã trận đã biết. Tổng bàn, kiến tạo và thẻ lấy trên các bản ghi lượt ra sân. **Mở:** mục 4.1.2.2, 4.2.2.2, slide 25.

### 3. 490 HLV có phải 490 người khác nhau?

**Trả lời miệng.** Thẻ đếm 490 giá trị tên `Coach_Name` khác nhau theo quy tắc loại tên trống và `Unknown Coach`. Power BI dùng measure với `DISTINCTCOUNTNOBLANK` và điều kiện lọc. Data Studio dùng `COUNT_DISTINCT` trên trường `CASE`.

**Nếu bị vặn.** Tên có thể trùng giữa hai người hoặc được viết khác nhau cho cùng một người. Muốn đếm danh tính HLV, cần mã HLV và bảng ánh xạ bí danh. Nếu giá trị hai công cụ lệch, kiểm tra tên rỗng, khoảng trắng, cách viết và lọc của từng visual. **Mở:** mục 4.1.2.2 và 4.2.2.2.

### 4. 211K lượt có phải 211.000 chính xác? Biểu đồ chân thuận đếm lượt hay người?

**Trả lời miệng.** Thẻ đang rút gọn 210.747 lượt thành 211K và 13.562.727 phút thành 14M. `Appearances = 1` trên mỗi dòng nên biểu đồ chân thuận cộng lượt. Với Defender, ba nhóm chân thuận hợp lệ có 43.965, 25.426 và 1.127 lượt, cộng thành 70.518. Biểu đồ bỏ 152 lượt Defender thiếu chân thuận.

**Nếu bị vặn.** Khi phát biểu về tỷ lệ trong nhóm có chân thuận đã biết, nêu cả tử số và mẫu số. Nếu hỏi số cầu thủ, dùng đếm phân biệt `Player_ID` trong cùng ngữ cảnh. Cụm “25.426 lượt chân trái” trên slide là số đếm. Muốn so tỷ lệ giữa các tuyến phải chia cho tổng tương ứng của từng tuyến. **Mở:** mục 4.1.3.2–4.1.3.3 và slide 26.

### 5. Vì sao cùng một cầu thủ lại hiện hai dòng trong bảng hồ sơ?

**Trả lời miệng.** Bảng phân nhóm theo tên, tuổi và mùa. Tuổi lấy tại trận và đặt làm trường nhóm. Trong mùa 2022/2023, Aaron Appindangoyé có 10 lượt, 600 phút ở tuổi 30, sau đó 8 lượt, 720 phút ở tuổi 31.

**Nếu bị vặn.** Mở các lượt quanh ngày sinh nhật để kiểm. Nếu muốn bảng mỗi cầu thủ một dòng, nhóm theo `Player_ID` và quy định tuổi tại một ngày tham chiếu. Dùng mã khi cần phân biệt người trùng tên. **Mở:** mục 4.1.3.5.

### 6. Tháng 10 cao nhất và tháng 6–7 thấp nhất có chứng minh ảnh hưởng của lịch nghỉ hè?

**Trả lời miệng.** Trong phạm vi hiện có, tháng 10 có 27.327 lượt, tháng 6 có 1.466 và tháng 7 có 957. Lịch mùa giải là một cách giải thích có thể kiểm tra; độ phủ dữ liệu cũng khác nhau vì bộ dữ liệu chỉ bao phủ một phần năm 2022 và 2024.

**Nếu bị vặn.** Đối chiếu cùng giải và cùng các tháng được quan sát qua từng mùa. Đếm số trận hoặc tính lượt trên số trận có dữ liệu để phân biệt tháng ít trận với tháng có ít lượt trên mỗi trận. Cần giữ cùng chỉ số và cấp thời gian khi so ảnh giữa hai công cụ. Ảnh ở mục 4.2.3.4 mô tả phút theo năm, còn cấu hình đối chiếu với slide 26 là lượt theo tháng.

### 7. Slide 27 nói 1,61 và 1,26 bàn/trận. Mẫu số thật sự là gì?

**Trả lời miệng.** Hai thẻ hiện dùng `Average` trên CSV cấp lượt ra sân. Các tỷ số lặp lại ở mọi dòng của trận. Phía nhà là 339.259/210.747 ≈ 1,6098 và phía khách là 266.140/210.747 ≈ 1,2628. Đây là trung bình tỷ số với trọng số bằng số lượt ra sân của mỗi trận.

**Nếu bị vặn.** Nếu mỗi trận có trọng số bằng nhau, lấy một tỷ số cho mỗi `Game_ID` rồi tính trung bình. Trên cùng tập trận của CSV, báo cáo cho xấp xỉ 1,6036 và 1,2613. Đọc chênh lệch như một quan sát mô tả. Để nói về tác động sân nhà, cần kiểm soát thêm đội, đối thủ và bối cảnh. **Mở:** mục 4.1.4.2, 4.1.4.9 và slide 27.

### 8. Khi chọn `Match_Venue = Home`, tại sao thẻ bàn đội khách vẫn có giá trị?

**Trả lời miệng.** `Match_Venue` là vai trò của CLB gắn với lượt ra sân. Trên các dòng còn lại sau lọc, cả `Home_Club_Goals` lẫn `Away_Club_Goals` vẫn mang hai cột của tỷ số trận. Điểm trong scatter dùng hai trung bình này, còn kích thước điểm dùng tổng lượt.

**Nếu bị vặn.** Chọn một giải, đọc tooltip rồi đối soát theo `Game_ID` và vai trò của đội. Ví dụ Bundesliga có X ≈ 1,8431, Y ≈ 1,3672 với 18.938 lượt ở phạm vi toàn bộ dữ liệu. Nếu muốn tỷ số từ góc nhìn một CLB, xác định lại tử số theo vai trò và tính lại ở cấp trận–CLB. **Mở:** mục 4.1.4.1–4.1.4.3.

### 9. HLV đứng đầu với 5 bàn có phải có chiến thuật tốt nhất? Đọc phần trăm donut thế nào?

**Trả lời miệng.** Top 10 xếp theo trung bình tỷ số của phía tương ứng trong dữ liệu đang lọc. Một giá trị cao có thể đến từ rất ít trận. Phần trăm trên donut là tỷ trọng của giá trị trung bình trong tổng các giá trị trung bình được vẽ. So thứ hạng bằng số trung bình và xem thêm số trận của từng HLV.

**Nếu bị vặn.** Để xếp hạng ổn định hơn, tính trên mỗi trận một lần và đặt mức tối thiểu về số trận. So sánh HLV trong cùng giải hoặc bối cảnh tương đương. Một biểu đồ thanh kèm số trận sẽ dễ đọc khi mục tiêu là công bố thứ hạng. **Mở:** mục 4.1.4.4–4.1.4.9.

### 10. Nếu Power BI và Data Studio khác số sau khi lọc thì kiểm tra gì trước?

**Trả lời miệng.** Kiểm cùng bản CSV, cùng kiểu ngày và cùng filter, rồi đối chiếu phép tổng hợp `SUM`, đếm phân biệt và `AVG`. So số ở cùng cấp nhóm trước khi nhìn thứ tự sắp xếp hoặc đơn vị hiển thị. Mốc khi xóa lọc của báo biểu 1 là 6.965 trận, 490 tên HLV hợp lệ, 19.173 bàn và 14.739 kiến tạo.

**Nếu bị vặn.** Kiểm tra tệp upload thêm có làm lặp `Appearance_ID` hay không. Khi lặp toàn bộ một tệp, Matches có thể giữ nguyên trong lúc bàn và phút tăng. Kiểm thêm tương tác giữa slicer và visual, trường nhóm ngày, cách loại `NULL` và cấu hình metric của từng biểu đồ. **Mở:** mục 4.2.1–4.2.4 và slide 28–29.
