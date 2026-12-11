# TEAM · Track 5 · Day 10

- **Tên nhóm** BaChiEm
- **Lớp** L3
- **Nhóm đọc chéo Checkpoint 2 của chúng tôi**: Nhóm onlyVSF

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 10 và Checkpoint 2 vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | @nguyenkhoinguyen07122005-cpu | Nguyễn Khôi Nguyên | 2A202603453 | Mạch 1: ba chu trình (`bien-dai-dien.csv`, `tinh-tay.md`, `thu-tu-choi.md`) và thẻ vai Phần B; mạch 4: Lab 10 Phần B (`lab-10-phan-b/tra-loi.md`, `ket-qua/` của Phần B); chép capstone Ngày 9 sang |
| 2 | @ngocsangnguyen | Nguyễn Ngọc Sang | 2A202603444 | Mạch 2: Lab 10 Phần A (`kiem-dinh.md`, `dac-trung-v2.txt`, `ket-qua/v1-*`, `v2-*`, model card mục 1–7, `lab-10.md`) |
| 3 | @daothithuphuong-1801 | Đào Thị Thu Phương | 2A202603457 | Mạch 3: Checkpoint 2 (model card mục 8–10, `capstone/checkpoint-2.md`, mục "Công bằng và minh bạch của mô hình" trong Charter) |

## Vai trong ba chu trình và Lab 10

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to dữ liệu, bản tóm tắt, đối chiếu số với `ket-qua/`, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-10/lab-10.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Biến đại diện | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Chu trình 2 · Đo công bằng | @nguyenkhoinguyen07122005-cpu | @daothithuphuong-1801 | @ngocsangnguyen |
| Chu trình 3 · Thư từ chối | @nguyenkhoinguyen07122005-cpu | @ngocsangnguyen | @daothithuphuong-1801 |
| Lab 10 | @ngocsangnguyen | @daothithuphuong-1801 | @ngocsangnguyen |
| Checkpoint 2 · người trình bày nếu được gọi | @daothithuphuong-1801 | @ngocsangnguyen | @nguyenkhoinguyen07122005-cpu |

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @nguyenkhoinguyen07122005-cpu

- Việc đã làm: Làm ba chu trình: soát mười đặc trưng đề xuất tìm biến đại diện cho giới tính, tuổi (`bien-dai-dien.csv`), tính tay tỷ lệ duyệt và TPR trên 20 ứng viên (`tinh-tay.md`), viết thư từ chối bằng lời thường cho hồ sơ H01232 và báo Ủy ban lý do thật là khu vực sống (`thu-tu-choi.md`); điền thẻ vai Phần B trước khi chạy script; chép bản capstone Ngày 9 sang fork Ngày 10.
- Điều học được: Mình nhận ra rằng một mô hình có tỷ lệ duyệt bằng nhau giữa nam và nữ chưa chắc đã công bằng, vì tỷ lệ phát hiện đúng người đủ điều kiện vẫn có thể chênh lệch đáng kể. Ngoài ra, bỏ một thuộc tính nhạy cảm không có nghĩa là loại bỏ được ảnh hưởng của nó nếu vẫn còn các biến đại diện như tên đệm.

### @ngocsangnguyen

- Việc đã làm: Hoàn thành mạch 2: huấn luyện và đo công bằng v1/v2, ghi DI và ngưỡng trước khi giảm thiểu, sửa cấu hình v2 theo Charter, hoàn thiện báo cáo kiểm định, giải thích H00902, model card mục 1–7 và ghi chép Lab 10; đối chiếu số với các file ket-qua/ và chạy các lệnh tự kiểm.
- Điều học được: Đạt DI ở cả giới tính, tuổi và khu vực chưa có nghĩa mọi thước đo đều tốt lên: v2 cải thiện tỷ lệ duyệt nhưng chênh TPR theo tuổi và PP theo khu vực tăng. Độ chính xác so với quyết định tuyển dụng cũ không thay thế kiểm tra năng lực thực tế; cần chấm lại nhãn, báo cỡ nhóm và để con người xem xét quyết định.

### @daothithuphuong-1801

- Việc đã làm: Phụ trách mạch 3 (Checkpoint 2). Hoàn thiện model card DriverFast v2 với mục 8 (cân nhắc đạo đức), mục 9 (khuyến cáo và giới hạn) và mục 10 (tóm tắt cho ứng viên bằng lời thường). Điền mục "Công bằng và minh bạch của mô hình" trong Charter: chỉ số chính và ngưỡng, nơi giữ dữ liệu nhạy cảm, người chạy kiểm định, thư từ chối và kênh khiếu nại, chủ sở hữu model card. Lập phiếu `checkpoint-2.md`, tự đánh giá bảy phần, soát chéo A10 qua năm file và bổ sung mức rủi ro còn thiếu ở model card và đánh giá tác động. Chạy `python -m labkit --checkpoint-2` tới khi đạt "Sẵn sàng nộp Checkpoint 2".
- Điều học được: Một mô hình "đạt chuẩn công bằng" chưa chắc đã công bằng. DriverFast v2 đạt DI ở cả giới tính, tuổi và khu vực, nhưng nhãn huấn luyện vẫn là quyết định tuyển dụng cũ, nhóm từ 50 tuổi chỉ có 40 người, và EO theo tuổi, PP theo khu vực lại xấu đi. Vì vậy con số kiểm định phải đi kèm các cam kết vận hành ghi rõ trong Charter và model card: có người xem xét mọi đề xuất từ chối, ứng viên được biết lý do và được khiếu nại, và mô hình phải được kiểm định lại định kỳ. Thiếu những cam kết đó thì đạt ngưỡng chỉ là đạt trên giấy.
