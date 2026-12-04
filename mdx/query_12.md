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

Đặt `Club ID`, `Club Manager Name`, `Year` và `Month` trên hàng, bỏ Unknown, rồi thêm các độ đo thẻ và số trận.

### 2.2. PivotTable trong Excel

Dùng các trường giống Cube Browser để xem dữ liệu từng tháng. Dùng kết quả SSMS để giữ đúng một tháng cao điểm trong từng tổ hợp CLB–HLV–năm, gồm cả quy tắc hòa chọn tháng sớm hơn.

### 2.3. Truy vấn MDX trong SSMS

```mdx
WITH
    SET [KnownClubs] AS
        EXCEPT(
            [DIM Club].[Club ID].[Club ID].MEMBERS,
            { [DIM Club].[Club ID].UNKNOWNMEMBER }
        )
    SET [KnownManagers] AS
        EXCEPT(
            [DIM Appearance Context].[Club Manager Name].[Club Manager Name].MEMBERS,
            { [DIM Appearance Context].[Club Manager Name].UNKNOWNMEMBER }
        )
    SET [ClubManagerYears] AS
        NONEMPTY(
            CROSSJOIN(
                CROSSJOIN([KnownClubs], [KnownManagers]),
                [DIM Time].[Year].[Year].MEMBERS
            ),
            [Measures].[Appearance Count]
        )
    SET [PeakMonths] AS
        GENERATE(
            [ClubManagerYears],
            TOPCOUNT(
                NONEMPTY(
                    CROSSJOIN(
                        { ( [DIM Club].[Club ID].CURRENTMEMBER,
                            [DIM Appearance Context].[Club Manager Name].CURRENTMEMBER,
                            [DIM Time].[Year].CURRENTMEMBER ) },
                        [DIM Time].[Month].[Month].MEMBERS
                    ),
                    [Measures].[Appearance Count]
                ),
                1,
                [Measures].[Yellow Cards] * 12
                    - [DIM Time].[Month].CURRENTMEMBER.PROPERTIES('KEY2', TYPED)
            )
        )
SELECT
    { [Measures].[Yellow Cards], [Measures].[Red Cards], [Measures].[Covered Match Count],
      [Measures].[Yellow Cards Per Match], [Measures].[Red Cards Per Match] } ON COLUMNS,
    ORDER([PeakMonths], [Measures].[Yellow Cards], BDESC)
        DIMENSION PROPERTIES MEMBER_CAPTION, KEY0 ON ROWS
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
