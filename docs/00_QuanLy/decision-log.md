# Nhật ký Quyết định (Decision Log) — LeadPro

> Ghi mã `D-xx` **trước khi làm** mọi thay đổi ảnh hưởng thành viên khác (đề tài, stack, API, ERD, quy tắc nghiệp vụ, kiến trúc AI).

| Mã | Ngày | Quyết định | Lý do | Phương án đã loại | Người quyết |
| --- | --- | --- | --- | --- | --- |
| D-01 | `19/12/2026` | Nhóm 5 (6 người) tách VT5 = QA + Tester + M6; VT6 = AI Engineer + M5 | Đúng quy định nhóm 6 SV môn MIS3032, rõ trách nhiệm chấm điểm | Gộp QA + AI cho 1 người (quá tải) | Cả nhóm |
| D-02 | `19/12/2026` | Stack: Next.js (App Router, TypeScript) + Prisma 6 / Supabase (PostgreSQL) + Vercel | 1 repo TypeScript, triển khai Vercel + Supabase miễn phí và nhanh | Tách React + Express (2 repo khó quản lý) | Cả nhóm / VT4 |
| D-03 | `19/12/2026` | Đề tài chính thức: **#5 LeadPro – CRM bất động sản** | Kết quả bốc thăm chính thức buổi 1 (`K2_Nhom` dòng 9) | — | Lớp / GV |
| D-04 | `19/12/2026` | **M5 (AI) dùng kiến trúc Hybrid**: công thức server tính điểm `0–100` (`NONG >= 75`, `AM 45–74`, `LANH < 45`) + LLM (`gemini-4-hydrogen`) chỉ diễn đạt lý do & soạn tin nhắn nháp + guardrail chống bịa giá/chính sách + bắt buộc duyệt trước khi gửi + fallback `QUY_TAC` | Đảm bảo AI không chấm điểm tùy tiện, không bịa giá BĐS, không tự gửi tin sai cho khách, vẫn chạy được khi API lỗi/hết quota | Giao toàn bộ việc tính điểm & gửi tin tự động cho LLM (rủi ro cao, khó kiểm thử) | VT6 – Văn Trường |
