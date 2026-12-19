---
description: Quy ước dự án LeadPro – CRM bất động sản (MIS3032 – Nhóm 5), theo khuôn mẫu WashGo: stack, bảo mật, AI guardrails M5, Git/PR, cấu trúc tài liệu & rubric.
---

# LeadPro – CRM bất động sản (`THUDDD_Nhom5`) — Rules Dự án

Áp dụng cho mọi công việc trong repo `/Users/PREDATOR/Documents/THUDDD_Nhom5`. Nguồn sự thật chi tiết: `README.md`, `CONTRIBUTING.md`, `docs/README.md`, `docs/00_QuanLy/team-roles.md`, `docs/00_QuanLy/project-context.md`, `docs/01_PhanTich/business-rules.md`, `docs/02_ThietKe/kien-truc.md`, `docs/02_ThietKe/API.md`, `docs/02_ThietKe/design-system.md`. Workspace riêng AI Engineer: `workspace/VanTruong_AI_Engineer/`.

## 1. Bối cảnh LeadPro & Lịch Nhóm 5 (theo Excel chính thức)

- **Lớp / Phòng:** `MIS3032_1` (Kỳ 2, 2026–2027), Thứ 7 `13:30–15:30`, **phòng `C202`**.
- **Đề tài #5:** **LeadPro – CRM bất động sản** (sàn BĐS 40 NVKD, khách tiềm năng ghi Excel hay bị bỏ sót). Drive: `MIS3032_Nhom05_LeadPro`.
- **6 thành viên & module:**
  - `VT1 – PM` **Nguyễn Thị Trà Mi** (241121514232) → **M1** (Người dùng, phân quyền, đội kinh doanh)
  - `VT2 – BA` **Nguyễn Diệu Minh** (241121514233) → **M2** (Khách tiềm năng và nguồn)
  - `VT3 – UI/UX + FE` **Nguyễn Thị Yến Nhi** (241121514244) → **M3** (Cơ hội bán hàng và lịch hẹn)
  - `VT4 – Backend + DevOps` **Nguyễn Thị Huỳnh Như** (241121514246) → **M4** (Báo cáo KPI nhân viên)
  - `VT5 – QA + Tester` **Bùi Lê Lan Thảo** (241121514257) → **M6** (Module bổ sung — GV duyệt trước buổi 2 = `26/12/2026`)
  - `VT6 – AI Engineer` **Hồ Văn Trường** (241121521250) → **M5** (AI chấm điểm khách tiềm năng có giải thích; soạn tin nhắn chăm sóc)
- **Mốc cứng:** Chốt vai trò **`21/12/2026`** · Nộp BC1 **`31/12/2026 23:59`** (BC1 `02/01/2027 14:05–14:40`) · Buổi 4 **`09/01/2027`: Nghỉ** · Nộp BC2 **`21/01/2027 23:59`** (BC2 `23/01/2027 14:05–14:40`) · Demo Day **`30/01/2027`**.
- **Không lưu thông tin cá nhân nhạy cảm** (ngày sinh từ bảng điểm, SĐT/email thật của khách) vào repo hoặc prompt AI.

## 2. Công nghệ & Chuẩn Code (theo khuôn mẫu WashGo)

- **Stack:** Next.js (App Router, TypeScript) + Prisma 6 / Supabase (PostgreSQL) + Zod + JWT/Supabase Auth + Vitest + Vercel.
- **Đặt tên:** biến/hàm/bảng/cột tiếng Việt không dấu `camelCase` (`tinhDiemLead`, `khachTiemNang`, `doiKinhDoanhId`); hằng số/vai trò/trạng thái `UPPER_SNAKE_CASE` (`ADMIN`, `GIAM_DOC`, `TRUONG_NHOM`, `NV_KINH_DOANH`, `NONG`, `AM`, `LANH`); giao diện & thông báo lỗi tiếng Việt có dấu; biến/class CSS tiếng Việt không dấu (`--mau-chinh`, `.nut`, `.nut-lon`, `.bao-loi`, `.rong`, `.muc-NONG`).
- **Chuẩn API (`src/app/api/**`):** bọc route handler trong `xuLy(...)`, validate Zod (`src/lib/validate.ts`), ném `ApiError(status, message)`, trả JSON `{ "loi": "<thông báo tiếng Việt>" }` (`400/401/403/404/409/500`), không lộ stack trace. Kiểm tra tham số `id` số nguyên dương (`400`/`404`).
- **Thời gian & giao dịch:** dùng helper UTC+7 cố định (`src/lib/time.ts`), không dùng `Date#getHours()`. Ghi nhiều bảng / chuyển trạng thái nhạy cảm nằm trong `prisma.$transaction`, bắt `P2002` (`409`) và `P2003` (`400`/`404`).
- **UI/UX:** chữ thân `16px` (≥ `13px`), nút ≥ `44px`, `.nut-lon` `56px`. Mọi màn hình dữ liệu xử lý đủ **3 trạng thái**: đang tải (`"Đang tải..."`), rỗng (`.rong`), lỗi (`.bao-loi`).

## 3. Nghiệp vụ & AI Guardrails (LeadPro)

- **Chống trùng lead (BR-01):** chuẩn hóa và kiểm tra trùng SĐT 10 số bắt đầu bằng `0` khi tạo mới (`409`).
- **Phân quyền đội kinh doanh (BR-02):** `NV_KINH_DOANH` chỉ xem/sửa/gọi AI cho lead được giao; `TRUONG_NHOM` trong phạm vi đội; `GIAM_DOC`/`ADMIN` toàn sàn. Đối chiếu `active`/vai trò trong `yeuCau()`.
- **Vòng đời (BR-04):** Lead `MOI → DANG_CHAM_SOC → CO_NHU_CAU → DA_CHUYEN_CO_HOI` (`KHONG_PHU_HOP`); Cơ hội `TIEP_CAN → HEN_XEM → DAT_COC → CHOT_THANH_CONG` (`THAT_BAI`).
- **M5 AI Chấm điểm & Soạn tin (BR-05..BR-09, D-04):**
  - Kiến trúc hybrid: hàm server `tinhDiemLead` tính điểm `0–100` (`NONG >= 75`, `AM 45–74`, `LANH < 45`) → LLM chỉ diễn đạt **lý do** & **bản nháp tin nhắn** JSON cố định → guardrail hậu kỳ (khớp điểm server, cấm bịa giá/chiết khấu/pháp lý BĐS ngoài dữ liệu, không bắt nhầm `2PN`/ngày giờ, ép `canDuyetTruocGui = true`) → fallback `QUY_TAC` khi lỗi/timeout `15s` hoặc thiếu dữ liệu.
  - **Không tự động gửi tin ra ngoài** khi chưa có nhân viên xem & bấm duyệt. Ẩn SĐT/email đầy đủ trước khi gửi LLM.
  - Dùng model Gemini hiện hành (`gemini-4-hydrogen`), **không dùng `gemini-2.0-flash`**.

## 4. Bảo mật, Git/PR & Lưu trữ Tài liệu / Nhật ký

- **CẤM lộ API key/secret/mật khẩu** trong repo (trừ **1 điểm Điểm 3**). Key chỉ đặt trong `.env` (gitignored) hoặc Vercel env.
- **Nhánh & Commit:** nhánh `feature/Mx-ten-chuc-nang`, Conventional Commits (`feat(M5): ...`), PR có 1 bạn review trước khi merge `main`. **Bắt buộc commit bằng tài khoản GitHub cá nhân** (thiếu ở BC2 ⇒ Điểm 3 tối đa `5`).
- **Cấu trúc tài liệu chuẩn (theo WashGo):** `docs/00_QuanLy`..`07_BaoCao`, gồm cả `02_ThietKe/kien-truc.md`, `04_Test/bang-chung/` (log test), `05_Release/hinh/` (ảnh UI). Sửa M5 phải đồng bộ `workspace/VanTruong_AI_Engineer/` ↔ `docs/`.
- **Ghi `D-xx`** vào `decision-log.md` trước khi đổi API/ERD/BR/phạm vi. Ghi `BUG-xx`/`KI-xx` vào `bug-list.md` kèm test chống tái diễn. Ghi `AI_Usage_Log_<TenSV>.md` (BC1 ≥ 3 dòng; BC2 ≥ 1 lần AI sai & cách sửa + `**Bài học:**`).
