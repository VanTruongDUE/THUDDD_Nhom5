# User Stories & Acceptance Criteria — Module M5 (AI) · LeadPro

- **Người viết:** Hồ Văn Trường (VT6 – AI Engineer)
- **Truy vết:** `REQ-08`, `REQ-09` · `BR-02`, `BR-05`..`BR-09`

## `US-M5-01` — Chấm điểm khách tiềm năng có giải thích
**Là** nhân viên kinh doanh (`NV_KINH_DOANH`), **tôi muốn** bấm chấm điểm AI cho một khách tiềm năng **để** biết điểm `0–100`, mức độ (`NONG/AM/LANH`) và lý do cụ thể nhằm ưu tiên gọi đúng khách trước.

- **AC1 (Đúng – Lead nóng):** Given lead có ngân sách `3–3,5 tỷ` (`25đ`), dự kiến mua `< 30 ngày` (`25đ`), `4` lần tương tác (`16đ`), tương tác gần nhất `1` ngày trước (`15đ`), nguồn `GIOI_THIEU` (`12đ`), When bấm **"Chấm điểm AI"**, Then hệ thống trả `diem = 93`, `mucDo = "NONG"`, bảng điểm chi tiết 5 tiêu chí, ≥ 2 lý do giải thích tiếng Việt và `hanhDongGoiY`.
- **AC2 (Biên điểm):** Given tổng điểm server tính đúng bằng `75` hoặc `45`, When phân loại mức độ, Then `75 → "NONG"`, `74 → "AM"`, `45 → "AM"`, `44 → "LANH"` (`BR-05`).
- **AC3 (Guardrail / Fallback):** Given LLM trả lệch điểm (vd server `72`, LLM trả `85`) hoặc API timeout sau `15s`, When xử lý phản hồi, Then hủy kết quả LLM, trả `cheDo = "QUY_TAC"` và giữ nguyên `diem = 72` (`BR-06`).

## `US-M5-02` — Cảnh báo thiếu dữ liệu thay vì AI đoán mò
**Là** nhân viên kinh doanh, **tôi muốn** hệ thống báo rõ khi lead thiếu thông tin quan trọng **để** tôi biết cần hỏi thêm gì thay vì tin vào dự đoán thiếu căn cứ.

- **AC1 (Thiếu ngân sách & thời gian mua):** Given lead chỉ có họ tên, SĐT và nguồn `FACEBOOK` (không có ngân sách, chưa xác định thời gian mua), When bấm **"Chấm điểm AI"**, Then điểm phần thiếu bằng `0`, `thieuDuLieu = true`, `mucDo = "LANH"` và trả danh sách `goiYHoiThem` (tối thiểu 2 câu hỏi khai thác).
- **AC2 (Chặn gọi LLM thừa):** Given dữ liệu đầu vào thiếu gần hết các trường chính (`thieuDuLieu = true` và `soLanTuongTac = 0`), When chạy chấm điểm, Then dùng trực tiếp `QUY_TAC` (tiết kiệm quota, tránh LLM suy diễn).

## `US-M5-03` — Soạn bản nháp tin nhắn chăm sóc có người duyệt
**Là** nhân viên kinh doanh, **tôi muốn** AI soạn sẵn bản nháp tin nhắn Zalo/SMS/Email theo mục tiêu và giọng điệu **để** rút ngắn thời gian chăm sóc nhưng tôi vẫn là người duyệt cuối cùng.

- **AC1 (Đúng – Soạn nháp):** Given chọn mục tiêu `SAU_XEM_NHA`, giọng điệu `LICH_SU`, kênh `ZALO`, When bấm **"Soạn tin AI"**, Then tạo bản nháp tiếng Việt ≤ `450` ký tự (SMS ≤ `200` ký tự), cá nhân hóa tên khách & khu vực quan tâm, lưu `trangThai = "NHAP"` và `canDuyetTruocGui = true` (`BR-09`).
- **AC2 (Chống bịa giá / chiết khấu):** Given LLM trả nội dung có con số `"giảm 8%"` hoặc `"giá 2,1 tỷ"` không xuất hiện trong dữ liệu đầu vào, When chạy guardrail, Then loại bỏ bản LLM và fallback về mẫu an toàn `QUY_TAC` (`BR-08`).
- **AC3 (Duyệt bản nháp):** Given bản nháp ở trạng thái `NHAP`, When nhân viên chỉnh sửa (nếu cần) và bấm **"Duyệt & Sao chép"**, Then cập nhật `trangThai = "DA_DUYET"`, lưu `duyetAt` và copy vào clipboard.

## `US-M5-04` — Phân quyền truy cập AI & Xem lịch sử
**Là** trưởng nhóm hoặc nhân viên kinh doanh, **tôi muốn** xem lại lịch sử các lần chấm điểm & tin nhắn nháp của khách trong phạm vi quyền mình **để** theo dõi tiến triển chăm sóc và ngăn truy cập trái phép.

- **AC1 (Sai quyền – 403):** Given NV thuộc Đội A gọi `POST /api/ai/cham-diem-lead` hoặc `POST /api/ai/soan-tin-nhan` với `leadId` của Đội B, When gửi request, Then trả HTTP `403` `{"loi": "Bạn không có quyền thao tác trên khách tiềm năng này"}` và **không gọi LLM** (`BR-02`).
- **AC2 (ID không hợp lệ):** Given `leadId = "abc"` hoặc `leadId = -5`, When gọi API, Then trả HTTP `400`/`404`, không gây lỗi `500`.
- **AC3 (Lịch sử rỗng):** Given lead mới chưa từng chấm điểm hay soạn tin AI, When mở tab Lịch sử AI, Then hiển thị trạng thái rỗng `"Chưa có đánh giá AI nào"` (`.rong`).
