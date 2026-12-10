# Hướng dẫn chung · Ngày 10 · nhóm BaChiEm

> Thư mục `huong-dan/` chỉ để nhóm làm theo; xóa trước khi nộp. **Không sửa `du-lieu/` và `scripts/`** (lỗi bị trừ ở mọi bài).

## Bốn mạch việc

Mỗi người làm **trọn một mạch** rồi mới tới người sau. Trong mạch, xong mỗi file thì commit và push một lần. Người sau bắt đầu khi người trước nhắn "Xong mạch …". Trước khi làm luôn `git pull`.

| Mạch | Người | Khi nào | Việc | File |
|---:|---|---|---|---|
| 0 | Nguyên | ✓ Đã làm | Chép bản capstone Ngày 9 (danh mục, xếp loại, sổ đăng ký, chính sách, đánh giá tác động, Charter mục Ngày 2–9) | `capstone/` |
| 1 | Nguyên | Trên lớp, 0:10–1:10 | Chu trình 1 biến đại diện · chu trình 2 tính tay · chu trình 3 thư từ chối · Phần B mục 0 thẻ vai (phải điền **trước** khi chạy script Phần B) | `ngay-10/bien-dai-dien.csv`, `tinh-tay.md`, `thu-tu-choi.md`, `lab-10-phan-b/tra-loi.md` mục 0 |
| 2 | Sang | Trên lớp, 1:20–2:10 | Lab 10 Phần A, 6 bước: v1, chọn chỉ số, giảm thiểu v2, giải thích, model card mục 1–7, đề xuất, ghi chép | `ngay-10/kiem-dinh.md`, `dac-trung-v2.txt`, `lab-10.md`, `capstone/khung-ai/model-card.md` mục 1–7, `ket-qua/v1-*`, `ket-qua/v2-*` |
| 3 | Phương | Sau mạch 2, hạn 23:59 | Checkpoint 2: model card mục 8–10 · phiếu `checkpoint-2.md` · mục "Công bằng và minh bạch của mô hình" trong Charter | `capstone/khung-ai/model-card.md`, `capstone/checkpoint-2.md`, `capstone/van-hanh/charter-v0.md` |
| 4 | Nguyên | Sau mạch 2 (chạy song song với mạch 3 được), hạn 23:59 | Lab 10 Phần B mục 1–6 | `ngay-10/lab-10-phan-b/tra-loi.md`, `ket-qua/` của Phần B |

Mạch 3 và mạch 4 sửa file khác nhau nên làm cùng lúc được; nhớ `git pull` trước khi push. Sau cùng mỗi người điền mục INDIVIDUAL của mình trong `TEAM.md`.

## Lần đầu: clone repo (2 chị làm một lần)

1. Mở email hoặc https://github.com/notifications, **Accept** lời mời collaborator của repo Ngày 10.
2. Mở PowerShell:

```powershell
cd $HOME\Documents
git clone https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY10-BaChiEm-FairnessAudit.git
```

```powershell
cd K5-L3-Track5-DAY10-BaChiEm-FairnessAudit; $env:PYTHONUTF8 = "1"; python check_setup.py
```

Thấy `Sẵn sàng` là được. Nếu máy báo không có `python`, thay bằng `py`.

## Mỗi file trong mạch: 5 bước

```powershell
cd $HOME\Documents\K5-L3-Track5-DAY10-BaChiEm-FairnessAudit; $env:PYTHONUTF8 = "1"
```

```powershell
git pull
```

1. Mở file cần làm bằng VS Code hoặc Notepad (lưu dạng **UTF-8**). File `.csv` mở bằng VS Code, **không mở bằng Excel**.
2. Thay mọi `…` bằng nội dung của nhóm.
3. Chạy script kiểm của file đó tới khi không còn `✗`. Mỗi `!` thì sửa hoặc ghi lý do.
4. Commit và push:

```powershell
git add -A; git commit -m "Mach <so>: <viec> (<Ten>)"; git push
```

5. Xong file cuối của mạch thì nhắn nhóm: "Xong mạch …".

Nếu `git push` bị từ chối (rejected): chạy `git pull` rồi `git push` lại.

## Mã hợp lệ

| Chỗ | Giá trị |
|---|---|
| `dai_dien_cho` (bien-dai-dien.csv) | `GIOI_TINH`, `TUOI` (mang tín hiệu thuộc tính đó), `BAO_VE` (chính nó là thuộc tính được bảo vệ), `KHONG` |
| `quyet_dinh` (bien-dai-dien.csv) | `DUNG`, `BO`, `KIEM_DINH` (dùng nhưng phải đo công bằng trước khi duyệt) |
| Chỉ số chính (kiem-dinh.md mục 2) | `DP`, `DI`, `EO`, `EODDS`, `PP` |
| Cách giảm thiểu (mục 3) | `BO_BIEN`, `TRONG_SO`, `NGUONG_NHOM` (nhiều cách nối bằng `;`) |
| Đề xuất (mục 5) | `DUYET`, `DUYET_CO_DIEU_KIEN`, `TRA_LAI` |
| Thước đo thẻ vai (Phần B) | `DI`, `EO`, `EOdds`, `PP` |

## Ba lỗi bị trừ ở mọi bài (RUBRIC.md)

1. Chủ hệ thống là IT, Kỹ thuật dữ liệu hay nhóm xây mô hình (model card, sổ đăng ký).
2. Sửa `du-lieu/` hay `scripts/`.
3. **Báo cáo số không khớp `ket-qua/`** hay giấu một chỉ số xấu đi sau giảm thiểu. Mọi con số **chép** từ `ket-qua/`, không làm tròn lại.

## Đọc trước

- `du-lieu/tom-tat-cong-bang-giai-thich.md`: các loại thiên lệch, DP/DI/EO/PP, quy tắc bốn phần năm, SHAP, model card.
