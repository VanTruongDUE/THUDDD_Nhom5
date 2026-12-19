# Phân vai Nhóm 5 — LeadPro (CRM bất động sản)

- **Lớp / Phòng:** `MIS3032_1 – Thực hành Lập trình ứng dụng doanh nghiệp với AI` (Kỳ 2, 2026–2027), **phòng `C202`**
- **Đề tài chính thức (Số 5):** **LeadPro – CRM bất động sản**
- **Google Drive nhóm:** `MIS3032_Nhom05_LeadPro` `[CẦN XÁC NHẬN: Dán link và chia sẻ quyền xem cho GV]`
- **Repo GitHub:** `https://github.com/VanTruongDUE/THUDDD_Nhom5`
- **Bảng công việc:** `[CẦN XÁC NHẬN: Link Trello / GitHub Projects]`

## Bảng phân vai chính thức (6 thành viên)

| Vai trò | Họ và tên | MSSV | Lớp | Email | Việc chung cho cả nhóm | Module cá nhân (LeadPro) | Giờ BC1 (`02/01`) | Giờ BC2 (`23/01`) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| VT1 – PM | Nguyễn Thị Trà Mi | 241121514232 | 50K14.2 | `241121514232@due.edu.vn` | Charter, kế hoạch, bảng việc, biên bản, decision-log, truy vết, Release Note | **M1** – Người dùng, phân quyền, đội kinh doanh | 14:05 | 14:05 |
| VT2 – BA | Nguyễn Diệu Minh | 241121514233 | 50K14.2 | `241121514233@due.edu.vn` | AS-IS/TO-BE, Requirements, Business Rules, User Stories, User Guide | **M2** – Khách tiềm năng và nguồn | 14:10 | 14:10 |
| VT3 – UI/UX + FE | Nguyễn Thị Yến Nhi | 241121514244 | 50K14.2 | `241121514244@due.edu.vn` | Prototype bấm được, Design System, khung giao diện chung | **M3** – Cơ hội bán hàng và lịch hẹn | 14:15 | 14:15 |
| VT4 – Backend + DevOps | Nguyễn Thị Huỳnh Như | 241121514246 | 50K14.2 | `241121514246@due.edu.vn` | ERD, API, khung repo GitHub, Supabase, deploy Vercel | **M4** – Báo cáo KPI nhân viên | 14:20 | 14:20 |
| VT5 – QA + Tester | Bùi Lê Lan Thảo | 241121514257 | 50K14.2 | `241121514257@due.edu.vn` | Test Plan, Test Cases cả nhóm, Test Report, Bug List | **M6** – Module bổ sung *(cần GV duyệt trước 26/12)* | 14:25 | 14:25 |
| VT6 – AI Engineer | Hồ Văn Trường | 241121521250 | 50K21.2 | `241121521250@due.edu.vn` | Thiết kế, code & đánh giá tính năng AI (`≥ 10` mẫu BC1, `≥ 20` BC2) | **M5** – AI chấm điểm khách tiềm năng; soạn tin nhắn chăm sóc | 14:30 | 14:30 |

> **Ghi chú từ buổi 1 (`19/12/2026`):** Theo sheet `Bangdiem`, bạn **Nguyễn Thị Trà Mi (VT1)** vắng buổi 1 — nhóm cần gửi lại biên bản họp 1, đề tài `LeadPro`, link Drive/GitHub để bạn nắm kịp trước hạn chốt vai trò `21/12/2026`.

## Đề xuất Module bổ sung M6 cho VT5 (Lan Thảo) — cần GV duyệt trước `26/12/2026`
- **Phương án A (Khuyên dùng):** **Giỏ hàng Bất động sản / Dự án** — quản lý danh sách căn hộ/lô đất (mã căn, dự án, giá niêm yết, trạng thái `CON_HANG`/`DA_GIU`/`DA_BAN`) để liên kết trực tiếp với Cơ hội (M3) và làm **nguồn dữ liệu chuẩn** cho AI M5 soạn tin nhắn (chống bịa giá!).
- **Phương án B:** **Lịch sử chăm sóc & Nhắc việc quá hạn (Follow-up)** — ghi nhận cuộc gọi/Zalo, đặt lịch gọi lại, cảnh báo lead bị bỏ quên > 48 giờ.

## Quy ước làm việc nhóm
- Họp nhóm 20 phút 2 lần/tuần; VT1 ghi `bien-ban-hop.md`.
- Làm việc trên bảng công việc (không có thẻ = không có dấu vết đóng góp).
- Mỗi người code trên nhánh `feature/Mx-ten-chuc-nang`, mở PR, 1 bạn review trước khi merge `main`. **Commit bằng tài khoản GitHub cá nhân.**
- Đổi API/ERD/BR/phạm vi phải ghi `decision-log.md` trước khi làm.
- Ghi `docs/06_AI_Log/AI_Usage_Log_<TenSV>.md` mỗi khi dùng AI đáng kể.
