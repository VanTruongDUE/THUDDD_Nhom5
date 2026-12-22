# Hiểu bài toán — Nguyễn Thị Yến Nhi (VT3 – UI/UX Designer + Frontend · Module M3)

| **Thông tin** | **Chi tiết** |
|---|---|
| **Sinh viên** | Nguyễn Thị Yến Nhi · MSSV `241121514244` · Lớp `50K14.2` |
| **Môn học / Phòng** | `MIS3032_1 – Thực hành Lập trình ứng dụng doanh nghiệp với AI` · Phòng `C202` |
| **Nhóm & Đề tài** | Nhóm 5 – LeadPro: CRM bất động sản |
| **Vai trò & phạm vi** | VT3 – UI/UX Designer + Frontend · M3 – Cơ hội bán hàng và lịch hẹn |
| **Yêu cầu liên quan** | `REQ-05`, `REQ-06` |
| **Điểm đau liên quan** | `P-04` – Theo dõi cơ hội bán hàng và lịch hẹn thủ công |
| **Tài liệu nghiệp vụ** | `business-rules.md`, `user-stories.md`, ERD / từ điển dữ liệu nhóm |
| **Báo cáo lần 1** | 02/01/2027 · 14:15 · Hạn nộp 31/12/2026 23:59 |
| **Báo cáo lần 2** | 23/01/2027 · 14:15 · Hạn nộp 21/01/2027 23:59 |

---

## 1. Bối cảnh doanh nghiệp: Sàn bất động sản đang gặp khó khăn gì và mất gì?

LeadPro được xây dựng cho một sàn giao dịch bất động sản có khoảng **40 nhân viên kinh doanh**, được tổ chức thành các đội. Theo Project Charter và tài liệu phân tích AS-IS/TO-BE của nhóm, thông tin khách hàng tiềm năng và hoạt động bán hàng hiện còn được ghi nhận rời rạc trong các file Excel cá nhân; một số công việc theo dõi vẫn phụ thuộc vào ghi chú và sự ghi nhớ của từng nhân viên.

Điểm đau liên quan trực tiếp đến module M3 là **P-04 – Theo dõi cơ hội bán hàng và lịch hẹn thủ công**. Sau khi khách hàng thể hiện nhu cầu, nhân viên cần tiếp tục theo dõi quá trình tư vấn, các giai đoạn bán hàng và lịch hẹn tư vấn/xem nhà. Nếu thông tin nằm ở nhiều nơi hoặc không được cập nhật kịp thời, nhân viên và trưởng nhóm sẽ khó nắm chính xác tình trạng của từng cơ hội.

### 1.1. Biểu hiện và tác động của P-04

| **Vấn đề hiện tại** | **Biểu hiện trong công việc** | **Đối tượng ảnh hưởng** | **Tác động có thể phát sinh** |
|---|---|---|---|
| Theo dõi cơ hội bán hàng thủ công | Nhân viên tự ghi chú khách đang ở bước tư vấn nào, đã hẹn xem nhà hay đã đặt cọc. | Nhân viên kinh doanh, trưởng nhóm | Khó nắm tình trạng từng cơ hội; việc cập nhật và bàn giao thông tin có thể thiếu nhất quán. |
| Quản lý lịch hẹn chưa tập trung | Lịch tư vấn/xem nhà được ghi riêng, chưa được theo dõi tập trung cùng hồ sơ cơ hội. | Nhân viên kinh doanh, khách hàng | Có nguy cơ quên lịch, nhầm thời gian/địa điểm hoặc không cập nhật thông tin sau buổi hẹn. |
| Khó theo dõi xuyên suốt hành trình bán hàng | Thông tin khách có nhu cầu, lịch hẹn và giai đoạn bán hàng chưa được thể hiện xuyên suốt trên một hệ thống. | Nhân viên, trưởng nhóm, giám đốc | Khó nhận biết cơ hội đang chậm ở bước nào và khó tổng hợp dữ liệu phục vụ quản lý. |

### 1.2. Doanh nghiệp đang mất gì?

- **Thời gian:** Nhân viên có thể phải tìm lại ghi chú, kiểm tra nhiều nơi hoặc hỏi lại thông tin lịch hẹn thay vì tra cứu trên một hệ thống tập trung.
- **Cơ hội kinh doanh:** Khi không theo dõi sát tiến trình hoặc bỏ lỡ lịch hẹn, khách hàng có thể trì hoãn hoặc không tiếp tục giao dịch.
- **Chất lượng phục vụ:** Khách hàng có thể phải xác nhận lại thông tin hoặc chờ nhân viên phản hồi khi lịch hẹn chưa được cập nhật rõ ràng.
- **Khả năng quản lý:** Trưởng nhóm và giám đốc khó có góc nhìn thống nhất về số lượng cơ hội theo từng giai đoạn và tình trạng lịch hẹn.

**Lưu ý về số liệu:** Tài liệu nhóm hiện chưa cung cấp số liệu khảo sát về số lịch bị quên, số giao dịch mất do quên lịch, số giờ nhân viên dùng để cập nhật cơ hội hoặc giá trị doanh thu bị ảnh hưởng. Vì vậy, tài liệu này không tự đặt số liệu thiệt hại hiện trạng. Nếu cần đánh giá định lượng, nhóm cần thu thập dữ liệu thực tế hoặc thống nhất giả định và ghi rõ đó là giả định.

### 1.3. Vị trí của M3 trong quy trình AS-IS và TO-BE

| **AS-IS – Hiện trạng** | **TO-BE – Quy trình hướng tới** |
|---|---|
| Nhân viên nhập và theo dõi thông tin khách trong Excel cá nhân. | M2 quản lý tập trung thông tin khách hàng tiềm năng. |
| Nhân viên tự ghi chú tiến trình tư vấn và cơ hội. | Khi khách có nhu cầu, M3 tạo cơ hội bán hàng và theo dõi pipeline. |
| Nhân viên ghi lịch tư vấn/xem nhà riêng, có thể thiếu cập nhật. | M3 quản lý lịch hẹn gắn với cơ hội bán hàng. |
| Trưởng nhóm phải hỏi nhân viên hoặc tổng hợp thủ công để nắm tình hình. | Dữ liệu cơ hội có cấu trúc có thể được M4 sử dụng để tổng hợp KPI. |

---

## 2. Module M3 giải quyết vấn đề đó ra sao?

**Mục tiêu của M3** là cung cấp nơi làm việc tập trung để nhân viên kinh doanh chuyển lead đã có nhu cầu thành cơ hội bán hàng, theo dõi giai đoạn của cơ hội và quản lý lịch tư vấn/xem nhà gắn với cơ hội đó. M3 hướng đến việc giảm phụ thuộc vào ghi chú cá nhân và giúp quá trình bán hàng được theo dõi rõ ràng hơn.

### 2.1. Các chức năng trọng tâm

| **Chức năng** | **Mô tả nghiệp vụ** | **Yêu cầu / căn cứ** | **Kết quả mong muốn** |
|---|---|---|---|
| Chuyển lead thành cơ hội | Nhân viên tạo cơ hội bán hàng từ lead có nhu cầu. | `REQ-05`, `US-M3-01`, `BR-04` | Theo AC1 của `US-M3-01`, lead chuyển sang `DA_CHUYEN_CO_HOI`, cơ hội mới ở `TIEP_CAN`. |
| Theo dõi pipeline cơ hội | Người dùng xem và cập nhật giai đoạn của cơ hội theo tiến trình bán hàng. | `REQ-05`, `US-M3-02` (được phân công bổ sung), `BR-04` | Nhận biết cơ hội đang ở giai đoạn nào; việc chuyển giai đoạn tuân thủ quy tắc trạng thái. |
| Tạo và cập nhật lịch hẹn | Nhân viên tạo/cập nhật lịch tư vấn hoặc xem nhà gắn với một cơ hội. | `REQ-06`, `US-M3-01`, `US-M3-03` (được phân công bổ sung) | Thông tin lịch hẹn được lưu tập trung và liên kết với cơ hội tương ứng. |
| Xem danh sách lịch hẹn | Nhân viên tra cứu và theo dõi các lịch đã tạo. | `REQ-06`, `US-M3-03` (được phân công bổ sung) | Hạn chế phụ thuộc vào ghi chú rời rạc khi kiểm tra lịch làm việc. |

**Tình trạng User Stories tại thời điểm lập tài liệu:** `US-M3-01` đã có nội dung và AC. `US-M3-02` (cập nhật pipeline cơ hội) và `US-M3-03` (quản lý danh sách lịch hẹn) mới đang được phân công bổ sung, chưa có AC chi tiết trong bản `user-stories.md` được đối chiếu. Vì vậy, các mô tả chức năng tương ứng ở trên thể hiện phạm vi REQ và định hướng công việc, không thay thế User Stories/AC chính thức.

### 2.2. Quy trình trạng thái cơ hội theo BR-04

Theo `business-rules.md`, vòng đời cơ hội bán hàng gồm các trạng thái:

`TIEP_CAN → HEN_XEM → DAT_COC → CHOT_THANH_CONG`

Cơ hội cũng có thể kết thúc ở trạng thái `THAT_BAI`. Việc chuyển trạng thái phải tuân thủ trình tự hợp lệ; hệ thống không cho phép bỏ qua bước trái với quy tắc.

| **Trạng thái** | **Ý nghĩa khái quát theo quy trình** |
|---|---|
| `TIEP_CAN` | Cơ hội mới được tạo và bắt đầu quá trình tiếp cận/tư vấn. |
| `HEN_XEM` | Cơ hội đi đến giai đoạn hẹn xem nhà theo quy trình bán hàng. |
| `DAT_COC` | Cơ hội đạt đến giai đoạn đặt cọc. |
| `CHOT_THANH_CONG` | Cơ hội kết thúc thành công. |
| `THAT_BAI` | Cơ hội kết thúc không thành công. |

Ví dụ: nếu cơ hội đang ở `TIEP_CAN`, người dùng không được tự ý chuyển thẳng sang `DAT_COC` khi quy trình yêu cầu đi qua `HEN_XEM`. Hệ thống cần từ chối chuyển trạng thái không hợp lệ theo `BR-04`.

### 2.3. Phối hợp với các module khác

- **M1 – Người dùng, phân quyền và đội kinh doanh:** cung cấp cơ chế tài khoản, vai trò và thông tin đội nhóm.
- **M2 – Khách tiềm năng và nguồn:** cung cấp lead đầu vào để M3 tạo cơ hội. M3 không thay thế chức năng quản lý lead của M2.
- **M3 – Cơ hội và lịch hẹn:** chịu trách nhiệm quản lý cơ hội, pipeline và lịch tư vấn/xem nhà.
- **M4 – Báo cáo KPI:** có thể sử dụng dữ liệu cơ hội và kết quả bán hàng để tổng hợp báo cáo theo yêu cầu của M4.
- **M5 – AI:** hỗ trợ chấm điểm lead và soạn tin nhắn chăm sóc; không thay thế chức năng quản lý pipeline và lịch hẹn của M3.

### 2.4. Các quy tắc và điểm cần xác nhận

**Quy tắc đã có căn cứ:**

- `BR-04` xác định vòng đời Lead và Opportunity, trong đó Opportunity có các trạng thái `TIEP_CAN`, `HEN_XEM`, `DAT_COC`, `CHOT_THANH_CONG`, `THAT_BAI`.
- `US-M3-01 AC1` quy định trường hợp lead đang ở `CO_NHU_CAU`, khi tạo cơ hội mới thì lead chuyển `DA_CHUYEN_CO_HOI` và cơ hội ở `TIEP_CAN`.
- `US-M3-01 AC2` nêu rằng nếu đặt lịch hẹn trong quá khứ thì khi lưu phải báo lỗi không hợp lệ.

**Điểm cần nhóm xác nhận trước khi coi là quy tắc nghiệp vụ chính thức:**

1. `BR-02` hiện mô tả phạm vi truy cập đối với **lead**. Chưa có nội dung xác nhận rõ BR-02 áp dụng nguyên trạng cho mọi thao tác xem/sửa cơ hội và lịch hẹn. M3 cần phối hợp với người phụ trách M1/BA để thống nhất phạm vi quyền cho hai đối tượng dữ liệu này.
2. Quy tắc không cho đặt lịch trong quá khứ đã xuất hiện trong `US-M3-01 AC2`, nhưng chưa được mô tả thành một BR riêng trong `business-rules.md`. Cần thống nhất và bổ sung vào tài liệu nghiệp vụ/FS nếu nhóm xác nhận đây là quy tắc chính thức.
3. ERD có trường `LichHen.trangThai`, nhưng tài liệu hiện có chưa định nghĩa đầy đủ danh sách giá trị và ý nghĩa từng trạng thái lịch hẹn.
4. Chưa có căn cứ để tự đặt quy tắc về lịch trùng giờ, số lần đổi lịch, hủy lịch, nhắc lịch tự động hoặc thời hạn hoàn thành lịch. Các nội dung này không được xem là chức năng đã chốt nếu nhóm chưa thống nhất.

---

## 3. Ai sử dụng Module M3 và sử dụng qua những bước nào?

### 3.1. Đối tượng sử dụng

| **Vai trò** | **Nhu cầu liên quan đến M3** | **Lưu ý về phạm vi quyền** |
|---|---|---|
| **Nhân viên kinh doanh (`NV_KINH_DOANH`)** | Tạo cơ hội từ lead có nhu cầu; theo dõi pipeline; tạo, cập nhật và tra cứu lịch hẹn. | `BR-02` quy định phạm vi lead được giao cho nhân viên. Phạm vi áp dụng cho cơ hội/lịch hẹn cần được nhóm xác nhận riêng. |
| **Trưởng nhóm (`TRUONG_NHOM`)** | Theo dõi tiến độ bán hàng và lịch hẹn để hỗ trợ nhân viên trong đội. | `BR-02` quy định phạm vi lead thuộc đội; phạm vi cơ hội/lịch hẹn cần được nhóm xác nhận riêng. |
| **Giám đốc (`GIAM_DOC`)** | Theo dõi tình hình cơ hội bán hàng và kết quả chung của sàn. | `BR-02` quy định quyền xem lead trong phạm vi toàn sàn; quyền chi tiết trên cơ hội/lịch hẹn cần đối chiếu thiết kế phân quyền chung. |
| **Quản trị viên (`ADMIN`)** | Hỗ trợ quản trị và vận hành hệ thống. | Cần tuân thủ ma trận quyền chính thức của dự án; không suy diễn thêm quyền nghiệp vụ ngoài tài liệu nhóm. |

### 3.2. Quy trình sử dụng chính của nhân viên kinh doanh

**Bước 1 – Mở lead có nhu cầu**

Nhân viên mở hồ sơ khách hàng tiềm năng được phân công. Theo vòng đời Lead trong `BR-04`, trạng thái `CO_NHU_CAU` là trạng thái được nêu trong `US-M3-01 AC1` cho tình huống tạo cơ hội.

**Bước 2 – Tạo cơ hội bán hàng**

Nhân viên thực hiện thao tác tạo cơ hội từ lead. Theo ERD/từ điển dữ liệu nhóm cung cấp, `CoHoiBanHang` có các trường:

- `khachTiemNangId`: mã khách hàng tiềm năng liên kết;
- `nhanVienId`: mã nhân viên phụ trách;
- `tenDuAn`: tên dự án;
- `giaTriDuKien`: giá trị dự kiến;
- `giaiDoan`: giai đoạn cơ hội;
- `ngayChotDuKien`: ngày chốt dự kiến;
- `createdAt`: thời điểm tạo.

Theo `US-M3-01 AC1`, khi tạo cơ hội thành công từ lead đang ở `CO_NHU_CAU`:

- Lead chuyển sang `DA_CHUYEN_CO_HOI`.
- Cơ hội mới được tạo ở giai đoạn `TIEP_CAN`.

**Bước 3 – Theo dõi và cập nhật pipeline**

Nhân viên xem giai đoạn hiện tại của cơ hội và cập nhật khi tiến trình bán hàng thay đổi. Việc chuyển giai đoạn phải tuân thủ `BR-04`; nếu trạng thái chuyển không hợp lệ, hệ thống từ chối thay đổi.

**Bước 4 – Tạo lịch tư vấn/xem nhà**

Nhân viên tạo lịch hẹn gắn với cơ hội tương ứng. Theo ERD/từ điển dữ liệu nhóm cung cấp, `LichHen` có các trường:

- `coHoiId`: mã cơ hội liên quan;
- `nhanVienId`: mã nhân viên phụ trách;
- `thoiGianHen`: thời gian hẹn;
- `diaDiem`: địa điểm;
- `trangThai`: trạng thái lịch hẹn;
- `ghiChu`: ghi chú.

**Bước 5 – Tra cứu và cập nhật lịch hẹn**

Nhân viên mở danh sách lịch hẹn để kiểm tra thông tin, cập nhật khi có thay đổi và theo dõi lịch đã tạo. Các điều kiện validation và cách xử lý từng trạng thái cần được cụ thể hóa trong User Stories, Functional Specification và API của M3.

### 3.3. Ví dụ minh họa quy trình

> **Dữ liệu dưới đây hoàn toàn giả định để minh họa luồng nghiệp vụ, không phải dữ liệu khách hàng thật hoặc số liệu khảo sát của doanh nghiệp.**

Giả sử nhân viên kinh doanh A phụ trách một lead đang ở trạng thái `CO_NHU_CAU`. Khách hàng quan tâm đến một dự án căn hộ và đồng ý trao đổi thêm.

| **Thông tin minh họa** | **Giá trị giả định** |
|---|---|
| Khách hàng | Khách hàng A |
| Trạng thái lead trước khi chuyển | `CO_NHU_CAU` |
| Nhân viên phụ trách | Nhân viên kinh doanh A |
| Tên dự án | Dự án căn hộ A |
| Giá trị dự kiến | `3.000.000.000 VNĐ` |
| Giai đoạn cơ hội khi tạo | `TIEP_CAN` |
| Ngày chốt dự kiến | `31/01/2027` |

Luồng xử lý minh họa:

1. Nhân viên A mở lead của Khách hàng A.
2. Nhân viên tạo cơ hội bán hàng từ lead đang ở `CO_NHU_CAU`.
3. Hệ thống tạo cơ hội ở `TIEP_CAN` và cập nhật lead thành `DA_CHUYEN_CO_HOI`.
4. Khi tiến trình bán hàng chuyển sang bước hẹn xem, nhân viên cập nhật giai đoạn cơ hội theo trình tự hợp lệ sang `HEN_XEM`.
5. Nhân viên tạo lịch hẹn gắn với cơ hội, ví dụ thời gian `09:00 ngày 27/12/2026` tại `Nhà mẫu dự án A`.
6. Nhân viên tiếp tục theo dõi lịch hẹn và cập nhật tiến trình cơ hội theo kết quả thực tế.

Ví dụ cho thấy cơ hội và lịch hẹn có quan hệ với nhau: cơ hội phản ánh tiến trình bán hàng, còn lịch hẹn ghi nhận một hoạt động tư vấn/xem nhà gắn với cơ hội đó.

### 3.4. Các tình huống cần hệ thống xử lý

| **Tình huống** | **Kết quả mong muốn / yêu cầu hiện có** | **Căn cứ và ghi chú** |
|---|---|---|
| Tạo cơ hội từ lead đang `CO_NHU_CAU` | Tạo cơ hội ở `TIEP_CAN`, đồng thời chuyển lead thành `DA_CHUYEN_CO_HOI`. | `US-M3-01 AC1`, `BR-04`. |
| Cập nhật giai đoạn cơ hội không hợp lệ | Từ chối chuyển trạng thái không hợp lệ. | `BR-04`. |
| Đặt lịch hẹn trong quá khứ | Khi lưu, hiển thị lỗi không hợp lệ. | `US-M3-01 AC2`; cần bổ sung/xác nhận BR tương ứng. |
| Xem hoặc thao tác cơ hội/lịch hẹn ngoài phạm vi được cấp | Hệ thống cần kiểm soát quyền truy cập. | Cần thống nhất phạm vi áp dụng cho M3; không mặc định BR-02 về lead đã bao phủ đầy đủ. |
| Tạo/cập nhật lịch hẹn | Lưu lịch hẹn liên kết với cơ hội và cho phép tra cứu lại. | `REQ-06` và ERD; chi tiết validation cần được xác nhận trong FS/API. |

---

## 4. Đo thành công của Module M3 bằng những chỉ số nào?

Các chỉ số dưới đây là **đề xuất đo lường**, không phải KPI mục tiêu đã được nhóm phê duyệt. Tài liệu hiện chưa có baseline hoặc ngưỡng phần trăm chính thức, vì vậy chưa đặt mục tiêu định lượng.

| **Góc độ** | **Chỉ số đề xuất** | **Cách tính / cách đo** | **Ý nghĩa** |
|---|---|---|---|
| Chuyển đổi lead | Tỷ lệ lead đủ điều kiện được chuyển thành cơ hội | `Số lead CO_NHU_CAU được chuyển thành cơ hội / Tổng số lead CO_NHU_CAU được xử lý × 100%` | Đánh giá khả năng đưa khách có nhu cầu vào quy trình bán hàng. |
| Cập nhật pipeline | Tỷ lệ cơ hội được cập nhật giai đoạn | `Số cơ hội được cập nhật giai đoạn trong kỳ / Tổng số cơ hội cần theo dõi trong kỳ × 100%` | Đánh giá mức độ cập nhật tiến trình bán hàng. |
| Quản lý lịch hẹn | Tỷ lệ lịch hẹn được ghi nhận trên hệ thống | `Số lịch hẹn phát sinh được ghi nhận trên LeadPro / Tổng số lịch hẹn phát sinh được xác định trong kỳ × 100%` | Đánh giá mức độ quản lý lịch hẹn tập trung. |
| Kết quả bán hàng | Tỷ lệ cơ hội chốt thành công | `Số cơ hội CHOT_THANH_CONG / Tổng số cơ hội đã kết thúc (CHOT_THANH_CONG + THAT_BAI) × 100%` | Đánh giá kết quả chuyển đổi ở cuối pipeline. |
| Hiệu quả thao tác | Thời gian trung bình tạo cơ hội/lịch hẹn | Đo thời gian từ lúc bắt đầu thao tác đến khi lưu thành công. | Đánh giá mức độ thuận tiện của giao diện và quy trình. |

**Lưu ý về chỉ số lịch hẹn:** ERD có trường `LichHen.trangThai`, nhưng tài liệu hiện tại chưa định nghĩa đầy đủ các giá trị trạng thái và cách xác định lịch hoàn thành/bị bỏ lỡ. Vì vậy, chưa đưa tỷ lệ hoàn thành hoặc tỷ lệ bỏ lỡ lịch vào nhóm chỉ số có thể tính chính thức cho đến khi trạng thái lịch hẹn được thống nhất.

### 4.1. Cách kiểm chứng trong phạm vi bài tập

- **Báo cáo lần 1:** kiểm tra prototype M3 có thể mô phỏng luồng chính từ tạo cơ hội, xem/cập nhật pipeline đến tạo và tra cứu lịch hẹn; thể hiện các trạng thái giao diện đang tải, rỗng và lỗi theo yêu cầu chung của dự án.
- **Báo cáo lần 2:** kiểm thử các chức năng M3 trên sản phẩm chạy được; ghi nhận kết quả thực tế của tối thiểu `8` test case theo yêu cầu môn học; đối chiếu giao diện với API và quy tắc nghiệp vụ.
- **Khi có dữ liệu vận hành:** nhóm có thể đo các chỉ số đề xuất theo ngày/tuần/tháng và so sánh theo thời gian. Cần thống nhất định nghĩa dữ liệu đầu vào trước khi tính.

### 4.2. Kết luận

M3 là mắt xích nối từ **khách hàng tiềm năng có nhu cầu** sang **quá trình bán hàng có thể theo dõi được**. Bằng việc quản lý cơ hội theo pipeline và lưu lịch tư vấn/xem nhà gắn với từng cơ hội, M3 hướng đến việc giúp nhân viên chủ động hơn, hỗ trợ quản lý theo dõi tiến độ và cung cấp dữ liệu có cấu trúc cho các chức năng báo cáo.

Để M3 được triển khai nhất quán, nhóm cần tiếp tục hoàn thiện User Stories/AC cho cập nhật pipeline và danh sách lịch hẹn; đồng thời xác nhận phạm vi phân quyền đối với cơ hội/lịch hẹn, quy tắc ngày quá khứ và danh sách trạng thái lịch hẹn.

---

## Tài liệu căn cứ

1. `docs/00_QuanLy/project-charter.md` – Bối cảnh doanh nghiệp, phạm vi dự án và người dùng.
2. `docs/00_QuanLy/team-roles.md` – Thông tin thành viên, vai trò VT3 và lịch báo cáo.
3. `docs/01_PhanTich/quy-trinh-AS-IS-TO-BE.md` – Điểm đau `P-04` và quy trình đề xuất.
4. `docs/01_PhanTich/requirements.md` – `REQ-05`, `REQ-06`.
5. `docs/01_PhanTich/business-rules.md` – `BR-02`, `BR-04`.
6. `docs/01_PhanTich/user-stories.md` – `US-M3-01` và phân công bổ sung `US-M3-02..03`.
7. Tài liệu ERD / từ điển dữ liệu do VT4 cung cấp – Các trường của `CoHoiBanHang` và `LichHen`.
