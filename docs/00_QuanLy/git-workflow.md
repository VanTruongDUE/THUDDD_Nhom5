# Hướng dẫn Quy trình Làm việc với Git — LeadPro (Nhóm 5)

Tài liệu copy-paste từng bước giúp cả **6 thành viên Nhóm 5** làm việc an toàn trên repo `https://github.com/VanTruongDUE/THUDDD_Nhom5` (có sẵn **Git Hooks** trong `.githooks/` và **GitHub Actions CI** trong `.github/workflows/ci-guard.yml`).

---

## 1. Thiết lập 1 lần duy nhất sau khi clone

```bash
git clone https://github.com/VanTruongDUE/THUDDD_Nhom5.git
cd THUDDD_Nhom5

# 1. Đặt đúng tên và email tài khoản GitHub CÁ NHÂN (bắt buộc — thiếu commit cá nhân ở BC2 ⇒ Điểm 3 tối đa 5)
git config user.name "<Họ và tên của bạn>"
git config user.email "<email-dang-ky-github>"

# 2. Bật bộ Git Hooks bảo vệ chung của nhóm
git config core.hooksPath .githooks
```

Sau bước 2, Git sẽ tự động:
- Chặn commit nếu chưa khai `user.name` / `user.email`.
- Chặn commit trực tiếp lên nhánh `main`.
- Chặn commit `.env`, file khóa `.pem`/`.key`, DB local và chuỗi giống API key (`-1` điểm Điểm 3 nếu lộ).
- Kiểm tra thông điệp commit đúng chuẩn Conventional Commits.

---

## 2. Quy trình làm việc hằng ngày (Feature Branch + PR)

```bash
# Bước 1: Luôn cập nhật main mới nhất trước khi làm việc mới
git checkout main
git pull origin main

# Bước 2: Tạo nhánh riêng theo module của mình
git checkout -b feature/M5-ai-lead-scoring
# (Ví dụ khác: feature/M1-dang-nhap, fix/M2-chong-trung-sdt, docs/01-user-stories, test/M6-api)

# Bước 3: Làm việc, kiểm tra file thay đổi
git status
git diff

# Bước 4: Stage & commit đúng chuẩn Conventional Commits
git add <ten-file-hoac-thu-muc>
git commit -m "feat(M5): thêm hàm tinhDiemLead tính điểm 0-100 (BR-05)"

# Bước 5: Đẩy nhánh lên GitHub
git push -u origin feature/M5-ai-lead-scoring
```

Tiếp theo trên GitHub:
1. Vào repo → bấm **`Compare & pull request`**.
2. Điền đầy đủ checklist trong `.github/PULL_REQUEST_TEMPLATE.md`.
3. Chờ kiểm tra tự động **`guard`** (GitHub Actions) xanh và nhờ **1 thành viên khác review**.
4. Bấm **`Merge pull request`** → sau đó về máy dọn nhánh cũ:
   ```bash
   git checkout main
   git pull origin main
   git branch -d feature/M5-ai-lead-scoring
   ```

---

## 3. Xử lý nhanh khi bị Git Hook chặn

| Thông báo lỗi | Cách xử lý |
| --- | --- |
| `Không được commit trực tiếp lên nhánh 'main'` | Tạo nhánh mới ngay (giữ nguyên code đang sửa): `git checkout -b feature/Mx-ten-viec` rồi commit lại |
| `Thông điệp commit chưa đúng chuẩn` | Viết lại theo dạng `<loại>(<phạm-vi>): <mô tả>`, VD `docs(03_FS): hoàn thiện FS module M2` |
| `PHÁT HIỆN FILE NHẠY CẢM` | Gỡ file khỏi staging: `git reset HEAD .env` (chỉ lưu key trong `.env` local) |
| `PHÁT HIỆN CHUỖI GIỐNG API KEY` | Xóa secret khỏi code/tài liệu, chuyển sang `process.env.AI_API_KEY` |

---

## 4. Bật Branch Protection cho nhánh `main` trên GitHub *(VT6 / Chủ repo làm 1 lần)*

Vào **`https://github.com/VanTruongDUE/THUDDD_Nhom5/settings/branches`** → **`Add classic branch protection rule`**:
1. **Branch name pattern:** `main`
2. Tích **`Require a pull request before merging`** → đặt **`Require approvals: 1`**
3. Tích **`Require status checks to pass before merging`** → chọn check **`guard`**
4. Bấm **`Create` / `Save changes`**
