# MDX Query 04 — Bàn thắng, kiến tạo và phút thi đấu theo nhóm tuổi năm 2023

## 1. Nội dung truy vấn

Tính tuổi tại ngày thi đấu. Tổng hợp theo ba nhóm ≤21, 22–29 và ≥30, đồng thời hiển thị từng tuổi trong nhóm. Phút trung bình tính trên các lượt ra sân có dữ liệu phút. Bỏ lượt không xác định tuổi hoặc tuổi không dương.

*[Thuộc tính: Player_ID, Date_Of_Birth, Game_ID, Date, Time_ID, Year, Goals, Assists, Minutes_Played]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo tuổi tại trận.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH PerfAge AS (
    SELECT f.Goals, f.Assists, f.Minutes_Played,
           DATEDIFF(YEAR, p.Date_Of_Birth, g.[Date])
           - CASE WHEN MONTH(p.Date_Of_Birth) > MONTH(g.[Date])
                  OR (MONTH(p.Date_Of_Birth) = MONTH(g.[Date])
                      AND DAY(p.Date_Of_Birth) > DAY(g.[Date]))
                  THEN 1 ELSE 0 END AS Age_At_Match
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Player AS p ON f.Player_ID = p.Player_ID
    JOIN dbo.DIM_Game AS g ON f.Game_ID = g.Game_ID
    JOIN dbo.DIM_Time AS t ON f.Time_ID = t.Time_ID
    WHERE t.[Year] = 2023 AND p.Date_Of_Birth IS NOT NULL
),
AgeBands AS (
    SELECT *, CASE WHEN Age_At_Match <= 21 THEN N'≤21'
                   WHEN Age_At_Match <= 29 THEN N'22–29'
                   ELSE N'≥30' END AS Age_Band
    FROM PerfAge
    WHERE Age_At_Match > 0
)
SELECT Age_Band, Age_At_Match, SUM(Goals) AS Goals, SUM(Assists) AS Assists,
       AVG(CAST(Minutes_Played AS FLOAT)) AS Avg_Minutes_Played,
       COUNT(*) AS Appearances
FROM AgeBands
GROUP BY GROUPING SETS ((Age_Band), (Age_Band, Age_At_Match))
ORDER BY MIN(Age_At_Match), GROUPING(Age_At_Match) DESC;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Lọc `DIM Time → Year = 2023`. Đặt `Player Age At Match` trên hàng, thêm `Goals`, `Assists`, `Avg Minutes Played` và `Appearance Count` vào Values để xem từng tuổi.

### 2.2. PivotTable trong Excel

Dùng `Player Age At Match` làm hàng để kiểm tra chi tiết. Dùng kết quả SSMS nếu cần cả dòng tổng nhóm. Các dòng tổng nhóm tính trung bình bằng tổng số phút chia số lượt có ghi nhận phút.

### 2.3. Truy vấn MDX trong SSMS

```mdx
WITH
    SET [ValidAges] AS
        FILTER(
            NONEMPTY(
                EXCEPT(
                    [DIM Appearance Context].[Player Age At Match].[Player Age At Match].MEMBERS,
                    { [DIM Appearance Context].[Player Age At Match].UNKNOWNMEMBER }
                ),
                [Measures].[Appearance Count]
            ),
            [DIM Appearance Context].[Player Age At Match].CURRENTMEMBER.MEMBER_VALUE > 0
        )
    SET [YoungAges] AS
        FILTER([ValidAges], [DIM Appearance Context].[Player Age At Match].CURRENTMEMBER.MEMBER_VALUE <= 21)
    SET [PrimeAges] AS
        FILTER(
            [ValidAges],
            [DIM Appearance Context].[Player Age At Match].CURRENTMEMBER.MEMBER_VALUE >= 22
            AND [DIM Appearance Context].[Player Age At Match].CURRENTMEMBER.MEMBER_VALUE <= 29
        )
    SET [SeniorAges] AS
        FILTER([ValidAges], [DIM Appearance Context].[Player Age At Match].CURRENTMEMBER.MEMBER_VALUE >= 30)
    MEMBER [DIM Appearance Context].[Player Age At Match].[≤21] AS SUM([YoungAges])
    MEMBER [DIM Appearance Context].[Player Age At Match].[22–29] AS SUM([PrimeAges])
    MEMBER [DIM Appearance Context].[Player Age At Match].[≥30] AS SUM([SeniorAges])
    MEMBER [Measures].[Minutes per Recorded Appearance] AS
        IIF(
            [Measures].[Minutes Recorded] = 0,
            NULL,
            [Measures].[Minutes Played] / [Measures].[Minutes Recorded]
        ),
        SOLVE_ORDER = 10,
        FORMAT_STRING = '0.00'
SELECT
    { [Measures].[Goals], [Measures].[Assists],
      [Measures].[Minutes per Recorded Appearance], [Measures].[Appearance Count] } ON COLUMNS,
    UNION(
        UNION(
            UNION({ [DIM Appearance Context].[Player Age At Match].[≤21] }, [YoungAges]),
            UNION({ [DIM Appearance Context].[Player Age At Match].[22–29] }, [PrimeAges])
        ),
        UNION({ [DIM Appearance Context].[Player Age At Match].[≥30] }, [SeniorAges])
    ) ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [DIM Time].[Year].&[2023] );
```

## 3. Kết quả đối chiếu

| Nhóm tuổi | Bàn | Kiến tạo | Phút TB/lượt | Lượt ra sân |
| --- | ---: | ---: | ---: | ---: |
| ≤21 | 1.222 | 1.060 | 53,68 | 16.015 |
| 22–29 | 6.525 | 4.982 | 65,42 | 69.903 |
| ≥30 | 2.218 | 1.587 | 68,46 | 25.222 |

Kết quả gồm ba dòng tổng nhóm và 28 dòng độ tuổi từ 15 đến 42. Cùng một cầu thủ có thể xuất hiện ở hai độ tuổi trong năm nếu có trận đấu trước và sau sinh nhật.

## 4. Kỹ thuật MDX

`NONEMPTY` giới hạn tập tuổi có lượt ra sân. `FILTER` tạo ba tập tuổi và `UNION` ghép mỗi dòng tổng với các dòng chi tiết. Độ đo phút trung bình dùng `Minutes Recorded` làm mẫu số.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
