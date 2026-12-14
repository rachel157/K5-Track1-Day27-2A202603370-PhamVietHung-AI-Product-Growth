# Trạm 5 · Operating Dashboard

Cách làm: [docs/07](../docs/07-tram-5-cong-va-dashboard.md). **Chỉ tô màu sau khi đã commit `3-thresholds.md`**, bằng số giả định tháng đầu (Bài D, ghi rõ "Giả định"). Tô theo đúng ngưỡng đã commit, không sửa ngưỡng cho đèn xanh.

- Sản phẩm: Owlly · ScholarHub AI (P-080)
- Loại: B2B
- Cập nhật: 14/12/2026
- ĐÈN BẬT TRƯỚC: L1 · Time-to-First-Value (TTFV) · hiện 22 ngày (Giả định: TB 3 khoa 16, 24, 26 ngày) · ĐỎ

## Chỉ số

| Tầng | id | Chỉ số | Hiện | Xanh / Vàng / Đỏ | Nguồn | Báo trước cho | Màu |
|---|---|---|---|---|---|---|---|
| BÁO SỚM | L1 | Time-to-First-Value (TTFV) | Giả định: 22 ngày ((16+24+26) ÷ 3; 2 khoa cuối 24 và 26 ngày) | ≤ 14 ngày / 15–21 ngày / > 21 ngày | TỰ TÍNH | O1, G1 | ĐỎ |
| BÁO SỚM | L2 | Tỷ lệ lớp kích hoạt tuần đầu | Giả định: chưa có mốc (đang thu log tuần 1–2) | chưa có mốc | TỰ ĐO | O1, G1 | XÁM |
| VẬN HÀNH | O1 | Số câu hỏi học thuật hợp lệ mỗi khoa/tuần | Giả định: 430 câu/tuần (1.290 câu/tuần ÷ 3 khoa) | ≥ 577 / 350–576 / < 350 câu/tuần | TỰ TÍNH | G1 | VÀNG |
| VẬN HÀNH | O2 | Chi phí AI toàn phần mỗi câu hỏi | Giả định: 480đ/câu (2.678.400đ ÷ 5.580 câu) | ≤ 400đ / 401–600đ / > 600đ/câu | TỰ TÍNH | G2 | VÀNG |
| VẬN HÀNH | O3 | Tỷ lệ câu hỏi phải kiểm duyệt HITL lại | Giả định: chưa có mốc (đang thu log tuần 1–2) | chưa có mốc | TỰ ĐO | O2, G2 | XÁM |
| KẾT QUẢ | G1 | Doanh thu bình quân mỗi khoa/tháng (ARPU) | Giả định: 3.500.000đ (10,5 triệu ÷ 3 khoa; 0 câu vượt hạn mức) | ≥ 4,5tr / 4.245.411–4.499.999đ / < 4.245.411đ | TỰ TÍNH | — | ĐỎ |
| KẾT QUẢ | G2 | Biên lợi nhuận gộp (Gross Margin) | Giả định: 74,5% ((10.500.000 − 2.678.400) ÷ 10.500.000) | ≥ 80,0% / 70,0–79,9% / < 70,0% | TỰ TÍNH | — | VÀNG |

## 5 luật (⏹ = luật ngừng)

1. ⏹ NẾU L1 > 21 ngày TRONG 2 khoa triển khai liên tiếp VÀ có ≥ 2 khoa đã bàn giao học liệu THÌ tạm dừng ký thêm khoa pilot mới, rút 1 kỹ sư và Product Lead hỗ trợ chuẩn hóa học liệu để duyệt HITL dưới 7 ngày KHÔNG THÌ không giảm giá gói 3,5 triệu/tháng hay kéo dài dùng thử miễn phí.
2. NẾU O1 < 350 câu/tuần TRONG 2 tuần học chính thức liên tiếp VÀ trên ≥ 3 khoa đang vận hành THÌ gọi trực tiếp giảng viên bổ sung học liệu thiếu, tạo 10 câu hỏi Socratic mẫu cho 3 môn đông nhất và hướng dẫn 15 phút đầu giờ KHÔNG THÌ không gửi thông báo nhắc hàng loạt cho sinh viên hay làm thêm tính năng phụ.
3. ⏹ NẾU O2 > 600đ/câu TRONG 2 tuần liên tiếp VÀ tổng khối lượng ≥ 1.000 câu hợp lệ THÌ đóng băng mở rộng tác vụ mô hình lớn, chuyển truy vấn cơ bản sang mô hình nhỏ có bộ đệm ngữ cảnh để kéo chi phí về ≤ 400đ/câu KHÔNG THÌ không tắt lớp kiểm duyệt HITL hay bỏ trích dẫn [cite:...].
4. ⏹ NẾU G1 < 4.245.411đ/khoa/tháng TRONG 2 tháng liên tiếp VÀ trên ≥ 5 khoa trả phí THÌ dừng mở rộng đội bán hàng, cắt giảm định phí xuống dưới 80 triệu/tháng và tách lại gói vượt hạn mức KHÔNG THÌ không hạ giá gói cơ bản 3,5 triệu/tháng hay tặng thêm hạn mức miễn phí.
5. NẾU G2 < 70,0% TRONG 2 tháng liên tiếp VÀ trên ≥ 3 khoa trả phí thực thu THÌ đàm phán lại bậc giá vượt hạn mức với nhóm khoa dùng nhiều và chuyển khoa vượt 4.000 câu/tháng sang gói cam kết học kỳ KHÔNG THÌ không lấy tiền mặt dự phòng bù lỗ biến phí vận hành.

- GUARDRAIL: Khi đẩy O1 lên hoặc tối ưu O2 xuống, O3 (tỷ lệ câu hỏi phải kiểm duyệt HITL lại) không được vượt 15% (và sau 29/12/2026 không tăng quá 3 điểm phần trăm so với mốc tự đo); vượt thì hoàn tác ngay.
- LUẬT CHẠY ĐẦU TIÊN: Luật 1 ⏹, vì số giả định tháng đầu có 2 khoa triển khai liên tiếp vượt ngưỡng 21 ngày (24 và 26 ngày) trên 3 khoa đã bàn giao học liệu; còn G1 tuy ĐỎ (3,5 triệu < 4.245.411đ) nhưng mới 1 tháng và 3 khoa nên Luật 4 chưa đủ điều kiện kích hoạt.

## Cổng 90 ngày

| Cổng | Chỉ số | Ngưỡng | Bằng chứng | Nếu trượt |
|---|---|---|---|---|
| Ngày 30 | L1 · Time-to-First-Value (TTFV) | ≤ 14 ngày trên ít nhất 2 khoa pilot tiếp theo | File log timestamp ký thỏa thuận và mốc 50 câu hợp lệ xuất từ hệ thống Owlly (`pilot-ttfv-day30.csv`) | FIX: chuẩn hóa mẫu nhập học liệu và tách quy trình duyệt HITL theo chương trước khi mở rộng thêm khoa |
| Ngày 60 | O1 · Số câu hỏi học thuật hợp lệ mỗi khoa/tuần | ≥ 577 câu/tuần trung bình 2 tuần liên tiếp trên ≥ 3 khoa | Báo cáo truy vấn tuần có trích dẫn `[cite:...]` xuất từ CSDL Owlly (`weekly-usage-day60.csv`) | PIVOT: chuyển từ bán gói toàn khoa sang bán trực tiếp cho từng môn học có nhu cầu ôn thi cao |
| Ngày 90 | G1 · Doanh thu bình quân mỗi khoa/tháng (ARPU) | ≥ 4.245.411đ/khoa/tháng trên 5 khoa pilot | Sao kê ngân hàng và hóa đơn thực thu gói + vượt hạn mức từ phần mềm kế toán (`arpu-day90.pdf`) | KILL: dừng thương mại hóa mô hình gói 3,5 triệu + vượt hạn mức cho khoa đại học để bảo toàn tiền mặt trước tháng 12 |

- KILL CRITERIA: Nếu đến ngày 15/03/2027 (hết 90 ngày thử nghiệm) vẫn có dưới 3 khoa đạt O1 ≥ 577 câu/tuần hoặc G1 thực thu bình quân dưới 4.245.411đ/khoa/tháng trên 5 khoa pilot thì dừng dự án thương mại hóa mô hình B2B hiện tại.

## Chưa đo được

| Chỉ số | Cần gì để đo | Khi nào có số |
|---|---|---|
| L2 · Tỷ lệ lớp kích hoạt tuần đầu | Gắn log sự kiện đếm số lớp đạt ≥ 10 câu hỏi hợp lệ từ ≥ 5 sinh viên khác nhau/tuần và đo đủ 2 chu kỳ tuần để lập mốc TỰ ĐO | 29/12/2026 |
| O3 · Tỷ lệ câu hỏi phải kiểm duyệt HITL lại | Bật gắn thẻ phân loại nguyên nhân chuyển hàng đợi HITL (lỗi trích dẫn vs thiếu học liệu) và thu thập log 2 tuần đầu để lập mốc TỰ ĐO | 29/12/2026 |
| Logo Churn & NRR (từ bảng Trạm 1) | Vận hành đủ ít nhất 1 học kỳ (4 tháng) để đo tỷ lệ gia hạn thực tế của 5 khoa pilot | 15/04/2027 |
