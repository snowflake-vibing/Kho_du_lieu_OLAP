# Chương 1 — Khảo sát dữ liệu và thiết kế kho

Ôn theo slide 2–7 của `IS217_R12_Slide_Bao_Cao.pdf` và mục 1.1–1.3 của báo cáo `[16]_IS217.R12_24520496_24521123.docx`. Nếu chỉ có một phút, nêu phạm vi hai mùa, cấp dữ liệu của lượt ra sân và cấp dữ liệu của trận.

### 1. Bộ dữ liệu có bao nhiêu tệp và vì sao nhóm chọn đúng năm tệp?

**Trả lời miệng.** Nguồn Transfermarkt qua Kaggle có 10 tệp theo slide 2. Nhóm lấy `appearances` làm dữ liệu lượt ra sân, `games` cho lịch và tỷ số trận, `players` cho hồ sơ cầu thủ, `clubs` cho hồ sơ đội và `competitions` cho thông tin giải. Từ ngày thi đấu trong `games`, nhóm tạo thêm đầu vào `pre_time.csv`.

**Nếu bị vặn.** Việc bỏ `game_lineups` giới hạn khả năng xác định đội hình xuất phát và cầu thủ dự bị không vào sân. Việc bỏ `game_events` giới hạn phân tích chi tiết theo phút của sự kiện. Năm tệp đủ cho các câu hỏi đã chọn, với điều kiện công bố giới hạn của chúng. **Mở:** slide 2, bảng 1.7.

### 2. Vì sao gọi là bóng đá châu Âu khi chỉ lấy 13 giải? Mùa 2023 khác năm 2023 thế nào?

**Trả lời miệng.** Đây là mẫu gồm 10 giải vô địch quốc gia và ba cúp châu Âu (`CL`, `EL`, `UCOL)) trong hai mùa 2022/2023 và 2023/2024. `Season = 2023` ở nguồn chỉ mùa bắt đầu năm 2023, còn `Year = 2023` lọc ngày từ đầu đến cuối năm dương lịch 2023. Q01 dùng mùa 2023/2024, Q02 và Q10 dùng năm dương lịch.

**Nếu bị vặn.** Số liệu mô tả 13 giải trong phạm vi, với độ phủ lượt ra sân khác nhau giữa các giải. Muốn so hai nhóm một cách công bằng, giữ cùng loại giải và khoảng thời gian hoặc công bố mức độ phủ của từng nhóm. **Mở:** slide 3, 7 và mục 1.3.

### 3. Vì sao lọc trận trước rồi mới lọc lượt ra sân? Các dòng ngoài phạm vi có phải lỗi ETL?

**Trả lời miệng.** `games.csv` chứa cặp giải–mùa quyết định phạm vi. Nhóm chọn 7.280/88.958 trận rồi giữ các lượt có `game_id` thuộc tập trận đó, được 210.747/1.894.350 lượt. Khi xây khóa giải và ngày cho fact, hồ sơ trận là nguồn tham chiếu và giá trị tương ứng từ lượt ra sân dùng để kiểm tra sai khác.

**Nếu bị vặn.** Phân biệt 1.683.603 lượt ngoài phạm vi với dòng bị loại sau khi đã vào luồng SSIS. Kiểm tra bằng phép đối chiếu tập `Game_ID` và tổng các nhóm giữ, loại, lỗi. Một dòng khớp khóa trận vẫn có thể sai ngày hay mã giải ở nguồn. **Mở:** bảng 1.6–1.7.

### 4. Một dòng fact là gì? Cầu thủ đổi CLB giữa mùa sẽ được tính ra sao?

**Trả lời miệng.** Một dòng là một lượt ra sân, nhận diện bằng `Appearance_ID` gốc. `Player_ID` nhận diện người và `Club_ID` lấy CLB mà người đó đại diện trong lượt ra sân. Với cầu thủ chuyển đội, tổng toàn mùa theo cầu thủ gom các lượt của cả hai đội, còn tổng theo CLB phân chúng về đội tại từng trận.

**Nếu bị vặn.** Dùng `Player_ID` khi hai người trùng tên và lấy tên để hiển thị. Dùng `COUNT(DISTINCT Game_ID)` để đếm trận có lượt ra sân. Bàn thắng, kiến tạo, phút và thẻ có thể cộng trên các dòng fact hợp lệ. Tỷ lệ phải tính lại trên tử và mẫu của lát cắt. **Mở:** bảng 1.13 và slide 6.

### 5. Đây là Star Schema hay Snowflake? Tại sao dùng khóa tự nhiên?

**Trả lời miệng.** Các chiều phân tích nối trực tiếp với fact, tạo cấu trúc hình sao ở lớp phân tích. Trong mô hình SQL Server mô tả ở mục 1.2.1, `DIM_Game` còn tham chiếu CLB, giải và thời gian, tạo các nhánh snowflake. Giữ mã nguồn giúp đối chiếu trực tiếp CSV, kho và cube trong bài toán một nguồn chính.

**Nếu bị vặn.** Khi hợp nhất nhiều nguồn hoặc cần quản lý nhiều phiên bản hồ sơ theo thời gian, có thể thêm khóa thay thế và ngày hiệu lực. Kiểm tra tính duy nhất của mã nguồn và sự nhất quán giữa đường nối trực tiếp từ fact với thông tin trên `DIM_Game`. **Mở:** hình 1.16 và bảng 1.8–1.13.

### 6. Hai năm thi đấu mà chỉ có 488 ngày trong `DIM_Time` có thiếu dữ liệu không?

**Trả lời miệng.** Đơn vị của chiều hiện tại là ngày có trận trong phạm vi. `pre_time.csv` theo báo cáo có 7.280 dòng, mỗi trận một dòng. Sau khi loại ngày lặp, `DIM_Time` còn 488 ngày, với `Time_ID` dạng `YYYYMMDD`.

**Nếu bị vặn.** Đồ án đọc xu hướng trên lịch thi đấu quan sát được. Để hiển thị ngày không thi đấu, tháng thiếu kỳ hoặc tính cửa sổ lịch cố định, nên tạo bảng lịch liên tục và quy định cách hiển thị kỳ không có dữ liệu. Mùa giải vẫn lấy từ trận vì một năm dương lịch có thể chứa phần của hai mùa. **Mở:** mục 1.1.3 và bảng 1.12.

### 7. Tại sao vừa có 7.280 trận vừa có 6.965 trận? Chênh lệch có phải chỉ là UCOL?

**Trả lời miệng.** 7.280 là số trận trong `DIM_Game`. 6.965 là số `Game_ID` duy nhất có lượt ra sân trong bản dữ liệu dùng cho BI và khai phá. Đối chiếu `pre_games.csv` với `pre_appearances.csv` trong bộ tệp SSIS tại máy cho thấy 315 trận thiếu lượt ra sân, gồm 282 UCOL, 29 TR1 và 4 EL.

**Nếu bị vặn.** Chạy `DIM_Game` anti-join với tập `Game_ID` từ fact rồi nhóm theo `Competition_ID`. Đồng thời kiểm tra chiều ngược lại để phát hiện khóa trận ở fact không có trong danh mục. Thiếu bản ghi lượt ra sân là thiếu quan sát về cầu thủ. Trận vẫn có thể có tỷ số ở `DIM_Game`. **Mở:** mục 1.1.3, 3.6, 4.1.1 và bảng 5.1.

### 8. Nhóm đã sửa 16 trận luân lưu ở đâu và có tính lượt sút luân lưu vào bàn thắng không?

**Trả lời miệng.** Quy ước của slide 5 là dùng tỷ số thi đấu sau hiệp phụ nếu có, tách kết quả loạt luân lưu. Tuy nhiên mục 1.1.3 của Word ghi `pre_games.csv` còn tỷ số nguồn ở 16 trận cần hiệu chỉnh. Hai bản mô tả khác nhau về việc dữ liệu đã được sửa ở bước Python.

**Nếu bị vặn.** Mở theo `Game_ID` để so tệp nguồn, `pre_games.csv` và `DIM_Game` đang chạy với tỷ số UEFA. Khi trình bày kết quả cấp trận như Q11, dẫn phiên bản và số liệu đã đối soát. Chỉ xác nhận nơi hiệu chỉnh sau khi xem được dấu vết biến đổi. **Mở:** slide 5, mục 1.1.3 và 3.7.11.

### 9. Nếu thêm một mùa nữa thì số liệu cầu thủ và CLB có còn đúng theo thời điểm không?

**Trả lời miệng.** Vai trò CLB và đối thủ ở cấp fact bám theo trận. Các thuộc tính hồ sơ như vị trí cầu thủ, sân đăng ký hay `Squad_Size` là dữ liệu mô tả của bản nguồn đang dùng. Một thuộc tính có giá trị trong hồ sơ chưa đủ bằng chứng rằng nó đúng ở mọi ngày thi đấu.

**Nếu bị vặn.** Muốn phân tích các thuộc tính biến động theo thời điểm, cần bản chụp có ngày hiệu lực và quy tắc nối theo ngày trận. Tên sân thực tế trong `DIM_Game` và tên sân trong hồ sơ CLB nên được giữ riêng để xử lý đổi sân hoặc sân dùng chung. **Mở:** bảng 1.8–1.11 và mục 3.7.11.
