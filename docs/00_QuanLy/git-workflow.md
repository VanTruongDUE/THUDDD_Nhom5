# Quy trình Git Đơn giản — LeadPro (Nhóm 5)

Repo dùng quy tắc duy nhất: **tạo nhánh riêng rồi mở Pull Request trước khi đưa thay đổi vào `main`**.

## 1. Thiết lập 1 lần sau khi clone

```bash
git clone https://github.com/VanTruongDUE/THUDDD_Nhom5.git
cd THUDDD_Nhom5

git config user.name "<Họ và tên của bạn>"
git config user.email "<email-dang-ky-github>"
git config core.hooksPath .githooks
```

## 2. Quy trình hằng ngày

```bash
git checkout main
git pull origin main
git checkout -b feature/ten-viec

git add <file-hoac-thu-muc>
git commit -m "mô tả ngắn gọn thay đổi"
git push -u origin feature/ten-viec
```

Sau đó lên GitHub mở **Pull Request** vào `main` để merge.

## 3. Bật Branch Protection trên GitHub *(chủ repo làm 1 lần)*

Vào `https://github.com/VanTruongDUE/THUDDD_Nhom5/settings/branches` → **`main`**:
- **Chỉ bật:** `Require a pull request before merging`
- **Không cần bật** status check bắt buộc.
