# Đặc tả Giao diện & Prototype — Module M3 · LeadPro

| Thông tin | Chi tiết |
| --- | --- |
| **Người phụ trách** | Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend · Module M3) |
| **Dự án** | LeadPro – CRM bất động sản · Nhóm 5 |
| **Prototype tương tác** | [prototype-m3.html](prototype-m3.html) |
| **Truy vết** | `REQ-05`, `REQ-06` · `US-M3-01..03` · `BR-02`, `BR-04` |

## 1. Mục tiêu và phạm vi

Prototype mô phỏng cách nhân viên kinh doanh chuyển một lead đủ điều kiện thành cơ hội, theo dõi tiến độ bán hàng và quản lý lịch tư vấn/xem nhà. Dữ liệu trong prototype là dữ liệu giả lập, thay đổi trong phiên trình duyệt và không được lưu vào hệ thống thật.

Prototype là một trang HTML độc lập, dùng cùng bố cục điều hướng, màu sắc, chữ, nút và trạng thái giao diện với [prototype M5](prototype-m5.html) và [Design System v1](../design-system.md).

## 2. Màn hình và luồng chính

### 2.1. Danh sách cơ hội và pipeline

- Các cơ hội được sắp theo giai đoạn: `TIEP_CAN` → `HEN_XEM` → `DAT_COC` → `CHOT_THANH_CONG`.
- Mỗi thẻ cơ hội cho biết khách hàng, dự án, giá trị dự kiến và ngày chốt dự kiến; chọn thẻ để mở chi tiết.
- Có bộ đếm tổng quan, tìm kiếm theo khách/dự án/mã, lọc theo giai đoạn và khu vực riêng cho cơ hội `THAT_BAI`.
- Nút **Tạo cơ hội** mở biểu mẫu chọn lead. Lead ở `CO_NHU_CAU` được chuyển thành cơ hội mới ở `TIEP_CAN`; lead `KHONG_PHU_HOP` bị từ chối kèm giải thích.

### 2.2. Chi tiết cơ hội

- Hiển thị khách hàng, mã cơ hội, dự án, giá trị dự kiến, ngày chốt dự kiến, người phụ trách, đội và ghi chú.
- Thanh tiến độ cho biết giai đoạn hiện tại; nút **Cập nhật giai đoạn** chỉ chấp nhận bước kế tiếp hoặc kết thúc giao dịch ở `THAT_BAI`.
- Lịch hẹn của cơ hội được hiển thị tại cùng màn hình; người dùng có thể tạo lịch mới hoặc sửa lịch đã có.

### 2.3. Danh sách lịch hẹn

- Hiển thị lịch sắp tới và lịch đã qua theo thời gian, cùng khách/cơ hội, địa điểm, giai đoạn và thao tác sửa.
- Biểu mẫu tạo/sửa lịch gồm cơ hội, thời gian, địa điểm và ghi chú.
- Thời gian hẹn phải ở tương lai. Nếu nhập thời gian đã qua, giao diện báo lỗi và không tạo lịch hoặc ghi đè lịch đang có.

## 3. Trạng thái và phạm vi truy cập

Nút **Xem thử trạng thái** cho phép trình diễn các trạng thái và chọn vai trò mô phỏng:

- **Mặc định:** dữ liệu cơ hội và lịch hẹn mẫu.
- **Đang tải:** trạng thái chờ tải dữ liệu.
- **Chưa có dữ liệu:** lời hướng dẫn và nút bắt đầu tạo dữ liệu phù hợp với màn hình đang mở.
- **Không có quyền:** thông báo rằng người dùng chỉ được xem/thao tác dữ liệu trong phạm vi được giao.
- **Nhân viên kinh doanh:** chỉ xem cơ hội được giao trực tiếp cho mình.
- **Trưởng nhóm · Đội 1:** xem cơ hội và lịch hẹn thuộc Đội 1, bao gồm dữ liệu do nhân viên khác trong đội phụ trách.

Trong trạng thái mặc định, prototype mở ở vai trò nhân viên kinh doanh; lựa chọn vai trò và trạng thái chỉ phục vụ bấm thử bằng dữ liệu giả lập.

## 4. Ánh xạ User Stories

| User Story | Hành vi có thể bấm thử |
| --- | --- |
| `US-M3-01` | Tạo cơ hội từ lead `CO_NHU_CAU`; thử lead `KHONG_PHU_HOP` để thấy thông báo từ chối |
| `US-M3-02` | Mở cơ hội, cập nhật từng bước pipeline; thử bỏ qua giai đoạn; ghi nhận `THAT_BAI` |
| `US-M3-03` | Xem lịch hẹn; tạo mới, sửa; thử lưu lịch trong quá khứ và kiểm tra phân quyền |

## 5. Kịch bản demo gợi ý

1. Mở cơ hội **Nguyễn Minh Anh** và xem giai đoạn cùng lịch hẹn sắp tới.
2. Thử chuyển cơ hội từ `TIEP_CAN` thẳng sang `DAT_COC`; xác nhận hệ thống từ chối, sau đó chuyển đúng sang `HEN_XEM`.
3. Tạo cơ hội từ lead đã xác nhận có nhu cầu; thử lại bằng lead không phù hợp.
4. Mở lịch hẹn, sửa một lịch hoặc tạo lịch vào ngày mai lúc `09:30`; sau đó thử nhập thời gian hôm qua để xem kiểm tra lỗi.
5. Trong **Xem thử trạng thái**, đổi từ nhân viên kinh doanh sang trưởng nhóm để so sánh phạm vi dữ liệu; sau đó minh họa `Đang tải`, `Chưa có dữ liệu`, `Không có quyền`.
