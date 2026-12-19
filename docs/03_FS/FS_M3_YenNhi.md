# FS — M3: Cơ hội bán hàng và Lịch hẹn (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend) |
| Phiên bản | v0.1 – `[DD/MM/2027]` |
| Màn hình & Route | `/quan-ly/co-hoi`, `/quan-ly/lich-hen`; `api/co-hoi/*`, `api/lich-hen/*` |
| Truy vết | `REQ-05`, `REQ-06`; `US-M3-01..`; `BR-02`, `BR-04` |
| Code liên quan | `src/lib/trangThai.ts`, `src/app/api/co-hoi/*`, `src/app/api/lich-hen/*` |

## 1. Bảng trường dữ liệu & Kiểm tra hợp lệ
| Trường | Kiểu | Bắt buộc | Kiểm tra hợp lệ | Thông báo lỗi |
| --- | --- | --- | --- | --- |
| `khachTiemNangId` | Int | Có | Lead tồn tại, đang ở `CO_NHU_CAU` | `"Chỉ chuyển cơ hội khi khách có nhu cầu"` |
| `tenDuAn` | Text | Có | `2–100` ký tự | `"Vui lòng nhập tên dự án"` |
| `giaTriDuKien` | Int | Có | `> 0` | `"Giá trị dự kiến phải lớn hơn 0"` |
| `thoiGianHen` | DateTime | Có (lịch hẹn) | Không được ở quá khứ khi tạo mới | `"Thời gian hẹn phải ở tương lai"` |

## 2. Xử lý từng bước
1. Chuyển lead thành cơ hội trong `prisma.$transaction`: cập nhật lead → `DA_CHUYEN_CO_HOI` và tạo `CoHoiBanHang` ở `TIEP_CAN`.
2. Chuyển giai đoạn cơ hội (`TIEP_CAN → HEN_XEM → DAT_COC → CHOT_THANH_CONG` hoặc `THAT_BAI`) kiểm tra qua `src/lib/trangThai.ts` (`BR-04`).

## 3. Phân quyền & 3 trạng thái UI
- **Phân quyền:** theo phạm vi đội/nhân viên (`BR-02`).
- **Trạng thái:** Đang tải, Rỗng (`.rong`), Lỗi (`.bao-loi`).
