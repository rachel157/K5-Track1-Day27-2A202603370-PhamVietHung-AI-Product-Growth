# Nhật ký hỗ trợ AI

Ghi việc nào AI làm, việc nào bạn làm, và bạn kiểm lại thế nào. Ghi cả gợi ý của AI mà bạn **từ chối** và vì sao. Không trừ điểm vì dùng AI nhiều; chỉ trừ khi khai thiếu, hoặc không kiểm lại.

| Việc | AI hay bạn? | Kiểm lại thế nào |
|---|---|---|
| Trích xuất số liệu Khối 1 từ repo Day 24 và phân tích mô hình B2B vs B2B2C ở Trạm 1 | AI đọc file Day 24 và nêu 2 phương án; tôi quyết chốt B2B | Đối chiếu trực tiếp với `CS9_Workshop.xlsx` (tỷ lệ chia đối tác = 0,0%, khoa/trường ký hợp đồng trực tiếp), từ chối phương án B2B2C vì không có đối tác phân phối trung gian |
| Thiết kế 7 chỉ số 3 tầng và thẻ đèn (Trạm 2) | AI gợi ý khung thẻ đèn từ sản phẩm Owlly; tôi duyệt và chọn 7 chỉ số | Soát từng định nghĩa và cột `not_counted` để chỉ đọc được một nghĩa duy nhất; từ chối gợi ý thêm chỉ số NPS / mức độ hài lòng sinh viên vì không viết được cột `predicts` với độ trễ cụ thể |
| Tính 5 ngưỡng TỰ TÍNH và chọn 2 ngưỡng TỰ ĐO (Trạm 3) | AI hỗ trợ triển khai phép tính từ số Day 24; tôi tự kiểm lại toàn bộ phép chia/nhân | Tự bấm lại từng phép tính (ví dụ 2.500 ÷ 4,33 ≈ 577 câu/tuần; 850.000 ÷ 2.125 = 400đ/câu; 1.275.000 ÷ 2.125 = 600đ/câu); từ chối dùng benchmark NGÀNH ước chừng không có nguồn rõ ràng cho L2 và O3, chuyển sang TỰ ĐO đúng yêu cầu đề |
| Viết 5 luật xử lý, guardrail và phản biện thứ tự kích hoạt (Trạm 4–5) | AI soạn nháp và rà soát cấu trúc NẾU–TRONG–VÀ–THÌ–KHÔNG THÌ; tôi điều chỉnh hành động và ngưỡng | Kiểm tra tính thực thi sáng thứ Hai, đảm bảo 3 luật ⏹, đối chiếu số giả định tháng đầu với điều kiện cỡ mẫu/thời gian để xác nhận Luật 1 chạy trước (Luật 4 chưa chạy dù G1 đỏ), và tự kiểm hình thức bằng `scripts/kiem_nop_bai.py` |
