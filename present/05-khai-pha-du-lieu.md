# Chương 5 — Khai phá dữ liệu và kiểm định mô hình

Xem slide 30–34, slide 36 và mục 5.1–5.4 của báo cáo Word. Khi cô hỏi về kết quả, em nói rõ mô hình dự báo cho ai, dùng thông tin tại thời điểm nào và được so với mốc nào.

### 1. Nhóm em dự báo ai đá chính, ai có ra sân hay ai thi đấu ít nhất 60 phút?

**Trả lời khi bảo vệ.** Dạ cô, mỗi dòng đầu vào đã là một lượt ra sân. Trong nhóm đó, em dự báo lượt nào có số phút từ 60 trở lên, với nhãn `High_Playing_Time = 1`. Ví dụ, một cầu thủ đá chính nhưng bị thay ở phút 30 thuộc lớp 0. Một cầu thủ dự bị vào sớm và đá đủ 60 phút thuộc lớp 1.

**Nếu cô hỏi có thể dùng cho cả danh sách đăng ký trước trận không.** Em cần thêm dữ liệu đội hình và những cầu thủ không được sử dụng. Sau đó em xác định lại mục tiêu, chẳng hạn dự báo có vào sân hay dự báo số phút trên toàn bộ danh sách. Kết quả hiện tại áp dụng cho các lượt đã ra sân. **Xem** mục 5.1, 5.2 và slide 31, 36.

### 2. Vì sao chia theo thời gian? Ngày 01/02/2024 nằm trong tập nào?

**Trả lời khi bảo vệ.** Em huấn luyện bằng 168.618 lượt từ 22/07/2022 đến **hết 01/02/2024**. Tập kiểm tra có 42.129 lượt, từ 02/02/2024 đến 02/06/2024. Như vậy mô hình học từ giai đoạn trước, rồi được chấm trên các trận diễn ra sau. Mọi lượt của cùng một trận nằm cùng một tập.

**Nếu cô hỏi chia ngẫu nhiên có sao không.** Ví dụ, một số lượt của trận tháng 4 có thể vào Train và những lượt khác của cùng trận vào Test. Khi đó phép kiểm không còn giống tình huống dự báo một trận chưa diễn ra. Nếu muốn kết luận ổn định hơn, em có thể lặp lại phép đánh giá ở các mốc thời gian khác. **Xem** mục 5.3 và slide 31.

### 3. Đầu vào có 48 hay 50 cột? Mô hình dùng 24 hay 32 đặc trưng?

**Trả lời khi bảo vệ.** Em phân biệt số cột **trong tệp CSV** với số cột **đưa vào mô hình**. Báo cáo Word và kết quả đã lưu trong notebook ghi `Results.csv` có 48 cột. Bản `Results.csv` hiện đi kèm bộ `Source/Data_Mining` có 50 cột khi đếm ở tiêu đề. Trong mã, em lấy đúng **24 đặc trưng tổng cộng**, gồm tám biến lịch sử. Nhãn `High_Playing_Time` được tách riêng.

**Nếu cô hỏi em chứng minh 24 cột thế nào.** Em mở `feature_cols` trong mã và xem `X_train.shape[1]` sau khi tạo dữ liệu. Ví dụ, `Player_ID` được dùng để nhóm lịch sử cho đúng người, còn các cột đưa vào mô hình là những biến như tuổi, phút của trận trước và trung bình phút các trận gần nhất. Slide ghi “24 đặc trưng + 8 biến lịch sử” dễ làm người xem cộng hai lần. **Xem** mục 5.1.2, 5.2 và slide 31.

### 4. `shift(1)` giúp em tạo lịch sử trước trận như thế nào?

**Trả lời khi bảo vệ.** Em sắp lượt theo thời gian trong từng nhóm cầu thủ rồi lùi một dòng. Ví dụ, cầu thủ đá 20 phút trận A và 80 phút trận B, trước khi dự báo trận C em biết phút trận trước là 80 và trung bình hai trận là 50. Phút của C chỉ được dùng để tạo nhãn của C hoặc lịch sử cho các trận sau.

**Nếu cô hỏi vì sao lùi trước khi tính trung bình.** Em dùng `shift(1).rolling(5)` để lấy tối đa năm lượt **trước** trận cần dự báo. Nếu em tính trung bình có cả lượt hiện tại rồi dùng ngay kết quả để dự báo lượt đó, đầu vào sẽ chứa thông tin chỉ có sau trận. Báo cáo ghi mỗi cầu thủ có tối đa một lượt trong ngày. Nếu sau này có nhiều lượt cùng ngày, em dùng giờ bắt đầu và thời điểm dữ liệu sẵn sàng để sắp đúng thứ tự. **Xem** mục 5.2, bước 3.

### 5. Có được dùng một trận trong Test để tạo lịch sử cho trận Test đến sau không?

**Trả lời khi bảo vệ.** Được trong cách kiểm tuần tự mà nhóm em dùng, nếu dữ liệu của trận trước đã có lúc dự báo. Ví dụ, em giữ nguyên mô hình đã huấn luyện. Khi dự báo trận 10/02, em có thể đưa kết quả trận 03/02 đã hoàn tất vào lịch sử, dù hai trận đều thuộc Test. Em không dùng kết quả trận 10/02 hoặc những trận sau đó.

**Nếu cô yêu cầu dự báo tất cả các trận ngay ngày 01/02.** Khi đó em chỉ dùng thông tin có sẵn đến ngày 01/02 và giữ lịch sử tại mốc đó. Nếu mô phỏng hệ thống cập nhật sau mỗi trận, em phải tính cả độ trễ công bố số liệu. Hai cách đặt thời điểm dự báo sẽ cho phép dùng lượng lịch sử khác nhau. **Xem** mục 5.3, bước 1.

### 6. Bỏ phút của trận đang dự báo rồi thì đã tránh được mọi rò rỉ dữ liệu chưa?

**Trả lời khi bảo vệ.** Em đã bỏ phút, bàn, kiến tạo và thẻ của trận đang dự báo. Em cũng chỉ dùng các lượt trước cho biến lịch sử, và khớp bộ mã hóa, điền khuyết từ Train khi chấm Test. Với trường hồ sơ thay đổi như `Squad_Size`, em cần kiểm thêm giá trị đó đã tồn tại tại ngày trận hay được chụp ở thời điểm sau.

**Nếu cô hỏi cách kiểm một trường cụ thể.** Ví dụ, nếu tháng 3 đội tăng đội hình từ 25 lên 30 người, dữ liệu dự báo trận tháng 1 cần dùng giá trị có hiệu lực trong tháng 1. Nếu nguồn chỉ có bản chụp hiện tại, em kiểm lại kết quả khi bỏ trường đó để biết mô hình phụ thuộc vào nó bao nhiêu. **Xem** mục 5.1.2, 5.2 và slide 31.

### 7. Test đã tách theo thời gian. Vì sao cách kiểm tra chéo trong Train vẫn bị góp ý?

**Trả lời khi bảo vệ.** Dạ cô, tập Test cuối thật sự nằm sau Train. Nhưng trong Train, nhóm em dùng các fold phân tầng để dò hoặc kết hợp mô hình. Vì các fold đó giữ tỷ lệ lớp, một fold dùng để học có thể chứa trận muộn hơn trận trong fold kiểm định. Bộ tiền xử lý cũng đã được khớp trên toàn Train trước bước kiểm tra chéo.

**Nếu cô hỏi cách làm chặt hơn.** Em chia các fold thành những khoảng thời gian. Ví dụ, em học từ tháng 8 đến tháng 10 rồi kiểm ở tháng 11. Fold sau mở rộng phần học đến tháng 11 rồi kiểm tháng 12. Mỗi fold khớp lại tiền xử lý riêng từ phần học. Sau khi chọn cấu hình, em dùng Test cuối để chấm kết quả. **Xem** mục 5.4.7 và slide 36.

### 8. Accuracy 78,82% có thuyết phục khi 66,50% tập Test vốn đã thuộc lớp 1?

**Trả lời khi bảo vệ.** Em so với hai cách làm đơn giản. Luôn đoán lớp 1 đạt 66,50%. Đoán theo nhãn của lần ra sân trước đạt 75,04%, mặc định chọn lớp 1 cho 321 lượt chưa có lịch sử. So với mốc thứ hai, XGBoost đạt 78,82%, cao hơn **3,78 điểm phần trăm**, tương ứng thêm 1.593 dự đoán đúng trên cùng 42.129 lượt.

**Nếu cô hỏi vậy mô hình có đáng dùng chưa.** Em sẽ xem kết quả theo từng lớp và theo từng giai đoạn, vì dự báo tốt nhóm đá lâu vẫn có thể bỏ sót nhiều lượt dưới 60 phút. Mức cải thiện này là kết quả trên tập Test của đồ án. Để đánh giá độ ổn định, em cần thêm các giai đoạn kiểm độc lập hoặc khoảng tin cậy có xét lượt chung trận và chung cầu thủ. **Xem** bảng 5.9 và slide 31–33.

### 9. Nếu phải chọn một mô hình, em chọn XGBoost, LightGBM hay Stacking?

**Trả lời khi bảo vệ.** Nếu mục tiêu là số dự đoán đúng tại ngưỡng đang dùng, em chọn XGBoost vì có Accuracy 78,82% và F1 có trọng số 0,7812, cao nhất trong bảng. Nếu bài toán ưu tiên xếp hạng xác suất, em xem thêm LightGBM vì AUC là 0,8443 so với 0,8441 của XGBoost. Hai mô hình chỉ chênh 21 dự đoán đúng trong lần kiểm này.

**Nếu cô hỏi vì sao Stacking có Recall cao mà không đứng đầu Accuracy.** Stacking nhận đúng 90,76% lượt từ 60 phút, nhưng chỉ nhận đúng 54,16% lượt dưới 60 phút. Accuracy tính cả hai lớp. Nếu cô quan tâm chi phí dự báo nhầm nhiều hơn thời gian chạy, em sẽ xem ma trận nhầm lẫn tại ngưỡng phù hợp. Còn khi so tốc độ, em tách thời gian khớp một lần khỏi thời gian dò tham số. **Xem** bảng 5.9 và slide 32–33.

### 10. Nếu cô chỉ vào ma trận nhầm lẫn, em giải thích bốn ô ra sao?

**Trả lời khi bảo vệ.** XGBoost đoán đúng 8.189 lượt dưới 60 phút và 25.016 lượt từ 60 phút. Có 5.925 lượt em đoán từ 60 phút nhưng thực tế thấp hơn, gọi là dương giả. Còn 2.999 lượt em đoán dưới 60 phút nhưng thực tế đạt ngưỡng, gọi là âm giả. Recall của nhóm từ 60 phút khoảng 89,30%, còn của nhóm dưới 60 phút khoảng 58,02%.

**Nếu cô hỏi lỗi nào đáng quan tâm.** Nếu dùng mô hình để lên kế hoạch thời lượng thi đấu, dương giả có thể khiến em kỳ vọng cầu thủ đá lâu hơn thực tế. Nếu muốn tìm đủ cầu thủ có khả năng đảm nhận nhiều phút, em quan tâm đến âm giả. Em sẽ đặt ngưỡng trên một tập kiểm định theo thời gian, rồi chấm một lần trên Test cuối. **Xem** mục 5.4.2.4 và slide 34.

### 11. Vì sao phút trận trước quan trọng? Biểu đồ đó thuộc mô hình nào?

**Trả lời khi bảo vệ.** Em đang đọc biểu đồ độ quan trọng của **Stacking**. Khi xáo giá trị phút trận trước giữa các dòng, Accuracy giảm 0,0612, tức 6,12 điểm phần trăm. Xáo trung bình phút năm lượt trước làm giảm 0,0480. Điều này cho thấy lịch sử phút thi đấu mang tín hiệu mà mô hình sử dụng. Trên slide 34, ma trận nhầm lẫn bên cạnh thuộc **XGBoost**.

**Nếu cô hỏi biến lịch sử thực sự giúp thêm bao nhiêu.** Vì phút trận trước và trung bình nhiều trận có thể đi cùng nhau, em sẽ thử bỏ cả nhóm biến lịch sử phút rồi huấn luyện lại. Em so với mô hình đầy đủ và với mốc dự báo theo lượt ra sân trước để biết việc thêm các biến có cải thiện kết quả không. **Xem** mục 5.4.3.5, bảng 5.6 và slide 34.

### 12. Có thể dùng kết quả này cho cầu thủ mới, giải khác hoặc mùa sau không?

**Trả lời khi bảo vệ.** Em mới đánh giá trên các lượt có ra sân trong giai đoạn Test, thuộc 12 giải có chi tiết lượt ra sân. Nếu một cầu thủ mới vào giải, em chưa có phút trận trước để dự báo. Bộ điền khuyết có thể giúp mô hình nhận dòng đó, nhưng em cần kiểm riêng độ chính xác của nhóm chưa có lịch sử.

**Nếu cô hỏi cách kiểm khả năng áp dụng.** Với mùa sau, em kiểm trên các trận của mùa chưa dùng để huấn luyện. Với giải mới, em có thể giữ toàn bộ giải đó làm tập kiểm. Với cầu thủ mới, em tách nhóm chưa có lượt nào trước ngày dự báo rồi báo kết quả riêng. Khi muốn áp dụng cho cả đội hình đăng ký, em còn cần dữ liệu về người không vào sân. **Xem** mục 5.2, 5.3 và 5.4.7.
