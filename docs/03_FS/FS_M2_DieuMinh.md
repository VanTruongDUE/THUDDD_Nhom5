# FS — M2: Khách tiềm năng và Nguồn (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Nguyễn Diệu Minh (VT2 – BA) |
| Phiên bản | v0.1 – `[DD/MM/2027]` |
| Màn hình & Route | `/quan-ly/lead`, `/quan-ly/lead/[id]`; `GET/POST /api/lead`, `GET/PATCH /api/lead/[id]` |
| Truy vết | `REQ-03`, `REQ-04`; `US-M2-01..`; `BR-01`, `BR-02`, `BR-03` |
| Code liên quan | `src/lib/validate.ts`, `src/app/api/lead/*` |

## 1. Bảng trường dữ liệu & Kiểm tra hợp lệ
| Trường | Kiểu | Bắt buộc | Kiểm tra hợp lệ | Thông báo lỗi |
| --- | --- | --- | --- | --- |
| Họ tên | Text | Có | `2–60` ký tự | `"Vui lòng nhập họ tên khách"` |
| SĐT | Text | Có | 10 chữ số bắt đầu bằng `0`, không trùng (`BR-01`) | `"Số điện thoại không hợp lệ"` / `409` `"Số điện thoại đã tồn tại"` |
| Nguồn | Enum | Có | `FACEBOOK` \| `ZALO` \| `WEBSITE` \| `GIOI_THIEU` \| `SU_KIEN` \| `GOI_DIEN` (`BR-03`) | `"Vui lòng chọn nguồn khách"` |
| Ngân sách min/max | Number | Không | ≥ `0`, `max >= min` | `"Khoảng ngân sách không hợp lệ"` |
| Thời gian dự kiến mua | Enum/Text | Không | `<30_NGAY` \| `1_3_THANG` \| `3_6_THANG` \| `TREN_6_THANG` | `"Mốc thời gian không hợp lệ"` |

## 2. Xử lý từng bước
1. Tạo lead mới: kiểm tra trùng SĐT phía server (bắt `P2002` → `409`), mặc định trạng thái `MOI`.
2. Danh sách & tìm kiếm: lọc theo `nguon`, `trangThai`, từ khóa tên/SĐT, đúng phạm vi quyền (`BR-02`).

## 3. Phân quyền & 3 trạng thái UI
- **Phân quyền:** `NV_KINH_DOANH` chỉ thao tác lead được giao; `TRUONG_NHOM` trong đội mình; `GIAM_DOC`/`ADMIN` toàn sàn.
- **Trạng thái:** Đang tải, Rỗng (`.rong`), Lỗi (`.bao-loi`).
