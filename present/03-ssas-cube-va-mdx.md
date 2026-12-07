# Chương 3 — SSAS Cube và truy vấn MDX

Ôn theo slide 12–23 và mục 3.2–3.7 của báo cáo Word. Khi trả lời một truy vấn, nêu bộ lọc, cấp dữ liệu, phép tính và một dòng dùng để đối soát. Báo cáo dẫn bộ MDX tại commit `72ce524`.

### 1. Tại sao cube cần hai measure group?

**Trả lời miệng.** `DIM Game` đếm mỗi mã trận một lần bằng `Official Match Count`, tổng 7.280 trận. `FACT Player Match Perf` đếm 210.747 lượt và cộng phút, bàn, kiến tạo, thẻ. Dùng fact để đếm trận sẽ chỉ đếm được những trận có lượt ra sân.

**Nếu bị vặn.** Chọn UCOL để demo. Có 282 trận chính thức, 141 mỗi mùa, và không có dòng lượt ra sân cho giải này. Ô trống ở nhóm lượt ra sân thể hiện thiếu dữ liệu chi tiết. **Mở:** mục 3.5.1, 3.6 và slide 13–14.

### 2. Vì sao có bốn vai trò CLB? Điều gì xảy ra nếu lọc một chiều không nối với measure group?

**Trả lời miệng.** Cùng định nghĩa chiều CLB được dùng với bốn vai trò. `DIM Club` và `Opponent Club` mô tả đội của cầu thủ và đối thủ trong lượt ra sân. `Home Club` và `Away Club` dùng mã đội nhà/khách ở cấp trận. Chọn vai trò tùy câu hỏi.

**Nếu bị vặn.** Theo bảng 3.3, `DIM Player` thuộc nhóm lượt ra sân. Kéo Player vào cùng `Official Match Count` chưa tạo ra phép đếm trận của cầu thủ. Chiều không liên quan có thể bị bỏ qua và hiển thị giá trị lặp theo cấu hình cube. Muốn đếm trận cầu thủ thật sự xuất hiện, lấy tập `Game_ID` có fact trong ngữ cảnh cầu thủ. **Mở:** Dimension Usage, mục 3.5.2.

### 3. Vì sao quý và tháng cần khóa ghép? Deploy xong đã có số mới chưa?

**Trả lời miệng.** Quý có khóa `(Year, Quarter)`, tháng có khóa `(Year, Quarter, Month)`. Nhãn Q1 có thể lặp, nhưng khóa vẫn giữ riêng Q1 của từng năm. Deploy đưa định nghĩa cube lên server. Process đọc dữ liệu kho vào phân vùng MOLAP của từng measure group.

**Nếu bị vặn.** Khi SQL mới và cube cũ lệch, xác nhận instance và cơ sở dữ liệu nguồn, phiên bản xử lý các chiều và phân vùng, rồi kiểm số theo mùa. Mốc bàn theo hai mùa là 9.563 và 9.610. **Mở:** mục 3.4.1, 3.5.4 và 3.6.

### 4. Ba màn hình Cube Browser, Excel và MDX khớp nhau đã kiểm chứng kết quả chưa?

**Trả lời miệng.** Browser và PivotTable dùng để kiểm tra trường, bộ lọc, bố cục và cách đọc kết quả. Tùy câu, Pivot có thể dùng kết nối cube hoặc bảng đã xuất từ MDX. Để đối chứng công thức và số liệu, chạy T-SQL trên Database Engine với cùng dữ liệu và đúng cấp tổng hợp.

**Nếu bị vặn.** So khóa từng dòng, số dòng, phép xử lý `NULL`, quy tắc hòa hạng và giá trị trước làm tròn. Ba giao diện có thể dùng chung một kết quả. Tuyên bố “khớp” nên gắn với các lát cắt đã đối soát. **Mở:** mục 3.6–3.7 và slide tổng kết 35.

### 5. Q01 — Hai cầu thủ trùng tên hoặc bằng bàn ở hạng 10 thì sao?

**Trả lời miệng.** Áp lát cắt GB1 và mùa 2023/2024, `TOPCOUNT` trên thành viên `Player_ID` theo Goals rồi hiện tên. Haaland dẫn đầu với 27 bàn, Palmer 22 và Isak 21.

**Nếu bị vặn.** Trùng tên xử lý bằng khóa. Khi bằng bàn qua ranh giới Top 10, xếp thêm theo mã để giữ đúng 10 người và tái lập kết quả, hoặc dùng đồng hạng nếu đề yêu cầu giữ tất cả người bằng điểm. Thống nhất cùng quy tắc trong MDX và SQL. **Mở:** slide 15, mục 3.7.1.

### 6. Q02 — Tại sao lấy Top 10 theo cả năm trước khi mở xuống quý?

**Trả lời miệng.** Câu hỏi theo dõi cùng 10 CLB dẫn đầu năm dương lịch 2023. Q02 trình bày 10 dòng tổng năm và 40 dòng quý. Manchester City có 129 bàn, theo quý là 30 → 37 → 20 → 42.

**Nếu bị vặn.** Nếu chọn Top 10 lại trong từng quý, thành phần CLB có thể đổi, khiến phép so chuỗi của một CLB mất ý nghĩa. QoQ dùng quý liền trước làm mẫu số, ví dụ Q3 của Man City là `(20 − 37) / 37 ≈ −45,95%`. **Mở:** slide 15, mục 3.7.2.

### 7. Q03 — Vì sao 20 đóng góp bị loại và 99 người vượt ngưỡng nói lên điều gì?

**Trả lời miệng.** Yêu cầu là `Goals + Assists > 20` trong mùa 2023/2024. Kết quả có 99 cầu thủ. Harry Kane dẫn đầu 56 đóng góp, gồm 44 bàn và 12 kiến tạo.

**Nếu bị vặn.** Đây là tổng sản lượng. Người chơi nhiều phút có nhiều cơ hội tích lũy. Nếu hỏi hiệu suất, bổ sung `90 × (Goals + Assists) / Minutes Played` và ngưỡng phút tối thiểu. **Mở:** slide 15, mục 3.7.3.

### 8. Q04 — Lợi thế sân nhà 26,31% và STDEV 5,82% có phải cùng một phép tính?

**Trả lời miệng.** Với nhóm giải VĐQG, lợi thế là `(9.961 − 7.886) / 7.886 ≈ 26,31%`. Tỷ lệ cấp cha tính từ hai tổng. STDEV 5,82% là độ lệch chuẩn mẫu của các tỷ lệ lợi thế ở giải con đủ điều kiện, thể hiện mức phân tán. Phút trung bình dùng tổng phút chia tổng lượt.

**Nếu bị vặn.** Để trống tỷ lệ khi mẫu số bằng 0. STDEV cũng để trống khi không đủ hai giải con. So sánh mô tả này chưa kiểm soát khác biệt đội, đối thủ và lịch thi đấu. **Mở:** slide 16, mục 3.7.4.

### 9. Q05 — Chân thuận phải ghi nhiều bàn hơn có phải đá chân phải hiệu quả hơn?

**Trả lời miệng.** Ma trận là tổng bàn theo `Foot` trong hồ sơ cầu thủ và năm `Sub_Position` tấn công. Centre-Forward ghi 5.457 bàn ở nhóm thuận chân phải, 1.114 trái và 273 hai chân. Dữ liệu câu này chưa cho biết chân dùng để dứt điểm từng bàn.

**Nếu bị vặn.** Muốn so hiệu suất, thêm số phút hoặc cơ hội dứt điểm theo nhóm, kiểm độ phủ chân thuận và giữ cùng vị trí. Kiểm tra thứ tự chú giải trước khi đọc một cặp số như Right Winger. **Mở:** slide 16, mục 3.7.5.

### 10. Q06 — Chiều cao trung bình phải tính theo cầu thủ hay lượt ra sân?

**Trả lời miệng.** Chiều cao lấy mỗi cầu thủ hợp lệ một lần. `EXISTING` áp ngữ cảnh nhóm lên tập cầu thủ có chiều cao hợp lệ. Các chỉ số bàn và thẻ tính theo fact. Kết quả thủ môn có chiều cao trung bình 190,53 cm trên 539 cầu thủ hợp lệ.

**Nếu bị vặn.** Trung bình chiều cao sau khi nối fact sẽ tăng trọng số cho người đá nhiều trận. Có thể kiểm SQL bằng cách lấy một dòng trên `Player_ID` trước khi tính AVG. Mẫu số chiều cao và phạm vi cộng bàn, thẻ cần được nêu riêng. **Mở:** slide 16, mục 3.7.6.

### 11. Q07 — Vì sao mẫu số Pareto là 2.233 bàn khi tổng là 2.236?

**Trả lời miệng.** Lát cắt là các giải có quốc gia đăng cai `England`. Pareto xếp hạng theo quốc tịch cầu thủ và chỉ tính mẫu số của quốc tịch hợp lệ. Hạng 17 tích lũy 78,86%. Thêm Ghana ở hạng 18 thành 1.796/2.233 bàn, tức 80,43%.

**Nếu bị vặn.** `TOPPERCENT` chọn theo tỷ trọng bàn thắng tích lũy. Nếu đổi điều kiện quốc tịch hoặc đưa ba bàn thiếu nhãn vào mẫu số, phải tính lại cả tỷ trọng riêng lẫn tích lũy. **Mở:** slide 17, mục 3.7.7.

### 12. Q08 — Ít phút nhất có đồng nghĩa số phút mỗi bàn thấp nhất?

**Trả lời miệng.** Đề lọc cầu thủ có ít nhất 15 bàn rồi lấy 15 người có tổng phút thấp nhất bằng `BOTTOMCOUNT`. Phút mỗi bàn là cột diễn giải. Igor Thiago ít phút nhất với 1.847 phút, còn Michy Batshuayi đạt 86,2 phút/bàn và có hiệu suất cao nhất trong nhóm 15.

**Nếu bị vặn.** Muốn xếp Top 15 theo hiệu suất phải đổi biểu thức xếp hạng sang `Minutes Played / Goals`. Xếp trên giá trị đủ độ chính xác và chỉ làm tròn khi hiển thị. **Mở:** slide 18, mục 3.7.8.

### 13. Q09 — Vì sao dùng giao hai Top 30 và mẫu số nào để tính bàn mỗi trận?

**Trả lời miệng.** Một CLB được giữ khi đứng trong Top 30 theo tổng bàn của cả nhóm ngày thường lẫn nhóm cuối tuần. `INTERSECT` cho 16 CLB. Mẫu số là số `Game_ID` khác nhau có lượt ra sân trong ngữ cảnh CLB và loại ngày. Arsenal có 65/34 ≈ 1,91 bàn/trận vào ngày thường và 134/60 ≈ 2,23 vào cuối tuần.

**Nếu bị vặn.** Chênh lệch quan sát được còn chịu ảnh hưởng của đối thủ, giải đấu và cách xếp lịch. Mẫu 16 đội đã được chọn theo tổng bàn, nên kết quả chỉ mô tả nhóm giao. **Mở:** slide 17, mục 3.7.9.

### 14. Q10 — Khác gì Q02? Vì sao ô tăng trưởng Q1 lại trống?

**Trả lời miệng.** Hai câu giữ cùng Top 10 CLB tính theo năm 2023. Q02 có dòng tổng năm và các dòng quý, còn Q10 bố trí bốn quý thành nhóm cột, mỗi CLB một dòng. Q10 chỉ đối chiếu với quý trước trong cùng năm. Vì vậy Q1 để trống, cả khi có dữ liệu Q4/2022.

**Nếu bị vặn.** Nếu quý trước thiếu hoặc bằng 0 thì tỷ lệ cũng để trống. Với Man City, Q4 tăng `(42 − 20) / 20 = 110%`. Khi hai CLB bằng tổng bàn, báo cáo dùng `Club_ID` để phân định thứ tự. **Mở:** slide 19, mục 3.7.10.

### 15. Q11 — Tại sao tra theo sân thi đấu thực tế và vì sao dùng tỷ số chính thức?

**Trả lời miệng.** Câu hỏi về trận diễn ra ở sân từ 60.000 chỗ. Nhóm nối `DIM_Game.Stadium` với tên sân ở hồ sơ CLB, lấy sức chứa lớn nhất khi có nhiều hồ sơ cùng tên, đếm từng `Game_ID` và cộng bàn chính thức của cả hai đội. Slide ghi 20 sân, 27 tổ hợp sân–CLB chủ nhà, 904 trận và 2.830 bàn.

**Nếu bị vặn.** Đội chủ nhà có thể dùng sân khác và nhiều CLB có thể chung một sân. Phép ghép theo tên có thể bỏ sót bí danh hoặc ghép nhầm tên giống nhau. Đối chiếu các sân không ghép được và nêu giới hạn của việc lấy sức chứa từ hồ sơ hiện có. **Mở:** slide 17, mục 3.7.11.

### 16. Q12 — Nếu hai tháng bằng thẻ thì chọn tháng nào? Trung bình trượt có phải luôn chia 3?

**Trả lời miệng.** Lọc GB1, sân nhà, năm 2023 và HLV hợp lệ. Với mỗi cặp CLB–HLV, chọn tháng có nhiều thẻ vàng nhất. Điểm `Yellow Cards × 12 − Month` ưu tiên tháng sớm hơn khi hòa. `AVG(LASTPERIODS(3, …))` lấy tháng hiện tại và tối đa hai tháng trước, bỏ qua ô trống. Cửa sổ có thể lùi sang cuối 2022.

**Nếu bị vặn.** Phân biệt trung bình tổng thẻ theo tháng với số thẻ mỗi trận. Nếu yêu cầu đúng ba tháng lịch kể cả tháng không có quan sát, phải quy định khi nào điền 0 và dùng lịch liên tục. Mở dòng Aston Villa – Unai Emery với 13 thẻ vàng tháng 12 để giải thích. **Mở:** slide 20, mục 3.7.12.

### 17. Q13 — Đội hình 45 người mà báo cáo đếm 54 cầu thủ đã thi đấu có sai không?

**Trả lời miệng.** `Squad_Size` là thuộc tính hồ sơ CLB. `Active Players Count` đếm `Player_ID` duy nhất có lượt ra sân trong phạm vi hai mùa. Basaksehir có 45 người theo hồ sơ, 54 cầu thủ duy nhất xuất hiện và 1.122 lượt ra sân.

**Nếu bị vặn.** Chuyển nhượng và thay đổi đội hình có thể làm tổng số người từng ra sân vượt quy mô tại một thời điểm. Muốn kiểm trực tiếp một đội hình cụ thể, cần hồ sơ đăng ký theo mùa hoặc ngày hiệu lực. **Mở:** slide 21, mục 3.7.13.

### 18. Q14 — Có thể thay `Goals` bằng `Home_Club_Goals + Away_Club_Goals` không?

**Trả lời miệng.** Q14 xếp trận theo số bàn ghi nhận ở fact lượt ra sân, với mã trận và vòng. Slide cho ba trận dẫn đầu cùng 10 bàn. Tổng tỷ số ở `DIM_Game` là đại lượng chính thức mà Q11 dùng.

**Nếu bị vặn.** Tỷ số và tổng bàn gán cho cầu thủ có thể khác do phản lưới, thiếu lượt ra sân hoặc quy ước xử lý luân lưu. Muốn phân tích chênh lệch, gom fact theo trận rồi ghép với `DIM_Game` để đối soát theo `Game_ID`. **Mở:** slide 22, mục 3.7.14.

### 19. Q15 — Lọc sinh từ 01/01/2004 có đồng nghĩa U21 tại mọi trận không?

**Trả lời miệng.** Câu hỏi quy định mốc ngày sinh cố định, bao gồm người sinh đúng 01/01/2004. Nhóm dùng `Player_ID` để xếp theo tổng bàn trong kho, lọc ngày sinh chuẩn ISO và có lượt ra sân, rồi hiển thị thêm thẻ. Mathys Tel đứng đầu với 14 bàn.

**Nếu bị vặn.** U21 tại ngày thi đấu cần tính tuổi tại từng trận. So chuỗi ngày chỉ đáng tin nếu đã xác thực ngày hợp lệ theo định dạng `YYYY-MM-DD`. Khi dùng SQL, ưu tiên so với ngày có kiểu `DATE`. **Mở:** slide 23, mục 3.7.15.
