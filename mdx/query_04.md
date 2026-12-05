# MDX Query 04 — Lợi thế sân nhà và sân khách theo phân cấp loại giải đấu

## 1. Nội dung truy vấn

Phân tích tổng bàn thắng (`Goals`), kiến tạo (`Assists`) và số phút thi đấu trung bình mỗi lượt ra sân (`Minutes_Played`) giữa sân nhà (`Is_Home_Game = 1`) và sân khách (`Is_Home_Game = 0`) theo cả hai tầng của phân cấp loại giải đấu (`Competition_Type` → `Competition_ID`). Kết quả giữ đồng thời dòng tổng theo loại giải và từng giải đấu chi tiết có lượt ra sân (tự loại giải `UCOL` có 0 lượt ra sân), tính tỷ lệ lợi thế ghi bàn sân nhà `(Home_Goals - Away_Goals) / Away_Goals`, độ lệch chuẩn mẫu (`STDEV`) của tỷ lệ lợi thế giữa các giải con trong cùng loại giải (chỉ tính khi loại giải có từ 2 giải con trở lên) và phân hạng mức độ lợi thế.

*[Thuộc tính: Competition_Type, Competition_ID, Competition_Name, Is_Home_Game, Goals, Assists, Minutes_Played]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo hai cấp loại giải đấu và giải đấu, tách cột theo sân nhà và sân khách.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH CompBase AS (
    SELECT
        c.Competition_Type,
        c.Competition_ID,
        c.Competition_Name,
        SUM(CASE WHEN f.Is_Home_Game = 1 THEN f.Goals ELSE 0 END) AS Home_Goals,
        SUM(CASE WHEN f.Is_Home_Game = 0 THEN f.Goals ELSE 0 END) AS Away_Goals,
        SUM(CASE WHEN f.Is_Home_Game = 1 THEN f.Assists ELSE 0 END) AS Home_Assists,
        SUM(CASE WHEN f.Is_Home_Game = 0 THEN f.Assists ELSE 0 END) AS Away_Assists,
        SUM(f.Minutes_Played) AS Total_Minutes,
        COUNT(*) AS Appearances
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Competition AS c ON c.Competition_ID = f.Competition_ID
    GROUP BY c.Competition_Type, c.Competition_ID, c.Competition_Name
),
TypeStdev AS (
    SELECT
        Competition_Type,
        CASE
            WHEN COUNT(*) > 1
            THEN STDEV(CASE WHEN Away_Goals = 0 THEN NULL ELSE 1.0 * (Home_Goals - Away_Goals) / Away_Goals END)
            ELSE NULL
        END AS Child_Advantage_Stdev
    FROM CompBase
    GROUP BY Competition_Type
),
Combined AS (
    SELECT
        b.Competition_Type,
        CAST(NULL AS NVARCHAR(100)) AS Competition_ID,
        SUM(b.Home_Goals) AS Home_Goals,
        SUM(b.Away_Goals) AS Away_Goals,
        SUM(b.Home_Assists) AS Home_Assists,
        SUM(b.Away_Assists) AS Away_Assists,
        1.0 * SUM(b.Total_Minutes) / SUM(b.Appearances) AS Avg_Minutes,
        SUM(b.Appearances) AS Appearances,
        s.Child_Advantage_Stdev
    FROM CompBase AS b
    JOIN TypeStdev AS s ON s.Competition_Type = b.Competition_Type
    GROUP BY b.Competition_Type, s.Child_Advantage_Stdev
    UNION ALL
    SELECT
        Competition_Type,
        Competition_ID,
        Home_Goals,
        Away_Goals,
        Home_Assists,
        Away_Assists,
        1.0 * Total_Minutes / Appearances AS Avg_Minutes,
        Appearances,
        CAST(NULL AS FLOAT) AS Child_Advantage_Stdev
    FROM CompBase
)
SELECT
    Competition_Type,
    Competition_ID,
    Home_Goals,
    Away_Goals,
    Home_Assists,
    Away_Assists,
    CAST(Avg_Minutes AS DECIMAL(10,2)) AS Avg_Minutes,
    CAST(CASE WHEN Away_Goals = 0 THEN NULL ELSE 1.0 * (Home_Goals - Away_Goals) / Away_Goals END AS DECIMAL(10,6)) AS Home_Advantage_Pct,
    CAST(Child_Advantage_Stdev AS DECIMAL(10,6)) AS Child_Advantage_Stdev,
    CASE
        WHEN Away_Goals = 0 THEN NULL
        WHEN 1.0 * (Home_Goals - Away_Goals) / Away_Goals >= 0.30 THEN N'Rất cao (>=30%)'
        WHEN 1.0 * (Home_Goals - Away_Goals) / Away_Goals >= 0.25 THEN N'Cao (25%-30%)'
        ELSE N'Trung bình (<25%)'
    END AS Advantage_Tier,
    Appearances
FROM Combined
ORDER BY Competition_Type ASC, CASE WHEN Competition_ID IS NULL THEN 0 ELSE 1 END, Competition_ID ASC;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Kéo phân cấp `DIM Competition → Hierarchy` (`Competition Type → Competition ID`) lên Rows, kéo `FACT Player Match Perf → Is Home Game` lên Columns, rồi thêm `Goals`, `Assists`, `Minutes Played` và `FACT Player Match Perf Count` vào vùng dữ liệu. Mục 2.3 bổ sung tỷ lệ lợi thế ghi bàn sân nhà, độ lệch chuẩn `STDEV` giữa các giải con và cột phân hạng `CASE WHEN`.

### 2.2. PivotTable trong Excel

Kết nối tới cube, đặt `DIM Competition → Hierarchy` ở Rows, `Is Home Game` ở Columns và các độ đo gốc ở Values để đối chiếu số liệu thô theo hai tầng phân cấp. Khi cần giữ nguyên ba chỉ số dẫn xuất (`Home Advantage Pct`, `Child Advantage Stdev`, `Advantage Tier`), chạy MDX ở mục 2.3 và dùng bảng kết quả SSMS làm nguồn dữ liệu PivotTable.

### 2.3. Truy vấn MDX trong SSMS

`DESCENDANTS(..., , SELF_AND_AFTER)` duyệt toàn bộ phân cấp từ cấp `Competition Type` xuống các `Competition ID` con và giữ nguyên thứ tự cha–con. `NONEMPTY` tự loại giải chưa có lượt ra sân (`UCOL`).

```mdx
WITH
    SET [CompTree] AS
        NONEMPTY(
            DESCENDANTS(
                [DIM Competition].[Hierarchy].[Competition Type].MEMBERS,
                ,
                SELF_AND_AFTER
            ),
            [Measures].[FACT Player Match Perf Count]
        )
    MEMBER [Measures].[Home Goals] AS
        ([Measures].[Goals], [FACT Player Match Perf].[Is Home Game].&[1])
    MEMBER [Measures].[Away Goals] AS
        ([Measures].[Goals], [FACT Player Match Perf].[Is Home Game].&[0])
    MEMBER [Measures].[Home Assists] AS
        ([Measures].[Assists], [FACT Player Match Perf].[Is Home Game].&[1])
    MEMBER [Measures].[Away Assists] AS
        ([Measures].[Assists], [FACT Player Match Perf].[Is Home Game].&[0])
    MEMBER [Measures].[Avg Minutes] AS
        IIF(
            [Measures].[FACT Player Match Perf Count] = 0,
            NULL,
            [Measures].[Minutes Played] / [Measures].[FACT Player Match Perf Count]
        ),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Home Advantage Pct] AS
        IIF(
            [Measures].[Away Goals] = 0,
            NULL,
            ([Measures].[Home Goals] - [Measures].[Away Goals]) / [Measures].[Away Goals]
        ),
        FORMAT_STRING = '0.00%'
    MEMBER [Measures].[Child Advantage Stdev] AS
        IIF(
            ISLEAF([DIM Competition].[Hierarchy].CURRENTMEMBER)
                OR COUNT(
                    NONEMPTY(
                        [DIM Competition].[Hierarchy].CURRENTMEMBER.CHILDREN,
                        [Measures].[Goals]
                    )
                ) <= 1,
            NULL,
            STDEV(
                NONEMPTY(
                    [DIM Competition].[Hierarchy].CURRENTMEMBER.CHILDREN,
                    [Measures].[Goals]
                ),
                [Measures].[Home Advantage Pct]
            )
        ),
        FORMAT_STRING = '0.00%'
    MEMBER [Measures].[Advantage Tier] AS
        CASE
            WHEN [Measures].[Away Goals] = 0 THEN NULL
            WHEN [Measures].[Home Advantage Pct] >= 0.30 THEN 'Rất cao (>=30%)'
            WHEN [Measures].[Home Advantage Pct] >= 0.25 THEN 'Cao (25%-30%)'
            ELSE 'Trung bình (<25%)'
        END
SELECT
    {
        [Measures].[Home Goals],
        [Measures].[Away Goals],
        [Measures].[Home Assists],
        [Measures].[Away Assists],
        [Measures].[Avg Minutes],
        [Measures].[Home Advantage Pct],
        [Measures].[Child Advantage Stdev],
        [Measures].[Advantage Tier],
        [Measures].[FACT Player Match Perf Count]
    } ON COLUMNS,
    [CompTree] ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| Loại giải đấu | Mã giải | Bàn nhà | Bàn khách | Kiến tạo nhà | Kiến tạo khách | Phút TB/lượt | Lợi thế sân nhà | STDEV giải con | Phân hạng | Lượt ra sân |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | ---: |
| domestic_league | (Tổng loại giải) | 9.961 | 7.886 | 7.600 | 6.085 | 64,31 | 26,31% | 5,82% | Cao (25%-30%) | 197.456 |
| domestic_league | BE1 | 859 | 689 | 653 | 532 | 65,39 | 24,67% | — | Trung bình (<25%) | 16.465 |
| domestic_league | ES1 | 1.082 | 819 | 797 | 618 | 63,24 | 32,11% | — | Rất cao (>=30%) | 23.721 |
| domestic_league | FR1 | 979 | 856 | 723 | 637 | 64,64 | 14,37% | — | Trung bình (<25%) | 20.923 |
| domestic_league | GB1 | 1.252 | 984 | 893 | 732 | 66,12 | 27,24% | — | Cao (25%-30%) | 22.729 |
| domestic_league | IT1 | 1.051 | 861 | 851 | 698 | 63,15 | 22,07% | — | Trung bình (<25%) | 23.795 |
| domestic_league | L1 | 1.097 | 809 | 924 | 671 | 63,58 | 35,60% | — | Rất cao (>=30%) | 18.938 |
| domestic_league | NL1 | 1.042 | 838 | 795 | 642 | 64,77 | 24,34% | — | Trung bình (<25%) | 18.668 |
| domestic_league | PO1 | 888 | 700 | 693 | 535 | 63,11 | 26,86% | — | Cao (25%-30%) | 19.094 |
| domestic_league | SC1 | 605 | 465 | 437 | 325 | 65,98 | 30,11% | — | Rất cao (>=30%) | 11.797 |
| domestic_league | TR1 | 1.106 | 865 | 834 | 695 | 64,15 | 27,86% | — | Cao (25%-30%) | 21.326 |
| international_cup | (Tổng loại giải) | 391 | 300 | 304 | 259 | 65,07 | 30,33% | — | Rất cao (>=30%) | 6.950 |
| international_cup | CL | 391 | 300 | 304 | 259 | 65,07 | 30,33% | — | Rất cao (>=30%) | 6.950 |
| other | (Tổng loại giải) | 383 | 252 | 297 | 194 | 64,85 | 51,98% | — | Rất cao (>=30%) | 6.341 |
| other | EL | 383 | 252 | 297 | 194 | 64,85 | 51,98% | — | Rất cao (>=30%) | 6.341 |

Kết quả gồm đúng 15 dòng: 3 dòng tổng theo loại giải và 12 dòng giải đấu chi tiết có lượt ra sân (`UCOL` có 0 lượt ra sân nên được loại tự động qua `NONEMPTY`). `STDEV` dùng độ lệch chuẩn mẫu (khớp `STDEV` trong T-SQL), đạt `5,82%` cho nhóm `domestic_league` (10 giải con) và để trống ở các dòng lá hoặc loại giải chỉ có 1 giải con (`CL`, `EL`).

## 4. Kỹ thuật MDX

`DESCENDANTS(..., , SELF_AND_AFTER)` duyệt cây phân cấp từ cấp `Competition Type` xuống cấp lá `Competition ID` mà vẫn giữ các dòng cha tổng hợp, kết hợp `NONEMPTY` để loại giải không phát sinh lượt ra sân. `ISLEAF` và `.CHILDREN` phân biệt dòng tổng loại giải với dòng giải đấu chi tiết, `COUNT` kiểm tra số giải con hợp lệ trước khi tính độ lệch chuẩn mẫu `STDEV`, còn `IIF` và `CASE WHEN` xử lý chia cho 0 và phân hạng lợi thế sân nhà.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
