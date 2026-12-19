# project-context.md — Ngữ cảnh dự án LeadPro cho AI

> **Cách dùng:** Dán toàn bộ nội dung file này vào Project của Claude/ChatGPT hoặc Gem của Gemini trước khi hỏi AI bất cứ việc gì liên quan đến dự án Nhóm 5.

## Doanh nghiệp & Bài toán
**LeadPro – CRM bất động sản** là hệ thống quản lý khách hàng tiềm năng cho một sàn bất động sản có **40 nhân viên kinh doanh** (chia thành nhiều đội kinh doanh). Hiện tại danh sách khách tiềm năng (lead) ghi rời rạc trên file Excel cá nhân dẫn đến: bỏ sót/chậm gọi lại, trùng khách giữa các nhân viên, trưởng nhóm khó biết khách nào tiềm năng cao để ưu tiên, và giám đốc không có báo cáo KPI theo thời gian thực.

## Người dùng & Vai trò
- `ADMIN` (Quản trị hệ thống): quản lý tài khoản, phân quyền, cấu hình đội kinh doanh.
- `GIAM_DOC` (Giám đốc sàn): xem toàn bộ khách, cơ hội và báo cáo KPI của tất cả đội kinh doanh.
- `TRUONG_NHOM` (Trưởng nhóm kinh doanh): xem, phân bổ lead và theo dõi KPI trong **đội của mình**.
- `NV_KINH_DOANH` (Nhân viên kinh doanh): tạo/chăm sóc lead, cập nhật cơ hội và lịch hẹn, dùng AI chấm điểm và soạn tin nhắn **chỉ cho lead được giao cho mình**.

## Thuật ngữ nghiệp vụ
| Thuật ngữ | Nghĩa |
| --- | --- |
| Khách tiềm năng (`Lead`) | Thông tin khách quan tâm BĐS (họ tên, SĐT, nguồn, ngân sách, khu vực quan tâm, mức độ gấp, nhu cầu) |
| Nguồn (`NguonLead`) | Kênh mang khách về: `FACEBOOK`, `ZALO`, `WEBSITE`, `GIOI_THIEU`, `SU_KIEN`, `GOI_DIEN` |
| Cơ hội bán hàng (`CoHoi`) | Lead đã xác nhận có nhu cầu thật, đang theo đuổi để chốt giao dịch BĐS |
| Lịch hẹn (`LichHen`) | Cuộc hẹn tư vấn / dẫn khách xem nhà dự án gắn với cơ hội |
| Lead Score | Điểm tiềm năng `0–100` (mức `NONG` ≥ 75, `AM` 45–74, `LANH` < 45) kèm lý do giải thích |
| Tin nhắn chăm sóc nháp | Tin nhắn Zalo/SMS/Email do AI soạn dựa trên ngữ cảnh thật của lead, **bắt buộc NV duyệt trước khi gửi** |

## Vòng đời trạng thái
- **Lead:** `MOI` → `DANG_CHAM_SOC` → `CO_NHU_CAU` → `DA_CHUYEN_CO_HOI` (hoặc `KHONG_PHU_HOP`).
- **Cơ hội:** `TIEP_CAN` → `HEN_XEM` → `DAT_COC` → `CHOT_THANH_CONG` (hoặc `THAT_BAI`).

## 6 Module của Nhóm 5
- **M1 (VT1 – Trà Mi):** Người dùng, phân quyền, đội kinh doanh.
- **M2 (VT2 – Diệu Minh):** Khách tiềm năng và nguồn.
- **M3 (VT3 – Yến Nhi):** Cơ hội bán hàng và lịch hẹn.
- **M4 (VT4 – Huỳnh Như):** Báo cáo KPI nhân viên.
- **M5 (VT6 – Văn Trường – AI):** AI chấm điểm khách tiềm năng (có giải thích); soạn tin nhắn chăm sóc.
- **M6 (VT5 – Lan Thảo – bổ sung):** Đề xuất Giỏ hàng BĐS/Dự án hoặc Nhắc việc quá hạn (`[CẦN GV DUYỆT trước 26/12]`).

## Quy tắc cốt lõi (`BR-xx`)
- Không trùng SĐT khách tiềm năng (`BR-01`); phân quyền chặt theo đội/người phụ trách (`BR-02`).
- Điểm tiềm năng `0–100` do server tính công thức cố định (`BR-05`); LLM chỉ diễn đạt lý do giải thích & soạn tin nhắn, **không tự bịa giá/chiết khấu/pháp lý BĐS ngoài dữ liệu hệ thống** (`BR-08`).
- Tin nhắn AI soạn luôn là bản nháp (`can_duyet_truoc_gui = true`), con người duyệt và gửi (`BR-09`).

## Công nghệ & Quy ước code
- **Stack:** Next.js (App Router, TypeScript), Prisma 6 / Supabase (PostgreSQL), Zod, JWT/Supabase Auth, Vitest, Vercel.
- **Đặt tên:** biến/hàm/bảng/cột tiếng Việt không dấu `camelCase`; hằng số/vai trò/trạng thái `UPPER_SNAKE_CASE`; giao diện và thông báo lỗi tiếng Việt có dấu.
- **API:** Mọi lỗi trả JSON `{ "loi": "<thông báo tiếng Việt>" }`; không lộ stack trace; không commit API key hay dữ liệu cá nhân thật.
- **AI:** Gọi LLM từ server (`gemini-4-hydrogen`, timeout `15s`, JSON cố định, có fallback `QUY_TAC`).
