# MDX Query 09 — Giao hai Top 30 CLB ghi bàn ngày thường và cuối tuần

## 1. Nội dung truy vấn

Xếp hạng CLB riêng cho ngày thường và cuối tuần theo tổng bàn từ lượt ra sân. Giữ các CLB xuất hiện trong cả hai Top 30. So sánh bàn, thẻ vàng, thẻ đỏ, số trận có dữ liệu lượt ra sân và chỉ số mỗi trận theo hai nhóm ngày.

*[Thuộc tính: Club_ID, Club_Name, Game_ID, Time_ID, Is_Weekend, Goals, Yellow_Cards, Red_Cards]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo CLB và loại ngày.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH ClubPeriods AS (
    SELECT f.Club_ID, t.Is_Weekend, COUNT(DISTINCT f.Game_ID) AS Covered_Games,
           SUM(f.Goals) AS Goals, SUM(f.Yellow_Cards) AS Yellow_Cards, SUM(f.Red_Cards) AS Red_Cards
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Time AS t ON t.Time_ID = f.Time_ID
    WHERE t.Is_Weekend IN (0, 1)
    GROUP BY f.Club_ID, t.Is_Weekend
),
Ranked AS (
    SELECT *, ROW_NUMBER() OVER (PARTITION BY Is_Weekend ORDER BY Goals DESC, Club_ID) AS Goal_Rank
    FROM ClubPeriods
),
CommonClubs AS (
    SELECT Club_ID FROM Ranked WHERE Is_Weekend = 0 AND Goal_Rank <= 30
    INTERSECT
    SELECT Club_ID FROM Ranked WHERE Is_Weekend = 1 AND Goal_Rank <= 30
)
SELECT r.Club_ID, c.Club_Name, r.Is_Weekend, r.Goals, r.Yellow_Cards, r.Red_Cards, r.Covered_Games,
       CAST(1.0 * r.Goals / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Goals_Per_Match,
       CAST(1.0 * r.Yellow_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Yellows_Per_Match,
       CAST(1.0 * r.Red_Cards / NULLIF(r.Covered_Games, 0) AS DECIMAL(18,8)) AS Reds_Per_Match
FROM Ranked AS r
JOIN CommonClubs AS cc ON cc.Club_ID = r.Club_ID
JOIN dbo.DIM_Club AS c ON c.Club_ID = r.Club_ID
ORDER BY r.Club_ID, r.Is_Weekend;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Đưa `DIM Club → Club ID` vào Rows và `DIM Time → Is Weekend` vào Columns. Thêm `Goals`, `Yellow Cards` và `Red Cards`. Mục 2.3 tính số trận phân biệt, tỷ lệ mỗi trận và giao hai danh sách Top 30.

### 2.2. PivotTable trong Excel

Dùng kết quả SSMS làm nguồn PivotTable để giữ tập giao CLB. Hai nhóm cột ứng với `Is Weekend = 0` (ngày thường) và `1` (cuối tuần).

### 2.3. Truy vấn MDX trong SSMS

`INTERSECT` giữ các CLB trong cả hai nhóm Top 30. Các độ đo tính trong truy vấn đếm trận phân biệt và chia số liệu theo từng loại ngày.

```mdx
WITH
    MEMBER [Measures].[Covered Match Count] AS
        COUNT(NONEMPTY([DIM Game].[Game ID].[Game ID].MEMBERS, [Measures].[FACT Player Match Perf Count]))
    MEMBER [Measures].[Goals Per Match] AS
        IIF([Measures].[Covered Match Count] = 0, NULL,
            [Measures].[Goals] / [Measures].[Covered Match Count]),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Yellow Cards Per Match] AS
        IIF([Measures].[Covered Match Count] = 0, NULL,
            [Measures].[Yellow Cards] / [Measures].[Covered Match Count]),
        FORMAT_STRING = '0.00'
    MEMBER [Measures].[Red Cards Per Match] AS
        IIF([Measures].[Covered Match Count] = 0, NULL,
            [Measures].[Red Cards] / [Measures].[Covered Match Count]),
        FORMAT_STRING = '0.00'
    SET [KnownClubs] AS
        EXCEPT(
            [DIM Club].[Club ID].[Club ID].MEMBERS,
            { [DIM Club].[Club ID].UNKNOWNMEMBER }
        )
    MEMBER [Measures].[Club Goal Rank Score] AS
        [Measures].[Goals] + 1.0 / ( 1 + [DIM Club].[Club ID].CURRENTMEMBER.PROPERTIES('KEY0', TYPED) )
    SET [WeekdayTop] AS
        TOPCOUNT(
            NONEMPTY([KnownClubs], ( [Measures].[FACT Player Match Perf Count], [DIM Time].[Is Weekend].&[0] )),
            30,
            ( [Measures].[Club Goal Rank Score], [DIM Time].[Is Weekend].&[0] )
        )
    SET [WeekendTop] AS
        TOPCOUNT(
            NONEMPTY([KnownClubs], ( [Measures].[FACT Player Match Perf Count], [DIM Time].[Is Weekend].&[1] )),
            30,
            ( [Measures].[Club Goal Rank Score], [DIM Time].[Is Weekend].&[1] )
        )
SELECT
    CROSSJOIN(
        { [DIM Time].[Is Weekend].&[0], [DIM Time].[Is Weekend].&[1] },
        { [Measures].[Goals], [Measures].[Yellow Cards], [Measures].[Red Cards],
          [Measures].[Covered Match Count], [Measures].[Goals Per Match],
          [Measures].[Yellow Cards Per Match], [Measures].[Red Cards Per Match] }
    ) ON COLUMNS,
    ORDER(
        INTERSECT([WeekdayTop], [WeekendTop]),
        [DIM Club].[Club ID].CURRENTMEMBER.PROPERTIES('KEY0', TYPED),
        BASC
    ) DIMENSION PROPERTIES MEMBER_CAPTION, KEY0,
            [DIM Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| CLB | Nhóm ngày | Bàn | Vàng | Đỏ | Số trận | Bàn/trận | Vàng/trận | Đỏ/trận |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Arsenal FC | Ngày thường | 65 | 52 | 0 | 34 | 1,91 | 1,53 | 0,00 |
| Arsenal FC | Cuối tuần | 134 | 93 | 1 | 60 | 2,23 | 1,55 | 0,02 |

Có 16 CLB trong cả hai Top 30. Xếp hạng trong từng nhóm ngày theo tổng bàn, ưu tiên mã CLB nhỏ hơn khi bằng bàn. Mẫu số là số trận phân biệt có lượt ra sân của CLB trong nhóm ngày tương ứng.

## 4. Kỹ thuật MDX

Hai lần `TOPCOUNT` ở hai ngữ cảnh `Is Weekend` tạo hai tập 30 CLB. `INTERSECT` giữ CLB chung và `CROSSJOIN` đặt bộ độ đo dưới hai nhóm cột.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
