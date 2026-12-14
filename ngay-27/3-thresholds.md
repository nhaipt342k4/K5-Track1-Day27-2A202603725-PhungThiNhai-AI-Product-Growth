# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

Mỗi chỉ số trong `2-metrics.csv` một dòng, cùng `id`. Cột "Nguồn" mở đầu bằng một trong ba nhãn:

- `NGÀNH: <tên benchmark trong deck Day 27> · kiểm tra <dd/mm/yyyy>`. Không có số ngành cho chỉ số đó thì đừng bịa: chuyển sang TỰ ĐO.
- `TỰ TÍNH: xem phép tính <id>`: phép tính ghi ở mục dưới. **Ít nhất 2 ngưỡng TỰ TÍNH.**
- `TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ <dd/mm/yyyy>, dự kiến có mốc ngày <dd/mm/yyyy>`. Khi đó ô Xanh / Vàng / Đỏ ghi `chưa có mốc`. Đây là câu trả lời hợp lệ.

Số của đề (Khối 1, bài A): giá 99.000đ · chi phí AI trung bình 28.000đ · nhóm 10% dùng nặng 85.000đ · CAC 420.000đ · mục tiêu LTV/CAC ≥ 3 và hoàn vốn CAC ≤ 6 tháng.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Kích hoạt 7 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 28/12/2026 | Đề không cho số kích hoạt và deck chưa có benchmark mà tôi kiểm được, nên không đoán; đo 2 tuần rồi lấy mốc. |
| L2 | Tần suất họp được ghi | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 08/02/2027 | Nhịp dùng tự nhiên của người đi họp chưa biết; cần 2 chu kỳ 4 tuần mới thấy được mức "đủ dùng" để giữ chân. |
| O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 12/02/2027 | Khối 1 không có tỷ lệ chuyển đổi; cần 2 nhóm cài 30 ngày mới có mốc thật. |
| O2 | Chi phí AI nhóm dùng nặng | ≤ 85.000đ/người/tháng | > 85.000 đến 95.000đ | > 95.000đ | TỰ TÍNH: xem phép tính O2 | 95.000đ là mức nhóm nặng làm chi phí AI trung bình chạm 29.000đ, tức hoàn vốn CAC vừa đúng 6 tháng; vượt là phá mục tiêu. |
| O3 | Giữ chân tuần 4 của người trả tiền | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 14/12/2026, dự kiến có mốc ngày 08/02/2027 | Churn mục tiêu (G1) suy được, nhưng giữ chân tuần 4 theo hành vi ghi họp thì chưa có số nào để suy; đo trước. |
| G1 | Churn tháng người trả tiền | ≤ 5,6%/tháng | > 5,6% đến 6,8% | > 6,8%/tháng | TỰ TÍNH: xem phép tính G1 | 5,6% là mức churn tối đa để LTV/CAC còn ≥ 3; 6,8% là mức LTV/CAC rớt còn 2,5. |
| G2 | Hoàn vốn CAC | ≤ 6 tháng | > 6 đến 7 tháng | > 7 tháng | TỰ TÍNH: xem phép tính G2 | 6 tháng là mục tiêu của công ty; vượt thêm hơn 1 tháng (chậm hơn 1/6 mục tiêu) là đỏ vì tiền còn ở trong CAC lâu hơn cam kết. |
| G3 | Lãi gộp mỗi người trả tiền | ≥ 70.000đ/tháng | 60.000đ đến dưới 70.000đ | < 60.000đ/tháng | TỰ TÍNH: xem phép tính G3 | 70.000đ là lãi gộp tối thiểu để hoàn vốn CAC 420.000đ trong 6 tháng; dưới 60.000đ thì hoàn vốn quá 7 tháng. |

## Phép tính TỰ TÍNH

Suy ngược từ Khối 1 của bài A. Tự bấm máy tính lại mọi phép tính.

### G1

Lãi gộp mỗi người trả tiền mỗi tháng = 99.000 − 28.000 = 71.000đ.
LTV/CAC ≥ 3 nên LTV tối thiểu = 3 × 420.000 = 1.260.000đ.
Tuổi thọ tối thiểu = 1.260.000 ÷ 71.000 ≈ 17,7 tháng.
Churn tối đa = 1 ÷ 17,7 ≈ 5,6%/tháng. Đây là ngưỡng xanh.
Ngưỡng đỏ: LTV/CAC = 2,5 thì LTV = 2,5 × 420.000 = 1.050.000đ; tuổi thọ = 1.050.000 ÷ 71.000 ≈ 14,8 tháng; churn = 1 ÷ 14,8 ≈ 6,8%/tháng.
(LTV tính trên lãi gộp, đã trừ chi phí AI, không phải trên doanh thu.)

### G2

Hoàn vốn CAC (tháng) = CAC ÷ lãi gộp mỗi tháng = 420.000 ÷ 71.000 ≈ 5,9 tháng, đạt mục tiêu ≤ 6 nhưng chỉ dư khoảng 0,1 tháng.
Ngưỡng đỏ: 7 tháng. Kiểm: 420.000 ÷ 7 = 60.000đ lãi gộp mỗi tháng, tức chi phí AI trung bình phải tăng lên 39.000đ (từ 28.000đ).

### G3

Hoàn vốn ≤ 6 tháng nên lãi gộp mỗi tháng ≥ 420.000 ÷ 6 = 70.000đ. Ngưỡng xanh: ≥ 70.000đ.
Lãi gộp 70.000đ nghĩa là chi phí AI trung bình ≤ 99.000 − 70.000 = 29.000đ; hiện 28.000đ nên chỉ dư 1.000đ.
Ngưỡng đỏ: lãi gộp 60.000đ (hoàn vốn 420.000 ÷ 60.000 = 7 tháng), chi phí AI trung bình = 99.000 − 60.000 = 39.000đ.

### O2

Chi phí AI trung bình = 90% × (chi phí nhóm còn lại) + 10% × (chi phí nhóm nặng).
Hiện: 28.000 = 0,9 × x + 0,1 × 85.000 = 0,9x + 8.500, nên x = 19.500 ÷ 0,9 ≈ 21.667đ.
Giữ x ≈ 21.667đ, chi phí trung bình tối đa 29.000đ (xem G3) thì 29.000 = 0,9 × 21.667 + 0,1 × h = 19.500 + 0,1h, nên h = 9.500 ÷ 0,1 = 95.000đ.
Xanh ≤ 85.000đ (mức hiện tại của Khối 1, không để xấu hơn); đỏ > 95.000đ (phá hoàn vốn 6 tháng). Với người dùng nặng ở 85.000đ, lãi gộp chỉ còn 99.000 − 85.000 = 14.000đ.
