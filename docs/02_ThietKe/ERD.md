# Thiết kế Cơ sở Dữ liệu (ERD) — LeadPro

- **Người viết:** Nguyễn Thị Huỳnh Như (VT4 – Backend + DevOps) · **Phối hợp M5:** Hồ Văn Trường (VT6)
- **Hệ quản trị CSDL:** PostgreSQL (Supabase) khi deploy; Prisma schema tại `prisma/schema.prisma`.

## 1. Sơ đồ ERD (Mermaid)

```mermaid
erDiagram
  DOI_KINH_DOANH ||--o{ NGUOI_DUNG : gom
  DOI_KINH_DOANH ||--o{ KHACH_TIEM_NANG : quan_ly
  NGUOI_DUNG ||--o{ KHACH_TIEM_NANG : phu_trach
  KHACH_TIEM_NANG ||--o{ CO_HOI_BAN_HANG : chuyen_thanh
  CO_HOI_BAN_HANG ||--o{ LICH_HEN : co
  KHACH_TIEM_NANG ||--o{ LICH_SU_CHAM_SOC : ghi_nhan
  KHACH_TIEM_NANG ||--o{ DANH_GIA_AI_LEAD : duoc_cham
  KHACH_TIEM_NANG ||--o{ TIN_NHAN_AI : soan_nhap
  NGUOI_DUNG ||--o{ DANH_GIA_AI_LEAD : yeu_cau
  NGUOI_DUNG ||--o{ TIN_NHAN_AI : duyet
```

## 2. Từ điển bảng dữ liệu

| Bảng | Cột chính | Phục vụ Module / US |
| --- | --- | --- |
| `DoiKinhDoanh` | `id`, `ma` (unique), `ten`, `active`, `createdAt` | M1 (`REQ-02`) |
| `NguoiDung` | `id`, `email` (unique), `hoTen`, `matKhauHash`, `vaiTro` (`ADMIN`/`GIAM_DOC`/`TRUONG_NHOM`/`NV_KINH_DOANH`), `doiKinhDoanhId`, `active` | M1 (`REQ-01..02`) |
| `KhachTiemNang` | `id`, `hoTen`, `sdt` (unique), `email`, `nguon`, `trangThai`, `nganSachMin`, `nganSachMax`, `khuVucQuanTam`, `thoiGianMuaDuKien`, `soLanTuongTac`, `lanTuongTacCuoi`, `diemMoiNhat`, `mucDoMoiNhat`, `ghiChu`, `doiKinhDoanhId`, `nhanVienId`, `createdAt` | M2 (`REQ-03..04`), M5 |
| `CoHoiBanHang` | `id`, `khachTiemNangId`, `nhanVienId`, `tenDuAn`, `giaTriDuKien`, `giaiDoan`, `ngayChotDuKien`, `createdAt` | M3 (`REQ-05`), M4 |
| `LichHen` | `id`, `coHoiId`, `nhanVienId`, `thoiGianHen`, `diaDiem`, `trangThai`, `ghiChu` | M3 (`REQ-06`) |
| `LichSuChamSoc` | `id`, `khachTiemNangId`, `nhanVienId`, `kenh`, `noiDung`, `createdAt` | M2 / M6 (nếu chọn PA B) |
| `DanhGiaAILead` | `id`, `khachTiemNangId`, `nguoiYeuCauId`, `diem`, `mucDo` (`NONG`/`AM`/`LANH`), `lyDoJson`, `thieuDuLieu`, `goiYHoiThem`, `hanhDongGoiY`, `cheDo` (`LLM`/`QUY_TAC`), `createdAt` | **M5 (`REQ-08`)** |
| `TinNhanAI` | `id`, `khachTiemNangId`, `nguoiYeuCauId`, `mucTieu`, `giongDieu`, `kenh`, `noiDungNhap`, `trangThai` (`NHAP`/`DA_DUYET`/`BO`), `cheDo` (`LLM`/`QUY_TAC`), `createdAt`, `duyetAt` | **M5 (`REQ-09`)** |
| `[BangM6]` | *(Bổ sung sau khi GV duyệt M6 — vd `SanPhamBDS` nếu chọn giỏ hàng BĐS)* | M6 (`REQ-10`) |
