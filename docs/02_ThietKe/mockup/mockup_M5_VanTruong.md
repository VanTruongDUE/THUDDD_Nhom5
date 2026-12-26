# Đặc tả Giao diện & Mockup — Module M5 (AI) · LeadPro

| Thông tin | Chi tiết |
| --- | --- |
| **Người viết** | Hồ Văn Trường (VT6 – AI Engineer · Module M5) |
| **MSSV / Lớp** | `241121521250` · `50K21.2` · GitHub `VanTruongDUE` |
| **Dự án** | **LeadPro – CRM bất động sản** (Nhóm 5 – Đề tài #5, phòng `C202`) |
| **Phiên bản** | `v1.2` — `26/12/2026` *(bổ sung modal Điền hồ sơ nhanh từ văn bản / Cập nhật nhanh từ ghi chú, đồng bộ [design-system.md](../design-system.md), `US-M5-01..04` (`18` AC) & `FS_M5_VanTruong.md` v1.2)* |
| **Hạn nộp BC1** | **`31/12/2026 23:59`** (trình bày `02/01/2027 14:30`) |
| **Truy vết** | `REQ-08`, `REQ-09` · `US-M5-01..04` · `BR-02`, `BR-05..09` · `D-04` |

## Liên kết Prototype & Mockup trực quan

| Hình thức | Đường dẫn | Mục đích |
| --- | --- | --- |
| **Prototype HTML tương tác độc lập** | [`prototype-m5.html`](prototype-m5.html) *(bật GitHub Pages để mở qua URL công khai từ máy khác: `https://vantruongdue.github.io/THUDDD_Nhom5/docs/02_ThietKe/mockup/prototype-m5.html`)* | Luồng 2 màn hình CRM với 6 hồ sơ mẫu, **tách thông tin điền hồ sơ nhanh từ văn bản/ghi chú**, thanh KPI tương tác, 3 trạng thái bắt buộc (`Đang tải`, `Chưa có dữ liệu`, `Không có quyền`), chế độ dự phòng quy chuẩn sàn, guardrail chạy ngầm không tự cam kết ưu đãi `%`, SMS tiếng Việt có dấu `≤ 200` ký tự, duyệt/bỏ bản nháp & sao chép 1 chạm từ lịch sử |
| **Stitch Design Canvas (2D trực quan)** | [https://stitch.google.com/projects/14853549177319680174](https://stitch.google.com/projects/14853549177319680174) | Xem song song `DESIGN.md` và 2 màn hình desktop `1440×960` (Chi tiết Lead + Thẻ AI & Modal Soạn tin + 3 trạng thái) |

---

## 1. Vị trí tích hợp & Luồng 2 màn hình trong LeadPro

Prototype [prototype-m5.html](prototype-m5.html) thể hiện **2 màn hình liền mạch** bám sát trải nghiệm CRM thật (100% tiếng Việt nghiệp vụ dễ hiểu trên giao diện người dùng cuối):

1. **Màn hình 1 (Trang chủ mặc định) — Danh sách khách hàng tiềm năng:**
   - **Nút chính góc phải tiêu đề trang:** **`Điền hồ sơ nhanh từ văn bản`** để dán tin nhắn/ghi chú cuộc gọi và tạo hồ sơ khách hàng mới kèm điểm ưu tiên dự kiến.
   - **Thanh KPI ngang tương tác (4 ô bấm để lọc nhanh, tự cập nhật tức thời):** `Khách phụ trách`, `Khách Nóng`, `Khách Ấm`, `Lạnh và chưa chấm` (ánh xạ bộ lọc riêng **`Lạnh hoặc chưa chấm`** để không gộp nhầm với `Lạnh (dưới 45 điểm)`).
   - **Thanh tìm kiếm, lọc & sắp xếp:** Ô tìm kiếm có icon kính lúp (tìm theo tên/khu vực/mã), bộ lọc mức độ (`Nóng`, `Ấm`, `Lạnh`, `Lạnh hoặc chưa chấm`, `Chưa chấm điểm`, `Ngoài phạm vi phụ trách`), bộ lọc nguồn khách, sắp xếp theo `Điểm cao nhất` / `Khách mới nhất`, cùng chevron SVG đồng nhất trên các `<select>`.
   - **Thanh tóm tắt bảng (`.bang-meta`) & 6 hồ sơ mẫu:** Hiển thị rõ `Hiển thị 6 hồ sơ (5 khách bạn phụ trách, 1 ngoài phạm vi)` kèm nút `Xóa bộ lọc` nhanh khi đang lọc. Các hàng gồm: `Chị Nguyễn Minh Anh (93đ · Nóng)`, `Anh Lê Quốc Đạt (71đ · Ấm, lâu chưa liên hệ/khó chịu)`, `Anh Nguyễn Văn Tuấn (69đ · Ấm)`, `Anh Phạm Minh Khoa (6đ · Lạnh, bấm cập nhật nhanh từ ghi chú rồi chấm lại)`, `Chị Trần Thu Thảo (Chưa chấm điểm → mở trạng thái Rỗng tự nhiên)`, `Chị Hoàng Mỹ Linh (Ngoài phạm vi phụ trách → hàng dịu màu, mở trạng thái Không có quyền)`. Nhãn thao tác từng hàng: **`Mở hồ sơ`**, **`Chấm điểm`**, **`Kiểm tra`**.
2. **Màn hình 2 — Chi tiết khách tiềm năng & Trợ lý AI (`/quan-ly/lead/[id]`):**
   - Nút **`Quay lại danh sách`** giữ nguyên toàn bộ kết quả chấm điểm/bản nháp mới cập nhật trên bảng danh sách.
   - Gồm **4 khối M5 độc lập**: **Thanh điểm đầu trang & Phân bổ 5 tiêu chí**, **Lịch sử chăm sóc**, **Modal "Soạn tin nhắn chăm sóc"** và **Modal "Cập nhật nhanh từ ghi chú"** (đặt nút cuối cột trái cho mọi hồ sơ thuộc quyền phụ trách).
   - **Nút gọn `Xem thử trạng thái`** (có mũi tên xoay mượt khi mở, ẩn mặc định ở góc phải topbar) giúp bật nhanh `Mặc định`, `Đang tải`, `Chưa có dữ liệu`, `Không có quyền` và ô tích **`Giả lập trợ lý tạm bận (dùng quy chuẩn sàn)`** khi trình diễn.

```text
[Màn hình 1: Danh sách khách hàng tiềm năng]  + [Nút: Điền hồ sơ nhanh từ văn bản]
  • Thanh KPI ngang tương tác + Tìm kiếm / Lọc / Sắp xếp
  • Thanh tóm tắt số hồ sơ + Bảng 6 khách hàng (Mở hồ sơ / Chấm điểm / Kiểm tra)
                         │
                         ▼
[Màn hình 2: Chi tiết khách tiềm năng & Trợ lý AI]  (← Quay lại danh sách)
  • Cột trái (320px): Hồ sơ khách (giữ kín SĐT/email) + [Nút: Cập nhật nhanh từ ghi chú]
  • Cột phải: [Khối 1] Thanh điểm & 5 tiêu chí + [Khối 2] Lịch sử chăm sóc
  • Modals:   [Khối 3] "Soạn tin nhắn chăm sóc" · [Khối 4] "Tách hồ sơ từ văn bản/ghi chú"
```

---

## 2. Quy ước Design System áp dụng *(đồng bộ [design-system.md](../design-system.md))*

| Token / Quy tắc | Giá trị áp dụng | Áp dụng trong M5 |
| --- | --- | --- |
| `--mau-chinh` / `--mau-chinh-dam` / `--mau-chinh-nhat` | `#1565C0` / `#0D47A1` / `#EBF3FC` | Nút chính, thanh tiến độ tiêu chí, tiêu đề active, focus ring |
| `--mau-nen` / `--mau-chu` / `--mau-chu-phu` | `#F7F9FC` / `#1F2937` / `#526071` | Nền thanh bên/bảng, chữ chính và chữ phụ |
| `--mau-thanh-cong` | `#2E7D32` (nền `#EEF7EE`) | Trạng thái bản nháp `Đã duyệt`, nhãn giữ kín liên hệ, toast thành công |
| `--mau-canh-bao` | `#C25900` (nền `#FFF6EB`) | Banner `"Bản nháp — cần kiểm tra trước khi gửi"`, cảnh báo thiếu dữ liệu, chấm mức `Ấm` |
| `--mau-loi` | `#C62828` (nền `#FDF0EF`) | Lỗi không có quyền, cảnh báo khiếu nại, toast lỗi, chấm mức `Nóng` |
| Chữ & kích thước chạm | Font `Be Vietnam Pro` (fallback `Inter`), chữ gốc `16px`, phụ `14px`, tối thiểu `13px` (không có chữ `< 13px`); bo góc `8px` / `6px`; nút chính `≥ 44px` | Đạt chuẩn tương phản, chỉ báo chấm màu + chữ gọn thay cho badge sặc sỡ, có `:focus-visible`, `role="dialog"`, `Escape` đóng modal, trả focus về nút mở, tôn trọng `prefers-reduced-motion`, responsive `1440px` → `375px` |
| Biểu tượng & chuyển động | SVG outline sắc nét (`140–200ms ease`) | Không dùng emoji hay icon lấp lánh; chuyển động mượt cho nút, tab, modal, toast và thanh bên/topbar cố định |

---

## 3. Đặc tả chi tiết 4 khối màn hình & Truy vết User Stories

### 3.1. Khối 1 — Thanh điểm đầu trang & Phân bổ 5 tiêu chí (`US-M5-01`, `US-M5-02`)
- Thanh điểm (`.score-strip`) hiển thị điểm tổng **`0–100`** căn theo đường chân (`baseline`), nhận định mức độ (`Nóng — ưu tiên gọi sớm`, `Ấm — chăm sóc đều đặn`, `Lạnh — cần khai thác thêm`) và nguồn kết quả **`Phân tích bởi trợ lý AI`** hoặc **`Tính theo quy chuẩn sàn (dự phòng)`**.
- **5 thanh tiến độ tiêu chí (`BR-05`, có `aria-label` riêng):** Ngân sách phù hợp (`/25`), Thời gian dự kiến mua (`/25`), Mức độ tương tác (`/20`), Độ mới liên hệ gần nhất (`/15`), Chất lượng nguồn khách (`/15`) — tính trực tiếp bởi hàm thuần `tinhDiemLead(lead)`.
- **Cảnh báo thiếu dữ liệu (`BR-07`):** Khi thiếu ngân sách hoặc thời gian mua, hiện khung vàng nêu rõ phần thiếu và gợi ý câu hỏi khai thác (không hỏi lặp phần đã có).
- **Lý do chính** (gạch đầu dòng tiếng Việt) + **Bước tiếp theo đề xuất**.
- **2 nút thao tác (`≥ 44px`):** **`Chấm lại`** / **`Chấm điểm AI`** (`.nut`) và **`Soạn tin nhắn`** (`.nut .nut-phu`).

### 3.2. Khối 2 — Tab "Lịch sử chăm sóc" (`US-M5-04`)
- Gồm 2 tab con: **`Lần chấm điểm (N)`** và **`Tin nhắn nháp (N)`**, sắp xếp **mới nhất lên trên**.
- Bảng chấm điểm: Thời gian · Điểm · Mức độ · Nguồn (`Trợ lý AI` / `Quy chuẩn sàn`) · Ghi chú.
- Bảng tin nhắn nháp: Thời gian · Mục đích / Kênh · Trạng thái (`Bản nháp` / `Đã duyệt` / `Đã bỏ`) · Nội dung · Thao tác (**`Sao chép`** 1 chạm vào clipboard).

### 3.3. Khối 3 — Modal "Soạn tin nhắn chăm sóc" (`US-M5-03`)
- Đầu modal hiển thị **phụ đề người nhận** (`Cho <Tên khách> · Khu vực ...`), khóa cuộn nền khi mở và trả focus về nút đã mở khi đóng.
- 3 danh sách chọn (chevron SVG đồng nhất): **Mục đích** (`Tiếp cận lần đầu`, `Nhắc lịch hẹn`, `Cảm ơn sau xem nhà`, `Hỏi thăm lại khách cũ`), **Giọng điệu** (`Lịch sự`, `Thân thiện`, `Chuyên nghiệp`), **Kênh gửi** (`Zalo ≤ 450`, `SMS có dấu ≤ 200`, `Email ≤ 450`).
- Ô **Ghi chú thêm (không bắt buộc)** có bộ đếm trực tiếp `0/200`; vượt `200` ký tự hiện `.loi-truong` và chặn tạo bản nháp. Nội dung ghi chú được **lồng trực tiếp vào bản nháp** theo đúng giọng điệu; nếu nhắc giảm giá/chiết khấu/lãi suất/sổ hồng/pháp lý/`%`, bản nháp tự chuyển sang hướng hẹn gửi bảng giá chính thức kèm thông báo nhắc nhở.
- Nút **`Tạo bản nháp`** (hiện trạng thái `Đang soạn...` ngắn, đổi nhãn thành **`Tạo lại bản nháp`** sau lần tạo đầu); guardrail `BR-08` chạy ngầm kiểm tra số tiền/`%` lạ và độ dài kênh (không phơi nút giả lập lỗi lên giao diện người dùng cuối).
- Khung kết quả: Banner cam **`"Bản nháp — cần kiểm tra trước khi gửi. Hệ thống không tự gửi tin khi bạn chưa duyệt."`** *(ánh xạ dữ liệu `trangThai = NHAP`, `canDuyetTruocGui = true`)*, banner đỏ khi phát hiện khách khiếu nại/ngừng làm phiền (`canNhanVien = true`), `<textarea>` chỉnh sửa trực tiếp kèm bộ đếm & cảnh báo vượt giới hạn kênh. Tự khóa nút **`Duyệt và sao chép`** khi nội dung rỗng hoặc vượt giới hạn ký tự của kênh đang chọn; nút **`Bỏ bản nháp`** lưu trạng thái `Đã bỏ`.

### 3.4. Khối 4 — Modal "Điền hồ sơ nhanh từ văn bản / Cập nhật nhanh từ ghi chú" (`US-M5-02` AC4–AC5)
- Mở từ nút **`Điền hồ sơ nhanh từ văn bản`** (tạo khách mới ở Màn hình 1) hoặc **`Cập nhật nhanh từ ghi chú`** (cuối cột trái Màn hình 2 cho mọi hồ sơ thuộc quyền phụ trách).
- Ô nhập đoạn văn thô (`0/600` ký tự, chặn nếu rỗng hoặc `> 600` ký tự) kèm **2 chip điền thử nhanh** theo đúng chế độ để tiện demo.
- Bấm **`Phân tích đoạn văn`**: tách **Họ tên**, **SĐT** *(tự ẩn `0905 *** 214`)*, **Khu vực**, **Ngân sách** *(hỗ trợ `2,8 – 3,2 tỷ`, `2 tỷ 8`, `800 triệu`)*, **Thời gian mua**, **Nguồn khách** và **Ghi chú đã lọc sạch SĐT/email**.
- Mọi trường không có trong văn bản để trống kèm nhãn **`Chưa nêu`** (phân biệt **`Đã tách`** màu xanh), không tự suy đoán.
- Hiển thị thanh **Điểm ưu tiên dự kiến sau khi lưu** cập nhật trực tiếp khi người dùng chỉnh sửa các ô; bắt buộc bấm **`Xác nhận tạo hồ sơ và chấm điểm`** / **`Xác nhận cập nhật và chấm lại`** mới lưu và cập nhật KPI.

---

## 4. Ba trạng thái màn hình bắt buộc & Chế độ dự phòng

| Trạng thái | Điều kiện hiển thị | Nội dung hiển thị | Hành vi nút bấm |
| --- | --- | --- | --- |
| **Đang tải** | Đang chờ phản hồi AI | Vòng xoay + `"Đang phân tích dữ liệu khách hàng..."` | Khóa tạm nút tránh bấm lặp |
| **Rỗng** | Lead mới chưa có bản ghi đánh giá | Khung `.rong` `"Chưa có đánh giá tiềm năng"` kèm hướng dẫn | Giữ nút `"Chấm điểm AI"` và `"Soạn tin nhắn"` khả dụng |
| **Lỗi (`403`)** | Sai phạm vi quyền (`BR-02`) | Khung `.bao-loi` `"Không có quyền xem hoặc thao tác trên khách hàng này."` (`0` lần gọi LLM) | Ẩn thanh điểm & khóa thao tác soạn tin |
| **Chế độ dự phòng** | Timeout `15s`, `429`/`503`, thiếu dữ liệu & `0` TT | Nhãn `Tính theo quy chuẩn sàn (dự phòng)` + giữ đúng điểm server & mẫu an toàn | Hoạt động bình thường, không `500` |

---

## 5. Kịch bản bấm thử Demo BC1 (150 giây) trên `prototype-m5.html`

1. **Màn hình 1 — Danh sách & Điền hồ sơ nhanh từ văn bản (35s):** Lướt thanh KPI (`5` khách phụ trách, `1` Nóng, `2` Ấm, `2` Lạnh và chưa chấm) → bấm **`Điền hồ sơ nhanh từ văn bản`** → chọn **`Mẫu 1`** → **`Phân tích đoạn văn`** → chỉ nhãn `Đã tách`, SĐT đã ẩn, điểm dự kiến **`81/100 (Nóng)`** → bấm **`Xác nhận tạo hồ sơ và chấm điểm`**.
2. **Chị Nguyễn Minh Anh (`93đ · Nóng`) (20s):** Quay lại danh sách → bấm **`Mở hồ sơ`** → chỉ thanh điểm `93/100`, 5 thanh tiêu chí, 4 lý do sát dữ liệu và dòng giữ kín liên hệ SĐT/email.
3. **Chị Trần Thu Thảo (`Chưa chấm điểm → 6đ`) (25s):** Quay lại danh sách → bấm **`Chấm điểm`** → thấy tự nhiên trạng thái **Rỗng** → bấm **`Chấm điểm AI`** → thấy **Đang tải** → ra **`6/100 (Lạnh)`** kèm cảnh báo thiếu thông tin & câu hỏi gợi ý.
4. **Anh Lê Quốc Đạt (`71đ · Lâu chưa liên hệ / khó chịu`) (30s):** Mở **`Soạn tin nhắn`** → chọn kênh **`SMS`** (tiếng Việt có dấu `≤ 200` ký tự) → bấm **`Tạo bản nháp`** → thấy cảnh báo cần xử lý trực tiếp → bấm **`Duyệt và sao chép`** và thử nút **`Sao chép`** 1 chạm trong tab **Tin nhắn nháp**.
5. **Anh Phạm Minh Khoa (`Cập nhật nhanh từ ghi chú`) & Chị Hoàng Mỹ Linh (`Ngoài phạm vi`) (25s):** Mở Minh Khoa → bấm **`Cập nhật nhanh từ ghi chú`** → chọn **`Mẫu 1`** → **`Phân tích đoạn văn`** → **`Xác nhận cập nhật và chấm lại`**; bấm **`Kiểm tra`** ở hàng Hoàng Mỹ Linh để thấy màn hình **Không có quyền**.
6. **Chế độ dự phòng (15s):** Mở **`Xem thử trạng thái`** ở góc phải topbar → tích **`Giả lập trợ lý tạm bận (dùng quy chuẩn sàn)`** để minh họa ứng dụng vẫn chạy mượt.
