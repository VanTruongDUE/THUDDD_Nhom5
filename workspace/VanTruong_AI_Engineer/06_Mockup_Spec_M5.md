# Đặc tả Giao diện / Mockup — Module M5 (AI) · LeadPro

- **Người viết:** Hồ Văn Trường (VT6 – AI Engineer) · **Đồng bộ Design System với:** Nguyễn Thị Yến Nhi (VT3)

## 1. Vị trí tích hợp trong LeadPro
Gắn trực tiếp vào trang **Chi tiết khách tiềm năng (`/quan-ly/lead/[id]`)** gồm 2 khối và 1 tab lịch sử:
1. **Thẻ "Đánh giá Tiềm năng AI"**:
   - Badge điểm lớn (`93/100`) + nhãn mức độ màu rõ: `NONG` (đỏ/cam đậm), `AM` (vàng cam), `LANH` (xanh xám).
   - Badge nhỏ nguồn kết quả: `Chế độ: AI` hoặc `Chế độ: Quy tắc (dự phòng)`.
   - Bảng nhỏ 5 tiêu chí cộng điểm (ngân sách, mức độ gấp, tương tác, độ mới, nguồn).
   - Danh sách gạch đầu dòng **Lý do giải thích**, hộp cảnh báo vàng nếu `thieuDuLieu = true` (kèm câu hỏi gợi ý), và dòng **Hành động gợi ý**.
   - Nút chính `.nut`: **"Chấm điểm AI"** (hoặc **"Chấm lại"**).
2. **Modal / Panel "Soạn tin nhắn chăm sóc AI"**:
   - Chọn **Mục tiêu**: `TIEP_CAN_LAN_DAU` / `NHAC_HEN` / `SAU_XEM_NHA` / `TAI_TIEP_CAN`.
   - Chọn **Giọng điệu**: `LICH_SU` / `THAN_THIEN` / `CHUYEN_NGHIEP`.
   - Chọn **Kênh**: `ZALO` / `SMS` / `EMAIL` (hiển thị bộ đếm ký tự trực tiếp).
   - Ô nhập **Ghi chú thêm** (tối đa 200 ký tự).
   - Nút **"Tạo bản nháp AI"** → hiện textarea **có thể chỉnh sửa**, nhãn cam **"Bản nháp — Vui lòng kiểm tra trước khi gửi"**.
   - 2 nút hành động: **"Duyệt & Sao chép"** (`.nut`) và **"Bỏ bản nháp"** (`.nut-phu`).
3. **Tab "Lịch sử AI"**: bảng các lần chấm điểm và tin nhắn nháp trước đó.

## 2. Ba trạng thái bắt buộc
- **Đang tải:** `"Đang phân tích dữ liệu khách hàng..."` (khóa tạm nút để tránh bấm lặp).
- **Rỗng:** `.rong` `"Chưa có đánh giá AI nào — bấm 'Chấm điểm AI' để bắt đầu"`.
- **Lỗi:** `.bao-loi` hiển thị đúng `{ loi }` từ API (ví dụ `403` không có quyền).

## 3. Prompt mẫu để tạo Prototype bấm được (v0 / Lovable / Claude Artifacts)
```text
Tạo prototype web tiếng Việt cho giao diện Module M5 (Trợ lý AI chấm điểm khách hàng tiềm năng & soạn tin nhắn chăm sóc) nằm trong trang chi tiết khách hàng của CRM bất động sản LeadPro.
Màu chủ đạo xanh dương #1565C0, font Inter 16px, nút tối thiểu 44px.
Gồm 2 khối chính bấm được:
1) Thẻ "Đánh giá Tiềm năng AI": nút "Chấm điểm AI", hiện điểm 93/100 (NÓNG), thanh tiến độ 5 tiêu chí (Ngân sách 25/25, Mức độ gấp 25/25, Tương tác 16/20, Độ mới 15/15, Nguồn 12/15), 3 lý do giải thích, hành động gợi ý, badge "Chế độ: AI / Quy tắc".
2) Modal "Soạn tin nhắn chăm sóc AI": chọn Mục tiêu, Giọng điệu, Kênh (Zalo/SMS/Email), ô Ghi chú, nút "Tạo bản nháp AI", khung chỉnh sửa nội dung nháp có nhãn cảnh báo "Bản nháp - cần kiểm tra trước khi gửi", nút "Duyệt & Sao chép".
Bắt buộc có nút chuyển đổi xem đủ 3 trạng thái: đang tải, rỗng, lỗi. Dùng dữ liệu giả.
```
