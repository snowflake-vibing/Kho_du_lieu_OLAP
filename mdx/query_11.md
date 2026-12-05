# MDX Query 11 — Số trận và tổng bàn chính thức tại sân từ 60.000 chỗ

## 1. Nội dung truy vấn

Lọc theo sân thực tế ghi trong hồ sơ trận. Ghép tên sân với tên trong hồ sơ CLB để lấy sức chứa. Nếu nhiều hồ sơ ghi sức chứa cho cùng tên sân, lấy giá trị lớn nhất. Chỉ đưa vào sân ghép được tên và có ít nhất 60.000 chỗ. Trình bày theo sân và CLB chủ nhà, đếm mỗi mã trận một lần và cộng tỷ số chính thức của hai đội.

*[Thuộc tính: Game_ID, Home_Club_ID, Club_ID, Club_Name, Stadium, Stadium_Name, Stadium_Seats, Home_Club_Goals, Away_Club_Goals]*

**Cấp độ dữ liệu** là một trận, tổng hợp theo sân thực tế và CLB chủ nhà.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH LargeVenues AS (
    SELECT Stadium_Name, MAX(Stadium_Seats) AS Stadium_Seats
    FROM dbo.DIM_Club
    WHERE Stadium_Name IS NOT NULL AND Stadium_Seats >= 60000
    GROUP BY Stadium_Name
)
SELECT g.Stadium, c.Club_ID, c.Club_Name, v.Stadium_Seats,
       COUNT(DISTINCT g.Game_ID) AS Matches,
       SUM(g.Home_Club_Goals + g.Away_Club_Goals) AS Total_Match_Goals
FROM dbo.DIM_Game AS g
JOIN LargeVenues AS v ON v.Stadium_Name = g.Stadium
JOIN dbo.DIM_Club AS c ON c.Club_ID = g.Home_Club_ID
GROUP BY g.Stadium, c.Club_ID, c.Club_Name, v.Stadium_Seats
ORDER BY v.Stadium_Seats DESC, g.Stadium, c.Club_ID;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Đặt `DIM Game → Stadium` và `Home Club → Club ID` trên Rows, rồi thêm `Official Match Count`. Mục 2.3 ghép tên sân ghi trong trận với hồ sơ sức chứa và cộng tỷ số chính thức của hai đội.

### 2.2. PivotTable trong Excel

Dùng kết quả SSMS làm nguồn PivotTable để giữ đúng cặp tên sân và sức chứa. Khi tổng hợp theo sân, lấy `MAX` cho sức chứa và `SUM` cho số trận hoặc bàn.

### 2.3. Truy vấn MDX trong SSMS

`EXISTING` giữ các mã trận thuộc sân đang xét. `Official Match Count` lọc tiếp theo đội chủ nhà, và tỷ số lấy từ khóa bàn thắng của từng trận.

```mdx
WITH
    MEMBER [Measures].[Home Score] AS
        SUM(EXISTING [DIM Game].[Home Club Goals].[Home Club Goals].MEMBERS,
            [DIM Game].[Home Club Goals].CURRENTMEMBER.PROPERTIES('KEY0', TYPED))
    MEMBER [Measures].[Away Score] AS
        SUM(EXISTING [DIM Game].[Away Club Goals].[Away Club Goals].MEMBERS,
            [DIM Game].[Away Club Goals].CURRENTMEMBER.PROPERTIES('KEY0', TYPED))
    MEMBER [Measures].[Total Match Goals] AS
        SUM(NONEMPTY(EXISTING [DIM Game].[Game ID].[Game ID].MEMBERS, [Measures].[Official Match Count]),
            [Measures].[Home Score] + [Measures].[Away Score])
    SET [LargeVenueProfiles] AS
        CROSSJOIN(
            EXCEPT(
                [DIM Club].[Stadium Name].[Stadium Name].MEMBERS,
                { [DIM Club].[Stadium Name].UNKNOWNMEMBER }
            ),
            FILTER(
                EXCEPT(
                    [DIM Club].[Stadium Seats].[Stadium Seats].MEMBERS,
                    { [DIM Club].[Stadium Seats].UNKNOWNMEMBER }
                ),
                [DIM Club].[Stadium Seats].CURRENTMEMBER.MEMBER_VALUE >= 60000
            )
        )
    MEMBER [Measures].[Venue Stadium Seats] AS
        MAX(
            FILTER(
                [LargeVenueProfiles],
                [DIM Club].[Stadium Name].CURRENTMEMBER.NAME
                    = [DIM Game].[Stadium].CURRENTMEMBER.NAME
            ),
            [DIM Club].[Stadium Seats].CURRENTMEMBER.MEMBER_VALUE
        ),
        FORMAT_STRING = '#,##0'
    SET [KnownLargeGameVenues] AS
        FILTER(
            [DIM Game].[Stadium].[Stadium].MEMBERS,
            [Measures].[Venue Stadium Seats] >= 60000
        )
SELECT
    { [Measures].[Venue Stadium Seats], [Measures].[Official Match Count],
      [Measures].[Total Match Goals] } ON COLUMNS,
    ORDER(
        NONEMPTY(
            CROSSJOIN(
                [KnownLargeGameVenues],
                EXCEPT(
                    [Home Club].[Club ID].[Club ID].MEMBERS,
                    { [Home Club].[Club ID].UNKNOWNMEMBER }
                )
            ),
            [Measures].[Official Match Count]
        ),
        [Measures].[Venue Stadium Seats],
        BDESC
    ) DIMENSION PROPERTIES MEMBER_CAPTION, KEY0,
            [Home Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| Sân | CLB chủ nhà | Sức chứa | Trận | Tổng bàn hai đội |
| --- | --- | ---: | ---: | ---: |
| Santiago Bernabéu | Real Madrid | 83.186 | 50 | 154 |
| SIGNAL IDUNA PARK | Borussia Dortmund | 81.365 | 44 | 150 |
| Atatürk Olimpiyat | Manchester City | 77.563 | 1 | 1 |

Có 20 sân, 27 tổ hợp sân–CLB chủ nhà, 904 trận và 2.830 bàn chính thức. Tên sân khác nhau do đổi tên hoặc do nguồn ghi khác sẽ chỉ được tính nếu tên sân thực tế có bản ghi sức chứa tương ứng.

## 4. Kỹ thuật MDX

`CROSSJOIN` ghép tên sân với sức chứa trong chiều hồ sơ CLB. `FILTER` và `MAX` tra sức chứa theo tên sân thực tế. `NONEMPTY` chỉ giữ các cặp sân–đội chủ nhà có trận.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
