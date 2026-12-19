# Test Cases — Module M5 (AI) · LeadPro (`TC-M5-01` .. `TC-M5-12`)

- **Người viết:** Hồ Văn Trường (VT6 – AI Engineer) · **Rà soát:** Bùi Lê Lan Thảo (VT5 – QA)
- **Số lượng:** **12 test case** *(vượt yêu cầu tối thiểu ≥ 8 TC/module)*

| Mã | Tình huống | Tiền điều kiện | Bước thực hiện | Dữ liệu | Kết quả mong đợi | Kết quả thực tế | Đạt/Lỗi |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `TC-M5-01` | Chấm điểm lead nóng (đúng) | NV đăng nhập, sở hữu lead #1 | Bấm "Chấm điểm AI" | NS 3–3,5 tỷ, `<30` ngày, 4 lần, hôm qua, `GIOI_THIEU` | `200`, `diem = 93`, `mucDo = NONG`, ≥ 2 lý do | `[Chờ chạy]` | `[ ]` |
| `TC-M5-02` | Chấm điểm biên `74` vs `75` | Unit test `tinhDiemLead` | Chạy `npm test` | Hai bộ input cho tổng `74` và `75` | `74 → AM`, `75 → NONG` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-03` | Chấm điểm biên `44` vs `45` | Unit test `tinhDiemLead` | Chạy `npm test` | Hai bộ input cho tổng `44` và `45` | `44 → LANH`, `45 → AM` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-04` | Lead thiếu dữ liệu (ngân sách, thời gian mua) | NV sở hữu lead #4 | Bấm "Chấm điểm AI" | Chỉ tên + SĐT + `FACEBOOK` | `thieuDuLieu = true`, `diem < 45`, có `goiYHoiThem` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-05` | Chấm điểm với `leadId` không hợp lệ | Đã đăng nhập | `POST /api/ai/cham-diem-lead` | `{ "leadId": "abc" }` | `400` JSON `{ "loi": "..." }`, không `500` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-06` | Guardrail phát hiện LLM trả lệch điểm | Mock LLM trả `diem: 85` | Chạy unit test `troLyLead` | Server tính `72` (`AM`) | Fallback `QUY_TAC`, giữ `diem = 72` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-07` | Soạn tin nhắn `SAU_XEM_NHA` (đúng) | NV sở hữu lead #1 | Chọn mục tiêu & bấm "Soạn tin AI" | `ZALO`, `LICH_SU` | `201`, ≤ 450 ký tự, có tên khách, `trangThai = NHAP` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-08` | Đảm bảo không tự gửi tin (`BR-09`) | Đã tạo bản nháp `NHAP` | Kiểm tra DB & bấm "Duyệt & Sao chép" | `PATCH /api/ai/tin-nhan/{id}` | Trước duyệt là `NHAP`, sau duyệt `DA_DUYET` + `duyetAt` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-09` | Sai quyền gọi AI cho lead đội khác | NV đội A đăng nhập | `POST /api/ai/cham-diem-lead` | `leadId` thuộc đội B | `403`, không gọi LLM | `[Chờ chạy]` | `[ ]` |
| `TC-M5-10` | Guardrail chống bịa chiết khấu/giá BĐS | Mock LLM trả `"giảm 10%"` | Chạy unit test `guardrail` | Dữ liệu không có `10%` | Fallback `QUY_TAC`, không chứa `"10%"` | `[Chờ chạy]` | `[ ]` |
| `TC-M5-11` | Fallback khi LLM lỗi mạng / timeout `15s` | Mock LLM throw timeout | Chạy unit test | Lead hợp lệ | `200`, `cheDo = QUY_TAC`, không văng lỗi | `[Chờ chạy]` | `[ ]` |
| `TC-M5-12` | Payload gửi LLM không lộ SĐT/email đầy đủ | Bắt biến prompt trong unit test | Gọi hàm `soanTin` | Lead có `sdt: 0905123456` | Prompt không chứa `"0905123456"` | `[Chờ chạy]` | `[ ]` |
