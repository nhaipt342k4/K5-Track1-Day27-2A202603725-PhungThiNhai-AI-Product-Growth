# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

- Chọn 5 chỉ số quan trọng nhất, ưu tiên chỉ số báo sớm; mỗi chỉ số một luật. Ghi `id` ở tiêu đề luật.
- Ngưỡng trong NẾU lấy từ `3-thresholds.md`.
- Luật ngừng (vế THÌ bảo bạn dừng một việc đang làm): thêm `⏹` cuối tiêu đề. **Ít nhất 2 luật ⏹.**
- Vế THÌ không dùng: xem xét, cân nhắc, đánh giá lại, theo dõi thêm.
- Vế KHÔNG THÌ: phản xạ đầu tiên của bạn khi đèn này đỏ, viết thành điều cấm.
- Dòng `VÀ` tuỳ chọn: không cần thì xoá dòng đó.

Lưu ý: L1 và O3 là ngưỡng TỰ ĐO, chưa có số. Luật của hai chỉ số này dùng "mốc" sẽ chốt ngày 28/12/2026 (L1) và 08/02/2027 (O3); trước các ngày đó hai luật chưa chạy.

## Luật 1 · L1
- NẾU: L1 (Kích hoạt 7 ngày) thấp hơn mốc TỰ ĐO đã chốt ngày 28/12/2026 từ 5 điểm phần trăm trở lên
- TRONG: 2 tuần liên tiếp
- VÀ: mỗi tuần có ≥ 100 tài khoản mới cài (ít hơn thì 1 người lệch nhiều điểm phần trăm, số quá nhiễu)
- THÌ: Gọi hoặc nhắn trực tiếp 30 người cài mới chưa có biên bản nào sau 7 ngày để hỏi họ vướng ở đâu, và sửa bước đầu tiên dẫn tới cuộc họp được ghi đầu tiên trong tuần đó.
- KHÔNG THÌ: Không tăng ngân sách quảng cáo để kéo thêm người cài mới. Mỗi người cài mới tốn tiền mà chưa ghi được biên bản nào thì chỉ nhân thêm số người rời đi.

## Luật 2 · O3
- NẾU: O3 (Giữ chân tuần 4 của người trả tiền) thấp hơn mốc TỰ ĐO đã chốt ngày 08/02/2027 từ 5 điểm phần trăm trở lên
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm trả tiền cách đây 4 tuần có ≥ 100 người mỗi tuần
- THÌ: Gọi 15 người trả tiền đã ngừng ghi họp ở tuần thứ 4 để hỏi lý do, và gắn lời nhắc ghi họp trước giờ họp trong lịch cho nhóm đang giảm dùng.
- KHÔNG THÌ: Không tặng tháng miễn phí hay giảm giá để giữ họ ở lại. Họ chưa ghi họp mà vẫn trả tiền, giảm giá chỉ che đi dấu hiệu rời đi và cắt thẳng vào lãi gộp 71.000đ vốn đã mỏng.

## Luật 3 · O2 ⏹
- NẾU: O2 (Chi phí AI nhóm 10% dùng nặng) > 95.000đ/người/tháng
- TRONG: 2 tuần liên tiếp
- VÀ: nhóm dùng nặng có ≥ 50 người trả tiền (dưới đó một vài người dùng bất thường là kéo cả nhóm)
- THÌ: Dừng cho phép ghi không giới hạn ở gói 99.000đ; đặt hạn mức số giờ ghi mỗi tháng sao cho chi phí AI của nhóm nặng quay về ≤ 85.000đ, và tách một gói trả thêm cho người vượt hạn mức.
- KHÔNG THÌ: Không hạ chất lượng mô hình hay biên bản cho toàn bộ người dùng để tiết kiệm. Chỉ khoảng 10% người dùng gây ra vấn đề, cắt chất lượng của cả nhóm 90% còn lại sẽ làm tụt kích hoạt và giữ chân.

## Luật 4 · G1 ⏹
- NẾU: G1 (Churn tháng) > 6,8%/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: đầu mỗi tháng có ≥ 200 người trả tiền (ít hơn thì 1 người rời là đã 0,5%)
- THÌ: Dừng chi quảng cáo mua người mới cho tới khi churn quay về ≤ 5,6%; dùng số giờ và ngân sách đó để gọi 20 người vừa huỷ gói mỗi tuần và sửa lý do huỷ phổ biến nhất.
- KHÔNG THÌ: Không đổ thêm quảng cáo để bù số người rời. Mỗi người mới tốn 420.000đ, mà ở mức churn này họ ở lại ngắn hơn 14,8 tháng nên LTV/CAC rớt dưới 2,5.

## Luật 5 · G2 ⏹
- NẾU: G2 (Hoàn vốn CAC) > 7 tháng
- TRONG: 2 tháng liên tiếp
- VÀ: tháng đó có ≥ 100 người trả tiền mới (để CAC và lãi gộp tính trên mẫu đủ lớn)
- THÌ: Cắt kênh quảng cáo có CAC cao nhất xuống 0 và chuyển ngân sách đó sang kênh có CAC thấp hơn 420.000đ.
- KHÔNG THÌ: Không giảm giá gói 99.000đ để kéo chuyển đổi. Lãi gộp mỗi người chỉ còn dư 1.000đ so với mức hoàn vốn 6 tháng (70.000đ), nên giảm giá sẽ đẩy hoàn vốn dài hơn nữa.

## Guardrail

- Khi đẩy L1 (kích hoạt) hoặc O1 (chuyển đổi) lên, G3 (lãi gộp mỗi người trả tiền) không được xuống dưới 70.000đ/tháng; xuống dưới thì thay đổi đó không tính là thắng.
- Khi giới hạn người dùng nặng (Luật 3), O3 (giữ chân tuần 4) không được thấp hơn mốc đã chốt quá 5 điểm phần trăm; vượt thì nới lại hạn mức bằng cách tách gói, không bằng cách bỏ giới hạn.
