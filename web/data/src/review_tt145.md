# Soát chéo 12 câu sửa theo Thông tư 145/2026/TT-BTC

Ngày soát: 29/11/2026. Đối chiếu với **ảnh trang gốc** của bản PDF quét (`145-btc.signed.pdf`, 86 trang). Các trang đã xem: 6–11, 13, 14, 16, 18–22, 30–34, 64–67. Không dựa vào bản OCR.
Cách soát mỗi câu: (1) điều, khoản trong basis; (2) quote đúng nguyên văn ảnh trang và có trong `TT_145_2026_TT-BTC.txt`; (3) đáp án đúng, duy nhất, phương án nhiễu không vô tình đúng; (4) câu chữ theo SCHEMA.
Kết quả `python3 -I web/tools/kiem_tra.py`: OK (987 câu; 1 cảnh báo gần trùng C2-085 ~ C2-086, có từ trước, không liên quan).

| id | Kết luận | Ghi chú |
|---|---|---|
| C17-023 | Đạt | Ý III (sai) nay dẫn điểm e khoản 1 Điều 15 TT 145: thành viên lưu ký cập nhật hằng ngày thông tin mở, đóng tài khoản cho VSDC (trang 18–19). Quote (NĐ 245/2025) không đổi. Đáp án "Chỉ II" giữ nguyên. |
| C17-041 | Đạt | Điểm a, b, e khoản 1, khoản 2, khoản 3 Điều 15 (trang 18–19) khớp. Quote khoản 2 ("sau 01 ngày làm việc") đúng nguyên văn. Đáp án I và III. |
| L3-009 | Đạt | Khoản 3, 6, 7, 8, 9 Điều 30 (trang 32–34), điểm r khoản 2 Điều 6 (trang 8–9). Quote là đoạn của khoản 8, đúng nguyên văn. Khoản 3 có thêm "kể cả dùng tiền vay từ quỹ hỗ trợ thanh toán trong phạm vi đóng góp", giải thích đã ghi đúng. |
| L3-026 | Đạt | Khoản 1 Điều 7 (trang 9–10), các điểm a–i. Quote điểm g đúng nguyên văn. Phương án A (điểm a), C (điểm e), D (điểm g) đều là trường hợp hủy, B là đáp án NGOẠI TRỪ. Điểm d (cổ phiếu DN cổ phần hóa chưa là công ty đại chúng bị hủy niêm yết) không trùng với B vì B ghi rõ công ty vẫn là công ty đại chúng. |
| L3-027 | Đạt | Khoản 4 Điều 8 (trang 11). Quote đúng nguyên văn. |
| L3-028 | Đạt | Khoản 1 Điều 11 điểm a–đ (trang 13–14), điểm c khoản 2 Điều 12 (trang 16). Quote điểm b đúng nguyên văn ("được mở", TT 119 cũ là "được phép mở"). |
| L3-029 | Đạt | Điểm a khoản 2, khoản 5 Điều 18 (trang 20–22). Quote khoản 5 đúng nguyên văn. Điều 17, 18 TT 145 không còn ghi thời hạn xử lý của VSDC, đúng như giải thích. |
| L3-030 | Đạt | Điều 28 (trang 30): lùi tối đa 03 ngày giao dịch; bù trừ chung với giao dịch có ngày thanh toán kế tiếp; bồi thường theo thỏa thuận. Quote khoản 4 đúng nguyên văn. Phương án D sai vì trái khoản 3. Lưu ý (có từ trước, không thuộc lần sửa này): câu nằm trong `luat_3.json` nhưng ghi `part: CM`, `subject: CB`. |
| L3-031 | Đạt | Điểm k khoản 1, khoản 2 Điều 29 (trang 31–32); khoản 2 Điều 28; điểm a khoản 2 Điều 54 (trang 65). Quote khoản 2 Điều 29 đúng nguyên văn. |
| L3-032 | Đạt | Điểm a, b khoản 2, điểm a khoản 3 Điều 54 (trang 64–65); khoản 1 Điều 27 (trang 30); khoản 1 Điều 55 (trang 67). Quote câu đầu điểm b khoản 2 Điều 54 đúng nguyên văn. Mốc 50 tỷ đồng/ngày, hoàn trả vào ngày làm việc liền kề đều khớp. |
| L3-034 | Đạt | Điểm q, t khoản 2 Điều 6 (trang 8–9). Quote điểm q đúng nguyên văn; đề đã thêm "đạt (nhưng chưa vượt)" cho khớp ngoại lệ trong ngoặc của điểm q. |
| L3-035 | Đạt | Khoản 3 Điều 6 (trang 9): miễn lưu ký trước khi bên chuyển mất tích, chết; theo bản án, quyết định tòa án, trọng tài, văn bản yêu cầu cơ quan thi hành án; bên chuyển không còn tồn tại; trường hợp khác. Quote điểm b đúng nguyên văn. Tặng cho, chia tài sản vợ chồng (điểm a khoản 2) và lô lẻ (điểm b khoản 2) không được miễn. |

Tổng: 12 Đạt, 0 Đã sửa. Không sửa tệp txt (các đoạn được trích đều khớp ảnh trang).

Điểm chưa chắc / ghi nhận:
- L3-026: câu "Thông tư 119/2020 trước đây ghi '… và có yêu cầu hủy'" trong giải thích chỉ đối chiếu với quote cũ của chính câu này (bản hợp nhất VBHN 45/2025), không xem lại ảnh văn bản TT 119.
- L3-009: giải thích ghi TT 145 "giữ nguyên" quy định Điều 40k TT 119; chỉ đối chiếu nội dung với bản cũ của câu, không soát từng chữ Điều 40k.
- L3-030 nằm trong file Luật nhưng phân vào môn CB (từ trước); nên quyết định có chuyển sang file chuyên môn hay không.
