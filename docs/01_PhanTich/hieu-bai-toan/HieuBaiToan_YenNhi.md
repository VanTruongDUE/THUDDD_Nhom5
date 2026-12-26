# Hiểu bài toán — Nguyễn Thị Yến Nhi (VT3 – UI/UX + Frontend · Module M3)

| Thông tin | Chi tiết |
| --- | --- |
| **Sinh viên** | **Nguyễn Thị Yến Nhi** · Lớp `50K14.2` |
| **Môn học** | `MIS3032_1 – Thực hành Lập trình ứng dụng doanh nghiệp với AI` (Kỳ 2, 2026–2027) |
| **Nhóm & Đề tài** | **Nhóm 5** — **Đề tài #5: LeadPro – CRM bất động sản** |
| **Vai trò & Phần phụ trách** | **VT3 – UI/UX Designer + Frontend** · **M3 – Cơ hội bán hàng và lịch hẹn** |
| **Liên kết tài liệu nhóm** | Điểm đau `P-04` · Yêu cầu `REQ-05`, `REQ-06` · Quy tắc `BR-02`, `BR-04` · User Stories `US-M3-01..03` |
| **Lịch báo cáo cá nhân** | **Báo cáo lần 1:** `02/01/2027` lúc `14:15`, hạn nộp `31/12/2026 23:59` · **Báo cáo lần 2:** `23/01/2027` lúc `14:15`, hạn nộp `21/01/2027 23:59` |

---

## 1. Bối cảnh doanh nghiệp: Sàn bất động sản đang gặp khó khăn gì?

**LeadPro** là CRM dành cho một sàn bất động sản có khoảng **40 nhân viên kinh doanh**, chia thành nhiều đội. Hiện tại, thông tin khách và tiến độ làm việc được ghi rời rạc trong các file Excel cá nhân. Nhân viên khó theo dõi tập trung khách nào đã có nhu cầu thật, đang ở bước nào trong quá trình mua, hoặc đã hẹn tư vấn/xem nhà vào thời gian nào.

Đối với **M3 – Cơ hội bán hàng và lịch hẹn**, điểm đau trực tiếp là **P-04: theo dõi cơ hội và lịch hẹn thủ công**:

| Vấn đề hiện tại | Ảnh hưởng trong công việc | Hậu quả |
| --- | --- | --- |
| Cơ hội bán hàng nằm trong ghi chú hoặc bảng tính riêng | Nhân viên khó biết mỗi khách đang ở bước tiếp cận, hẹn xem, đặt cọc hay đã chốt/thất bại | Tiến độ bị cập nhật thiếu nhất quán; trưởng nhóm khó theo dõi các cơ hội của đội |
| Lịch tư vấn/xem nhà không gắn rõ với cơ hội | Nhân viên phải nhớ hoặc tra cứu thủ công thông tin khách, cơ hội, thời gian và địa điểm | Có nguy cơ quên hoặc nhầm lịch, làm gián đoạn trải nghiệm khách hàng |
| Chuyển khách sang cơ hội và cập nhật tiến độ không theo một quy trình thống nhất | Trạng thái lead và cơ hội có thể không phản ánh đúng tiến trình thực tế | Dữ liệu cơ hội và báo cáo KPI ở các module liên quan khó tin cậy |

Các tài liệu nhóm chưa cung cấp số liệu đã đo về số lịch bị quên, tỷ lệ cơ hội rơi rụng hay thời gian nhân viên mất để theo dõi. Vì vậy, các tác động trên được xem là vấn đề nghiệp vụ cần giải quyết, không gán thành số liệu thực tế đã khảo sát.

## 2. Module M3 giải quyết vấn đề ra sao?

M3 đưa việc theo dõi cơ hội và lịch hẹn vào một luồng thống nhất, liên kết với lead đã được M2 quản lý:

1. Khi nhân viên xác nhận lead có nhu cầu thật (`CO_NHU_CAU`), nhân viên tạo cơ hội bán hàng từ lead đó. Khi chuyển đổi hợp lệ, lead thành `DA_CHUYEN_CO_HOI` và cơ hội bắt đầu ở giai đoạn `TIEP_CAN`.
2. Nhân viên theo dõi, cập nhật cơ hội theo pipeline: `TIEP_CAN` → `HEN_XEM` → `DAT_COC` → `CHOT_THANH_CONG`, hoặc kết thúc ở `THAT_BAI`. Hệ thống không cho phép nhảy sang trạng thái không hợp lệ.
3. Nhân viên tạo, cập nhật và theo dõi lịch tư vấn/xem nhà gắn với cơ hội. Lịch hẹn có thời gian, địa điểm và ghi chú; lịch đặt trong quá khứ phải bị từ chối.
4. Dữ liệu M3 được lưu tập trung để nhân viên theo dõi công việc và các module liên quan có thể sử dụng thông tin cơ hội. Quyền xem/thao tác phải theo phạm vi người dùng (`BR-02`).

**Phạm vi vai trò VT3 của tôi:**
- **UI/UX chung:** xây dựng prototype bấm được cho luồng chính và Design System v1 (màu sắc, font, nút, biểu mẫu, bảng) để các module có giao diện nhất quán.
- **M3 cá nhân:** thiết kế mockup và triển khai giao diện cho pipeline cơ hội, chi tiết/tạo-cập nhật cơ hội và danh sách/tạo-cập nhật lịch hẹn; thể hiện rõ trạng thái tải, chưa có dữ liệu và lỗi.
- **Báo cáo lần 2:** giao diện frontend thực tế cần khớp Design System; chuẩn bị ảnh đối chiếu prototype với phần đã triển khai.

### Vị trí của M3 trong LeadPro

- **M1** xác thực người dùng và phạm vi quyền; **M2** quản lý lead và trạng thái chăm sóc.
- **M3** tiếp nhận lead đủ điều kiện thành cơ hội, theo dõi tiến độ bán hàng và các lịch hẹn của cơ hội.
- **M5** có thể hỗ trợ đánh giá/chăm sóc lead trước khi chuyển đổi; M3 không thay thế chức năng AI của M5.
- **M4** sử dụng dữ liệu cơ hội để tổng hợp KPI, như số cơ hội và kết quả chốt.

## 3. Ai dùng M3 và thao tác theo quy trình nào?

### 3.1. Người dùng và phạm vi

| Người dùng | Nhu cầu liên quan đến M3 |
| --- | --- |
| **Nhân viên kinh doanh (`NV_KINH_DOANH`)** | Tạo cơ hội từ lead mình được giao; cập nhật pipeline; tạo, sửa và theo dõi lịch hẹn tư vấn/xem nhà gắn với cơ hội |
| **Trưởng nhóm (`TRUONG_NHOM`)** | Theo dõi dữ liệu cơ hội trong đội mình để hỗ trợ nhân viên và nắm tiến độ |
| **Giám đốc (`GIAM_DOC`) / Quản trị viên (`ADMIN`)** | Truy cập dữ liệu theo phạm vi toàn sàn tương ứng với vai trò |

Mọi màn hình và thao tác phải tuân thủ phân quyền: nhân viên kinh doanh chỉ thao tác với dữ liệu thuộc phạm vi được giao; trưởng nhóm trong đội mình; giám đốc/quản trị viên theo phạm vi toàn sàn (`BR-02`).

### 3.2. Luồng thao tác chính

1. Nhân viên mở lead đang ở trạng thái `CO_NHU_CAU` và kiểm tra thông tin khách.
2. Nhân viên tạo cơ hội bán hàng, nhập thông tin cần thiết như tên dự án, giá trị dự kiến và ngày chốt dự kiến nếu có.
3. Lead chuyển sang `DA_CHUYEN_CO_HOI`; cơ hội được tạo ở giai đoạn `TIEP_CAN`.
4. Trong quá trình tư vấn, nhân viên cập nhật cơ hội theo các bước pipeline hợp lệ.
5. Khi thống nhất buổi tư vấn hoặc xem nhà, nhân viên tạo lịch hẹn gắn với cơ hội, nhập thời gian và địa điểm, sau đó có thể cập nhật thông tin lịch khi cần.
6. Nhân viên xem danh sách cơ hội và lịch hẹn để biết việc cần theo dõi; các trạng thái và thông tin liên quan được trình bày nhất quán, dễ nhận biết.

### 3.3. Ví dụ minh họa

Chị **Nguyễn Minh Anh** quan tâm một căn hộ và đã xác nhận có nhu cầu. Nhân viên kinh doanh mở lead của chị trong LeadPro, tạo cơ hội cho dự án đang tư vấn. Hệ thống chuyển lead sang `DA_CHUYEN_CO_HOI` và khởi tạo cơ hội ở `TIEP_CAN`.

Sau khi trao đổi, nhân viên cập nhật tiến độ cơ hội theo pipeline. Khi chị Minh Anh đồng ý đi xem nhà vào một buổi hẹn sắp tới, nhân viên tạo lịch hẹn gắn với cơ hội, nhập thời gian và địa điểm. Nếu nhập thời gian đã qua, hệ thống không lưu lịch và giao diện hiển thị thông báo lỗi phù hợp. Nhân viên có thể quay lại danh sách để xem cơ hội và lịch hẹn cần theo dõi.

*Đây là tình huống minh họa với dữ liệu giả định, không phải hồ sơ khách hàng thật.*

## 4. Đo thành công của M3 và phần việc VT3 bằng gì?

Các chỉ tiêu dưới đây bám theo yêu cầu và quy tắc hiện có; không khẳng định là số liệu hiệu quả đã đo tại doanh nghiệp.

| Góc độ | Chỉ tiêu kiểm chứng | Ý nghĩa |
| --- | --- | --- |
| **Chuyển lead thành cơ hội** | `100%` luồng chuyển đổi hợp lệ từ lead `CO_NHU_CAU` tạo cơ hội ở `TIEP_CAN` và cập nhật lead thành `DA_CHUYEN_CO_HOI` | Tránh tạo cơ hội nhưng trạng thái lead không đồng bộ (`REQ-05`, `BR-04`) |
| **Pipeline hợp lệ** | `0` trường hợp chuyển giai đoạn bất hợp lệ được hệ thống chấp nhận | Bảo đảm tiến độ cơ hội phản ánh đúng quy trình (`BR-04`) |
| **Quản lý lịch hẹn** | `100%` lịch hẹn được tạo gắn với cơ hội; `0` lịch có thời gian trong quá khứ được lưu thành công | Giữ lịch sử tư vấn/xem nhà gắn với đúng cơ hội (`REQ-06`) |
| **Phân quyền** | `100%` trường hợp kiểm thử chỉ xem/thao tác đúng phạm vi vai trò và đội | Bảo vệ dữ liệu khách hàng và cơ hội (`BR-02`) |
| **Trải nghiệm giao diện** | Prototype bấm được thể hiện đầy đủ luồng M3; giao diện thực tế thống nhất với Design System và có trạng thái tải/rỗng/lỗi | Giúp nhân viên hiểu tiến độ và thao tác mà không phải dựa vào bảng tính riêng |
| **Kiểm chứng báo cáo lần 2** | Có ít nhất `8` test case M3 với kết quả thực tế | Chứng minh các luồng cơ hội, pipeline, lịch hẹn và quyền truy cập hoạt động theo yêu cầu môn học |

## Đầu ra cá nhân cần bàn giao

- **Báo cáo lần 1:** 2–4 user stories M3 có acceptance criteria; mockup M3 nằm trong prototype bấm được; cùng VT3 hoàn thiện Design System v1 và prototype luồng chính.
- **Báo cáo lần 2:** Functional Specification M3; giao diện M3 hoạt động trong sản phẩm; ít nhất 8 test case M3 có kết quả chạy thật; ảnh so sánh prototype và giao diện triển khai.
- **Trong cả quá trình:** cập nhật AI Usage Log cá nhân khi sử dụng AI đáng kể và có commit GitHub cá nhân thể hiện phần đóng góp.
