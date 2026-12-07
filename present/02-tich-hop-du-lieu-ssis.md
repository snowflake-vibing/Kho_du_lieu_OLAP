# Chương 2 — Tích hợp dữ liệu bằng SSIS

Xem slide 8–11 và mục 2.2–2.5 của báo cáo Word. Khi cô yêu cầu demo, em có thể mở `Package.dtsx` và theo một dòng từ lúc đọc CSV đến lúc ghi vào kho.

### 1. Vì sao nhóm em dùng cả Python và SSIS?

**Trả lời khi bảo vệ.** Dạ cô, Python giúp em chuẩn bị các tệp đầu vào. Em lọc hai mùa và 13 giải, chọn hồ sơ liên quan, tạo mã ngày rồi xuất sáu tệp CSV. SSIS đọc các tệp đó, kiểm kiểu dữ liệu và mã tham chiếu, sau đó nạp từng bảng vào SQL Server. Ví dụ, Python giữ một lượt vì mã trận thuộc phạm vi, còn SSIS kiểm xem mã cầu thủ của lượt đó có tra được trong bảng cầu thủ hay không.

**Nếu cô hỏi kiểm tra ở đâu.** Em so số dòng ở ba chỗ là tệp Python xuất ra, số SSIS đọc và số ghi vào bảng đích. Nếu SSIS nhận đủ dòng mà bảng đích ít hơn, em xem các nhánh lọc, tra cứu và lỗi của luồng nạp để biết dòng dừng tại đâu. **Xem** mục 1.1.3 và 2.3.

### 2. Vì sao phải nạp bảng chiều trước fact? Các bảng chiều có thể chạy song song không?

**Trả lời khi bảo vệ.** Một lượt ra sân cần tham chiếu đến cầu thủ, CLB, giải, trận và ngày. Nếu em nạp lượt khi mã cầu thủ còn chưa có trong `DIM_Player`, bước Lookup sẽ không tìm thấy hồ sơ dù dòng CSV đúng. Vì vậy em chuẩn bị các bảng chiều trước, rồi mới nạp fact. Khi xóa để nạp lại, em xử lý bảng phụ thuộc trước nếu có ràng buộc khóa ngoại.

**Nếu cô hỏi về chạy song song.** Em chỉ cho chạy song song các tác vụ không phụ thuộc nhau. Chẳng hạn, nếu `DIM_Game` phải tra hoặc kiểm khóa sang bảng CLB, giải và ngày, các bảng đó phải sẵn sàng trước lúc nạp trận. Để biết package thực sự chạy theo thứ tự nào, em mở các đường nối trong Sequence Container và kiểm ràng buộc trong SQL Server. **Xem** slide 9 và mục 2.2, 2.4.

### 3. Vì sao nhóm em phải bổ sung 25 CLB? 25 đội đó lấy từ đâu?

**Trả lời khi bảo vệ.** Dạ cô, em lấy **danh sách CLB cần có từ các trận thuộc phạm vi**, vì hồ sơ trận cho biết đội nào thật sự có mặt trong dữ liệu nhóm em phân tích. Khi gộp mã đội nhà và đội khách rồi loại mã lặp, em có **272 CLB**. Tra theo `club_id` vào `clubs.csv` gốc thì tìm được **247 hồ sơ**. **25 mã còn lại đã xuất hiện trong `games.csv`**, nên em lấy đúng mã và tên đội từ các dòng trận để bổ sung vào `pre_clubs.csv`. Mỗi mã được giữ một lần, còn các thuộc tính chưa có nguồn xác nhận thì để trống.

Việc bổ sung có ảnh hưởng trực tiếp đến luồng nạp fact. Em đếm được **76 lượt mà CLB của cầu thủ thuộc nhóm 25 mã thiếu**. Ví dụ, trận Europa League `4172139` giữa FC Sheriff Tiraspol và Roma có ba lượt ghi `player_club_id = 2481` cho Sheriff. Mã `2481` có trong hồ sơ trận nhưng vắng trong `clubs.csv` gốc. Nếu chiều CLB chỉ nạp 247 hồ sơ, ba lượt đó không khớp ở `Lookup_Club`. Khi em bổ sung Sheriff với đúng mã `2481`, ba lượt tra được về đúng đội.

**Nếu cô hỏi vì sao bổ sung đủ 25 trong khi chỉ có 76 lượt liên quan.** 76 là số lượt của cầu thủ đại diện cho **8 trong 25 CLB**. Chiều CLB còn phục vụ dữ liệu ở cấp trận, nên em vẫn cần hồ sơ cho 17 đội còn lại xuất hiện trong `DIM_Game`. Gộp cả đội nhà và đội khách giúp giữ được các đội dù họ chỉ xuất hiện trong hồ sơ trận và chưa có lượt cầu thủ trong tệp nguồn.

**Nếu cô hỏi bước này chạy ở Python hay SSIS.** Trong bộ tệp em dùng để demo, notebook đã bổ sung 25 mã trước khi xuất `pre_clubs.csv`. Mở Connection Manager `FF_Club` trong `Package.dtsx` sẽ thấy trỏ đến `Source/SSIS_Football_TransferMarkt/Input/pre_clubs.csv`, tệp đã có **272 mã duy nhất**. Luồng `DIM_Club` đọc, kiểm và nạp tệp đó. Slide 10 mô tả đặt bước bổ sung trong SSIS, còn khi trình bày bản đang chạy, em dùng đường dẫn tệp và số dòng để chứng minh bước bổ sung đã diễn ra trước khi nạp. **Xem** mục 1.1.3 và bảng 1.7, mục 2.3.1, 2.3.6 và slide 10.

### 4. Vì sao 25 CLB thiếu thông tin sân hoặc quy mô đội hình vẫn được nạp?

**Trả lời khi bảo vệ.** Em biết hai thông tin cần để liên kết dữ liệu là mã và tên CLB. Sức chứa sân và quy mô đội hình của các đội này chưa có giá trị xác nhận nên em giữ `NULL`. Ví dụ, một đội thiếu sức chứa vẫn được tính bàn thắng, vì thông tin bàn nằm ở lượt ra sân và không cần đến sức chứa.

**Nếu cô hỏi việc đó ảnh hưởng truy vấn nào.** Q11 cần ghép sân thực tế với hồ sơ sức chứa, nên sân không tra được sức chứa sẽ nằm ngoài kết quả. Q13 xếp hạng theo `Squad_Size`, nên chỉ CLB có số liệu quy mô hợp lệ mới được xếp. Em sẽ nói rõ điều kiện này khi trình bày hai kết quả. **Xem** mục 2.3.1, 3.7.11 và 3.7.13.

### 5. Conditional Split, Lookup và Error Output xử lý những lỗi nào?

**Trả lời khi bảo vệ.** Em dùng Conditional Split để kiểm trực tiếp các giá trị trên dòng, chẳng hạn kiểm mã cầu thủ có rỗng hay số phút được ghi có âm không. Em dùng Lookup khi cần tìm mã ở bảng khác. Ví dụ, một dòng có mã cầu thủ nhưng mã đó chưa có trong `DIM_Player` sẽ không tra được. Nếu bước đọc, chuyển kiểu hoặc ghi dữ liệu gặp lỗi, cách xử lý phụ thuộc vào Error Output của component đó.

**Nếu cô yêu cầu xem một dòng lỗi.** Em chọn ví dụ phù hợp với từng nhánh và mở Data Flow để chỉ chỗ dòng dừng. Chế độ `Fail Component` làm component báo lỗi. Muốn giữ dòng lỗi để xử lý lại thì phải có cấu hình chuyển hướng và đích ghi riêng. Em kiểm package trước khi nói bước nào đã lưu được dòng lỗi. **Xem** mục 2.3, đặc biệt 2.3.6.

### 6. Em xác định `Opponent_Club_ID` và `Is_Home_Game` như thế nào?

**Trả lời khi bảo vệ.** Dạ cô, giả sử đội A là chủ nhà và đội B là khách. Nếu lượt ra sân ghi cầu thủ thuộc A, em gán đối thủ là B và `Is_Home_Game = 1`. Nếu lượt thuộc B, em gán đối thủ là A và cờ bằng 0. Nếu mã CLB không khớp bên nào trong hồ sơ trận, biểu thức trả `NULL` cho cả hai trường.

**Nếu cô yêu cầu kiểm tra.** Em mở một mã trận, xem đội nhà và khách trong `DIM_Game`, rồi lấy hai lượt ra sân thuộc hai đội để kiểm kết quả. Nếu gặp cờ trống, em so lại mã trận và mã CLB trước khi dùng dòng đó trong báo cáo sân nhà hoặc sân khách. **Xem** mục 2.3.6, bước 7–26.

### 7. Đầu vào và đầu ra cùng có 210.747 lượt. Vì sao chưa đủ để kết luận nạp đúng?

**Trả lời khi bảo vệ.** Dạ cô, số dòng khớp mới chứng minh hai bên có cùng số lượng. Ví dụ, nếu mất lượt A và ghi nhầm thêm lượt B thì tổng vẫn không đổi. Em sẽ so tập `Appearance_ID` theo cả hai chiều, rồi kiểm các mã tham chiếu và tổng bàn, kiến tạo, phút, thẻ theo từng mùa hoặc từng giải. Sau nạp, các mốc là 13 giải, 272 CLB, 7.069 cầu thủ, 7.280 trận, 488 ngày và 210.747 lượt ra sân.

**Nếu cô hỏi có thể demo nhanh bằng cách nào.** Em chọn một mã lượt, mở bản ghi CSV và dòng trong kho để so mã, ngày và các chỉ số. Nếu kết luận không thất thoát lượt, em nói rõ đó là 210.747 lượt đã qua bộ lọc phạm vi. **Xem** slide 11 và mục 2.5.

### 8. Vì sao SSIS nạp 7.280 hồ sơ trận nhưng fact chỉ có lượt ra sân cho 6.965 trận?

**Trả lời khi bảo vệ.** Dạ cô, em có hai luồng nạp. `DIM_Game` đọc `pre_games.csv` và nạp **7.280 hồ sơ trận**. `FACT_Player_Match_Perf` đọc `pre_appearances.csv` và nạp **210.747 lượt ra sân**. Khi đếm `Game_ID` duy nhất trong fact, em được **6.965 mã trận**. Nhóm em đối chiếu với `appearances.csv` gốc trong cùng phạm vi và thu được đúng 6.965 mã đó. Phần chênh 315 trận đã có từ đầu vào.

`Lookup_Game` chỉ kiểm từng **lượt đang được nạp** có tìm thấy trận tương ứng trong `DIM_Game` hay không. Ví dụ, mã `4344180` có trong `pre_games.csv` nên luồng trận nạp được. Tệp `pre_appearances.csv` không có lượt nào cho mã đó, nên luồng fact không có dòng để tra. Hai luồng có thể hoàn thành với hai số đếm khác nhau.

**Nếu cô hỏi 315 trận đó thuộc trường hợp nào.**

- **282 trận Conference League và 4 trận Europa League thiếu chi tiết cầu thủ trong tệp nguồn.** Ví dụ chung kết `4344180` ngày 29/05/2024 đã diễn ra, Olympiacos thắng Fiorentina 1–0 sau hiệp phụ. UEFA có biên bản đội hình, còn `appearances.csv` của bộ dữ liệu nhóm dùng không có dòng cho trận này. [Biên bản trận chung kết của UEFA](https://www.uefa.com/newsfiles/uefaeuropaconferenceleague/2024/2039972_FR.pdf#page=1)
- **29 trận Süper Lig được xử thắng 3–0.** Sau khi Hatayspor và Gaziantep FK rút lui vì động đất năm 2023, các trận còn lại của họ được ghi kết quả theo quyết định của liên đoàn. Ví dụ, Gaziantep – Galatasaray có mã `3860372` và kết quả chính thức 0–3, nên có hồ sơ trận dù không phát sinh lượt ra sân. [Quyết định của TFF](https://www.tff.org/default.aspx?ftxtID=39572&pageID=687) · [Kết quả vòng 24 Süper Lig](https://www.tff.org/Default.aspx?hafta=24&pageId=1628)

Để kiểm lại, em lấy các `Game_ID` có trong `DIM_Game` mà không xuất hiện trong fact, rồi đếm theo giải. **Xem** mục 2.3.4, 2.3.6 và 2.5.

### 9. Nếu bổ sung được 25 CLB còn thiếu, sao em không làm tương tự để phân tích đủ 7.280 trận?

**Trả lời khi bảo vệ.** Dạ cô, **em đã giữ đủ 7.280 hồ sơ trận ở `DIM_Game`**. Con số 6.965 cho biết có bao nhiêu mã trận xuất hiện trong bảng lượt ra sân. Với 25 CLB, em bổ sung được hồ sơ vì mã và tên đã có sẵn trong `games.csv`. Ví dụ, mã `2481` và tên Sheriff Tiraspol đều đọc được từ hồ sơ trận. Em chỉ điền hai thông tin đã biết đó.

Lượt ra sân cần bằng chứng ở cấp cầu thủ. Ví dụ, với chung kết `4344180`, tỷ số 1–0 cho em biết kết quả trận. Để tạo một lượt, em còn phải biết cầu thủ nào đã vào sân, đá bao nhiêu phút và có chỉ số gì. Nếu em đưa thêm một dòng đại diện cho mỗi trận trong 315 trận chênh lệch vào CSV cấp lượt và vẫn gán `Appearances = 1` cho mỗi dòng, báo biểu sẽ cộng thành **211.062 lượt** thay vì 210.747, dù em chưa có thêm bản ghi cầu thủ nào.

**Nếu cô muốn thấy đủ 7.280 trận trong cùng một báo cáo.** Em xuất một bảng cấp trận từ `DIM_Game`, mỗi `Game_ID` một dòng. Em có thể nối thêm số lượt đã ghi nhận, sau khi đã gom fact theo mã trận. Trận thiếu chi tiết vẫn hiện ngày, đội và tỷ số. Số lượt được ghi nhận cần đọc cùng tình trạng dữ liệu, vì một trận đã đá nhưng thiếu chi tiết khác với một trận được xử thắng. Nếu muốn bổ sung lượt cho các trận đã đá, em cần nguồn có danh sách cầu thủ thực sự vào sân và thông tin thi đấu để đối chiếu trước khi nạp. **Xem** câu 3 và câu 8 của chương này.

### 10. Nếu package dừng giữa chừng, em chạy lại thế nào?

**Trả lời khi bảo vệ.** Package đồ án nạp lại toàn bộ. Ví dụ, nếu lỗi xảy ra khi đang ghi fact, em kiểm thông báo lỗi để biết vì sao, sau đó kiểm bảng đích đã ghi được bao nhiêu dòng. Sau khi sửa nguyên nhân, em chạy lại với cùng bộ CSV và đối chiếu dữ liệu trước khi cho cube đọc. Em cần xem cấu hình giao dịch của package để biết SQL Server đã hoàn tác những bước nào.

**Nếu cô hỏi có áp dụng cho hệ thống thật được không.** Với hệ thống đang có người dùng, em có thể nạp bản mới vào bảng tạm, kiểm tra xong mới đưa vào sử dụng. Nếu chuyển sang nạp tăng dần, em dùng khóa như `Appearance_ID` để nhận biết lượt đã có và tránh chèn hai lần khi chạy lại. **Xem** mục 2.2 và 2.4.
