# Trạm 1 · Chốt mô hình và lấy bộ chỉ số

Cách làm: [docs/03](../docs/03-tram-1-mo-hinh.md). Trả lời theo **thực tế hôm nay**, không theo kế hoạch năm sau. Giữ nguyên chữ trước dấu `:` để script đọc được.

## Ba câu hỏi

- Ai trả tiền: Khoa hoặc Trường đại học ký hợp đồng trực tiếp và thanh toán gói 3.500.000đ/khoa/tháng (gồm 2.000 câu hỏi, vượt hạn mức 1.500đ/câu); không có bên trung gian chia doanh thu (tỷ lệ chia đối tác = 0% theo file Day 24).
- Ai dùng: Giảng viên và điều phối viên học liệu (tải học liệu, kiểm duyệt HITL) cùng sinh viên thuộc khoa (đặt câu hỏi học thuật để nhận câu trả lời có trích dẫn hoặc gợi mở Socratic) hằng tuần; người dùng hằng ngày không phải là người ký duyệt ngân sách (Ban Chủ nhiệm Khoa / Phòng Đào tạo).
- Chạm người dùng cuối: Không có bên trung gian phân phối; khoa/trường là khách hàng doanh nghiệp/tổ chức mua trực tiếp phần mềm rồi cấp quyền cho giảng viên và sinh viên nội bộ sử dụng trên nền tảng Owlly.

## Câu chốt loại

- Loại: B2B
- Câu chốt: Chúng tôi là B2B vì tiền đến trực tiếp từ hợp đồng gói tháng với Khoa/Trường đại học (không chia doanh thu qua đối tác trung gian), người dùng thật là giảng viên và sinh viên trong khoa (khác người ký séc), và chúng tôi không phân phối qua bên trung gian độc lập mà triển khai trực tiếp cho tổ chức mua.

## Bộ chỉ số của mô hình: đo được hay chưa

Chép **mọi** chỉ số trong slide "Bộ chỉ số B2C / B2B / B2B2C" của deck Day 27 (trên LMS), đúng bộ của loại bạn vừa chốt. Thêm dòng nếu cần. Cột "Trạng thái" chỉ dùng một trong ba cụm:

- `Đo được hôm nay`: cột 3 ghi số nằm ở đâu (bảng nào, báo cáo nào, Khối 1 hay Khối 2);
- `Chưa đo được, làm được trong 2 tuần`: cột 3 ghi cần gì;
- `Chưa biết cách đo`: cột 3 ghi vì sao. Ô này ghi thật, không giấu.

| Chỉ số | Trạng thái | Số nằm ở đâu / cần gì để đo |
|---|---|---|
| Time-to-First-Value (TTFV) | Chưa đo được, làm được trong 2 tuần | Cần gắn timestamp mốc ký hợp đồng/pilot và mốc khoa tải xong học liệu được duyệt HITL + sinh viên nhận câu trả lời trích dẫn đầu tiên |
| Tỷ lệ kích hoạt khoa / người dùng (Activation Rate) | Chưa đo được, làm được trong 2 tuần | Cần gắn log sự kiện đếm số khoa và số lớp đạt mốc câu hỏi học thuật hợp lệ đầu tiên trong 14 ngày kể từ khi bàn giao tài khoản |
| Tần suất dùng hằng tuần (Weekly Active Usage / Câu hỏi/khoa/tuần) | Đo được hôm nay | Đọc từ log truy vấn hệ thống Owlly (đếm số câu hỏi học thuật có trích dẫn `[cite:...]` hoặc Socratic mỗi khoa/tuần) và đối chiếu định mức 2.000 câu/tháng (Day 24) |
| Tỷ lệ câu hỏi phải kiểm duyệt lại / lỗi trích dẫn (HITL Escalation Rate) | Đo được hôm nay | Đọc từ hàng đợi kiểm duyệt HITL và nhật ký đánh giá chất lượng câu trả lời P-080 (Day 24, chi phí HITL 200đ/câu) |
| Chi phí AI toàn phần mỗi câu hỏi (AI Cost per Query) | Đo được hôm nay | Tính từ hóa đơn API LLM (25đ/câu), nhật ký công kiểm duyệt HITL (200đ/câu) và hạ tầng/đánh giá (175đ/câu) — tổng 400đ/câu trong file Day 24 (Sheet 1, B24) |
| Doanh thu bình quân mỗi khoa (ARPU) | Đo được hôm nay | Theo dõi từ hóa đơn thu tiền gói 3,5 triệu/tháng + log câu hỏi vượt hạn mức 1.500đ/câu (Day 24 cơ sở: 4.250.000đ/khoa/tháng) |
| Biên lợi nhuận gộp (Gross Margin) | Đo được hôm nay | Tính từ báo cáo doanh thu thực thu trừ tổng chi phí phục vụ AI toàn phần theo từng khoa (Day 24 cơ sở: 80,0%) |
| Chu kỳ bán hàng (Sales Cycle) & Tỷ lệ chốt pilot | Chưa đo được, làm được trong 2 tuần | Cần lập bảng theo dõi pipeline CRM ghi ngày tiếp xúc đầu tiên, ngày mở pilot và ngày ký hợp đồng trả phí cho tối đa 5 khoa thử nghiệm |
| Tỷ lệ rời bỏ khoa (Logo Churn) & Gia hạn ròng (NRR) | Chưa biết cách đo | Sản phẩm mới ở giai đoạn thử nghiệm nhỏ 3 tháng với tối đa 5 khoa (theo quyết định Day 24), chưa có đủ lịch sử chu kỳ gia hạn theo học kỳ/năm để đo churn thực tế |
| CAC & Thời gian hoàn vốn CAC (CAC Payback) | Chưa đo được, làm được trong 2 tuần | Cần tách riêng giờ công bán hàng, demo, triển khai cho từng khoa trong 5 khoa pilot để đo CAC thật thay vì dùng ước lượng 12 triệu/khoa của Day 24 |
