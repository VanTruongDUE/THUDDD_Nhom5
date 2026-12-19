# Test Cases — LeadPro (`M1–M6`)

- **Quản lý:** Bùi Lê Lan Thảo (VT5 – QA + Tester)
- **Link Google Sheet:** `[CẦN XÁC NHẬN: Dán link Google Sheet test-cases tại đây]`
- **Yêu cầu tối thiểu:** **≥ 8 TC / module** (`≥ 48` TC cho **LeadPro – CRM bất động sản**), lưu bằng chứng chạy thật trong [`bang-chung/`](bang-chung/).
- **Lưu ý M5:** 12 test case chi tiết đã có sẵn tại [`workspace/VanTruong_AI_Engineer/05_TestCases_M5_LeadPro.md`](../../workspace/VanTruong_AI_Engineer/05_TestCases_M5_LeadPro.md).

| Mã | Module | Tình huống | Tiền điều kiện | Bước | Dữ liệu | Mong đợi | Thực tế | Đạt/Lỗi | Bằng chứng |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-M1-01` | M1 | Đăng nhập sai email/mật khẩu | Có tài khoản demo | Gọi `POST /api/auth/dang-nhap` | Sai mật khẩu | `401` chung 1 thông báo | `[...]` | `[ ]` | `[bang-chung/...]` |
| `TC-M2-01` | M2 | Tạo lead trùng SĐT (`BR-01`) | Đã có `0905123456` | Gọi `POST /api/lead` | `0905123456` | `409` `"Số điện thoại đã tồn tại"` | `[...]` | `[ ]` | `[...]` |
| `TC-M3-01` | M3 | Đặt lịch hẹn quá khứ | Có cơ hội | Gọi `POST /api/lich-hen` | Ngày hôm qua | `400` | `[...]` | `[ ]` | `[...]` |
| `TC-M4-01` | M4 | Báo cáo KPI > 92 ngày (`BR-10`) | Đăng nhập `GIAM_DOC` | `GET /api/bao-cao/kpi` | Khoảng `120` ngày | `400` | `[...]` | `[ ]` | `[...]` |
| `TC-M5-01` | M5 | Chấm điểm lead nóng (`BR-05`) | Có lead #1 | Bấm Chấm điểm AI | NS 3–3,5 tỷ, `<30` ngày, 4 lần | `93/100` (`NONG`) | `[...]` | `[ ]` | `[...]` |
| `TC-M6-01` | M6 | `[Sau khi GV duyệt M6]` | `[...]` | `[...]` | `[...]` | `[...]` | `[...]` | `[ ]` | `[...]` |
