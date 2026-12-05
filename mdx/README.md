# 15 truy vấn MDX trên kho dữ liệu Transfermarkt

Bộ truy vấn chạy trên cube `[DW Football Transfermarkt]` của project SSAS trong `do_an/SSAS_Football_Transfermarkt`. Project dùng file `DW Football Transfermarkt 1.cube`, gồm hai measure group `DIM Game` và `FACT Player Match Perf`, lấy dữ liệu từ SQL Server `DW_Football_Transfermarkt`. Các độ đo bổ sung được khai báo trong từng truy vấn MDX.

- [Bảng đối chiếu 15 câu](danh_gia_15_truy_van.md) ghi mức sửa đổi so với file cũ và GitHub, độ khó, nhóm OLAP, hàm MDX, mốc kiểm chứng và độ phủ `Results.csv`.
- [Checklist kiểm định](checklist.md) nêu các tiêu chí kiểm tra cấp dữ liệu, khóa, mẫu số và nhóm OLAP.
- [Giáo trình MDX](tutorial/README.md) hướng dẫn lý thuyết và thao tác truy vấn.
- [Kho phiên bản cũ](archive/README.md) lưu các bản nháp trước đây.

## Truy vấn và mã thực thi

| Câu | Nội dung |
| --- | --- |
| [Q01](query_01.md) | Top 10 ghi bàn Ngoại Hạng Anh mùa 2023/2024 |
| [Q02](query_02.md) | Top 10 CLB năm 2023 và tăng trưởng theo quý |
| [Q03](query_03.md) | Cầu thủ có hơn 20 lần góp công vào bàn thắng |
| [Q04](query_04.md) | Lợi thế sân nhà–sân khách theo phân cấp loại giải đấu |
| [Q05](query_05.md) | Bàn thắng theo chân thuận và năm vị trí tấn công |
| [Q06](query_06.md) | Chiều cao, bàn và thẻ vàng theo tuyến |
| [Q07](query_07.md) | Pareto 80% bàn thắng theo quốc tịch tại Anh |
| [Q08](query_08.md) | Top 10 bàn/90 phút, tối thiểu 900 phút |
| [Q09](query_09.md) | Giao Top 30 CLB ngày thường và cuối tuần |
| [Q10](query_10.md) | Bàn chính thức Real Madrid theo quý và đối thủ |
| [Q11](query_11.md) | Số trận và bàn tại sân từ 60.000 chỗ |
| [Q12](query_12.md) | Tháng nhiều thẻ vàng nhất trên sân nhà theo CLB, HLV và năm (kèm TB trượt 3 tháng) |
| [Q13](query_13.md) | Lượt ra sân và cầu thủ duy nhất theo quy mô đội hình |
| [Q14](query_14.md) | Chi tiết các trận có ít nhất 5 bàn |
| [Q15](query_15.md) | Bàn và thẻ theo ngày của nhóm cầu thủ sinh từ 01/01/2004 |

## Chạy MDX trong SSMS

1. Build, deploy và process [project SSAS](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.slnx) theo [hướng dẫn](../ssas/ssas_deploy_mdx.md). Có thể mở [file dự án](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.dwproj) trực tiếp.
2. Kết nối SSMS với **Analysis Services** và chọn cube `DW Football Transfermarkt`.
3. Mở tệp cần chạy và sao chép khối MDX ở mục **2.3**. Khối T-SQL đối chiếu nằm ở mục **1** và chạy trên SQL Server Database Engine.
