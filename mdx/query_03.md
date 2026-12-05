# MDX Query 03: Cầu thủ đạt trên 20 đóng góp bàn thắng (G+A > 20) mùa 2023/2024
## (Calculated Measure `Goal Contributions`, hàm `FILTER` và sắp xếp `ORDER (BDESC)`)

---

## 1. Nội dung truy vấn & Bối cảnh nghiệp vụ

* **Nội dung truy vấn (Mục 1.3 Chương 1):** 3. Thống kê tổng số phút thi đấu (Minutes_Played) và tổng đóng góp bàn thắng (Goal_Contributions) của các cầu thủ có trên 20 lần góp công vào bàn thắng trong mùa giải Season 2023/2024.
  *[Thuộc tính: Player_Name, Minutes_Played, Goal_Contributions, Season]*
* **Cấp độ dữ liệu (Grain):** `FACT Player Match Perf` (Lượt ra sân)
* **Đối tượng phân tích:** Cầu thủ (`DIM_Player`), Trận đấu/Mùa (`DIM_Game`), Lượt ra sân (`FACT_Player_Match_Perf`).
* **Thuộc tính & Thước đo trong Cube:** `[DIM Player].[Player ID]`, `[DIM Game].[Season]`, `[Measures].[Minutes Played]`, Calculated Measure `[Measures].[Goal Contributions]`.

### Truy vấn T-SQL đối chiếu trên `DW_Football_Transfermarkt`
```sql
USE DW_Football_Transfermarkt;
GO

SELECT
    p.Player_ID,
    p.Player_Name,
    SUM(f.Minutes_Played)       AS Minutes_Played,
    SUM(f.Goals)                AS Goals,
    SUM(f.Assists)              AS Assists,
    SUM(f.Goals + f.Assists)    AS Goal_Contributions
FROM dbo.FACT_Player_Match_Perf AS f
JOIN dbo.DIM_Player AS p ON f.Player_ID = p.Player_ID
JOIN dbo.DIM_Game   AS g ON f.Game_ID   = g.Game_ID
WHERE g.Season = N'2023/2024'
GROUP BY p.Player_ID, p.Player_Name
HAVING SUM(f.Goals + f.Assists) > 20
ORDER BY Goal_Contributions DESC, Minutes_Played ASC;
```

---

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Lọc `DIM Game → Season = 2023/2024`. Đưa `DIM Player → Player ID` vào Rows, thêm `Minutes Played`, `Goals` và `Assists` vào Values. Điều kiện trên 20 bàn cộng kiến tạo được áp dụng trong mã ở mục 2.3.

### 2.2. PivotTable trong Excel

Chạy MDX ở mục 2.3 rồi dùng bảng kết quả làm nguồn PivotTable để giữ các độ đo và điều kiện được tính trong truy vấn.

### 2.3. Truy vấn MDX trong SSMS

`Goal Contributions` được định nghĩa trong truy vấn từ `Goals + Assists`. `FILTER` áp điều kiện lớn hơn 20 trong mùa 2023/2024.

```mdx
WITH
    MEMBER [Measures].[Goal Contributions] AS [Measures].[Goals] + [Measures].[Assists]
SELECT
    {
        [Measures].[Minutes Played],
        [Measures].[Goals],
        [Measures].[Assists],
        [Measures].[Goal Contributions]
    } ON COLUMNS,
    ORDER(
        FILTER(
            NONEMPTY(
                [DIM Player].[Player ID].[Player ID].MEMBERS,
                (
                    [Measures].[Goal Contributions],
                    [DIM Game].[Season].&[2023/2024]
                )
            ),
            [Measures].[Goal Contributions] > 20
        ),
        [Measures].[Goal Contributions],
        BDESC
    ) DIMENSION PROPERTIES MEMBER_CAPTION, KEY0,
            [DIM Player].[Player ID].[Player Name] ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [DIM Game].[Season].&[2023/2024] );
```

## 3. Bảng số liệu đối chiếu thực tế & Nhận xét

| STT | Player_ID | Player_Name | Minutes_Played | Goals | Assists | Goal_Contributions |
| :---: | ---: | :--- | ---: | ---: | ---: | ---: |
| 1 | 132098 | Harry Kane | 3.908 | 44 | 12 | 56 |
| 2 | 72522 | Luuk de Jong | 3.406 | 32 | 15 | 47 |
| 3 | 325443 | Viktor Gyökeres | 3.537 | 34 | 11 | 45 |
| 4 | 342229 | Kylian Mbappé | 3.239 | 35 | 7 | 42 |
| 5 | 68863 | Mauro Icardi | 3.555 | 28 | 11 | 39 |
| 6 | 418560 | Erling Haaland | 3.337 | 33 | 5 | 38 |
| 7 | 58864 | Pierre-Emerick Aubameyang | 3.659 | 27 | 11 | 38 |
| 8 | 148455 | Mohamed Salah | 2.935 | 23 | 14 | 37 |
| 9 | 368887 | Loïs Openda | 3.274 | 28 | 7 | 35 |
| 10 | 406635 | Phil Foden | 3.555 | 24 | 11 | 35 |

> **Nhận xét đối chiếu:** Có đúng **99 cầu thủ** đạt trên 20 đóng góp bàn thắng mùa 2023/2024 (dẫn đầu là **Harry Kane** với 56 G+A trong 3.908 phút). Dùng khóa `[DIM Player].[Player ID]` giúp phân biệt các cầu thủ trùng tên.

---

## 4. Đánh giá hiệu năng & Độ phức tạp thuật toán

* **Không gian lý thuyết:** $7.069 \text{ cầu thủ} \times 2 \text{ mùa} = 14.138 \text{ cells}$.
* **Sau lọc `NONEMPTY` & `FILTER`:** Còn $M = 99$ cầu thủ đạt ngưỡng `G+A > 20`; bộ nhớ kết quả $O(99)$.
* **Độ phức tạp thời gian:** $O(N_{2023}) + O(M \log M)$ với $N_{2023} = 5.239$ cầu thủ ra sân trong mùa 2023/2024.
