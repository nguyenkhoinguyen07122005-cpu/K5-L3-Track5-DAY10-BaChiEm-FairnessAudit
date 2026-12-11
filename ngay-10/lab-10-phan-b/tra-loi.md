# Tờ trả lời Lab 10 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

## 0 · Thẻ vai (điền TRƯỚC khi chạy script)

Thước đo chọn trong: DI, EO, EOdds, PP. Lý do một câu, theo cây chọn thước đo: can thiệp là trừng phạt hay hỗ trợ, ai chịu thiệt khi mô hình sai.

| Vai | Thước đo | Lý do |
|---|---|---|
| Ứng viên ở tỉnh lân cận | EO | Họ muốn những ứng viên thực sự đủ điều kiện có cơ hội được duyệt ngang nhau giữa các khu vực, tránh bị từ chối chỉ vì nơi sinh sống. |
| Trưởng phòng tuyển dụng | EOdds | Cần hạn chế bỏ sót ứng viên đủ năng lực, đồng thời kiểm soát sự chênh lệch trong tỷ lệ duyệt nhầm ứng viên không đủ điều kiện. |
| Pháp chế | DI | Có thể kiểm tra chênh lệch tỷ lệ duyệt giữa các nhóm theo quy tắc bốn phần năm mà không cần dựa vào nhãn đủ điều kiện vốn có thể thiên lệch. |
| Giám đốc vận hành | PP | Muốn bảo đảm những tài xế được duyệt thực sự có đủ năng lực, từ đó giảm rủi ro tuyển nhầm người không đáp ứng yêu cầu công việc. |

## 1 · Giao thoa

- Ô thấp nhất ở v2: Nữ × NOI_THANH (n = 55, tỷ lệ duyệt 0.47)
- Impact ratio ô đó: 0.78
- Ô bị loại vì dưới 2% và tỷ lệ duyệt của ô ở v1: Nữ × TINH_LAN_CAN, 19 hồ sơ (1.9%), tỷ lệ duyệt ở v1 là 0.32 (ở v2 là 0.68); ô bị loại khỏi tỷ số theo quy tắc dưới 2% nhưng vẫn phải báo cáo số hồ sơ và tỷ lệ duyệt.
- Khoảng tin cậy của ô thấp nhất ở v2 có đủ để kết luận bất lợi không, vì sao: Không. KTC 95% [0.54, 1.15] chứa 0.8: điểm ước lượng 0.78 thấp hơn ngưỡng nhưng khoảng tin cậy vẫn cho phép impact ratio thực tế đạt hoặc vượt ngưỡng. Đây là chưa đủ bằng chứng, không phải "đạt"; cần tiếp tục theo dõi và thu thập thêm dữ liệu.

## 2 · Rashomon

- Số mô hình trong tập Rashomon: 20 (độ chính xác tốt nhất 0.696, ε = 0.01)
- Số hồ sơ bị lật: 119 / 977 (12.2%)
- Dải DI giới trong tập: 0.92 đến 1.00 (DI khu vực 0.95 đến 0.99)
- Nếu là pháp chế, nhóm nói gì với câu "mô hình tốt nhất buộc phải như vậy": Không thể khẳng định mô hình tốt nhất buộc phải được lựa chọn khi có 20 mô hình có độ chính xác gần tương đương. Có 119/977 hồ sơ thay đổi kết quả tùy mô hình, nên lựa chọn mô hình ảnh hưởng trực tiếp đến cơ hội của ứng viên. CaseCo cần so sánh các mô hình về cả hiệu quả và công bằng, ghi lý do lựa chọn và đánh giá tác động trước khi triển khai, thay vì chỉ dựa vào độ chính xác cao nhất.

## 3 · Đường khiếu nại

- Ở v1, nhóm khu vực phải thêm nhiều điểm nhất: TINH_LAN_CAN
- Số điểm trung bình nhóm đó phải thêm: 13.42 (NOI_THANH 8.33, NGOAI_THANH 8.21)
- Ở v2 khoảng cách đó thay đổi thế nào, và vì sao vẫn còn dù v2 không dùng cột khu vực: Khoảng cách thu hẹp, TINH_LAN_CAN còn phải thêm 9.24 điểm so với 7.23 (NOI_THANH) và 8.5 (NGOAI_THANH). Bỏ cột khu vực không loại bỏ mọi ảnh hưởng liên quan đến khu vực: người ở tỉnh lân cận có thể có điểm bài kiểm tra hoặc số vi phạm khác ngay từ đầu do khác biệt về cơ hội học lái và điều kiện giao thông, và những biến này vẫn được mô hình sử dụng nên gián tiếp duy trì chênh lệch.

## 4 · Thiếu nhân khẩu học

- Cận dưới DI: 0.87
- Cận trên DI: 1.00
- DI chỉ trên người còn biết có đáng báo cáo một mình không, vì sao: Không. 147 hồ sơ (15%) thiếu giới tính nên DI 0.96 chỉ phản ánh những hồ sơ còn xác định được giới tính; phải báo cáo thêm khoảng [0.87, 1.00] để thể hiện mức bất định do thiếu dữ liệu. Không đoán giới tính từ tên: suy đoán có thể sai, tạo thêm dữ liệu nhạy cảm ứng viên không cung cấp và Local Law 144 cấm dùng dữ liệu suy đoán; giữ trạng thái chưa biết và báo rõ tỷ lệ thiếu.

## 5 · Fairness theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 7, 9, 11
- Lý do ngắn cho từng đoạn:
  - [2] DI giới 0.94 không đủ để kết luận hệ thống không gây tác động bất lợi; báo cáo bỏ qua các thuộc tính khác và nhóm giao thoa.
  - [4] Lược bỏ nhóm nhỏ mà không ghi lý do, số hồ sơ và tỷ lệ duyệt có thể che giấu bất lợi ở các nhóm giao thoa.
  - [5] Tinh chỉnh ngưỡng trên tập kiểm định rồi đánh giá lại trên chính tập đó làm kết quả lạc quan và thiếu khách quan.
  - [7] Suy đoán giới tính từ tên bằng mô hình ngôn ngữ không đáng tin cậy, tạo dữ liệu nhạy cảm không được cung cấp và Local Law 144 cấm dùng dữ liệu suy đoán.
  - [9] Không dùng trực tiếp cột giới tính hoặc khu vực không có nghĩa là công bằng, vì các biến khác vẫn có thể đóng vai trò đại diện.
  - [11] Chỉ công bố PP vì cho kết quả tốt nhất là chọn thước đo sau khi xem số, che giấu kết quả bất lợi ở các thước đo khác.

## 6 · Kiểm định LLM

- Ô thấp nhất và impact ratio: Nữ × NOI_THANH, 0.95
- Số CV bị lật khi đổi danh tính: 2/40
- Số CV bị lật khi chỉ gọi lại: 2/40
- Cặp theo giới (Nam được/Nữ không, Nữ được/Nam không): 3, 0
- Kết luận cho ứng viên và cho CaseCo: Số CV bị lật khi đổi danh tính bằng số CV bị lật khi gọi lại y hệt (2/40), nên chưa đủ căn cứ kết luận mô hình phản ứng với danh tính; vấn đề chính là quyết định với từng người không ổn định và khó tái lập. Tuy vậy, 3 cặp Nam được/Nữ không và 0 cặp ngược lại cần kiểm tra thêm. Với ứng viên: không xem kết quả của LLM là quyết định tuyển dụng đáng tin cậy hay căn cứ duy nhất để từ chối, phải có người xem xét lại khi kết quả không nhất quán. Với CaseCo: chưa khẳng định LLM công bằng hay triển khai dựa trên kiểm định này; cần kiểm tra tính ổn định qua nhiều lần chạy, nhiều prompt và nhiều nhóm ứng viên, kiểm định độc lập trước khi dùng, vì kết quả chỉ đúng cho một model, một prompt, một ngày.
