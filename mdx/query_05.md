# MDX Query 05 — Bàn thắng theo chân thuận và năm vị trí tấn công

## 1. Nội dung truy vấn

Đặt năm vị trí tấn công trên hàng và ba nhóm chân thuận trên cột. Chân thuận là thuộc tính hồ sơ của cầu thủ. Số liệu đo bàn thắng của mỗi nhóm cầu thủ theo hồ sơ này.

*[Thuộc tính: Player_ID, Foot, Sub_Position, Goals]*

**Cấp độ dữ liệu** là một lượt ra sân, tổng hợp theo vị trí chi tiết và chân thuận.

### Truy vấn T-SQL đối chiếu trên DW_Football_Transfermarkt

```sql
USE DW_Football_Transfermarkt;
GO

SELECT p.Sub_Position,
       SUM(CASE WHEN p.Foot = N'left'  THEN f.Goals ELSE 0 END) AS Left_Goals,
       SUM(CASE WHEN p.Foot = N'right' THEN f.Goals ELSE 0 END) AS Right_Goals,
       SUM(CASE WHEN p.Foot = N'both'  THEN f.Goals ELSE 0 END) AS Both_Goals
FROM dbo.FACT_Player_Match_Perf AS f
JOIN dbo.DIM_Player AS p ON f.Player_ID = p.Player_ID
WHERE p.Foot IN (N'left', N'right', N'both')
  AND p.Sub_Position IN
      (N'Centre-Forward', N'Second Striker', N'Left Winger', N'Right Winger', N'Attacking Midfield')
GROUP BY p.Sub_Position
ORDER BY SUM(f.Goals) DESC, p.Sub_Position;
```

## 2. Thực thi trên SSAS

### 2.1. Cube Browser trong SSDT

Đưa `Sub Position` vào Rows và chọn đúng năm vị trí trong T-SQL. Đưa `Foot` vào Columns, chọn `left`, `right` và `both`, rồi thêm `Goals` vào Values.

### 2.2. PivotTable trong Excel

Đặt năm vị trí tấn công ở Rows, ba nhóm chân thuận ở Columns và `Goals` ở Values. Hiện ô trống bằng 0 để thống nhất cách trình bày.

### 2.3. Truy vấn MDX trong SSMS

Dùng cùng lát cắt và các nhóm hàng, cột như khối T-SQL đối chiếu.

```mdx
WITH
    SET [KnownFeet] AS {
        [DIM Player].[Foot].&[left],
        [DIM Player].[Foot].&[right],
        [DIM Player].[Foot].&[both]
    }
    SET [AttackingPositions] AS {
        [DIM Player].[Sub Position].&[Centre-Forward],
        [DIM Player].[Sub Position].&[Second Striker],
        [DIM Player].[Sub Position].&[Left Winger],
        [DIM Player].[Sub Position].&[Right Winger],
        [DIM Player].[Sub Position].&[Attacking Midfield]
    }
    MEMBER [Measures].[Goals by Preferred Foot] AS COALESCEEMPTY([Measures].[Goals], 0)
SELECT
    [KnownFeet] ON COLUMNS,
    ORDER([AttackingPositions], SUM([KnownFeet], [Measures].[Goals]), BDESC) ON ROWS
FROM [DW Football Transfermarkt]
WHERE ( [Measures].[Goals by Preferred Foot] );
```

## 3. Kết quả đối chiếu

| Vị trí | Chân trái | Chân phải | Hai chân |
| --- | ---: | ---: | ---: |
| Centre-Forward | 1.114 | 5.457 | 273 |
| Left Winger | 186 | 2.015 | 79 |
| Right Winger | 1.207 | 783 | 76 |
| Attacking Midfield | 667 | 1.308 | 59 |
| Second Striker | 93 | 242 | 0 |

Kết quả là ma trận 5 vị trí × 3 nhóm chân thuận. Sắp xếp giảm dần theo tổng bàn của ba nhóm chân thuận.

## 4. Kỹ thuật MDX

Hai tập thành viên tường minh giới hạn kết quả trước khi tính. `SUM` cung cấp tổng dùng để `ORDER` các hàng. `COALESCEEMPTY` hiển thị 0 cho ô rỗng.

Xem phân loại OLAP và độ khó của câu này trong [bảng đối chiếu 15 câu](danh_gia_15_truy_van.md).
