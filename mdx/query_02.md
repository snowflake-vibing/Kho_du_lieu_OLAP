# MDX Query 02 — Top 10 CLB ghi bàn năm 2023 và tăng trưởng theo quý

## 1. Nội dung truy vấn

Xếp hạng CLB theo tổng bàn của cầu thủ trong năm dương lịch 2023. Dùng cùng 10 CLB khi mở dòng tổng năm xuống bốn quý. Tăng trưởng quý bằng (bàn quý này − bàn quý trước) / bàn quý trước. Để trống ở quý I, khi thiếu dữ liệu hoặc khi quý trước có 0 bàn.

*[Thuộc tính: Club_ID, Club_Name, Time_ID, Year, Quarter, Goals]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo CLB và kỳ lịch.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH ClubQuarter AS (
    SELECT f.Club_ID, t.[Quarter], SUM(f.Goals) AS Goals
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Time AS t ON t.Time_ID = f.Time_ID
    WHERE t.[Year] = 2023
    GROUP BY f.Club_ID, t.[Quarter]
),
TopClubs AS (
    SELECT TOP (10) Club_ID, SUM(Goals) AS Year_Goals
    FROM ClubQuarter
    GROUP BY Club_ID
    ORDER BY Year_Goals DESC, Club_ID
),
QuarterComparison AS (
    SELECT cq.Club_ID, cq.[Quarter], cq.Goals,
           LAG(cq.[Quarter]) OVER (PARTITION BY cq.Club_ID ORDER BY cq.[Quarter]) AS Prior_Quarter,
           LAG(cq.Goals) OVER (PARTITION BY cq.Club_ID ORDER BY cq.[Quarter]) AS Prior_Goals
    FROM ClubQuarter AS cq
    JOIN TopClubs AS tc ON tc.Club_ID = cq.Club_ID
),
Results AS (
    SELECT Club_ID, CAST(NULL AS INT) AS [Quarter], Year_Goals AS Goals,
           CAST(NULL AS DECIMAL(18,8)) AS QoQ_Growth
    FROM TopClubs
    UNION ALL
    SELECT Club_ID, [Quarter], Goals,
           CASE WHEN Prior_Quarter = [Quarter] - 1
                THEN CAST(1.0 * (Goals - Prior_Goals) / NULLIF(Prior_Goals, 0) AS DECIMAL(18,8))
           END
    FROM QuarterComparison
)
SELECT r.Club_ID, c.Club_Name, 2023 AS [Year], r.[Quarter], r.Goals, r.QoQ_Growth
FROM Results AS r
JOIN dbo.DIM_Club AS c ON c.Club_ID = r.Club_ID
JOIN TopClubs AS tc ON tc.Club_ID = r.Club_ID
ORDER BY tc.Year_Goals DESC, r.Club_ID, r.[Quarter];
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Kéo `DIM Club → Club ID` và `DIM Time → Hierarchy` vào Rows, `Goals` vào Values. Lọc năm 2023 và mở cấp quý. Dùng mục 2.3 để cố định đúng danh sách Top 10 ở cấp năm và tính tăng trưởng.

### 2.2. PivotTable trong Excel

Dùng phân cấp lịch trên Columns để mở từ năm xuống quý. Dùng kết quả SSMS làm nguồn PivotTable để giữ cùng 10 CLB cho toàn năm và các tỷ lệ tăng trưởng đã tính.

### 2.3. Truy vấn MDX trong SSMS

`DRILLDOWNLEVEL` mở năm 2023 xuống quý. Thứ hạng CLB lấy từ tổng của cả năm. So sánh chỉ thực hiện với quý liền trước trong cùng năm.

```mdx
WITH
    SET [Year2023] AS { [DIM Time].[Hierarchy].[Year].&[2023] }
    SET [YearAndQuarters] AS
        DRILLDOWNLEVEL([Year2023], [DIM Time].[Hierarchy].[Year])
    MEMBER [Measures].[2023 Club Rank Score] AS
        ( [Measures].[Goals], [Year2023].ITEM(0) )
        + 1.0 / ( 1 + [DIM Club].[Club ID].CURRENTMEMBER.PROPERTIES('KEY0', TYPED) )
    SET [TopClubs] AS
        TOPCOUNT(
            NONEMPTY(
                EXCEPT(
                    [DIM Club].[Club ID].[Club ID].MEMBERS,
                    { [DIM Club].[Club ID].UNKNOWNMEMBER }
                ),
                ( [Measures].[FACT Player Match Perf Count], [Year2023].ITEM(0) )
            ),
            10,
            [Measures].[2023 Club Rank Score]
        )
    MEMBER [Measures].[QoQ Goals Growth] AS
        IIF(
            [DIM Time].[Hierarchy].CURRENTMEMBER.LEVEL
                IS [DIM Time].[Hierarchy].[Quarter]
            AND [DIM Time].[Hierarchy].CURRENTMEMBER.PREVMEMBER.PARENT
                IS [DIM Time].[Hierarchy].CURRENTMEMBER.PARENT
            AND NOT ISEMPTY([Measures].[Goals])
            AND ( [DIM Time].[Hierarchy].CURRENTMEMBER.PREVMEMBER, [Measures].[Goals] ) <> 0,
            (
                [Measures].[Goals]
                - ( [DIM Time].[Hierarchy].CURRENTMEMBER.PREVMEMBER, [Measures].[Goals] )
            ) / ( [DIM Time].[Hierarchy].CURRENTMEMBER.PREVMEMBER, [Measures].[Goals] ),
            NULL
        ),
        FORMAT_STRING = '0.00%'
SELECT
    { [Measures].[Goals], [Measures].[QoQ Goals Growth] } ON COLUMNS,
    NONEMPTY(CROSSJOIN([TopClubs], [YearAndQuarters]), [Measures].[FACT Player Match Perf Count])
        DIMENSION PROPERTIES MEMBER_CAPTION, KEY0, MEMBER_UNIQUE_NAME,
            [DIM Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt];
```

## 3. Kết quả đối chiếu

| CLB | Kỳ | Bàn | Tăng trưởng so với quý trước |
| --- | --- | ---: | ---: |
| Manchester City | Năm 2023 | 129 | — |
| Manchester City | Quý I | 30 | — |
| Manchester City | Quý II | 37 | +23,33% |
| Manchester City | Quý III | 20 | −45,95% |
| Manchester City | Quý IV | 42 | +110,00% |

Có 10 dòng tổng năm và 40 dòng theo quý. Khi đồng hạng bàn thắng cả năm, ưu tiên mã CLB nhỏ hơn. Tỷ lệ tăng trưởng dùng số bàn của quý liền trước và hiển thị cạnh số bàn tuyệt đối.

## 4. Kỹ thuật MDX

`TOPCOUNT` chọn Top 10 một lần trên kết quả năm. `DRILLDOWNLEVEL` giữ cấp năm và mở cấp quý. `PREVMEMBER` lấy kỳ liền trước, còn `PARENT` kiểm tra ranh giới năm.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
