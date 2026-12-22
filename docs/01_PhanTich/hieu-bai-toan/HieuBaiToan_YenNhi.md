# Hiểu bài toán — Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend · M3)

| Thông tin | Nội dung |
| --- | --- |
| Dự án | LeadPro – CRM bất động sản (Nhóm 5) |
| Module | M3 – Cơ hội bán hàng và lịch hẹn |
| Căn cứ | `REQ-05`, `REQ-06`, `P-04`, `BR-02`, `BR-04` |

## 1. Sàn bất động sản 40 nhân viên kinh doanh đang đau/mất gì?

LeadPro phục vụ sàn bất động sản có khoảng **40 nhân viên kinh doanh**. Theo tài liệu AS-IS/TO-BE của nhóm, thông tin khách hàng và hoạt động theo dõi bán hàng còn được ghi nhận rời rạc trong Excel cá nhân, nhiều thao tác vẫn thực hiện thủ công.

Điểm đau trực tiếp của M3 là **P-04 – Theo dõi cơ hội bán hàng và lịch hẹn thủ công**. Nhân viên phải tự theo dõi khách đang ở giai đoạn nào, đồng thời tự ghi nhớ lịch tư vấn/xem nhà. Việc này có thể khiến tiến độ cập nhật chậm, quên lịch, bỏ lỡ buổi hẹn và gián đoạn chăm sóc khách, làm tăng nguy cơ mất cơ hội giao dịch.

*Tài liệu nhóm chưa có số liệu đo về số lịch bị bỏ lỡ, số cơ hội thất bại do quên lịch, chi phí hoặc thời gian ghi chép; không tự đặt số liệu thiệt hại hiện trạng.*

## 2. Module M3 giải quyết vấn đề đó ra sao?

M3 quản lý tập trung **cơ hội bán hàng và lịch hẹn tư vấn/xem nhà**, đáp ứng `REQ-05`, `REQ-06`:

- Chuyển lead `CO_NHU_CAU` thành cơ hội; theo `BR-04`, lead chuyển thành `DA_CHUYEN_CO_HOI`, cơ hội bắt đầu ở `TIEP_CAN`.
- Theo dõi pipeline: `TIEP_CAN` → `HEN_XEM` → `DAT_COC` → `CHOT_THANH_CONG` hoặc `THAT_BAI`; không cho chuyển trạng thái bất hợp lệ (`BR-04`).
- Tạo, cập nhật và theo dõi lịch hẹn tư vấn/xem nhà gắn với cơ hội.
- Tuân thủ `BR-02`: `NV_KINH_DOANH` thao tác dữ liệu được giao; `TRUONG_NHOM` trong đội mình; `GIAM_DOC`/`ADMIN` trong phạm vi toàn sàn.

Trong quy trình chung, M2 cung cấp lead; M3 quản lý cơ hội và lịch hẹn; dữ liệu cơ hội hỗ trợ M4 tổng hợp KPI. M5 hỗ trợ chấm điểm lead và soạn tin nhắn, không thay thế chức năng pipeline của M3.

## 3. Ai dùng module và sử dụng qua những bước nào?

- **NVKD:** xử lý dữ liệu được giao; tạo cơ hội, cập nhật giai đoạn, quản lý lịch hẹn.
- **Trưởng nhóm:** theo dõi dữ liệu thuộc đội mình.
- **Giám đốc/Quản trị viên:** truy cập dữ liệu trong phạm vi toàn sàn.

**Luồng ví dụ:** NVKD mở lead được giao ở `CO_NHU_CAU` → tạo cơ hội → hệ thống tạo cơ hội ở `TIEP_CAN` và chuyển lead thành `DA_CHUYEN_CO_HOI` → NVKD cập nhật giai đoạn theo `BR-04` → tạo lịch tư vấn/xem nhà gắn với cơ hội → theo dõi, cập nhật lịch hẹn. Quy mô dự án khoảng **40 NVKD**; số đội, số cơ hội và số lịch hẹn thực tế chưa được xác nhận.

## 4. Đo thành công bằng chỉ số gì?

Các chỉ số dưới đây là **đề xuất đo lường** theo `REQ-05`, `REQ-06`, chưa phải KPI mục tiêu đã được nhóm phê duyệt:

- **Tỷ lệ chuyển lead thành cơ hội:** số lead `CO_NHU_CAU` chuyển thành công / tổng lead `CO_NHU_CAU` được xử lý trong kỳ.
- **Tỷ lệ cơ hội được cập nhật giai đoạn:** số cơ hội được cập nhật giai đoạn trong kỳ / tổng cơ hội cần theo dõi trong kỳ.
- **Tỷ lệ lịch hẹn được ghi nhận:** số lịch hẹn phát sinh được ghi trên LeadPro / tổng lịch hẹn phát sinh được xác định trong kỳ.
- **Tỷ lệ cơ hội chốt thành công:** số cơ hội `CHOT_THANH_CONG` / tổng cơ hội đã kết thúc (`CHOT_THANH_CONG` và `THAT_BAI`).

**Cần thống nhất thêm:** ERD có `LichHen.trangThai` nhưng tài liệu chưa định nghĩa đầy đủ trạng thái lịch hẹn và cách xác định lịch hoàn thành/bị bỏ lỡ. Chưa đặt mục tiêu phần trăm khi chưa có dữ liệu cơ sở.
