# MDX Query 10: Bàn thắng chính thức của Real Madrid (Club_ID = 418) trước từng đối thủ theo quý
## (Tỷ số từ `DIM Game`, quý và đối thủ từ lượt ra sân)

---

## 1. Nội dung truy vấn & Bối cảnh nghiệp vụ

* **Nội dung truy vấn (Mục 1.3 Chương 1):** 10. Thống kê tổng số bàn thắng của Real Madrid (Club_ID = 418) trước từng đối thủ theo quý của từng năm. Dùng tỷ số sau thời gian thi đấu, kể cả hiệp phụ, và loại bàn luân lưu. Tính mỗi trận một lần theo vai trò sân nhà hoặc sân khách của Real Madrid.
  *[Thuộc tính: Game_ID, Club_ID, Club_Name, Home_Club_ID, Away_Club_ID, Home_Club_Goals, Away_Club_Goals, Date, Full_Date, Year, Quarter]*
* **Cấp độ dữ liệu (Grain):** Một trận của Real Madrid, tổng hợp theo năm–quý và đối thủ.
* **Đối tượng phân tích:** `DIM Game`, `DIM Club`, `Opponent Club` và `DIM Time`.
* **Mã MDX** định nghĩa `Official Team Match Count` và `Official Team Goals` theo ngữ cảnh từng quý và đối thủ.

### Truy vấn T-SQL đối chiếu trên `DW_Football_Transfermarkt`
```sql
USE DW_Football_Transfermarkt;
GO

WITH Official_Team_Games AS (
    SELECT
        g.Game_ID,
        YEAR(g.[Date]) * 10000 + MONTH(g.[Date]) * 100 + DAY(g.[Date]) AS Time_ID,
        g.Home_Club_ID AS Club_ID,
        g.Away_Club_ID AS Opponent_Club_ID,
        g.Home_Club_Goals AS Official_Team_Goals
    FROM dbo.DIM_Game AS g
    WHERE g.Home_Club_ID = 418
    UNION ALL
    SELECT
        g.Game_ID,
        YEAR(g.[Date]) * 10000 + MONTH(g.[Date]) * 100 + DAY(g.[Date]) AS Time_ID,
        g.Away_Club_ID AS Club_ID,
        g.Home_Club_ID AS Opponent_Club_ID,
        g.Away_Club_Goals AS Official_Team_Goals
    FROM dbo.DIM_Game AS g
    WHERE g.Away_Club_ID = 418
)
SELECT
    t.[Year],
    t.[Quarter],
    opp.Club_ID                  AS Opponent_Club_ID,
    opp.Club_Name                AS Opponent_Name,
    COUNT(o.Game_ID)             AS Matches,
    SUM(o.Official_Team_Goals)   AS Official_Team_Goals
FROM Official_Team_Games AS o
JOIN dbo.DIM_Club AS opp ON o.Opponent_Club_ID = opp.Club_ID
JOIN dbo.DIM_Time AS t   ON o.Time_ID          = t.Time_ID
GROUP BY t.[Year], t.[Quarter], opp.Club_ID, opp.Club_Name
ORDER BY Official_Team_Goals DESC, t.[Year] ASC, t.[Quarter] ASC, opp.Club_ID ASC;
```

---

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Lọc `DIM Club → Club ID = 418`. Xem `DIM Time → Quarter`, `Opponent Club → Club ID`, `DIM Game → Game ID` và `FACT Player Match Perf → Is Home Game` cùng số lượt ra sân. Dùng mục 2.3 để gộp theo năm–quý và đối thủ bằng tỷ số chính thức.

### 2.2. PivotTable trong Excel

Dùng kết quả SSMS làm nguồn PivotTable. Đưa năm, quý và tên hoặc mã đối thủ vào Rows, số trận và bàn chính thức vào Values. Quý dùng khóa ghép năm–quý.

### 2.3. Truy vấn MDX trong SSMS

Lấy năm, quý, đối thủ và vai trò nhà–khách từ `FACT Player Match Perf`. Lấy tỷ số chính thức từ khóa `Home Club Goals` hoặc `Away Club Goals` trong `DIM Game`. Mỗi mã trận chỉ đóng góp một lần. Đã đối chiếu kho SQL để xác nhận cả 101 trận của Real Madrid đều có lượt ra sân cho phép gắn quý và đối thủ.

```mdx
WITH
    SET [MadridGames] AS
        NONEMPTY(
            CROSSJOIN(
                CROSSJOIN([DIM Time].[Quarter].[Quarter].MEMBERS,
                    [Opponent Club].[Club ID].[Club ID].MEMBERS),
                CROSSJOIN([DIM Game].[Game ID].[Game ID].MEMBERS,
                    [FACT Player Match Perf].[Is Home Game].[Is Home Game].MEMBERS)
            ),
            ([Measures].[FACT Player Match Perf Count], [DIM Club].[Club ID].&[418])
        )
    MEMBER [Measures].[Home Score] AS
        SUM(EXISTING [DIM Game].[Home Club Goals].[Home Club Goals].MEMBERS,
            [DIM Game].[Home Club Goals].CURRENTMEMBER.PROPERTIES('KEY0', TYPED))
    MEMBER [Measures].[Away Score] AS
        SUM(EXISTING [DIM Game].[Away Club Goals].[Away Club Goals].MEMBERS,
            [DIM Game].[Away Club Goals].CURRENTMEMBER.PROPERTIES('KEY0', TYPED))
    MEMBER [Measures].[Official Team Match Count] AS
        COUNT(EXISTING [MadridGames])
    MEMBER [Measures].[Official Team Goals] AS
        SUM(
            EXISTING [MadridGames],
            IIF([FACT Player Match Perf].[Is Home Game].CURRENTMEMBER.PROPERTIES('KEY0', TYPED) = 1,
                [Measures].[Home Score], [Measures].[Away Score])
        )
SELECT
    { [Measures].[Official Team Match Count], [Measures].[Official Team Goals] } ON COLUMNS,
    ORDER(
        NONEMPTY(
            CROSSJOIN([DIM Time].[Quarter].[Quarter].MEMBERS,
                [Opponent Club].[Club ID].[Club ID].MEMBERS),
            ([Measures].[FACT Player Match Perf Count], [DIM Club].[Club ID].&[418])
        ),
        [Measures].[Official Team Goals], BDESC
    ) DIMENSION PROPERTIES MEMBER_CAPTION, KEY0, KEY1,
            [Opponent Club].[Club ID].[Club Name] ON ROWS
FROM [DW Football Transfermarkt]
WHERE ([DIM Club].[Club ID].&[418]);
```

## 3. Bảng số liệu đối chiếu thực tế & Nhận xét

| Year | Quarter | Opponent_Club_ID | Opponent_Name | Số trận | Official_Team_Goals |
| ---: | ---: | ---: | :--- | ---: | ---: |
| 2023 | 4 | 6195 | SSC Napoli | 2 | 7 |
| 2023 | 1 | 31 | Liverpool FC | 2 | 6 |
| 2023 | 2 | 366 | Real Valladolid CF | 1 | 6 |
| 2022 | 4 | 371 | Celtic FC | 1 | 5 |
| 2023 | 4 | 1049 | Valencia CF | 1 | 5 |
| 2023 | 4 | 1075 | SC Braga | 2 | 5 |
| 2024 | 2 | 1108 | Deportivo Alavés | 1 | 5 |
| 2022 | 3 | 237 | RCD Mallorca | 1 | 4 |
| 2022 | 3 | 940 | Celta de Vigo | 1 | 4 |
| 2023 | 1 | 1531 | Elche CF | 1 | 4 |

> **Nhận xét đối chiếu:** Real Madrid ghi **216 bàn** trong **101 trận**, phân bổ trên 92 cặp quý và đối thủ (sau khi loại bàn luân lưu và dùng tỷ số sau thời gian thi đấu, kể cả hiệp phụ). Trong quý II năm 2024, Real ghi 4 bàn qua hai trận gặp Manchester City (tỷ số trận lượt về là 1–1 sau hiệp phụ).

---

## 4. Đánh giá hiệu năng & Độ phức tạp thuật toán

* **Không gian Descartes:** $8 \text{ quý} \times 272 \text{ đối thủ} = 2.176 \text{ tuples}$, co hẹp xuống $M = 92$ cặp thực tế nhờ `NONEMPTY`.
* **Độ phức tạp thời gian:** $O(M \log M)$ trên 101 bản ghi cấp đội – trận của Real Madrid.
