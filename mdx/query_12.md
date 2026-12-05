# MDX Query 12 — Tháng có nhiều thẻ vàng nhất trên sân nhà của từng HLV theo CLB và năm

## 1. Nội dung truy vấn

Trên lát cắt các trận sân nhà (`Is_Home_Game = 1`), với mỗi tổ hợp **CLB – HLV sân nhà – năm dương lịch**, chọn **tháng có tổng thẻ vàng nhiều nhất** (nếu bằng nhau, chọn tháng sớm hơn). Hiển thị kèm tổng thẻ đỏ, số trận sân nhà có dữ liệu lượt ra sân (`Covered_Games`), số thẻ vàng mỗi trận, thẻ đỏ mỗi trận và **trung bình trượt 3 tháng thẻ vàng (`Rolling_3M_Avg_Yellows`)** tính trên 3 tháng gần nhất tính đến tháng cao điểm (bỏ qua tháng không có dữ liệu). Bỏ các lượt chưa xác định tên HLV sân nhà.

*[Thuộc tính: Game_ID, Club_ID, Club_Name, Home_Club_Manager_Name, Is_Home_Game, Time_ID, Year, Month, Yellow_Cards, Red_Cards]*

**Cấp độ dữ liệu** là một lượt ra sân trên sân nhà (`Is_Home_Game = 1`), tổng hợp theo CLB, HLV sân nhà và tháng của năm.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH Monthly AS (
    SELECT
        f.Club_ID,
        g.Home_Club_Manager_Name AS Manager_Name,
        t.[Year],
        t.[Month],
        t.[Year] * 12 + t.[Month] AS Month_Index,
        SUM(f.Yellow_Cards) AS Yellow_Cards,
        SUM(f.Red_Cards) AS Red_Cards,
        COUNT(DISTINCT f.Game_ID) AS Covered_Games
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Game AS g ON g.Game_ID = f.Game_ID
    JOIN dbo.DIM_Time AS t ON t.Time_ID = f.Time_ID
    WHERE f.Is_Home_Game = 1
      AND g.Home_Club_Manager_Name IS NOT NULL
      AND LTRIM(RTRIM(g.Home_Club_Manager_Name)) <> ''
    GROUP BY f.Club_ID, g.Home_Club_Manager_Name, t.[Year], t.[Month]
),
WithRolling AS (
    SELECT
        m.*,
        (
            SELECT AVG(CAST(m2.Yellow_Cards AS FLOAT))
            FROM Monthly AS m2
            WHERE m2.Club_ID = m.Club_ID
              AND m2.Manager_Name = m.Manager_Name
              AND m2.Month_Index BETWEEN m.Month_Index - 2 AND m.Month_Index
        ) AS Rolling_3M_Avg_Yellows,
        ROW_NUMBER() OVER (
            PARTITION BY m.Club_ID, m.Manager_Name, m.[Year]
            ORDER BY m.Yellow_Cards DESC, m.[Month] ASC
        ) AS Month_Rank
    FROM Monthly AS m
)
SELECT
    r.Club_ID,
    c.Club_Name,
    r.Manager_Name,
    r.[Year],
    r.[Month],
    r.Yellow_Cards,
    r.Red_Cards,
    r.Covered_Games,
    CAST(1.0 * r.Yellow_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Yellows_Per_Match,
    CAST(1.0 * r.Red_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Reds_Per_Match,
    CAST(r.Rolling_3M_Avg_Yellows AS DECIMAL(18,8)) AS Rolling_3M_Avg_Yellows
FROM WithRolling AS r
JOIN dbo.DIM_Club AS c ON c.Club_ID = r.Club_ID
WHERE r.Month_Rank = 1
ORDER BY r.Yellow_Cards DESC, r.Club_ID, r.Manager_Name, r.[Year];
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Lọc `FACT Player Match Perf → Is Home Game` bằng `1`, lọc `DIM Game → Home Club Manager Name` loại `Unknown` (và chuỗi rỗng), kéo `DIM Club → Club ID`, `DIM Game → Home Club Manager Name` và `DIM Time → Hierarchy` (`Year`, `Month`) vào lưới cùng `Yellow Cards` và `Red Cards`. Để giữ duy nhất 1 tháng cao điểm mỗi tổ hợp kèm tỷ lệ theo trận và trung bình trượt 3 tháng, chạy khối MDX ở mục 2.3.

### 2.2. PivotTable trong Excel

Kết nối trực tiếp tới cube `DW Football Transfermarkt` (catalog `SSAS_Football_Transfermarkt`), đưa `Is Home Game = 1` vào vùng **Filters**, lọc bỏ `Unknown` trên `Home Club Manager Name`, đưa `Club ID`, `Home Club Manager Name`, `Year`, `Month` vào **Rows** và `Yellow Cards`, `Red Cards` vào **Values**. Trên cấp `Month`, áp dụng **Value Filters → Top 10… → Top 1 by Yellow Cards** (hoặc tạo Named Set bằng biểu thức `GENERATE` ở mục 2.3) để giữ đúng 1 tháng cao điểm cho từng nhóm, và dùng bảng kết quả SSMS khi cần bổ sung các độ đo tính toán (`Yellows Per Match`, `Reds Per Match`, `Rolling 3M Avg Yellows`).

### 2.3. Truy vấn MDX trong SSMS

Cắt theo lát cắt sân nhà (`Is Home Game = 1`), dùng `GENERATE` kết hợp `DESCENDANTS` và `TOPCOUNT(..., 1)` để chọn tháng có tổng thẻ vàng cao nhất trong từng năm của mỗi tổ hợp CLB – HLV sân nhà (ưu tiên tháng sớm hơn khi bằng nhau), đồng thời dùng `LASTPERIODS(3, ...)` tính trung bình trượt 3 tháng.

```mdx
WITH
    SET [HomeManagers] AS
        FILTER([DIM Game].[Home Club Manager Name].[Home Club Manager Name].MEMBERS,
            LEN([DIM Game].[Home Club Manager Name].CURRENTMEMBER.NAME) > 0
            AND NOT ([DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].UNKNOWNMEMBER))
    SET [ClubManagerYears] AS
        NONEMPTY([DIM Club].[Club ID].[Club ID].MEMBERS * [HomeManagers] * [DIM Time].[Hierarchy].[Year].MEMBERS,
            [Measures].[FACT Player Match Perf Count])
    MEMBER [Measures].[Covered Match Count] AS
        COUNT(NONEMPTY([Game].[Game ID].[Game ID].MEMBERS, [Measures].[FACT Player Match Perf Count]))
    MEMBER [Measures].[Yellows Per Match] AS
        IIF([Measures].[Covered Match Count] = 0, NULL, [Measures].[Yellow Cards] / [Measures].[Covered Match Count]),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Reds Per Match] AS
        IIF([Measures].[Covered Match Count] = 0, NULL, [Measures].[Red Cards] / [Measures].[Covered Match Count]),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Rolling 3M Avg Yellows] AS
        AVG(LASTPERIODS(3, [DIM Time].[Hierarchy].CURRENTMEMBER), [Measures].[Yellow Cards]),
        FORMAT_STRING = '0.00'
    SET [PeakMonths] AS
        GENERATE([ClubManagerYears],
            TOPCOUNT(
                NONEMPTY({([DIM Club].[Club ID].CURRENTMEMBER, [DIM Game].[Home Club Manager Name].CURRENTMEMBER)}
                    * DESCENDANTS([DIM Time].[Hierarchy].CURRENTMEMBER, [DIM Time].[Hierarchy].[Month]),
                    [Measures].[FACT Player Match Perf Count]),
                1,
                [Measures].[Yellow Cards] * 12 - [DIM Time].[Hierarchy].CURRENTMEMBER.PROPERTIES('KEY2', TYPED)
            ))
SELECT
    { [Measures].[Yellow Cards], [Measures].[Red Cards], [Measures].[Covered Match Count],
      [Measures].[Yellows Per Match], [Measures].[Reds Per Match], [Measures].[Rolling 3M Avg Yellows] } ON COLUMNS,
    ORDER([PeakMonths], [Measures].[Yellow Cards], BDESC)
        DIMENSION PROPERTIES MEMBER_CAPTION, KEY0, KEY2, [DIM Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [FACT Player Match Perf].[Is Home Game].&[1] );
```

## 3. Kết quả đối chiếu

| CLB | HLV sân nhà | Năm–tháng | Vàng | Đỏ | Số trận | Vàng/trận | Đỏ/trận | TB trượt 3T |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Sevilla FC | José Luis Mendilibar | 2023–05 | 16 | 1 | 6 | 2,67 | 0,17 | 12,00 |
| Sevilla FC | Jorge Sampaoli | 2022–10 | 15 | 1 | 4 | 3,75 | 0,25 | 15,00 |
| Wolverhampton Wanderers | Gary O'Neil | 2024–04 | 15 | 0 | 4 | 3,75 | 0,00 | 7,67 |
| Istanbulspor | Fatih Tekke | 2023–04 | 15 | 0 | 3 | 5,00 | 0,00 | 6,33 |
| Zulte Waregem | Mbaye Leye | 2022–10 | 15 | 1 | 3 | 5,00 | 0,33 | 8,33 |
| GD Chaves | Vítor Campelos | 2023–03 | 14 | 0 | 2 | 7,00 | 0,00 | 7,33 |
| Getafe CF | Pepe Bordalás | 2023–05 | 14 | 0 | 3 | 4,67 | 0,00 | 14,00 |
| Associazione Sportiva Roma | José Mourinho | 2023–12 | 13 | 1 | 3 | 4,33 | 0,33 | 7,33 |
| Real Betis Balompié | Manuel Pellegrini | 2024–02 | 13 | 0 | 3 | 4,33 | 0,00 | 7,67 |
| RCD Mallorca | Javier Aguirre | 2023–05 | 13 | 1 | 3 | 4,33 | 0,33 | 9,00 |

Kết quả gồm **894 tổ hợp CLB–HLV sân nhà–năm**, khớp 100% với T-SQL (0 sai lệch). Nhờ cắt theo `Is_Home_Game = 1`, mã MDX giảm từ 89 dòng xuống còn 35 dòng mà vẫn giữ nguyên bài toán Top-1 từng nhóm và bổ sung thêm chỉ số trung bình trượt 3 tháng (`LASTPERIODS`).

## 4. Kỹ thuật MDX

`NONEMPTY` giảm tập tổ hợp CLB–HLV sân nhà–năm theo dữ liệu có thật trước khi dùng `GENERATE`. Bên trong vòng lặp, `DESCENDANTS(..., [Month])` mở từ từng năm xuống các tháng thuộc năm đó và `TOPCOUNT(..., 1)` chọn đúng một tháng cao điểm bằng điểm xếp hạng `12 × thẻ vàng − tháng` (ưu tiên thẻ vàng nhiều nhất, sau đó đến tháng sớm hơn). Hàm `LASTPERIODS(3, [DIM Time].[Hierarchy].CURRENTMEMBER)` kết hợp `AVG` tính trung bình trượt 3 tháng liên tiếp (tự động bỏ qua tháng không có dữ liệu và đi xuyên ranh giới quý/năm trên 24 tháng liên tục của `DIM_Time` từ `2022–07` đến `2024–06`).

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
