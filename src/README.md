# Thư mục Mã nguồn (`src/`) — LeadPro (CRM bất động sản)

> **Phụ trách khởi tạo khung:** VT4 – Nguyễn Thị Huỳnh Như (Backend + DevOps). Tham khảo kiến trúc tổng thể tại [`docs/02_ThietKe/kien-truc.md`](../docs/02_ThietKe/kien-truc.md) (theo khuôn mẫu dự án **WashGo**).

## Cấu trúc dự kiến (Next.js App Router + TypeScript + Prisma/Supabase)

```text
prisma/
  schema.prisma           # CSDL khớp docs/02_ThietKe/ERD.md
  seed.ts                 # Dữ liệu giả demo LeadPro (40 NVKD / các đội mẫu)
src/
  middleware.ts           # Chặn /quan-ly khi chưa đăng nhập (M1)
  lib/
    db.ts                 # Prisma / Supabase client
    session.ts            # Phiên đăng nhập JWT/Supabase Auth (M1)
    api.ts                # xuLy(), ApiError, yeuCau(), kiểm tra quyền đội KD BR-02 (M1)
    validate.ts           # Zod schemas theo FS_M1..FS_M6
    time.ts               # Helper múi giờ Việt Nam UTC+7 (BR-10)
    trangThai.ts          # Vòng đời Lead & Cơ hội (BR-04)
    ai/                   # Module M5: chamDiem, soanTin, guardrail, llm, fallback (VT6)
  components/             # Component dùng chung theo Design System (VT3)
  app/
    globals.css           # Token màu, chữ, nút, badge .muc-NONG/.muc-AM/.muc-LANH (VT3)
    api/                  # Route handlers (M1–M6)
    dang-nhap/            # Màn hình đăng nhập (M1)
    quan-ly/              # Màn hình nội bộ LeadPro (M1–M6)
tests/                    # Unit test (Vitest)
scripts/                  # api-test.ts, ai-eval.ts (VT5 + VT6)
```

## Phân công sở hữu module LeadPro

| Module | Thư mục / API chính | Người phụ trách |
| --- | --- | --- |
| **M1** | `src/lib/session.ts`, `src/lib/api.ts`, `src/middleware.ts`, `api/auth`, `api/nguoi-dung`, `api/doi` | VT1 – Nguyễn Thị Trà Mi |
| **M2** | `api/lead`, `api/lead/[id]`, `src/app/quan-ly/lead/` | VT2 – Nguyễn Diệu Minh |
| **M3** | `api/co-hoi`, `api/lich-hen`, `src/app/quan-ly/co-hoi/`, `lich-hen/`, `globals.css`, `components/` | VT3 – Nguyễn Thị Yến Nhi |
| **M4** | `prisma/`, `src/lib/time.ts`, `api/bao-cao/kpi`, `src/app/quan-ly/bao-cao-kpi/`, deploy Vercel | VT4 – Nguyễn Thị Huỳnh Như |
| **M5 (AI)** | `src/lib/ai/*`, `api/ai/cham-diem-lead`, `api/ai/soan-tin-nhan`, `api/ai/tin-nhan/[id]`, `api/ai/lich-su` | VT6 – Hồ Văn Trường |
| **M6** | Module bổ sung *(sau khi GV duyệt trước `26/12/2026`)* + `tests/`, `scripts/` | VT5 – Bùi Lê Lan Thảo |
