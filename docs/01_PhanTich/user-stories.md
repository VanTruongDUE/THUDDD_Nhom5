# User Stories & Acceptance Criteria — LeadPro (`M1–M6`)

- **Điều phối:** Nguyễn Diệu Minh (VT2 – BA) · **Mỗi thành viên tự hoàn thiện 2–4 User Stories cho module của mình.**

## M1 — Người dùng, phân quyền, đội kinh doanh (VT1 – Nguyễn Thị Trà Mi)
- **US-M1-01:** Là nhân viên kinh doanh, tôi muốn đăng nhập vào LeadPro để chỉ thấy danh sách khách và cơ hội đúng phạm vi quyền của mình (`BR-02`).
  - AC1: Given tài khoản hợp lệ, When đăng nhập thành công, Then chuyển vào trang làm việc theo đúng vai trò.
  - AC2: Given nhập sai email hoặc mật khẩu, When bấm Đăng nhập, Then báo `401` chung `"Email hoặc mật khẩu không đúng"`.
- *(Trà Mi bổ sung `US-M1-02..03`: quản lý tài khoản, quản lý đội kinh doanh.)*

## M2 — Khách tiềm năng và nguồn (VT2 – Nguyễn Diệu Minh)
- **US-M2-01:** Là NVKD, tôi muốn thêm khách tiềm năng mới gắn với nguồn cụ thể và được cảnh báo trùng SĐT để không tranh khách với đồng nghiệp (`BR-01`, `BR-03`).
  - AC1: Given SĐT `0905123456` chưa có, When điền đủ thông tin và lưu, Then tạo lead mới ở trạng thái `MOI`.
  - AC2: Given SĐT `0905123456` đã tồn tại, When bấm lưu, Then từ chối `409` `"Số điện thoại đã tồn tại"`.
- *(Diệu Minh bổ sung `US-M2-02..03`: lọc/tìm kiếm, chuyển trạng thái chăm sóc.)*

## M3 — Cơ hội bán hàng và lịch hẹn (VT3 – Nguyễn Thị Yến Nhi)
- **US-M3-01:** Là NVKD, tôi muốn chuyển lead có nhu cầu thành cơ hội bán hàng và đặt lịch hẹn xem nhà để không bỏ lỡ khách (`BR-04`).
  - AC1: Given lead đang ở `CO_NHU_CAU`, When tạo cơ hội mới, Then lead chuyển `DA_CHUYEN_CO_HOI` và cơ hội ở `TIEP_CAN`.
  - AC2: Given đặt lịch hẹn trong quá khứ, When bấm lưu, Then báo lỗi không hợp lệ.
- *(Yến Nhi bổ sung `US-M3-02..03`: cập nhật pipeline cơ hội, quản lý danh sách lịch hẹn.)*

## M4 — Báo cáo KPI nhân viên (VT4 – Nguyễn Thị Huỳnh Như)
- **US-M4-01:** Là giám đốc/trưởng nhóm, tôi muốn xem báo cáo KPI theo nhân viên và nguồn khách trong khoảng ngày chọn trước để đánh giá hiệu suất đội kinh doanh (`BR-02`, `BR-10`).
  - AC1: Given chọn khoảng 30 ngày hợp lệ, When xem báo cáo, Then hiển thị số lead, số cơ hội, số deal chốt và tỉ lệ chuyển đổi đúng phạm vi đội.
  - AC2: Given chọn khoảng 120 ngày (> 92), When tải báo cáo, Then báo `400`.
- *(Huỳnh Như bổ sung `US-M4-02..03`: so sánh đội kinh doanh, lọc theo nguồn.)*

## M5 — AI chấm điểm khách tiềm năng & soạn tin nhắn chăm sóc (VT6 – Hồ Văn Trường)
*(Chi tiết đầy đủ xem tại [`workspace/VanTruong_AI_Engineer/02_UserStories_M5_LeadPro.md`](../../workspace/VanTruong_AI_Engineer/02_UserStories_M5_LeadPro.md).)*

- **US-M5-01:** Là NVKD, tôi muốn bấm chấm điểm AI cho một khách tiềm năng để biết điểm `0–100`, mức độ (`NONG/AM/LANH`) và lý do giải thích cụ thể (`BR-05`, `BR-06`).
  - AC1: Given lead có ngân sách 3 tỷ (phù hợp phân khúc 2–4 tỷ), mua trong 30 ngày, 4 lần tương tác (gần nhất hôm qua), nguồn `GIOI_THIEU`, When bấm "Chấm điểm AI", Then server trả `93/100` (`NONG`), ≥ 2 lý do rõ ràng và `hanhDongGoiY`.
  - AC2: Given LLM lỗi mạng/timeout 15s hoặc trả sai điểm (vd `80` khác `93`), When chấm điểm, Then hệ thống fallback về `QUY_TAC` và vẫn giữ điểm `93/100`.
- **US-M5-02:** Là NVKD, tôi muốn biết khi nào dữ liệu lead còn thiếu thông tin quan trọng để đặt câu hỏi khai thác đúng thay vì AI tự đoán (`BR-07`).
  - AC1: Given lead chỉ có tên, SĐT và nguồn `FACEBOOK` (chưa có ngân sách/thời gian mua), When chấm điểm, Then `diem < 45` (`LANH`), `thieuDuLieu = true` và hiện gợi ý câu hỏi cần hỏi.
- **US-M5-03:** Là NVKD, tôi muốn AI soạn sẵn bản nháp tin nhắn chăm sóc theo mục tiêu và giọng điệu (`THIET_LAP`, `NHAC_HEN`, `SAU_XEM_NHA`, `TAI_TIEP_CAN`) để tiết kiệm thời gian nhưng tôi vẫn duyệt trước khi gửi (`BR-08`, `BR-09`).
  - AC1: Given chọn mục tiêu `SAU_XEM_NHA` và giọng điệu `LICH_SU`, When bấm "Soạn tin AI", Then tạo bản nháp tiếng Việt ≤ 450 ký tự có tên khách, trạng thái `NHAP`, `canDuyetTruocGui = true`.
  - AC2: Given LLM tự bịa chiết khấu `"giảm 10%"` không có trong dữ liệu đầu vào, When chạy guardrail, Then hủy bản LLM và fallback về mẫu an toàn `QUY_TAC`.
- **US-M5-04:** Là trưởng nhóm / NVKD, tôi muốn chỉ gọi AI cho lead thuộc phạm vi quyền của mình và xem lại lịch sử chấm điểm/nháp tin (`BR-02`).
  - AC1: Given NV đội A gọi `POST /api/ai/cham-diem-lead` với `leadId` của đội B, When gửi yêu cầu, Then trả `403` và không gọi LLM.

## M6 — Module bổ sung (VT5 – Bùi Lê Lan Thảo)
> `[CẦN GV DUYỆT phạm vi M6 trước buổi 2 = 26/12/2026]`
- **US-M6-01:** Là `[vai trò]`, tôi muốn `[...]` để `[...]`.
  - AC1: Given `[...]`, When `[...]`, Then `[...]`.
  - AC2: Given `[...]`, When `[...]`, Then `[...]`.

## Thay đổi so với Báo cáo lần 1 *(cập nhật cho BC2)*
| Ngày | Mã US | Thay đổi | Lý do |
| --- | --- | --- | --- |
| `[...]` | `[...]` | `[...]` | `[...]` |
