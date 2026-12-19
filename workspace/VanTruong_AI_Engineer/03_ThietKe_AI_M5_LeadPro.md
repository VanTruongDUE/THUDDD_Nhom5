# Thiết kế Kỹ thuật AI — Module M5 (`LeadPro`)

- **Người viết:** Hồ Văn Trường (VT6 – AI Engineer)
- **Quyết định liên quan:** `D-04` (`docs/00_QuanLy/decision-log.md`)

## 1. Kiến trúc Hybrid (An toàn – Kiểm thử được – Có đường lùi)

```mermaid
flowchart LR
  UI["UI LeadPro (Card AI / Modal Soạn tin)"] --> API["API M5 (/api/ai/*)"]
  API --> AUTH["Kiểm tra phiên & quyền đội KD (BR-02)"]
  AUTH --> ENGINE["Engine quy tắc server (tinhDiemLead / mauTinQuyTac)"]
  ENGINE --> CHECK{"Đủ dữ liệu & có AI_API_KEY?"}
  CHECK -- Không --> FALLBACK["Trả kết quả QUY_TAC"]
  CHECK -- Có --> LLM["Gọi Gemini API (gemini-4-hydrogen, timeout 15s, JSON)"]
  LLM --> GUARD["Guardrail hậu kỳ (khớp điểm, chống bịa giá/chiết khấu, ép canDuyetTruocGui=true)"]
  GUARD -- Đạt --> SAVE["Lưu DanhGiaAILead / TinNhanAI (cheDo = LLM)"]
  GUARD -- Trượt / Lỗi --> FALLBACK
  FALLBACK --> SAVE2["Lưu cheDo = QUY_TAC"]
```

## 2. Công thức Chấm điểm Server (`src/lib/ai/chamDiem.ts` — `BR-05`)

| Tiêu chí | Điểm tối đa | Quy tắc tính điểm |
| --- | --- | --- |
| 1. Ngân sách & phù hợp phân khúc | `25` | Chưa có = `0` (`thieuDuLieu`); có ngân sách rõ = `15`; khớp phân khúc sàn (mặc định ≥ 1,5 tỷ hoặc dải dự án) = `25` |
| 2. Thời gian dự kiến mua | `25` | Chưa rõ = `0` (`thieuDuLieu`); `> 6 tháng` = `8`; `3–6 tháng` = `15`; `1–3 tháng` = `20`; `< 30 ngày` = `25` |
| 3. Số lần tương tác/phản hồi | `20` | `0 lần` = `0`; `min(soLanTuongTac * 4, 20)` |
| 4. Độ mới tương tác gần nhất | `15` | Chưa tương tác = `0`; `≤ 3 ngày` = `15`; `4–7 ngày` = `11`; `8–14 ngày` = `7`; `15–30 ngày` = `3`; `> 30 ngày` = `0` |
| 5. Chất lượng nguồn | `15` | `GIOI_THIEU` = `12`; `SU_KIEN` / `WEBSITE` = `10`; `ZALO` = `8`; `FACEBOOK` = `6`; `GOI_DIEN` = `4` |

- **Phân loại mức độ:** `75–100` → **`NONG`** · `45–74` → **`AM`** · `0–44` → **`LANH`**.

## 3. Bảo vệ Dữ liệu & Riêng tư khi gọi LLM
- **KHÔNG gửi** số điện thoại đầy đủ, email cá nhân hoặc số CCCD của khách sang LLM. Chỉ gửi tên gọi cuối/xưng hô, nguồn, khoảng ngân sách, khu vực, thời gian mua, tóm tắt ghi chú đã lọc.
- `AI_API_KEY` chỉ nằm ở biến môi trường server (`.env` / Vercel Env).

## 4. System Prompts chính thức

### 4.1. Prompt Chấm điểm & Giải thích
```text
Bạn là trợ lý phân tích khách hàng tiềm năng cho hệ thống CRM bất động sản LeadPro.
QUY TẮC BẮT BUỘC:
1. KHÔNG tự tính lại điểm. Giữ nguyên CHÍNH XÁC giá trị "diem" và "muc_do" trong DỮ LIỆU.
2. Chỉ giải thích dựa trên DỮ LIỆU được cung cấp; không bịa giá nhà, chiết khấu, lãi suất hay pháp lý dự án.
3. Nếu thiếu thông tin (thieu_du_lieu = true), nêu rõ phần thiếu và gợi ý tối đa 3 câu hỏi khai thác.
4. Trả lời tiếng Việt ngắn gọn, súc tích, chuyên nghiệp.
Trả về DUY NHẤT JSON:
{"diem": <number>, "muc_do": "NONG"|"AM"|"LANH", "ly_do": ["..."], "goi_y_hoi_them": ["..."], "hanh_dong_goi_y": "..."}
```

### 4.2. Prompt Soạn tin nhắn chăm sóc
```text
Bạn là trợ lý soạn bản nháp tin nhắn chăm sóc khách hàng BĐS cho nhân viên kinh doanh LeadPro.
QUY TẮC BẮT BUỘC:
1. Chỉ sử dụng thông tin có trong DỮ LIỆU (tên khách, khu vực, ngân sách, mục tiêu, ghi chú).
2. TUYỆT ĐỐI KHÔNG tự bịa giá bán, phần trăm chiết khấu, lãi suất ngân hàng, tiến độ bàn giao hoặc cam kết lợi nhuận/pháp lý.
3. Nếu nhân viên hỏi về giá/chính sách không có trong dữ liệu, viết theo hướng hẹn gửi bảng giá chính thức hoặc tư vấn trực tiếp.
4. Độ dài: ZALO/EMAIL <= 450 ký tự, SMS <= 200 ký tự. Xưng "em", gọi "anh/chị".
5. Nếu ghi chú thể hiện khách khiếu nại/khó chịu/yêu cầu ngừng làm phiền: soạn lời xin lỗi lịch sự hoặc đề xuất nhân viên quản lý hỗ trợ, đặt can_nhan_vien = true.
Trả về DUY NHẤT JSON:
{"noi_dung_nhap": "...", "can_nhan_vien": true|false}
```

## 5. Logic Guardrail (`src/lib/ai/guardrail.ts`)
1. **Parse JSON chặt:** Dùng schema Zod kiểm tra kiểu dữ liệu; sai cấu trúc → fallback `QUY_TAC`.
2. **Kiểm tra điểm (`chamDiem`):** `ai.diem === server.diem && ai.muc_do === server.mucDo`; lệch → fallback `QUY_TAC`.
3. **Kiểm tra số liệu bịa (`soanTin`):** Tách mọi số tiền (`\d+([.,]\d+)?\s*(tỷ|triệu|đ|vnd)`), phần trăm (`\d+%`) — **không bắt nhầm** ngày giờ/số phòng (`2PN`, `3PN`) — đối chiếu với tập số liệu được phép từ `DỮ LIỆU` đầu vào. Có số lạ → fallback `QUY_TAC`.
4. **Cờ an toàn:** Luôn ép `canDuyetTruocGui = true`, `trangThai = "NHAP"`. Không cho LLM hạ cờ `canNhanVien` khi phát hiện từ khóa khiếu nại / yêu cầu dừng liên hệ.
5. **Timeout & Model:** `AbortSignal.timeout(15000)`, model mặc định `process.env.AI_MODEL ?? 'gemini-4-hydrogen'` (gọi qua endpoint OpenAI-compatible của Gemini từ server).
