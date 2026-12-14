# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Từng cá nhân tự bấm thanh toán gói tháng 99.000đ cho Keeply. Không có doanh nghiệp hay đối tác ký séc thay họ.
- Ai dùng: Chính người đã cài và trả tiền (hoặc người dùng gói miễn phí 3 cuộc họp/tháng) mở app trước và sau mỗi cuộc họp của họ. Người trả tiền và người dùng là một.
- Chạm người dùng cuối: Không có trung gian. Keeply bán thẳng qua app và quảng cáo (CAC 420.000đ/người trả tiền), nên có trọn vẹn sự kiện dùng app, dữ liệu thanh toán và thương hiệu trước mặt người dùng.

## Câu chốt loại

- Loại: B2C
- Câu chốt: Chúng tôi là B2C vì tiền đến từ từng cá nhân tự trả 99.000đ/tháng, người dùng thật cũng chính là người trả tiền, và chúng tôi chạm được họ trực tiếp qua app (sự kiện dùng, thanh toán, thông báo) mà không qua bên trung gian nào.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

> Ghi chú: danh sách dưới đây dựng theo bộ chỉ số B2C thông dụng; **cần đối chiếu với slide trong deck Day 27** và thêm/bớt cho khớp.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Activation (% người cài app xong cuộc họp đầu tiên có biên bản) | Chưa đo được, làm được trong 2 tuần | Cần gắn sự kiện `cai_app` và `bien_ban_dau_tien` trong app, rồi xuất báo cáo theo tuần |
| Tần suất dùng / natural frequency (số cuộc họp ghi mỗi người mỗi tháng) | Chưa đo được, làm được trong 2 tuần | Cần sự kiện `cuoc_hop_ghi_xong` gắn user_id; Khối 2 sẽ có số tháng đầu |
| Retention tuần 4 / tháng 1 | Chưa đo được, làm được trong 2 tuần | Cần bảng sự kiện dùng app theo nhóm ngày cài; chờ đủ một chu kỳ 4 tuần |
| Chuyển đổi miễn phí → trả tiền | Chưa đo được, làm được trong 2 tuần | Cần nối user_id của app với cổng thanh toán; hiện chỉ biết gói miễn phí giới hạn 3 cuộc họp/tháng |
| Churn tháng của người trả tiền | Đo được hôm nay | Cổng thanh toán: danh sách gói không gia hạn; Khối 2 có số tháng đầu |
| Chi phí AI mỗi người trả tiền (trung bình và nhóm 10% dùng nặng) | Đo được hôm nay | Khối 1: trung bình 28.000đ/tháng, nhóm nặng 85.000đ/tháng; hoá đơn nhà cung cấp mô hình |
| Lãi gộp / người trả tiền | Đo được hôm nay | Khối 1: 99.000đ − chi phí AI; Khối 2 cho số thực tháng đầu |
| CAC và hoàn vốn CAC | Đo được hôm nay | Khối 1: CAC 420.000đ/người trả tiền; báo cáo chi tiêu quảng cáo |
| LTV/CAC | Chưa đo được, làm được trong 2 tuần | Cần churn thực đủ vài tháng để tính tuổi thọ; tạm tính từ giả định churn ở Trạm 3 |
| Chi phí AI của người miễn phí | Đo được hôm nay | Khối 1: 2.500đ/người/tháng |
| Viral / giới thiệu (% khách mới đến từ người dùng cũ) | Chưa biết cách đo | App chưa có cơ chế giới thiệu hay mã mời, nên chưa biết chia nguồn khách mới thế nào cho đáng tin |
