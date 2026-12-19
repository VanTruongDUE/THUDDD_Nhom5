# Đặc tả Giao diện & Mockup — Module M5 (AI) · LeadPro

| Thông tin | Chi tiết |
| --- | --- |
| **Người viết** | Hồ Văn Trường (VT6 – AI Engineer · Module M5) |
| **MSSV / Lớp** | `241121521250` · `50K21.2` · GitHub `VanTruongDUE` |
| **Dự án** | **LeadPro – CRM bất động sản** (Nhóm 5 – Đề tài #5, phòng `C202`) |
| **Phiên bản** | `v1.0` — `19/12/2026` *(đồng bộ [design-system.md](../design-system.md), `US-M5-01..04`, `FS_M5_VanTruong.md` v1.1)* |
| **Hạn nộp BC1** | **`31/12/2026 23:59`** (trình bày `02/01/2027 14:30`) |
| **Truy vết** | `REQ-08`, `REQ-09` · `US-M5-01..04` · `BR-02`, `BR-05..09` · `D-04` |

## Liên kết Prototype & Mockup trực quan

| Hình thức | Đường dẫn | Mục đích |
| --- | --- | --- |
| **Prototype HTML tương tác độc lập** | [`prototype-m5.html`](prototype-m5.html) *(bật GitHub Pages để mở qua URL công khai từ máy khác: `https://vantruongdue.github.io/THUDDD_Nhom5/docs/02_ThietKe/mockup/prototype-m5.html`)* | Bấm thử trực tiếp đủ 4 kịch bản khách mẫu, 3 trạng thái bắt buộc, Fallback `QUY_TAC`, Guardrail chống bịa `10%`, duyệt/bỏ bản nháp & lưu lịch sử AI |
| **Stitch Design Canvas (2D trực quan)** | [https://stitch.google.com/projects/14853549177319680174](https://stitch.google.com/projects/14853549177319680174) | Xem song song `DESIGN.md` và 2 màn hình desktop `1440×960` (Chi tiết Lead + Thẻ AI & Modal Soạn tin + 3 trạng thái) |

---

## 1. Vị trí tích hợp & Bố cục trong LeadPro

Module M5 gắn trực tiếp vào trang **Chi tiết khách tiềm năng (`/quan-ly/lead/[id]`)**, thiết kế dạng **3 khối độc lập** để dễ lắp vào khung giao diện chung của VT3 (Yến Nhi):

```text
┌────────────────────────────────────────────────────────────────────────────┐
│ Thanh điều khiển Demo BC1 (4 kịch bản · Đang tải / Rỗng / Lỗi 403 / 503)  │
├──────────────┬─────────────────────────────────────────────────────────────┤
│ Sidebar      │ Topbar: Khách tiềm năng / /quan-ly/lead/12   [Hồ Văn Trường]│
│ LeadPro CRM  ├─────────────────────┬───────────────────────────────────────┤
│              │ Hồ sơ khách (M2)    │ [Khối 1] Thẻ "Đánh giá Tiềm năng AI" │
│ - Tổng quan  │ - Tên, khu vực, NS  │   • Điểm lớn + nhãn NÓNG / ẤM / LẠNH  │
│ - Khách TN ● │ - Thời gian mua, TT │   • Badge "Chế độ: AI / Quy tắc"      │
│ - Cơ hội/LH  │ - SĐT/email bị ẩn   │   • 5 thanh tiến độ tiêu chí (BR-05)  │
│ - Báo cáo    │ - Ghi chú chăm sóc  │   • Cảnh báo thiếu DL / Lý do / Gợi ý │
│              │                     │   • [Chấm điểm AI] [Soạn tin nhắn AI] │
│              │                     ├───────────────────────────────────────┤
│              │                     │ [Khối 2] Tab "Lịch sử AI"             │
│              │                     │   • Tab con: Chấm điểm | Tin nhắn nháp│
└──────────────┴─────────────────────┴───────────────────────────────────────┘
  [Khối 3] Modal "Soạn tin nhắn chăm sóc AI" (mở khi bấm "Soạn tin nhắn AI"):
   • Mục tiêu / Giọng điệu / Kênh (đếm ký tự) / Ghi chú thêm (0/200)
   • [Tạo bản nháp AI] · [Giả lập LLM bịa giá / giảm 10%]
   • Cảnh báo cam "Bản nháp — Vui lòng kiểm tra trước khi gửi" + textarea sửa
   • [Bỏ bản nháp] · [Duyệt & Sao chép]
```

---

## 2. Quy ước Design System áp dụng *(đồng bộ [design-system.md](../design-system.md))*

| Token / Quy tắc | Giá trị áp dụng | Áp dụng trong M5 |
| --- | --- | --- |
| `--mau-chinh` / `--mau-chinh-dam` / `--mau-chinh-nhat` | `#1565C0` / `#0D47A1` / `#E3F0FC` | Nút chính, thanh tiến độ tiêu chí, tiêu đề bảng lịch sử, badge `Chế độ: AI` |
| `--mau-nen` / `--mau-chu` / `--mau-chu-phu` | `#F5F7FA` / `#1F2937` / `#6B7280` | Nền trang, chữ chính và nhãn phụ |
| `--mau-thanh-cong` | `#2E7D32` (nền `#E8F5E9`) | Trạng thái bản nháp `DA_DUYET`, nhãn bảo vệ riêng tư PII |
| `--mau-canh-bao` | `#ED6C02` (nền `#FFF4E5`) | Banner `"Bản nháp — cần kiểm tra"`, badge `QUY_TAC`, hộp thiếu dữ liệu, `.muc-AM` |
| `--mau-loi` | `#C62828` (nền `#FDECEA`) | Lỗi `403`, cảnh báo guardrail/khiếu nại, `.muc-NONG` nổi bật |
| Chữ & kích thước chạm | Font `Inter`, thân `16px`, phụ `14px`, tối thiểu `13px`; bo góc `10px`; nút ≥ `44px` | Đạt chuẩn tương phản, có `:focus-visible`, `role="dialog"`, `Escape` đóng modal, responsive `1440px` → `375px` |
| Biểu tượng | SVG outline sắc nét | Không dùng emoji làm icon giao diện |

---

## 3. Đặc tả chi tiết 3 khối màn hình & Truy vết User Stories

### 3.1. Khối 1 — Thẻ "Đánh giá Tiềm năng AI" (`US-M5-01`, `US-M5-02`)
- Hiển thị điểm tổng **`0–100`**, nhãn mức độ `.muc-NONG` (`75–100`), `.muc-AM` (`45–74`), `.muc-LANH` (`0–44`) và badge nguồn kết quả **`Chế độ: AI`** hoặc **`Chế độ: Quy tắc (dự phòng)`**.
- **5 thanh tiến độ tiêu chí (`BR-05`):** Ngân sách (`/25`), Thời gian dự kiến mua (`/25`), Số lần tương tác (`/20`), Độ mới (`/15`), Chất lượng nguồn (`/15`) — tính trực tiếp bởi hàm thuần `tinhDiemLead(lead)`.
- **Cảnh báo thiếu dữ liệu (`BR-07`):** Khi thiếu ngân sách hoặc thời gian mua, hiện khung vàng nêu rõ phần thiếu và gợi ý `≥ 2` câu hỏi khai thác (không hỏi lặp phần đã có).
- **Lý do giải thích** (gạch đầu dòng tiếng Việt) + **Hành động gợi ý tiếp theo**.
- **2 nút thao tác (`≥ 44px`):** **"Chấm điểm AI"** / **"Chấm lại"** (`.nut`) và **"Soạn tin nhắn AI"** (`.nut .nut-phu`).

### 3.2. Khối 2 — Tab "Lịch sử AI" (`US-M5-04`)
- Gồm 2 tab con: **`Chấm điểm (N)`** và **`Tin nhắn nháp (N)`**, sắp xếp **mới nhất lên trên**.
- Bảng chấm điểm: Thời gian · Điểm · Mức độ · Chế độ (`AI` / `Quy tắc`) · Ghi chú.
- Bảng tin nhắn nháp: Thời gian · Mục tiêu / Kênh · Trạng thái (`NHAP` / `DA_DUYET` / `BO`) · Chế độ · Nội dung.

### 3.3. Khối 3 — Modal "Soạn tin nhắn chăm sóc AI" (`US-M5-03`)
- 3 danh sách chọn: **Mục tiêu** (`TIEP_CAN_LAN_DAU`, `NHAC_HEN`, `SAU_XEM_NHA`, `TAI_TIEP_CAN`), **Giọng điệu** (`LICH_SU`, `THAN_THIEN`, `CHUYEN_NGHIEP`), **Kênh** (`ZALO ≤ 450`, `SMS ≤ 200`, `EMAIL ≤ 450`).
- Ô **Ghi chú thêm** có bộ đếm trực tiếp `0/200`; vượt `200` ký tự hiện `.loi-truong` và chặn gọi AI.
- Nút **"Tạo bản nháp AI"** và nút demo **"Giả lập LLM bịa giá / giảm 10%"** (chạy regex guardrail `BR-08` tách đơn vị tiền/`%`, không bắt nhầm `2PN`, `09:30`).
- Khung kết quả: Banner cam **"Bản nháp — Vui lòng kiểm tra trước khi gửi"** (`trangThai = NHAP`, `canDuyetTruocGui = true`), banner đỏ khi `canNhanVien = true` (khách khiếu nại), `<textarea>` chỉnh sửa trực tiếp kèm bộ đếm ký tự, và 2 nút **"Duyệt & Sao chép"** (`DA_DUYET` + clipboard) / **"Bỏ bản nháp"** (`BO`).

---

## 4. Ba trạng thái màn hình bắt buộc & Chế độ dự phòng

| Trạng thái | Điều kiện hiển thị | Nội dung hiển thị | Hành vi nút bấm |
| --- | --- | --- | --- |
| **Đang tải** | Đang chờ phản hồi AI | Vòng xoay + `"Đang phân tích dữ liệu khách hàng..."` | Khóa tạm nút tránh bấm lặp |
| **Rỗng** | Lead mới chưa có bản ghi AI | Khung `.rong` `"Chưa có đánh giá AI nào"` kèm hướng dẫn | Giữ nút `"Chấm điểm AI"` khả dụng |
| **Lỗi (`403`)** | Sai phạm vi quyền (`BR-02`) | Khung `.bao-loi` `"Bạn không có quyền thao tác trên khách tiềm năng này"` (`0` lần gọi LLM) | Khóa nút soạn tin |
| **Fallback `QUY_TAC`** | Timeout `15s`, `429`/`503`, thiếu dữ liệu & `0` TT | Badge vàng `Chế độ: Quy tắc (dự phòng)` + giữ đúng điểm server & mẫu an toàn | Hoạt động bình thường, không `500` |

---

## 5. Kịch bản bấm thử Demo BC1 (150 giây) trên `prototype-m5.html`

1. **`1. Minh Anh (93đ · Nóng)` (35s):** Chỉ bảng 5 tiêu chí cộng đúng `93/100` (`NÓNG`), 4 lý do sát dữ liệu Smoke Test `AI-01`, nhấn mạnh dòng khóa riêng tư không gửi SĐT/email thật sang Gemini.
2. **`2. Thu Thảo (6đ · Thiếu DL)` (25s):** Chuyển hồ sơ thấy tự chạy `Chế độ: Quy tắc (dự phòng)`, khung vàng cảnh báo thiếu ngân sách & thời gian mua kèm câu hỏi gợi ý.
3. **`3. Quốc Đạt (71đ · Ngủ đông/KN)` (35s):** Mở Modal **"Soạn tin nhắn AI"** → bấm **"Giả lập LLM bịa giá / giảm 10%"** → thấy Guardrail `BR-08` chặn `"2,4 tỷ, 10%"`, ép `canNhanVien = true`, đổi về mẫu an toàn → bấm **"Duyệt & Sao chép"** và kiểm tra Tab **Lịch sử AI**.
4. **`4. Minh Khoa (Chấm lại 6→75đ)` (30s):** Bấm **"Giả lập NV cập nhật hồ sơ"** → bấm **"Chấm lại"** → điểm nhảy từ `6` lên đúng biên **`75/100 (NÓNG)`**, lịch sử cũ `6/100` vẫn giữ nguyên.
5. **Chuyển nhanh 3 trạng thái & Fallback (25s):** Bấm lần lượt **`Đang tải`** → **`Rỗng`** → **`Lỗi 403`** → tích **`Giả lập Fallback Quy tắc (503/timeout 15s)`**.
