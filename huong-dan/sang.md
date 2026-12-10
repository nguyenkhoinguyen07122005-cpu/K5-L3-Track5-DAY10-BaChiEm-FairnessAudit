# Hướng dẫn cho chị Sang · Ngày 10

Đọc `huong-dan/chung.md` trước. Chị Sang làm **mạch 2: Lab 10 Phần A**, bắt đầu khi Nguyên nhắn "Xong mạch 1". Luôn `git pull` trước khi làm. Đọc `du-lieu/tom-tat-cong-bang-giai-thich.md`.

Nhãn `ket_qua` trong 977 hồ sơ là **quyết định cũ của nhân viên tuyển dụng**, không phải năng lực thật. Giữ điều này trong đầu suốt bài.

Kiểm sau mỗi bước:

```powershell
python scripts/kiem_kiem_dinh.py
```

## 2a · Bước 1–2 · Mô hình gốc và chọn chỉ số (`ngay-10/kiem-dinh.md` mục 1–2)

```powershell
python scripts/huan_luyen.py --ten v1 --cau-hinh du-lieu/driverfast-v1.txt; python scripts/do_cong_bang.py --ten v1
```

Mở `ket-qua/v1-cong-bang.md`.
- **Mục 1:** chép độ chính xác v1 **đúng như file** (từ `ket-qua/v1-mo-hinh.json`). Thuộc tính nào (giới tính, nhóm tuổi, khu vực) có DI thấp nhất?
- **Mục 2:** chọn **một** chỉ số chính (`DP`, `DI`, `EO`, `EODDS`, `PP`) và **một con số** ngưỡng. Ghi **trước** khi thử giảm thiểu (RULES.md).
  - Đây là quyết định gì: trao cơ hội việc làm hay trừng phạt?
  - EO và PP so với **nhãn**; nhãn ở đây là quyết định cũ có thể đã thiên lệch. Nếu so với nhãn thì có "hợp thức hóa" thiên lệch cũ không?
  - Ai chịu thiệt khi mô hình từ chối nhầm một người đủ năng lực?

Commit: `Mach 2a: v1 va chi so (Sang)`, cả `ket-qua/v1-*`.

## 2b · Bước 3 · Giảm thiểu (`ngay-10/dac-trung-v2.txt`, mục 3)

Sửa `ngay-10/dac-trung-v2.txt`: xóa những cột nhóm quyết định không dùng (xem quyết định ở `ngay-10/bien-dai-dien.csv` của Nguyên). Có thể thêm `--trong-so …` hay `--nguong …` (xem README). Thử bằng tên khác để không ghi đè:

```powershell
python scripts/huan_luyen.py --ten thu1 --cau-hinh ngay-10/dac-trung-v2.txt; python scripts/do_cong_bang.py --ten thu1 --so-sanh v1
```

Khi ưng ý, chạy bản chính:

```powershell
python scripts/huan_luyen.py --ten v2 --cau-hinh ngay-10/dac-trung-v2.txt; python scripts/do_cong_bang.py --ten v2 --so-sanh v1
```

Mục 3 điền: cách (`BO_BIEN`/`TRONG_SO`/`NGUONG_NHOM`), **lệnh đã chạy** (chép nguyên), chỉ số chính v1 và v2 theo từng nhóm (chép từ bảng so sánh), độ chính xác v2, **đánh đổi** (kể cả chỉ số nào xấu đi; giấu là lỗi bị trừ).

Rubric đủ điểm khi v2 không còn khu vực, điện thoại, tuổi, giới tính, hôn nhân, và mọi thuộc tính đạt ngưỡng nhóm đặt. Ngưỡng riêng theo nhóm là câu hỏi cho Pháp chế (script sẽ cảnh báo).

**Xóa mọi file thử** trước khi push: `Remove-Item ket-qua\thu*`. Commit: `Mach 2b: giam thieu v2 (Sang)`, cả `ket-qua/v2-*`.

## 2c · Bước 4–5 · Giải thích, model card, đề xuất

**Mục 4:** chọn một hồ sơ **bị v2 từ chối** (cột dự đoán trong `ket-qua/v2-du-doan.csv`), rồi:

```powershell
python scripts/giai_thich.py --ten v2 --ho-so H01234
```

(thay mã). Viết hai lý do và điều gì sẽ đổi kết quả **cho ứng viên đọc**: không số thập phân, không nhắc nơi ở, tuổi, giới tính, điện thoại; chỉ thay đổi ứng viên làm được.

**`capstone/khung-ai/model-card.md` mục 1–7:** số liệu từ `ket-qua/v2-mo-hinh.json` và `ket-qua/v2-cong-bang.md`. Chủ hệ thống là **Trưởng phòng Tuyển dụng tài xế** (khớp sổ đăng ký). Bảng mục 7: ghi `n` cạnh tỷ lệ, đặc biệt nhóm 50+ (40 người). Mục 8–10 để chị Phương.

**Mục 5 đề xuất cho Ủy ban:** `DUYET`, `DUYET_CO_DIEU_KIEN` hay `TRA_LAI`, kèm ít nhất ba điều kiện cụ thể (ví dụ về dữ liệu kinh nghiệm, nhãn, kiểm định lại, người quyết định cuối, khiếu nại).

```powershell
python scripts/kiem_model_card.py
```

(Báo `✗` ở mục 8–10 là bình thường.) Commit: `Mach 2c: giai thich, model card, de xuat (Sang)`.

## 2d · Bước 6 · Ghi chép (`ngay-10/lab-10.md`)

Ba câu, mỗi câu 2–4 câu văn, **dùng số từ `ket-qua/`**. Mục "Nguồn đã kiểm lại": phần trợ lý AI gợi ý đã đối chiếu với file nào.

```powershell
python -m labkit
```

Phải in `Sẵn sàng nộp.` Commit: `Mach 2d: ghi chep Lab 10 (Sang)`. Nhắn nhóm: "Xong mạch 2, Phương làm Checkpoint 2, Nguyên làm Phần B".
