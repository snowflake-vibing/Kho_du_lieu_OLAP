# Chương 2 — Tích hợp dữ liệu bằng SSIS

Xem slide 8–11 và mục 2.2–2.5 trong báo cáo Word. Khi demo, mở `Package.dtsx` và theo một lượt ra sân từ tệp CSV đến bảng fact.

### 1. Python và SSIS chia nhau làm những việc gì?

**Trả lời khi bảo vệ.** Python chuẩn bị dữ liệu đầu vào. Notebook lọc 13 giải trong hai mùa, chọn các hồ sơ liên quan, tạo mã ngày và xuất sáu tệp CSV UTF-8. SSIS đọc các tệp đó, đặt kiểu dữ liệu phù hợp, kiểm tra khóa và ghi vào SQL Server theo thứ tự các bảng phụ thuộc nhau.

**Nếu được hỏi tiếp.** Nhóm đối chiếu số dòng từ lúc notebook xuất, lúc SSIS nhận cho đến lúc ghi xong vào bảng đích. Nếu một mốc lệch, kiểm đúng bước đã làm thay đổi số lượng rồi xác định đó là lọc dữ liệu, dòng lỗi hay lỗi ghi. **Xem** mục 1.1.3 và 2.3.

### 2. Tại sao nạp dimension trước fact? Năm dimension có chạy song song được hết không?

**Trả lời khi bảo vệ.** Một lượt ra sân tham chiếu mã cầu thủ, CLB, giải, trận và ngày. Các mã đó cần có trong các bảng chiều trước khi SSIS tra cứu và ghi fact. Luồng tổng thể là xóa bảng cũ, tạo lại bảng, nạp các chiều rồi nạp fact. Khi xóa, bảng tham chiếu phải được xử lý trước nếu có ràng buộc khóa ngoại.

**Nếu được hỏi tiếp.** Xem ràng buộc trên từng đường nối của package và kiểm DDL của bản đang chạy. Nếu `DIM_Game` kiểm khóa ngoại sang CLB, giải hoặc ngày ngay lúc ghi, các bảng được tham chiếu phải có dữ liệu trước. Hình Sequence Container chỉ cho biết các tác vụ thuộc cùng một khối. **Xem** slide 9 và mục 2.2, 2.4.

### 3. 25 CLB được bổ sung ở Python hay SSIS? Làm sao tránh chèn hai lần?

**Trả lời khi bảo vệ.** Hai tài liệu mô tả hai cách chuẩn bị. Word ghi notebook lấy mã và tên của 25 đội từ `games.csv`, rồi xuất `pre_clubs.csv` đã có 272 CLB. Slide 10 minh họa trường hợp đầu vào có 247 CLB, sau đó SSIS tra bảng đích và thêm 25 mã chưa có. Hai cách đều nhằm đủ hồ sơ CLB cho các trận và 76 lượt ra sân có liên quan.

**Nếu được hỏi tiếp.** Hai bản `pre_clubs.csv` trong thư mục đầu vào SSIS ở máy khi kiểm tra đều có 272 dòng. Khi trình bày cách đã chạy, mở Connection Manager để xác định chính xác đường dẫn, rồi xem số dòng ở nhánh `No Match`. Nếu đầu vào đã đủ 272 mã hợp lệ và đã nạp xong, bước tìm mã còn thiếu sẽ không tìm thêm CLB nào. **Xem** bảng 1.7 và slide 10.

### 4. Vì sao có thể nạp 25 CLB dù thiếu sức chứa sân và quy mô đội hình?

**Trả lời khi bảo vệ.** Hồ sơ trận cho biết mã và tên của đội, đủ để tạo hồ sơ CLB và liên kết các lượt ra sân. Sức chứa và quy mô đội hình chưa có giá trị xác nhận nên giữ `NULL`. Giá trị đó giúp phân biệt một thuộc tính chưa biết với số 0.

**Nếu được hỏi tiếp.** Việc thiếu các trường này ảnh hưởng đến từng câu truy vấn khác nhau. Q11 chỉ xét sân ghép được với thông tin sức chứa hợp lệ. Q13 chỉ xếp hạng CLB có lượt ra sân và có `Squad_Size` hợp lệ. Khi đọc kết quả, nêu điều kiện chọn mẫu của mỗi câu. **Xem** slide 10, mục 2.3.1, 3.7.11 và 3.7.13.

### 5. Conditional Split, Lookup và Error Output khác nhau thế nào?

**Trả lời khi bảo vệ.** Conditional Split kiểm điều kiện ngay trên dòng, ví dụ mã cầu thủ có rỗng hoặc số phút có âm không. Lookup dùng mã đó để tìm hồ sơ trong bảng khác, ví dụ tra `Player_ID` trong `DIM_Player`. Error Output xử lý lỗi khi component thực thi, chẳng hạn lỗi chuyển kiểu hoặc không ghi được vào bảng đích.

**Nếu được hỏi tiếp.** Theo dõi riêng các dòng không đạt điều kiện, các mã tra không thấy và các lỗi của component. Một tùy chọn lỗi có thể dừng luồng hoặc chuyển dòng sang nhánh khác tùy cấu hình. Báo cáo Word ghi `Fail Component` ở đích. Khi demo, mở package để xác nhận nhánh nào có lưu dòng lỗi thực tế. **Xem** mục 2.3, đặc biệt 2.3.6.

### 6. Nhóm xác định `Opponent_Club_ID` và `Is_Home_Game` ra sao?

**Trả lời khi bảo vệ.** Ví dụ đội A là chủ nhà và đội B là khách. Nếu CLB trên lượt ra sân là A, đối thủ là B và cờ sân nhà bằng 1. Nếu CLB là B, đối thủ là A và cờ bằng 0. Nếu CLB trên lượt ra sân không khớp đội nào của trận, biểu thức trả `NULL` cho cả hai trường.

**Nếu được hỏi tiếp.** Mở một mã trận, so hai mã đội ở `DIM_Game` với `Club_ID` của các lượt. Tương tự, mã giải và ngày của lượt cần khớp hồ sơ trận. Lookup thấy mã giải tồn tại mới chỉ xác nhận mã hợp lệ trong danh mục, nên vẫn cần kiểm xem đó có đúng giải của trận hay không. **Xem** mục 2.3.6, bước 7–26.

### 7. Đầu vào và đầu ra cùng có 210.747 lượt. Làm sao biết nạp đúng nội dung?

**Trả lời khi bảo vệ.** Đếm dòng là bước đầu. Sau nạp, kho có 13 giải, 272 CLB, 7.069 cầu thủ, 7.280 trận, 488 ngày và 210.747 lượt ra sân. Hai bảng có cùng số dòng vẫn có thể chứa mã khác nhau, ví dụ mất một lượt và thêm một lượt sai.

**Nếu được hỏi tiếp.** So `Appearance_ID` theo cả hai chiều, kiểm tra mã tham chiếu và đối chiếu tổng bàn, kiến tạo, phút và thẻ theo mùa hoặc theo giải. Chọn thêm vài ca dễ sai như CLB được bổ sung và trận UCOL thiếu dữ liệu ra sân. Kết luận về thất thoát chỉ áp dụng cho các lượt đã được chọn vào phạm vi nạp. **Xem** slide 11 và mục 2.5.

### 8. Package dừng giữa chừng thì chạy lại thế nào? Có dùng Drop/Create trong hệ thống thật không?

**Trả lời khi bảo vệ.** Đồ án chạy nạp lại toàn bộ. Nếu package dừng giữa chừng, xác định tác vụ lỗi, kiểm bảng nào đã ghi một phần rồi chạy lại từ đầu với cùng bộ tệp sau khi sửa lỗi. Chỉ dùng kết quả cho SSAS sau khi đếm và đối chiếu xong.

**Nếu được hỏi tiếp.** Trong hệ thống đang có người dùng, có thể nạp vào vùng tạm, kiểm tra rồi chuyển sang bản dữ liệu mới. Với nạp tăng dần, cần quy định khóa nhận diện để chạy lại không chèn trùng và cách xử lý dữ liệu đến muộn. Cần xem phạm vi giao dịch của package nếu muốn khẳng định một lần nạp có thể hoàn tác toàn bộ. **Xem** mục 2.2 và 2.4.
