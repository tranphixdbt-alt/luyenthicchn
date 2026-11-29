# Soát chéo luat_8.json và cm_19.json (Thông tư 145/2026/TT-BTC)

Ngày soát: 29/11/2026. Người soát: agent soát chéo độc lập (không tham gia viết câu).

Cách làm: với từng câu, đọc ảnh trang gốc của PDF quét (`/private/tmp/tt145_img3/`: trang 2, 3, 34, 36–39, 44–48, 53, 55–56, 63–64, 67–69, 71–72) để đối chiếu `quote`, căn cứ, đáp án và các phương án nhiễu; kiểm `quote` có trong `TT_145_2026_TT-BTC.txt` (so sánh sau khi chuẩn hóa NFC và khoảng trắng: cả 15 câu đều khớp); tính lại 3 bài C19 bằng Python; so với các câu sẵn có trong `web/data/questions.json` (L3-007, L3-009, L3-019, L3-026…L3-035, C3-094/095, C7-030, C17-041).

| id | Kết luận | Ghi chú |
|---|---|---|
| L8-001 | Đạt | Quote khớp ảnh tr. 34 (khoản 2 Điều 31); tên "Công ty Bù trừ Chứng khoán Việt Nam" khớp điểm a khoản 4 Điều 1 (tr. 2). Đề đã giả định triển khai CCP nên VSDC (khoản 1 Điều 21) không thành đáp án thứ hai. |
| L8-002 | Đạt | Quote khớp tr. 36 (khoản 1 Điều 32). Các phương án nhiễu đều trái văn bản. |
| L8-003 | Đạt | Điểm a–d khoản 3 Điều 32 khớp tr. 36–37; quote khớp điểm c. |
| L8-004 | Đạt | Quote khớp khoản 11 Điều 2 (tr. 3); khoản 1, 2 Điều 33 khớp tr. 39. |
| L8-005 | Đã sửa | Đáp án đúng (khoản 2, 3 Điều 35, tr. 44–45). Sửa phần giải thích: "doanh nghiệp bảo hiểm" → "tổ chức kinh doanh bảo hiểm" cho đúng chữ văn bản. Không trùng L3-007 (L3-007 là TT 120, giai đoạn chưa có CCP). |
| L8-006 | Đạt | Điểm a, b, c khoản 5 Điều 35 khớp tr. 45. Doanh nghiệp bảo hiểm thuộc "tổ chức kinh doanh bảo hiểm" ở khoản 2. |
| L8-007 | Đạt | Khoản 8 Điều 35 (tr. 45) khớp, kể cả dẫn chiếu "khoản 2, khoản 4 Điều 38, điểm a khoản 2 Điều 44"; khoản 2, 3 Điều 38 khớp tr. 47–48; khoản 4 Điều 31 khớp tr. 34. |
| L8-008 | Đạt | Trình tự a→d khoản 4 Điều 43 khớp tr. 53; tình huống "không kịp thời thanh toán tiền" đúng điểm b khoản 1. Không trùng L3-032/C7-030 (đó là quỹ hỗ trợ thanh toán trước CCP). |
| L8-009 | Đạt | Khoản 2 Điều 56 khớp tr. 69. |
| L8-010 | Đạt | Điểm a, b, c khoản 2 Điều 53 khớp tr. 63–64. |
| L8-011 | Đạt | Khoản 1, 4, 5 Điều 59 và Điều 58 khớp tr. 71–72. |
| L8-012 | Đạt | Điều 44 khớp tr. 55–56. Không trùng L3-009 (L3-009 là CTCK thanh toán thay cho NĐT nước ngoài là tổ chức trước CCP). |
| C19-001 | Đạt | Điểm b khoản 2 Điều 55 khớp tr. 68. Tính lại: 30 − 12 = 18 tỷ đồng; nhiễu 8 (dùng mức 20 tỷ), 30, 0. Một cách hiểu duy nhất. |
| C19-002 | Đạt | Điểm b, c khoản 2 Điều 53 khớp tr. 63–64. Tính lại: 0,01% × (24.000 − 6.000) = 1,8 tỷ < 2,5 tỷ; trần lũy kế 20 − 19 = 1 tỷ → 1 tỷ đồng. Đề nói rõ "đã đóng góp lũy kế 19 tỷ đồng" nên không lẫn với lãi được phân bổ. |
| C19-003 | Đạt | Khoản 8, 9 Điều 32 khớp tr. 39. Tính lại: giới hạn = min(1.100; 2 × 1.500 − 2.200 = 800) = 800; hiện tại 5.000 − 4.300 = 700; còn 100 tỷ đồng. "Không vượt quá các giá trị sau" là phải dưới cả hai mức (lấy mức nhỏ hơn); không thấy cách hiểu hợp lý khác. |

Tổng: 14 Đạt, 1 Đã sửa (L8-005, chỉ phần giải thích), 0 Đã xoá.

Điểm chưa chắc:
- C19-003: phương án nhiễu 400 tỷ đồng chính là kết quả nếu ai đó hiểu "các giá trị sau" là chỉ cần dưới một trong hai mức. Cách hiểu này không hợp với lời văn nên giữ câu; nếu muốn chắc tuyệt đối có thể thêm vào đề "(phải đáp ứng đồng thời cả hai giới hạn)".
- Cả 15 câu dựa trên bản PDF quét của chinhphu.vn; khi Công báo đăng bản chữ thì kiểm lại quote như ghi chú trong CLAUDE.md.
