# Báo cáo LaTeX - Warehouse Management System / SE361.Q21

Báo cáo được đối chiếu với mã nguồn và tài liệu tại `D:\Microservices\WarehouseManagementSystem`, đồng thời dùng định dạng bìa/nội dung của mẫu UIT trong `nckh_latex_init`.

## Định dạng

- XeLaTeX, font Times New Roman (fallback Tinos/TeX Gyre Termes).
- Cỡ chữ nội dung 13 pt, giãn dòng 1.5.
- A4; lề trái 3 cm, phải/trên/dưới 2 cm.
- Tiêu đề chương, mục lục, danh mục hình/bảng theo mẫu UIT.
- Bảng có khung và header lặp cho `longtable`.
- Toàn bộ sơ đồ Use Case dùng nét đen, nền trắng.
- Logo UIT nằm tại `assets/logo_UIT.png`.

## Build

```powershell
latexmk -xelatex -interaction=nonstopmode main.tex
```

Nếu chạy thủ công:

```powershell
xelatex main.tex
biber main
xelatex main.tex
xelatex main.tex
```

## Cấu trúc

```text
main.tex
metadata.tex            # thông tin bìa cần cập nhật
preamble.tex            # font, lề, heading, table, UC style
chapters/               # nội dung 12 chương và 2 phụ lục
figures/                # sơ đồ TikZ đen trắng
assets/logo_UIT.png
references.bib
```

## Thông tin cần xác nhận trước khi nộp

Mã nguồn chỉ xác định chắc chắn tên Hồ Nguyên Vũ (23521805) và Nguyễn Quang Vinh. Tên giảng viên và MSSV của Nguyễn Quang Vinh chưa có trong repository, nên đang ghi `Chưa cung cấp` tại `metadata.tex`; cần cập nhật bằng thông tin chính thức trước khi nộp.

## Nội dung đã đối chiếu

- 5 ứng dụng deployable, SharedLibrary và 4 test project.
- 13 Use Case với bảng đặc tả chi tiết và ma trận quyền.
- Order Saga, Outbox, idempotency, race payment/allocation và compensation.
- API, database ownership, port, Gateway route, CI/Docker và runbook.
- 33/33 unit test đạt khi chạy `dotnet test --no-build --no-restore` ngày 10/07/2026.
