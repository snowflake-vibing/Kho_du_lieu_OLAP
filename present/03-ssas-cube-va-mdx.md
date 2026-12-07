# Chương 3 — SSAS Cube và truy vấn MDX

Xem slide 12–23 và mục 3.2–3.7 trong báo cáo Word. Khi được hỏi về một truy vấn, nói trước truy vấn đang lấy những dòng nào và đếm cái gì. Sau đó dùng một dòng kết quả để giải thích công thức. Báo cáo dẫn bộ MDX tại commit `72ce524`.

### 1. Vì sao cube cần hai nhóm độ đo?

**Trả lời khi bảo vệ.** Nhóm `DIM Game` có một dòng mỗi trận, dùng để đếm **7.280 trận**. Nhóm `FACT Player Match Perf` có một dòng mỗi cầu thủ ra sân trong một trận, dùng để đếm **210.747 lượt** và cộng bàn, phút, kiến tạo, thẻ. Ví dụ, một trận có 30 lượt ra sân vẫn chỉ đóng góp một trận vào `Official Match Count`.

**Nếu được hỏi tiếp.** Lọc UCOL để thấy vì sao cần hai nhóm. Kho có 282 trận UCOL, mỗi mùa 141 trận, nhưng không có lượt ra sân tương ứng. Nhóm cấp trận vẫn đếm được 282, còn nhóm cấp lượt không cho biết cầu thủ thi đấu bao nhiêu phút ở giải đó. **Xem** mục 3.5.1, 3.6 và slide 13–14.

### 2. Tại sao có bốn vai trò CLB? Nếu chọn chiều không nối với nhóm độ đo thì sao?

**Trả lời khi bảo vệ.** Cùng danh mục CLB được dùng theo bốn cách. Ở cấp lượt, `DIM Club` là đội của cầu thủ, `Opponent Club` là đội đối thủ. Ở cấp trận, `Home Club` và `Away Club` xác định đội nhà và đội khách. Chọn nhầm vai trò có thể đổi đội được tính.

**Nếu được hỏi tiếp.** `DIM Player` nối với nhóm lượt ra sân. Nếu kéo cầu thủ cạnh `Official Match Count`, cube có thể lặp số trận chung theo cấu hình chiều không liên quan. Muốn biết một cầu thủ thật sự ra sân bao nhiêu trận, đếm các `Game_ID` khác nhau trong các lượt của chính cầu thủ đó. **Xem** tab Dimension Usage và mục 3.5.2.

### 3. Vì sao quý và tháng cần khóa ghép? Deploy xong đã có số mới chưa?

**Trả lời khi bảo vệ.** Quý 1/2023 và quý 1/2024 đều có thể hiện nhãn Q1. Khóa `(Year, Quarter)` giữ hai quý thành hai thành viên riêng, tương tự khóa `(Year, Quarter, Month)` cho tháng. Deploy đưa định nghĩa cube lên máy chủ. Process đọc dữ liệu kho và cập nhật các phân vùng MOLAP dùng để truy vấn.

**Nếu được hỏi tiếp.** Khi SQL đã mới nhưng cube còn số cũ, kiểm tra cube trỏ đến cơ sở dữ liệu nào và nhóm độ đo đã được xử lý lại chưa. Sau đó so một vài tổng theo mùa. Hai mốc bàn thắng trong báo cáo là 9.563 và 9.610. **Xem** mục 3.4.1, 3.5.4 và 3.6.

### 4. Cube Browser, Excel và MDX cho cùng số thì đã đủ kiểm chứng chưa?

**Trả lời khi bảo vệ.** Số khớp cho thấy các màn hình đang đọc hoặc trình bày nhất quán ở lát cắt đã kiểm tra. Vì Excel và Browser có thể cùng lấy từ một cube, nhóm cần thêm một truy vấn T-SQL trên kho để đối chứng phép tính.

**Nếu được hỏi tiếp.** Đặt cùng bộ lọc và cùng cấp dữ liệu ở hai bên. Kiểm số dòng, khóa từng dòng và giá trị chưa làm tròn, nhất là ở ranh giới Top N hoặc khi mẫu số bằng 0. Cách này giúp phát hiện cả trường hợp tổng đúng nhưng một nhóm nhỏ bị tính sai. **Xem** mục 3.6–3.7 và slide 35.

### 5. Q01 — Hai cầu thủ trùng tên hoặc cùng số bàn ở hạng 10 thì sao?

**Trả lời khi bảo vệ.** Nhóm lọc Ngoại Hạng Anh (`GB1`) trong mùa 2023/2024 rồi xếp bàn thắng bằng `TOPCOUNT` trên `Player_ID`. Mã giữ hai cầu thủ trùng tên thành hai người riêng biệt. Tên chỉ dùng để đọc kết quả. Trong lát cắt này, Haaland dẫn đầu với 27 bàn, Palmer 22 và Isak 21.

**Nếu được hỏi tiếp.** Hai người bằng bàn ở ranh giới hạng 10 là vấn đề khác với trùng tên. Nếu yêu cầu đúng 10 người, cần thống nhất quy tắc phụ để xếp hạng, chẳng hạn theo mã cầu thủ. Nếu muốn giữ người đồng hạng thì số dòng có thể vượt 10. MDX và SQL đối chứng phải dùng cùng quy tắc. **Xem** slide 15 và mục 3.7.1.

### 6. Q02 — Vì sao cố định Top 10 theo cả năm rồi mới xem từng quý?

**Trả lời khi bảo vệ.** Câu Q02 hỏi 10 CLB ghi nhiều bàn nhất trong cả năm 2023 thay đổi thế nào qua các quý. Nhóm chọn danh sách một lần theo tổng năm, rồi tra bốn quý cho từng CLB. Vì vậy kết quả có 10 dòng tổng năm và 40 dòng quý. Manchester City ghi 129 bàn, lần lượt là 30, 37, 20 và 42 bàn qua bốn quý.

**Nếu được hỏi tiếp.** Nếu chọn lại Top 10 từng quý, CLB có thể xuất hiện ở quý này và biến mất ở quý sau dù vẫn ghi bàn. Với danh sách cố định, có thể tính tăng trưởng của chính CLB. Chẳng hạn Q3 của Man City thay đổi `(20 − 37) / 37 ≈ −45,95%` so với Q2. **Xem** slide 15 và mục 3.7.2.

### 7. Q03 — Vì sao người có đúng 20 đóng góp bị loại? Kết quả nói lên điều gì?

**Trả lời khi bảo vệ.** Điều kiện đề bài là `Goals + Assists > 20` trong mùa 2023/2024, nên bắt đầu nhận từ 21. Có 99 cầu thủ đạt điều kiện. Harry Kane đứng đầu với 56 đóng góp, gồm 44 bàn và 12 kiến tạo.

**Nếu được hỏi tiếp.** Chỉ số này cho biết đóng góp tích lũy. Một cầu thủ đá nhiều phút có thêm cơ hội nâng tổng. Muốn so tốc độ đóng góp, có thể tính `90 × (Goals + Assists) / Minutes Played` và yêu cầu một số phút tối thiểu để tránh xếp hạng cao vì mẫu quá nhỏ. **Xem** slide 15 và mục 3.7.3.

### 8. Q04 — Lợi thế sân nhà 26,31% và STDEV 5,82% khác nhau thế nào?

**Trả lời khi bảo vệ.** Ở nhóm giải VĐQG, đội nhà có 9.961 bàn và đội khách có 7.886 bàn. Lấy chênh lệch chia cho bàn sân khách được `(9.961 − 7.886) / 7.886 ≈ 26,31%`. STDEV 5,82% cho biết các tỷ lệ lợi thế của từng giải con phân tán ra sao. Phút trung bình là tổng phút chia số lượt.

**Nếu được hỏi tiếp.** Tỷ lệ của cả nhóm lấy từ tổng bàn nhà và khách. STDEV lấy từ các tỷ lệ riêng của những giải đủ điều kiện. Nếu bàn sân khách bằng 0 thì tỷ lệ để trống, và nếu có dưới hai giải con đủ điều kiện thì STDEV cũng để trống. Các số này mô tả lát cắt hiện tại, chưa cô lập tác động của sân nhà. **Xem** slide 16 và mục 3.7.4.

### 9. Q05 — Nhóm thuận chân phải ghi nhiều bàn hơn có nghĩa dứt điểm bằng chân phải hiệu quả hơn?

**Trả lời khi bảo vệ.** `Foot` cho biết chân thuận trong hồ sơ cầu thủ. Ví dụ ở vị trí Centre-Forward, nhóm thuận chân phải ghi 5.457 bàn, chân trái 1.114 và thuận cả hai chân 273. Đó là tổng bàn của từng nhóm người. Tệp này chưa ghi cầu thủ dùng chân nào để ghi từng bàn.

**Nếu được hỏi tiếp.** Số bàn còn phụ thuộc nhóm có bao nhiêu cầu thủ và thi đấu bao nhiêu phút. Muốn so về hiệu suất, giữ cùng vị trí, kiểm tra số người thiếu thông tin chân thuận và thêm mẫu số như bàn trên 90 phút hoặc bàn trên số cú sút, nếu có dữ liệu sút. **Xem** slide 16 và mục 3.7.5.

### 10. Q06 — Chiều cao trung bình tính theo cầu thủ hay lượt ra sân?

**Trả lời khi bảo vệ.** Nhóm tính mỗi cầu thủ có chiều cao hợp lệ một lần. Ví dụ 539 thủ môn hợp lệ cao trung bình 190,53 cm. Phần bàn và thẻ lại cộng trên các lượt ra sân. Vì thế số người trong phép tính chiều cao có mẫu số riêng.

**Nếu được hỏi tiếp.** Nếu nối cùng cầu thủ vào 30 lượt rồi để phần mềm tính trung bình từng dòng, chiều cao của người đó sẽ xuất hiện 30 lần. Để kiểm chứng bằng SQL, lấy một dòng theo `Player_ID` trong nhóm cần xem rồi mới dùng `AVG`. Trong MDX, `EXISTING` áp ngữ cảnh hiện tại lên tập cầu thủ có chiều cao hợp lệ. **Xem** slide 16 và mục 3.7.6.

### 11. Q07 — Vì sao Pareto chia cho 2.233 bàn khi tổng lát cắt là 2.236?

**Trả lời khi bảo vệ.** Truy vấn lọc các giải có quốc gia đăng cai là `England`, rồi xếp các nhóm quốc tịch cầu thủ theo bàn thắng. Tỷ trọng được tính trên 2.233 bàn có quốc tịch hợp lệ. Sau 17 nhóm mới đạt 78,86%. Thêm Ghana ở hạng 18 thì tích lũy 1.796 bàn, tương ứng 80,43%.

**Nếu được hỏi tiếp.** Ba bàn còn lại thuộc dòng thiếu nhãn quốc tịch hợp lệ. `TOPPERCENT` chọn đủ nhóm để đạt ngưỡng theo phần đóng góp bàn. Nếu xử lý ba bàn đó bằng một nhóm riêng, phải tính lại mẫu số và tỷ trọng trước khi xác định ranh giới 80%. **Xem** slide 17 và mục 3.7.7.

### 12. Q08 — Cầu thủ đá ít phút nhất có phải là người ghi bàn nhanh nhất?

**Trả lời khi bảo vệ.** Q08 lọc những người có ít nhất 15 bàn, rồi dùng `BOTTOMCOUNT` lấy 15 người có **tổng phút thi đấu thấp nhất**. Igor Thiago đứng đầu tiêu chí tổng phút với 1.847 phút. Michy Batshuayi đạt 86,2 phút/bàn, thấp nhất trong nhóm 15 được chọn.

**Nếu được hỏi tiếp.** Một bảng xếp theo hiệu suất phải dùng `Minutes Played / Goals` làm điều kiện xếp hạng và quy định ngưỡng bàn tối thiểu. Giữ đủ độ chính xác lúc xếp hạng, làm tròn sau khi đã chọn xong các dòng. **Xem** slide 18 và mục 3.7.8.

### 13. Q09 — Vì sao lấy giao hai Top 30? Tính bàn mỗi trận bằng cách nào?

**Trả lời khi bảo vệ.** Nhóm xếp CLB theo tổng bàn vào ngày thường và cuối tuần, mỗi bảng lấy Top 30. `INTERSECT` giữ 16 CLB xuất hiện ở cả hai bảng. Với Arsenal, ngày thường có 65 bàn trong 34 trận có lượt ra sân, khoảng 1,91 bàn/trận. Cuối tuần có 134 bàn trong 60 trận, khoảng 2,23 bàn/trận.

**Nếu được hỏi tiếp.** Mẫu số là số `Game_ID` duy nhất có lượt của CLB ở nhóm ngày tương ứng. Chênh lệch có thể liên quan đến đối thủ, loại giải và lịch đấu. Các số trên mô tả CLB lọt vào cả hai bảng xếp hạng. **Xem** slide 17 và mục 3.7.9.

### 14. Q10 — Khác Q02 ở đâu? Tại sao tăng trưởng Q1 trống?

**Trả lời khi bảo vệ.** Cả hai câu dùng cùng tiêu chí Top 10 CLB theo tổng năm 2023. Q02 hiển thị tổng năm và các quý trên các dòng. Q10 trình bày mỗi CLB một dòng, bốn quý nằm trên các nhóm cột. Q10 so với quý trước **trong cùng năm**, nên Q1 để trống.

**Nếu được hỏi tiếp.** Trường hợp quý trước thiếu hoặc ghi 0 bàn cũng để trống vì mẫu số chưa dùng được. Man City có 20 bàn ở Q3 và 42 bàn ở Q4, nên Q4 tăng `(42 − 20) / 20 = 110%`. Khi tổng bàn năm bằng nhau, xem quy tắc xếp hạng phụ theo `Club_ID` trong mã MDX. **Xem** slide 19 và mục 3.7.10.

### 15. Q11 — Vì sao lấy sân thi đấu thực tế và tỷ số chính thức?

**Trả lời khi bảo vệ.** Đội chủ nhà có thể chơi ở sân khác sân đăng ký. Nhóm lấy `DIM_Game.Stadium` để xác định sân của trận, rồi tra tên sân trong hồ sơ CLB. Nếu nhiều hồ sơ ghi cùng tên sân, câu truy vấn lấy sức chứa lớn nhất. Sau khi giữ sân từ 60.000 chỗ, mỗi trận được đếm một lần và cộng tỷ số chính thức của cả hai đội. Slide ghi 20 sân, 27 cặp sân–CLB chủ nhà, 904 trận và 2.830 bàn.

**Nếu được hỏi tiếp.** Ghép theo tên có thể bỏ sót tên viết khác nhau hoặc ghép nhầm hai sân có tên giống nhau. Kiểm tra danh sách sân không ghép được và cách xử lý sức chứa trước khi kết luận về độ phủ. **Xem** slide 17 và mục 3.7.11.

### 16. Q12 — Tên HLV lấy từ đâu? Nếu hai tháng bằng thẻ thì chọn tháng nào?

**Trả lời khi bảo vệ.** Q12 dùng `home_club_manager_name` trong `games.csv` để biết HLV đội nhà tại từng trận. Cột này và `away_club_manager_name` có sẵn ở cột L và M trong bản Kaggle 679, sau đó được nạp vào `DIM_Game`. Truy vấn lọc sân nhà, Ngoại Hạng Anh và năm 2023, rồi tìm tháng có nhiều thẻ vàng nhất của từng cặp CLB–HLV. Nếu bằng số thẻ, chọn tháng sớm hơn. [Tải đúng tệp games.csv bản 679](https://api.kaggle.com/v1/datasets/download/davidcariboo/player-scores/games.csv?datasetVersionNumber=679)

**Nếu được hỏi tiếp.** Trung bình trượt là trung bình tổng thẻ của tháng đang xét và tối đa hai tháng trước. `AVG(LASTPERIODS(3, …))` bỏ qua ô trống, nên mẫu số có thể dưới 3 và cửa sổ đầu năm có thể lùi sang 2022. Số thẻ mỗi trận sử dụng mẫu số là số trận có lượt ra sân. Có thể mở dòng Aston Villa – Unai Emery, 13 thẻ vàng tháng 12, để minh họa. **Xem** slide 20 và mục 3.7.12.

### 17. Q13 — Vì sao đội hình 45 người mà có 54 cầu thủ từng thi đấu?

**Trả lời khi bảo vệ.** `Squad_Size` mô tả quy mô trong hồ sơ của CLB. `Active Players Count` đếm từng `Player_ID` có lượt ra sân trong hai mùa. Basaksehir có quy mô hồ sơ 45, với 54 cầu thủ từng thi đấu và 1.122 lượt. Nếu có người đến và người rời đi, danh sách tích lũy hai mùa có thể dài hơn đội hình tại một thời điểm.

**Nếu được hỏi tiếp.** Muốn so đúng đội hình của một mùa hoặc một ngày, cần lịch sử đăng ký tại mốc đó. Trong Q13, tiêu chí xếp hạng vẫn là `Squad_Size` của CLB có dữ liệu hợp lệ, còn số người từng ra sân là cột giải thích. **Xem** slide 21 và mục 3.7.13.

### 18. Q14 — Vì sao xếp trận theo bàn ở bảng fact, trong khi Q11 dùng tỷ số chính thức?

**Trả lời khi bảo vệ.** Q14 hỏi trận nào có nhiều bàn ghi nhận trong các lượt ra sân, nên cộng `Goals` theo `Game_ID`. Cả ba trận dẫn đầu đều có 10 bàn theo cách này. Q11 hỏi tỷ số thi đấu của các trận ở sân lớn, nên lấy hai cột tỷ số trong `DIM_Game`.

**Nếu được hỏi tiếp.** Hai số có thể lệch nếu có phản lưới, thiếu lượt ra sân hoặc lấy nhầm tỷ số cộng luân lưu. Để kiểm tra, gom số bàn fact theo từng mã trận rồi ghép với đúng một dòng `DIM_Game`. **Xem** slide 22 và mục 3.7.14.

### 19. Q15 — Sinh từ 01/01/2004 có đồng nghĩa với U21 ở mọi trận?

**Trả lời khi bảo vệ.** Q15 đặt mốc ngày sinh cố định. Cầu thủ sinh đúng 01/01/2004 được tính. Sau khi lọc, nhóm xếp theo tổng bàn trong kho trên `Player_ID` và hiển thị thêm thẻ. Mathys Tel đứng đầu với 14 bàn.

**Nếu được hỏi tiếp.** Nếu giảng viên hỏi U21 ở từng trận, cần tính tuổi tại ngày thi đấu rồi so với giới hạn tuổi. Khi cài đặt điều kiện ngày sinh cố định, ưu tiên so bằng kiểu `DATE`. Nếu so chuỗi ISO trong MDX, cần kiểm tra trước ngày hợp lệ và đúng dạng `YYYY-MM-DD`. **Xem** slide 23 và mục 3.7.15.
