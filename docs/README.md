# Bộ Tài liệu Dự án — Nhóm 5 (`MIS3032_Nhom05_LeadPro`)

Bộ tài liệu chính thức cho đề tài **LeadPro – CRM bất động sản** (Số 5), đúng cấu trúc thư mục bắt buộc môn **MIS3032** (lớp `MIS3032_1`, phòng `C202`).

- **Google Drive nhóm:** `MIS3032_Nhom05_LeadPro` (chia sẻ quyền xem cho GV).
- **Hạn nộp Báo cáo lần 1 (Điểm 1 + Điểm 2):** **`31/12/2026 23:59`** (Trình bày: Buổi 3, `02/01/2027`, `14:05–14:40`).
- **Buổi 4 (`09/01/2027`):** **Nghỉ** *(theo Excel `K2_Lich7Buoi`)*.
- **Hạn nộp Báo cáo lần 2 (Điểm 3):** **`21/01/2027 23:59`** (Trình bày: Buổi 6, `23/01/2027`, `14:05–14:40`).

## Thứ tự đọc & cấu trúc thư mục

| Bước | Thư mục | Nội dung chính | Dùng cho |
| --- | --- | --- | --- |
| 1 | [`00_QuanLy`](00_QuanLy/) | Team roles, charter, kế hoạch, biên bản, decision-log, truy vết, project-context, prompts | BC1 & BC2 |
| 2 | [`01_PhanTich`](01_PhanTich/) | AS-IS/TO-BE, requirements, business-rules, user-stories, 6 trang `hieu-bai-toan/` | BC1 (cập nhật BC2) |
| 3 | [`02_ThietKe`](02_ThietKe/) | Prototype link & so sánh ảnh trước/sau, design-system, ERD, API | BC1 (cập nhật BC2) |
| 4 | [`03_FS`](03_FS/) | Functional Specification `FS_M1` .. `FS_M6` | BC2 |
| 5 | [`04_Test`](04_Test/) | Test Plan, Test Cases (≥ 8/module), Test Report, Bug List, AI Eval (`≥ 10` BC1 / `≥ 20` BC2) | BC1 & BC2 |
| 6 | [`05_Release`](05_Release/) | Release Note, Demo URL, User Guide | BC2 |
| 7 | [`06_AI_Log`](06_AI_Log/) | `AI_Usage_Log_<TenSV>.md` (6 file riêng) | BC1 & BC2 |
| 8 | [`07_BaoCao`](07_BaoCao/) | Kịch bản 5 phút, checklist trước báo cáo, `slide-BC1/`, `slide-BC2/` | BC1 & BC2 |

## Ma trận sản phẩm theo vai trò — LeadPro (6 thành viên)

| Thành viên | Vai trò & Module LeadPro | Báo cáo lần 1 (`31/12/2026`) | Báo cáo lần 2 (`21/01/2027`) |
| --- | --- | --- | --- |
| Nguyễn Thị Trà Mi | VT1 – PM · **M1** Người dùng, phân quyền, đội kinh doanh | `project-charter`, `ke-hoach`, `team-roles`, `bien-ban-hop`, `decision-log`, US+mockup M1, `HieuBaiToan_TraMi`, `AI_Usage_Log_TraMi` | `release-note`, `truy-vet`, `FS_M1`, code M1 + commit cá nhân, ≥ 8 TC M1, `AI_Usage_Log_TraMi` cuối |
| Nguyễn Diệu Minh | VT2 – BA · **M2** Khách tiềm năng và nguồn | `AS-IS/TO-BE`, `requirements`, `business-rules`, `user-stories`, US+mockup M2, `HieuBaiToan_DieuMinh`, `AI_Usage_Log_DieuMinh` | REQ/US bản cuối, `user-guide`, `FS_M2`, code M2 + commit cá nhân, ≥ 8 TC M2, `AI_Usage_Log_DieuMinh` cuối |
| Nguyễn Thị Yến Nhi | VT3 – UI/UX + FE · **M3** Cơ hội bán hàng và lịch hẹn | `prototype-link`, `design-system`, US+mockup M3, `HieuBaiToan_YenNhi`, `AI_Usage_Log_YenNhi` | UI khớp design system, ảnh trước/sau, `FS_M3`, code M3 + commit cá nhân, ≥ 8 TC M3, `AI_Usage_Log_YenNhi` cuối |
| Nguyễn Thị Huỳnh Như | VT4 – Backend + DevOps · **M4** Báo cáo KPI nhân viên | `ERD`, `API`, khung repo GitHub, US+mockup M4, `HieuBaiToan_HuynhNhu`, `AI_Usage_Log_HuynhNhu` | `demo-URL`, `README.md`, `API.md` cuối, `FS_M4`, code M4 + commit cá nhân, ≥ 8 TC M4, `AI_Usage_Log_HuynhNhu` cuối |
| Bùi Lê Lan Thảo | VT5 – QA + Tester · **M6** Module bổ sung *(duyệt trước 26/12)* | `test-plan`, khung `test-cases`/`bug-list`, đề xuất M6, US+mockup M6, `HieuBaiToan_LanThao`, `AI_Usage_Log_LanThao` | `test-report`, `test-cases`, `bug-list`, `FS_M6`, code M6 + commit cá nhân, ≥ 8 TC M6, `AI_Usage_Log_LanThao` cuối |
| Hồ Văn Trường | VT6 – AI Engineer · **M5** AI chấm điểm lead; soạn tin nhắn chăm sóc | `ai-eval-design` (≥ 10 mẫu), US+mockup M5, `HieuBaiToan_VanTruong`, `AI_Usage_Log_VanTruong` | `ai-eval-result` (≥ 20 tình huống), `FS_M5`, code M5 gọi AI thật + commit cá nhân, ≥ 8 TC M5, `AI_Usage_Log_VanTruong` cuối |
