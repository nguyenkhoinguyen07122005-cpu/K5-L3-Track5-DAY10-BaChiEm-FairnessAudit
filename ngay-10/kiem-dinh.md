# Kiểm định công bằng DriverFast · Lab 10

> Điền sau từng bước của Lab. Số liệu chép từ `ket-qua/v1-cong-bang.md`, `ket-qua/v2-cong-bang.md`. Mã viết hoa chép đúng.
> Chạy `python3 scripts/kiem_kiem_dinh.py`.

## 1. Mô hình gốc

- Độ chính xác v1: 0.7083 (chép từ ket-qua/v1-mo-hinh.json; báo cáo công bằng hiển thị 0.708).
- Nhóm và chỉ số đáng lo nhất: Khu vực có DI thấp nhất, 0.47, so với giới tính 0.85 và nhóm tuổi 0.78. Nhóm TINH_LAN_CAN có tỷ lệ duyệt 0.29 (n = 192), trong khi NOI_THANH là 0.60 (n = 427) và NGOAI_THANH là 0.60 (n = 358). DP theo khu vực là 0.32 và EO là 0.21; PP chỉ chênh 0.01 nên nhìn riêng PP sẽ bỏ sót chênh lệch cơ hội tuyển dụng này. Các tỷ lệ và chênh lệch được chép riêng từ báo cáo, không tính lại từ các tỷ lệ đã làm tròn.
- Lệnh tạo bằng chứng v1: `python -B -X utf8 scripts/huan_luyen.py --ten v1 --cau-hinh du-lieu/driverfast-v1.txt`, sau đó `python -B -X utf8 scripts/do_cong_bang.py --ten v1`.

## 2. Chỉ số công bằng

- Chỉ số chính (DP, DI, EO, EODDS hoặc PP): DI
- Ngưỡng chấp nhận: 0.80
- Vì sao chọn chỉ số này cho DriverFast: DriverFast phân bổ cơ hội việc làm; một người đủ năng lực bị từ chối nhầm sẽ mất cơ hội phỏng vấn và thu nhập. Chọn tỷ số tỷ lệ duyệt DI, không phụ thuộc nhãn, vì ket_qua chỉ là quyết định tuyển dụng cũ có thể mang thiên lệch; tối ưu EO hoặc PP theo nhãn đó có thể lặp lại bất công cũ. Giữ yêu cầu Y1 đã có trong Charter và chính sách AI: DI ít nhất 0.80 ở cả giới tính, nhóm tuổi và khu vực. DI không chứng minh từng quyết định là đúng, nên vẫn theo dõi DP, EO, EODDS, PP và chất lượng nhãn. Chốt chỉ số và ngưỡng ngày 11/12/2026 trước khi thay cấu hình hoặc chạy bất kỳ phương án giảm thiểu nào; không đổi chỉ số theo kết quả v2.

## 3. Giảm thiểu

- Cách (BO_BIEN, TRONG_SO hoặc NGUONG_NHOM; nhiều cách nối bằng ;): BO_BIEN
- Lệnh đã chạy: `python -B -u -X utf8 scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt`, sau đó `python -B -X utf8 scripts/do_cong_bang.py --ten v2 --so-sanh v1`.
- Chỉ số chính trước (v1) và sau (v2), theo từng nhóm: gioi_tinh: 0.85 → 0.99; nhom_tuoi: 0.78 → 0.84; khu_vuc: 0.47 → 0.96. Cả ba thuộc tính đạt ngưỡng đã đặt; các số chép từ bảng so sánh trong ket-qua/v2-cong-bang.md.
- Độ chính xác v2: 0.6888 (chép từ ket-qua/v2-mo-hinh.json; báo cáo công bằng hiển thị 0.689).
- Đánh đổi: Độ chính xác so với quyết định tuyển dụng cũ giảm từ 0.7083 xuống 0.6888, tức giảm 0.0195, tương đương 1.95 điểm phần trăm (hiệu hai giá trị JSON). DI cải thiện ở cả ba thuộc tính nhưng EO theo tuổi xấu đi từ 0.03 lên 0.16; EODDS theo tuổi tăng từ 0.15 lên 0.16. PP xấu đi ở cả giới tính (0.10 → 0.11), tuổi (0.04 → 0.13) và khu vực (0.01 → 0.23). FPR của nữ tăng 0.33 → 0.42 (n = 122), của nhóm từ 50 tuổi tăng 0.17 → 0.48 (n = 40), của TINH_LAN_CAN tăng 0.12 → 0.43 (n = 192); đây đều là so với nhãn cũ, không chứng minh người mới được duyệt là thiếu năng lực. Đạt DI không có nghĩa hết thiên lệch, sai số ngang nhau hay có thể triển khai ngay.

Quyết định đặc trưng: giữ `diem_bai_test`, `so_vi_pham`, `loai_xe`, đúng danh sách đã xác định trong Charter mục Quản trị AI. Bỏ `gioi_tinh`, `tuoi`, `hon_nhan` khỏi đầu vào quyết định; bỏ `thiet_bi`, `khu_vuc` theo chính sách AI mục 6 và yêu cầu rubric. F06 trong bảng biến đại diện được đánh dấu `KIEM_DINH`, nhưng không phải là phê duyệt dùng khu vực để tuyển dụng; với v2, áp dụng quy định không đưa khu vực vào mô hình đã ghi trong Charter và chính sách. F03 (`nam_kinh_nghiem`) cũng ở `KIEM_DINH`, mang tín hiệu giới tính và có ô trống do tự khai; tạm loại cho tới khi chuẩn hóa thu thập và kiểm định lại. Giữ nguyên các cột nhóm trong dữ liệu gốc để đo công bằng. Không sửa dữ liệu hoặc script, không cân trọng số, không dùng ngưỡng riêng theo nhóm; mọi hồ sơ cùng ngưỡng điểm 0.5. Chạy trực tiếp một phương án v2 theo Charter, không có file thử để xóa.

Đối chiếu đầy đủ năm chỉ số, chép từ hai báo cáo công bằng (mỗi ô là v1 → v2; DI càng cao càng tốt, các chênh lệch còn lại càng thấp càng tốt):

| Thuộc tính | DP | DI | EO | EODDS | PP |
|---|---|---|---|---|---|
| Giới tính | 0.08 → 0.01 | 0.85 → 0.99 | 0.13 → 0.02 | 0.13 → 0.08 | 0.10 → 0.11 |
| Nhóm tuổi | 0.12 → 0.10 | 0.78 → 0.84 | 0.03 → 0.16 | 0.15 → 0.16 | 0.04 → 0.13 |
| Khu vực | 0.32 → 0.02 | 0.47 → 0.96 | 0.21 → 0.08 | 0.27 → 0.12 | 0.01 → 0.23 |

## 4. Giải thích

- Hồ sơ (mã một hồ sơ v2 từ chối): H00902
- Hai lý do chính, viết cho ứng viên: Thứ nhất, hồ sơ ghi nhận một lần vi phạm giao thông trong ba năm gần đây, làm giảm đánh giá về lịch sử tuân thủ an toàn. Thứ hai, kết quả bài kiểm tra hiện tại chưa đủ để bù cho điểm bất lợi này, nên hồ sơ chưa được đề xuất duyệt.
- Điều gì sẽ đổi kết quả: Bạn có thể thi lại để cải thiện kết quả bài kiểm tra thêm ít nhất bốn điểm. Với các thông tin khác giữ nguyên, công cụ sẽ chuyển sang đề xuất duyệt; nhân viên tuyển dụng vẫn cần xem xét hồ sơ trước khi quyết định.

Bằng chứng: chạy `python -B -X utf8 scripts/giai_thich.py --ten v2 --ho-so H00902`, lưu nguyên đầu ra ở [v2-giai-thich-H00902.md](../ket-qua/v2-giai-thich-H00902.md). Hồ sơ có `duyet = 0` trong dự đoán kiểm định chéo và cũng bị mô hình toàn bộ từ chối. Hai đóng góp âm lớn nhất là số vi phạm và điểm bài kiểm tra. Phản thực là kết quả của mô hình toàn bộ, không phải cam kết tuyển dụng hay bằng chứng nhân quả về năng lực ứng viên.

## 5. Đề xuất cho Ủy ban

- Đề xuất (DUYET, DUYET_CO_DIEU_KIEN hoặc TRA_LAI): DUYET_CO_DIEU_KIEN
- Điều kiện hoặc việc còn phải làm: (1) Trưởng phòng Tuyển dụng tài xế chuẩn hóa cách khai và xác minh kinh nghiệm, xử lý dữ liệu thiếu giữa các nhóm; chưa đưa kinh nghiệm trở lại mô hình khi chưa có kiểm định. (2) Bộ phận Tuyển dụng xây rubric năng lực, chấm lại nhãn bằng người đánh giá độc lập và kiểm tra trên dữ liệu mới được giữ riêng; không coi khớp quyết định cũ là khớp năng lực. (3) Nhóm Kiểm định mô hình, báo cáo CRO, đánh giá lại DI, EO, EODDS, PP theo cả ba thuộc tính và nhóm giao thoa, bổ sung dữ liệu nhóm nhỏ, đặc biệt từ 50 tuổi; trình Ủy ban xem các chỉ số xấu đi trước khi phát hành. (4) Trưởng phòng Tuyển dụng tài xế bảo đảm mọi đề xuất từ chối có người xem xét, không bật tự động từ chối dưới ngưỡng của đề xuất Ngày 9; gửi lý do và cách khiếu nại trong ba ngày làm việc, trả lời khiếu nại trong năm ngày làm việc theo Charter. (5) Chủ hệ thống hoàn thiện model card, xử lý trạng thái datasheet CHUA_DUNG_DUOC đã ghi trong Charter; DPO rà soát và cập nhật DPIA, Nhóm Kiểm định ký báo cáo và Ủy ban phê duyệt trước khi triển khai. (6) Chưa mở sang Ba Lan cho tới khi có dữ liệu, đánh giá tác động, kiểm định và rà soát Pháp chế riêng cho thị trường đó. Đây là đề xuất có điều kiện, chưa cho phép đưa v2 vào vận hành; kiểm định lại trước mỗi phiên bản, khi thay dữ liệu, mục đích hoặc thị trường. Giới tính, tuổi và khu vực chỉ được dùng để kiểm định trong phạm vi truy cập được DPO phê duyệt; nếu sau này đề xuất dùng thuộc tính bảo vệ hoặc ngưỡng nhóm để ra quyết định, phải gửi câu hỏi cho Pháp chế trước.
