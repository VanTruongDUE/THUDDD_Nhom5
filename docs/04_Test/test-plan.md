# Test Plan — LeadPro (CRM bất động sản · Nhóm 5)

- **Người viết:** Bùi Lê Lan Thảo (VT5 – QA + Tester)
- **Phiên bản:** v1.0 – `[DD/MM/2026]` · **Bằng chứng test lưu tại:** `docs/04_Test/bang-chung/`

## 1. Phạm vi kiểm thử
- **Trong phạm vi:** 6 module `M1–M6` của **LeadPro** (nghiệp vụ `BR-01..BR-10`, validate, phân quyền đội KD, thông báo lỗi `{ loi }`), tính năng AI `M5` (bộ đánh giá `20` tình huống & kiểm thử fallback), giao diện Chrome `1280px` & `430px`.
- **Ngoài phạm vi:** gửi SMS/Zalo OA thật, tổng đài VoIP, kiểm thử tải lớn > 50 người dùng đồng thời.

## 2. Loại kiểm thử
| Loại | Công cụ | Người viết | Tiêu chí đạt |
| --- | --- | --- | --- |
| Unit test | Vitest | Chủ module, VT5 rà soát | 100% đạt |
| API test (tích hợp) | Script TypeScript / Postman | VT5 | 100% đạt |
| Đánh giá AI (`M5`) | `ai-eval-set.json` (20 tình huống) | VT6 – Văn Trường | BC1: ≥ 10 mẫu; BC2: ≥ 18/20 LLM & 20/20 fallback `QUY_TAC` |
| UI thủ công | Chrome + ảnh (`docs/05_Release/hinh/`) | VT3, VT5 | Đủ 3 trạng thái tải/rỗng/lỗi |
| Kiểm tra kiểu | `npm run lint` (`tsc --noEmit`) | VT4 | 0 lỗi |

## 3. Tiêu chí phát hành
- `≥ 8` test case / module (`≥ 48` TC cả nhóm) có kết quả chạy thật & bằng chứng trong `bang-chung/`.
- Không còn lỗi **Nghiêm trọng** / **Cao** chưa đóng trong `bug-list.md`.
- Không lộ API key/mật khẩu thật hay ngày sinh/PII trong repo.
