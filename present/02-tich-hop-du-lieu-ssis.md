# Chương 2 — Tích hợp dữ liệu bằng SSIS

Ôn theo slide 8–11 và mục 2.2–2.5 của báo cáo Word. Khi demo, mở `Package.dtsx`, xem Control Flow rồi theo một lượt ra sân từ tệp nguồn đến bảng fact.

### 1. Tại sao tách tiền xử lý Python và ETL SSIS?

**Trả lời miệng.** Python lọc 13 giải và hai mùa, chọn hồ sơ liên quan, chuẩn bị mã thời gian và xuất sáu tệp UTF-8. SSIS đọc các tệp này, gán kiểu theo đích, kiểm tra điều kiện và khóa, rồi nạp vào SQL Server theo thứ tự phụ thuộc.

**Nếu bị vặn.** Khi kiểm tra lại một lần chạy, cố định bộ tệp đầu vào và phiên bản package. Đối chiếu quy mô ở cuối Python với số nguồn SSIS đọc, rồi đối chiếu số nạp, số loại và số lỗi. Hai bước có vai trò khác nhau, kể cả khi một phép kiểm được thực hiện ở cả hai.

### 2. Tại sao nạp dimension trước fact? Năm tác vụ dimension có chạy song song được hết không?

**Trả lời miệng.** Control Flow chạy Drop → Create → Sequence Container nạp các chiều → nạp fact. Khi xóa, phải xử lý bảng phụ thuộc trước nếu có FK vật lý. Khi nạp, các mã cầu thủ, CLB, giải, trận và ngày phải tồn tại trước khi fact cần tra hoặc tham chiếu chúng.

**Nếu bị vặn.** Khung Sequence Container trên slide chưa thể hiện mọi ràng buộc bên trong. Kiểm tra precedence constraint thực tế và DDL của bản đang demo. Nếu `DIM_Game` bị kiểm FK đến `DIM_Club`, `DIM_Competition` hoặc `DIM_Time` ngay khi ghi thì các bảng được tham chiếu phải nạp xong trước. **Mở:** slide 9, mục 2.2 và 2.4.

### 3. Cuối cùng 25 CLB được bổ sung ở Python hay SSIS? Làm sao biết không chèn hai lần?

**Trả lời miệng.** Hai tài liệu mô tả hai vị trí tích hợp. Mục 1.1.3 và bảng 1.7 ghi notebook đã bổ sung từ mã và tên đội nhà/khách trong `games.csv`, xuất `pre_clubs.csv` có 272 hồ sơ. Slide 10 mô tả luồng SSIS lấy đầu vào 247 CLB rồi dùng `Lookup No Match` để thêm 25 mã còn thiếu. Điểm chung là 272 CLB cuối cùng và 76 lượt của các mã được bổ sung.

**Nếu bị vặn.** Hai bản `pre_clubs.csv` trong `football/cleaned_data/ssis_input` và `Source/SSIS_Football_TransferMarkt/Input` tại máy đều có 272 dòng. Khi demo, xem Connection Manager trỏ tới bản nào và xem số dòng nhánh `No Match`. Với tệp đã đủ 272 mã, nhánh chỉ thêm mã thiếu sẽ cho 0 dòng nếu các mã hợp lệ, cùng phiên bản và đã nạp vào đích.

### 4. Tại sao có thể để trống sức chứa sân và quy mô đội hình của 25 CLB?

**Trả lời miệng.** `games.csv` cho mã và tên đội. Các thuộc tính hồ sơ CLB chưa có nguồn xác nhận được giữ `NULL`. Điều đó duy trì liên kết cho trận và lượt ra sân, đồng thời giúp các câu lọc sức chứa hoặc quy mô đội hình nhận biết hồ sơ thiếu.

**Nếu bị vặn.** Nếu gán `0`, người đọc có thể hiểu sai là sân có 0 chỗ hoặc đội có 0 người. Với Q11, nêu điều kiện sân phải ghép được tên và có sức chứa hợp lệ. Với Q13, yêu cầu quy mô đội hình hợp lệ và CLB có lượt ra sân. **Mở:** slide 10, mục 2.3.1, 3.7.11 và 3.7.13.

### 5. Conditional Split, Lookup và Error Output khác nhau ra sao?

**Trả lời miệng.** Conditional Split phân luồng theo điều kiện của dòng, chẳng hạn khóa bắt buộc có dữ liệu và độ đo có giá trị thì không âm. Lookup tra mã trong dimension hoặc lấy thuộc tính của trận. Error Output xử lý lỗi phát sinh ở component như chuyển kiểu hoặc ghi đích, tùy cấu hình redirect hay fail.

**Nếu bị vặn.** Tra mã không thấy, dòng không đạt điều kiện và lỗi ghi đích là ba tình huống cần đếm riêng. Báo cáo Word ghi cấu hình `Fail Component` ở đích, nên cần mở package để xác nhận nhánh nào thực sự có tệp lưu dòng lỗi. Với mã trùng mà thuộc tính xung đột, so theo khóa và đối soát nguồn trước khi giữ một bản ghi. **Mở:** mục 2.3, đặc biệt 2.3.6.

### 6. Hãy tự tính `Opponent_Club_ID` và `Is_Home_Game` cho một dòng.

**Trả lời miệng.** Nếu trận có nhà A và khách B, lượt ra sân mang `player_club_id = A` sẽ có đối thủ B và cờ sân nhà 1. Nếu cầu thủ thuộc B thì đối thủ A và cờ 0. Khi mã cầu thủ đại diện không khớp cả hai đội, biểu thức báo cáo trả `NULL` cho hai trường.

**Nếu bị vặn.** Đếm các dòng có cờ thiếu và kiểm tra chúng theo `Game_ID` trước khi dùng lát cắt nhà/khách. Trường ngày và giải phải đối chiếu với hồ sơ trận. Một mã giải tồn tại trong `DIM_Competition` vẫn có thể là mã sai cho trận đang xét. **Mở:** mục 2.3.6, bước 7–26.

### 7. Tại sao `210.747` dòng vào và ra chưa đủ để nói nạp đúng?

**Trả lời miệng.** Số đếm khớp là kiểm tra đầu tiên. Sau nạp, các mốc là 13 giải, 272 CLB, 7.069 cầu thủ, 7.280 trận, 488 ngày và 210.747 lượt ra sân. Để xác nhận nội dung, so tập `Appearance_ID` hai chiều, kiểm khóa ngoại và đối chiếu theo mùa hoặc theo giải.

**Nếu bị vặn.** Ví dụ một dòng bị mất và một dòng sai được thêm có thể giữ nguyên tổng đếm. Chọn một vài mã đại diện, kể cả CLB bổ sung và trận UCOL, rồi kiểm tra bản ghi nguồn–đích. Đọc thêm số dòng lỗi và kiểm tra tổng bàn, kiến tạo, phút, thẻ. Cụm “0 dòng thất thoát” chỉ áp dụng cho bản nạp đã đối soát và tập lượt sau lọc. **Mở:** mục 2.5 và slide 11, 35.

### 8. Nếu package dừng giữa chừng thì chạy lại ra sao? Có dùng Drop/Create trong production được không?

**Trả lời miệng.** Đây là luồng nạp lại toàn bộ cho cơ sở dữ liệu đồ án. Với cùng bộ tệp, chạy lại từ đầu rồi đối soát trước khi cấp dữ liệu cho SSAS. Khối tạo bảng có giao dịch theo báo cáo, nhưng muốn khẳng định phục hồi nguyên lần nạp cần xem phạm vi giao dịch của toàn package.

**Nếu bị vặn.** Để phục vụ sản xuất, có thể nạp vào vùng tạm theo mã lần chạy, kiểm tra nguồn–đích, rồi công bố bản đạt kiểm tra. Với nạp tăng dần, xác định khóa chống ghi lặp và cách xử lý dữ liệu đến muộn. Đây là thiết kế mở rộng. **Mở:** mục 2.2.1–2.2.3 và 2.4.
