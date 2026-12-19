# LeadPro – CRM bất động sản (`THUDDD_Nhom5`)

Dự án chính thức của **Nhóm 5** môn **MIS3032 – Thực hành Lập trình ứng dụng doanh nghiệp với AI** (Lớp `MIS3032_1`, Kỳ 2, năm học 2026–2027, Thứ 7 `13:30–15:30`, **phòng `C202`**).

- **Đề tài bốc thăm (Số 5):** **LeadPro – CRM bất động sản**
- **Bối cảnh doanh nghiệp:** Sàn bất động sản có **40 nhân viên kinh doanh**, khách tiềm năng (lead) đang ghi rời rạc trong Excel nên hay bị bỏ sót, chậm chăm sóc và khó đo lường KPI.
- **Google Drive nhóm:** `MIS3032_Nhom05_LeadPro`
- **Công nghệ:** Next.js (App Router, TypeScript) · Prisma 6 / Supabase (PostgreSQL) · Zod · JWT/Supabase Auth · Vitest · Vercel · Gemini API (`gemini-4-hydrogen`).

## 1. Thành viên Nhóm 5 & Phân công Module (6 sinh viên)

| Vai trò | Họ và tên | MSSV | Lớp | Email | Module phụ trách | Giờ BC1 (`02/01`) | Giờ BC2 (`23/01`) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VT1 – PM | Nguyễn Thị Trà Mi | 241121514232 | 50K14.2 | `241121514232@due.edu.vn` | **M1** – Người dùng, phân quyền, đội kinh doanh | 14:05 | 14:05 |
| VT2 – BA | Nguyễn Diệu Minh | 241121514233 | 50K14.2 | `241121514233@due.edu.vn` | **M2** – Khách tiềm năng và nguồn | 14:10 | 14:10 |
| VT3 – UI/UX + Frontend | Nguyễn Thị Yến Nhi | 241121514244 | 50K14.2 | `241121514244@due.edu.vn` | **M3** – Cơ hội bán hàng và lịch hẹn | 14:15 | 14:15 |
| VT4 – Backend + DevOps | Nguyễn Thị Huỳnh Như | 241121514246 | 50K14.2 | `241121514246@due.edu.vn` | **M4** – Báo cáo KPI nhân viên | 14:20 | 14:20 |
| VT5 – QA + Tester | Bùi Lê Lan Thảo | 241121514257 | 50K14.2 | `241121514257@due.edu.vn` | **M6** – Module bổ sung *(nhóm đề xuất, cần GV duyệt trước buổi 2)* | 14:25 | 14:25 |
| VT6 – AI Engineer | Hồ Văn Trường | 241121521250 | 50K21.2 | `241121521250@due.edu.vn` | **M5** – AI chấm điểm khách tiềm năng; soạn tin nhắn chăm sóc | 14:30 | 14:30 |

## 2. Lịch 7 buổi (cập nhật theo file Excel `K2_Lich7Buoi`)

| Buổi | Ngày | Nội dung | Nhóm báo cáo | Hạn nộp bài (`23:59`) | Cột điểm |
| --- | --- | --- | --- | --- | --- |
| 1 | `19/12/2026` | Giới thiệu, công bố nhóm, bốc thăm đề tài (`LeadPro`), mẫu WashGo | — | `21/12/2026` (chốt nhóm & vai trò) | — |
| 2 | `26/12/2026` | Báo cáo lần 1 (Nhóm 1, 2, 3) · *Chốt duyệt M6 trước buổi 2* | Nhóm 1, 2, 3 | `24/12/2026` | Điểm 1 (10%) + Điểm 2 (30%) |
| 3 | **`02/01/2027`** | **Báo cáo lần 1 Nhóm 5 (`14:05–14:40`)** + nhận xét chung | Nhóm 4, **5** | **`31/12/2026`** | Điểm 1 (10%) + Điểm 2 (30%) |
| 4 | `09/01/2027` | **Nghỉ** *(theo Excel `K2_Lich7Buoi`)* | — | — | — |
| 5 | `16/01/2027` | Báo cáo lần 2 (Nhóm 1, 2, 3) | Nhóm 1, 2, 3 | `14/01/2027` | Điểm 3 (60%) |
| 6 | **`23/01/2027`** | **Báo cáo lần 2 Nhóm 5 (`14:05–14:40`)** | Nhóm 4, **5** | **`21/01/2027`** | Điểm 3 (60%) |
| 7 | `30/01/2027` | Demo Day (10 phút/nhóm), báo cáo bù (nếu có), tổng kết | Nhóm 1–5 | — | Báo cáo bù |

## 3. Cấu trúc thư mục

```text
THUDDD_Nhom5/
├── README.md                         # Tổng quan LeadPro – Nhóm 5
├── CONTRIBUTING.md                   # Quy chuẩn code, commit, PR, bảo mật, AI Log
├── GEMINI.md                         # Rules cho AI agent trong workspace
├── .gitignore / .env.example
├── .github/PULL_REQUEST_TEMPLATE.md
├── .agents/skills/                   # project-review, git-commit-guard
├── src/                              # Khung mã nguồn ứng dụng (VT4 khởi tạo)
├── workspace/
│   └── VanTruong_AI_Engineer/        # Thư mục làm việc riêng của Hồ Văn Trường (VT6 – M5)
└── docs/                             # Bộ tài liệu chuẩn nộp môn học (MIS3032_Nhom05_LeadPro)
    ├── 00_QuanLy/                    # team-roles, project-context, charter, kế hoạch, biên bản, decision-log, truy-vet
    ├── 01_PhanTich/                  # AS-IS/TO-BE, requirements, business-rules, user-stories, hieu-bai-toan/
    ├── 02_ThietKe/                   # prototype-link, design-system, ERD, API
    ├── 03_FS/                        # FS_M1..FS_M6
    ├── 04_Test/                      # test-plan, test-cases, test-report, bug-list, ai-eval-*
    ├── 05_Release/                   # release-note, demo-URL, user-guide
    ├── 06_AI_Log/                    # AI_Usage_Log_<TenSV>.md (6 file riêng)
    └── 07_BaoCao/                    # kich-ban-bao-cao, checklist-bao-cao, slide-BC1/, slide-BC2/
```

## 4. Liên kết nhanh

- Quy chuẩn làm việc, code, commit & chấm điểm: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- Quy trình Git từng bước (hooks, nhánh, PR): [`docs/00_QuanLy/git-workflow.md`](docs/00_QuanLy/git-workflow.md) *(sau khi clone, chạy `git config core.hooksPath .githooks`)*
- Mục lục bộ tài liệu bắt buộc: [`docs/README.md`](docs/README.md)
- Ngữ cảnh dán cho AI (`LeadPro`): [`docs/00_QuanLy/project-context.md`](docs/00_QuanLy/project-context.md)
- Thư mục làm việc riêng **AI Engineer (Hồ Văn Trường – M5):** [`workspace/VanTruong_AI_Engineer/README.md`](workspace/VanTruong_AI_Engineer/README.md)
