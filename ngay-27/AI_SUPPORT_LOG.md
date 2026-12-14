# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại. Không dùng AI thì thay bảng bằng dòng `Không dùng AI trong bài này.` Xem [hướng dẫn](../docs/07-tram-5-cong-va-dashboard.md#ai-log).

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Chọn bài A · Keeply (B2C) và chốt loại ở Trạm 1 | Tôi chọn bài; AI viết bản nháp câu chốt loại | Đối chiếu với Khối 1: người trả tiền 99.000đ cũng là người dùng, không có trung gian |
| Danh sách 11 chỉ số B2C ở Trạm 1 | AI dựng theo bộ chỉ số B2C thông dụng, vì không có deck Day 27 trong repo | Chưa đối chiếu với slide trong deck; tôi cần tự đối chiếu và sửa |
| Chọn 8 chỉ số, phân tầng, định nghĩa, `predicts` ở Trạm 2 | AI nháp, tôi quyết | Kiểm 2 báo sớm, 3 vận hành, 3 kết quả, 1 chỉ số chi phí AI bằng `kiem_nop_bai.py`; thời gian trễ trong `predicts` là ước lượng, chưa kiểm bằng số thật |
| Suy ngưỡng G1, G2, G3, O2 từ Khối 1 ở Trạm 3 | AI tính, tôi kiểm | Tính lại bằng Python và máy tính: lãi gộp 71.000đ; churn tối đa 5,6%; hoàn vốn 5,9 tháng; ngưỡng đỏ O2 95.000đ. Mức vàng/đỏ (LTV/CAC 2,5; hoàn vốn 7 tháng) là lựa chọn của AI, không có trong đề |
| Đặt 4 chỉ số là TỰ ĐO | AI đề xuất | Không có số trong đề và không có benchmark trong deck để kiểm, nên không bịa số NGÀNH |
| Viết 5 luật và guardrail ở Trạm 4 | AI nháp, tôi quyết | Chạy script: 5 luật đủ vế, 3 luật ⏹, có guardrail. Các mẫu tối thiểu (50, 100, 200 người) và mức lệch 5 điểm phần trăm là AI chọn, chưa red-team |
| Tô màu dashboard bằng Khối 2 ở Trạm 5 | AI tô, tôi kiểm | Mở Khối 2 sau commit ngưỡng (kiểm bằng `git log`); không sửa ngưỡng; chỉ số không tính được để XÁM |
| Chat Phản biện bằng một công cụ AI riêng | Chưa làm | Chưa dán bài vào chat phản biện nào; các prompt ở docs/04–07 chưa chạy |
