# Tài liệu REST API — LeadPro

- **Người viết:** Nguyễn Thị Huỳnh Như (VT4 – Backend + DevOps) · **Chi tiết M5:** Hồ Văn Trường (VT6)
- **Chuẩn lỗi chung:** `{ "loi": "<thông báo tiếng Việt>" }` (`400`, `401`, `403`, `404`, `409`, `500`). Không trả stack trace.

## 1. Tổng hợp API (`M1–M6`)

| Method | Đường dẫn | Mô tả | Quyền | Module |
| --- | --- | --- | --- | --- |
| `POST` | `/api/auth/dang-nhap` | Đăng nhập, đặt cookie phiên | Công khai | M1 |
| `POST` | `/api/auth/dang-xuat` | Xóa cookie phiên | Công khai | M1 |
| `GET` | `/api/auth/toi` | Thông tin phiên hiện tại | Đã đăng nhập | M1 |
| `GET/POST/PATCH` | `/api/nguoi-dung` (`/api/nguoi-dung/[id]`) | Quản lý tài khoản | `ADMIN`, `GIAM_DOC`, `TRUONG_NHOM` (đội mình) | M1 |
| `GET/POST/PATCH` | `/api/doi` (`/api/doi/[id]`) | Quản lý đội kinh doanh | `ADMIN`, `GIAM_DOC` | M1 |
| `GET/POST` | `/api/lead` | Danh sách & tạo khách tiềm năng (chặn trùng SĐT) | Đã đăng nhập (theo phạm vi) | M2 |
| `GET/PATCH` | `/api/lead/[id]` | Chi tiết & cập nhật lead | Theo phạm vi (`BR-02`) | M2 |
| `GET/POST/PATCH` | `/api/co-hoi` (`/api/co-hoi/[id]`) | Pipeline cơ hội bán hàng | Theo phạm vi | M3 |
| `GET/POST/PATCH` | `/api/lich-hen` (`/api/lich-hen/[id]`) | Lịch hẹn xem nhà / tư vấn | Theo phạm vi | M3 |
| `GET` | `/api/bao-cao/kpi?tu=&den=&doiId=` | Báo cáo KPI (tối đa 92 ngày) | `GIAM_DOC`, `TRUONG_NHOM` | M4 |
| `POST` | `/api/ai/cham-diem-lead` | Chấm điểm `0–100` & giải thích | Đã đăng nhập (đúng phạm vi lead) | **M5** |
| `POST` | `/api/ai/soan-tin-nhan` | Soạn bản nháp tin nhắn chăm sóc | Đã đăng nhập (đúng phạm vi lead) | **M5** |
| `PATCH` | `/api/ai/tin-nhan/[id]` | Đánh dấu đã duyệt / bỏ bản nháp (`BR-09`) | Đã đăng nhập (đúng phạm vi lead) | **M5** |
| `GET` | `/api/ai/lich-su?leadId=` | Lịch sử chấm điểm & nháp tin AI của lead | Đã đăng nhập (đúng phạm vi lead) | **M5** |
| `[...]` | `/api/...` | `[Bổ sung sau khi GV duyệt M6]` | `[...]` | M6 |

## 2. Chi tiết API Module M5 (AI)

### `POST /api/ai/cham-diem-lead`
```json
// Request
{ "leadId": 12 }
// 200 OK
{
  "id": 45,
  "leadId": 12,
  "diem": 93,
  "mucDo": "NONG",
  "bangDiem": { "nganSach": 25, "mucDoGap": 25, "tuongTac": 16, "doMoi": 15, "nguon": 12 },
  "lyDo": [
    "Ngân sách 3–3,5 tỷ phù hợp phân khúc căn hộ trung-cao cấp",
    "Khách dự kiến mua trong 30 ngày tới",
    "Đã tương tác 4 lần, gần nhất cách đây 1 ngày"
  ],
  "thieuDuLieu": false,
  "goiYHoiThem": [],
  "hanhDongGoiY": "Gọi lại trong 2 giờ tới để chốt lịch xem nhà mẫu cuối tuần.",
  "cheDo": "LLM"
}
// 403 Forbidden: { "loi": "Bạn không có quyền thao tác trên khách tiềm năng này" }
// 404 Not Found: { "loi": "Không tìm thấy khách tiềm năng" }
```

### `POST /api/ai/soan-tin-nhan`
```json
// Request
{
  "leadId": 12,
  "mucTieu": "SAU_XEM_NHA",
  "giongDieu": "LICH_SU",
  "kenh": "ZALO",
  "ghiChuThem": "Hỏi cảm nhận về căn hộ mẫu 2PN sáng nay"
}
// 201 Created
{
  "id": 88,
  "leadId": 12,
  "noiDungNhap": "Chào anh Minh, em là Trường từ LeadPro...",
  "trangThai": "NHAP",
  "canDuyetTruocGui": true,
  "cheDo": "LLM"
}
// 400 Bad Request: { "loi": "Mục tiêu soạn tin không hợp lệ" }
```
