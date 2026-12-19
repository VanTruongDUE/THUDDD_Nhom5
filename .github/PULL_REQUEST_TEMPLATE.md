## Mô tả thay đổi — LeadPro (CRM bất động sản · Nhóm 5)
- **Module:** `M1` / `M2` / `M3` / `M4` / `M5` / `M6` / `Khác`
- **Loại:** `feat` / `fix` / `docs` / `test` / `refactor` / `chore`
- **Tóm tắt:** (PR này giải quyết việc gì cho LeadPro?)

## Truy vết (`docs/00_QuanLy/truy-vet.md`)
- **REQ:** `REQ-__`
- **User Story:** `US-M__-__`
- **Business Rule:** `BR-__` (`BR-01..BR-10`)
- **Bug (nếu sửa lỗi):** `BUG-__`

## Checklist bắt buộc trước khi Merge
- [ ] Code nằm trên nhánh `feature/Mx-...` / `fix/...` / `docs/...` (không push thẳng lên `main`).
- [ ] Đã chạy `git-commit-guard`: không có `.env`, API key, mật khẩu thật, ngày sinh hoặc dữ liệu cá nhân thật.
- [ ] Commit bằng tài khoản GitHub cá nhân của người phụ trách.
- [ ] Nghiệp vụ/phân quyền đội KD (`BR-02`)/validate nằm phía server; lỗi trả `{ "loi": "..." }`.
- [ ] Với `M5`: điểm do server tính (`BR-05`), không bịa giá BĐS (`BR-08`), `canDuyetTruocGui = true` (`BR-09`), có fallback `QUY_TAC`.
- [ ] Màn hình UI có đủ 3 trạng thái: đang tải, rỗng (`.rong`), lỗi (`.bao-loi`).
- [ ] Đã chạy test liên quan và lưu bằng chứng vào `docs/04_Test/bang-chung/` (nếu có).
- [ ] Đã cập nhật `docs/03_FS/FS_Mx_*.md`, `API.md`, `truy-vet.md` và `AI_Usage_Log_<TenSV>.md` (nếu có dùng AI).
- [ ] *(Nếu sửa M5)* Đã đồng bộ `workspace/VanTruong_AI_Engineer/` ↔ `docs/`.

## Bằng chứng kiểm thử
(Dán kết quả chạy test, ảnh chụp màn hình hoặc link demo Vercel)

## Reviewer
- Người review: `@...`
- Đã kiểm tra theo skill `.agents/skills/project-review/SKILL.md`: [ ] Đạt
