# Tính tay trên 20 ứng viên · chu trình 2

> Dữ liệu: `du-lieu/hai-muoi-ung-vien.csv`. Ghi số nguyên ở các cột đếm, tỷ lệ dạng `0.50`. Không dùng máy tính bảng tính: tính bằng tay hoặc máy tính bỏ túi.
> “Đủ điều kiện” là kết quả thật sau 3 tháng lái thử. TPR = số đủ điều kiện được duyệt / số đủ điều kiện. Chạy `python3 scripts/kiem_tinh_tay.py`.

| Nhóm | Số người | Số được duyệt | Tỷ lệ duyệt | Số đủ điều kiện | Số đủ điều kiện được duyệt | TPR |
|---|---|---|---|---|---|---|
| Nam | 10 | 5 | 0.50 | 5 | 5 | 1.00 |
| Nữ | 10 | 5 | 0.50 | 8 | 5 | 0.63 |

- Theo tỷ lệ duyệt ngang nhau, mô hình có công bằng không, vì sao: Có, xét riêng tiêu chí tỷ lệ duyệt ngang nhau. Cả nam và nữ đều có 10 người, trong đó 5 người được duyệt; tỷ lệ duyệt của hai nhóm đều là 0.50, không có chênh lệch. Nhưng tiêu chí này chỉ xét tổng số người được duyệt, không xét họ có thực sự đủ điều kiện hay không.
- Theo cơ hội ngang nhau (TPR), mô hình có công bằng không, vì sao: Không. TPR của nam là 1.00 (5/5 người đủ điều kiện được duyệt), còn nữ chỉ 0.63 (5/8): có 3 nữ đủ điều kiện nhưng bị từ chối nhầm, nam không có trường hợp nào. Mô hình duyệt 5 người mỗi nhóm nhưng nhóm nữ có nhiều người đủ điều kiện hơn, nên tỷ lệ duyệt bằng nhau vẫn che giấu sự bất bình đẳng về cơ hội. Cần đánh giá nhiều tiêu chí công bằng thay vì chỉ nhìn một tỷ lệ.
