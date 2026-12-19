# FS — M5: AI Chấm điểm Khách tiềm năng & Soạn Tin nhắn Chăm sóc (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Hồ Văn Trường (VT6 – AI Engineer) |
| Phiên bản | v1.0 – `19/12/2026` |
| Màn hình & Route | Thẻ & modal AI trong `/quan-ly/lead/[id]`; `POST /api/ai/cham-diem-lead`, `POST /api/ai/soan-tin-nhan`, `PATCH /api/ai/tin-nhan/[id]`, `GET /api/ai/lich-su` |
| Truy vết | `REQ-08`, `REQ-09`; `US-M5-01..04`; `BR-02`, `BR-05..09`; `D-04` |
| Code dự kiến | `src/lib/ai/chamDiem.ts`, `soanTin.ts`, `guardrail.ts`, `llm.ts`, `src/app/api/ai/*` |

## 1. Bảng trường dữ liệu & Kiểm tra hợp lệ

| API / Trường | Kiểu | Bắt buộc | Kiểm tra hợp lệ | Thông báo lỗi (`{ "loi": "..." }`) |
| --- | --- | --- | --- | --- |
| `leadId` | Int | Có | Số nguyên dương, tồn tại & thuộc phạm vi quyền | `"Khách tiềm năng không hợp lệ"` / `404` / `403` |
| `mucTieu` | Enum | Có (soạn tin) | `TIEP_CAN_LAN_DAU` \| `NHAC_HEN` \| `SAU_XEM_NHA` \| `TAI_TIEP_CAN` | `"Mục tiêu soạn tin không hợp lệ"` |
| `giongDieu` | Enum | Có (soạn tin) | `LICH_SU` \| `THAN_THIEN` \| `CHUYEN_NGHIEP` | `"Giọng điệu không hợp lệ"` |
| `kenh` | Enum | Có (soạn tin) | `ZALO` \| `SMS` \| `EMAIL` | `"Kênh gửi không hợp lệ"` |
| `ghiChuThem` | String | Không | Tối đa `200` ký tự | `"Ghi chú tối đa 200 ký tự"` |
| `trangThai` (PATCH nháp) | Enum | Có (duyệt) | `DA_DUYET` \| `BO` | `"Trạng thái bản nháp không hợp lệ"` |

## 2. Xử lý từng bước
### 2.1. Chấm điểm khách tiềm năng (`POST /api/ai/cham-diem-lead`)
1. Xác thực phiên (`yeuCau`), kiểm tra phạm vi quyền đội/nhân viên (`BR-02`). Sai quyền → `403` (không gọi LLM).
2. Lấy dữ liệu lead từ CSDL (không gửi SĐT/email đầy đủ sang LLM).
3. Chạy `tinhDiemLead(lead)` (`BR-05`):
   - Ngân sách (`0–25`) + Thời gian mua (`0–25`) + Tương tác (`0–20`) + Độ mới (`0–15`) + Nguồn (`0–15`).
   - `75–100` → `NONG`; `45–74` → `AM`; `0–44` → `LANH`.
   - Gắn `thieuDuLieu = true` nếu thiếu ngân sách hoặc thời gian mua (`BR-07`).
4. Nếu có `AI_API_KEY` và dữ liệu đủ để diễn đạt: gọi Gemini (`gemini-4-hydrogen`, `temperature: 0`, timeout `15s`, JSON).
5. Guardrail hậu kỳ: validate Zod, kiểm tra `ai.diem === server.diem && ai.muc_do === server.mucDo`. Sai/timeout → fallback `QUY_TAC` (`BR-06`).
6. Lưu bản ghi `DanhGiaAILead` và cập nhật `KhachTiemNang.diemMoiNhat`, `mucDoMoiNhat` trong `prisma.$transaction`.

### 2.2. Soạn bản nháp tin nhắn chăm sóc (`POST /api/ai/soan-tin-nhan`)
1. Xác thực phiên & quyền truy cập lead (`BR-02`).
2. Chuẩn bị ngữ cảnh an toàn (bỏ SĐT/email thật). Phát hiện từ khóa khiếu nại/ngừng liên hệ → ép `canNhanVien = true`.
3. Tạo mẫu an toàn `QUY_TAC` làm phương án dự phòng.
4. Nếu có `AI_API_KEY`: gọi Gemini (`gemini-4-hydrogen`, `temperature: 0`, timeout `15s`, JSON).
5. Guardrail: kiểm tra độ dài (`SMS <= 200`, `ZALO/EMAIL <= 450`), quét số tiền/`%` lạ ngoài dữ liệu đầu vào (`BR-08`), không cho hạ cờ `canNhanVien`. Lỗi → fallback `QUY_TAC`.
6. Lưu `TinNhanAI` với **`trangThai = "NHAP"`** và trả **`canDuyetTruocGui: true`** (`BR-09`).

## 3. Phân quyền
| Thao tác | `NV_KINH_DOANH` | `TRUONG_NHOM` | `GIAM_DOC` / `ADMIN` |
| --- | --- | --- | --- |
| Chấm điểm / Soạn tin / Duyệt nháp / Xem lịch sử | Lead được giao cho mình | Lead thuộc đội mình | Toàn sàn |

## 4. Ba trạng thái màn hình bắt buộc
- **Đang tải:** `"Đang phân tích dữ liệu khách hàng..."`
- **Rỗng:** `.rong` `"Chưa có đánh giá AI nào"`
- **Lỗi:** `.bao-loi` hiển thị thông báo tiếng Việt `{ loi }` từ API.

## 5. Tài liệu chi tiết & Kiểm thử
- Chi tiết kiến trúc & prompt: [`../../workspace/VanTruong_AI_Engineer/03_ThietKe_AI_M5_LeadPro.md`](../../workspace/VanTruong_AI_Engineer/03_ThietKe_AI_M5_LeadPro.md)
- Bộ đánh giá: [`../04_Test/ai-eval-design.md`](../04_Test/ai-eval-design.md) & [`../04_Test/ai-eval-set.json`](../04_Test/ai-eval-set.json) (20 tình huống)
- 12 Test Cases: [`../../workspace/VanTruong_AI_Engineer/05_TestCases_M5_LeadPro.md`](../../workspace/VanTruong_AI_Engineer/05_TestCases_M5_LeadPro.md)
