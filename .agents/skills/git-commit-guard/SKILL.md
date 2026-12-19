---
name: git-commit-guard
description: >-
  Use this skill before committing, pushing, or opening a Pull Request in THUDDD_Nhom5
  (LeadPro – CRM bất động sản, MIS3032 Nhóm 5). Verifies personal Git author identity,
  branch naming conventions, Conventional Commits format, scans staged changes for leaked
  API keys/secrets/.env/birthdates/real PII, and checks FS/Test/AI Log/M5 workspace sync.
---

# Git Commit & PR Guard — LeadPro (`THUDDD_Nhom5`)

Chạy kiểm tra này **trước mỗi lần commit / push / mở PR** trong repo **LeadPro – CRM bất động sản** (Nhóm 5) để tránh mất điểm do lộ API key (`-1` điểm Điểm 3) hoặc thiếu commit cá nhân (Điểm 3 tối đa `5`).

## Bước 1: Kiểm tra danh tính Git & Nhánh làm việc

```bash
git config user.name
git config user.email
git branch --show-current
```

- Đảm bảo `user.name` và `user.email` là **tài khoản GitHub cá nhân của thành viên thực hiện** (không dùng chung tài khoản).
- Nhánh theo quy ước: `feature/M1..M6-ten-chuc-nang`, `fix/Mx-ten-loi`, `docs/...`, `test/...` (không push trực tiếp code chưa review lên `main`, trừ commit khởi tạo được nhóm thống nhất).

## Bước 2: Quét secret, `.env` và dữ liệu nhạy cảm trong staged diff

```bash
git status -s
git diff --cached --name-only
git diff --cached | grep -iE "(AIza[0-9A-Za-z_-]{20,}|sk-[0-9A-Za-z_-]{16,}|ghp_[0-9A-Za-z]{20,}|gho_[0-9A-Za-z]{20,}|SUPABASE_SERVICE_ROLE_KEY|SESSION_SECRET=.{10,}|BEGIN (RSA|EC|OPENSSH) PRIVATE KEY)" || echo "No obvious secret pattern found"
```

- **Chặn commit ngay** nếu xuất hiện `.env`, `.env.local`, `prisma/*.db`, file khóa `.pem`/`.key`, API key, token, mật khẩu thật, **ngày sinh sinh viên**, hoặc SĐT/email thật của khách hàng.
- Không bao giờ in lại giá trị secret thật ra màn hình/log khi báo cáo.

## Bước 3: Kiểm tra thông điệp Conventional Commit

Đúng định dạng: `<loại>(<phạm-vi>): <mô tả ngắn tiếng Việt>`
- `<loại>`: `feat` | `fix` | `docs` | `test` | `refactor` | `chore`
- `<phạm-vi>`: `M1`..`M6` | `lib` | `ui` | `00_QuanLy`..`07_BaoCao` | `VanTruong`
- Ví dụ đạt cho LeadPro: `feat(M5): thêm guardrail chống bịa chiết khấu BĐS (BR-08)`

## Bước 4: Checklist tài liệu đi kèm

- Đổi API / ERD / Business Rule ảnh hưởng thành viên khác? → Ghi `D-xx` trong `docs/00_QuanLy/decision-log.md`.
- Hoàn thiện/sửa chức năng module? → Cập nhật `docs/03_FS/FS_Mx_*.md` và `docs/00_QuanLy/truy-vet.md`.
- Sửa bug? → Cập nhật `docs/04_Test/bug-list.md` kèm test chống tái diễn; lưu output vào `docs/04_Test/bang-chung/`.
- Sửa tài liệu/code **M5 (AI)**? → Kiểm tra đồng bộ giữa `workspace/VanTruong_AI_Engineer/` và `docs/`.
- Có dùng AI đáng kể? → Thêm 1 dòng vào `docs/06_AI_Log/AI_Usage_Log_<TenSV>.md`.

## Bước 5: Kết luận

Báo rõ **ĐẠT (an toàn để commit/PR)** hoặc **CHẶN (nêu cụ thể mục cần sửa trước khi commit)**.
