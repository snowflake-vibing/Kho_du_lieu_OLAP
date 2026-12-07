# Chương 3 — SSAS Cube và truy vấn MDX

Xem slide 12–23 và mục 3.2–3.7 của báo cáo Word. Khi cô hỏi về một truy vấn, em nói rõ đang lọc dữ liệu nào, đếm theo trận hay theo lượt, rồi dùng một dòng kết quả để giải thích.

### 1. Vì sao em tạo hai nhóm độ đo trong cube?

**Trả lời khi bảo vệ.** Dạ cô, vì em cần đếm hai thứ khác nhau. Nhóm `DIM Game` có một dòng mỗi trận nên đếm được **7.280 trận**. Nhóm `FACT Player Match Perf` có một dòng mỗi lượt ra sân nên đếm được **210.747 lượt** và cộng được bàn, kiến tạo, phút, thẻ. Ví dụ, một trận có 30 lượt ra sân vẫn chỉ đóng góp một trận vào `Official Match Count`.

**Nếu cô yêu cầu chứng minh.** Em lọc giải UCOL. Cube đếm được 282 trận, mỗi mùa 141 trận, vì hồ sơ trận có trong kho. Phần lượt ra sân không có dữ liệu tương ứng. Vì vậy em có thể báo số trận của giải nhưng chưa tính được phút của từng cầu thủ ở các trận đó. **Xem** mục 3.5.1, 3.6 và slide 13–14.

### 2. Vì sao cùng một CLB xuất hiện dưới bốn vai trò?

**Trả lời khi bảo vệ.** Em tái sử dụng cùng danh mục CLB, nhưng mỗi vai trò trả lời một câu hỏi khác nhau. Giả sử A là chủ nhà và một cầu thủ của B vào sân. Ở cấp trận, `Home Club` là A, `Away Club` là B. Ở cấp lượt của cầu thủ đó, `DIM Club` là B, còn `Opponent Club` là A.

**Nếu cô hỏi chọn nhầm chiều thì sao.** Em mở tab Dimension Usage để xem độ đo nối với chiều nào. Ví dụ, kéo tên cầu thủ cạnh `Official Match Count` có thể cho số chung lặp lại vì nhóm cấp trận không nối trực tiếp với `DIM Player`. Muốn đếm số trận cầu thủ đã đá, em đếm `Game_ID` duy nhất từ các lượt của cầu thủ đó. **Xem** bảng 3.3 và mục 3.5.2.

### 3. Vì sao quý và tháng cần khóa ghép? Deploy xong đã có dữ liệu mới chưa?

**Trả lời khi bảo vệ.** Quý 1/2023 và quý 1/2024 cùng có nhãn Q1. Nếu chỉ dùng số 1 làm khóa thì em mất thông tin năm. Vì vậy em dùng `(Year, Quarter)` cho quý và `(Year, Quarter, Month)` cho tháng. Với cube, Deploy đưa định nghĩa lên máy chủ. Process mới đọc số liệu từ kho và cập nhật dữ liệu dùng để truy vấn.

**Nếu cô hỏi làm sao biết cube đã cập nhật.** Em kiểm tra cube đang trỏ vào đúng kho và các nhóm độ đo đã được Process chưa. Sau đó em đối chiếu một số mốc theo mùa, chẳng hạn 9.563 và 9.610 bàn của hai mùa trong báo cáo. **Xem** mục 3.4.1, 3.5.4 và 3.6.

### 4. Cube Browser, Excel và MDX cho cùng số thì đã đủ để tin kết quả chưa?

**Trả lời khi bảo vệ.** Dạ cô, số khớp cho thấy các màn hình đang trình bày nhất quán. Vì Browser và Excel có thể cùng đọc một cube, cả hai vẫn có thể lặp lại cùng một lỗi. Em chạy thêm T-SQL trực tiếp trên kho với cùng điều kiện lọc để kiểm phép tính độc lập với phần trình bày.

**Nếu cô hỏi em so những gì.** Ví dụ với Top 10, em đối chiếu từng mã cầu thủ và số bàn. Em kiểm cả người đứng sát hạng 10, cách xử lý đồng hạng và giá trị trước khi làm tròn. So từng dòng giúp phát hiện trường hợp tổng bàn đúng nhưng bàn bị gán nhầm giữa hai người. **Xem** mục 3.6–3.7 và slide 35.

### 5. Q01 — Hai cầu thủ trùng tên hoặc cùng số bàn ở hạng 10 thì xử lý thế nào?

**Trả lời khi bảo vệ.** Em lọc Ngoại Hạng Anh (`GB1`) và mùa 2023/2024 rồi dùng `TOPCOUNT` xếp theo số bàn trên `Player_ID`. Mỗi cầu thủ có mã riêng nên trùng tên vẫn được tách. Kết quả minh họa là Haaland 27 bàn, Palmer 22 và Isak 21.

**Nếu cô hỏi về đồng hạng ở vị trí cuối.** Trong truy vấn được trình bày, `TOPCOUNT` lấy 10 cầu thủ theo bàn. Nếu cô yêu cầu đúng 10 người và kết quả lặp lại ổn định khi bằng bàn, em bổ sung tiêu chí phụ như mã cầu thủ ở cả MDX và SQL đối chứng. Nếu quy định giữ tất cả người đồng hạng, số dòng có thể vượt 10. **Xem** mục 3.7.1 và slide 15.

### 6. Q02 — Vì sao chọn Top 10 cả năm rồi mới xem số bàn từng quý?

**Trả lời khi bảo vệ.** Cô đang hỏi 10 CLB ghi nhiều bàn nhất năm 2023 diễn biến thế nào qua các quý. Em chọn danh sách một lần theo tổng bàn cả năm rồi theo dõi đúng 10 đội đó. Manchester City có 129 bàn, chia theo bốn quý là 30, 37, 20 và 42. Kết quả có 10 dòng tổng năm và 40 dòng theo quý.

**Nếu cô hỏi chuyện gì xảy ra khi xếp hạng lại mỗi quý.** Một đội có thể rơi khỏi Top 10 quý 3 dù vẫn ghi bàn, làm bảng khó theo dõi cùng một đội. Với danh sách cố định, em so được quý 3 của Man City với quý 2 bằng `(20 − 37) / 37 ≈ −45,95%`. **Xem** mục 3.7.2 và slide 15.

### 7. Q03 — Cầu thủ có đúng 20 đóng góp có được tính không?

**Trả lời khi bảo vệ.** Đề bài yêu cầu **lớn hơn 20**, nên em chỉ giữ cầu thủ có ít nhất 21 lần đóng góp trong mùa 2023/2024. Mỗi lần đóng góp ở đây là một bàn hoặc một kiến tạo. Có 99 cầu thủ đạt điều kiện. Harry Kane có 44 bàn và 12 kiến tạo, tổng là 56.

**Nếu cô hỏi tổng cao có phải hiệu suất tốt hơn.** Người đá nhiều phút có nhiều cơ hội tăng tổng. Nếu cô muốn so tốc độ đóng góp, em tính `90 × (Goals + Assists) / Minutes Played` và đặt số phút tối thiểu. Chẳng hạn, một bàn trong 10 phút cho tỷ lệ rất cao nhưng mới phản ánh một mẫu nhỏ. **Xem** mục 3.7.3 và slide 15.

### 8. Q04 — Lợi thế sân nhà 26,31% và STDEV 5,82% nói lên điều gì?

**Trả lời khi bảo vệ.** Em lấy nhóm giải VĐQG làm ví dụ. Đội nhà ghi 9.961 bàn, đội khách 7.886 bàn. Lấy phần hơn chia cho số bàn đội khách được `(9.961 − 7.886) / 7.886 ≈ 26,31%`. Còn STDEV 5,82% cho cô biết tỷ lệ lợi thế ở từng giải con phân tán ra sao.

**Nếu cô hỏi có thể lấy trung bình tỷ lệ của các giải không.** Tỷ lệ toàn nhóm em tính từ tổng bàn nhà và khách, vì các giải có quy mô khác nhau. Độ lệch chuẩn dùng các tỷ lệ riêng của những giải hợp lệ. Em để trống tỷ lệ nếu bàn sân khách bằng 0, và để trống độ lệch chuẩn nếu không đủ hai giải con. Các con số này mô tả kết quả quan sát, chưa tách tác động sân nhà khỏi chênh lệch giữa các đội. **Xem** mục 3.7.4 và slide 16.

### 9. Q05 — Nhiều bàn ở nhóm thuận chân phải có nghĩa sút chân phải hiệu quả hơn không?

**Trả lời khi bảo vệ.** Dạ cô, em dùng `Foot` để phân nhóm cầu thủ theo chân thuận. Ở vị trí Centre-Forward, nhóm thuận phải có 5.457 bàn, nhóm thuận trái có 1.114 và nhóm thuận cả hai chân có 273. Các số này cho biết nhóm cầu thủ nào ghi nhiều bàn. Tệp đang dùng chưa ghi chân nào thực sự được dùng trong từng pha dứt điểm.

**Nếu cô muốn so hiệu suất.** Em sẽ so các cầu thủ ở cùng vị trí, tính bàn trên 90 phút để điều chỉnh khác biệt về thời gian thi đấu. Nếu có số cú sút và chân đã dùng, em mới có thể tính tỷ lệ chuyển hóa theo chân sút. **Xem** mục 3.7.5 và slide 16.

### 10. Q06 — Chiều cao trung bình được tính theo cầu thủ hay theo lượt?

**Trả lời khi bảo vệ.** Em lấy mỗi cầu thủ đã ra sân và có chiều cao hợp lệ đúng một lần. Ví dụ đơn giản, một người cao 180 cm ra sân hai trận và một người cao 190 cm ra sân một trận. Trung bình theo người là 185 cm. Nếu tính trên ba lượt, người cao 180 cm bị tính hai lần và trung bình còn khoảng 183,33 cm.

**Nếu cô hỏi vì sao bảng có cả bàn và thẻ.** Bàn và thẻ thay đổi theo từng lượt nên em cộng trên fact. Số liệu chiều cao dùng tập `Player_ID` riêng trong tuyến đang xem. Với thủ môn, báo cáo có 539 cầu thủ hợp lệ, cao trung bình 190,53 cm. **Xem** mục 3.7.6 và slide 16.

### 11. Q07 — Vì sao Pareto chia cho 2.233 bàn khi tổng là 2.236?

**Trả lời khi bảo vệ.** Sau khi lọc các giải diễn ra tại Anh theo `England`, em có 2.236 bàn. Trong đó có ba bàn không có nhãn quốc tịch hợp lệ nên mẫu số của bảng theo quốc tịch còn 2.233. Sau 17 nhóm dẫn đầu, tỷ lệ tích lũy mới là 78,86%. Thêm Ghana ở hạng 18 thì đạt 1.796 bàn, tương ứng 80,43%, nên đủ ngưỡng.

**Nếu cô hỏi vì sao dừng sau 18 nhóm.** Em dùng `TOPPERCENT` để lấy số nhóm ít nhất sao cho tổng bàn đạt ít nhất 80% mẫu số. Nếu cô muốn đưa cả các bàn thiếu quốc tịch vào một nhóm riêng, em sẽ dùng mẫu số 2.236 và tính lại ngưỡng. **Xem** mục 3.7.7 và slide 17.

### 12. Q08 — Vì sao cầu thủ đá ít phút nhất chưa chắc ghi bàn nhanh nhất?

**Trả lời khi bảo vệ.** Ở Q08, em lọc người có ít nhất 15 bàn, rồi dùng `BOTTOMCOUNT` lấy 15 người có **tổng phút thấp nhất**. Igor Thiago đứng đầu danh sách này với 1.847 phút. Nếu nhìn cột phút mỗi bàn, Michy Batshuayi có 86,2 phút/bàn, thấp nhất trong nhóm 15.

**Nếu cô hỏi cách xếp theo hiệu suất ghi bàn.** Em sẽ dùng `Minutes Played / Goals` làm tiêu chí sắp xếp và vẫn giữ ngưỡng số bàn phù hợp. Em chọn các dòng dựa trên tỷ lệ chưa làm tròn, rồi mới làm tròn số để hiển thị. **Xem** mục 3.7.8 và slide 18.

### 13. Q09 — Vì sao lấy giao hai bảng Top 30? Số bàn mỗi trận tính trên mẫu nào?

**Trả lời khi bảo vệ.** Em lấy Top 30 theo tổng bàn vào ngày thường và Top 30 theo tổng bàn cuối tuần, rồi dùng `INTERSECT` giữ 16 CLB xuất hiện ở cả hai. Như vậy em đang so cùng nhóm đội. Ví dụ, Arsenal ghi 65 bàn trong 34 trận ngày thường có lượt ra sân, tức 1,91 bàn/trận, và 134 bàn trong 60 trận cuối tuần, tức 2,23.

**Nếu cô hỏi vì sao không so 65 với 134 rồi kết luận.** Arsenal có số trận khác nhau ở hai nhóm ngày. Vì vậy em chia cho số `Game_ID` duy nhất của từng nhóm. Đối thủ, loại giải và lịch thi đấu có thể khác nhau, nên em chỉ diễn giải mức chênh lệch quan sát được. **Xem** mục 3.7.9 và slide 17.

### 14. Q10 — Khác Q02 ở đâu? Vì sao cột tăng trưởng quý 1 trống?

**Trả lời khi bảo vệ.** Hai câu đều lấy Top 10 CLB theo tổng bàn năm 2023. Q02 có dòng tổng năm và các dòng theo từng quý. Q10 đặt mỗi CLB trên một dòng và bốn quý trên các nhóm cột. Vì yêu cầu so quý với quý ngay trước trong **cùng năm**, em để trống tăng trưởng quý 1.

**Nếu cô hỏi cách kiểm một ô.** Man City tăng từ 20 bàn quý 3 lên 42 bàn quý 4. Em tính `(42 − 20) / 20 = 110%`. Nếu quý trước thiếu dữ liệu hoặc có 0 bàn thì em để trống tăng trưởng vì không có mẫu số phù hợp. Nếu hai CLB bằng tổng bàn năm, truy vấn dùng mã CLB làm tiêu chí phụ để chọn Top 10. **Xem** mục 3.7.10 và slide 19.

### 15. Q11 — Vì sao tra sân thực tế của trận dù CLB đã có sân đăng ký?

**Trả lời khi bảo vệ.** Dạ cô, đội chủ nhà có thể chơi ở sân khác, nên em lấy sân thực tế từ `DIM_Game.Stadium`. Em tra lại sức chứa qua tên sân và lấy giá trị lớn nhất nếu nhiều hồ sơ ghi cùng tên. Sau khi giữ sân từ 60.000 chỗ, em đếm mỗi mã trận một lần và cộng tỷ số hai đội. Slide báo 20 sân, 27 cặp sân–CLB chủ nhà, 904 trận và 2.830 bàn.

**Nếu cô hỏi khi nào kết quả có thể thiếu.** Ví dụ một sân có hai cách viết tên, phép ghép có thể không tìm thấy sức chứa. Em sẽ xem các tên sân không ghép được và kiểm các trường hợp trùng tên trước khi đánh giá độ phủ của kết quả. **Xem** mục 3.7.11 và slide 17.

### 16. Q12 — Em lấy tên HLV từ đâu? Nếu hai tháng bằng số thẻ thì chọn tháng nào?

**Trả lời khi bảo vệ.** `games.csv` bản Kaggle 679 có hai cột tại L và M là `home_club_manager_name` và `away_club_manager_name`. Em lọc các lượt của đội chủ nhà ở Ngoại Hạng Anh năm 2023, rồi lấy HLV đội nhà của từng trận từ `DIM_Game`. Với mỗi cặp CLB và HLV, em chọn tháng có nhiều thẻ vàng nhất. Nếu hai tháng bằng nhau, em chọn tháng sớm hơn. [Tải đúng games.csv bản 679](https://api.kaggle.com/v1/datasets/download/davidcariboo/player-scores/games.csv?datasetVersionNumber=679)

**Nếu cô hỏi trung bình trượt vì sao có thể không chia 3.** Em dùng `LASTPERIODS` để lấy tháng đang xét và tối đa hai tháng liền trước. Cửa sổ có thể lùi về cuối 2022. `AVG` bỏ qua ô trống. Ví dụ, nếu ba ô lần lượt là 10 thẻ, trống và 8 thẻ, kết quả trung bình là 9. Còn chỉ số thẻ mỗi trận phải chia tổng thẻ cho số trận có lượt ra sân. **Xem** mục 3.7.12 và slide 20.

### 17. Q13 — Vì sao CLB có quy mô 45 người mà kết quả đếm 54 cầu thủ?

**Trả lời khi bảo vệ.** `Squad_Size` là quy mô được ghi trong hồ sơ CLB. Để tính số người đã ra sân, em đếm các `Player_ID` khác nhau trong hai mùa. Ví dụ Basaksehir có quy mô hồ sơ 45, có 54 người từng thi đấu và có 1.122 lượt. Người đến và người rời đội qua các mùa có thể làm số người tích lũy cao hơn con số tại một thời điểm.

**Nếu cô hỏi có thể dùng 54 để nói đội hình đăng ký có bao nhiêu người không.** Em cần danh sách đăng ký tại mùa hoặc ngày cụ thể để trả lời. Trong Q13, quy mô hồ sơ quyết định thứ hạng, còn 54 cho biết bao nhiêu cầu thủ khác nhau đã thực sự xuất hiện ở các trận được ghi nhận. **Xem** mục 3.7.13 và slide 21.

### 18. Q14 — Vì sao xếp trận theo bàn trong fact, trong khi Q11 dùng tỷ số trận?

**Trả lời khi bảo vệ.** Q14 hỏi về bàn được ghi nhận trong các lượt ra sân nên em cộng `Goals` theo `Game_ID`. Ba trận đứng đầu có 10 bàn theo cách này. Q11 dùng tỷ số chính thức của hai đội trong `DIM_Game` vì cần tổng hợp trận theo sân thực tế.

**Nếu cô hỏi hai nguồn có thể lệch thế nào.** Ví dụ, một bàn phản lưới có thể xuất hiện ở tỷ số trận dù không có bàn được gán cho một cầu thủ tấn công trong fact. Thiếu lượt ra sân cũng có thể khiến tổng fact thấp hơn. Để kiểm, em gom số bàn fact theo từng mã trận rồi so với đúng một dòng hồ sơ trận. **Xem** mục 3.7.14 và slide 22.

### 19. Q15 — Lọc cầu thủ sinh từ 01/01/2004 có đồng nghĩa với lọc U21 ở từng trận không?

**Trả lời khi bảo vệ.** Q15 dùng một mốc ngày sinh cố định. Em giữ cả người sinh đúng 01/01/2004 rồi xếp theo tổng bàn trong kho. Mathys Tel đứng đầu với 14 bàn. Một cầu thủ sinh năm 2003 bị loại theo mốc ngày sinh, dù vẫn có thể dưới 21 tuổi ở một trận năm 2022.

**Nếu cô muốn lọc U21 thật sự.** Em tính tuổi của cầu thủ tại ngày thi đấu rồi áp điều kiện dưới 21 tuổi trên từng lượt. Với yêu cầu ngày sinh cố định của Q15, em ưu tiên dùng kiểu `DATE`. Nếu điều kiện so chuỗi trong MDX, em kiểm ngày có hợp lệ và theo đúng định dạng `YYYY-MM-DD`. **Xem** mục 3.7.15 và slide 23.
