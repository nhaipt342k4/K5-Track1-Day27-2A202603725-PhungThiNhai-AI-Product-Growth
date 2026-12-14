# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số tháng đầu ở [Khối 2](../docs/08-khoi-2-so-thang-dau.md) (bài D: số giả định, ghi rõ là giả định). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

Màu viết HOA: `XANH`, `VÀNG`, `ĐỎ`, hoặc `XÁM` khi chưa tính được từ Khối 2 (chỉ số XÁM phải có trong mục "Chưa đo được"). Giữ nguyên chữ trước dấu `:` và tiêu đề cột để script đọc được. Cả trang phải vừa một trang.

- Sản phẩm: Keeply (app AI ghi biên bản họp cho cá nhân)
- Loại: B2C
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Kích hoạt 7 ngày · hiện 34% làm xong biên bản ngay ngày đầu (4.080 ÷ 12.000; số 7 ngày chưa có) · XÁM

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Kích hoạt 7 ngày | 34% ngày đầu (4.080 ÷ 12.000), chưa có số 7 ngày | chưa có mốc | TỰ ĐO | O1, O3 | XÁM |
| BÁO SỚM | L2 | Tần suất họp được ghi | chưa tính được từ Khối 2 | chưa có mốc | TỰ ĐO | G1 | XÁM |
| VẬN HÀNH | O1 | Chuyển đổi miễn phí → trả tiền 30 ngày | 5,1% dùng thử → trả tiền (khoảng 610 ÷ 12.000), chưa đúng định nghĩa 30 ngày | chưa có mốc | TỰ ĐO | G2 | XÁM |
| VẬN HÀNH | O2 | Chi phí AI nhóm dùng nặng | 85.000đ/người/tháng (số Khối 1, chưa đo tháng đầu) | ≤ 85.000đ / ≤ 95.000đ / > 95.000đ | TỰ TÍNH | G3 | XANH |
| VẬN HÀNH | O3 | Giữ chân tuần 4 của người trả tiền | chưa tính được: Khối 2 tính cho mọi người dùng, không riêng người trả tiền | chưa có mốc | TỰ ĐO | G1 | XÁM |
| KẾT QUẢ | G1 | Churn tháng người trả tiền | chưa tính được: Khối 2 chỉ có số người trả tiền cuối tháng (610) | ≤ 5,6% / ≤ 6,8% / > 6,8% | TỰ TÍNH | | XÁM |
| KẾT QUẢ | G2 | Hoàn vốn CAC | 420.000 ÷ 71.000 ≈ 5,9 tháng | ≤ 6 / ≤ 7 / > 7 tháng | TỰ TÍNH | | XANH |
| KẾT QUẢ | G3 | Lãi gộp mỗi người trả tiền | 99.000 − 28.000 = 71.000đ/tháng | ≥ 70.000 / ≥ 60.000 / < 60.000đ | TỰ TÍNH | | XANH |

Ghi chú: 3 chỉ số XANH đều dùng số Khối 1 và sát mép (O2 đúng bằng mức xanh; G3 dư 1.000đ; G2 dư 0,1 tháng). 5 chỉ số XÁM vì chưa có mốc hoặc Khối 2 không đủ số.

## 5 luật (⏹ = luật ngừng)

1. NẾU L1 thấp hơn mốc chốt 28/12/2026 từ 5 điểm phần trăm TRONG 2 tuần liên tiếp VÀ mỗi tuần ≥ 100 tài khoản mới THÌ gọi hoặc nhắn 30 người cài mới chưa có biên bản sau 7 ngày và sửa bước đầu tiên KHÔNG THÌ tăng quảng cáo kéo người cài mới.
2. NẾU O3 thấp hơn mốc chốt 08/02/2027 từ 5 điểm phần trăm TRONG 2 tuần liên tiếp VÀ nhóm ≥ 100 người mỗi tuần THÌ gọi 15 người ngừng ghi họp ở tuần 4 và gắn lời nhắc trước giờ họp KHÔNG THÌ giảm giá hay tặng tháng miễn phí để giữ họ.
3. ⏹ NẾU O2 > 95.000đ TRONG 2 tuần liên tiếp VÀ nhóm nặng ≥ 50 người THÌ dừng ghi không giới hạn ở gói 99.000đ, đặt hạn mức giờ để O2 về ≤ 85.000đ và tách gói trả thêm KHÔNG THÌ hạ chất lượng mô hình cho toàn bộ người dùng.
4. ⏹ NẾU G1 > 6,8%/tháng TRONG 2 tháng liên tiếp VÀ đầu tháng ≥ 200 người trả tiền THÌ dừng chi quảng cáo mua người mới tới khi G1 ≤ 5,6% và gọi 20 người huỷ gói mỗi tuần KHÔNG THÌ đổ thêm quảng cáo bù người rời.
5. ⏹ NẾU G2 > 7 tháng TRONG 2 tháng liên tiếp VÀ ≥ 100 người trả tiền mới trong tháng THÌ cắt kênh quảng cáo có CAC cao nhất xuống 0, chuyển sang kênh CAC dưới 420.000đ KHÔNG THÌ giảm giá gói 99.000đ.

- GUARDRAIL: Khi đẩy L1 hoặc O1 lên, G3 không được dưới 70.000đ/tháng; khi giới hạn người dùng nặng (Luật 3), O3 không được thấp hơn mốc quá 5 điểm phần trăm, nếu vượt thì nới bằng cách tách gói, không bỏ giới hạn.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1. Hôm nay chưa luật nào đủ điều kiện chạy vì mốc của L1 chưa chốt (28/12/2026) và 3 luật còn lại chưa có số đo (Luật 3 chưa đo O2, Luật 4 chưa có 2 tháng churn, Luật 5 có G2 ≈ 5,9 tháng chưa vượt 7). Luật 1 là luật sẽ chạy trước vì Khối 2 đợt 3 (sau chiến dịch quảng cáo lớn) chỉ còn 20% ở tuần 4, so với 37% và 34% của đợt 1 và đợt 2: quảng cáo kéo người cài mà không giữ được; khi có mốc 28/12/2026 mà L1 thấp hơn mốc 5 điểm phần trăm 2 tuần thì Luật 1 chạy.

## Cổng 90 ngày

Mỗi cổng đúng **một** chỉ số gác cổng, một ngưỡng có số, bằng chứng phải tồn tại (một file, một báo cáo, một log), và quyết định nếu trượt: FIX, PIVOT hay KILL. Ngày 30 là cổng **học**, không đặt mục tiêu doanh thu. FIX chỉ được dùng một lần cho cùng một vấn đề.

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 (13/01/2027) | L1 Kích hoạt 7 ngày | Có số L1 hằng tuần cho ≥ 4 tuần liên tiếp, mỗi tuần ≥ 100 tài khoản mới, và đã chốt mốc ngày 28/12/2026 | Báo cáo tuần L1 trong tab `metrics` của Google Sheet, xuất từ bảng sự kiện `cai_app` và `bien_ban_dau_tien` | FIX (một lần): gắn lại sự kiện đo trong 2 tuần rồi họp lại cổng; mục tiêu là học được L1, không phải doanh thu |
| Ngày 60 (12/02/2027) | O3 Giữ chân tuần 4 của người trả tiền | Không thấp hơn mốc chốt 08/02/2027 quá 5 điểm phần trăm trong 2 tuần liên tiếp | Báo cáo O3 theo nhóm ngày trả tiền, từ bảng sự kiện nối với cổng thanh toán | PIVOT: đổi nhóm khách mục tiêu sang người họp ≥ 3 lần/tuần và dừng chạy quảng cáo đại trà |
| Ngày 90 (14/03/2027) | G1 Churn tháng người trả tiền | ≤ 6,8%/tháng (mức LTV/CAC còn 2,5) ở tháng 3 | File xuất từ cổng thanh toán: danh sách người trả tiền không gia hạn tháng 02 và tháng 03/2027 | KILL nếu tháng 02 và tháng 03 cùng > 6,8%; FIX (một lần) nếu chỉ tháng 03 trượt: sửa lý do huỷ gói phổ biến nhất |

- KILL CRITERIA: Nếu đến ngày 14/03/2027, G1 > 6,8%/tháng ở cả tháng 02 và tháng 03/2027 sau khi đã dùng FIX một lần và PIVOT một lần, thì dừng chi quảng cáo và dừng bán gói mới, vì ở mức đó LTV/CAC dưới 2,5 với CAC 420.000đ.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L1 · Kích hoạt 7 ngày | Gắn sự kiện `cai_app` và `bien_ban_dau_tien` theo tài khoản; Khối 2 chỉ có số ngày đầu | 28/12/2026 |
| L2 · Tần suất họp được ghi | Sự kiện `cuoc_hop_ghi_xong` gắn user_id, đo 2 chu kỳ 4 tuần | 08/02/2027 |
| O1 · Chuyển đổi miễn phí → trả tiền 30 ngày | Nối user_id của app với cổng thanh toán, đo 2 nhóm cài 30 ngày | 12/02/2027 |
| O3 · Giữ chân tuần 4 của người trả tiền | Bảng sự kiện dùng app theo nhóm ngày trả tiền; Khối 2 không tách người trả tiền | 08/02/2027 |
| G1 · Churn tháng người trả tiền | Số người không gia hạn mỗi tháng từ cổng thanh toán; Khối 2 chỉ có 610 người trả tiền cuối tháng | 31/01/2027 (tháng đầu), đủ 2 tháng 28/02/2027 |
