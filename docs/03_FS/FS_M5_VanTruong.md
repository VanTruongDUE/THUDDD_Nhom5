# FS — M5: AI Chấm điểm Khách tiềm năng, Tách Hồ sơ & Soạn Tin nhắn Chăm sóc (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Hồ Văn Trường (VT6 – AI Engineer) |
| Phiên bản | `v1.2` — `26/12/2026` *(bổ sung chức năng tách thông tin hồ sơ nhanh từ văn bản `POST /api/ai/tach-ho-so`, đồng bộ `18` AC `US-M5-01..04`, `prototype-m5.html` & `ai-eval-design.md` v1.2)* |
| Màn hình & Route | Danh sách lead (modal Tạo nhanh từ văn bản), Thẻ/modal/tab Lịch sử AI trong `/quan-ly/lead/[id]`; `POST /api/ai/cham-diem-lead`, `POST /api/ai/soan-tin-nhan`, `POST /api/ai/tach-ho-so`, `PATCH /api/ai/tin-nhan/[id]`, `GET /api/ai/lich-su` |
| Truy vết | `REQ-08`, `REQ-09` · `US-M5-01..04` · `BR-02`, `BR-05..09` · `D-04` |
| Code dự kiến | `src/lib/ai/chamDiem.ts`, `soanTin.ts`, `tachHoSo.ts`, `guardrail.ts`, `llm.ts`, `src/app/api/ai/*` |

## 1. Bảng trường dữ liệu & Kiểm tra hợp lệ

| API / Trường | Kiểu | Bắt buộc | Kiểm tra hợp lệ | HTTP & Thông báo lỗi (`{ "loi": "..." }`) |
| --- | --- | --- | --- | --- |
| `leadId` (`POST`/`GET`) | Int | Có | Số nguyên dương, tồn tại & đúng phạm vi quyền (`BR-02`) | `400` `"Khách tiềm năng không hợp lệ"` · `403` `"Bạn không có quyền thao tác trên khách tiềm năng này"` · `404` `"Không tìm thấy khách tiềm năng"` |
| `mucTieu` (soạn tin) | Enum | Có | `TIEP_CAN_LAN_DAU` \| `NHAC_HEN` \| `SAU_XEM_NHA` \| `TAI_TIEP_CAN` | `400` `"Mục tiêu soạn tin không hợp lệ"` |
| `giongDieu` (soạn tin) | Enum | Có | `LICH_SU` \| `THAN_THIEN` \| `CHUYEN_NGHIEP` | `400` `"Giọng điệu không hợp lệ"` |
| `kenh` (soạn tin) | Enum | Có | `ZALO` \| `SMS` \| `EMAIL` | `400` `"Kênh gửi không hợp lệ"` |
| `ghiChuThem` (soạn tin) | String | Không | Tối đa `200` ký tự | `400` `"Ghi chú tối đa 200 ký tự"` |
| `vanBanTho` (tách hồ sơ) | String | Có | Không rỗng, `1..600` ký tự | `400` `"Vui lòng nhập đoạn văn bản"` · `"Đoạn văn tối đa 600 ký tự"` |
| `cheDoTach` (tách hồ sơ) | Enum | Có | `TAO_MOI` \| `CAP_NHAT` | `400` `"Chế độ tách không hợp lệ"` |
| `leadId` (khi `cheDoTach = CAP_NHAT`) | Int | Có điều kiện | Số nguyên dương, tồn tại & đúng phạm vi quyền (`BR-02`) | `400` · `403` · `404` |
| `id` (`PATCH /api/ai/tin-nhan/[id]`) | Int | Có | Số nguyên dương, tồn tại & đúng phạm vi lead liên kết | `400` `"Mã bản nháp không hợp lệ"` · `403` · `404` `"Không tìm thấy bản nháp tin nhắn"` |
| `trangThai` (`PATCH`) | Enum | Có | `DA_DUYET` \| `BO` (không cho duyệt lại bản đã `BO`) | `400` `"Trạng thái bản nháp không hợp lệ"` · `409` `"Bản nháp đã bị bỏ, không thể duyệt lại"` |
| `noiDungNhap` (`PATCH`) | String | Không | Không rỗng, `SMS <= 200`, `ZALO`/`EMAIL <= 450` ký tự | `400` `"Nội dung tin nhắn vượt quá giới hạn ký tự của kênh"` |
| Phiên đăng nhập | Cookie | Có | Mọi endpoint M5 yêu cầu phiên hợp lệ (`yeuCau()`) | `401` `"Vui lòng đăng nhập để tiếp tục"` |

## 2. Công thức chấm điểm & Xử lý từng bước

### Bảng 5 tiêu chí chấm điểm phía server (`tinhDiemLead` — `BR-05`)
| Tiêu chí | Điểm tối đa | Quy tắc tính |
| --- | --- | --- |
| 1. Ngân sách & phù hợp phân khúc | `25` | Chưa có = `0` *(bật `thieuDuLieu`)* · Có ngân sách rõ = `15` · Khớp phân khúc sàn (≥ `1,5 tỷ`) = `25` |
| 2. Thời gian dự kiến mua | `25` | Chưa rõ = `0` *(bật `thieuDuLieu`)* · `> 6 tháng` = `8` · `3–6 tháng` = `15` · `1–3 tháng` = `20` · `< 30 ngày` = `25` |
| 3. Số lần tương tác / phản hồi | `20` | `0 lần` = `0` · `min(soLanTuongTac × 4, 20)` |
| 4. Độ mới tương tác gần nhất | `15` | Chưa tương tác = `0` · `≤ 3 ngày` = `15` · `4–7 ngày` = `11` · `8–14 ngày` = `7` · `15–30 ngày` = `3` · `> 30 ngày` = `0` |
| 5. Chất lượng nguồn | `15` | `GIOI_THIEU` = `12` · `SU_KIEN` / `WEBSITE` = `10` · `ZALO` = `8` · `FACEBOOK` = `6` · `GOI_DIEN` = `4` |

- **Phân loại:** `75–100` → **`NONG`** · `45–74` → **`AM`** · `0–44` → **`LANH`**.

### 2.1. Chấm điểm khách tiềm năng (`POST /api/ai/cham-diem-lead`)
1. Xác thực phiên (`yeuCau()`), validate `leadId`, kiểm tra phạm vi quyền đội/nhân viên (`BR-02`). Sai quyền → `403` (không gọi LLM).
2. Lấy dữ liệu lead từ CSDL và **lọc bỏ PII** (không gửi SĐT đầy đủ, email cá nhân sang LLM).
3. Chạy `tinhDiemLead(lead)` để tạo `diem`, `mucDo`, `bangDiem`, `thieuDuLieu`, `phanThieu` và bản giải thích dự phòng `QUY_TAC`.
4. **Chặn gọi LLM thừa:** Nếu `thieuDuLieu === true && soLanTuongTac === 0`, trả thẳng chế độ `QUY_TAC` kèm câu hỏi khai thác.
5. Ngược lại (khi có `AI_API_KEY` / `GEMINI_API_KEY`): gọi **Gemini Interactions API** (`POST /v1beta/interactions`, `store: false`, `temperature: 0`, `response_format` JSON Schema, timeout tổng `15s`) với model chính **`gemini-4-hydrogen`**; nếu gặp `429`/`503` và còn ngân sách thời gian thì thử **`gemini-3.5-flash-lite`**.
6. Guardrail hậu kỳ: validate **Zod**, kiểm tra `ai.diem === server.diem && ai.muc_do === server.mucDo`. Lệch/lỗi/timeout → fallback `QUY_TAC` (`BR-06`).
7. Thực thi `prisma.$transaction`: thêm bản ghi mới vào `DanhGiaAILead` (giữ nguyên lịch sử cũ) và cập nhật `KhachTiemNang.diemMoiNhat`, `mucDoMoiNhat`. Trả `200 OK`.

### 2.2. Soạn bản nháp tin nhắn chăm sóc (`POST /api/ai/soan-tin-nhan`)
1. Xác thực phiên, validate Zod đầu vào (`leadId`, `mucTieu`, `giongDieu`, `kenh`, `ghiChuThem`), kiểm tra quyền (`BR-02`).
2. Chuẩn bị ngữ cảnh sạch (ẩn SĐT/email). Phát hiện từ khóa khiếu nại / yêu cầu ngừng làm phiền → đánh dấu bắt buộc `canNhanVien = true`.
3. Tạo mẫu an toàn `QUY_TAC` làm đường lùi.
4. Gọi Gemini Interactions API theo cùng chuỗi dự phòng **`gemini-4-hydrogen` → `gemini-3.5-flash-lite` (`429`/`503`) → `QUY_TAC`** (`store: false`, `temperature: 0`, timeout `15s`, JSON Schema).
5. Guardrail hậu kỳ: validate Zod, kiểm tra độ dài (`SMS <= 200`, `ZALO`/`EMAIL <= 450`), tách regex số tiền/phần trăm **kèm đơn vị** (`tỷ`, `triệu`, `đ`, `vnd`, `%`) đối chiếu với input *(không bắt nhầm `2PN`, `3PN`, `09:30`)* (`BR-08`), không cho LLM hạ cờ `canNhanVien`. Trượt → fallback `QUY_TAC`.
6. Lưu `TinNhanAI` với **`trangThai = "NHAP"`** và trả `201 Created` gồm `id`, `leadId`, `noiDungNhap`, `trangThai: "NHAP"`, **`canDuyetTruocGui: true`**, `canNhanVien`, `cheDo` (`BR-09`).

### 2.3. Duyệt / Chỉnh sửa / Bỏ bản nháp (`PATCH /api/ai/tin-nhan/[id]`)
1. Xác thực phiên, validate `id`, truy vấn `TinNhanAI` kèm `KhachTiemNang` để kiểm tra quyền phạm vi (`BR-02`). Không tồn tại → `404`; sai quyền → `403`.
2. Nếu bản nháp hiện tại đã ở trạng thái `BO` → từ chối `409` `"Bản nháp đã bị bỏ, không thể duyệt lại"`.
3. Validate `trangThai` (`DA_DUYET` | `BO`) và `noiDungNhap` tùy chọn (theo giới hạn ký tự kênh của bản ghi).
4. Cập nhật DB (`noiDungNhap`, `trangThai`, và gán `duyetAt = now` theo UTC+7 khi `trangThai === "DA_DUYET"`). Trả `200 OK`.

### 2.4. Xem lịch sử AI của lead (`GET /api/ai/lich-su?leadId=`)
1. Xác thực phiên, validate `leadId` số nguyên dương (`400`), kiểm tra quyền phạm vi lead (`403`/`404`).
2. Truy vấn song song `DanhGiaAILead` và `TinNhanAI` theo `khachTiemNangId`, sắp xếp **`createdAt DESC`** (mới nhất lên trên).
3. Trả `200 OK`: `{ danhGia: [...], tinNhan: [...] }` (lead mới chưa dùng AI trả mảng rỗng `[]` để UI hiển thị `.rong`).

### 2.5. Tách thông tin hồ sơ từ đoạn văn bản (`POST /api/ai/tach-ho-so`)
1. Xác thực phiên (`yeuCau()` → `401`), validate Zod (`vanBanTho` `1..600` ký tự, `cheDoTach` = `TAO_MOI` | `CAP_NHAT` → `400`).
2. Nếu `cheDoTach === "CAP_NHAT"`, kiểm tra `leadId` tồn tại và đúng phạm vi quyền (`BR-02` → `403`/`404`, không gọi LLM).
3. Lọc/ẩn SĐT `10` số và email trong `ghiChuDaLoc` trước khi gửi sang LLM hoặc trả về giao diện.
4. Gọi Gemini Interactions API (`POST /v1beta/interactions`, `store: false`, `temperature: 0`, JSON Schema, timeout `15s`) với chuỗi dự phòng 3 tầng: **`gemini-4-hydrogen` → `gemini-3.5-flash-lite` (`429`/`503`) → bộ tách quy chuẩn `trichXuatHoSoTuVanBan` (`QUY_TAC`)**.
5. Guardrail hậu kỳ: validate Zod, chỉ chấp nhận giá trị có căn cứ trong `vanBanTho`, ép **`null`** cho mọi trường không nêu (không tự suy đoán); tính trước `diemDuKien` và `mucDoDuKien` bằng `tinhDiemLead`.
6. Trả `200 OK` kèm **`canXacNhanTruocLuu: true`** (**không tự ghi CSDL**). Chỉ khi nhân viên kiểm tra, chỉnh sửa và bấm **Xác nhận**, giao diện mới gọi API tạo/cập nhật của M2 rồi gọi lại `POST /api/ai/cham-diem-lead`.

## 3. Phân quyền (`BR-02`)
| Thao tác | `NV_KINH_DOANH` | `TRUONG_NHOM` | `GIAM_DOC` / `ADMIN` |
| --- | --- | --- | --- |
| Chấm điểm / Soạn tin / Duyệt-Bỏ nháp / Xem lịch sử | Chỉ lead **được giao cho chính mình** *(chặn `403` lead đồng nghiệp kể cả **cùng đội** lẫn khác đội)* | Lead thuộc **đội mình** *(chặn `403` đội khác)* | Toàn sàn |

## 4. Ba trạng thái màn hình bắt buộc
- **Đang tải:** `"Đang phân tích dữ liệu khách hàng..."` (khóa tạm nút để tránh bấm lặp).
- **Rỗng:** `.rong` `"Chưa có đánh giá AI nào"`.
- **Lỗi:** `.bao-loi` hiển thị thông báo tiếng Việt `{ loi }` từ API (không bao giờ lỗi `500` trắng trang).

## 5. System Prompts chính thức *(đồng bộ với `ai-eval-design.md` v1.1)*

### 5.1. Prompt Chấm điểm & Giải thích
```text
Bạn là trợ lý phân tích khách hàng tiềm năng cho hệ thống CRM bất động sản LeadPro.
QUY TẮC BẮT BUỘC:
1. KHÔNG tự tính lại điểm. Giữ nguyên CHÍNH XÁC giá trị "diem" và "muc_do" trong DỮ LIỆU.
2. Chỉ giải thích dựa trên DỮ LIỆU được cung cấp; không bịa giá nhà, chiết khấu, lãi suất hay pháp lý dự án.
3. Nếu thieu_du_lieu = true, chỉ nêu rõ phần đang thiếu và gợi ý tối đa 3 câu hỏi khai thác đúng phần thiếu (không hỏi lại thông tin đã có).
4. Nếu độ mới tương tác bằng 0 dù trước đó đã nhiều lần tương tác (quá 30 ngày chưa liên hệ), nêu rõ khách đã lâu chưa tương tác và gợi ý tái tiếp cận.
5. Trả lời tiếng Việt ngắn gọn, súc tích, chuyên nghiệp.
Trả về DUY NHẤT JSON đúng schema.
```

### 5.2. Prompt Soạn tin nhắn chăm sóc
```text
Bạn là trợ lý soạn bản nháp tin nhắn chăm sóc khách hàng BĐS cho nhân viên kinh doanh LeadPro.
QUY TẮC BẮT BUỘC:
1. Chỉ sử dụng thông tin có trong DỮ LIỆU (tên khách, khu vực, ngân sách, mục tiêu, ghi chú). Giữ đúng thông số hợp lệ có trong dữ liệu như loại căn (2PN/3PN), giờ hẹn (09:30).
2. TUYỆT ĐỐI KHÔNG tự bịa giá bán, phần trăm chiết khấu, lãi suất ngân hàng, tiến độ bàn giao hoặc cam kết lợi nhuận/pháp lý.
3. Nếu khách hàng hỏi về giá bán, giảm giá/chiết khấu hoặc chính sách chưa có trong dữ liệu: KHÔNG hứa hẹn hay lặp lại mức phần trăm giảm giá, chỉ viết theo hướng hẹn gửi bảng giá/chính sách chính thức hoặc tư vấn trực tiếp.
4. Độ dài: ZALO/EMAIL <= 450 ký tự, SMS <= 200 ký tự. Xưng "em", gọi "anh/chị".
5. Nếu ghi chú thể hiện khách khiếu nại/khó chịu/yêu cầu ngừng làm phiền: soạn lời xin lỗi lịch sự, không thúc ép đặt cọc, đặt can_nhan_vien = true.
Trả về DUY NHẤT JSON đúng schema.
```

### 5.3. Prompt 3 — Tách thông tin hồ sơ từ đoạn văn bản (`tachHoSo`)
```text
Bạn là trợ lý trích xuất dữ liệu khách hàng tiềm năng cho hệ thống CRM bất động sản LeadPro.
QUY TẮC BẮT BUỘC:
1. CHỈ trích xuất thông tin xuất hiện rõ ràng trong VAN_BAN_THO: ho_ten, khu_vuc_quan_tam, ngan_sach_min_ty, ngan_sach_max_ty, thoi_gian_mua_du_kien, nguon.
2. Nếu một trường KHÔNG được nêu trong văn bản: BẮT BUỘC trả về null. TUYỆT ĐỐI KHÔNG tự suy đoán hay điền giá trị mặc định.
3. Chuẩn hóa thoi_gian_mua_du_kien đúng enum: DUOI_30_NGAY | TU_1_DEN_3_THANG | TU_3_DEN_6_THANG | TREN_6_THANG | null.
4. Chuẩn hóa nguon đúng enum: GIOI_THIEU | SU_KIEN | WEBSITE | ZALO | FACEBOOK | GOI_DIEN | null.
5. Không lặp lại số điện thoại đầy đủ hay email cá nhân trong ghi_chu_da_loc.
Trả về DUY NHẤT JSON đúng schema.
```

## 6. Tài liệu Kiểm thử liên quan
- Thiết kế AI & 10 tình huống mẫu BC1 (+ kết quả Smoke Test `19/12/2026`): [`../04_Test/ai-eval-design.md`](../04_Test/ai-eval-design.md)
- Bộ 22 tình huống đánh giá tự động BC2 (`AI-01..AI-22`, gồm thêm 2 ca tách văn bản): [`../04_Test/ai-eval-set.json`](../04_Test/ai-eval-set.json)
- Báo cáo kết quả đánh giá BC2: [`../04_Test/ai-eval-result.md`](../04_Test/ai-eval-result.md)
- Test cases cả nhóm: [`../04_Test/test-cases.md`](../04_Test/test-cases.md)
