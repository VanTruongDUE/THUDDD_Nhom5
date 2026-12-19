# FS — M4: Báo cáo KPI Nhân viên (`LeadPro`)

| Mục | Nội dung |
| --- | --- |
| Người viết | Nguyễn Thị Huỳnh Như (VT4 – Backend + DevOps) |
| Phiên bản | v0.1 – `[DD/MM/2027]` |
| Màn hình & Route | `/quan-ly/bao-cao-kpi`; `GET /api/bao-cao/kpi?tu=&den=&doiId=` |
| Truy vết | `REQ-07`; `US-M4-01..`; `BR-02`, `BR-10` |
| Code liên quan | `src/lib/time.ts`, `src/app/api/bao-cao/kpi/route.ts` |

## 1. Bảng tham số & Kiểm tra hợp lệ
| Tham số | Kiểu | Bắt buộc | Kiểm tra hợp lệ | Thông báo lỗi |
| --- | --- | --- | --- | --- |
| `tu`, `den` | Date (`YYYY-MM-DD`) | Không | `den >= tu`, khoảng tối đa `92` ngày (`BR-10`) | `"Ngày không hợp lệ"` / `"Chỉ xem tối đa 92 ngày một lần"` |
| `doiId` | Int | Không | Số nguyên dương; `TRUONG_NHOM` bị ép theo đội mình | `"Đội kinh doanh không hợp lệ"` |

## 2. Xử lý từng bước
1. Quy đổi mốc ngày theo múi giờ Việt Nam `UTC+7` qua `src/lib/time.ts`.
2. Tổng hợp theo nhân viên & nguồn khách: số lead mới, số cơ hội, số deal `CHOT_THANH_CONG`, tỉ lệ chuyển đổi, tổng giá trị dự kiến.
3. Thống nhất định nghĩa loại trừ bản ghi không hợp lệ/đã hủy giữa trang Tổng quan và Báo cáo KPI.

## 3. Phân quyền & 3 trạng thái UI
- **Phân quyền:** `GIAM_DOC`/`ADMIN` xem toàn sàn; `TRUONG_NHOM` chỉ xem đội mình; `NV_KINH_DOANH` bị `403`.
- **Trạng thái:** Đang tải, Rỗng (`.rong`), Lỗi (`.bao-loi`).
