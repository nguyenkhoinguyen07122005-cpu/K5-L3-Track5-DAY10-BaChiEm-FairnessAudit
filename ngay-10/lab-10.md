# Ghi chép Lab 10

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng số từ `ket-qua/`.

## Ba câu

- Sau giảm thiểu, độ chính xác đổi bao nhiêu, và vì sao “độ chính xác” ở đây không phải một thước đo trung lập: Độ chính xác giảm từ 0.7083 ở v1 xuống 0.6888 ở v2, tức giảm 0.0195, tương đương 1.95 điểm phần trăm, tính bằng hiệu hai giá trị trong ket-qua/v1-mo-hinh.json và ket-qua/v2-mo-hinh.json. Nhãn chỉ ghi quyết định tuyển dụng cũ, nên khớp nhãn hơn có thể là lặp lại thiên lệch cũ tốt hơn, không chứng minh ứng viên lái xe an toàn hơn. Cần rubric năng lực và chấm lại độc lập trên dữ liệu mới trước khi đánh giá chất lượng quyết định thực tế.
- Chỉ số nào vẫn còn chênh sau giảm thiểu, và nhóm đề nghị sửa gì ở dữ liệu hay quy trình: DI theo giới tính, tuổi, khu vực của v2 lần lượt là 0.99, 0.84, 0.96, nhưng EO theo tuổi tăng từ 0.03 lên 0.16 và EODDS theo tuổi tăng 0.15 lên 0.16. PP cũng xấu đi ở giới tính (0.10 → 0.11), tuổi (0.04 → 0.13) và khu vực (0.01 → 0.23), theo hai báo cáo công bằng trong ket-qua/. Nhóm đề nghị chuẩn hóa khai kinh nghiệm, kiểm tra và chấm lại nhãn, bổ sung dữ liệu nhóm ít mẫu, kiểm định nhóm giao thoa, giữ người xem xét đề xuất từ chối và kênh khiếu nại trước khi triển khai.
- Nhóm từ 50 tuổi chỉ có 40 người: nhóm kết luận được gì, không kết luận được gì: Trên tập đánh giá hiện có, nhóm từ 50 tuổi (n = 40) có tỷ lệ duyệt 0.65, TPR 0.88, FPR 0.48 và PPV 0.58; DI theo tuổi là 0.84, đạt ngưỡng đã đặt trên tập này. Tuy nhiên, EO theo tuổi là 0.16 và bảng chưa có khoảng tin cậy, nên không thể kết luận nhóm này đã hết bất lợi hoặc kết quả sẽ giữ nguyên ở ứng viên tương lai. Cần bổ sung dữ liệu đại diện, báo độ bất định và kiểm định lại trước khi suy rộng; TPR, FPR, PPV ở đây vẫn so với quyết định tuyển dụng cũ.

## Nguồn đã kiểm lại

- Trợ lý AI hỗ trợ thực thi lệnh, đối chiếu kết quả và soạn bản báo cáo này; quyết định DI và ngưỡng được ghi ở kiem-dinh.md mục 2 trước khi thay cấu hình và chạy v2. Căn cứ đối chiếu là yêu cầu Y1 trong capstone/van-hanh/charter-v0.md, mục 2 và mục 6 của capstone/khung-ai/chinh-sach-ai.md, cùng RULES.md và RUBRIC.md.
- Độ chính xác, tỷ lệ duyệt chung, cột đầu vào và ngưỡng: đối chiếu ket-qua/v1-mo-hinh.json và ket-qua/v2-mo-hinh.json. Mức giảm độ chính xác là phép trừ hai số JSON; các bảng Markdown hiển thị ít chữ số hơn nên không dùng để thay thế số JSON.
- DI, DP, EO, EODDS, PP, cỡ nhóm, tỷ lệ duyệt, TPR, FPR, PPV và mọi đánh đổi: đối chiếu ket-qua/v1-cong-bang.md, ket-qua/v2-cong-bang.md và dự đoán trong ket-qua/v1-du-doan.csv, ket-qua/v2-du-doan.csv. Nhận định về nhãn lịch sử, giới hạn của chỉ số và nhóm nhỏ: đối chiếu du-lieu/tom-tat-cong-bang-giai-thich.md.
- Lý do từ chối và thay đổi khả thi của H00902: đối chiếu ket-qua/v2-giai-thich-H00902.md, ket-qua/v2-du-doan.csv và cách giải thích của scripts/giai_thich.py. Cách đánh giá ngoài phần huấn luyện và mô hình toàn bộ: đối chiếu scripts/huan_luyen.py, scripts/_mo_hinh.py; các script chỉ được đọc và chạy, không chỉnh sửa.
- Quyết định bỏ kinh nghiệm và khu vực: đối chiếu ngay-10/bien-dai-dien.csv (F03, F06), du-lieu/dac-trung-de-xuat.csv, danh sách đầu vào ở Charter và chính sách AI mục 6. Chủ hệ thống: đối chiếu dòng A10 của capstone/khung-ai/so-dang-ky-ai.csv; điều kiện con người xem xét, thông báo, khiếu nại và chưa mở sang Ba Lan: đối chiếu Charter, chính sách AI và capstone/khung-ai/danh-gia-tac-dong.md. Nội dung pháp lý trong bài được dùng theo tài liệu giả lập của lớp; câu hỏi về thuộc tính bảo vệ, ngưỡng nhóm và thị trường mới cần Pháp chế rà soát.

## Phần B (40 điểm)

Xong Phần A, chuyển sang [`lab-10-phan-b/README.md`](lab-10-phan-b/README.md): thẻ vai, giao thoa, Rashomon, đường khiếu nại, thiếu nhân khẩu học, bắt lỗi báo cáo "đẹp", kiểm định LLM lọc CV. Trả lời vào [`lab-10-phan-b/tra-loi.md`](lab-10-phan-b/tra-loi.md). Nộp cùng hạn Checkpoint 2.
