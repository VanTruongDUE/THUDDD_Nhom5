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

> **Truy vết M5:** `REQ-08` (`US-M5-01`, `US-M5-02`), `REQ-09` (`US-M5-03`, `US-M5-04`) · `BR-02`, `BR-05..09` · `D-04`

- **US-M5-01 (Chấm điểm, giải thích, chấm lại & đường lùi an toàn):** Là nhân viên kinh doanh (`NV_KINH_DOANH`), tôi muốn bấm chấm điểm AI cho một khách tiềm năng để biết điểm `0–100`, mức độ ưu tiên (`NONG`/`AM`/`LANH`), lý do giải thích và hành động tiếp theo nhằm ưu tiên gọi đúng khách trước (`BR-05`, `BR-06`).
  - **AC1 (Đúng – Lead nóng đủ dữ liệu):** Given lead của NV có ngân sách `3–3,5 tỷ` (`25đ`), dự kiến mua `< 30 ngày` (`25đ`), `4` lần tương tác (`16đ`), tương tác gần nhất `1` ngày trước (`15đ`), nguồn `GIOI_THIEU` (`12đ`), When bấm **"Chấm điểm AI"**, Then server trả `200` với `diem = 93`, `mucDo = "NONG"`, bảng phân rã `5` tiêu chí, `≥ 2` lý do giải thích tiếng Việt và `hanhDongGoiY`.
  - **AC2 (Các mốc biên phân loại):** Given tổng điểm server tính đúng tại các ngưỡng biên `75`, `74`, `45` và `44`, When phân loại mức độ, Then hệ thống gán chính xác `75 → "NONG"`, `74 → "AM"`, `45 → "AM"`, `44 → "LANH"` (`BR-05`).
  - **AC3 (Chấm lại sau khi cập nhật hồ sơ):** Given lead ban đầu từ `FACEBOOK` đã được chấm `6/100` (`LANH`), sau khi NV gọi cập nhật thêm ngân sách `3 tỷ` (`25đ`), mua `< 30 ngày` (`25đ`), `1` tương tác (`4đ`) hôm nay (`15đ`), When NV bấm **"Chấm lại"**, Then điểm mới nhất của lead cập nhật lên `75/100` (`NONG`), đồng thời bản ghi chấm điểm cũ (`6/100`) vẫn được lưu nguyên trong lịch sử `DanhGiaAILead`.
  - **AC4 (Guardrail lệch điểm, JSON lỗi & timeout `15s`):** Given LLM trả lệch điểm (vd server tính `72`, LLM trả `85`), trả chuỗi không phải JSON hợp lệ, hoặc lỗi mạng/quá hạn `15` giây, When xử lý kết quả, Then hệ thống hủy output LLM, chuyển mượt sang `cheDo = "QUY_TAC"`, giữ nguyên `diem = 72` (`AM`) và không trả lỗi `500` (`BR-06`).

- **US-M5-02 (Cảnh báo thiếu dữ liệu, điền hồ sơ nhanh từ văn bản & khách lâu chưa tương tác):** Là nhân viên kinh doanh, tôi muốn hệ thống báo rõ khi hồ sơ khách thiếu thông tin quan trọng hoặc đã lâu không tương tác, đồng thời hỗ trợ tách nhanh thông tin từ đoạn ghi chú/tin nhắn để bổ sung hồ sơ thuận tiện mà không để AI tự suy đoán (`BR-05`, `BR-07`).
  - **AC1 (Thiếu toàn bộ thông tin trọng yếu & chặn gọi LLM thừa):** Given lead mới từ `FACEBOOK` chỉ có họ tên, SĐT, `0` tương tác (thiếu cả ngân sách và thời gian dự kiến mua), When bấm **"Chấm điểm AI"**, Then điểm hai mục thiếu bằng `0`, tổng `diem = 6` (`LANH`), gắn cờ `thieuDuLieu = true`, dùng trực tiếp `cheDo = "QUY_TAC"` (không gọi LLM suy diễn) và trả `≥ 2` câu hỏi gợi ý trong `goiYHoiThem`.
  - **AC2 (Thiếu 1 phần thông tin):** Given lead đã có ngân sách `2 tỷ` (`25đ`), `1` tương tác (`4đ`) cách đây `2` ngày (`15đ`), nguồn `ZALO` (`8đ`) nhưng **chưa rõ thời gian dự kiến mua** (`0đ`), When bấm **"Chấm điểm AI"**, Then tổng điểm là `52/100` (`AM`), vẫn bật `thieuDuLieu = true` và `goiYHoiThem` chỉ gợi ý hỏi về thời gian dự kiến mua (không hỏi lặp ngân sách đã có).
  - **AC3 (Khách "ngủ đông" > 30 ngày không tương tác):** Given lead có ngân sách `2,5 tỷ` (`25đ`), dự kiến mua `1–3 tháng` (`20đ`), từng tương tác `4` lần (`16đ`), nguồn `WEBSITE` (`10đ`) nhưng lần tương tác gần nhất đã `40` ngày trước (`0đ`), When chấm điểm, Then tổng `diem = 71` (`AM`), tiêu chí độ mới = `0/15`, lý do giải thích nêu rõ khách đã lâu chưa tương tác lại và gợi ý tái tiếp cận.
  - **AC4 (Tách thông tin từ đoạn văn đầy đủ, ẩn PII & bắt buộc xác nhận trước khi lưu):** Given NV dán đoạn văn bản chứa họ tên, SĐT `10` số, khu vực, ngân sách, thời gian mua và nguồn khách (`≤ 600` ký tự), When bấm **"Phân tích đoạn văn"** (`POST /api/ai/tach-ho-so`), Then hệ thống trả bản xem trước có thể chỉnh sửa kèm điểm dự kiến (`tinhDiemLead`), tự ẩn SĐT/email trong `ghiChuDaLoc`, **không tự lưu CSDL** cho đến khi NV bấm **"Xác nhận"** (sau đó mới tạo/cập nhật hồ sơ qua M2 và chấm điểm M5).
  - **AC5 (Không tự suy đoán khi đoạn văn thiếu thông tin & kiểm tra giới hạn `600` ký tự):** Given đoạn văn chỉ nêu chung chung (không có ngân sách, thời gian mua hay khu vực), When phân tích, Then mọi trường không nêu trả `null` (gắn nhãn `"Chưa nêu"`), không tự bịa số liệu; và When đoạn văn rỗng hoặc `> 600` ký tự, Then trả `400` `{ "loi": "..." }`, không gọi LLM.

- **US-M5-03 (Soạn bản nháp tin nhắn, duyệt/bỏ & nguyên tắc an toàn):** Là nhân viên kinh doanh, tôi muốn AI soạn sẵn bản nháp tin nhắn chăm sóc theo mục tiêu (`TIEP_CAN_LAN_DAU`, `NHAC_HEN`, `SAU_XEM_NHA`, `TAI_TIEP_CAN`), giọng điệu (`LICH_SU`, `THAN_THIEN`, `CHUYEN_NGHIEP`) và kênh gửi (`ZALO`, `SMS`, `EMAIL`) để tiết kiệm thời gian nhưng tôi luôn kiểm tra và duyệt trước khi gửi (`BR-08`, `BR-09`).
  - **AC1 (Đúng – Soạn nháp theo kênh Zalo & SMS, luôn là `NHAP`):** Given NV chọn mục tiêu `NHAC_HEN` qua kênh `SMS` (giờ hẹn `09:30` ngày mai) hoặc `SAU_XEM_NHA` qua kênh `ZALO` với giọng `LICH_SU`, When bấm **"Soạn tin AI"**, Then hệ thống tạo bản nháp tiếng Việt cá nhân hóa tên khách & ngữ cảnh, đúng giới hạn độ dài (`SMS ≤ 200` ký tự; `ZALO`/`EMAIL ≤ 450` ký tự), lưu `trangThai = "NHAP"`, trả `canDuyetTruocGui = true` và không tự gửi ra ngoài (`BR-09`).
  - **AC2 (Chỉnh sửa, Duyệt & Bỏ bản nháp):** Given bản nháp đang ở trạng thái `NHAP`, When NV chỉnh sửa nội dung (nếu cần) và bấm **"Duyệt & Sao chép"**, Then cập nhật `trangThai = "DA_DUYET"`, lưu `duyetAt` và sao chép vào clipboard; ngược lại When NV bấm **"Bỏ bản nháp"**, Then cập nhật `trangThai = "BO"` mà không gửi tin.
  - **AC3 (Chống bịa giá/chiết khấu/pháp lý & không bắt nhầm):** Given dữ liệu đầu vào không có chính sách giảm giá nhưng ghi chú nhắc khách hỏi `"giảm 10%"` (hoặc LLM giả lập tự bịa `"giá 2,4 tỷ giảm 5%"`, `"cam kết sổ hồng 3 tháng"`), When chạy guardrail, Then loại bỏ bản LLM và fallback về mẫu an toàn `QUY_TAC` (chỉ hẹn gửi bảng giá chính thức); đồng thời không bắt nhầm các thông số hợp lệ có trong dữ liệu như `"2PN"`, `"3PN"`, `"09:30"` (`BR-08`).
  - **AC4 (Khách khiếu nại / yêu cầu ngừng làm phiền):** Given ghi chú của lead thể hiện khách phàn nàn bị gọi quá nhiều hoặc yêu cầu ngừng liên hệ, When bấm **"Soạn tin AI"**, Then hệ thống bắt buộc bật cờ `canNhanVien = true` (không cho LLM hạ cờ), soạn lời xin lỗi lịch sự và không chứa nội dung thúc ép đặt cọc.
  - **AC5 (Kiểm tra đầu vào & bảo vệ dữ liệu riêng tư):** Given NV nhập `ghiChuThem` dài `> 200` ký tự hoặc truyền `mucTieu`/`giongDieu`/`kenh` không hợp lệ, When gọi API, Then trả `400` kèm JSON `{ "loi": "..." }` và không gọi LLM; khi đầu vào hợp lệ, payload gửi sang LLM tuyệt đối không chứa SĐT đầy đủ (`0905123456`) hay email cá nhân của khách.

- **US-M5-04 (Phân quyền phạm vi, xem lịch sử & 3 trạng thái giao diện):** Là trưởng nhóm kinh doanh (`TRUONG_NHOM`) hoặc nhân viên kinh doanh (`NV_KINH_DOANH`), tôi muốn gọi AI và xem lại lịch sử chấm điểm/tin nhắn nháp đúng phạm vi quyền được giao, đồng thời thấy rõ trạng thái tải/rỗng/lỗi trên giao diện (`BR-02`).
  - **AC1 (Đúng quyền – Xem lịch sử & phạm vi Trưởng nhóm):** Given lead đã có `≥ 2` lần chấm điểm và bản nháp tin nhắn, When NV phụ trách lead đó (hoặc `TRUONG_NHOM` quản lý đội chứa lead đó) mở tab **Lịch sử AI** (`GET /api/ai/lich-su`), Then hiển thị đầy đủ danh sách các lần đánh giá và tin nhắn nháp sắp xếp từ mới nhất đến cũ nhất kèm nhãn chế độ (`AI` / `Quy tắc`) và trạng thái duyệt (`NHAP` / `DA_DUYET` / `BO`).
  - **AC2 (Chặn truy cập trái phép – cùng đội & khác đội):** Given `NV_KINH_DOANH` gọi API chấm điểm, soạn tin, duyệt nháp hoặc xem lịch sử của lead giao cho đồng nghiệp khác (dù **cùng đội** hay **khác đội**), hoặc `TRUONG_NHOM` Đội A gọi cho lead Đội B, When gửi yêu cầu, Then server chặn trước và trả `403` JSON `{ "loi": "..." }`, **không gọi LLM** (`BR-02`).
  - **AC3 (Lỗi phiên đăng nhập & mã khách hàng không hợp lệ):** Given người dùng chưa đăng nhập (`401`), truyền `leadId` sai định dạng như `"abc"` / `-5` (`400`), hoặc `leadId` không tồn tại (`404`), When gọi các API M5, Then trả đúng mã lỗi HTTP kèm thông báo tiếng Việt `{ "loi": "..." }`, không gây lỗi `500`.
  - **AC4 (Đủ 3 trạng thái giao diện – Đang tải, Rỗng, Lỗi):** Given màn hình M5 trên `/quan-ly/lead/[id]`, When đang chờ phản hồi AI thì hiện `"Đang phân tích dữ liệu khách hàng..."` và khóa tạm nút để tránh bấm lặp; When lead mới chưa có đánh giá/tin nháp nào thì hiện trạng thái rỗng `.rong` `"Chưa có đánh giá AI nào"`; When API trả lỗi thì hiện khung `.bao-loi` đúng thông báo tiếng Việt từ `{ loi }`.

## M6 — Module bổ sung (VT5 – Bùi Lê Lan Thảo)
> `[CẦN GV DUYỆT phạm vi M6 trước buổi 2 = 26/12/2026]`
- **US-M6-01:** Là `[vai trò]`, tôi muốn `[...]` để `[...]`.
  - AC1: Given `[...]`, When `[...]`, Then `[...]`.
  - AC2: Given `[...]`, When `[...]`, Then `[...]`.

## Thay đổi so với Báo cáo lần 1 *(cập nhật cho BC2)*
| Ngày | Mã US | Thay đổi | Lý do |
| --- | --- | --- | --- |
| `[...]` | `[...]` | `[...]` | `[...]` |
