# MDX Query 07 — Pareto 80% số bàn thắng theo quốc tịch tại các giải đấu ở Anh

## 1. Nội dung truy vấn

Tìm số ít quốc tịch đứng đầu đủ đạt ngưỡng 80% bàn thắng của các cầu thủ đã biết quốc tịch ở các giải đấu tại Anh. Hiện số bàn, tỷ trọng riêng và tỷ trọng tích lũy, bao gồm quốc tịch đưa tổng tích lũy qua ngưỡng.

*[Thuộc tính: Player_ID, Competition_ID, Country_Of_Citizenship, Country_Name, Goals]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo quốc tịch.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

WITH EnglandGoals AS (
    SELECT p.Country_Of_Citizenship, SUM(f.Goals) AS Goals
    FROM dbo.FACT_Player_Match_Perf AS f
    JOIN dbo.DIM_Player AS p ON f.Player_ID = p.Player_ID
    JOIN dbo.DIM_Competition AS c ON f.Competition_ID = c.Competition_ID
    WHERE c.Country_Name = N'England' AND p.Country_Of_Citizenship IS NOT NULL
    GROUP BY p.Country_Of_Citizenship
),
Shares AS (
    SELECT Country_Of_Citizenship, Goals,
           SUM(Goals) OVER () AS All_Known_Goals,
           SUM(Goals) OVER (
               ORDER BY Goals DESC, Country_Of_Citizenship ASC ROWS UNBOUNDED PRECEDING
           ) AS Running_Goals
    FROM EnglandGoals
)
SELECT Country_Of_Citizenship, Goals,
       CAST(1.0 * Goals / NULLIF(All_Known_Goals, 0) AS DECIMAL(18,8)) AS Goal_Share,
       CAST(1.0 * Running_Goals / NULLIF(All_Known_Goals, 0) AS DECIMAL(18,8)) AS Cumulative_Goal_Share
FROM Shares
WHERE 5 * (Running_Goals - Goals) < 4 * All_Known_Goals
ORDER BY Goals DESC, Country_Of_Citizenship ASC;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Lọc `DIM Competition → Country Name = England`. Đặt `DIM Player → Country Of Citizenship` trên Rows, bỏ thành viên chưa xác định và thêm `Goals`. Mục 2.3 tính tỷ trọng và chọn các quốc tịch đủ đạt ngưỡng tích lũy 80%.

### 2.2. PivotTable trong Excel

Chạy MDX ở mục 2.3 rồi dùng bảng kết quả làm nguồn PivotTable để giữ các độ đo và điều kiện được tính trong truy vấn.

### 2.3. Truy vấn MDX trong SSMS

Mẫu số tỷ trọng là số bàn của các quốc tịch có tên hợp lệ trong lát cắt England. `TOPPERCENT` giữ cả quốc tịch đưa tổng tích lũy qua ngưỡng.

```mdx
WITH
    SET [KnownNationalities] AS
        ORDER(
            NONEMPTY(
                FILTER(
                    [DIM Player].[Country Of Citizenship].[Country Of Citizenship].MEMBERS,
                    LEN([DIM Player].[Country Of Citizenship].CURRENTMEMBER.NAME) > 0
                    AND NOT ([DIM Player].[Country Of Citizenship].CURRENTMEMBER
                        IS [DIM Player].[Country Of Citizenship].UNKNOWNMEMBER)
                ),
                [Measures].[Goals]
            ),
            [Measures].[Goals],
            BDESC
        )
    MEMBER [Measures].[Pct Of Country Goals] AS
        IIF(SUM([KnownNationalities], [Measures].[Goals]) = 0, NULL,
            [Measures].[Goals] / SUM([KnownNationalities], [Measures].[Goals])),
        FORMAT_STRING = '0.00%'
    SET [ParetoNationalities] AS TOPPERCENT([KnownNationalities], 80, [Measures].[Goals])
    MEMBER [Measures].[Cumulative Goal Share] AS
        IIF(
            SUM([KnownNationalities], [Measures].[Goals]) = 0,
            NULL,
            SUM(
                HEAD(
                    [KnownNationalities],
                    RANK([DIM Player].[Country Of Citizenship].CURRENTMEMBER, [KnownNationalities])
                ),
                [Measures].[Goals]
            ) / SUM([KnownNationalities], [Measures].[Goals])
        ),
        FORMAT_STRING = '0.00%'
SELECT
    { [Measures].[Goals], [Measures].[Pct Of Country Goals], [Measures].[Cumulative Goal Share] } ON COLUMNS,
    [ParetoNationalities] ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [DIM Competition].[Country Name].&[England] );
```

## 3. Kết quả đối chiếu

| Hạng | Quốc tịch | Bàn | Tỷ trọng | Tích lũy |
| ---: | --- | ---: | ---: | ---: |
| 1 | England | 714 | 31,97% | 31,97% |
| 17 | Nigeria | 37 | 1,66% | 78,86% |
| 18 | Ghana | 35 | 1,57% | 80,43% |

18 quốc tịch đầu đóng góp 1.796 trong 2.233 bàn có quốc tịch hợp lệ. Toàn bộ lát cắt England có 2.236 bàn. Để xem bảng xếp hạng đầy đủ 75 quốc tịch, đổi tập hàng trong MDX thành `[KnownNationalities]`.

## 4. Kỹ thuật MDX

`TOPPERCENT` lấy nhóm đến ngưỡng. `RANK` và `HEAD` chọn phần đầu bảng xếp hạng để `SUM` số bàn tích lũy trên cùng mẫu số.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
