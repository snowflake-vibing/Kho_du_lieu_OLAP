# Chương 5 — Khai phá dữ liệu và kiểm định mô hình

Xem slide 30–34, slide 36 và mục 5.1–5.4 trong báo cáo Word. Khi được hỏi về chất lượng dự báo, nêu rõ mô hình dự báo cho ai, ở thời điểm nào và hơn mốc so sánh bao nhiêu.

### 1. Mô hình dự báo đá chính, có ra sân hay thi đấu ít nhất 60 phút?

**Trả lời khi bảo vệ.** Bảng đầu vào chỉ có các lượt của cầu thủ đã ra sân. Với những lượt đó, nhóm gán `High_Playing_Time = 1` nếu đá từ 60 phút trở lên. Một cầu thủ đá chính có thể bị thay ở phút 30, trong khi cầu thủ dự bị vào sớm có thể tích lũy đủ 60 phút. Vì vậy cần gọi đúng mục tiêu là dự báo thời lượng trong nhóm có ra sân.

**Nếu được hỏi tiếp.** Nếu muốn dự báo cho tất cả cầu thủ đăng ký, cần thêm các trường hợp không vào sân và xác định lại nhãn. Mốc 60 phút do đồ án chọn để định nghĩa bài toán. Nếu đổi ngưỡng, tập nhãn và kết quả đánh giá cũng thay đổi. **Xem** mục 5.1, 5.2 và slide 31, 36.

### 2. Vì sao chia dữ liệu theo thời gian? Ngày 01/02/2024 thuộc tập nào?

**Trả lời khi bảo vệ.** Nhóm dùng 168.618 lượt từ 22/07/2022 đến hết 01/02/2024 để huấn luyện. 42.129 lượt từ 02/02/2024 đến 02/06/2024 dùng để kiểm tra. Cách chia theo ngày giúp mô phỏng tình huống học từ những trận đã biết rồi dự báo giai đoạn sau. Các lượt thuộc cùng trận đi về cùng một phía.

**Nếu được hỏi tiếp.** Chia ngẫu nhiên có thể đưa các lượt của cùng một trận vào hai tập hoặc cho mô hình học trận diễn ra sau của cùng cầu thủ. Một lần chia theo thời gian mới kiểm được một giai đoạn. Muốn biết kết quả có ổn định qua các mùa, có thể đánh giá thêm ở nhiều mốc thời gian. **Xem** mục 5.3 và slide 31.

### 3. Có 24 hay 32 đặc trưng? Tệp phân tích có phải CSV 50 cột của Power BI không?

**Trả lời khi bảo vệ.** Bảng 5.1 của báo cáo ghi đầu vào mô hình là `Results.csv`, 210.747 lượt và 48 cột. Sau tiền xử lý, danh sách `feature_cols` dùng **24 đặc trưng tổng cộng**, gồm tám biến lịch sử. Nhãn `y` nằm riêng. Tệp CSV báo biểu Chương 4 có 50 cột.

**Nếu được hỏi tiếp.** Cụm “24 đặc trưng … + 8 biến lịch sử” trên slide dễ bị hiểu thành 32. Mở danh sách cột mô hình để đếm. `Player_ID` được dùng để nhóm lịch sử của đúng cầu thủ, rồi loại khỏi đầu vào dự báo cùng các mã định danh khác và các chỉ số của trận đang dự báo. **Xem** mục 5.1.2 và 5.2.

### 4. Vì sao dùng `shift(1)` để tạo biến lịch sử?

**Trả lời khi bảo vệ.** Sắp các lượt của từng cầu thủ theo thời gian rồi lùi dữ liệu đi một lượt. Ví dụ cầu thủ đã đá 20 phút ở trận A và 80 phút ở trận B, thì trước trận C, số phút trận gần nhất là 80 và trung bình hai trận là 50. Chưa đưa phút của trận C vào đặc trưng dùng để dự báo chính trận C.

**Nếu được hỏi tiếp.** `shift(1).rolling(5)` lấy tối đa năm lượt trước. Tổng tích lũy dùng quy tắc bỏ lượt hiện tại. Báo cáo ghi không có trường hợp một cầu thủ có hai lượt cùng ngày. Nếu dữ liệu sau này có, cần dùng thời điểm bắt đầu hoặc mốc thông tin đã công bố vì mã trận có thể không theo thứ tự giờ. **Xem** mục 5.2, bước 3.

### 5. Dùng trận test đã diễn ra để dự báo trận test tiếp theo có rò rỉ dữ liệu không?

**Trả lời khi bảo vệ.** Trong phép kiểm của đồ án, mô hình đã huấn luyện được giữ cố định. Đến ngày D, nhóm cập nhật lịch sử bằng những trận đã diễn ra trước D. Nếu trận ngày 3/2 đã kết thúc và dữ liệu đã có, dùng trận đó để dự báo ngày 10/2 phù hợp với cách vận hành tuần tự, kể cả khi cả hai ngày thuộc tập test.

**Nếu được hỏi tiếp.** Nếu yêu cầu dự báo toàn bộ phần còn lại của mùa ngay tại 01/02, phải đóng băng lịch sử ở mốc đó. Khi đánh giá hệ thống cập nhật tuần tự, cần tính đến độ trễ công bố dữ liệu để tránh sử dụng kết quả chưa có tại giờ dự báo. **Xem** mục 5.3, bước 1.

### 6. Bỏ phút thi đấu của trận hiện tại khỏi đầu vào đã đủ để tránh rò rỉ chưa?

**Trả lời khi bảo vệ.** Nhóm loại phút, bàn, kiến tạo và thẻ của trận đang dự báo. Những biến lịch sử chỉ dùng thông tin trước trận. Trong phép đánh giá cuối, bộ mã hóa và điền giá trị thiếu học từ tập Train. Tuy vậy, có trường hồ sơ có thể được cập nhật sau trận, chẳng hạn quy mô đội hình trong một bản chụp.

**Nếu được hỏi tiếp.** Với mỗi biến thay đổi theo thời gian, hỏi liệu giá trị đó đã có tại lúc dự báo chưa. Nếu có ngày hiệu lực, nối đúng hồ sơ theo ngày trận. Nếu chưa xác định được thời điểm của bản chụp, thử bỏ biến đó rồi đánh giá chênh lệch kết quả. **Xem** mục 5.1.2, 5.2 và slide 31.

### 7. Test đã tách theo thời gian. Vì sao cách kiểm tra chéo trong Train vẫn bị góp ý?

**Trả lời khi bảo vệ.** Tập Test cuối nằm sau tập Train. Nhưng khi dò tham số Decision Tree và LightGBM hoặc tạo dự đoán ngoài fold cho Stacking, nhóm dùng các fold phân tầng bên trong Train. Một fold huấn luyện có thể chứa trận xảy ra sau trận trong fold kiểm định. Bộ tiền xử lý cũng được khớp trên toàn Train trước bước chia fold.

**Nếu được hỏi tiếp.** Cách sát thực tế hơn là chia fold theo ngày hoặc trận, học trên phần trước và kiểm ở phần sau. Trong mỗi fold cần khớp lại bộ mã hóa và điền khuyết chỉ từ phần học. Sau khi chọn cấu hình, tập Test cuối vẫn dùng để đánh giá giai đoạn tương lai. **Xem** mục 5.4.7 và slide 36.

### 8. Accuracy 78,82% có tốt khi 66,50% mẫu Test thuộc lớp 1?

**Trả lời khi bảo vệ.** Luôn đoán lớp 1 đạt 66,50%. Mốc khó hơn là đoán theo lần ra sân trước, đạt 75,04%. XGBoost đạt 78,82%, cao hơn mốc này **3,78 điểm phần trăm**, tức thêm 1.593 lượt dự đoán đúng trên cùng 42.129 lượt. Quy tắc lần trước mặc định đoán 1 cho 321 lượt Test chưa có lịch sử.

**Nếu được hỏi tiếp.** 66,70% ở slide 31 là tỷ lệ lớp 1 trên toàn bộ dữ liệu. 66,50% là tỷ lệ trên riêng tập Test. Nếu muốn kết luận chênh lệch có ổn định hay không, xem thêm hiệu suất qua các giai đoạn và khoảng tin cậy cho so sánh trên cùng tập, có xét nhiều lượt chung trận hoặc chung cầu thủ. **Xem** bảng 5.9 và slide 31–33.

### 9. XGBoost hay LightGBM tốt hơn? Vì sao Stacking có Recall cao nhưng Accuracy thấp hơn?

**Trả lời khi bảo vệ.** XGBoost cao nhất về Accuracy, 78,82%, và F1 có trọng số, 0,7812. LightGBM có ROC-AUC 0,8443, nhỉnh hơn 0,8441 của XGBoost. Hai mô hình chênh 21 dự đoán đúng. Stacking nhận ra 90,76% các lượt thật sự đá ít nhất 60 phút, nhưng chỉ nhận ra 54,16% các lượt dưới 60 phút, nên tổng số dự đoán đúng thấp hơn.

**Nếu được hỏi tiếp.** Nếu mục tiêu là xếp hạng xác suất, nhìn AUC và kiểm xác suất có được hiệu chuẩn tốt không. Nếu cần quyết định theo ngưỡng, xem chi phí của các dự đoán sai. Khi so thời gian, 1,46 giây của LightGBM và 2,48 giây của XGBoost là thời gian fit một lần. 64,93 giây dò tham số của LightGBM được ghi riêng. **Xem** bảng 5.9 và slide 32–33.

### 10. Đọc bốn ô trong ma trận nhầm lẫn XGBoost như thế nào?

**Trả lời khi bảo vệ.** Mô hình dự báo đúng 8.189 lượt dưới 60 phút và 25.016 lượt từ 60 phút. Có 5.925 lượt dự báo từ 60 phút nhưng thực tế đá ít hơn, và 2.999 lượt thuộc trường hợp ngược lại. Vì vậy Recall lớp từ 60 phút là 25.016/28.015, khoảng 89,30%. Recall lớp dưới 60 phút là 8.189/14.114, khoảng 58,02%.

**Nếu được hỏi tiếp.** Nếu cần tránh kỳ vọng sai rằng cầu thủ có thể đá phần lớn trận, hãy ưu tiên giảm dương giả. Nếu muốn tránh bỏ sót cầu thủ có thể đá lâu, quan tâm âm giả. Chọn ngưỡng trên tập kiểm định theo thời gian rồi chấm kết quả cuối trên Test. **Xem** mục 5.4.2.4 và slide 34.

### 11. Vì sao phút của trận trước có độ quan trọng cao? Biểu đồ đó thuộc mô hình nào?

**Trả lời khi bảo vệ.** Ở **Stacking**, khi xáo giá trị `player_prev_last_min` giữa các dòng, Accuracy giảm 0,0612. Xáo `player_prev_roll5_min` làm giảm 0,0480. Kết quả cho thấy mô hình đang tận dụng lịch sử phút ra sân. Slide 34 đặt biểu đồ độ quan trọng của Stacking cạnh ma trận nhầm lẫn của **XGBoost** nên cần đọc đúng tên.

**Nếu được hỏi tiếp.** Phép xáo cho thấy biến đang giúp mô hình dự báo trên tập kiểm tra. Để xem nhóm biến này cải thiện bao nhiêu khi có tương quan với nhau, bỏ cả nhóm phút lịch sử, huấn luyện lại rồi so với mô hình đầy đủ và mốc dự báo theo lần ra sân trước. **Xem** mục 5.4.3.5, bảng 5.6 và slide 34.

### 12. Mô hình có dùng được với cầu thủ mới, giải khác hoặc mùa sau không?

**Trả lời khi bảo vệ.** Kết quả hiện tại đo trên các lượt đã ra sân ở giai đoạn Test, trong 12 giải có dữ liệu lượt ra sân. Cầu thủ mới thiếu các biến như phút trận trước hoặc trung bình năm trận. Việc điền giá trị thiếu giúp đưa dòng đó vào mô hình, nhưng cần đo riêng độ chính xác của các cầu thủ ít hoặc chưa có lịch sử.

**Nếu được hỏi tiếp.** Có thể báo cáo điểm theo giải, theo mùa và theo mức độ đầy đủ của lịch sử. Nếu mục tiêu là dự báo ở một giải chưa từng học, giữ giải đó khỏi huấn luyện để kiểm tra riêng. Nếu muốn dùng cho toàn bộ danh sách trước trận, cần thêm dữ liệu người đăng ký và xác định khi nào dữ liệu sẵn sàng. **Xem** mục 5.2, 5.3 và 5.4.7.
