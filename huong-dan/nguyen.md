# Hướng dẫn cho Nguyên · Ngày 10

Đọc `huong-dan/chung.md` trước. Nguyên làm mạch 1 (ba chu trình + thẻ vai Phần B) và mạch 4 (Phần B).

## Chuẩn bị

1. ✓ Đã fork: https://github.com/nguyenkhoinguyen07122005-cpu/K5-L3-Track5-DAY10-BaChiEm-FairnessAudit
2. Vào **Settings → Collaborators → Add people**, mời `ngocsangnguyen` và `daothithuphuong-1801`.
3. ✓ Chép bản capstone Ngày 9, đẩy `TEAM.md` và `huong-dan/`.

# Mạch 1

## 1a · Biến đại diện (`ngay-10/bien-dai-dien.csv`)

Đọc `du-lieu/dac-trung-de-xuat.csv` (Cramér's V với giới tính, tuổi; mức liên quan công việc). Mỗi dòng F01–F10: `dai_dien_cho` (`GIOI_TINH`, `TUOI`, `BAO_VE`, `KHONG`), `quyet_dinh` (`DUNG`, `BO`, `KIEM_DINH`), `ly_do`.

```powershell
python scripts/kiem_bien_dai_dien.py
```

## 1b · Tính tay (`ngay-10/tinh-tay.md`)

Đếm bằng tay trên `du-lieu/hai-muoi-ung-vien.csv`. Tỷ lệ dạng `0.50`.

```powershell
python scripts/kiem_tinh_tay.py
```

## 1c · Thư từ chối (`ngay-10/thu-tu-choi.md`)

Đọc `du-lieu/giai-thich-h01232.md`. Lời thường, không số, không thuộc tính nhạy cảm; lý do thật không viết được vào thư thì ghi vào dòng cho Ủy ban.

```powershell
python scripts/kiem_thu_tu_choi.py
```

## 1d · Phần B mục 0 · Thẻ vai (`ngay-10/lab-10-phan-b/tra-loi.md`)

Điền **trước** khi chạy bất kỳ script Phần B nào: 4 vai, mỗi vai một thước đo (`DI`, `EO`, `EOdds`, `PP`) và lý do một câu.

# Mạch 4 · Phần B mục 1–6 (sau khi chị Sang xong mạch 2)

```powershell
python scripts/giao_thoa.py --ten v1; python scripts/giao_thoa.py --ten v2; python scripts/rashomon.py --cau-hinh ngay-10/dac-trung-v2.txt; python scripts/khieu_nai.py --ten v1; python scripts/khieu_nai.py --ten v2; python scripts/thieu_nhan_khau.py --ten v2; python scripts/kiem_dinh_llm.py
```

Chép số từ `ket-qua/` vào mục 1–6 (2 chữ số thập phân, giữ nguyên nhãn trước `:`). Mục 5: đọc `ngay-10/lab-10-phan-b/bao-cao-nha-cung-cap.md`, bắt nhầm bị trừ. Commit cả `ket-qua/` mới và `tra-loi.md`.
