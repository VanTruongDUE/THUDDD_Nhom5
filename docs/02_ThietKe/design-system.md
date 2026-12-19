# Design System v1 — LeadPro (CRM bất động sản)

- **Người viết:** Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend)
- **Nguồn sự thật trong code:** `src/app/globals.css` (theo khuôn mẫu dự án **WashGo**)

## 1. Bảng màu (Tokens)

| Token CSS | Giá trị | Mục đích |
| --- | --- | --- |
| `--mau-chinh` | `#1565C0` | Nút chính, thanh điều hướng, điểm nhấn |
| `--mau-chinh-dam` | `#0D47A1` | Hover / active |
| `--mau-chinh-nhat` | `#E3F0FC` | Tiêu đề bảng, nền tab phụ |
| `--mau-nen` | `#F5F7FA` | Nền trang |
| `--mau-chu` / `--mau-chu-phu` | `#1F2937` / `#6B7280` | Chữ chính / chữ phụ |
| `--mau-thanh-cong` | `#2E7D32` | Chốt deal thành công, thông báo OK |
| `--mau-canh-bao` | `#ED6C02` | Nhãn `"Bản nháp — cần kiểm tra trước khi gửi"` / Lead `AM` |
| `--mau-loi` | `#C62828` | Lỗi, quá hạn, Lead `NONG` nổi bật |

## 2. Nhãn mức độ Lead Score & Trạng thái (`LeadPro`)
- **Mức độ AI (`BR-05`):** `.muc-NONG` (`75–100`, đỏ/cam đậm), `.muc-AM` (`45–74`, vàng cam), `.muc-LANH` (`0–44`, xanh xám).
- **Trạng thái Lead / Cơ hội (`BR-04`):** `.nhan .tt-<TRANG_THAI>` bo tròn, chữ `13px` đậm.

## 3. Chữ, Khoảng cách & Thành phần
- Font: `Inter`, dự phòng `Segoe UI`, `Arial`. Chữ thân `16px`; tiêu đề `24px`; chữ phụ `14px`; **không nhỏ hơn `13px`**.
- Bo góc `10px`; khoảng cách bội số `8px`.
- `.nut` (cao ≥ `44px`), `.nut .nut-phu`, `.nut .nut-nguy` (kèm hộp xác nhận), `.nut-lon` (cao `56px`, rộng `100%`), `.the`, `.bao-ok`, `.bao-loi`, `.loi-truong`, `.tab`.

## 4. Ba trạng thái màn hình bắt buộc
Mọi màn hình dữ liệu LeadPro bắt buộc xử lý đủ:
1. **Đang tải:** `"Đang tải..."` (hoặc `"Đang phân tích dữ liệu khách hàng..."` ở M5)
2. **Rỗng:** `.rong` kèm hướng dẫn rõ
3. **Lỗi:** `.bao-loi` lấy thông báo tiếng Việt từ API (`{ loi }`)
