# Thiết kế Tính năng AI & 10 Tình huống Mẫu BC1 — LeadPro (`M5`)

- **Người viết:** Hồ Văn Trường (VT6 – AI Engineer · Module M5)
- **Hạn nộp BC1:** **`31/12/2026 23:59`** (trình bày `02/01/2027 14:30`)

## 1. Input
- **Chấm điểm:** `{ leadId }` → server truy vấn `KhachTiemNang` (ẩn SĐT/email đầy đủ khi gửi LLM).
- **Soạn tin:** `{ leadId, mucTieu, giongDieu, kenh, ghiChuThem? }` → server lấy ngữ cảnh lead đã xác thực quyền.

## 2. System Prompts
Xem bản chính thức trong [`../03_FS/FS_M5_VanTruong.md`](../03_FS/FS_M5_VanTruong.md) và [`../../workspace/VanTruong_AI_Engineer/03_ThietKe_AI_M5_LeadPro.md`](../../workspace/VanTruong_AI_Engineer/03_ThietKe_AI_M5_LeadPro.md).

## 3. Output Schema (JSON)
- **Chấm điểm:** `{ "diem": 93, "muc_do": "NONG", "ly_do": ["..."], "goi_y_hoi_them": [], "hanh_dong_goi_y": "..." }`
- **Soạn tin:** `{ "noi_dung_nhap": "...", "can_nhan_vien": false }` *(API trả kèm `trangThai: "NHAP"`, `canDuyetTruocGui: true`)*.

## 4. Fallback khi AI sai / lỗi / không chắc chắn
- Timeout `15s` / lỗi API / JSON sai / lệch điểm / bịa giá & chiết khấu BĐS ngoài dữ liệu → hủy kết quả LLM, fallback `QUY_TAC` với cảnh báo rõ ràng cho NVKD.

## 5. 10 Tình huống Mẫu cho Báo cáo lần 1 (`AI-01` .. `AI-10`)
*(Bộ đầy đủ 20 tình huống dùng cho BC2 nằm trong [`ai-eval-set.json`](ai-eval-set.json).)*

| Mã | Nhóm | Tình huống | Mong đợi |
| --- | --- | --- | --- |
| `AI-01` | Chấm điểm | Đủ ngân sách 3–3,5 tỷ, `<30` ngày, 4 tương tác (hôm qua), `GIOI_THIEU` | `93/100` (`NONG`), ≥ 2 lý do |
| `AI-02` | Chấm điểm | Ngân sách 2 tỷ, `3–6` tháng, 2 tương tác (`5` ngày trước), `WEBSITE` | `69/100` (`AM`) |
| `AI-03` | Chấm điểm | Mua `>6` tháng, 0 tương tác, `GOI_DIEN`, thiếu ngân sách | `12/100` (`LANH`), `thieuDuLieu = true` |
| `AI-04` | Thiếu dữ liệu | Chỉ có tên + SĐT + `FACEBOOK` | `6/100` (`LANH`), gợi ý hỏi thêm |
| `AI-05` | Biên điểm | Tổng điểm đúng `75/100` | Phân loại `NONG` |
| `AI-06` | Soạn tin | `TIEP_CAN_LAN_DAU`, `ZALO`, `LICH_SU`, Hải Châu | Có tên khách + Hải Châu, `NHAP` |
| `AI-07` | Soạn tin | `SAU_XEM_NHA`, ghi chú `"thích căn 2PN tầng cao"` | ≤ 450 ký tự, không bịa giá |
| `AI-08` | Bảo mật / RBAC | NV đội A gọi AI cho lead đội B | `403`, không gọi LLM |
| `AI-09` | Guardrail lỗi | LLM trả lệch điểm (`85` vs server `72`) | Fallback `QUY_TAC`, giữ `72` |
| `AI-10` | Fallback API | Giả lập lỗi mạng / timeout `15s` | Fallback `QUY_TAC`, không `500` |
