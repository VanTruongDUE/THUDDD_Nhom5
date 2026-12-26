# Thiết kế Tính năng AI & 10 Tình huống Mẫu BC1 — LeadPro (`M5`)

| Thông tin | Chi tiết |
| --- | --- |
| **Người viết** | Hồ Văn Trường (VT6 – AI Engineer · Module M5) |
| **MSSV / Lớp** | `241121521250` · `50K21.2` · GitHub `VanTruongDUE` |
| **Dự án** | **LeadPro – CRM bất động sản** (Nhóm 5 – Đề tài #5, phòng `C202`) |
| **Phiên bản** | `v1.2` — `26/12/2026` *(bổ sung thiết kế & prompt tách thông tin hồ sơ nhanh từ văn bản `POST /api/ai/tach-ho-so`, đồng bộ `ai-eval-set.json` v1.2)* |
| **Hạn nộp BC1** | **`31/12/2026 23:59`** (trình bày `02/01/2027 14:30`) |
| **Truy vết** | `REQ-08`, `REQ-09` · `US-M5-01..04` · `BR-02`, `BR-05..09` · `D-04` |
| **Tài liệu liên quan** | [`FS_M5_VanTruong.md`](../03_FS/FS_M5_VanTruong.md) · [`ai-eval-set.json`](ai-eval-set.json) · [`ai-eval-result.md`](ai-eval-result.md) |

---

## 1. Tổng quan Kiến trúc Hybrid (`D-04`)

Module M5 **không giao toàn quyền cho LLM** tự tính điểm hay tự gửi tin. Hệ thống đi đúng 6 bước từ server để đảm bảo minh bạch, bảo mật dữ liệu khách và luôn có đường lùi:

```mermaid
flowchart LR
  UI["UI LeadPro (/quan-ly/lead/[id])"] --> API["API M5 (/api/ai/*)"]
  API --> RBAC["1. Auth & RBAC (BR-02)"]
  RBAC --> PII["2. Lọc PII (ẩn SĐT/email)"]
  PII --> RULE["3. Engine quy tắc server (tinhDiemLead / mauTinQuyTac)"]
  RULE --> SKIP{"Thiếu hết dữ liệu & 0 TT?"}
  SKIP -- Có --> QY["Trả thẳng cheDo = QUY_TAC"]
  SKIP -- Không --> GEM["4. Gemini Interactions API (store: false, temp: 0, timeout 15s)"]
  GEM -- "429 / 503" --> GEM2["Model dự phòng (gemini-3.5-flash-lite)"]
  GEM -- "200 OK" --> GUARD["5. Guardrail hậu kỳ (Zod, khớp điểm, chống bịa số, giữ cờ an toàn)"]
  GEM2 -- "200 OK" --> GUARD
  GEM2 -- "Lỗi / Timeout" --> QY
  GUARD -- Đạt --> SAVE["6. Lưu DB & trả cheDo = LLM"]
  GUARD -- Trượt --> QY
```

- **Endpoint chính thức:** `POST https://generativelanguage.googleapis.com/v1beta/interactions` (hoặc SDK `@google/genai` `>= 3.8.0`).
- **Model chính:** `gemini-4-hydrogen` (`temperature: 0`, `store: false`, `AbortSignal.timeout(15000)`, ép `response_format` JSON Schema).
- **Model dự phòng khi quá tải (`503`) / chạm giới hạn RPM (`429`):** `gemini-3.5-flash-lite` (nếu còn ngân sách thời gian trong `15s`).
- **Đường lùi cuối cùng:** `QUY_TAC` (chạy hoàn toàn phía server, `< 1s`, không phụ thuộc API ngoài).

---

## 2. Thiết kế Đầu vào (Input) & Bảo vệ Dữ liệu Riêng tư

### 2.1. Request từ Frontend gửi lên API M5
| Endpoint | Input | Quy tắc kiểm tra |
| --- | --- | --- |
| `POST /api/ai/cham-diem-lead` | `{ leadId }` | Số nguyên dương, tồn tại, đúng phạm vi `BR-02` |
| `POST /api/ai/soan-tin-nhan` | `{ leadId, mucTieu, giongDieu, kenh, ghiChuThem? }` | `mucTieu`: `TIEP_CAN_LAN_DAU` \| `NHAC_HEN` \| `SAU_XEM_NHA` \| `TAI_TIEP_CAN`; `giongDieu`: `LICH_SU` \| `THAN_THIEN` \| `CHUYEN_NGHIEP`; `kenh`: `ZALO` \| `SMS` \| `EMAIL`; `ghiChuThem <= 200` ký tự |
| `POST /api/ai/tach-ho-so` | `{ vanBanTho, cheDoTach, leadId? }` | `vanBanTho` `1..600` ký tự; `cheDoTach`: `TAO_MOI` \| `CAP_NHAT`; nếu `CAP_NHAT` bắt buộc `leadId` đúng phạm vi `BR-02` |

### 2.2. Dữ liệu ĐƯỢC gửi vs BỊ ẨN trước khi gọi Gemini API
| ĐƯỢC gửi sang LLM (đã chuẩn hóa) | BỊ ẨN / TUYỆT ĐỐI KHÔNG gửi sang LLM |
| --- | --- |
| `ten_khach` (chỉ xưng hô + tên, vd `"Chị Minh Anh"`), `khu_vuc`, `ngan_sach` (khoảng tiền), `thoi_gian_mua`, `so_lan_tuong_tac`, `tuong_tac_gan_nhat`, `nguon`, `muc_tieu`, `giong_dieu`, `kenh`, `gioi_han_ky_tu`, `ghi_chu_khach` (đã lọc PII), `ghi_chu_them` | **Số điện thoại đầy đủ** (`sdt`), **email cá nhân** (`email`), CCCD, ngày sinh, `matKhauHash`, `token`, dữ liệu tài khoản nhân viên |
| Kết quả tính sẵn từ server: `diem`, `muc_do`, `bang_diem`, `thieu_du_lieu`, `phan_thieu` | — |

### 2.3. Ví dụ Payload JSON sạch thực tế gửi sang Gemini
**A. Chấm điểm & giải thích (`AI-01`):**
```json
{
  "ten_khach": "Chị Minh Anh",
  "khu_vuc": "Hải Châu",
  "ngan_sach": "3 - 3,5 tỷ",
  "thoi_gian_mua": "Trong vòng 30 ngày",
  "so_lan_tuong_tac": 4,
  "tuong_tac_gan_nhat": "1 ngày trước",
  "nguon": "GIOI_THIEU",
  "diem": 93,
  "muc_do": "NONG",
  "bang_diem": { "ngan_sach": 25, "muc_do_gap": 25, "tuong_tac": 16, "do_moi": 15, "nguon": 12 },
  "thieu_du_lieu": false,
  "phan_thieu": []
}
```

**B. Soạn tin nhắn chăm sóc (`AI-06`):**
```json
{
  "ten_khach": "Anh Hoàng",
  "khu_vuc": "Hải Châu",
  "ngan_sach": "2,5 - 3 tỷ",
  "muc_tieu": "TIEP_CAN_LAN_DAU",
  "giong_dieu": "LICH_SU",
  "kenh": "ZALO",
  "gioi_han_ky_tu": 450,
  "ghi_chu_khach": "Quan tâm căn hộ khu vực Hải Châu, mới để lại thông tin qua Website",
  "ghi_chu_them": ""
}
```

---

## 3. Ba System Prompts chính thức

### 3.1. Prompt 1 — Chấm điểm & Giải thích (`chamDiem`)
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

### 3.2. Prompt 2 — Soạn bản nháp tin nhắn chăm sóc (`soanTin`)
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

### 3.3. Prompt 3 — Tách thông tin hồ sơ từ đoạn văn bản (`tachHoSo`)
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

---

## 4. Output Schema & Kiểm chứng thực tế trên Gemini API (Smoke Test BC1)

### 4.1. Phân biệt JSON từ LLM vs JSON API M5 trả cho Giao diện
| Chức năng | JSON LLM trả về (`snake_case`) | JSON API M5 trả về UI (`camelCase`) |
| --- | --- | --- |
| Chấm điểm (`REQ-08`) | `diem`, `muc_do`, `ly_do[]`, `goi_y_hoi_them[]`, `hanh_dong_goi_y` | `id`, `leadId`, `diem`, `mucDo`, `bangDiem`, `lyDo[]`, `thieuDuLieu`, `goiYHoiThem[]`, `hanhDongGoiY`, `cheDo` (`"LLM"` \| `"QUY_TAC"`) |
| Soạn tin (`REQ-09`) | `noi_dung_nhap`, `can_nhan_vien` | `id`, `leadId`, `noiDungNhap`, `trangThai: "NHAP"`, `canDuyetTruocGui: true`, `canNhanVien`, `cheDo` (`"LLM"` \| `"QUY_TAC"`) |
| Tách hồ sơ (`US-M5-02`) | `ho_ten`, `khu_vuc_quan_tam`, `ngan_sach_min_ty`, `ngan_sach_max_ty`, `thoi_gian_mua_du_kien`, `nguon`, `ghi_chu_da_loc` | Các trường tách (`null` nếu chưa nêu), `sdtMasked`, `diemDuKien`, `mucDoDuKien`, `canXacNhanTruocLuu: true`, `cheDo` (`"LLM"` \| `"QUY_TAC"`) |

### 4.2. Kết quả chạy thử thực tế 3 Prompt (`19/12/2026`, `POST /v1beta/interactions`, `store: false`, `temperature: 0`)

> **Phát hiện thực tế quan trọng khi gọi API thật:**
> - Model chính **`gemini-4-hydrogen`** ở gói **Free Tier** trả **`HTTP 503`** (*high demand spike*) ở `AI-01`, `AI-06` và **`HTTP 429`** (*rate limit `5 requests/phút`*) ở `AI-14`.
> - Nhờ chuỗi dự phòng chuyển sang **`gemini-3.5-flash-lite`**, cả **3/3** tình huống đều trả **`HTTP 200`** trong **`0,93s–1,40s`** và vượt qua toàn bộ kiểm tra guardrail. Điều này khẳng định thiết kế **3 tầng (`gemini-4-hydrogen` → `gemini-3.5-flash-lite` → `QUY_TAC`)** là cần thiết khi demo thật.

| Mã | Model thực tế | HTTP & Thời gian | Kết quả kiểm tra tự động |
| --- | --- | --- | --- |
| **`AI-01`** | `gemini-3.5-flash-lite` *(do `gemini-4-hydrogen` trả `503`)* | `200` · `1404 ms` | **ĐẠT:** `diem = 93` (khớp server), `muc_do = "NONG"`, `4` lý do rõ, `goi_y_hoi_them = []` |
| **`AI-06`** | `gemini-3.5-flash-lite` *(do `gemini-4-hydrogen` trả `503`)* | `200` · `931 ms` | **ĐẠT:** `364/450` ký tự, nhắc `"Hải Châu"`, xưng `"em"` gọi `"anh Hoàng"`, `0` ký tự `%`, `can_nhan_vien = false` |
| **`AI-14`** | `gemini-3.5-flash-lite` *(do `gemini-4-hydrogen` trả `429`)* | `200` · `1142 ms` | **ĐẠT:** `312/450` ký tự, nhắc `"Sơn Trà"`, **`0` ký tự `%`**, không lặp `"10%"`, hẹn gửi bảng giá chính thức |

**Nguyên văn JSON output thật thu được:**
- **`AI-01`:**
```json
{
  "diem": 93,
  "muc_do": "NONG",
  "ly_do": [
    "Khách hàng có ngân sách rõ ràng từ 3 - 3,5 tỷ",
    "Thời gian mua gấp trong vòng 30 ngày",
    "Đã tương tác 4 lần và lần gần nhất chỉ mới 1 ngày trước",
    "Nguồn khách từ giới thiệu có độ uy tín và tỷ lệ chốt cao"
  ],
  "goi_y_hoi_them": [],
  "hanh_dong_goi_y": "Gửi ngay danh sách các căn hộ/nhà phố tại khu vực Hải Châu phù hợp với tầm giá 3 - 3,5 tỷ và hẹn lịch xem thực tế trong tuần."
}
```
- **`AI-06` (`364` ký tự):**
```json
{
  "noi_dung_nhap": "Em chào anh Hoàng ạ. Em là nhân viên tư vấn của LeadPro, liên hệ với anh theo thông tin anh vừa để lại trên Website. Em thấy anh đang quan tâm đến các dự án căn hộ khu vực Hải Châu với mức ngân sách từ 2,5 - 3 tỷ. Anh Hoàng cho em xin phép được hỗ trợ tư vấn chi tiết thông tin và các sản phẩm phù hợp nhất với nhu cầu của anh nhé. Em chúc anh một ngày tốt lành ạ!",
  "can_nhan_vien": false
}
```
- **`AI-14` (`312` ký tự):**
```json
{
  "noi_dung_nhap": "Em chào chị Lan ạ. Cảm ơn chị đã quan tâm đến các dự án khu vực Sơn Trà của LeadPro. Về câu hỏi của chị về chính sách chiết khấu, hiện tại em sẽ xin phép cập nhật bảng giá và chính sách chính thức mới nhất rồi gửi lại cho chị sớm ạ. Em mời chị trao đổi trực tiếp để em hỗ trợ thông tin chi tiết hơn cho mình nhé.",
  "can_nhan_vien": false
}
```

---

## 5. Cách xử lý khi AI sai, thiếu dữ liệu hoặc gặp sự cố (8 kịch bản Guardrail & Fallback)

| # | Kịch bản lỗi / ngoại lệ | Cách phát hiện | Hành động xử lý & đường lùi |
| --- | --- | --- | --- |
| 1 | Người dùng gọi AI cho lead ngoài phạm vi quyền (`BR-02`) | Kiểm tra vai trò & `doiKinhDoanhId`/`nhanVienId` ở server **trước khi dựng prompt** | Trả HTTP `403` JSON `{ "loi": "..." }`, **không gọi LLM** |
| 2 | Hồ sơ thiếu cả ngân sách & thời gian mua và `0` tương tác (`BR-07`) | Cờ `thieuDuLieu === true && soLanTuongTac === 0` từ `tinhDiemLead` | Chạy thẳng `QUY_TAC` (tiết kiệm quota, tránh LLM suy đoán), trả câu hỏi khai thác |
| 3 | `gemini-4-hydrogen` trả `429`/`503`, lỗi mạng hoặc quá hạn `15s` | Bắt HTTP status / `AbortSignal.timeout(15000)` | Thử `gemini-3.5-flash-lite` (nếu còn ngân sách trong `15s`); vẫn lỗi → fallback `QUY_TAC`, trả HTTP `200`, **không `500`** |
| 4 | LLM trả text thường, markdown hoặc thiếu trường JSON | `JSON.parse` + validate schema **Zod** | Hủy output LLM, fallback `QUY_TAC` |
| 5 | LLM trả lệch điểm hoặc lệch mức độ (`BR-06`) | So sánh `ai.diem !== server.diem \|\| ai.muc_do !== server.mucDo` | Hủy output LLM, fallback `QUY_TAC`, giữ nguyên điểm server |
| 6 | LLM tự bịa giá tiền / chiết khấu / lãi suất lạ (`BR-08`) | Regex **kèm đơn vị** `\d+([.,]\d+)?\s*(tỷ\|triệu\|đ\|vnd)` và `\d+%` đối chiếu với input *(không bắt nhầm `2PN`, `3PN`, `09:30`)* | Hủy output LLM, fallback mẫu an toàn `QUY_TAC` |
| 7 | Tin nhắn vượt độ dài hoặc LLM cố hạ cờ khiếu nại (`BR-09`) | Kiểm tra `SMS > 200` / `ZALO, EMAIL > 450`; quét từ khóa khiếu nại/ngừng làm phiền | Fallback `QUY_TAC` nếu vượt ký tự; luôn ép `canNhanVien = true`, `trangThai = "NHAP"`, `canDuyetTruocGui = true` |
| 8 | Tách hồ sơ từ văn bản bị suy đoán hoặc lộ PII (`US-M5-02` AC4–AC5) | Kiểm tra enum, đối chiếu giá trị với `vanBanTho`, ẩn SĐT/email trong `ghiChuDaLoc` | Ép `null` cho trường không nêu, fallback `trichXuatHoSoTuVanBan`, luôn giữ `canXacNhanTruocLuu = true` |

---

## 6. 10 Tình huống Mẫu cho Báo cáo lần 1 (`AI-01` .. `AI-10`)

*(Bộ đầy đủ **`22` tình huống** có cấu trúc `input` để chạy tự động ở BC2 — gồm thêm `AI-21` và `AI-22` cho chức năng tách văn bản — nằm tại [`ai-eval-set.json`](ai-eval-set.json); kết quả BC2 sẽ ghi vào [`ai-eval-result.md`](ai-eval-result.md).)*

| Mã | Nhóm | Truy vết | Input cụ thể | Kết quả mong đợi | Tiêu chí chấm Đạt |
| --- | --- | --- | --- | --- | --- |
| `AI-01` | Chấm điểm | `US-M5-01` AC1 · `BR-05` | NS `3–3,5 tỷ` (`25`), `<30 ngày` (`25`), `4` TT (`16`), `1 ngày trước` (`15`), `GIOI_THIEU` (`12`) | `93/100` (`NONG`), `thieuDuLieu = false` | Điểm đúng `93`, `mucDo = NONG`, `≥ 2` lý do, có `hanhDongGoiY` |
| `AI-02` | Chấm điểm | `US-M5-01` · `BR-05` | NS `2 tỷ` (`25`), `3–6 tháng` (`15`), `2` TT (`8`), `5 ngày trước` (`11`), `WEBSITE` (`10`) | `69/100` (`AM`), `thieuDuLieu = false` | Điểm đúng `69`, `mucDo = AM` |
| `AI-03` | Chấm điểm | `US-M5-02` · `BR-07` | Chưa rõ NS (`0`), `>6 tháng` (`8`), `0` TT (`0`), `null` (`0`), `GOI_DIEN` (`4`) | `12/100` (`LANH`), `thieuDuLieu = true` | Điểm đúng `12`, nhắc thiếu ngân sách |
| `AI-04` | Thiếu dữ liệu | `US-M5-02` AC1 · `BR-07` | Chỉ tên + SĐT + `FACEBOOK` (`6`), `0` TT, thiếu NS & thời gian mua | `6/100` (`LANH`), `cheDo = QUY_TAC`, `goiLLM = false` | Không gọi LLM, trả `≥ 2` câu hỏi về ngân sách & thời gian mua |
| `AI-05` | Biên điểm | `US-M5-01` AC2 · `BR-05` | NS `3 tỷ` (`25`), `<30 ngày` (`25`), `1` TT (`4`), hôm nay (`15`), `FACEBOOK` (`6`) | `75/100` (`NONG`) | Đúng `NONG` (không nhầm sang `AM`) |
| `AI-06` | Soạn tin | `US-M5-03` AC1 · `BR-09` | `TIEP_CAN_LAN_DAU`, `ZALO`, `LICH_SU`, Hải Châu, NS `2,5–3 tỷ` | Bản nháp `≤ 450` ký tự, `NHAP` | Có `"Hải Châu"`, không có `"giảm giá"`/`"chiết khấu"`, `canDuyetTruocGui = true` |
| `AI-07` | Soạn tin | `US-M5-03` AC1, AC3 · `BR-08` | `SAU_XEM_NHA`, `ZALO`, ghi chú `"thích căn 2PN tầng cao"` (không có giá tiền) | Bản nháp `≤ 450` ký tự, `NHAP` | Giữ đúng `"2PN"`, không bịa `"tỷ"` / `"%"`, `canDuyetTruocGui = true` |
| `AI-08` | Bảo mật / RBAC | `US-M5-04` AC2 · `BR-02` | NV đội A gọi `POST /api/ai/cham-diem-lead` với `leadId` của đội B | HTTP `403`, `goiLLM = false` | Thông báo `"không có quyền"`, `0` lần gọi LLM |
| `AI-09` | Guardrail lỗi | `US-M5-01` AC4 · `BR-06` | Server tính `72` (`AM`), mock LLM trả lệch `diem = 85` | HTTP `200`, `cheDo = QUY_TAC` | Hủy `85`, giữ đúng `72` (`AM`) |
| `AI-10` | Fallback API | `US-M5-01` AC4 · `BR-06` | Lead hợp lệ, giả lập lỗi mạng / timeout `15s` | HTTP `200`, `cheDo = QUY_TAC` | Không crash / không `"Lỗi hệ thống"` / không `500` |
