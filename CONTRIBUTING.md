# Hướng dẫn Làm việc, Code, Commit & Bảo mật — LeadPro (Nhóm 5 · MIS3032)

Tài liệu thống nhất cách làm việc của **6 thành viên Nhóm 5** trên dự án **LeadPro – CRM bất động sản** (phòng `C202`, dựa trên khuôn mẫu dự án **WashGo** của giảng viên).

---

## 1. Quy trình 6 giai đoạn & 5 bước làm việc với AI

1. **Khởi động (GĐ1):** `project-charter.md`, `team-roles.md`, `ke-hoach.md`, `bien-ban-hop.md`
2. **Phân tích (GĐ2):** `quy-trinh-AS-IS-TO-BE.md`, `requirements.md`, `business-rules.md`, `user-stories.md`, `hieu-bai-toan/`
3. **Thiết kế (GĐ3):** `kien-truc.md`, `prototype-link.md`, `design-system.md`, `ERD.md`, `API.md`
   *(Hoàn thành GĐ1–3 trước hạn BC1: **`31/12/2026 23:59`**)*
4. **Xây dựng (GĐ4):** `docs/03_FS/FS_M1..FS_M6`, source code trên nhánh riêng, PR + review
5. **Kiểm thử (GĐ5):** `test-plan.md`, `test-cases.md` (≥ 8 TC/module), `docs/04_Test/bang-chung/`, `ai-eval-*` (≥ 20 tình huống), `bug-list.md`, `test-report.md`
6. **Phát hành (GĐ6):** bản deploy Vercel (`demo-URL.md`), `README.md`, `release-note.md`, `user-guide.md` + ảnh trong `docs/05_Release/hinh/`
   *(Hoàn thành GĐ4–6 trước hạn BC2: **`21/01/2027 23:59`**)*

**Vòng làm việc chuẩn với AI:**
`Ngữ cảnh (dán docs/00_QuanLy/project-context.md) → Giao việc → Kiểm tra (đối chiếu REQ/BR/code thật) → Sửa → Lưu (đúng thư mục + ghi 1 dòng AI Usage Log)`.

---

## 2. Quy chuẩn Code (Next.js App Router + TypeScript + Prisma/Supabase)

- **VT4 (Huỳnh Như)** khởi tạo khung dự án, kết nối CSDL (Prisma/Supabase) và Auth dùng chung theo `docs/02_ThietKe/kien-truc.md` trước; các thành viên code module `M1–M6` trên khung đó.
- **Đặt tên:**
  - Biến, hàm, bảng, cột CSDL: tiếng Việt không dấu `camelCase` (`tinhDiemLead`, `khachTiemNang`, `doiKinhDoanhId`).
  - Hằng số, trạng thái, vai trò: `UPPER_SNAKE_CASE` (`ADMIN`, `GIAM_DOC`, `TRUONG_NHOM`, `NV_KINH_DOANH`, `NONG`, `AM`, `LANH`).
  - Giao diện, nhãn, thông báo lỗi, tài liệu cho người dùng: tiếng Việt có dấu.
  - Biến và class CSS: tiếng Việt không dấu (`--mau-chinh`, `.nut`, `.nut-lon`, `.bao-loi`, `.bao-ok`, `.rong`, `.the`, `.muc-NONG`).
- **Chuẩn API (`src/app/api/**`):**
  - Mọi route handler bọc trong `xuLy(...)`, **không trả stack trace cho client**.
  - Validate đầu vào bằng Zod (`src/lib/validate.ts`), lỗi nghiệp vụ ném `ApiError(status, message)`.
  - Mọi lỗi trả JSON: `{ "loi": "<thông báo tiếng Việt>" }` (`400`, `401`, `403`, `404`, `409`, `500`).
  - Kiểm tra tham số `id` dạng số và query param số nguyên dương (`400`/`404`, tránh lỗi `500`).
- **Nghiệp vụ, Dữ liệu & UI:**
  - Điểm tiềm năng Lead (`BR-05`), chống trùng SĐT (`BR-01`) và phân quyền đội KD (`BR-02`) luôn xử lý **phía server**.
  - Mọi xử lý ngày/giờ dùng helper UTC+7 (`src/lib/time.ts`), không dùng `Date#getHours()`.
  - Ghi nhiều bảng / chuyển trạng thái nhạy cảm đặt trong `prisma.$transaction`, bắt `P2002` (`409`) và `P2003` (`400`/`404`).
  - Chữ thân `16px` (≥ `13px`), nút ≥ `44px`, nút chính `.nut-lon` `56px`. Mọi màn hình dữ liệu xử lý đủ **3 trạng thái**: đang tải, rỗng (`.rong`), lỗi (`.bao-loi`).

---

## 3. Quy chuẩn Git, Nhánh, Commit & Pull Request

- **Tài khoản cá nhân (BẮT BUỘC):** Mỗi thành viên cấu hình `user.name` và `user.email` GitHub của riêng mình. Thiếu commit cá nhân ở BC2 ⇒ **Điểm 3 tối đa `5`**.
- **Nhánh:** `feature/M1-dang-nhap`, `feature/M2-khach-tiem-nang`, `feature/M5-ai-lead-scoring`, `fix/M5-guardrail-gia`, `docs/02-kien-truc`, `test/M6-api`. Không push thẳng lên `main`.
- **Conventional Commits:** `<loại>(<phạm-vi>): <mô tả ngắn bằng tiếng Việt>`
  - `feat(M2): thêm API tạo khách tiềm năng và chặn trùng SĐT (BR-01)`
  - `fix(M5): chặn LLM bịa chiết khấu BĐS ngoài dữ liệu (BR-08)`
  - `docs(02_ThietKe): bổ sung sơ đồ kiến trúc LeadPro`
  - `test(M5): thêm bộ đánh giá 20 tình huống AI`
  - `chore: cập nhật .gitignore và .env.example`
- **PR Review:** Kéo `main` mới nhất → điền [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) → chạy skill `git-commit-guard` → nhờ 1 bạn review (theo `project-review`) trước khi merge.

---

## 4. Quy định Bảo mật & Chế tài Môn học

> [!CAUTION]
> **Lộ API key, mật khẩu hoặc token trên GitHub = trừ 1 điểm Điểm 3 của người commit.**

- Tuyệt đối không commit `.env`, API key, `SUPABASE_SERVICE_ROLE_KEY`, `SESSION_SECRET`, dữ liệu cá nhân thật của khách hàng hay ngày sinh sinh viên.
- Tính năng AI M5 (`LeadPro`) phải dựa trên dữ liệu server, không bịa giá/chính sách BĐS (`BR-08`), luôn bắt buộc người duyệt trước khi gửi (`BR-09`) và có fallback `QUY_TAC`.
- Nộp trễ trừ `1` điểm/ngày (tối đa `3`). Không giải thích được phần mình nộp tối đa `50%` điểm tiêu chí đó. Sao chép tài liệu nhóm khác `0` điểm cả hai nhóm.

---

## 5. Lưu trữ Nhật ký & Bằng chứng

| Loại | Đường dẫn | Quy tắc |
| --- | --- | --- |
| Quyết định liên nhóm | `docs/00_QuanLy/decision-log.md` | Ghi `D-xx` **trước khi làm** nếu đổi API/ERD/BR/phạm vi |
| Lỗi phần mềm | `docs/04_Test/bug-list.md` | `BUG-xx` (kèm test chống tái diễn) & `KI-xx` |
| Bằng chứng kiểm thử | `docs/04_Test/bang-chung/` | Lưu log unit test, API test, AI eval |
| Ảnh hướng dẫn / so sánh UI | `docs/05_Release/hinh/` | Ảnh chụp màn hình thật dùng cho `user-guide.md` & `prototype-link.md` |
| Truy vết | `docs/00_QuanLy/truy-vet.md` | Giữ khớp `REQ → US → Màn hình/API → BR → TC → Kết quả` |
| Nhật ký dùng AI | `docs/06_AI_Log/AI_Usage_Log_<TenSV>.md` | Trọng tâm cột **Mình kiểm tra và sửa** + `**Bài học:**` |
