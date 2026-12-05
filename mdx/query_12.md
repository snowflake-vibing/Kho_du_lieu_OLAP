# MDX Query 12 — Tháng có nhiều thẻ vàng nhất của từng HLV theo CLB và năm

## 1. Nội dung truy vấn

Với mỗi tổ hợp CLB – HLV tại trận – năm dương lịch, chọn tháng có tổng thẻ vàng nhiều nhất. Nếu bằng nhau, chọn tháng sớm hơn. Hiện thêm thẻ đỏ, số trận có dữ liệu và tỷ lệ thẻ mỗi trận. Một HLV đổi CLB có nhóm riêng cho mỗi CLB. Bỏ lượt chưa xác định HLV.

*[Thuộc tính: Game_ID, Club_ID, Club_Name, Home_Club_ID, Away_Club_ID, Home_Club_Manager_Name, Away_Club_Manager_Name, Time_ID, Year, Month, Yellow_Cards, Red_Cards]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo CLB, HLV và tháng của năm.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH MatchContext AS (
    SELECT f.Club_ID, f.Game_ID, t.[Year], t.[Month], f.Yellow_Cards, f.Red_Cards,
           CASE WHEN f.Club_ID = g.Home_Club_ID THEN g.Home_Club_Manager_Name
                WHEN f.Club_ID = g.Away_Club_ID THEN g.Away_Club_Manager_Name
           END AS Manager_Name
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Game AS g ON f.Game_ID = g.Game_ID
    JOIN dbo.DIM_Time AS t ON f.Time_ID = t.Time_ID
),
Monthly AS (
    SELECT Club_ID, Manager_Name, [Year], [Month],
           SUM(Yellow_Cards) AS Yellow_Cards, SUM(Red_Cards) AS Red_Cards,
           COUNT(DISTINCT Game_ID) AS Covered_Games
    FROM MatchContext
    WHERE Manager_Name IS NOT NULL
    GROUP BY Club_ID, Manager_Name, [Year], [Month]
),
Ranked AS (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY Club_ID, Manager_Name, [Year] ORDER BY Yellow_Cards DESC, [Month]
    ) AS Month_Rank
    FROM Monthly
)
SELECT r.Club_ID, c.Club_Name, r.Manager_Name, r.[Year], r.[Month],
       r.Yellow_Cards, r.Red_Cards, r.Covered_Games,
       CAST(1.0 * r.Yellow_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Yellows_Per_Match,
       CAST(1.0 * r.Red_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Reds_Per_Match
FROM Ranked AS r
JOIN dbo.DIM_Club AS c ON c.Club_ID = r.Club_ID
WHERE r.Month_Rank = 1
ORDER BY r.Yellow_Cards DESC, r.Club_ID, r.Manager_Name, r.[Year];
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Đưa `DIM Club → Club ID`, `DIM Time → Month` và `FACT Player Match Perf → Is Home Game` vào lưới cùng `Yellow Cards` và `Red Cards`. Kiểm tra tên HLV bên nhà hoặc khách trong `DIM Game` theo vai trò. Mục 2.3 gộp hai vai trò theo tên HLV trước khi chọn tháng cao điểm.

### 2.2. PivotTable trong Excel

Dùng kết quả SSMS làm nguồn PivotTable để giữ đúng một tháng cao điểm trong mỗi tổ hợp CLB–HLV–năm. Bảng đã tính tỷ lệ từ số trận phân biệt của tháng được chọn.

### 2.3. Truy vấn MDX trong SSMS

`LINKMEMBER` gộp tên HLV giữa hai thuộc tính HLV nhà–khách. Đếm các mã trận có lượt ra sân qua chiều fact `Game`, rồi chọn tháng nhiều thẻ nhất, ưu tiên tháng sớm hơn khi bằng nhau.

```mdx
WITH
    SET [HomeManagers] AS FILTER([DIM Game].[Home Club Manager Name].[Home Club Manager Name].MEMBERS, LEN([DIM Game].[Home Club Manager Name].CURRENTMEMBER.NAME) > 0 AND NOT ([DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].UNKNOWNMEMBER))
    SET [AwayManagers] AS FILTER([DIM Game].[Away Club Manager Name].[Away Club Manager Name].MEMBERS, LEN([DIM Game].[Away Club Manager Name].CURRENTMEMBER.NAME) > 0 AND NOT ([DIM Game].[Away Club Manager Name].CURRENTMEMBER IS [DIM Game].[Away Club Manager Name].UNKNOWNMEMBER))
    SET [ClubMonths] AS NONEMPTY(
        [DIM Club].[Club ID].[Club ID].MEMBERS * [DIM Time].[Month].[Month].MEMBERS, [Measures].[FACT Player Match Perf Count])
    SET [HomeRows] AS NONEMPTY(
        [ClubMonths] * [HomeManagers] * {[DIM Game].[Away Club Manager Name].DEFAULTMEMBER},
        ([Measures].[FACT Player Match Perf Count], [FACT Player Match Perf].[Is Home Game].&[1]))
    SET [AwayRows] AS NONEMPTY(
        [ClubMonths] * {[DIM Game].[Home Club Manager Name].DEFAULTMEMBER} * [AwayManagers],
        ([Measures].[FACT Player Match Perf Count], [FACT Player Match Perf].[Is Home Game].&[0]))
    SET [MappedAwayRows] AS GENERATE([AwayRows],
        IIF(
            ISEMPTY(LINKMEMBER([DIM Game].[Away Club Manager Name].CURRENTMEMBER, [DIM Game].[Home Club Manager Name]).NAME),
            {([DIM Club].[Club ID].CURRENTMEMBER, [DIM Time].[Month].CURRENTMEMBER, [DIM Game].[Home Club Manager Name].DEFAULTMEMBER, [DIM Game].[Away Club Manager Name].CURRENTMEMBER)},
            {([DIM Club].[Club ID].CURRENTMEMBER, [DIM Time].[Month].CURRENTMEMBER,
                LINKMEMBER([DIM Game].[Away Club Manager Name].CURRENTMEMBER, [DIM Game].[Home Club Manager Name]), [DIM Game].[Away Club Manager Name].DEFAULTMEMBER)}
        )
    )
    SET [ManagerMonths] AS UNION([HomeRows], [MappedAwayRows])
    MEMBER [Measures].[Manager at Match] AS IIF(
        [DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
        [DIM Game].[Away Club Manager Name].CURRENTMEMBER.NAME, [DIM Game].[Home Club Manager Name].CURRENTMEMBER.NAME)
    MEMBER [Measures].[Covered Match Count] AS
        COUNT(NONEMPTY([Game].[Game ID].[Game ID].MEMBERS, [Measures].[FACT Player Match Perf Count]))
    MEMBER [Measures].[Manager Yellow Cards] AS
        IIF([DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
            ([Measures].[Yellow Cards], [FACT Player Match Perf].[Is Home Game].&[0]),
            ([Measures].[Yellow Cards], [FACT Player Match Perf].[Is Home Game].&[1])
            + IIF(
                ISEMPTY(LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]).NAME),
                NULL,
                ([Measures].[Yellow Cards], [FACT Player Match Perf].[Is Home Game].&[0], [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
                    LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]))
            )
        )
    MEMBER [Measures].[Manager Red Cards] AS
        IIF([DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
            ([Measures].[Red Cards], [FACT Player Match Perf].[Is Home Game].&[0]),
            ([Measures].[Red Cards], [FACT Player Match Perf].[Is Home Game].&[1])
            + IIF(
                ISEMPTY(LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]).NAME),
                NULL,
                ([Measures].[Red Cards], [FACT Player Match Perf].[Is Home Game].&[0], [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
                    LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]))
            )
        )
    MEMBER [Measures].[Manager Match Count] AS
        IIF([DIM Game].[Home Club Manager Name].CURRENTMEMBER IS [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
            ([Measures].[Covered Match Count], [FACT Player Match Perf].[Is Home Game].&[0]),
            ([Measures].[Covered Match Count], [FACT Player Match Perf].[Is Home Game].&[1])
            + IIF(
                ISEMPTY(LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]).NAME),
                NULL,
                ([Measures].[Covered Match Count], [FACT Player Match Perf].[Is Home Game].&[0], [DIM Game].[Home Club Manager Name].DEFAULTMEMBER,
                    LINKMEMBER([DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name]))
            )
        )
    MEMBER [Measures].[Manager Yellows Per Match] AS
        IIF([Measures].[Manager Match Count] = 0, NULL,
            [Measures].[Manager Yellow Cards] / [Measures].[Manager Match Count]),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Manager Reds Per Match] AS
        IIF([Measures].[Manager Match Count] = 0, NULL,
            [Measures].[Manager Red Cards] / [Measures].[Manager Match Count]),
        FORMAT_STRING = '0.00'
    SET [ClubManagerYears] AS GENERATE([ManagerMonths],
        {([DIM Club].[Club ID].CURRENTMEMBER, [DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name].CURRENTMEMBER,
            EXISTS([DIM Time].[Year].[Year].MEMBERS, {[DIM Time].[Month].CURRENTMEMBER}).ITEM(0).ITEM(0))}
    )
    SET [PeakMonths] AS GENERATE([ClubManagerYears],
        TOPCOUNT(
            FILTER(
                {([DIM Club].[Club ID].CURRENTMEMBER, [DIM Game].[Home Club Manager Name].CURRENTMEMBER, [DIM Game].[Away Club Manager Name].CURRENTMEMBER, [DIM Time].[Year].CURRENTMEMBER)}
                    * [DIM Time].[Month].[Month].MEMBERS,
                [Measures].[Manager Match Count] > 0
            ),
            1,
            [Measures].[Manager Yellow Cards] * 12 - [DIM Time].[Month].CURRENTMEMBER.PROPERTIES('KEY2', TYPED)
        )
    )
SELECT
    { [Measures].[Manager at Match], [Measures].[Manager Yellow Cards], [Measures].[Manager Red Cards],
      [Measures].[Manager Match Count], [Measures].[Manager Yellows Per Match],
      [Measures].[Manager Reds Per Match] } ON COLUMNS,
    ORDER([PeakMonths], [Measures].[Manager Yellow Cards], BDESC)
        DIMENSION PROPERTIES MEMBER_CAPTION, KEY0, KEY2,
            [DIM Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| CLB | HLV | Năm–tháng | Vàng | Đỏ | Số trận | Vàng/trận | Đỏ/trận |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: |
| Atlético de Madrid | Diego Simeone | 2022–10 | 27 | 0 | 9 | 3,00 | 0,00 |
| Associazione Sportiva Roma | José Mourinho | 2023–05 | 25 | 0 | 8 | 3,13 | 0,00 |
| Sevilla FC | Jorge Sampaoli | 2022–10 | 25 | 1 | 7 | 3,57 | 0,14 |

Kết quả có 937 tổ hợp CLB–HLV–năm. Xếp theo tổng thẻ vàng trong từng nhóm. Số trận và thẻ mỗi trận cho biết quy mô thi đấu của tháng được chọn.

## 4. Kỹ thuật MDX

`NONEMPTY` giảm tập theo dữ liệu có thật trước khi dùng `GENERATE`. `TOPCOUNT` chọn một tháng trong từng tổ hợp. Điểm xếp hạng `12 × thẻ vàng − tháng` ưu tiên thẻ vàng, sau đó đến tháng sớm hơn.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
