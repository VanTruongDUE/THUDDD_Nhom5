# FS — M1: Người dùng, Phân quyền & Đội kinh doanh (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Nguyễn Thị Trà Mi (VT1 – PM) |
| Phiên bản | v0.1 – `[DD/MM/2027]` |
| Màn hình & Route | `/dang-nhap`, `/quan-ly/nguoi-dung`, `/quan-ly/doi`; `api/auth/*`, `api/nguoi-dung/*`, `api/doi/*` |
| Truy vết | `REQ-01`, `REQ-02`; `US-M1-01..`; `BR-02` |
| Code liên quan | `src/middleware.ts`, `src/lib/session.ts`, `src/lib/api.ts` |

## 1. Bảng trường dữ liệu & Kiểm tra hợp lệ
| Trường | Kiểu | Bắt buộc | Kiểm tra hợp lệ | Thông báo lỗi |
| --- | --- | --- | --- | --- |
| Email | Text | Có | Định dạng email hợp lệ | `"Email không hợp lệ"` |
| Mật khẩu | Password | Có | ≥ `8` ký tự khi tạo/đổi | `"Mật khẩu tối thiểu 8 ký tự"` |
| Vai trò | Enum | Có | `ADMIN` \| `GIAM_DOC` \| `TRUONG_NHOM` \| `NV_KINH_DOANH` | `"Vai trò không hợp lệ"` |
| Đội kinh doanh | Select | Có (nếu là `TRUONG_NHOM`/`NV_KINH_DOANH`) | Tồn tại trong bảng `DoiKinhDoanh` | `"Vui lòng chọn đội kinh doanh"` |

## 2. Xử lý từng bước
1. Đăng nhập sai email hoặc mật khẩu trả chung 1 thông báo `401` `"Email hoặc mật khẩu không đúng"`.
2. `yeuCau()` đối chiếu `active`, `vaiTro`, `doiKinhDoanhId` hiện tại trong CSDL (chặn tài khoản đã bị khóa dùng cookie cũ).
3. Kiểm tra tham số `id` số nguyên dương (sai → `404`).

## 3. Phân quyền & 3 trạng thái UI
- **Phân quyền:** `ADMIN`/`GIAM_DOC` toàn sàn; `TRUONG_NHOM` chỉ quản lý/xem nhân viên đội mình.
- **Trạng thái:** Đang tải (`"Đang tải..."`), Rỗng (`.rong`), Lỗi (`.bao-loi`).
