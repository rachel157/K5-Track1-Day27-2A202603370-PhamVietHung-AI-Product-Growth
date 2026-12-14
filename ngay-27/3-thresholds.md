# Trạm 3 · Ngưỡng

Cách làm: [docs/05](../docs/05-tram-3-nguong.md). **Commit và push file này TRƯỚC khi mở Khối 2** ([docs/08](../docs/08-khoi-2-so-thang-dau.md)). Coach mở lịch sử commit để kiểm.

**Nguồn Khối 1 (Bài D — từ file Day 24 [`CS9_Workshop.xlsx`](https://github.com/rachel157/K5-Track1-Day24-2A202603370-PhamVietHung-AI-Product-Economics/blob/main/ngay-24/CS9_Workshop.xlsx)):**
- Gói cơ bản: 3.500.000đ/khoa/tháng (gồm 2.000 câu hỏi), vượt hạn mức 1.500đ/câu.
- ARPU cơ sở: 4.250.000đ/khoa/tháng · Mức hoà vốn NPV = 0: 4.245.411đ/khoa/tháng · Kịch bản xấu: 3.400.000đ/khoa/tháng.
- Chi phí AI toàn phần: 400đ/câu (API LLM 25đ + kiểm duyệt HITL 200đ + hạ tầng/đánh giá 175đ) · Chi phí AI cơ sở/khách/tháng: 850.220đ.
- Biên lợi nhuận gộp cơ sở: 80,0% · Hoà vốn NPV = 0: 79,9% · Kịch bản xấu: 70,0%.
- CAC cơ sở: 12.000.000đ/khoa · Hoàn vốn CAC cơ sở: 3,5 tháng · Thử nghiệm nhỏ (Day 24 Slide 1): 3 tháng (90 ngày), tối đa 5 khoa · Kịch bản xấu hết tiền ở tháng 12.

| id | Chỉ số | Xanh | Vàng | Đỏ | Nguồn | Lý do (một câu) |
|---|---|---|---|---|---|---|
| L1 | Time-to-First-Value (TTFV) | ≤ 14 ngày | 15–21 ngày | > 21 ngày | TỰ TÍNH: xem phép tính L1 | Mất hơn 21 ngày (23,3% kỳ thử nghiệm 90 ngày) sẽ không kịp tạo đủ 10 tuần sử dụng thật để chứng minh nhu cầu vượt hạn mức trước khi hết pilot. |
| L2 | Tỷ lệ lớp kích hoạt tuần đầu | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Chưa có dữ liệu lịch sử triển khai lớp thật và không có benchmark ngành tương đương cho trợ giảng Socratic nên cần đo 2 tuần đầu để lập mốc. |
| O1 | Số câu hỏi học thuật hợp lệ mỗi khoa/tuần | ≥ 577 câu/tuần | 350–576 câu/tuần | < 350 câu/tuần | TỰ TÍNH: xem phép tính O1 | Cần đạt 577 câu/tuần để tạo đủ 500 câu vượt hạn mức/tháng đạt ARPU cơ sở 4,25 triệu, còn dưới 350 câu/tuần sẽ không dùng hết 76% gói cơ bản và mất doanh thu vượt hạn mức. |
| O2 | Chi phí AI toàn phần mỗi câu hỏi | ≤ 400đ/câu | 401–600đ/câu | > 600đ/câu | TỰ TÍNH: xem phép tính O2 | Vượt 400đ/câu làm thủng biên gộp cơ sở 80,0% (gần mức hoà vốn 79,9%), còn vượt 600đ/câu đẩy biên gộp xuống dưới mức kịch bản xấu 70,0%. |
| O3 | Tỷ lệ câu hỏi phải kiểm duyệt HITL lại | chưa có mốc | chưa có mốc | chưa có mốc | TỰ ĐO: chưa có mốc, đo 2 chu kỳ từ 15/12/2026, dự kiến có mốc ngày 29/12/2026 | Chưa có log vận hành thực tế trên học liệu của 5 khoa pilot nên đo 2 tuần đầu để chốt mốc trước khi đặt ngưỡng cảnh báo cố định. |
| G1 | Doanh thu bình quân mỗi khoa/tháng (ARPU) | ≥ 4.500.000đ | 4.245.411–4.499.999đ | < 4.245.411đ | TỰ TÍNH: xem phép tính G1 | Dưới 4.245.411đ/khoa/tháng thì NPV 24 tháng chuyển âm ngay lập tức theo bảng độ nhạy Day 24, còn ≥ 4,5 triệu tạo đệm an toàn ~6% trên mức hoà vốn. |
| G2 | Biên lợi nhuận gộp (Gross Margin) | ≥ 80,0% | 70,0–79,9% | < 70,0% | TỰ TÍNH: xem phép tính G2 | Biên gộp dưới 79,9% làm NPV 24 tháng âm, còn thủng 70,0% là rơi vào vùng kịch bản xấu hết tiền ở tháng 12 trong mô hình Day 24. |

## Phép tính TỰ TÍNH

### L1

- Thời gian thử nghiệm nhỏ theo quyết định Day 24 (Slide 1) = 3 tháng = 90 ngày.
- Tỷ trọng thời gian triển khai ở mức Xanh (14 ngày) = 14 ÷ 90 ≈ 15,6% kỳ thử nghiệm; còn lại = 90 − 14 = 76 ngày (~10,9 tuần sử dụng thật).
- Tỷ trọng thời gian triển khai ở mức Đỏ (> 21 ngày) = 21 ÷ 90 ≈ 23,3% kỳ thử nghiệm; thời gian sử dụng thật còn lại = 90 − 21 = 69 ngày (< 10 tuần), không đủ 2 chu kỳ tháng hoàn chỉnh để đo doanh thu vượt hạn mức.

### O1

- Định mức gói cơ bản (Day 24, Slide 1) = 2.000 câu/tháng → mức sử dụng gói cơ bản theo tuần = 2.000 ÷ 4,33 ≈ 462 câu/tuần.
- Để đạt ARPU cơ sở 4.250.000đ/tháng (Day 24, Sheet 4), doanh thu vượt hạn mức cần có = 4.250.000 − 3.500.000 = 750.000đ/tháng.
- Số câu hỏi vượt hạn mức cần có (giá 1.500đ/câu) = 750.000 ÷ 1.500 = 500 câu/tháng → tổng số câu/tháng = 2.000 + 500 = 2.500 câu/tháng.
- Ngưỡng Xanh theo tuần = 2.500 ÷ 4,33 ≈ 577 câu/tuần.
- Ngưỡng Đỏ (< 350 câu/tuần): tổng câu/tháng = 350 × 4,33 ≈ 1.516 câu/tháng, tức mới dùng 1.516 ÷ 2.000 ≈ 75,8% định mức gói cơ bản và doanh thu vượt hạn mức = 0đ (ARPU tụt về 3.500.000đ < mức hoà vốn 4.245.411đ).

### O2

- Sản lượng câu hỏi cơ sở bình quân/khoa/tháng (Day 24, Sheet 2 & 4) = 850.220 ÷ 400 ≈ 2.125,55 câu/tháng.
- Để giữ biên gộp cơ sở ≥ 80,0% (hoà vốn NPV = 0 là 79,9%), chi phí AI tối đa/khoa/tháng = 4.250.000 × (1 − 0,80) = 850.000đ → ngưỡng Xanh = 850.000 ÷ 2.125 ≈ 400đ/câu.
- Để giữ biên gộp không thủng kịch bản xấu 70,0%, chi phí AI tối đa/khoa/tháng = 4.250.000 × (1 − 0,70) = 1.275.000đ → ngưỡng Đỏ = 1.275.000 ÷ 2.125 = 600đ/câu.

### G1

- Từ bảng độ nhạy Day 24 (Sheet 5, dòng 72): ARPU cơ sở = 4.250.000đ/tháng cho NPV 24 tháng = +7,4 triệu; mức hoà vốn NPV = 0 là 4.245.411đ/tháng (biên an toàn chỉ = (4.250.000 − 4.245.411) ÷ 4.250.000 ≈ 0,1%).
- Ngưỡng Đỏ: < 4.245.411đ/khoa/tháng (NPV âm).
- Ngưỡng Xanh: ≥ 4.500.000đ/khoa/tháng, tạo đệm an toàn trên mức hoà vốn = (4.500.000 − 4.245.411) ÷ 4.245.411 ≈ 6,0% (tương đương bình quân (4.500.000 − 3.500.000) ÷ 1.500 ≈ 667 câu vượt hạn mức/tháng).

### G2

- Kịch bản cơ sở Day 24 (Sheet 4, C7): Biên lợi nhuận gộp = (4.250.000 − 850.220) ÷ 4.250.000 = 3.399.780 ÷ 4.250.000 ≈ 80,0% (mức hoà vốn NPV = 0 ở Sheet 5 dòng 73 là 79,9%) → ngưỡng Xanh ≥ 80,0%.
- Kịch bản xấu Day 24 (Sheet 4, D7): Biên lợi nhuận gộp = (3.400.000 − 1.020.264) ÷ 3.400.000 = 2.379.736 ÷ 3.400.000 ≈ 70,0% (hết tiền ở tháng 12) → ngưỡng Đỏ < 70,0%.
