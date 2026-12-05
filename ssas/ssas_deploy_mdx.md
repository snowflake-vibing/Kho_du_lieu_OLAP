# HƯỚNG DẪN SSAS - PHẦN 5: DEPLOY, ĐỐI SOÁT KHO & 15 CÂU TRUY VẤN MDX

---

## 1. MỤC TIÊU

Triển khai (**Deploy & Process**) dự án `SSAS_Football_Transfermarkt` lên SSAS Multidimensional Engine, đối soát tổng số liệu giữa SQL Server (`DW_Football_Transfermarkt`) và Cube `[DW Football Transfermarkt]`, và tổng hợp đủ **15 câu truy vấn nghiệp vụ** theo Mục 1.3 Chương 1.

---

## 2. BƯỚC 1: DEPLOY VÀ PROCESS SSAS CUBE

Mở [solution của project SSAS](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.slnx) bằng Visual Studio có Analysis Services Projects, hoặc mở [file dự án](../do_an/SSAS_Football_Transfermarkt/SSAS_Football_Transfermarkt.dwproj). Project nạp `DW Football Transfermarkt 1.cube`. `Data Source` và `Connection Mapping` giữ cấu hình của máy nguồn. Nếu triển khai trên máy khác, đặt cả hai về SQL Server đã nạp kho `DW_Football_Transfermarkt` và chọn OLE DB provider có trên máy đó.

Kho nguồn dùng `DIM_Game.Season` theo nhãn `2022/2023`, `2023/2024` cùng các trường HLV nhà và khách. Các câu MDX tính nhóm ngày sinh, lợi thế sân nhà và các chỉ số bổ sung trực tiếp khi chạy.

1. Trong Solution Explorer, bấm phải vào **`SSAS_Football_Transfermarkt`** $\rightarrow$ **Properties** $\rightarrow$ **Deployment**:
   - **Server**: `localhost` (hoặc tên instance SSAS cục bộ).
   - **Database**: `SSAS_Football_Transfermarkt`.
   - **Processing Option**: `Do Full`.
2. Nhấn **OK**.
3. Chọn **Build $\rightarrow$ Deploy Solution** (hoặc nhấn `F5`).
4. Kiểm tra cửa sổ **Deployment Progress** báo **`Deployment Completed Successfully`** và trạng thái cube `Processed`.

---

## 3. BƯỚC 2: ĐỐI SOÁT TỔNG SỐ LIỆU GIỮA SQL SERVER VÀ SSAS CUBE

Mở **SQL Server Management Studio (SSMS)** $\rightarrow$ kết nối **Analysis Services** $\rightarrow$ bấm phải Cube **`DW Football Transfermarkt`** $\rightarrow$ **New Query $\rightarrow$ MDX** và chạy lệnh đối soát:

```mdx
WITH
    MEMBER [Measures].[Distinct Player Count] AS
        COUNT(NONEMPTY(
            [DIM Player].[Player ID].[Player ID].MEMBERS,
            [Measures].[FACT Player Match Perf Count]
        ))
SELECT
    {
        [Measures].[Official Match Count],
        [Measures].[FACT Player Match Perf Count],
        [Measures].[Distinct Player Count],
        [Measures].[Minutes Played],
        [Measures].[Goals],
        [Measures].[Assists],
        [Measures].[Yellow Cards],
        [Measures].[Red Cards]
    } ON COLUMNS,
    NON EMPTY [DIM Game].[Season].[Season].MEMBERS ON ROWS
FROM [DW Football Transfermarkt];
```

| Mùa giải | Số trận | Lượt ra sân | Cầu thủ | Số phút | Bàn thắng | Kiến tạo | Thẻ vàng | Thẻ đỏ |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 2022/2023 | 3.691 | 106.281 | 5.296 | 6.848.543 | 9.563 | 7.340 | 14.478 | 455 |
| 2023/2024 | 3.589 | 104.466 | 5.239 | 6.714.184 | 9.610 | 7.399 | 14.216 | 372 |
| **Tổng toàn kho** | **7.280** | **210.747** | **7.069** | **13.562.727** | **19.173** | **14.739** | **28.694** | **827** |

> **Lưu ý về giải `UCOL`:** `DIM_Game` có 282 trận của giải `UCOL` (141 trận mùa 2022/2023 và 141 trận mùa 2023/2024), nhưng `FACT_Player_Match_Perf` có 0 lượt ra sân của giải này. Với hai measure group `DIM Game` và `FACT Player Match Perf`, thống kê cấp trận giữ đủ 7.280 trận trong khi thống kê cầu thủ phản ánh đúng 210.747 lượt ra sân.

---

## 4. BƯỚC 3: TỔNG HỢP 15 CÂU TRUY VẤN NGHIỆP VỤ

Chi tiết đầy đủ T-SQL đối chiếu, hướng dẫn Cube Browser, Excel PivotTable, mã MDX chuẩn và bảng số liệu thực tế cho từng câu nằm trong thư mục [mdx/](../mdx/README.md):

| Câu | Tài liệu chi tiết | Cấp độ (Measure Group) | Mốc kết quả kiểm chứng |
| :---: | :--- | :--- | :--- |
| **01** | [query_01.md](../mdx/query_01.md) | `FACT Player Match Perf` | Top 10 ghi bàn GB1 2023/2024 (Haaland: 27 bàn) |
| **02** | [query_02.md](../mdx/query_02.md) | `FACT Player Match Perf` | 10 dòng năm + 40 dòng quý |
| **03** | [query_03.md](../mdx/query_03.md) | `FACT Player Match Perf` | 99 cầu thủ đạt `Goal Contributions > 20` mùa 2023/2024 |
| **04** | [query_04.md](../mdx/query_04.md) | `FACT Player Match Perf` | 15 dòng (3 loại giải + 12 giải), STDEV VĐQG 5,82% |
| **05** | [query_05.md](../mdx/query_05.md) | `FACT Player Match Perf` | 5 vị trí × 3 nhóm chân thuận |
| **06** | [query_06.md](../mdx/query_06.md) | `FACT Player Match Perf` | 4 tuyến chính (chiều cao TB trên cầu thủ duy nhất) |
| **07** | [query_07.md](../mdx/query_07.md) | `FACT Player Match Perf` | 18 quốc tịch, chiếm 80,43% |
| **08** | [query_08.md](../mdx/query_08.md) | `FACT Player Match Perf` | Top 10 `Goals Per 90` (`≥ 900` phút, xếp theo tỷ lệ chưa làm tròn) |
| **09** | [query_09.md](../mdx/query_09.md) | `FACT Player Match Perf` | 16 CLB × 2 nhóm ngày |
| **10** | [query_10.md](../mdx/query_10.md) | `DIM Game` + `FACT Player Match Perf` | Real Madrid (`418`): 101 trận, 216 bàn chính thức, 92 cặp |
| **11** | [query_11.md](../mdx/query_11.md) | `DIM Game` + `Home Club` | 20 sân, 27 cặp sân–CLB, 904 trận và 2.830 bàn |
| **12** | [query_12.md](../mdx/query_12.md) | `FACT Player Match Perf` | 894 tổ hợp CLB–HLV sân nhà–năm (kèm TB trượt 3 tháng) |
| **13** | [query_13.md](../mdx/query_13.md) | `FACT Player Match Perf` | 235 CLB ra sân theo `Squad_Size` (8 CLB bổ sung `Unknown`) |
| **14** | [query_14.md](../mdx/query_14.md) | `DIM Game` + `Home/Away Club` | 1.196 trận đấu ≥ 5 bàn thắng (tối đa 10 bàn) |
| **15** | [query_15.md](../mdx/query_15.md) | `FACT Player Match Perf` | 676 cầu thủ sinh từ 01/01/2004 trên 441 ngày (403 bàn) |

---

## 5. KẾT NỐI NHANH CUBE BROWSER & EXCEL PIVOTTABLE

1. **Cube Browser (Visual Studio / SSDT)**:
   - Mở `DW Football Transfermarkt 1.cube` $\rightarrow$ tab **Browser** $\rightarrow$ bật **Design Mode**.
   - Các bộ lọc số học hoặc tập hợp phức tạp sử dụng toán tử **`Custom`** với biểu thức MDX (chỉ dùng các toán tử thực sự có sẵn trong SSDT: `Equal`, `Not Equal`, `In`, `Not In`, `Contains`, `Begins With`, `Range`, `Custom`).
2. **Excel PivotTable**:
   - Vào **Data $\rightarrow$ Get Data $\rightarrow$ From Database $\rightarrow$ From Analysis Services**.
   - Server: `localhost` $\rightarrow$ Database: `SSAS_Football_Transfermarkt` $\rightarrow$ Cube: `DW Football Transfermarkt`.
   - Khi một trường hàng cần áp dụng đồng thời 2 điều kiện Value Filter (như Câu 8: `Minutes Played ≥ 900` và `Top 10 by Goals Per 90`), dùng **PivotTable Analyze $\rightarrow$ Fields, Items, & Sets $\rightarrow$ Create Set Using MDX...**.

---

## 6. CHECKLIST KIỂM TRA THÀNH CÔNG
- [x] Build project và Process Full thành công trên catalog kiểm thử. Visual Studio có cảnh báo thiết kế, không có lỗi build.
- [x] Khớp 100% số liệu tổng kho giữa SQL Server (Chương 2) và SSAS Cube (Chương 3).
- [x] Chạy 15 khối MDX và so theo khóa nghiệp vụ với 15 khối T-SQL. [Kết quả kiểm chứng](../mdx/danh_gia_15_truy_van.md)
