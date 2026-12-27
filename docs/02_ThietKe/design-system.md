# Design System v2.0 — LeadPro (CRM bất động sản)

| Thông tin | Chi tiết |
| --- | --- |
| **Phiên bản** | `v2.0` — `27/12/2026` *(trích xuất 1:1 từ giao diện đã kiểm chứng)* |
| **Người viết** | Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend) |
| **Nguồn sự thật giao diện** | [`docs/02_ThietKe/mockup/leadpro-ui-concept.html`](mockup/leadpro-ui-concept.html) |
| **Tệp token dùng chung (CSS 3 lớp)** | [`docs/02_ThietKe/design-tokens.css`](design-tokens.css) → tích hợp vào `src/app/globals.css` khi dựng Next.js |
| **Phạm vi áp dụng** | Toàn bộ 6 module `M1–M6` của **LeadPro** (Nhóm 5 – `MIS3032_1`) |

### Tóm tắt nâng cấp từ `v1` → `v2.0`

| Hạng mục | Bản `v1` cũ | Bản `v2.0` chính thức (từ giao diện thật) |
| --- | --- | --- |
| **Bảng màu nền & nhấn** | Xám lạnh `#F5F7FA` + Xanh `#1565C0` | **Đá ấm `#FAF9F6`** + **Xanh Cobalt `#1446A0`** (đạt tương phản `8.70:1` – AAA) |
| **Cặp phông chữ** | `Inter` đơn lẻ | **`Plus Jakarta Sans`** (tiêu đề, số KPI/điểm) + **`Be Vietnam Pro`** (thân bài, bảng, biểu mẫu tiếng Việt) |
| **Khung điều hướng** | Thanh điều hướng truyền thống | **Top Floating Command Bar `64px` (không Left Sidebar)**, tích hợp đủ `M1–M6`, `⌘K` & Avatar Popover |
| **Phân bổ độ nổi** | Chưa chuẩn hóa bóng đổ | Phẳng mặc định bằng viền ấm `#E6E3DC`; bóng đổ chỉ dành cho lớp nổi (`popover`, `modal`, `toast`) |
| **Khả năng tương thích `GEMINI.md`** | Cơ bản | Giữ nguyên **100%** tên biến & class tiếng Việt (`.nut`, `.nut-lon`, `.bao-loi`, `.rong`, `.muc-NONG/AM/LANH`, `.tt-*`) |

---

## 1. Tổng quan & Định hướng Thị giác

**Kim chỉ nam thiết kế (Creative North Star): *"Bàn làm việc Đá ấm & Xanh Cobalt"***

LeadPro là công cụ tác nghiệp hàng ngày (**Chế độ: Operate**) cho sàn bất động sản 40 nhân viên kinh doanh. Giao diện ưu tiên độ rõ ràng khi quét bảng khách hàng, tốc độ thao tác bằng bàn phím (`⌘K`) và cảm giác tin cậy khi ra quyết định với điểm số & bản nháp tin nhắn AI. Nền đá ấm (`#FAF9F6`) giúp giảm mỏi mắt khi làm việc dài giờ so với nền trắng tinh chói, trong khi màu xanh Cobalt sâu (`#1446A0`) chỉ xuất hiện đúng chỗ cần hành động.

**Đặc điểm cốt lõi:**
- Không dùng Left Sidebar để nhường toàn bộ chiều ngang (`max-width: 1360px`) cho bảng khách hàng, bảng Pipeline 4 cột (`M3`) và trang chi tiết 2 cột (`M5`).
- Ngôn ngữ hiển thị 100% tiếng Việt nghiệp vụ dễ hiểu; tuyệt đối không phơi thuật ngữ kỹ thuật lập trình lên màn hình người dùng.
- Số liệu tiền tệ, điểm AI, ngày giờ và bộ đếm luôn căn thẳng hàng bằng `tabular-nums` (`.num`).
- Hỗ trợ đủ 3 trạng thái màn hình bắt buộc (`Đang tải`, `Rỗng`, `Lỗi`) cộng trạng thái chặn quyền (`403` theo `BR-02`).

### Bốn Quy tắc Bất biến (Named Rules)

1. **Quy tắc Một giọng nhấn (≤ 10%).** Màu xanh Cobalt (`--mau-chinh: #1446A0`) chỉ dành cho hành động chính, trạng thái đang chọn, đường viền focus và thanh tiến độ. Không tô xanh lan tràn nền khối lớn để giữ sự tập trung thị giác.
2. **Quy tắc Phẳng mặc định (Flat-By-Default).** Bề mặt dữ liệu (`.surface`, `.panel`, `.metric-ribbon`, `.dossier`) nằm phẳng trên nền `#FAF9F6` và tách lớp bằng viền đá `#E6E3DC`. Bóng nổi (`--bong-noi`) chỉ xuất hiện ở phần tử bay phía trên (`popover`, `modal`, `toast`).
3. **Quy tắc Sàn đọc `13px` & Chạm `44px`.** Không một văn bản nào nhỏ hơn `13px`; chữ thân gốc giữ `16px`. Mọi nút hành động chính, ô nhập liệu và dropdown đều đạt chiều cao tối thiểu `44px` (`56px` cho `.nut-lon`).
4. **Quy tắc Ngôn ngữ Nghiệp vụ 100%.** Mọi nhãn, nút, thông báo lỗi và cảnh báo trên giao diện phải viết tiếng Việt có dấu tự nhiên (ví dụ: *"Bản nháp — cần kiểm tra trước khi gửi"*, *"Không có quyền thao tác"*); không đưa tên biến code, mã HTTP thô hay thuật ngữ AI nội bộ (`NHAP`, `QUY_TAC`, `HTTP 403`, `Fallback`) ra UI người dùng cuối.

---

## 2. Kiến trúc Token 3 lớp & Bảng màu (kèm Kiểm chứng WCAG 2.1)

LeadPro tổ chức token theo 3 lớp trong [`design-tokens.css`](design-tokens.css) để dễ bảo trì và tránh hardcode mã hex trong component:

```
Layer 1: Primitive  (giá trị thô, ví dụ --cobalt-700: #1446A0)
            ↓
Layer 2: Semantic   (bí danh theo ý nghĩa tiếng Việt, ví dụ --mau-chinh: var(--cobalt-700))
            ↓
Layer 3: Component  (thông số thành phần, ví dụ --btn-height: 44px, --input-focus-ring)
```

### 2.1. Bảng 21 Token `:root` Chính thức (nguồn: `leadpro-ui-concept.html`)

| Token Semantic | Primitive | Giá trị chính xác | Mục đích sử dụng |
| --- | --- | --- | --- |
| `--mau-nen` | `--stone-50` | `#FAF9F6` | Nền trang chính toàn hệ thống, nền khối `.state-empty` / `.preview-score-bar` |
| `--mau-trang` | `--white` | `#FFFFFF` | Nền thẻ `.panel`, `.surface`, `.modal`, nút phụ, ô nhập liệu, chữ trên nút chính |
| `--mau-nen-phu` | `--stone-150` | `#F3F1EC` | Nền `.nav-dock`, `th` tiêu đề bảng, `.stage-col` pipeline, `.state-drawer`, `.tag-trung` |
| `--mau-vien` | `--stone-200` | `#E6E3DC` | Đường viền phẳng mặc định của bảng, thẻ, dòng bảng, thanh topbar |
| `--mau-vien-dam` | `--stone-350` | `#D1CCC2` | Viền ô nhập liệu, select, nút phụ, modal, viền nét đứt trạng thái rỗng |
| `--mau-chu` | `--zinc-900` | `#18181B` | Chữ chính, tiêu đề `h1/h2/h3`, nhãn trường biểu mẫu |
| `--mau-chu-phu` | `--zinc-600` | `#52525B` | Mô tả phụ, tiêu đề cột `th`, chữ menu chưa chọn, nhãn KPI |
| `--mau-chu-nhe` | `--zinc-500` | `#71717A` | Gợi ý mờ, icon kính lúp, mô tả phụ dưới KPI (`metric-sub`), nhãn gợi ý `⌘K` |
| `--mau-chinh` | `--cobalt-700` | `#1446A0` | Nút hành động chính, thanh tiến độ `.meter`, viền focus, liên kết `.nut-chu` |
| `--mau-chinh-dam` | `--cobalt-800` | `#0E347A` | Trạng thái hover nút chính, chữ trên nền `--mau-chinh-nhat`, mục nav đang chọn |
| `--mau-chinh-nhat` | `--cobalt-50` | `#EDF2FC` | Nền mục đang chọn, avatar nền nhạt, khối `.next-action`, `.tag-chinh` |
| `--mau-thanh-cong` | `--emerald-700` | `#15803D` | Trạng thái thành công (`CHOT_THANH_CONG`, `Còn hàng`, `Đang hoạt động`), ghi chú bảo mật PII |
| `--mau-thanh-cong-nhat` | `--emerald-50` | `#EEF8F1` | Nền `.alert-ok`, `.bao-ok`, `.toast`, `.tag-ok` |
| `--mau-canh-bao` | `--amber-700` | `#B45309` | Cảnh báo duyệt bản nháp (`BR-09`), lead mức `Ấm`, trạng thái `Đang giữ chỗ` / `Đặt cọc` |
| `--mau-canh-bao-nhat` | `--amber-50` | `#FEF5E7` | Nền `.alert-warn`, `.tag-am`, `.muc-AM` |
| `--mau-loi` | `--crimson-700` | `#B91C1C` | Báo lỗi API (`.bao-loi`), lỗi trường (`.loi-truong`), nút nguy hiểm, lead `Nóng` |
| `--mau-loi-nhat` | `--crimson-50` | `#FDF1F1` | Nền `.alert-err`, `.state-error`, hover `.nut-nguy`, `.tag-loi`, `.muc-NONG` |
| `--bo-goc` | `--radius-md` | `10px` | Khung `.surface`, `.panel`, `.metric-ribbon`, `.dossier`, `.user-popover`, `.state-box` |
| `--bo-goc-nho` | `--radius-sm` | `8px` | Nút, ô nhập, `.deal-item`, `.alert-box`, `.toast`, `.brand-mark`, `.nav-pill` |
| `--bong-nho` | — | `0 1px 2px rgba(24, 24, 27, 0.04)` | Độ nâng nhẹ cho `.nav-pill.active` nằm trên `.nav-dock` |
| `--bong-noi` | — | `0 18px 40px rgba(24, 24, 27, 0.14), 0 2px 6px rgba(24, 24, 27, 0.05)` | Lớp bay nổi: `.user-popover`, `.modal`, `.toast` |

### 2.2. Token Màu Phụ trợ (đã sử dụng thực tế trong giao diện)

| Token Semantic | Primitive | Giá trị | Vai trò thực tế |
| --- | --- | --- | --- |
| `--mau-chon` | `--cobalt-100` | `#DCE7FA` | Nền vùng bôi đen văn bản (`::selection`) |
| `--mau-hover-hang` | `--stone-100` | `#F7F6F2` | Nền hover của dòng bảng `.row-item:hover td` |
| `--mau-scrollbar` / `--mau-scrollbar-hover` | `--stone-300` / `--stone-400` | `#D6D2C9` / `#B8B2A6` | Thanh cuộn mảnh `8px` |
| `--mau-vien-ok` | `--emerald-200` | `#BFE3C9` | Viền hộp `.alert-ok` / `.bao-ok` |
| `--mau-vien-canh-bao` | `--amber-200` | `#F3D5A8` | Viền hộp `.alert-warn` |
| `--mau-vien-loi` | `--crimson-200` | `#EBC2C2` | Viền hộp `.alert-err` / `.bao-loi` |
| `--mau-vien-nguy` | `--crimson-250` | `#E8C0C0` | Viền `.nut-nguy` và `.state-error` |
| `--mau-vien-chinh-nhat` | `--cobalt-200` | `#CFDDF6` | Viền khối `.next-action` |
| `--mau-spinner-nen` | `--cobalt-150` | `#D5E0F5` | Rãnh nền vòng xoay `.spinner` |
| `--mau-cham-lanh` | `--slate-500` | `#64748B` | Chấm tròn `.dot-LANH` |
| `--mau-cham-chua-cham` | `--slate-300` | `#CBD5E1` | Chấm tròn `.dot-NONE` (chưa chấm điểm) |
| `--topbar-bg` | — | `rgba(250, 249, 246, 0.92)` | Nền kính mờ của `.topbar` (`backdrop-filter: blur(12px)`) |
| `--modal-backdrop` | — | `rgba(24, 24, 27, 0.45)` | Màn mờ sau `.modal-nen` (`backdrop-filter: blur(4px)`) |
| `--input-focus-ring` | — | `0 0 0 3px rgba(20, 70, 160, 0.14)` | Vòng sáng khi focus vào ô nhập / select / textarea |

### 2.3. Kiểm chứng Độ tương phản WCAG 2.1 (17/17 cặp đạt AA/AAA)

Tất cả các cặp màu chữ và nền thực tế trên giao diện đã được đo tự động theo công thức độ chói tương đối WCAG 2.1:

| Cặp màu (Chữ / Nền) | Tỷ lệ | Xếp hạng |
| --- | --- | --- |
| `--mau-chu` (`#18181B`) trên `--mau-trang` (`#FFFFFF`) | **`17.72:1`** | AAA |
| `--mau-chu` (`#18181B`) trên `--mau-nen` (`#FAF9F6`) | **`16.83:1`** | AAA |
| `#FFFFFF` trên `--mau-chinh-dam` (`#0E347A`) | **`11.73:1`** | AAA |
| `--mau-chinh-dam` (`#0E347A`) trên `--mau-chinh-nhat` (`#EDF2FC`) | **`10.45:1`** | AAA |
| `#FFFFFF` trên `--mau-chinh` (`#1446A0`) | **`8.70:1`** | AAA |
| `--mau-chinh` (`#1446A0`) trên `--mau-trang` (`#FFFFFF`) | **`8.70:1`** | AAA |
| `--mau-chu-phu` (`#52525B`) trên `--mau-trang` (`#FFFFFF`) | **`7.73:1`** | AAA |
| `--mau-chu-phu` (`#52525B`) trên `--mau-nen` (`#FAF9F6`) | **`7.34:1`** | AAA |
| `--mau-chu-phu` (`#52525B`) trên `--mau-nen-phu` (`#F3F1EC`) | **`6.85:1`** | AA |
| `--mau-loi` (`#B91C1C`) trên `--mau-trang` (`#FFFFFF`) | **`6.47:1`** | AA |
| `--mau-loi` (`#B91C1C`) trên `--mau-loi-nhat` (`#FDF1F1`) | **`5.86:1`** | AA |
| `--mau-thanh-cong` (`#15803D`) trên `--mau-trang` (`#FFFFFF`) | **`5.02:1`** | AA |
| `--mau-canh-bao` (`#B45309`) trên `--mau-trang` (`#FFFFFF`) | **`5.02:1`** | AA |
| `--mau-chu-nhe` (`#71717A`) trên `--mau-trang` (`#FFFFFF`) | **`4.83:1`** | AA |
| `--mau-canh-bao` (`#B45309`) trên `--mau-canh-bao-nhat` (`#FEF5E7`) | **`4.65:1`** | AA |
| `--mau-thanh-cong` (`#15803D`) trên `--mau-thanh-cong-nhat` (`#EEF8F1`) | **`4.62:1`** | AA |
| `--mau-chu-nhe` (`#71717A`) trên `--mau-nen` (`#FAF9F6`) | **`4.59:1`** | AA |

> Ghi chú: Với mọi nhãn trạng thái mới phát sinh ở `M1–M6` (ví dụ `.tt-*`), chỉ tái sử dụng đúng 5 cặp nền–chữ đã kiểm chứng trên để bảo đảm không rơi xuống dưới ngưỡng WCAG AA (`4.5:1`).

---

## 3. Typography & Thứ bậc Chữ (Tiếng Việt)

- **Phông tiêu đề & số lớn (`--font-display`):** `'Plus Jakarta Sans', 'Be Vietnam Pro', sans-serif` (weights: `600`, `700`, `800`; `letter-spacing: -0.025em`, logo thương hiệu `-0.03em`).
- **Phông thân bài & điều khiển (`--font-sans`):** `'Be Vietnam Pro', 'Segoe UI', system-ui, sans-serif` (weights: `400`, `500`, `600`, `700`; gốc `16px`, `line-height: 1.55`).
- **Đường dẫn Google Fonts tham chiếu:**
  ```html
  <link href="https://fonts.googleapis.com/css2?family=Be+Vietnam+Pro:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  ```

### Thang 9 cỡ chữ thực tế

| Cấp / Biến | Cỡ chữ | Phông & Độ đậm | Line-height | Nơi sử dụng thực tế |
| --- | --- | --- | --- | --- |
| `--text-display` | **`46px`** | `Plus Jakarta Sans` `800` | `1` | Điểm AI lớn `.score-big` ở trang chi tiết lead (`M5`) |
| `--text-3xl` | **`28px`** | `Plus Jakarta Sans` `800` | `1.2` | Tiêu đề trang `H1` (`.page-head h1`), số KPI lớn (`.metric-num`) |
| `--text-2xl` | **`22px`** | `Plus Jakarta Sans` `800` | `1.25` | Tên khách hàng trên đầu cột hồ sơ `.dossier-head h1` |
| `--text-xl` | **`19px`** | `Plus Jakarta Sans` `700` | `1.3` | Tiêu đề hộp thoại `.modal-dau h2` |
| `--text-lg` | **`17px`** | `Plus Jakarta Sans` `700`/`800` | — | Logo `.brand` (`800`), tiêu đề khối `.panel h2` (`700`) |
| `--text-base` | **`16px`** | `Be Vietnam Pro` `400` | `1.55` | Văn bản thân gốc trên `html, body` và `.nut-lon` |
| `--text-md` | **`15px`** | `Be Vietnam Pro` `400`/`500`/`700` | `1.55` | Mô tả đầu trang `.page-desc` (`max-width: 66ch`), `.stage-head h2`, `.cmd-input`, `.score-denom` |
| `--text-sm` | **`14px`** | `Be Vietnam Pro` `400`/`500`/`600` | `1.5`–`1.55` | Nút, ô nhập, bảng dữ liệu, tab, nav-pill, thông báo, nội dung chi tiết |
| `--text-xs` | **`13px`** | `Be Vietnam Pro` `500`/`600` | `1.4`–`1.5` | **Sàn tối thiểu tuyệt đối:** tiêu đề cột `th`, `.tag`, `.nhan`, `.kbd`, nhãn trường `label`, bộ đếm ký tự, `.row-sub`, `.metric-label` |

### Quy tắc chữ (Named Typography Rules)
- **Quy tắc Số thẳng cột (`tabular-nums`).** Gắn class `.num` lên mọi điểm số (`93/100`), giá tiền (`3,25 tỷ`), tỷ lệ phần trăm (`28,4%`), ngày giờ (`28/12 · 09:30`), bộ đếm (`0/450`) và số KPI để tránh lệch cột khi đọc hoặc cập nhật.
- **Quy tắc Không viết hoa toàn bộ tiếng Việt.** Không sử dụng `text-transform: uppercase` cho tiêu đề cột, nhãn trường hay badge vì dấu tiếng Việt ở chữ in hoa làm giảm tốc độ quét mắt.

---

## 4. Bố cục, Hệ lưới, Khoảng cách, Bo góc, Độ nổi, Z-index & Responsive

### 4.1. Khung trang & Các hệ lưới thực tế

| Thành phần / Lưới | Thông số desktop | Mô tả & Module dùng |
| --- | --- | --- |
| `.topbar` | `height: 64px`, `padding: 0 28px`, `grid-template-columns: auto 1fr auto`, `gap: 16px`, sticky `top: 0` | Thanh lệnh trên cùng chứa Logo, `nav-dock` 5 mục giữa, cụm nút phải (`Trạng thái`, `Xem DS`, `⌘K`, Avatar) |
| `.canvas` | `max-width: 1360px`, `margin: 0 auto`, `padding: 30px 28px 64px` | Khung nội dung chính (không bị co hẹp bởi Left Sidebar) |
| `.toolbar` | `grid-template-columns: 1.6fr 1fr 1fr 1fr`, `gap: 10px`, `margin-bottom: 12px` | Hàng tìm kiếm + 3 dropdown lọc / sắp xếp (`M1`, `M2`, `M6`) |
| `.detail-grid` | `grid-template-columns: 340px minmax(0, 1fr)`, `gap: 28px` | Trang chi tiết riêng 2 cột: hồ sơ trái cố định `340px` + vùng thao tác phải (`M2 + M5`, tái dùng cho `M3`) |
| `.analysis-grid` | `grid-template-columns: 1fr 1fr`, `gap: 20px` | Lưới 2 cột phân tích điểm AI (5 thanh tiêu chí + lý do/gợi ý hành động) |
| `.pipeline-grid` | `grid-template-columns: repeat(4, minmax(0, 1fr))`, `gap: 14px` | Bảng Kanban 4 giai đoạn cơ hội (`M3`, `BR-04`) |
| `.two-col` | `grid-template-columns: 1.2fr 1fr`, `gap: 20px` | Bố cục báo cáo KPI (`M4`): phễu bên trái + bảng nguồn bên phải |
| `.states-grid` | `grid-template-columns: repeat(3, minmax(0, 1fr))`, `gap: 16px` | Lưới trình bày 3 trạng thái bắt buộc (trang Xem DS) |
| `.form-luoi` / `.form-luoi-2` | `repeat(3, 1fr)` / `repeat(2, 1fr)`, `gap: 12px` | Lưới trường trong modal soạn tin (`Mục đích`, `Giọng điệu`, `Kênh`) & modal tách văn bản |

### 4.2. Khoảng cách & Bo góc

- **Khoảng cách thực tế hay dùng:** `4px` (padding `.nav-dock`), `6px` (khoảng cách nhãn–input, `.sample-row`), `8px` (gap trong nút/chip/alert), `10px` (gap `.toolbar`, `.hang-nut`, `.score-actions`), `12px` (gap `.form-luoi`, `.meter-list`), `14px` (gap `.pipeline-grid`, padding `.stage-col`/`.deal-item`), `16px` (gap `.states-grid`, `.topbar`, padding `.modal` footer), `20px` (gap `.ops-col`, `.analysis-grid`, `.two-col`, `.metric-ribbon` margin-bottom), `24px` (padding `.panel` / `.modal`, `.page-head` margin-bottom), `28px` (gap `.detail-grid`, padding ngang `.topbar`/`.canvas`).
- **Thang bo góc:**

| Giá trị | Biến | Áp dụng |
| --- | --- | --- |
| `5px` | `--radius-kbd` | Phím tắt `.kbd` (`⌘K`, `ESC`) |
| `6px` | `--radius-tag` | Nhãn trạng thái `.tag` / `.nhan` |
| `8px` | `--bo-goc-nho` (`--radius-sm`) | Nút bấm, input, select, textarea, `.deal-item`, `.alert-box`, `.toast`, `.brand-mark`, `.nav-pill`, `.top-btn`, `.nut-dong`, `.preview-score-bar` |
| `10px` | `--bo-goc` (`--radius-md`) | `.surface`, `.panel`, `.the`, `.metric-ribbon`, `.dossier`, `.stage-col`, `.user-popover`, `.state-box`, `.rong` |
| `12px` | `--radius-dock` | Thanh nhóm điều hướng `.nav-dock` |
| `14px` | `--radius-modal` | Hộp thoại `.modal` |
| `999px` | `--radius-pill` | `.avatar-btn`, thanh `.meter`, scrollbar thumb |
| `50%` | `--radius-circle` | `.avatar`, chấm `.dot`, vòng xoay `.spinner` |

### 4.3. Lớp chồng (`z-index`) & Breakpoints Responsive

| Lớp | `z-index` | Thành phần |
| --- | --- | --- |
| Thanh điều hướng | `30` | `.topbar` (sticky, kính mờ `blur(12px)`) |
| Menu nổi cục bộ | `40` | `.user-popover` |
| Hộp thoại & màn mờ | `60` | `.modal-nen` (`blur(4px)`) |
| Thông báo tạm | `70` | `.toast` (góc dưới phải `24px`) |

| Điểm ngắt (Media query) | Hành vi bố cục chính xác |
| --- | --- |
| **`max-width: 1120px`** (Tablet / Laptop nhỏ) | Gộp `.detail-grid`, `.analysis-grid`, `.two-col`, `.states-grid` về `1fr`; `.pipeline-grid` về `2` cột; `.toolbar` về `2` cột; ẩn tên bên cạnh `.avatar` (chỉ giữ vòng chữ cái `HT`) |
| **`max-width: 780px`** (Mobile) | `.topbar` chuyển `height: auto`, `padding: 10px 14px`, `.nav-center` xuống hàng full-width cuộn ngang; `.canvas` giảm `padding: 20px 16px 48px`; `.toolbar`, `.pipeline-grid`, `.form-luoi`, `.form-luoi-2` về `1` cột; `.toggle-fallback` bỏ `margin-left: auto` |
| **`prefers-reduced-motion: reduce`** | Tắt/rút toàn bộ `animation-duration` và `transition-duration` xuống `0.01ms` |

---

## 5. Chuyển động (Motion) & Biểu tượng (Iconography)

| Tương tác | Thời lượng | Easing | Thuộc tính |
| --- | --- | --- | --- |
| Hover/focus nút, pill, input, hàng bảng | `140ms` | `ease` | `background-color`, `border-color`, `color`, `box-shadow` |
| Hiện/ẩn lớp mờ modal & toast | `160ms` | `ease` | `opacity`, `visibility` |
| Modal trượt nhẹ vào (`translateY(8px) scale(0.99)` → `0, 1`) | `180ms` | `cubic-bezier(0.16, 1, 0.3, 1)` | `transform` |
| Thanh tiến độ `.meter > div` cập nhật | `220ms` | `ease` | `width` |
| Vòng xoay tải `.spinner` | `0.75s` | `linear infinite` | `transform: rotate` |

**Quy chuẩn Biểu tượng:**
- Chỉ sử dụng **SVG inline đơn sắc** kế thừa `currentColor`, kích thước mặc định `.icon`: `17×17px`, `flex-shrink: 0`, `stroke-width: 1.8` (`2.2` cho logo `.brand-mark`).
- Biểu tượng trang trí nằm cạnh chữ luôn gắn `aria-hidden="true"`. Nút chỉ có biểu tượng (`.nut-dong`, `#btn-open-cmd`) bắt buộc có `aria-label` tiếng Việt rõ nghĩa.
- **Tuyệt đối không** dùng emoji hoặc icon lấp lánh (*sparkle*) làm biểu tượng giao diện hay dấu hiệu tính năng AI.

---

## 6. Đặc tả Bộ Component Dùng chung (11 nhóm)

### 6.1. Top Floating Command Bar (`.topbar`)
- Bố cục 3 phần: Trái (Logo `.brand` `30×30px` bo `8px` nền `--mau-chinh`), Giữa (`.nav-dock` nền `--mau-nen-phu` chứa các `.nav-pill` cao `38px`), Phải (`.top-btn` `Trạng thái`, `Xem DS`, `⌘K` cao `38px` + `.avatar-btn` gồm `.avatar` `32×32px`).
- **Mục menu đang mở (`.nav-pill.active`):** nền `#FFFFFF`, viền `--mau-vien`, chữ `--mau-chinh-dam` `font-weight: 600`, bóng `--bong-nho`.
- **Avatar Popover (`.user-popover`):** rộng `240px`, hiện tên đầy đủ, vai trò + đội kinh doanh (`BR-02`) và nút `Đăng xuất` (`.nut-nguy .nut-nho .nut-full`).
- **Thanh ngăn trạng thái (`.state-drawer`):** mặc định ẩn, bấm `Trạng thái` sẽ mở ra ngay dưới `.topbar` để kiểm tra 4 trạng thái UI (`Mặc định`, `Đang tải`, `Chưa có dữ liệu`, `Không có quyền`) và công tắc demo chế độ dự phòng.

### 6.2. Metric Ribbon (`.metric-ribbon`)
- Thẻ ngang liền mạch nền `#FFFFFF`, viền `--mau-vien`, bo `10px`, chia các ô `.metric-cell` (`flex: 1 1 180px`, `padding: 16px 22px`, đường ngăn dọc `--mau-vien`).
- Khi nhấn được để lọc nhanh (như danh sách lead `M2+M5`): hover nền `--mau-nen`, trạng thái active nền `--mau-chinh-nhat`.
- Cấu trúc mỗi ô: `.metric-label` (`13px`), `.metric-num.num` (`28px` đậm `800`), `.metric-sub` (`13px` màu `--mau-chu-nhe`). Hỗ trợ 4 lớp màu số liệu: `.c-nong` (`--mau-loi`), `.c-am` (`--mau-canh-bao`), `.c-ok` (`--mau-thanh-cong`), `.c-chinh` (`--mau-chinh`).

### 6.3. Nút bấm (Buttons)

**Biến thể & Kích thước:**

| Class | Cao tối thiểu | Padding ngang | Nền / Chữ / Viền | Dùng khi nào |
| --- | --- | --- | --- | --- |
| `.nut` | `44px` | `18px` | `#1446A0` / `#FFFFFF` / trong suốt | Hành động chính duy nhất mỗi vùng (tạo mới, lưu, chấm điểm AI, duyệt bản nháp) |
| `.nut .nut-phu` | `44px` | `18px` | `#FFFFFF` / `#18181B` / `#D1CCC2` | Hành động phụ (soạn tin, hủy, cập nhật ghi chú) |
| `.nut .nut-nguy` | `44px` | `18px` | `#FFFFFF` / `#B91C1C` / `#E8C0C0` | Hành động rủi ro/xóa (`Bỏ bản nháp`, `Đăng xuất`, `Thử lại` trong hộp lỗi) |
| `.nut .nut-lon` | **`56px`** | `18px` | Kế thừa biến thể, `width: 100%` | CTA chính toàn chiều rộng (màn Đăng nhập `M1`, xác nhận trên mobile) |
| `.nut .nut-nho` | `36px` | `12px` | Kế thừa biến thể, chữ `13px` | Hành động gọn trong dòng bảng / hộp thoại trạng thái |
| `.nut .nut-chu` | `36px` | `10px` | Trong suốt / `#1446A0` / không viền | Thao tác bảng nhẹ (`Phân quyền`, `Chỉnh sửa`, `Mở khóa`, `Sao chép`) |
| `.nut-dong` | `40×40px` | `0` | Trong suốt / `#52525B` | Nút đóng hộp thoại góc trên phải |

**Ma trận 6 trạng thái tương tác:**

| Trạng thái | Chính (`.nut`) | Phụ (`.nut-phu`) | Nguy hiểm (`.nut-nguy`) |
| --- | --- | --- | --- |
| Default | Nền `#1446A0`, chữ `#FFFFFF` | Nền `#FFFFFF`, viền `#D1CCC2` | Nền `#FFFFFF`, chữ `#B91C1C`, viền `#E8C0C0` |
| Hover | Nền `#0E347A` | Nền `#F3F1EC`, viền `#B8B2A6` | Nền `#FDF1F1` |
| Focus-visible | `outline: 2px solid #1446A0; outline-offset: 2px` | Giống chính | Giống chính |
| Active | Duy trì `#0E347A` (không giật kích thước) | Duy trì `#F3F1EC` | Duy trì `#FDF1F1` |
| Disabled | `opacity: 0.45`, `cursor: not-allowed` | `opacity: 0.45`, `cursor: not-allowed` | `opacity: 0.45`, `cursor: not-allowed` |
| Loading | `disabled` + nhãn tiếng Việt rõ (`Đang phân tích...`, `Đang tạo bản nháp...`) | `disabled` | `disabled` |

### 6.4. Ô nhập liệu & Biểu mẫu (`.o-input`, `.o-select`, `.truong`)
- **Kích thước:** `min-height: 44px`, `padding: 0 14px` (riêng `textarea`: `padding: 10px 14px`, `resize: vertical`, `line-height: 1.55`).
- **Ô tìm kiếm (`.o-tim`):** icon kính lúp tuyệt đối bên trái `13px`, input `padding-left: 38px`.
- **Select:** ẩn mũi tên gốc (`appearance: none`), thay bằng chevron SVG stroke `#52525B` căn phải `12px`, `padding-right: 36px`.
- **Focus:** đổi viền sang `#1446A0` + vòng sáng `0 0 0 3px rgba(20, 70, 160, 0.14)`.
- **Nhãn & Kiểm lỗi:** Mọi trường phải có `<label for="...">` hiển thị rõ (`13px` đậm `600`, không dùng placeholder thay label). Lỗi trường hiển thị ngay dưới ô bằng `.loi-truong` (`#B91C1C`, `13px` đậm). Bộ đếm ký tự `.dem-ky-tu.num` căn phải, đổi màu đỏ (`.vuot`) khi vượt ngưỡng (`200` ghi chú thêm, `200` SMS, `450` Zalo/Email, `600` văn bản tách hồ sơ).

### 6.5. Bảng dữ liệu & Bề mặt (`.surface`, `.panel`)
- `.surface` bao bảng dữ liệu với `overflow-x: auto` trên mobile. `table` rộng `100%`, `border-collapse: collapse`, chữ `14px`.
- Header `th`: nền `--mau-nen-phu` (`#F3F1EC`), chữ `--mau-chu-phu` `13px` đậm `600`, `padding: 14px 18px`, `white-space: nowrap`.
- Ô dữ liệu `td`: `padding: 14px 18px`, kẻ đáy `1px solid #E6E3DC` (dòng cuối bỏ viền đáy). Số/giá/thao tác căn phải (`.col-right`).
- Dòng tương tác (`.row-item`): hover nền `#F7F6F2`. Dòng ngoài phạm vi đội (`.ngoai-pham-vi` theo `BR-02`): nền `#FAF9F6`, tên hạ xuống `--mau-chu-phu`.

### 6.6. Nhãn trạng thái & Hệ màu Nghiệp vụ (`.tag`, `.nhan`, `.muc-*`, `.tt-*`)

Mọi nhãn đều cao gọn, bo `6px`, `padding: 3px 10px`, chữ `13px` đậm, `white-space: nowrap`. Kết hợp thêm chấm tròn `.dot-indicator` (`8px`) ở cột điểm bảng lead để không chỉ dựa vào màu sắc.

| Nhóm nghiệp vụ | Class / Mã | Màu nền / Màu chữ | Nhãn hiển thị gợi ý |
| --- | --- | --- | --- |
| **Điểm AI (`BR-05`)** | `.muc-NONG` / `.dot-NONG` | `#FDF1F1` / `#B91C1C` | `Nóng` (`75–100` điểm) |
| **Điểm AI (`BR-05`)** | `.muc-AM` / `.dot-AM` | `#FEF5E7` / `#B45309` | `Ấm` (`45–74` điểm) |
| **Điểm AI (`BR-05`)** | `.muc-LANH` / `.dot-LANH` | `#F3F1EC` / `#52525B` (chấm `#64748B`) | `Lạnh` (`0–44` điểm) |
| **Chưa chấm** | `.dot-NONE` + `.tag-trung` | `#F3F1EC` / `#52525B` (chấm `#CBD5E1`) | `Chưa chấm` |
| **Lead (`BR-04`)** | `.tt-MOI`, `.tt-DANG_CHAM_SOC` | `#EDF2FC` / `#0E347A` | `Mới`, `Đang chăm sóc` |
| **Lead (`BR-04`)** | `.tt-CO_NHU_CAU` | `#FEF5E7` / `#B45309` | `Có nhu cầu` |
| **Lead (`BR-04`)** | `.tt-DA_CHUYEN_CO_HOI` | `#EEF8F1` / `#15803D` | `Đã chuyển cơ hội` |
| **Lead (`BR-04`)** | `.tt-KHONG_PHU_HOP` | `#F3F1EC` / `#52525B` | `Không phù hợp` |
| **Cơ hội (`BR-04`)** | `.tt-TIEP_CAN`, `.tt-HEN_XEM` | `#EDF2FC` / `#0E347A` | `Tiếp cận`, `Hẹn xem` |
| **Cơ hội (`BR-04`)** | `.tt-DAT_COC` | `#FEF5E7` / `#B45309` | `Đặt cọc` |
| **Cơ hội (`BR-04`)** | `.tt-CHOT_THANH_CONG` | `#EEF8F1` / `#15803D` | `Chốt thành công` |
| **Cơ hội (`BR-04`)** | `.tt-THAT_BAI` | `#FDF1F1` / `#B91C1C` | `Thất bại` |
| **Tin nhắn AI (`BR-09`)** | `.tt-NHAP` | `#FEF5E7` / `#B45309` | `Bản nháp` |
| **Tin nhắn AI (`BR-09`)** | `.tt-DA_DUYET` | `#EEF8F1` / `#15803D` | `Đã duyệt` |
| **Tin nhắn AI (`BR-09`)** | `.tt-BO` | `#F3F1EC` / `#52525B` | `Đã bỏ` |
| **Tài khoản (`M1`) & Giỏ hàng (`M6`)** | `.tag-ok` / `.tag-am` / `.tag-trung` | Bộ cặp màu tương ứng ở trên | `Đang hoạt động`, `Còn hàng`, `Đang giữ chỗ`, `Tạm khóa`, `Đã bán` |

### 6.7. Hộp thông báo & Toast (`.alert-box`, `.bao-ok`, `.bao-loi`, `.toast`)
- Inline alert: `padding: 12px 14px`, bo `8px`, icon `17px` căn đầu dòng, chữ `14px`, `line-height: 1.5`.
  - `.alert-ok` / `.bao-ok`: nền `#EEF8F1`, chữ `#15803D`, viền `#BFE3C9`.
  - `.alert-warn`: nền `#FEF5E7`, chữ `#B45309`, viền `#F3D5A8` *(bắt buộc xuất hiện trong modal soạn tin `BR-09` và modal tách văn bản trước khi lưu)*.
  - `.alert-err` / `.bao-loi`: nền `#FDF1F1`, chữ `#B91C1C`, viền `#EBC2C2`.
- Toast (`.toast`): cố định `right: 24px; bottom: 24px`, `max-width: 390px`, `z-index: 70`, bóng `--bong-noi`, `role="status"`, `aria-live="polite"`.

### 6.8. Hộp thoại Modal & Thanh lệnh nhanh `⌘K` (`.modal-nen`, `.modal`)
- Nền phủ `.modal-nen`: `rgba(24, 24, 27, 0.45)` + `backdrop-filter: blur(4px)`, `z-index: 60`, `padding: 16px`.
- Ba kích thước tiêu chuẩn:
  - `.cmd-box` (`540px`): thanh lệnh nhanh `⌘K`, đặt cách đỉnh `10vh`, danh sách tối đa `320px`.
  - Modal biểu mẫu chuẩn (`660px`): *Soạn tin nhắn chăm sóc*.
  - Modal tách dữ liệu nhiều trường (`680px`): *Điền hồ sơ nhanh từ văn bản / Cập nhật nhanh từ ghi chú*.
- Khung: bo `14px`, `padding: 24px`, `max-height: 92vh`, `overflow-y: auto`, viền `#D1CCC2`, bóng `--bong-noi`. Header `.modal-dau` có đường kẻ đáy `--mau-vien`.
- A11y bắt buộc: `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, hỗ trợ đóng bằng phím `Escape` hoặc bấm ra ngoài nền phủ.

### 6.9. Bố cục Trang chi tiết 2 cột (`.detail-grid`)
- **Thanh điều hướng phụ (`.detail-bar`):** trái là `.back-btn` quay về danh sách; phải là dropdown chuyển nhanh hồ sơ (`min-width: 230px`, `min-height: 38px`).
- **Cột trái (`.dossier`, `340px`):** tên hồ sơ (`22px` đậm `800`), danh sách `<dl class="detail-dl">` cặp nhãn `13px` / giá trị `14px` cách nhau đường kẻ mảnh, ghi chú bảo mật `.privacy-note` màu `--mau-thanh-cong`, nút hành động cập nhật nhanh.
- **Cột phải (`.ops-col`, gap `20px`):**
  1. `.score-banner`: điểm lớn `.score-big` (`46px` đậm `800`) cạnh nhãn mức độ bên trái, cụm nút hành động (`Chấm lại AI`, `Soạn tin nhắn`) bên phải.
  2. `.analysis-grid`: 2 thẻ ngang — trái gồm 5 thanh tiến độ `.meter` (`height: 6px`, nền `#F3F1EC`, thanh filled `#1446A0`), phải gồm danh sách lý do `.reason-list` + khối `.next-action` (nền `#EDF2FC`, viền `#CFDDF6`).
  3. `.panel` lịch sử có `.tab-bar` (`Lần chấm điểm`, `Tin nhắn nháp`, `Cơ hội liên kết`), mỗi tab cao `42px`, gạch chân `2px solid #1446A0` khi active.

### 6.10. Bảng Pipeline 4 cột (`M3`) & Biểu đồ Phễu KPI (`M4`)
- **Pipeline (`.pipeline-grid`):** 4 cột `.stage-col` (nền `#F3F1EC`, viền `#E6E3DC`, bo `10px`, padding `14px`). Mỗi thẻ cơ hội `.deal-item` nền `#FFFFFF`, bo `8px`, padding `14px`, hover đổi viền sang `#1446A0`, chân thẻ `.deal-foot` hiển thị giá trị dự kiến `.deal-val` màu `--mau-chinh-dam`.
- **Phễu KPI (`.funnel-row`):** tái sử dụng thanh `.meter` (`height: 6px`), dòng trên `.funnel-top` căn 2 đầu (tên bước trái, số lượng & phần trăm `.num` phải); bước cuối (*Chốt thành công*) đổi màu thanh filled sang `--mau-thanh-cong`.

### 6.11. Ba Trạng thái Màn hình Bắt buộc + Trạng thái 403 (`BR-02`)

Mọi màn hình dữ liệu của cả 6 module **bắt buộc** triển khai đủ 3 trạng thái đầu; mọi endpoint có phân quyền theo đội/vai trò triển khai thêm trạng thái 403:

| Trạng thái | Class & Thành phần | Nội dung / Hành vi chuẩn |
| --- | --- | --- |
| **1. Đang tải** | `.state-box` + `.spinner` (`26×26px`) | Hiện `"Đang tải..."` (hoặc `"Đang phân tích dữ liệu khách hàng..."` ở M5). Tạm khóa nút gửi để tránh gọi lặp API |
| **2. Rỗng** | `.rong` / `.state-empty` (nền `#FAF9F6`, viền đứt `#D1CCC2`) | Câu giải thích ngắn gọn + CTA rõ ràng (ví dụ `"Tạo hồ sơ đầu tiên"`, `"Xóa bộ lọc"`, `"Chấm điểm ngay"`) |
| **3. Lỗi** | `.bao-loi` / `.state-error` (nền `#FDF1F1`, chữ `#B91C1C`, viền `#E8C0C0`) | Hiển thị đúng thông báo tiếng Việt từ trường `{ loi }` của API, **không lộ stack trace**, kèm nút `"Thử lại"` |
| **4. Không có quyền (`403`)** | `.state-error` / `.alert-err` (`BR-02`) | `"Bạn không có quyền thao tác trên hồ sơ thuộc đội kinh doanh khác."` kèm nút quay về danh sách |

---

## 7. Bản đồ Ứng dụng Design System cho Cả 6 Module (`M1–M6`)

| Module & Phụ trách | Route dự kiến | Mục điều hướng trên `.nav-dock` | Mẫu bố cục & Component tái sử dụng | Trạng thái / Lưu ý riêng |
| --- | --- | --- | --- | --- |
| **M1 — Tài khoản, phân quyền & đội KD** *(Trà Mi)* | `/dang-nhap`, `/quan-ly/doi-ngu` | `Đội ngũ` + Avatar Popover `Đăng xuất` | Đăng nhập: `.panel` trung tâm + `.nut-lon` (`56px`). Quản trị: `.page-head` + `.surface` bảng + modal thêm/phân quyền + `.tag-ok` / `.tag-trung` | Đăng nhập sai trả chung `.bao-loi` (`401`); khóa tài khoản đối chiếu server |
| **M2 — Khách tiềm năng & nguồn** *(Diệu Minh)* | `/quan-ly/khach-tiem-nang` | `Khách tiềm năng` | `.page-head` + `.metric-ribbon` + `.toolbar` (tìm + 3 lọc) + `.surface` bảng + nhãn `.tt-*` (`BR-04`) | Chặn trùng SĐT 10 số trả `.loi-truong` / `.bao-loi` (`409`, `BR-01`) |
| **M3 — Cơ hội bán hàng & lịch hẹn** *(Yến Nhi)* | `/quan-ly/co-hoi` | `Cơ hội & Lịch hẹn` | `.page-head` + `.pipeline-grid` 4 cột (`.stage-col`, `.deal-item`) + `.surface` bảng lịch hẹn sắp tới + `.tt-*` | Không cho chuyển giai đoạn nhảy cóc bất hợp lệ (`409`, `BR-04`) |
| **M4 — Báo cáo KPI nhân viên** *(Huỳnh Như)* | `/quan-ly/bao-cao` | `Báo cáo KPI` | `.page-head` (chọn khoảng ngày) + `.metric-ribbon` 4 KPI + `.two-col` (`.funnel-row` + bảng nguồn) | Giới hạn khoảng ngày `<= 92` ngày, múi giờ `UTC+7` (`BR-10`) |
| **M5 — AI chấm điểm, tách ghi chú & soạn tin** *(Văn Trường)* | `/quan-ly/lead/[id]` (+ modal từ danh sách) | Mở từ `Khách tiềm năng` | `.detail-grid` (`340px` + ops) + `.score-banner` + `.analysis-grid` + `.tab-bar` + Modal Soạn tin (`660px`) + Modal Tách văn bản (`680px`) | Ẩn SĐT/email trước khi gửi AI; luôn hiện `.alert-warn` duyệt trước gửi (`BR-09`); không lộ thuật ngữ dev |
| **M6 — Module bổ sung** *(Lan Thảo)* | `/quan-ly/gio-hang` *(theo mẫu concept hiện tại)* | `Giỏ hàng BĐS` *(chờ GV duyệt `REQ-10`)* | `.page-head` + `.surface` bảng sản phẩm (hoặc lịch sử chăm sóc/nhắc việc nếu chốt PA B) + `.tag-ok` / `.tag-am` / `.tag-trung` | **Lưu ý:** tên mục & bảng dữ liệu chính thức cập nhật sau khi GV duyệt trước `26/12/2026` |

---

## 8. Hướng dẫn Tích hợp vào Next.js (`src/app/globals.css` & `layout.tsx`)

1. **Nạp font bằng `next/font/google`** trong `src/app/layout.tsx` để tránh nhấp nháy font (CLS = 0):
   ```tsx
   import { Be_Vietnam_Pro, Plus_Jakarta_Sans } from 'next/font/google';

   const beVietnamPro = Be_Vietnam_Pro({
     subsets: ['vietnamese', 'latin'],
     weight: ['400', '500', '600', '700'],
     variable: '--font-sans-loaded',
   });
   const plusJakartaSans = Plus_Jakarta_Sans({
     subsets: ['vietnamese', 'latin'],
     weight: ['600', '700', '800'],
     variable: '--font-display-loaded',
   });
   ```
   Gắn `${beVietnamPro.variable} ${plusJakartaSans.variable}` lên thẻ `<html lang="vi">` và ánh xạ vào `--font-sans` / `--font-display` trong `src/app/globals.css`.
2. **Dùng chung token:** Copy hoặc `@import` nội dung [`docs/02_ThietKe/design-tokens.css`](design-tokens.css) vào đầu `src/app/globals.css`. Mọi component mới tham chiếu `var(--mau-*)`, `var(--bo-goc*)`, `var(--text-*)`, không hardcode hex rời rạc.
3. **Quy ước đặt tên (khớp `GEMINI.md`):** Biến CSS & class nghiệp vụ dùng tiếng Việt không dấu (`--mau-chinh`, `.nut`, `.nut-lon`, `.bao-loi`, `.rong`, `.muc-NONG`), hằng số trạng thái dùng `UPPER_SNAKE_CASE`.

---

## 9. Nguyên tắc Nên / Không nên (Do's & Don'ts)

### Nên (Do)
- **Nên** giữ nền trang `#FAF9F6`, thẻ trắng `#FFFFFF` và viền `#E6E3DC` để toàn bộ 6 module liền mạch như một sản phẩm thống nhất.
- **Nên** gắn class `.num` (`tabular-nums`) lên mọi cột điểm, giá BĐS, KPI, bộ đếm ký tự và mốc ngày giờ.
- **Nên** giữ tối thiểu `13px` cho mọi nhãn phụ và `>= 44px` chiều cao cho nút/input/select (`56px` cho `.nut-lon`).
- **Nên** kết hợp biểu tượng/chấm tròn + chữ rõ nghĩa bên cạnh màu sắc (ví dụ chấm đỏ + *"Nóng · 93/100"*) để người mù màu vẫn đọc được.
- **Nên** viết đủ 3 trạng thái (`Đang tải`, `Rỗng`, `Lỗi`) cho mọi màn hình lấy dữ liệu API.

### Không nên (Don't)
- **Không** tự chế lại mã màu xanh khác (`#1565C0`, `#2563EB`...) hay font khác (`Inter`, `Arial`) khi xây từng module lẻ.
- **Không** gắn lại Left Sidebar làm co hẹp bảng dữ liệu và bảng Pipeline 4 cột (`M3`).
- **Không** dùng `font-size: 12px` trở xuống hoặc `text-transform: uppercase` cho chữ tiếng Việt.
- **Không** dùng bóng đổ nặng trên thẻ dữ liệu nằm tĩnh; bóng `--bong-noi` chỉ dành cho `popover`, `modal`, `toast`.
- **Không** dùng emoji hoặc icon *sparkle* thay SVG đơn sắc, và **không** phơi mã trạng thái dev (`NHAP`, `QUY_TAC`, `HTTP 403`, `Fallback`) lên giao diện người dùng cuối.

---

## 10. Checklist Kiểm duyệt UI trước khi mở PR

Mọi thành viên (và VT3 khi review) đối chiếu nhanh 12 mục này trước khi gộp code vào `main`:

- [ ] Dùng biến từ `design-tokens.css` / `globals.css`, không hardcode màu ngoài bảng token.
- [ ] Cặp font đúng `Plus Jakarta Sans` (tiêu đề/số lớn) + `Be Vietnam Pro` (thân/bảng/form).
- [ ] Không có chữ nào nhỏ hơn `13px`; không dùng `text-transform: uppercase` cho nhãn tiếng Việt.
- [ ] Nút chính, input, select đạt `min-height: 44px` (`.nut-lon` đạt `56px`).
- [ ] Mọi cột số/điểm/giá/ngày giờ/bộ đếm đều gắn `.num` (`tabular-nums`).
- [ ] Tương phản chữ/nền đạt tối thiểu WCAG AA (`4.5:1`), chỉ dùng cặp đã kiểm chứng ở mục 2.3.
- [ ] Mọi màn hình dữ liệu có đủ **3 trạng thái**: Đang tải (`.spinner`), Rỗng (`.rong`), Lỗi (`.bao-loi`).
- [ ] Modal có `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, đóng được bằng phím `Escape`.
- [ ] Icon chỉ dùng SVG inline đơn sắc `17px`, có `aria-hidden="true"` (hoặc `aria-label` nếu là nút icon).
- [ ] Không có emoji, icon *sparkle* hay thuật ngữ kỹ thuật dev trên màn hình người dùng.
- [ ] Kiểm tra hiển thị không tràn ngang ở cả `1440px`, `<= 1120px` và `<= 780px` (mobile).
- [ ] Tôn trọng `@media (prefers-reduced-motion: reduce)` và hiển thị rõ vòng `focus-visible` khi nhấn `Tab`.
