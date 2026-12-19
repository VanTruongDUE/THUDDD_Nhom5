---
name: project-review
description: >-
  Use this skill when the user asks to review code, pull requests, modules (M1–M6),
  documentation, or perform a full project audit in the THUDDD_Nhom5 (LeadPro – CRM bất
  động sản, MIS3032 Nhóm 5) repository. Covers LeadPro business rules (BR-01..BR-10),
  RBAC by sales team, secret/PII checks, Prisma transaction safety, M5 AI guardrails
  (lead scoring & message drafting), design system states, WashGo-aligned docs structure,
  and MIS3032 BC1/BC2 rubric compliance.
---

# LeadPro (`THUDDD_Nhom5`) — Code & Project Review Skill

Quy trình chuẩn **8 bước** để review một PR, module (`M1–M6`), thay đổi code, hoặc kiểm toán toàn bộ dự án **LeadPro – CRM bất động sản** (Nhóm 5, 6 thành viên, phòng `C202`).

## Bước 1: Xác định phạm vi & Đối chiếu tài liệu

1. Đọc tài liệu liên quan:
   - `docs/00_QuanLy/team-roles.md`, `project-context.md`, `decision-log.md` (`D-01..D-04`)
   - `docs/01_PhanTich/business-rules.md` (`BR-01..BR-10`), `requirements.md`, `user-stories.md`
   - `docs/02_ThietKe/kien-truc.md`, `ERD.md`, `API.md`, `design-system.md`
   - `docs/03_FS/FS_Mx_*.md` của module đang review
   - `docs/00_QuanLy/truy-vet.md` (`REQ → US → Màn hình/API → BR → TC → Kết quả`)
2. Nếu review **M5 (AI)**, kiểm tra đồng bộ giữa `workspace/VanTruong_AI_Engineer/` và `docs/`.

## Bước 2: Kiểm tra Quy tắc Nghiệp vụ LeadPro (`BR-01..BR-10`)

- **Chống trùng lead (`BR-01`) & nguồn (`BR-03`):** Chuẩn hóa SĐT 10 số bắt đầu `0`, chặn trùng trả `409`.
- **Phân quyền đội kinh doanh (`BR-02`):** `NV_KINH_DOANH` chỉ truy cập lead được giao; `TRUONG_NHOM` trong đội mình; `GIAM_DOC`/`ADMIN` toàn sàn.
- **Vòng đời Lead & Cơ hội (`BR-04`):** Kiểm tra chuyển trạng thái tập trung qua `src/lib/trangThai.ts`, không nhảy cóc sai quy tắc.
- **Múi giờ VN (`BR-10`):** Dùng helper UTC+7 (`src/lib/time.ts`), báo cáo KPI giới hạn `92` ngày.

## Bước 3: Kiểm tra Bảo mật, Secret & PII

- **Quét secret (ưu tiên cao nhất — lộ key trừ 1 điểm Điểm 3):** Không có API key, mật khẩu thật, `SUPABASE_SERVICE_ROLE_KEY`, hay `SESSION_SECRET` hardcoded trong code, docs, ảnh hoặc commit.
- **Quét dữ liệu cá nhân thật / ngày sinh:** Không có ngày sinh sinh viên từ bảng điểm, không có SĐT/email thật của khách hàng trong dữ liệu seed hay prompt AI.
- Mọi route handler bọc `xuLy(...)` và trả `{ "loi": "..." }` tiếng Việt, không lộ stack trace.
- Kiểm tra `active`, `vaiTro`, `doiKinhDoanhId` hiện tại trong `yeuCau()` để tránh tài khoản bị khóa vẫn dùng JWT cũ.
- Validate tham số `[id]` và query param số nguyên dương (`400`/`404`, tránh lỗi `500` hoặc bỏ qua `NaN`).

## Bước 4: Kiểm tra Toàn vẹn dữ liệu & Concurrency

- Thao tác ghi nhiều bảng (`taoCoHoi`, cập nhật điểm `DanhGiaAILead` + `KhachTiemNang`, duyệt `TinNhanAI`) nằm trọn trong `prisma.$transaction`?
- Chống race condition (TOCTOU) bằng điều kiện `where` nguyên tử khi chuyển trạng thái/duyệt nháp.
- Bắt mã lỗi Prisma (`P2002` → `409`, `P2003` → `400`/`404`) thay vì rơi vào `500`.

## Bước 5: Kiểm tra Tính năng AI & Guardrail (`M5` — `BR-05..BR-09`, `D-04`)

- Điểm `0–100` do server `tinhDiemLead` tính cố định (`75–100 NONG`, `45–74 AM`, `0–44 LANH`)?
- Kiểm tra guardrail khớp điểm (`ai.diem === server.diem && ai.muc_do === server.mucDo`)?
- Guardrail chống bịa giá/chiết khấu/pháp lý BĐS (`BR-08`): regex tách số tiền/`%` **không bắt nhầm** `2PN`/`3PN` hay ngày giờ hẹn.
- Luôn ép `trangThai = "NHAP"` và `canDuyetTruocGui = true` (`BR-09`); không tự gửi tin khi chưa duyệt.
- Không gửi SĐT/email đầy đủ sang Gemini; có timeout `15s`, validate Zod và fallback `QUY_TAC`.
- Dùng model hiện hành (`gemini-4-hydrogen`), **không dùng `gemini-2.0-flash`**.

## Bước 6: Kiểm tra UI/UX & Design System

- Theo `docs/02_ThietKe/design-system.md`: chữ thân `16px` (≥ `13px`), nút ≥ `44px`, `.nut-lon` `56px`, badge `.muc-NONG`/`.muc-AM`/`.muc-LANH`.
- Đủ **3 trạng thái bắt buộc**: **đang tải**, **rỗng** (`.rong`), **lỗi** (`.bao-loi`).

## Bước 7: Đối chiếu Cấu trúc Chuẩn WashGo & Rubric MIS3032 (Nhóm 5)

- Đủ 8 thư mục `docs/00_QuanLy`..`07_BaoCao`, gồm `02_ThietKe/kien-truc.md`, `04_Test/bang-chung/`, `05_Release/hinh/`.
- Đủ **6 module `M1–M6`**, **6 trang `HieuBaiToan_*.md`**, **6 file `FS_M1..M6`**, **6 file `AI_Usage_Log_*.md`**.
- **M6** (Lan Thảo) có trạng thái GV duyệt trước `26/12/2026`.
- Mỗi module có **2–4 US** (≥ 2 AC Given/When/Then có số liệu) và **≥ 8 TC** có kết quả thật.
- **M5** (Văn Trường) có **≥ 10 mẫu (BC1)** và **≥ 20 tình huống (BC2)** trong `ai-eval-set.json`.
- Mỗi thành viên có commit bằng **tài khoản GitHub cá nhân**.

## Bước 8: Xác minh tự động & Xuất báo cáo chuẩn nhật ký

1. Chạy lệnh xác minh (nếu `package.json` và `node_modules` đã cài; nếu chưa có ghi rõ **static review**):
   - `npm run lint`, `npm test`, `npm run ai:eval`, `npm run test:api`.
2. Phân loại phát hiện theo 4 mức: **Nghiêm trọng** / **Cao** / **Trung bình** / **Thấp**.
3. Xuất kèm: link `file://` chính xác, dòng mẫu dán vào `docs/04_Test/bug-list.md` (`BUG-xx`), và dòng mẫu dán vào `docs/06_AI_Log/AI_Usage_Log_<TenSV>.md`.
