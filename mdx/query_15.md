# MDX Query 15: Bàn thắng và thẻ phạt của cầu thủ trẻ sinh từ 01/01/2004 theo ngày thi đấu
## (Truy vấn nhóm ngày sinh `Date_Of_Birth >= 2004-01-01` bằng truy vấn con MDX)

---

## 1. Nội dung truy vấn & Bối cảnh nghiệp vụ

* **Nội dung truy vấn (Mục 1.3 Chương 1):** 15. Thống kê số lượng bàn thắng (Goals) và thẻ phạt (Yellow_Cards, Red_Cards) của các cầu thủ trẻ sinh từ ngày 01/01/2004 (Date_Of_Birth) theo ngày thi đấu cụ thể (Full_Date)
  *[Thuộc tính: Date_Of_Birth, Full_Date, Goals, Yellow_Cards, Red_Cards]*
* **Cấp độ dữ liệu (Grain):** `FACT Player Match Perf` (Lượt ra sân)
* **Đối tượng phân tích:** Cầu thủ (`DIM_Player.Date_Of_Birth`), Ngày thi đấu (`DIM_Time.Full_Date`), Lượt ra sân (`FACT_Player_Match_Perf`).
* **Thuộc tính & Thước đo trong Cube:** `[DIM Player].[Date Of Birth]`, `[DIM Time].[Full Date]`, `[Measures].[Goals]`, `[Measures].[Yellow Cards]`, `[Measures].[Red Cards]`.

### Truy vấn T-SQL đối chiếu trên `DW_Football_Transfermarkt`
```sql
USE DW_Football_Transfermarkt;
GO

SELECT
    t.Full_Date,
    COUNT(f.Appearance_ID) AS Youth_Appearances,
    SUM(f.Goals)           AS Goals,
    SUM(f.Yellow_Cards)    AS Yellow_Cards,
    SUM(f.Red_Cards)       AS Red_Cards
FROM dbo.FACT_Player_Match_Perf AS f
JOIN dbo.DIM_Player AS p ON f.Player_ID = p.Player_ID
JOIN dbo.DIM_Time   AS t ON f.Time_ID   = t.Time_ID
WHERE p.Date_Of_Birth >= '2004-01-01'
GROUP BY t.Full_Date
ORDER BY Goals DESC, Yellow_Cards DESC, t.Full_Date DESC;
```

---

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Đặt `DIM Time → Full Date` trên Rows và chọn các giá trị `DIM Player → Date Of Birth` từ `2004-01-01`. Thêm `FACT Player Match Perf Count`, `Goals`, `Yellow Cards` và `Red Cards` vào Values. Mục 2.3 áp điều kiện ngày sinh bằng biểu thức MDX.

### 2.2. PivotTable trong Excel

Dùng `Full Date` trên Rows cùng các số liệu lượt ra sân, bàn và thẻ. Lọc trường `Date Of Birth` từ `2004-01-01` hoặc dùng kết quả SSMS làm nguồn PivotTable để giữ đúng nhóm tuổi.

### 2.3. Truy vấn MDX trong SSMS

Truy vấn con lọc các khóa ngày sinh theo định dạng ISO. `NONEMPTY` dựa trên số lượt ra sân để giữ các ngày nhóm cầu thủ có thi đấu và ghi 0 bàn.

```mdx
SELECT
    { [Measures].[FACT Player Match Perf Count], [Measures].[Goals], [Measures].[Yellow Cards], [Measures].[Red Cards] } ON COLUMNS,
    ORDER(
        NONEMPTY([DIM Time].[Full Date].[Full Date].MEMBERS, [Measures].[FACT Player Match Perf Count]),
        [Measures].[Goals], BDESC
    ) ON ROWS
FROM (
    SELECT FILTER(
        [DIM Player].[Date Of Birth].[Date Of Birth].MEMBERS,
        LEN([DIM Player].[Date Of Birth].CURRENTMEMBER.NAME) = 10
        AND [DIM Player].[Date Of Birth].CURRENTMEMBER.NAME >= '2004-01-01') ON COLUMNS
    FROM [DW Football Transfermarkt]
);
```

## 3. Bảng số liệu đối chiếu thực tế & Nhận xét

| Full_Date | Lượt ra sân trẻ | Goals | Yellow_Cards | Red_Cards |
| :---: | ---: | ---: | ---: | ---: |
| 2024-05-19 | 95 | 9 | 6 | 0 |
| 2024-02-04 | 64 | 9 | 3 | 0 |
| 2024-02-25 | 71 | 8 | 6 | 0 |
| 2023-10-22 | 52 | 8 | 4 | 0 |
| 2024-02-03 | 68 | 6 | 10 | 0 |
| 2024-05-12 | 83 | 6 | 7 | 0 |
| 2023-10-08 | 56 | 6 | 6 | 0 |
| 2023-12-13 | 18 | 6 | 2 | 0 |
| 2024-02-18 | 66 | 5 | 12 | 0 |
| 2023-10-01 | 40 | 5 | 6 | 1 |

> **Nhận xét đối chiếu:** Nhóm cầu thủ sinh từ 01/01/2004 gồm **676 cầu thủ**, thực hiện **6.566 lượt ra sân** trong **441 ngày thi đấu**, ghi 403 bàn, 682 thẻ vàng và 14 thẻ đỏ. Hai ngày bùng nổ nhất là `2024-05-19` và `2024-02-04` (cùng 9 bàn).

---

## 4. Đánh giá hiệu năng & Độ phức tạp thuật toán

* **Không gian sau lọc:** $488 \text{ ngày thi đấu} \rightarrow M = 441$ ngày có cầu thủ trẻ ra sân.
* Cờ ngày sinh được tính khi xử lý cube. Truy vấn cắt theo cờ rồi lọc và sắp xếp các ngày có lượt ra sân.
