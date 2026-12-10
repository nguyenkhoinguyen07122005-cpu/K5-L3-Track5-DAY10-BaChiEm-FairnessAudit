# Hướng dẫn cho chị Phương · Ngày 10

Đọc `huong-dan/chung.md` trước. Chị Phương làm **mạch 3: Checkpoint 2** (25% điểm khóa học), bắt đầu khi chị Sang nhắn "Xong mạch 2". Luôn `git pull` trước khi làm. Hạn 23:59.

Nguyên đã chép sẵn bản capstone Ngày 9 (danh mục, xếp loại, sổ đăng ký, chính sách, đánh giá tác động DriverFast v2) và Charter mục Ngày 2–9.

## 3a · Model card mục 8–10 (`capstone/khung-ai/model-card.md`)

Chị Sang đã điền mục 1–7. Chị điền:
- **8. Cân nhắc đạo đức:** nhãn là quyết định cũ; nhóm nhỏ (50+ chỉ 40 người); ai chịu thiệt khi mô hình sai.
- **9. Khuyến cáo và giới hạn:** không dùng cho việc gì, cần kiểm định lại khi nào.
- **10. Tóm tắt cho ứng viên:** vài câu bằng lời thường (không số, không thuật ngữ): công cụ làm gì, có người quyết định cuối không, khiếu nại ở đâu.

```powershell
python scripts/kiem_model_card.py
```

Commit: `Mach 3a: model card muc 8-10 (Phuong)`.

## 3b · Charter mục "Công bằng và minh bạch của mô hình" (`capstone/van-hanh/charter-v0.md`)

Thay dòng `Điền ở Ngày 10.` bằng 5 gạch đầu dòng theo khung ngay dưới (dòng `>`). Thay mỗi `<link …>` bằng đường dẫn thật, ví dụ `[kiem-dinh.md](../../ngay-10/kiem-dinh.md)`. Không để lại `…`, `<...>`.
- Chỉ số công bằng chính và ngưỡng (lấy từ `ngay-10/kiem-dinh.md` mục 2 của chị Sang), vì sao.
- Thuộc tính được đo; dữ liệu giới tính, tuổi, khu vực giữ ở đâu, ai được xem (đối chiếu quyết định giữ cột ở datasheet Ngày 7).
- Ai chạy kiểm định, bao lâu một lần, gửi cho ai (người kiểm định báo cáo CRO, không báo cáo CTO).
- Thư từ chối và kênh khiếu nại: ai viết, ai trả lời, bao lâu (chính sách AI và đánh giá tác động đã ghi: lý do và cách khiếu nại trong 3 ngày làm việc).
- Model card: ai sở hữu, cập nhật khi nào.

Commit: `Mach 3b: Charter cong bang va minh bach (Phuong)`.

## 3c · Phiếu Checkpoint 2 (`capstone/checkpoint-2.md`)

- Tiêu đề: thay `Nhóm …` bằng `Nhóm BaChiEm`.
- Bảng đầu: mỗi dòng một câu tự đánh giá thật.
  - Dòng **DPIA (Ngày 6)**: nhóm không có fork Ngày 6 chung (nhóm lập từ Ngày 7). Ghi đường dẫn tới phần DPIA đã dùng lại trong `capstone/khung-ai/danh-gia-tac-dong.md` mục 2 và nói thật là chưa có DPIA riêng.
- **Soát chéo A10:** mở 5 file, chép **đúng** giá trị đang ghi ở từng file (chủ hệ thống; bậc EU, mức VN, cấp nội bộ; tác hại hay chỉ số chính), cột cuối `CO`/`KHONG`. Nếu thấy lệch thì sửa file cho khớp rồi ghi `CO`.
- **Điểm yếu nhất:** viết thật (ví dụ Charter còn trống mục Glossary và Bảo vệ dữ liệu cá nhân vì nhóm lập từ Ngày 7; chưa có DPIA riêng; ba hệ thống cấp 3 chưa kiểm định độc lập).

```powershell
python -m labkit --checkpoint-2
```

Phải in `Sẵn sàng nộp Checkpoint 2.` Commit: `Mach 3c: phieu Checkpoint 2 (Phuong)`. Nhắn nhóm: "Xong mạch 3".
