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

Lọc `DIM Time → Year = 2023`. Đặt `Full Date` và `DIM Player → Date Of Birth` trên Rows. Thêm `Goals`, `Assists`, `Minutes Played` và `FACT Player Match Perf Count` để kiểm tra đầu vào. Mục 2.3 tính tuổi theo ngày thi đấu và trả các dòng tổng nhóm.

### 2.2. PivotTable trong Excel

Dùng kết quả SSMS làm nguồn PivotTable. Giữ riêng dòng chi tiết và dòng tổng nhóm có sẵn để tránh cộng trùng hoặc lấy trung bình của các giá trị trung bình.

### 2.3. Truy vấn MDX trong SSMS

Mỗi tuổi dùng hai năm sinh liên tiếp, sau đó so tháng–ngày thi đấu với sinh nhật để lấy đúng tuổi tròn. Phạm vi khai báo 14–45 bao phủ các tuổi 15–42 có dữ liệu của năm 2023. Kho đang kiểm tra có số phút ở mọi lượt ra sân, nên số lượt là mẫu số cho phút trung bình.

```mdx
WITH
    SET [Match Dates] AS EXISTS([DIM Time].[Full Date].[Full Date].MEMBERS, { [DIM Time].[Year].&[2023] })
    SET [Birth Dates] AS FILTER([DIM Player].[Date Of Birth].[Date Of Birth].MEMBERS, LEN([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME) = 10)
    MEMBER [Measures].[Average Minutes] AS
        IIF([Measures].[FACT Player Match Perf Count] = 0, NULL, [Measures].[Minutes Played] / [Measures].[FACT Player Match Perf Count]),
        SOLVE_ORDER = 20, FORMAT_STRING = '0.00'
    SET [Age 14 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2008-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2010-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2009',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 14] AS SUM([Age 14 Tuples])
    SET [Age 15 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2007-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2009-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2008',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 15] AS SUM([Age 15 Tuples])
    SET [Age 16 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2006-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2008-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2007',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 16] AS SUM([Age 16 Tuples])
    SET [Age 17 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2005-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2007-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2006',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 17] AS SUM([Age 17 Tuples])
    SET [Age 18 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2004-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2006-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2005',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 18] AS SUM([Age 18 Tuples])
    SET [Age 19 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2003-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2005-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2004',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 19] AS SUM([Age 19 Tuples])
    SET [Age 20 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2002-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2004-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2003',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 20] AS SUM([Age 20 Tuples])
    SET [Age 21 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2001-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2003-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2002',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 21] AS SUM([Age 21 Tuples])
    SET [Age 22 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2000-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2002-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2001',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 22] AS SUM([Age 22 Tuples])
    SET [Age 23 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1999-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2001-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '2000',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 23] AS SUM([Age 23 Tuples])
    SET [Age 24 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1998-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '2000-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1999',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 24] AS SUM([Age 24 Tuples])
    SET [Age 25 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1997-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1999-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1998',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 25] AS SUM([Age 25 Tuples])
    SET [Age 26 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1996-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1998-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1997',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 26] AS SUM([Age 26 Tuples])
    SET [Age 27 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1995-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1997-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1996',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 27] AS SUM([Age 27 Tuples])
    SET [Age 28 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1994-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1996-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1995',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 28] AS SUM([Age 28 Tuples])
    SET [Age 29 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1993-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1995-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1994',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 29] AS SUM([Age 29 Tuples])
    SET [Age 30 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1992-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1994-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1993',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 30] AS SUM([Age 30 Tuples])
    SET [Age 31 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1991-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1993-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1992',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 31] AS SUM([Age 31 Tuples])
    SET [Age 32 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1990-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1992-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1991',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 32] AS SUM([Age 32 Tuples])
    SET [Age 33 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1989-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1991-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1990',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 33] AS SUM([Age 33 Tuples])
    SET [Age 34 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1988-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1990-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1989',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 34] AS SUM([Age 34 Tuples])
    SET [Age 35 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1987-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1989-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1988',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 35] AS SUM([Age 35 Tuples])
    SET [Age 36 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1986-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1988-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1987',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 36] AS SUM([Age 36 Tuples])
    SET [Age 37 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1985-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1987-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1986',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 37] AS SUM([Age 37 Tuples])
    SET [Age 38 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1984-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1986-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1985',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 38] AS SUM([Age 38 Tuples])
    SET [Age 39 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1983-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1985-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1984',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 39] AS SUM([Age 39 Tuples])
    SET [Age 40 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1982-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1984-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1983',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 40] AS SUM([Age 40 Tuples])
    SET [Age 41 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1981-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1983-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1982',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 41] AS SUM([Age 41 Tuples])
    SET [Age 42 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1980-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1982-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1981',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 42] AS SUM([Age 42 Tuples])
    SET [Age 43 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1979-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1981-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1980',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 43] AS SUM([Age 43 Tuples])
    SET [Age 44 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1978-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1980-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1979',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 44] AS SUM([Age 44 Tuples])
    SET [Age 45 Tuples] AS
        FILTER(
            NONEMPTY([Match Dates] * FILTER([Birth Dates],
                [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '1977-01-01'
                AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME < '1979-01-01'),
                [Measures].[FACT Player Match Perf Count]),
            IIF(LEFT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 4) = '1978',
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) >= RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5),
                RIGHT([DIM Time].[Full Date].CURRENTMEMBER.NAME, 5) < RIGHT([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME, 5))
        )
    MEMBER [DIM Player].[Date Of Birth].[Tuổi 45] AS SUM([Age 45 Tuples])
    MEMBER [DIM Player].[Date Of Birth].[≤21] AS SUM({
        [DIM Player].[Date Of Birth].[Tuổi 14],
        [DIM Player].[Date Of Birth].[Tuổi 15],
        [DIM Player].[Date Of Birth].[Tuổi 16],
        [DIM Player].[Date Of Birth].[Tuổi 17],
        [DIM Player].[Date Of Birth].[Tuổi 18],
        [DIM Player].[Date Of Birth].[Tuổi 19],
        [DIM Player].[Date Of Birth].[Tuổi 20],
        [DIM Player].[Date Of Birth].[Tuổi 21]
    })
    MEMBER [DIM Player].[Date Of Birth].[22–29] AS SUM({
        [DIM Player].[Date Of Birth].[Tuổi 22],
        [DIM Player].[Date Of Birth].[Tuổi 23],
        [DIM Player].[Date Of Birth].[Tuổi 24],
        [DIM Player].[Date Of Birth].[Tuổi 25],
        [DIM Player].[Date Of Birth].[Tuổi 26],
        [DIM Player].[Date Of Birth].[Tuổi 27],
        [DIM Player].[Date Of Birth].[Tuổi 28],
        [DIM Player].[Date Of Birth].[Tuổi 29]
    })
    MEMBER [DIM Player].[Date Of Birth].[≥30] AS SUM({
        [DIM Player].[Date Of Birth].[Tuổi 30],
        [DIM Player].[Date Of Birth].[Tuổi 31],
        [DIM Player].[Date Of Birth].[Tuổi 32],
        [DIM Player].[Date Of Birth].[Tuổi 33],
        [DIM Player].[Date Of Birth].[Tuổi 34],
        [DIM Player].[Date Of Birth].[Tuổi 35],
        [DIM Player].[Date Of Birth].[Tuổi 36],
        [DIM Player].[Date Of Birth].[Tuổi 37],
        [DIM Player].[Date Of Birth].[Tuổi 38],
        [DIM Player].[Date Of Birth].[Tuổi 39],
        [DIM Player].[Date Of Birth].[Tuổi 40],
        [DIM Player].[Date Of Birth].[Tuổi 41],
        [DIM Player].[Date Of Birth].[Tuổi 42],
        [DIM Player].[Date Of Birth].[Tuổi 43],
        [DIM Player].[Date Of Birth].[Tuổi 44],
        [DIM Player].[Date Of Birth].[Tuổi 45]
    })
SELECT
    { [Measures].[Goals], [Measures].[Assists], [Measures].[Average Minutes], [Measures].[FACT Player Match Perf Count] } ON COLUMNS,
    NONEMPTY({
        [DIM Player].[Date Of Birth].[≤21],
        [DIM Player].[Date Of Birth].[Tuổi 14],
        [DIM Player].[Date Of Birth].[Tuổi 15],
        [DIM Player].[Date Of Birth].[Tuổi 16],
        [DIM Player].[Date Of Birth].[Tuổi 17],
        [DIM Player].[Date Of Birth].[Tuổi 18],
        [DIM Player].[Date Of Birth].[Tuổi 19],
        [DIM Player].[Date Of Birth].[Tuổi 20],
        [DIM Player].[Date Of Birth].[Tuổi 21],
        [DIM Player].[Date Of Birth].[22–29],
        [DIM Player].[Date Of Birth].[Tuổi 22],
        [DIM Player].[Date Of Birth].[Tuổi 23],
        [DIM Player].[Date Of Birth].[Tuổi 24],
        [DIM Player].[Date Of Birth].[Tuổi 25],
        [DIM Player].[Date Of Birth].[Tuổi 26],
        [DIM Player].[Date Of Birth].[Tuổi 27],
        [DIM Player].[Date Of Birth].[Tuổi 28],
        [DIM Player].[Date Of Birth].[Tuổi 29],
        [DIM Player].[Date Of Birth].[≥30],
        [DIM Player].[Date Of Birth].[Tuổi 30],
        [DIM Player].[Date Of Birth].[Tuổi 31],
        [DIM Player].[Date Of Birth].[Tuổi 32],
        [DIM Player].[Date Of Birth].[Tuổi 33],
        [DIM Player].[Date Of Birth].[Tuổi 34],
        [DIM Player].[Date Of Birth].[Tuổi 35],
        [DIM Player].[Date Of Birth].[Tuổi 36],
        [DIM Player].[Date Of Birth].[Tuổi 37],
        [DIM Player].[Date Of Birth].[Tuổi 38],
        [DIM Player].[Date Of Birth].[Tuổi 39],
        [DIM Player].[Date Of Birth].[Tuổi 40],
        [DIM Player].[Date Of Birth].[Tuổi 41],
        [DIM Player].[Date Of Birth].[Tuổi 42],
        [DIM Player].[Date Of Birth].[Tuổi 43],
        [DIM Player].[Date Of Birth].[Tuổi 44],
        [DIM Player].[Date Of Birth].[Tuổi 45]
    }, [Measures].[FACT Player Match Perf Count]) ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| Nhóm tuổi | Bàn | Kiến tạo | Phút TB/lượt | Lượt ra sân |
| --- | ---: | ---: | ---: | ---: |
| ≤21 | 1.222 | 1.060 | 53,68 | 16.015 |
| 22–29 | 6.525 | 4.982 | 65,42 | 69.903 |
| ≥30 | 2.218 | 1.587 | 68,46 | 25.222 |

Kết quả gồm ba dòng tổng nhóm và 28 dòng độ tuổi từ 15 đến 42. Cùng một cầu thủ có thể xuất hiện ở hai độ tuổi trong năm nếu có trận đấu trước và sau sinh nhật.

## 4. Kỹ thuật MDX

`NONEMPTY` giữ các cặp ngày sinh và ngày thi đấu có lượt ra sân. `FILTER` xác định tuổi tròn và `SUM` tính tổng từng nhóm. Trung bình nhóm dùng tổng phút của nhóm chia tổng lượt ra sân của nhóm.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
