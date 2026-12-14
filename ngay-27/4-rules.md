# Trạm 4 · Luật xử lý

Cách làm: [docs/06](../docs/06-tram-4-luat.md). Khuôn: **NẾU** chỉ số vượt mức · **TRONG / TRÊN** bao lâu hoặc bao nhiêu khách · **VÀ** mẫu đủ lớn (khi số dễ nhiễu) · **THÌ** hành động bắt đầu bằng động từ · **KHÔNG THÌ** điều bị cấm.

## Luật 1 · L1 ⏹
- NẾU: L1 (Time-to-First-Value) > 21 ngày
- TRONG: 2 khoa triển khai liên tiếp
- VÀ: có ít nhất 2 khoa đã ký thỏa thuận pilot và đã bàn giao học liệu đầu vào
- THÌ: Tạm dừng ký thêm khoa pilot mới, rút 1 kỹ sư tích hợp và Product Lead xuống hỗ trợ trực tiếp khoa bị tắc để chuẩn hóa học liệu và rút thời gian duyệt HITL xuống dưới 7 ngày
- KHÔNG THÌ: Không giảm giá gói cơ bản 3,5 triệu/tháng hay kéo dài thời gian dùng thử miễn phí để bù cho việc triển khai chậm

## Luật 2 · O1
- NẾU: O1 (Số câu hỏi học thuật hợp lệ mỗi khoa/tuần) < 350 câu/tuần
- TRONG: 2 tuần học chính thức liên tiếp
- VÀ: trên ít nhất 3 khoa đang vận hành (không rơi vào tuần nghỉ lễ hoặc tuần thi kết thúc học phần)
- THÌ: Gọi trực tiếp giảng viên phụ trách từng lớp để bổ sung học liệu còn thiếu, tạo 10 câu hỏi gợi mở Socratic mẫu cho 3 môn đông sinh viên nhất và tổ chức 1 buổi hướng dẫn 15 phút đầu giờ
- KHÔNG THÌ: Không gửi thông báo nhắc nhở hàng loạt cho sinh viên hay xây thêm tính năng phụ ngoài nhu cầu học liệu cốt lõi

## Luật 3 · O2 ⏹
- NẾU: O2 (Chi phí AI toàn phần mỗi câu hỏi) > 600đ/câu
- TRONG: 2 tuần liên tiếp
- VÀ: tổng khối lượng đạt ít nhất 1.000 câu hỏi hợp lệ trên toàn hệ thống
- THÌ: Đóng băng việc mở rộng các tác vụ dùng mô hình lớn, chuyển truy vấn tra cứu cơ bản sang mô hình nhỏ có bộ đệm ngữ cảnh và giới hạn độ dài đoạn trích truy xuất để kéo chi phí về ≤ 400đ/câu
- KHÔNG THÌ: Không tắt bước kiểm duyệt HITL hay bỏ yêu cầu trích dẫn nguồn [cite:...] để hạ nhanh chi phí mỗi câu

## Luật 4 · G1 ⏹
- NẾU: G1 (ARPU bình quân mỗi khoa/tháng) < 4.245.411đ/khoa/tháng
- TRONG: 2 tháng liên tiếp
- VÀ: trên ít nhất 5 khoa đang trả phí
- THÌ: Dừng mở rộng đội bán hàng, cắt giảm định phí xuống dưới 80 triệu/tháng và tách lại gói vượt hạn mức cho nhóm khoa dùng nhiều
- KHÔNG THÌ: Không hạ giá gói cơ bản 3,5 triệu/tháng hay tặng thêm hạn mức câu hỏi miễn phí để chốt thêm hợp đồng

## Luật 5 · G2
- NẾU: G2 (Biên lợi nhuận gộp) < 70,0%
- TRONG: 2 tháng liên tiếp
- VÀ: trên ít nhất 3 khoa đang trả phí thực thu
- THÌ: Đàm phán lại bậc giá vượt hạn mức với nhóm khoa dùng nhiều và chuyển các khoa vượt 4.000 câu/tháng sang gói cam kết tối thiểu theo học kỳ
- KHÔNG THÌ: Không lấy tiền mặt dự phòng bù lỗ biến phí vận hành khi chưa khóa được chi phí AI mỗi câu hỏi

## Guardrail

- Khi đẩy O1 (số câu hỏi hợp lệ mỗi khoa/tuần) lên hoặc tối ưu O2 (chi phí AI mỗi câu hỏi) xuống, O3 (tỷ lệ câu hỏi phải kiểm duyệt HITL lại do lỗi trích dẫn/sai nguồn) không được vượt 15% (và sau ngày 29/12/2026 không tăng quá 3 điểm phần trăm so với mốc tự đo 2 tuần đầu); nếu vượt mức này thì thay đổi đó không tính là thắng và phải hoàn tác ngay.
