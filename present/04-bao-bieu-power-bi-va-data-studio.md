# Chương 4 — Báo biểu Power BI và Google Data Studio

Dùng `power-bi/final.pbix` hoặc bản PDF xuất từ tệp đó khi đối chiếu với slide 24–29 và mục 4.1–4.2 của báo cáo Word. Các số dưới đây được kiểm lại trên `Football_Report_Data.csv`. Khi cô hỏi về một chỉ số, em nói rõ chỉ số đếm gì, tính trên những dòng nào và dùng một ví dụ để chứng minh.

### 1. Vì sao nhóm em xuất CSV khi đã có kho SQL và cube? Ba báo biểu có bị trùng nhau không?

**Trả lời khi bảo vệ.** Dạ cô, nhóm em dùng **một truy vấn SQL để xuất cùng một bản dữ liệu cho Power BI và Data Studio**. Truy vấn giữ một dòng cho mỗi lượt ra sân, rồi ghép thêm tên cầu thủ, CLB, giải, ngày và tỷ số. Em kiểm tệp xuất có 210.747 dòng và đúng 210.747 mã `Appearance_ID` khác nhau. Vì hai công cụ đọc từ cùng bản CSV, em có một mốc chung để kiểm các công thức và bộ lọc. Cube ở Chương 3 dùng để trả lời các truy vấn OLAP, còn Chương 4 dùng dữ liệu xuất từ kho để người xem tự lọc và đọc các báo biểu.

Ba trang trả lời ba câu hỏi. Trang **Grouping and Totals** cho em biết giải hay CLB có bao nhiêu trận, bàn và kiến tạo. Trang **Player Profiles and Participation** cho em xem ai ra sân, bao nhiêu lượt và bao nhiêu phút. Trang **Home vs Away Managers and Performance** cho em xem chênh lệch tỷ số giữa hai phía và đọc kết quả theo HLV ở mỗi phía.

**Nếu cô hỏi vì sao chọn cách này thay vì kết nối trực tiếp.** Với đồ án, một bản CSV cố định giúp em tái lập đúng số đã chụp trên cả hai công cụ. Đổi lại, dữ liệu mới trong kho chỉ lên báo biểu sau khi em xuất lại và cập nhật nguồn. Với báo biểu cần cập nhật thường xuyên, em sẽ dùng một nguồn được làm mới định kỳ để tránh mỗi công cụ giữ một bản khác nhau. **Xem** mục 4.1.1, 4.2.1 và slide 24–29.

### 2. Vì sao báo biểu đếm 6.965 trận? Đổi đội nhà và đội khách có làm hai trận bị gộp không?

**Trả lời khi bảo vệ.** Dạ cô, em phân biệt hai bước.

1. **Từ 7.280 trận trong kho xuống 6.965 trận xuất hiện trong báo biểu.** Bảng trận có 7.280 `Game_ID` khác nhau. Trong đó, 315 trận không có lượt ra sân nào trong tệp báo biểu, gồm 282 trận UCOL, 29 trận TR1 và 4 trận EL. Vì báo biểu bắt đầu từ dữ liệu lượt ra sân, em chỉ thấy 6.965 mã trận còn lại.
2. **Từ 210.747 dòng lượt ra sân đếm ra 6.965 trận.** Một trận có nhiều cầu thủ của cả hai đội vào sân, nên cùng một `Game_ID` xuất hiện trên nhiều dòng hợp lệ. Em dùng `DISTINCTCOUNT(Game_ID)` trong Power BI và `COUNT_DISTINCT(Game_ID)` trong Data Studio để mỗi mã chỉ được đếm một lần.

| Ngày | Game_ID | Đội nhà | Đội khách | Lượt trong CSV |
| --- | --- | --- | --- | ---: |
| 05/08/2022 | `3836749` | SC Heerenveen | Sparta Rotterdam | 29 |
| 15/04/2023 | `3852762` | Sparta Rotterdam | SC Heerenveen | 31 |

Ở trận `3836749`, cả 13 lượt của Heerenveen và 16 lượt của Sparta đều giữ nguyên cùng đội nhà và đội khách trong hồ sơ trận. Trên một dòng của Sparta, `Club_ID` là Sparta, `Opponent_Club_ID` là Heerenveen và `Match_Venue` là “Sân khách”. Hai trường đội nhà và đội khách của trận vẫn giữ nguyên. Trận `3852762` diễn ra ngày khác và hai đội đổi sân. Em vẫn đếm **hai trận**, vì chúng có hai `Game_ID` khác nhau.

**Nếu cô hỏi các trận này có bị hủy hết không.** Em đã so theo mã trận và xác nhận cả 315 mã đều vắng ngay trong `appearances.csv` nguồn. Khi đối chiếu hồ sơ, em thấy hai trường hợp dưới đây.

- **282 trận Conference League và 4 trận Europa League thiếu chi tiết lượt ra sân trong nguồn.** Ví dụ chung kết Conference League ngày 29/05/2024 có mã `4344180` trong `games.csv`. Olympiacos thật sự thắng Fiorentina 1–0 sau hiệp phụ, và UEFA có biên bản ghi đội hình. Tệp `appearances.csv` nguồn vẫn không có dòng nào cho mã trận đó. [Biên bản trận chung kết của UEFA](https://www.uefa.com/newsfiles/uefaeuropaconferenceleague/2024/2039972_FR.pdf#page=1)
- **29 trận Süper Lig được xử thắng 3–0 mà không thi đấu.** Đây là các trận liên quan Hatayspor và Gaziantep FK sau khi hai đội rút lui vì động đất năm 2023. Ví dụ Gaziantep – Galatasaray có mã `3860372` và kết quả chính thức 0–3. Hồ sơ trận được lưu để ghi kết quả giải đấu, còn lượt ra sân không phát sinh. [Quyết định xử thắng của TFF](https://www.tff.org/default.aspx?ftxtID=39572&pageID=687) · [Kết quả Gaziantep – Galatasaray](https://www.tff.org/Default.aspx?hafta=24&pageId=1628)

Khi cô hỏi vì sao vẫn giữ trong kho, em dùng hồ sơ trận cho câu hỏi về lịch và kết quả chính thức. Với chỉ số cầu thủ, em chỉ tổng hợp từ các lượt được ghi nhận. Muốn đếm riêng số trận thi đấu thực tế, em cần phân biệt thêm trạng thái xử thắng.

**Nếu cô hỏi vì sao dòng tổng trong Matrix khác cộng hai CLB.** Lọc riêng trận `3836749` thì mỗi CLB hiện 1 trận. Dòng tổng đếm tập mã trận của cả hai đội, chỉ có `3836749`, nên kết quả vẫn là 1. Số lượt của hai đội cộng được thành 29 vì mỗi lượt là một quan sát riêng. **Xem** mục 4.1.1, 4.1.2.2 và 4.2.2.2.

### 3. Chỉ số 490 HLV lấy từ đâu? 490 có phải số người được xác minh không?

**Trả lời khi bảo vệ.** Em lấy **tên HLV tại trận của CLB mà cầu thủ đại diện**. Trong truy vấn xuất CSV, nếu `Club_ID` của lượt khớp đội nhà thì em lấy `Home_Club_Manager_Name`. Nếu khớp đội khách thì lấy `Away_Club_Manager_Name`. Ví dụ, ở trận `3836749`, các lượt của SC Heerenveen nhận tên Kees van Wonderen, còn các lượt của Sparta Rotterdam nhận tên Maurice Steijn. Hai cột gốc có trong `games.csv` bản 679. [Tải games.csv bản 679 để kiểm tra cột L và M](https://api.kaggle.com/v1/datasets/download/davidcariboo/player-scores/games.csv?datasetVersionNumber=679)

SQL bỏ khoảng trắng thừa và gán `Unknown Coach` khi thiếu tên. Tệp có 58 lượt mang giá trị này. Hai công cụ bỏ nhóm chưa biết khi đếm, rồi gộp các chuỗi tên giống nhau. Kết quả **490 là số tên HLV khác nhau quan sát được** trong các lượt, vì tệp đang dùng tên làm khóa đếm.

**Nếu cô hỏi có thể gọi là 490 người không.** Em sẽ nói rõ đây là phép đếm theo tên. Hai người trùng tên sẽ được tính chung, và một người xuất hiện dưới nhiều cách viết có thể được tính nhiều lần. Muốn đếm theo danh tính, em cần mã HLV hoặc dữ liệu đối chiếu danh tính. **Xem** mục 4.1.2.2, 4.2.2.2 và truy vấn xuất CSV.

### 4. Thẻ 211K và biểu đồ chân thuận đang đếm chính xác điều gì?

**Trả lời khi bảo vệ.** Dạ cô, `Appearances` bằng 1 trên mỗi dòng, nên thẻ cộng được **210.747 lượt**, hiển thị gọn thành 211K. Tương tự, 14M là cách hiển thị gọn của **13.562.727 phút**. Trên biểu đồ chân thuận, một hậu vệ thuận chân trái đá 20 trận đóng góp 20 lượt cho nhóm đó. Nếu cô hỏi có bao nhiêu hậu vệ thuận chân trái, em phải lọc nhóm rồi đếm `Player_ID` duy nhất.

Riêng nhóm hậu vệ có 43.965 lượt thuận phải, 25.426 lượt thuận trái và 1.127 lượt thuận cả hai chân. Có thêm 152 lượt thiếu chân thuận bị loại khỏi biểu đồ. Nếu cô hỏi tỷ lệ trong nhóm **đã biết chân thuận**, em tính `25.426 / 70.518 ≈ 36,06%`. Mẫu số 70.518 là tổng ba nhóm đang hiện.

**Nếu cô thấy tổng các thanh thấp hơn thẻ.** Em kiểm phần lọc của biểu đồ. Thẻ đếm toàn bộ lượt đang được chọn, còn biểu đồ loại dòng thiếu `Foot`. Bỏ phần lọc hoặc hiển thị riêng nhóm “chưa biết” sẽ làm rõ số chênh. **Xem** mục 4.1.3.2–4.1.3.3 và slide 26.

### 5. Vì sao một cầu thủ có hai dòng trong cùng mùa? Làm sao chứng minh dữ liệu không bị nhân đôi?

**Trả lời khi bảo vệ.** Bảng Player Profile của em gom lượt theo tên, **tuổi tại ngày trận** và mùa giải. SQL tính tuổi từ năm thi đấu trừ năm sinh, rồi trừ thêm 1 nếu trận diễn ra trước sinh nhật trong năm đó. Ví dụ Aaron Appindangoyé ở mùa 2022/2023 có 10 lượt, 600 phút lúc 30 tuổi và 8 lượt, 720 phút lúc 31 tuổi. Kiểm theo mã lượt cho thấy hai nhóm cộng thành **18 lượt và 1.320 phút** trong mùa.

**Nếu cô muốn mỗi cầu thủ một dòng.** Khi em tổng hợp theo người và mùa, em dùng `Player_ID` để tránh gộp người trùng tên. Nếu vẫn cần cột tuổi, em phải công bố một ngày tham chiếu, chẳng hạn tuổi vào đầu mùa. Chọn tuổi làm nhóm như trong báo biểu hiện tại phù hợp khi cô muốn xem cầu thủ chơi bao nhiêu ở từng độ tuổi. **Xem** mục 4.1.3.5 và bảng 4.5.

### 6. Tháng 10 có nhiều lượt ra sân hơn tháng 6–7. Em kiểm thế nào trước khi nói là do nghỉ hè?

**Trả lời khi bảo vệ.** Em đếm thêm số trận có lượt ra sân của từng nhóm tháng. Trong CSV, tháng 10 có **27.327 lượt trên 923 trận**, tháng 6 có **1.466 lượt trên 47 trận**, tháng 7 có **957 lượt trên 32 trận**. Chia ra lần lượt khoảng **29,61**, **31,19** và **29,91 lượt/trận**. Vì số lượt mỗi trận khá gần nhau, chênh lệch tổng lượt trong biểu đồ chủ yếu đến từ việc tháng 10 có nhiều trận được ghi nhận hơn.

**Nếu cô hỏi lịch nghỉ hè có phải nguyên nhân không.** Lịch nghỉ hè là một giả thuyết. Biểu đồ hiện gộp cùng số tháng qua các năm, trong khi phạm vi bắt đầu ngày 22/07/2022 và kết thúc ngày 02/06/2024. Muốn kiểm tác động của lịch, em sẽ tách theo năm và giải, so các khoảng có độ phủ tương đương rồi đối chiếu số trận với lịch giải. **Xem** mục 4.1.3.4, 4.2.3.4 và slide 26.

### 7. Vì sao thẻ hiện 1,61 và 1,26? Nếu nói “bàn mỗi trận” thì con số đúng là bao nhiêu?

**Trả lời khi bảo vệ.** Dạ cô, **thẻ đang lấy trung bình tỷ số trên từng dòng lượt ra sân**. Tỷ số của một trận lặp lại trên mọi lượt của trận đó. Ví dụ, trận có 30 lượt được tính trọng số gấp đôi trận có 15 lượt. Em kiểm lại phía nhà là `339.259 / 210.747 ≈ 1,6098`, phía khách là `266.140 / 210.747 ≈ 1,2628`. Làm tròn hai chữ số cho ra 1,61 và 1,26 như trên bản PDF.

Nếu cô hỏi **trung bình mỗi trận**, em lấy đúng một cặp tỷ số cho mỗi `Game_ID` rồi chia cho **6.965 trận** có trong CSV. Khi đó phía nhà là khoảng **1,6036** và phía khách khoảng **1,2613**. Em sẽ gọi đúng tên hai phép tính để người xem hiểu mẫu số mình đang dùng.

**Nếu cô hỏi sửa báo biểu thế nào.** Nếu mục tiêu là bàn theo trận, em tạo độ đo lặp qua các `Game_ID` khác nhau trong phạm vi đang lọc và lấy một tỷ số đã kiểm tra của mỗi trận trước khi tính trung bình. Nếu mục tiêu là toàn bộ 7.280 trận trong kho, em lấy số liệu cấp trận từ `DIM_Game`. **Xem** mục 4.1.4.2, 4.1.4.9 và trang 3 của `final.pdf`.

### 8. Vì sao chọn “Sân nhà” mà thẻ bàn đội khách vẫn còn số? Em đọc biểu đồ phân tán ra sao?

**Trả lời khi bảo vệ.** Bộ lọc `Match_Venue` chọn **phía của lượt ra sân**, còn hai cột bàn vẫn là **hai phần của cùng một tỷ số**. Ví dụ trận `3836752`, PSV thắng FC Emmen 4–1. Chọn “Sân nhà” giữ 16 lượt của PSV. Mỗi dòng đó vẫn mang cặp tỷ số 4 và 1, nên nếu chỉ xem trận này, thẻ phía khách vẫn hiện 1. Điều đó phù hợp với ý nghĩa của bộ lọc.

Trên biểu đồ phân tán, mỗi điểm là một giải. Trục ngang là trung bình bàn phía nhà, trục dọc là phía khách, còn kích thước điểm biểu thị số lượt. Ví dụ điểm Bundesliga có tọa độ khoảng **(1,8431, 1,3672)** và kích thước dựa trên **18.938 lượt**. Em đọc hai tọa độ để so mức ghi bàn, còn kích thước để xem khối lượng dữ liệu của giải.

**Nếu cô chỉ vào một điểm lớn và hỏi có phải đội nhà ghi nhiều bàn hơn.** Em xem vị trí điểm so với đường tưởng tượng `X = Y`. Nếu `X > Y` thì chỉ số phía nhà lớn hơn. Điểm lớn chỉ cho biết có nhiều lượt được dùng trong phép tính. **Xem** mục 4.1.4.1–4.1.4.3 và bảng 4.6.

### 9. Top 10 HLV có đủ căn cứ để xếp ai giỏi nhất không? Phần trăm trên donut có ý nghĩa gì?

**Trả lời khi bảo vệ.** Em dùng Top 10 để tìm những tên HLV có mức bàn trung bình cao nhất ở **phía tương ứng**. Ví dụ, Markus Pflanz đứng đầu phía nhà với **5,00**, nhưng trong CSV chỉ có **một trận sân nhà** của ông, mã `3851351`, kết thúc 5–0. Trận đó có 31 dòng lượt. Tương tự, Chris van der Weerden có **4,00** phía khách từ một trận sân khách, mã `3852759`, kết thúc 1–4. Hai ví dụ giải thích vì sao Top 10 này mô tả kết quả trong mẫu, với độ chắc chắn còn phụ thuộc số trận.

Nhãn **14,35%** trên lát của Markus Pflanz cho biết 5,00 chiếm bao nhiêu trong tổng các giá trị trung bình đang vẽ. Muốn so mức ghi bàn, em đọc 5,00 và số trận đi kèm. Nếu cô hỏi tỷ lệ thắng hay đóng góp bàn trong cả giải, em cần tính một chỉ số riêng cho câu hỏi đó.

**Nếu cô hỏi cải thiện để xếp hạng đáng tin hơn.** Em đưa số trận ngay cạnh tên HLV và tính trung bình mỗi trận một lần. Nếu lọc tối thiểu năm trận chẳng hạn, hai trường hợp đứng đầu ở trên sẽ rời danh sách. Để so khả năng HLV chặt hơn, em còn cần xét sức mạnh đội, đối thủ và giải đấu. **Xem** mục 4.1.4.4–4.1.4.9 và trang 3 của `final.pdf`.

### 10. Em chứng minh Power BI và Data Studio cho cùng kết quả như thế nào?

**Trả lời khi bảo vệ.** Em dùng một bảng mốc lấy từ CSV và kiểm trên **cùng bộ lọc**. Em bắt đầu toàn bộ dữ liệu, sau đó chọn Bundesliga, rồi chọn thêm Heidenheim. Khi hai công cụ cùng phạm vi, số cần đối chiếu là những giá trị dưới đây.

| Phạm vi | Trận có lượt | Tên HLV hợp lệ | Bàn | Kiến tạo |
| --- | ---: | ---: | ---: | ---: |
| Toàn bộ CSV | 6.965 | 490 | 19.173 | 14.739 |
| Bundesliga | 612 | 39 | 1.906 | 1.595 |
| Heidenheim trong Bundesliga | 34 | 2 | 46 | 41 |

Em so từng cột vì bốn chỉ số có hai cách tổng hợp. Trận và tên HLV đếm phân biệt, còn bàn và kiến tạo dùng tổng. Với Báo biểu 3, em so thêm hai thẻ Average và tọa độ của một giải. Khớp ở những lát cắt đó cho em bằng chứng về cách tính và áp bộ lọc đã kiểm tra.

**Nếu cô cho số trận khớp mà tổng bàn bị gấp đôi.** Em kiểm `COUNT(*)` với số mã `Appearance_ID` duy nhất trước. Nếu một CSV bị nhập lặp, mã trận vẫn như cũ nhưng mỗi dòng bàn xuất hiện hai lần. Nếu không trùng dòng, em lần lượt xem phép tổng hợp của chỉ số, các bộ lọc riêng của biểu đồ và cách hiển thị số rút gọn. **Xem** mục 4.1.2.8, bảng 4.3 và mục 4.2.2–4.2.4.

### 11. Vì sao mở dấu cộng trong Matrix mà thẻ không đổi, còn chọn CLB ở slicer thì thẻ đổi?

**Trả lời khi bảo vệ.** Em dùng dấu cộng để **mở cấp hiển thị**. Ví dụ, sau khi lọc Bundesliga, thẻ toàn trang đang là 612 trận. Em mở Bundesliga trong Matrix để thấy Heidenheim có 34 trận. Thẻ vẫn là 612 vì bộ lọc của trang vẫn là Bundesliga. Khi em chọn Heidenheim ở slicer CLB, thẻ mới tính lại trên phạm vi 34 trận.

**Nếu cô hỏi drill-down khác gì.** Drill-down đi sâu từ một cấp sang cấp dưới, chẳng hạn từ loại giải đến quốc gia rồi đến tên giải. Slicer đặt điều kiện lên dữ liệu, chẳng hạn chỉ giữ Bundesliga. Khi demo, em nói mình đang đổi mức chi tiết hay đang đổi phạm vi, và kiểm tương tác của visual nếu thao tác có lọc sang biểu đồ khác. **Xem** mục 4.1.2.3, 4.1.2.7–4.1.2.8 và mục 4.2.2.2.

### 12. Nếu chỉ được chọn một công cụ, em chọn Power BI hay Data Studio?

**Trả lời khi bảo vệ.** Với buổi bảo vệ cần mở truy vấn, kiểm kiểu dữ liệu, giải thích DAX và xem tổng phụ trong Matrix, em chọn **Power BI Desktop** vì đó là cách nhóm em đang xây và kiểm các chỉ số. Nếu mục tiêu là gửi một báo biểu web để người xem tự lọc, em chọn **Data Studio** với quyền xem phù hợp. Đồ án làm trên cả hai để kiểm xem cùng một tập dữ liệu và cùng một định nghĩa chỉ số có cho kết quả nhất quán hay không.

**Nếu cô hỏi hai bản có cần giống hệt giao diện.** Em đối chiếu theo câu hỏi nghiệp vụ, công thức và cấp dữ liệu. Ví dụ, nếu Power BI đang hiện lượt theo tháng còn một ảnh Data Studio hiện phút theo năm, em phải đưa hai bên về cùng chỉ số và cùng cấp thời gian rồi mới so. Các mốc đối chiếu cho biết số nào đã được kiểm, còn khả năng mở rộng và tốc độ cần một phép đo riêng. **Xem** mục 4.2.1–4.2.4 và slide 29.
