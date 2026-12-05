# MDX Query 01: Top 10 Vua dội bom Ngoại Hạng Anh mùa giải 2023/2024
## (Ứng dụng `TOPCOUNT`, `NONEMPTY` và thuộc tính khóa `Player ID` chống gộp cầu thủ trùng tên)

---

## 1. Nội dung truy vấn & Bối cảnh nghiệp vụ

* **Nội dung truy vấn (Mục 1.3 Chương 1):** 1. Thống kê 10 cầu thủ có số bàn thắng nhiều nhất tại giải đấu có mã giải Competition_ID = 'GB1' (Giải Ngoại Hạng Anh - Competition_Name) trong mùa giải Season 2023/2024.
  *[Thuộc tính: Player_Name, Goals, Competition_ID, Competition_Name, Season]*
* **Cấp độ dữ liệu (Grain):** `FACT Player Match Perf` (Lượt ra sân)
* **Đối tượng phân tích:** Cầu thủ (`DIM_Player`), Giải đấu (`DIM_Competition`), Trận đấu/Mùa giải (`DIM_Game`), Lượt ra sân (`FACT_Player_Match_Perf`).
* **Thuộc tính & Thước đo trong Cube:** `[DIM Player].[Player ID]`, `[DIM Competition].[Competition ID]`, `[DIM Game].[Season]`, `[Measures].[Goals]`.

### Truy vấn T-SQL đối chiếu trên `DW_Football_Transfermarkt`
```sql
USE DW_Football_Transfermarkt;
GO

SELECT TOP 10
    p.Player_ID,
    p.Player_Name,
    c.Competition_ID,
    c.Competition_Name,
    g.Season,
    SUM(f.Goals) AS Total_Goals
FROM dbo.FACT_Player_Match_Perf AS f
JOIN dbo.DIM_Player      AS p ON f.Player_ID      = p.Player_ID
JOIN dbo.DIM_Competition AS c ON f.Competition_ID = c.Competition_ID
JOIN dbo.DIM_Game        AS g ON f.Game_ID        = g.Game_ID
WHERE c.Competition_ID = N'GB1'
  AND g.Season = N'2023/2024'
GROUP BY p.Player_ID, p.Player_Name, c.Competition_ID, c.Competition_Name, g.Season
ORDER BY Total_Goals DESC, p.Player_ID ASC;
```

---

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Trong `DW Football Transfermarkt 1.cube`, mở **Browser → Design Mode**. Lọc `DIM Competition → Competition ID = GB1` và `DIM Game → Season = 2023/2024`. Đưa `Player ID` vào Rows và `Goals` vào Values, rồi áp dụng Top 10 theo bàn thắng.

### 2.2. PivotTable trong Excel

Kết nối Excel với cube `DW Football Transfermarkt`. Đặt `Competition ID` và `Season` trong Filters, `Player ID` trong Rows và `Goals` trong Values. Chọn `GB1`, `2023/2024` rồi áp dụng **Value Filters → Top 10** theo `Goals`. Kết quả mục 2.3 có cả tên và mã cầu thủ.

### 2.3. Truy vấn MDX trong SSMS

`TOPCOUNT` xếp theo bàn trong lát cắt giải `GB1` và mùa `2023/2024`. `KEY0` trả mã cầu thủ, thuộc tính `Player Name` trả nhãn tên.

```mdx
WITH MEMBER [Measures].[Competition Name] AS
    EXISTS(
        [DIM Competition].[Competition Name].[Competition Name].MEMBERS,
        { [DIM Competition].[Competition ID].&[GB1] }
    ).ITEM(0).ITEM(0).NAME
SELECT
    { [Measures].[Goals], [Measures].[Competition Name] } ON COLUMNS,
    TOPCOUNT(
        NONEMPTY(
            [DIM Player].[Player ID].[Player ID].MEMBERS,
            (
                [Measures].[Goals],
                [DIM Competition].[Competition ID].&[GB1],
                [DIM Game].[Season].&[2023/2024]
            )
        ),
        10,
        [Measures].[Goals]
    ) DIMENSION PROPERTIES MEMBER_CAPTION, KEY0,
            [DIM Player].[Player ID].[Player Name] ON ROWS
FROM [DW Football Transfermarkt]
WHERE (
    [DIM Competition].[Competition ID].&[GB1],
    [DIM Game].[Season].&[2023/2024]
);
```

## 3. Bảng số liệu đối chiếu thực tế & Nhận xét

| Hạng | Player_ID | Player_Name | Goals |
| :---: | ---: | :--- | ---: |
| 1 | 418560 | Erling Haaland | 27 |
| 2 | 568177 | Cole Palmer | 22 |
| 3 | 349066 | Alexander Isak | 21 |
| 4 | 258889 | Dominic Solanke | 19 |
| 5 | 324358 | Ollie Watkins | 19 |
| 6 | 406635 | Phil Foden | 19 |
| 7 | 148455 | Mohamed Salah | 18 |
| 8 | 91845 | Heung-min Son | 17 |
| 9 | 314875 | Jarrod Bowen | 16 |
| 10 | 420002 | Jean-Philippe Mateta | 16 |

> **Nhận xét đối chiếu:** MDX và T-SQL khớp 10 cầu thủ, dẫn đầu là **Erling Haaland** (27 bàn), **Cole Palmer** (22 bàn), **Alexander Isak** (21 bàn). Do có 3 cầu thủ đồng hạng 16 bàn (Bukayo Saka, Jean-Philippe Mateta, Jarrod Bowen), Excel Top 10 mặc định hiển thị 11 dòng giữ đồng hạng còn `TOPCOUNT` cắt đúng 10 dòng.

---

## 4. Đánh giá hiệu năng & Độ phức tạp thuật toán

* **Không gian lý thuyết:** $7.069 \text{ cầu thủ} \times 13 \text{ giải} \times 2 \text{ mùa} = 183.794 \text{ cells}$.
* **Sau tối ưu `NONEMPTY`:** Storage Engine quét Bitmap Index co hẹp xuống $M \approx 260$ cầu thủ ghi bàn ở GB1 mùa 2023/2024; bộ nhớ kết quả $O(10)$.
* `TOPCOUNT` lấy 10 thành viên từ tập đã lọc. Thời gian thực tế phụ thuộc số cầu thủ còn lại và kế hoạch của SSAS.
