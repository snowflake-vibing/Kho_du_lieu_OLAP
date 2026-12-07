# Chương 5 — Khai phá dữ liệu và kiểm định mô hình

Ôn theo slide 30–34, các giới hạn ở slide 36 và mục 5.1–5.4 của báo cáo Word. Khi bị hỏi về chất lượng mô hình, nêu đối tượng dự báo, mốc chia dữ liệu, baseline và điểm yếu của phép kiểm.

### 1. Mô hình dự báo đá chính, có ra sân hay thi đấu từ 60 phút?

**Trả lời miệng.** Nhãn `High_Playing_Time = 1` khi phút thi đấu từ 60 trở lên. Mỗi dòng trong `Results.csv` là một lượt đã ra sân. Mô hình đang ước lượng khả năng đá từ 60 phút trong nhóm có ra sân. Cầu thủ đá chính có thể bị thay sớm, và dự bị vào sớm vẫn có thể đạt 60 phút.

**Nếu bị vặn.** Để dùng cho toàn bộ cầu thủ đăng ký trước trận, cần bổ sung dòng không ra sân và xác định lại nhãn theo bài toán nghiệp vụ. Mốc 60 phút là định nghĩa thực nghiệm. Nếu đổi sang 45 hoặc 75 phút, hãy huấn luyện và đánh giá lại trên cùng giao thức. **Mở:** mục 5.1, 5.2 và slide 31, 36.

### 2. Tại sao chia theo thời gian và mốc 01/02/2024 nằm ở bên nào?

**Trả lời miệng.** Train từ 22/07/2022 đến hết 01/02/2024, gồm 168.618 lượt (80,01%). Test từ 02/02/2024 đến 02/06/2024, gồm 42.129 lượt (19,99%). Tách theo ngày đưa toàn bộ các lượt của một trận về cùng phía và mô phỏng việc học quá khứ để dự báo giai đoạn sau.

**Nếu bị vặn.** Chia ngẫu nhiên có thể đưa bối cảnh của cùng một trận và các lượt muộn của cùng cầu thủ vào train. Một mốc thời gian duy nhất cũng chưa đủ để biết mức ổn định qua các mùa. Kiểm thêm nhiều mốc thời gian và công bố hiệu suất từng giai đoạn. **Mở:** mục 5.3 và slide 31.

### 3. Có 24 hay 32 đặc trưng? Dữ liệu khai phá có phải tệp 50 cột của BI?

**Trả lời miệng.** Bảng 5.1 ghi `Results.csv` có 210.747 lượt × 48 cột. Ma trận `X` có **24 đặc trưng tổng cộng**, trong đó có tám đặc trưng lịch sử. Dòng “24 đặc trưng … + 8 biến lịch sử” trên slide 31 dễ bị hiểu thành 32. Chương 4 dùng bản xuất BI 50 cột.

**Nếu bị vặn.** Mở Bảng 5.2 hoặc danh sách `feature_cols` trong notebook để đếm. `y` là nhãn riêng. Mã cầu thủ có thể dùng làm khóa nhóm để xây lịch sử rồi loại khỏi `X`, cùng các mã nhận dạng khác và chỉ số của chính trận cần dự báo. **Mở:** mục 5.1.2 và 5.2.

### 4. Tính lịch sử bằng `shift(1)` có thực sự tránh nhìn tương lai không?

**Trả lời miệng.** Nhóm sắp theo ngày, mã trận, mã cầu thủ rồi tính theo nhóm cầu thủ. `shift(1)` lấy lần ra sân trước. `shift(1).rolling(5)` lấy tối đa năm lần trước. `cumsum() - current` loại phần đóng góp của lượt hiện tại khỏi tổng tích lũy. Báo cáo kiểm được 0 trường hợp một cầu thủ xuất hiện hai lần cùng ngày trong dữ liệu.

**Nếu bị vặn.** Nếu có hai lượt cùng ngày, thứ tự `Game_ID` chưa chắc phản ánh giờ bắt đầu. Chỉ dùng thông tin có thời điểm nhỏ hơn mốc dự báo. Kiểm bằng một cầu thủ, so dãy phút ba trận đầu và tính tay các cột lịch sử cho trận thứ ba. **Mở:** mục 5.2, bước 3.

### 5. Dùng kết quả các trận test trước để tạo biến lịch sử cho trận test sau có rò rỉ không?

**Trả lời miệng.** Giao thức trong Word là dự báo tuần tự, giữ mô hình cố định. Khi dự báo trận ngày D, đặc trưng chỉ sử dụng những lượt đã xảy ra trước D, kể cả lượt thuộc tập test. Cách đo này phù hợp khi dữ liệu trận trước đã có vào lúc dự báo và hệ thống cập nhật lịch sử giữa các trận.

**Nếu bị vặn.** Dự báo tất cả trận tương lai một lượt tại ngày 01/02 là bài toán khác. Khi đó lịch sử đóng băng tại mốc đó. Nếu nguồn tổng hợp có độ trễ, đưa độ trễ vào quy tắc chọn dữ liệu trước trận để mô phỏng điều kiện thực. **Mở:** mục 5.3, bước 1.

### 6. Bỏ `minutes_played` khỏi `X` đã đủ để cam kết không leakage chưa?

**Trả lời miệng.** Nhóm loại phút, bàn, kiến tạo và thẻ của trận hiện tại khỏi đầu vào, giữ các biến lịch sử trước trận. Encoder và imputer được khớp từ tập Train khi đánh giá cuối. Cần kiểm tra thêm thời điểm các cột hồ sơ thực sự có sẵn, nhất là `Squad_Size` hoặc thông tin CLB được lấy từ một bản chụp.

**Nếu bị vặn.** Với thuộc tính thay đổi theo thời gian, kiểm ngày hiệu lực và nối theo ngày trận. Nếu thiếu lịch sử hồ sơ, thử bỏ nhóm biến đó rồi đo lại. Các biện pháp này giúp tách tín hiệu hợp lệ khỏi thông tin có thể đã được cập nhật sau trận. **Mở:** mục 5.1.2, 5.2 và slide 31.

### 7. Test chia theo thời gian rồi, vì sao giảng viên vẫn có thể bắt lỗi kiểm tra chéo?

**Trả lời miệng.** Test cuối là tập theo thời gian. Bên trong Train, Decision Tree và LightGBM dò tham số bằng CV phân tầng 3 fold, còn Stacking tạo dự đoán ngoài fold bằng 5 fold phân tầng. Fold huấn luyện nội bộ có thể chứa trận xảy ra sau trận trong fold kiểm định. Bộ tiền xử lý cũng được khớp trên toàn Train trước bước CV.

**Nếu bị vặn.** Dùng các cửa sổ mở rộng theo **ngày hoặc trận**, chỉ huấn luyện trên giai đoạn trước và khớp encoder/imputer trong mỗi fold. Tạo dự đoán ngoài fold cho Stacking theo cùng thứ tự rồi mới chấm trên test cuối. So kết quả với giao thức cũ trước khi kết luận mức chênh. **Mở:** mục 5.4.7 và slide 36.

### 8. Accuracy 78,82% có đáng kể khi 66,50% tập test là lớp 1?

**Trả lời miệng.** Luôn đoán 1 cho 28.015/42.129 mẫu đúng, tức 66,50%. Quy tắc đoán bằng nhãn của lần ra sân trước đạt 75,04%, mặc định 1 cho 321 lượt test thiếu lịch sử. XGBoost đạt 78,82%, hơn quy tắc này **3,78 điểm phần trăm**, tương ứng thêm 1.593 dự đoán đúng.

**Nếu bị vặn.** Tỷ lệ 66,70% trên slide 31 là cho toàn bộ nguồn, còn 66,50% là trên test. Nếu hỏi ý nghĩa thống kê, tính khoảng tin cậy cho chênh lệch trên cùng mẫu, có tính đến nhiều lượt cùng trận và chuỗi của cùng cầu thủ. **Mở:** bảng 5.9 và slide 31–33.

### 9. XGBoost hay LightGBM tốt hơn? Vì sao Stacking có Recall cao mà Accuracy thấp hơn?

**Trả lời miệng.** XGBoost dẫn đầu Accuracy (78,82%) và F1 có trọng số (0,7812). LightGBM có ROC-AUC 0,8443 so với 0,8441 của XGBoost, chênh 21 dự đoán đúng và có thời gian fit đơn lẻ 1,46 giây so với 2,48 giây. Stacking có Recall lớp 1 cao nhất 90,76%, nhưng Recall lớp 0 chỉ 54,16%.

**Nếu bị vặn.** Chọn theo chi phí sai và mục tiêu. Nếu ưu tiên xếp hạng xác suất, xét AUC và kiểm độ hiệu chuẩn. Nếu ưu tiên phân loại ở một ngưỡng, so precision, recall và chi phí lỗi ở ngưỡng đó. Giá trị fit của LightGBM tách khỏi 64,93 giây dò tham số. **Mở:** bảng 5.9 và slide 32–33.

### 10. Đọc bốn ô trong ma trận nhầm lẫn XGBoost và giải thích lỗi nào quan trọng.

**Trả lời miệng.** Có 8.189 âm thật, 5.925 dương giả, 2.999 âm giả và 25.016 dương thật. Dương giả nghĩa là đoán từ 60 phút nhưng thực tế dưới 60. Recall lớp 1 là 25.016/28.015 ≈ 89,30%. Recall lớp 0 là 8.189/14.114 ≈ 58,02%.

**Nếu bị vặn.** Nếu dùng kết quả để ước lượng người có thể đảm nhận phần lớn thời lượng, dương giả và âm giả dẫn tới hai quyết định sai khác nhau. Xác định chi phí nghiệp vụ rồi chọn ngưỡng trên tập validation theo thời gian. Test cuối dùng để chấm ngưỡng đã chọn. **Mở:** mục 5.4.2.4 và slide 34.

### 11. Vì sao `player_prev_last_min` quan trọng? Biểu đồ permutation thuộc mô hình nào?

**Trả lời miệng.** Theo Bảng 5.6, hoán vị `player_prev_last_min` làm Accuracy của **Stacking** giảm 0,0612, còn hoán vị `player_prev_roll5_min` làm giảm 0,0480. Slide 34 đặt biểu đồ này cạnh ma trận nhầm lẫn **XGBoost**. Lịch sử phút gần đây mang tín hiệu dự báo trong thực nghiệm.

**Nếu bị vặn.** Độ giảm khi hoán vị thể hiện mức phụ thuộc của mô hình vào biến trên tập đánh giá, chưa xác lập tác động nhân quả. Các biến lịch sử có tương quan nên có thể chia sẻ hoặc thay thế tín hiệu. Thử bỏ cả nhóm đặc trưng lịch sử, huấn luyện lại và so với baseline trận trước để đo đóng góp. **Mở:** mục 5.4.3.5, bảng 5.6 và slide 34.

### 12. Mô hình có dùng được cho cầu thủ mới, giải khác hoặc mùa sau không?

**Trả lời miệng.** Kết quả hiện tại đo trên các lượt có mặt trong tập test theo thời gian của hai mùa và 12 giải có dữ liệu lượt ra sân. Một cầu thủ chưa có lịch sử sẽ thiếu các biến như phút trận trước và trung bình năm trận. Điền trung vị theo Train giúp mô hình nhận đầu vào, nhưng độ chính xác của nhóm này cần đo riêng.

**Nếu bị vặn.** Báo riêng hiệu suất nhóm chưa có lịch sử, nhóm ít lượt, theo giải và mùa. Nếu muốn đưa vào giải mới hoặc dự báo cầu thủ chưa xuất hiện trong train, giữ toàn bộ nhóm đó khỏi train trong một phép kiểm riêng. Nếu muốn đi đến triển khai trước trận, kiểm cả độ phủ dữ liệu đội hình và độ trễ nạp. **Mở:** mục 5.2, 5.3 và 5.4.7.
