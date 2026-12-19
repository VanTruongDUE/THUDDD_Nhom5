# Kiến trúc Hệ thống — LeadPro (CRM bất động sản)

- **Người viết:** Nguyễn Thị Huỳnh Như (VT4 – Backend + DevOps) · **Phối hợp M5:** Hồ Văn Trường (VT6 – AI Engineer)
- **Tham khảo chuẩn cấu trúc:** dự án mẫu **WashGo** (`MIS3032`) — 1 ứng dụng Next.js chứa cả giao diện và API, đọc/ghi CSDL qua Prisma + Supabase PostgreSQL; tính năng AI M5 gọi Gemini API qua server, **không bao giờ gọi trực tiếp từ trình duyệt**.

```mermaid
flowchart LR
  subgraph TrinhDuyet[Trình duyệt]
    NV["NV Kinh doanh / Trưởng nhóm / Giám đốc / Admin<br/>/quan-ly/*"]
  end
  subgraph NextJS[Ứng dụng Next.js - Vercel]
    MW["middleware.ts<br/>chặn /quan-ly khi chưa đăng nhập"]
    UI["Trang React - src/app"]
    API["Route handlers - src/app/api"]
    LIB["Nghiệp vụ - src/lib<br/>api, session, validate, time, trangThai, ai/*"]
  end
  DB[(Supabase PostgreSQL<br/>SQLite local tùy chọn)]
  LLM["Gemini API (Server-only)<br/>gemini-4-hydrogen"]
  NV --> MW --> UI
  UI -- fetch JSON --> API
  API --> LIB --> DB
  LIB -- "chỉ khi có AI_API_KEY & đủ dữ liệu" --> LLM
```

## 1. Cấu trúc thư mục code dự kiến

| Đường dẫn | Nội dung | Module & Phụ trách |
| --- | --- | --- |
| `prisma/schema.prisma`, `prisma/seed.ts` | CSDL PostgreSQL/Supabase + dữ liệu giả demo (không dùng dữ liệu thật) | M4 – Huỳnh Như |
| `src/middleware.ts`, `src/lib/session.ts`, `src/lib/api.ts` | Phiên đăng nhập, RBAC theo đội kinh doanh (`BR-02`), `xuLy()` lỗi `{ loi }` | M1 – Trà Mi |
| `src/lib/validate.ts`, `src/app/api/lead/*` | Validate Zod, chống trùng SĐT (`BR-01`), quản lý khách tiềm năng & nguồn | M2 – Diệu Minh |
| `src/lib/trangThai.ts`, `src/app/globals.css`, `src/components/*` | Vòng đời Lead/Cơ hội (`BR-04`), Design System, khung giao diện chung | M3 – Yến Nhi |
| `src/lib/time.ts`, `src/app/api/bao-cao/kpi/*` | Helper UTC+7 (`BR-10`), báo cáo KPI nhân viên & hiệu quả nguồn | M4 – Huỳnh Như |
| `src/lib/ai/*`, `src/app/api/ai/*` | Engine `tinhDiemLead` (`BR-05`), soạn tin (`BR-09`), guardrail (`BR-06..08`), fallback `QUY_TAC` | M5 – Văn Trường |
| `[Module M6]` + `tests/*.test.ts`, `scripts/*` | Module bổ sung *(duyệt trước `26/12/2026`)*, unit/API test | M6 – Lan Thảo |

## 2. Luồng kiến trúc Hybrid AI — Module M5 (Chấm điểm & Soạn tin)

```mermaid
sequenceDiagram
  participant N as NV Kinh doanh
  participant A as API /api/ai/*
  participant S as Server (RBAC + Rule Engine)
  participant D as CSDL (Supabase/Prisma)
  participant G as Guardrail (Zod + Anti-Hallucination)
  participant L as Gemini API (gemini-4-hydrogen)

  N->>A: POST { leadId, ... }
  A->>S: Kiểm tra phiên & quyền đội KD (BR-02)
  S->>D: Lấy KhachTiemNang (ẩn SĐT/email đầy đủ)
  S->>S: tinhDiemLead() (0-100) / mauTinQuyTac()
  alt Có AI_API_KEY & đủ dữ liệu ngữ cảnh
    S->>L: System prompt + DỮ LIỆU đã lọc (timeout 15s, JSON)
    L-->>G: JSON giải thích / bản nháp tin nhắn
    G->>G: Khớp điểm server? Có bịa giá/%/pháp lý BĐS? Đúng độ dài?
    alt Guardrail đạt
      G-->>A: Kết quả cheDo = "LLM" (canDuyetTruocGui = true)
    else Guardrail trượt / lỗi / timeout
      G-->>A: Fallback cheDo = "QUY_TAC"
    end
  else Không có key / thiếu dữ liệu nghiêm trọng
    S-->>A: Trả kết quả cheDo = "QUY_TAC"
  end
  A->>D: Lưu DanhGiaAILead / TinNhanAI (trangThai = "NHAP")
  A-->>N: Phản hồi JSON (không tự động gửi tin)
```

## 3. Bảo mật & Kiểm soát rủi ro

| Rủi ro | Biện pháp kỹ thuật |
| --- | --- |
| Đoán mật khẩu, lộ email | bcrypt / Supabase Auth; đăng nhập sai trả chung 1 lỗi `401` |
| Nhân viên đội A xem/chấm điểm khách đội B | Kiểm tra `kiemTraQuyenLead` ở mọi API (`BR-02`), trả `403` trước khi gọi LLM |
| Tài khoản bị khóa vẫn dùng cookie cũ | Đối chiếu `active`, `vaiTro`, `doiKinhDoanhId` hiện tại trong `yeuCau()` phía server |
| AI chấm điểm tùy tiện / lệch chuẩn | Điểm `0–100` do server tính cố định (`BR-05`); LLM không được sửa điểm (`BR-06`) |
| AI bịa giá/chiết khấu/pháp lý BĐS | Chỉ truyền dữ liệu thật + guardrail quét số tiền/`%` lạ + fallback `QUY_TAC` (`BR-08`) |
| AI tự gửi tin sai cho khách | Luôn lưu `trangThai = "NHAP"`, `canDuyetTruocGui = true` (`BR-09`) |
| Lộ SĐT/email thật sang dịch vụ AI | Ẩn SĐT/email đầy đủ trước khi dựng prompt gửi Gemini |
| Lộ API key trên GitHub (`-1` điểm Điểm 3) | Key chỉ ở `.env` (gitignored) / Vercel Env; quét bằng skill `git-commit-guard` |
| Lộ stack trace lỗi hệ thống | `xuLy()` trả `{ loi }` tiếng Việt, log chi tiết ở server |
