# Workspace Cá nhân — Hồ Văn Trường (VT6 – AI Engineer · M5)

- **Dự án:** **LeadPro – CRM bất động sản** (Nhóm 5 – Đề tài #5)
- **Sinh viên:** Hồ Văn Trường · **MSSV:** `241121521250` · **Lớp:** `50K21.2` · **Email:** `241121521250@due.edu.vn`
- **Module phụ trách:** **M5 – AI chấm điểm khách tiềm năng (có giải thích); soạn tin nhắn chăm sóc**
- **Phòng học:** `C202` · **Buổi 4 (`09/01/2027`):** Nghỉ
- **Lịch báo cáo cá nhân:**
  - **BC1 (Buổi 3 — `02/01/2027`):** **`14:30`** *(Hạn nộp: **`31/12/2026 23:59`**)*
  - **BC2 (Buổi 6 — `23/01/2027`):** **`14:30`** *(Hạn nộp: **`21/01/2027 23:59`**)*

## 1. Bản đồ tài liệu trong workspace này & bản đồng bộ trong `docs/`

| File trong workspace cá nhân | Nội dung | Bản chính thức nộp môn học (`docs/`) |
| --- | --- | --- |
| [`01_HieuBaiToan_M5_LeadPro.md`](01_HieuBaiToan_M5_LeadPro.md) | 1 trang "Hiểu bài toán" M5 (BC1 – Điểm 1) | [`docs/01_PhanTich/hieu-bai-toan/HieuBaiToan_VanTruong.md`](../../docs/01_PhanTich/hieu-bai-toan/HieuBaiToan_VanTruong.md) |
| [`02_UserStories_M5_LeadPro.md`](02_UserStories_M5_LeadPro.md) | 4 User Stories (`US-M5-01..04`) + 12 AC Given/When/Then có số liệu | Đồng bộ trong [`docs/01_PhanTich/user-stories.md`](../../docs/01_PhanTich/user-stories.md) |
| [`03_ThietKe_AI_M5_LeadPro.md`](03_ThietKe_AI_M5_LeadPro.md) | Kiến trúc Hybrid, công thức điểm, Prompt, Guardrail, Fallback, API & Bảo mật | Đồng bộ trong [`docs/03_FS/FS_M5_VanTruong.md`](../../docs/03_FS/FS_M5_VanTruong.md) |
| [`04_BoDanhGia_AI_20TinhHuong.md`](04_BoDanhGia_AI_20TinhHuong.md) | Bộ 20 tình huống đánh giá (`AI-01..10` BC1, `AI-11..20` BC2) | [`docs/04_Test/ai-eval-design.md`](../../docs/04_Test/ai-eval-design.md), [`ai-eval-set.json`](../../docs/04_Test/ai-eval-set.json) |
| [`05_TestCases_M5_LeadPro.md`](05_TestCases_M5_LeadPro.md) | 12 Test Cases (`TC-M5-01..12`, vượt mức tối thiểu ≥ 8) | Ghi kết quả thật sang Google Sheet `test-cases` & `test-report` |
| [`06_Mockup_Spec_M5.md`](06_Mockup_Spec_M5.md) | Đặc tả giao diện M5 + prompt sinh prototype bấm được | Gắn link vào [`docs/02_ThietKe/prototype-link.md`](../../docs/02_ThietKe/prototype-link.md) |
| [`07_KichBan_BaoCao_5Phut_VanTruong.md`](07_KichBan_BaoCao_5Phut_VanTruong.md) | Kịch bản nói 5 phút (`14:30`) + 6 câu hỏi đáp GV dự kiến | [`docs/07_BaoCao/kich-ban-bao-cao.md`](../../docs/07_BaoCao/kich-ban-bao-cao.md) |
| *(Nhật ký AI cá nhân)* | Bắt buộc ghi thật mỗi lần dùng AI | [`docs/06_AI_Log/AI_Usage_Log_VanTruong.md`](../../docs/06_AI_Log/AI_Usage_Log_VanTruong.md) |

## 2. Mục tiêu điểm cá nhân theo Rubric `K2_Rubric`

| Cột điểm | Tiêu chí của Trường (VT6 – M5) | Điểm tối đa | Hành động để đạt điểm tối đa |
| --- | --- | --- | --- |
| **Điểm 1 (10%)** | Hiểu bài toán + phân tích + AI Log + trình bày | `10.0` | Đọc kỹ `01_HieuBaiToan_M5_LeadPro.md`, thuộc số liệu ví dụ `93/100 (NONG)` |
| **Điểm 2 (30%)** | `ai-eval-design` (≥ 10 mẫu) + 4 US + prototype bấm được + truy vết + đúng hạn | `10.0` | Dựng prototype M5 có đủ 3 trạng thái (`đang tải / rỗng / lỗi`) & nộp trước `31/12 23:59` |
| **Điểm 3 (60%)** | Demo URL thật + `FS_M5` + ≥ 8 TC có bằng chứng + commit cá nhân + `ai-eval-result` (≥ 20 mẫu) + AI Log cuối | `10.0` | Code `src/lib/ai/*`, chạy `npm run ai:eval` thật với `gemini-4-hydrogen`, commit bằng tài khoản `VanTruongDUE`, **0% lộ API key** |

## 3. Lộ trình cá nhân của Trường

- [ ] **19–22/12:** Đọc & chỉnh lại các file `01`–`04`, xác nhận công thức điểm `tinhDiemLead` với BA (Diệu Minh) và cấu trúc bảng DB với Backend (Huỳnh Như).
- [ ] **23–27/12:** Dùng prompt trong `06_Mockup_Spec_M5.md` tạo prototype M5 bấm được trên v0/Lovable/Claude Artifacts, gắn link vào `prototype-link.md`.
- [ ] **28–30/12:** Hoàn thiện ≥ 3 dòng thật trong `AI_Usage_Log_VanTruong.md`, tập nói kịch bản 5 phút BC1.
- [ ] **31/12 (`23:59`):** Chốt nộp BC1 → **02/01 (`14:30`):** Báo cáo BC1.
- [ ] **03–15/01:** Code M5 trên nhánh `feature/M5-ai-lead-scoring-soan-tin` (`chamDiem.ts`, `soanTin.ts`, `guardrail.ts`, `llm.ts`, 4 API routes + UI panels), viết unit test + chạy `ai-eval-set.json` (20 tình huống) bằng `gemini-4-hydrogen`.
- [ ] **16–20/01:** Thử tấn công guardrail (nhét giá bịa, JSON sai, timeout) để ghi ít nhất 1 lỗi AI & cách sửa vào `bug-list.md` + `AI_Usage_Log_VanTruong.md`. Điền kết quả thật vào `TC-M5-01..12`.
- [ ] **21/01 (`23:59`):** Chốt nộp BC2 → **23/01 (`14:30`):** Báo cáo BC2.
