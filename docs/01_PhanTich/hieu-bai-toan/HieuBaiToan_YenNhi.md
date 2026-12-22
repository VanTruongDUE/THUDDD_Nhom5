# Hiểu bài toán — Nguyễn Thị Yến Nhi (VT3 – UI/UX Designer + Frontend · Module M3)

| **Thông tin** | **Chi tiết** |
|---|---|
| **Sinh viên** | **Nguyễn Thị Yến Nhi** · MSSV `241121514244` · Lớp `50K14.2` |
| **Môn học / Phòng** | `MIS3032_1 – Thực hành Lập trình ứng dụng doanh nghiệp với AI` (Kỳ 2, năm học 2026–2027) · Phòng `C202` |
| **Nhóm & Đề tài** | **Nhóm 5** (6 thành viên) — **Đề tài #5: LeadPro – CRM bất động sản** |
| **Vai trò & Phần phụ trách** | **VT3 – UI/UX Designer + Frontend** · **Module M3 – Cơ hội bán hàng và lịch hẹn** |
| **Liên kết tài liệu nhóm** | Điểm đau `P-04` · Yêu cầu `REQ-05`, `REQ-06` · Quy tắc nghiệp vụ `BR-02`, `BR-04` · User Stories `US-M3-01..03` (trong đó `US-M3-02..03 – phần User Stories do VT3 phụ trách hoàn thiện.) |
| **Lịch báo cáo cá nhân** | **Báo cáo lần 1:** `02/01/2027` (`14:15`, hạn nộp `31/12/2026 23:59`) · **Báo cáo lần 2:** `23/01/2027` (`14:15`, hạn nộp `21/01/2027 23:59`) |

---

## 1. Bối cảnh doanh nghiệp: Sàn bất động sản đang gặp khó khăn gì và mất gì?

Dự án **LeadPro** phục vụ một sàn giao dịch bất động sản có khoảng **40 nhân viên kinh doanh**, chia thành nhiều đội. Theo Project Charter và tài liệu phân tích AS-IS/TO-BE của nhóm, hiện tại thông tin khách hàng tiềm năng được nhân viên ghi nhận rời rạc trong các file Excel cá nhân. Quy trình theo dõi khách, cơ hội bán hàng và lịch hẹn chưa được tập trung trên một hệ thống chung.

Trong quy trình hiện tại, sau khi tiếp nhận thông tin khách hàng, nhân viên tự chọn khách để liên hệ, tự ghi chú quá trình tư vấn và tự theo dõi lịch hẹn. Khi khách đã có nhu cầu, việc theo dõi cơ hội và lịch xem nhà vẫn phụ thuộc nhiều vào ghi nhớ hoặc ghi chép riêng của từng nhân viên. Đây là vấn đề mà **Module M3 – Cơ hội bán hàng và lịch hẹn** trực tiếp giải quyết.

### 1.1. Điểm đau P-04 và tác động

| **Vấn đề hiện tại** | **Biểu hiện trong công việc** | **Ai bị ảnh hưởng?** | **Tác động đối với doanh nghiệp** |
|---|---|---|---|
| Theo dõi cơ hội bán hàng thủ công | Nhân viên tự ghi chú khách đang ở bước tư vấn nào, đã hẹn xem nhà hay đã đặt cọc; thông tin có thể nằm ở nhiều file hoặc ghi chú cá nhân. | Nhân viên kinh doanh, trưởng nhóm | Khó nắm tình trạng từng cơ hội; việc cập nhật và bàn giao thông tin thiếu nhất quán; trưởng nhóm khó theo dõi tiến độ hỗ trợ nhân viên. |
| Quản lý lịch hẹn chưa tập trung | Lịch tư vấn hoặc lịch xem nhà được ghi riêng, không gắn chặt với hồ sơ cơ hội trên một nơi thống nhất. | Nhân viên kinh doanh, khách hàng | Có nguy cơ quên lịch, nhầm thời gian/địa điểm hoặc không cập nhật kết quả sau buổi hẹn; trải nghiệm khách hàng bị ảnh hưởng. |
| Khó theo dõi hành trình từ nhu cầu đến giao dịch | Thông tin khách có nhu cầu, lịch hẹn và giai đoạn bán hàng chưa được thể hiện xuyên suốt. | Nhân viên, trưởng nhóm, giám đốc | Khó nhận biết cơ hội đang bị chậm ở bước nào; khó tổng hợp dữ liệu để đánh giá hiệu quả bán hàng. |

### 1.2. Doanh nghiệp đang mất gì?

- **Thời gian:** Nhân viên phải tìm lại ghi chú, kiểm tra nhiều nơi và hỏi lại thông tin lịch hẹn thay vì xem tập trung trên hệ thống.
- **Cơ hội doanh thu:** Khi không theo dõi sát giai đoạn bán hàng hoặc bỏ lỡ lịch xem nhà, khách hàng có thể trì hoãn hoặc không tiếp tục giao dịch.
- **Chất lượng phục vụ:** Khách có thể phải xác nhận lại thông tin, chờ nhân viên phản hồi hoặc gặp tình trạng lịch hẹn không được cập nhật chính xác.
- **Khả năng quản lý:** Trưởng nhóm và giám đốc thiếu một góc nhìn thống nhất để theo dõi số lượng cơ hội theo từng giai đoạn và tình trạng lịch hẹn.

**Lưu ý về số liệu:** Tài liệu Project Charter và AS-IS/TO-BE hiện chưa cung cấp số liệu khảo sát về số lịch bị quên, số giao dịch mất, số giờ nhân viên dùng để cập nhật cơ hội hoặc giá trị doanh thu bị ảnh hưởng. Vì vậy, không sử dụng các con số ước lượng như dữ liệu thực tế. Nhóm cần đo hoặc thống nhất giả định riêng nếu muốn đặt mục tiêu định lượng.

### 1.3. Vị trí của M3 trong quy trình AS-IS và TO-BE

| **Quy trình hiện tại (AS-IS)** | **Quy trình đề xuất (TO-BE)** |
|---|---|
| Nhân viên nhập và theo dõi thông tin khách trong Excel cá nhân. | M2 quản lý tập trung thông tin khách hàng tiềm năng. |
| Nhân viên tự ghi chú tiến trình tư vấn và cơ hội. | Khi khách có nhu cầu, M3 tạo cơ hội bán hàng và theo dõi pipeline. |
| Nhân viên ghi lịch tư vấn/xem nhà riêng, có nguy cơ quên hoặc thiếu cập nhật. | M3 quản lý lịch hẹn gắn với cơ hội bán hàng. |
| Trưởng nhóm phải hỏi nhân viên hoặc tổng hợp thủ công để nắm tình hình. | Dữ liệu cơ hội được cung cấp cho M4 phục vụ báo cáo KPI và tỷ lệ chuyển đổi. |

---

## 2. Module M3 giải quyết vấn đề đó ra sao?

**Mục tiêu của M3** là cung cấp nơi làm việc tập trung để nhân viên kinh doanh chuyển lead đã có nhu cầu thành cơ hội bán hàng, theo dõi giai đoạn của cơ hội và quản lý lịch tư vấn/xem nhà gắn với cơ hội đó. M3 giúp giảm phụ thuộc vào ghi chú cá nhân và hỗ trợ theo dõi quá trình bán hàng xuyên suốt hơn.

### 2.1. Các chức năng trọng tâm

| **Chức năng** | **Mô tả nghiệp vụ** | **Yêu cầu liên quan** | **Kết quả mong muốn** |
|---|---|---|---|
| Chuyển lead thành cơ hội | Nhân viên chọn lead đã có nhu cầu và tạo cơ hội bán hàng từ lead đó. | `REQ-05`, `US-M3-01`, `BR-04` | Lead được chuyển sang `DA_CHUYEN_CO_HOI`; cơ hội mới bắt đầu ở giai đoạn `TIEP_CAN` theo quy trình nhóm. |
| Theo dõi pipeline cơ hội | Nhân viên xem và cập nhật giai đoạn của cơ hội theo tiến trình bán hàng. | `REQ-05`, `US-M3-02`, `BR-04` | Người dùng nhận biết cơ hội đang ở giai đoạn nào; việc chuyển giai đoạn tuân thủ quy tắc trạng thái. |
| Tạo và cập nhật lịch hẹn | Nhân viên tạo, cập nhật và theo dõi lịch tư vấn/xem nhà gắn với một cơ hội. | `REQ-06`, `US-M3-01`, `US-M3-03` | Thông tin lịch hẹn được lưu tập trung và liên kết với cơ hội tương ứng. |
| Xem danh sách lịch hẹn | Nhân viên theo dõi các lịch hẹn đã tạo để chủ động chuẩn bị và cập nhật quá trình làm việc. | `REQ-06`, `US-M3-03` | Nhân viên có thể tra cứu lịch hẹn thay vì phụ thuộc vào ghi chú rời rạc. |
| Kiểm soát quyền truy cập | Hệ thống giới hạn dữ liệu theo vai trò và phạm vi nhân viên/đội kinh doanh. | `BR-02` | Người dùng chỉ xem và thao tác dữ liệu trong phạm vi được cấp quyền. |

### 2.2. Quy trình trạng thái cơ hội theo BR-04

Theo Business Rules của nhóm, vòng đời cơ hội bán hàng được quy định như sau:

`TIEP_CAN → HEN_XEM → DAT_COC → CHOT_THANH_CONG`

Cơ hội cũng có thể kết thúc ở trạng thái `THAT_BAI`. Hệ thống không cho phép chuyển trạng thái bỏ qua bước không hợp lệ.

| **Giai đoạn** | **Ý nghĩa nghiệp vụ** | **Ví dụ hoạt động của nhân viên** |
|---|---|---|
| `TIEP_CAN` | Cơ hội mới được tạo và nhân viên bắt đầu tiếp cận/tư vấn. | Liên hệ khách, xác nhận nhu cầu và tìm hiểu sản phẩm phù hợp. |
| `HEN_XEM` | Cơ hội đã đi đến bước hẹn xem nhà theo quy trình. | Thống nhất thời gian và địa điểm xem nhà với khách; ghi nhận lịch hẹn trên hệ thống. |
| `DAT_COC` | Cơ hội đã đạt đến bước đặt cọc. | Cập nhật giai đoạn sau khi giao dịch đạt điều kiện đặt cọc theo quy trình của sàn. |
| `CHOT_THANH_CONG` | Cơ hội kết thúc thành công. | Ghi nhận giao dịch đã chốt thành công. |
| `THAT_BAI` | Cơ hội kết thúc không thành công. | Ghi nhận cơ hội không tiếp tục được giao dịch. |

**Ví dụ kiểm soát nghiệp vụ:** Nếu một cơ hội đang ở `TIEP_CAN`, người dùng không được tự chuyển thẳng sang `DAT_COC` nếu quy trình yêu cầu đi qua `HEN_XEM`. Quy tắc chuyển trạng thái hợp lệ được kiểm soát theo `BR-04` và phần xử lý trạng thái dùng chung của dự án.

### 2.3. Nguyên tắc phân quyền và phối hợp với các module

- **M1 – Người dùng và phân quyền:** cung cấp thông tin người dùng, vai trò và phạm vi đội kinh doanh. M3 phải tuân thủ `BR-02`.
- **M2 – Khách tiềm năng:** cung cấp lead đầu vào để M3 tạo cơ hội. M3 không thay thế chức năng quản lý lead của M2.
- **M3 – Cơ hội và lịch hẹn:** chịu trách nhiệm quản lý cơ hội, giai đoạn pipeline và lịch tư vấn/xem nhà.
- **M4 – Báo cáo KPI:** sử dụng dữ liệu cơ hội để tổng hợp số lượng cơ hội, tiến trình và kết quả bán hàng theo phạm vi được phép.
- **M5 – AI:** hỗ trợ chấm điểm lead và soạn tin nhắn chăm sóc. M5 không thay thế việc nhân viên quản lý pipeline và lịch hẹn trong M3.

### 2.4. Những nội dung M3 không tự đặt thêm

Các tài liệu nhóm hiện xác nhận M3 có chức năng tạo/cập nhật/theo dõi lịch hẹn, nhưng chưa quy định đầy đủ các chính sách như: xử lý hai lịch trùng giờ, giới hạn số lần đổi lịch, quy trình hủy lịch, nhắc lịch tự động hoặc thời hạn hoàn thành lịch. Những nội dung này chỉ được đưa vào yêu cầu chính thức khi nhóm thống nhất và cập nhật tài liệu nghiệp vụ.

---

## 3. Ai sử dụng Module M3 và sử dụng qua những bước nào?

### 3.1. Đối tượng sử dụng và phạm vi quyền

| **Người dùng** | **Phạm vi theo BR-02** | **Nhu cầu khi sử dụng M3** |
|---|---|---|
| **Nhân viên kinh doanh (`NV_KINH_DOANH`)** | Chỉ xem/thao tác dữ liệu được giao cho chính mình. | Tạo cơ hội từ lead có nhu cầu; theo dõi pipeline; tạo, cập nhật và tra cứu lịch tư vấn/xem nhà. |
| **Trưởng nhóm kinh doanh (`TRUONG_NHOM`)** | Xem dữ liệu thuộc đội mình quản lý. | Theo dõi tiến độ cơ hội và lịch hẹn của nhân viên trong đội để hỗ trợ khi cần. |
| **Giám đốc (`GIAM_DOC`)** | Xem dữ liệu toàn sàn. | Theo dõi tình hình cơ hội bán hàng và kết quả chung của sàn. |
| **Quản trị viên (`ADMIN`)** | Phạm vi toàn sàn theo quy tắc phân quyền của nhóm. | Hỗ trợ quản trị và vận hành hệ thống. |

### 3.2. Quy trình sử dụng chính của nhân viên kinh doanh

**Bước 1 – Mở lead có nhu cầu**

Nhân viên đăng nhập LeadPro và mở hồ sơ khách hàng tiềm năng được phân công. Theo vòng đời Lead trong `BR-04`, lead cần ở trạng thái `CO_NHU_CAU` trước khi chuyển thành cơ hội.

**Bước 2 – Tạo cơ hội bán hàng**

Nhân viên chọn thao tác tạo cơ hội và nhập các thông tin theo biểu mẫu M3. Theo cấu trúc dữ liệu ERD nhóm đã cung cấp, cơ hội có các thông tin như khách tiềm năng liên kết, nhân viên phụ trách, tên dự án, giá trị dự kiến, giai đoạn và ngày chốt dự kiến.

Khi tạo thành công theo `US-M3-01`:
- Lead chuyển từ `CO_NHU_CAU` sang `DA_CHUYEN_CO_HOI`.
- Cơ hội mới được tạo ở giai đoạn `TIEP_CAN`.

**Bước 3 – Theo dõi và cập nhật pipeline**

Nhân viên mở danh sách cơ hội, xem giai đoạn hiện tại và cập nhật khi tiến trình bán hàng thay đổi. Việc chuyển giai đoạn phải tuân thủ `BR-04`; nếu trạng thái chuyển không hợp lệ, hệ thống từ chối thay đổi theo quy tắc nghiệp vụ.

**Bước 4 – Tạo lịch tư vấn/xem nhà**

Từ cơ hội tương ứng, nhân viên tạo lịch hẹn và nhập thông tin lịch. Theo ERD, bảng `LichHen` có các trường được xác định gồm:
- `coHoiId`: cơ hội liên quan;
- `nhanVienId`: nhân viên phụ trách;
- `thoiGianHen`: thời gian hẹn;
- `diaDiem`: địa điểm;
- `trangThai`: trạng thái lịch hẹn;
- `ghiChu`: ghi chú.

**Bước 5 – Theo dõi và cập nhật lịch hẹn**

Nhân viên mở danh sách lịch hẹn để kiểm tra thông tin, cập nhật khi có thay đổi và theo dõi lịch đã tạo. Các thao tác cụ thể phải tuân theo quy tắc và API M3 đã được nhóm thống nhất.

### 3.3. Ví dụ minh họa một cơ hội bán hàng

> **Đây là dữ liệu giả định để minh họa quy trình, không phải dữ liệu khách hàng thật hoặc số liệu khảo sát của doanh nghiệp.**

Giả sử nhân viên kinh doanh A đang phụ trách một lead có trạng thái `CO_NHU_CAU`. Khách quan tâm một căn hộ tại khu vực Hải Châu và đồng ý trao đổi thêm về sản phẩm.

| **Thông tin minh họa** | **Giá trị** |
|---|---|
| Khách hàng | Khách hàng A (tên giả định) |
| Trạng thái lead trước khi chuyển | `CO_NHU_CAU` |
| Nhân viên phụ trách | Nhân viên kinh doanh A |
| Tên dự án quan tâm | Dự án căn hộ A (tên giả định) |
| Giá trị dự kiến | `3.000.000.000 VNĐ` (giả định) |
| Giai đoạn cơ hội khi tạo | `TIEP_CAN` |
| Ngày chốt dự kiến | `31/01/2027` (giả định) |

Luồng xử lý:
1. Nhân viên A mở lead của Khách hàng A.
2. Nhân viên tạo cơ hội bán hàng từ lead đang ở `CO_NHU_CAU`.
3. Hệ thống tạo cơ hội ở giai đoạn `TIEP_CAN` và cập nhật lead thành `DA_CHUYEN_CO_HOI`.
4. Sau khi trao đổi và thống nhất bước xem nhà, nhân viên cập nhật giai đoạn cơ hội theo quy trình hợp lệ sang `HEN_XEM`.
5. Nhân viên tạo lịch hẹn gắn với cơ hội, ví dụ: thời gian `09:00 ngày 27/12/2026`, địa điểm `Nhà mẫu dự án A` (đều là dữ liệu giả định).
6. Sau buổi hẹn, nhân viên tiếp tục cập nhật tiến trình cơ hội theo kết quả thực tế và quy tắc của sàn.

Ví dụ này cho thấy cơ hội và lịch hẹn được liên kết với nhau, giúp nhân viên theo dõi cả tiến trình bán hàng lẫn hoạt động làm việc với khách.

### 3.4. Các tình huống cần hệ thống hỗ trợ

| **Tình huống** | **Kết quả mong muốn** | **Căn cứ hiện có** |
|---|---|---|
| Lead chưa ở trạng thái `CO_NHU_CAU` nhưng người dùng muốn tạo cơ hội | Không cho tạo cơ hội trái với điều kiện chuyển đổi đã xác định. | Vòng đời Lead trong `BR-04`; cần đặc tả chi tiết trong FS/API. |
| Tạo cơ hội thành công từ lead `CO_NHU_CAU` | Lead thành `DA_CHUYEN_CO_HOI`, cơ hội ở `TIEP_CAN`. | `US-M3-01`, `BR-04`. |
| Người dùng cập nhật giai đoạn cơ hội không hợp lệ | Từ chối cập nhật và hiển thị thông báo lỗi phù hợp. | `BR-04`. |
| Nhân viên truy cập cơ hội/lịch hẹn ngoài phạm vi được giao | Từ chối truy cập theo quyền. | `BR-02`. |
| Người dùng tạo hoặc cập nhật lịch hẹn | Lưu lịch hẹn gắn với cơ hội tương ứng và cho phép theo dõi lại. | `REQ-06`; chi tiết validation cần được xác nhận trong API/FS. |

**Ghi chú:** User Story hiện có `US-M3-01` nêu tình huống đặt lịch hẹn trong quá khứ thì báo lỗi không hợp lệ. Tuy nhiên, Business Rules `BR-01..BR-10` hiện chưa mô tả riêng quy tắc ngày quá khứ cho lịch hẹn. Vì vậy, đây là điều kiện đã xuất hiện trong User Story nhưng cần được nhóm xác nhận/bổ sung thành quy tắc hoặc yêu cầu chi tiết trước khi coi là quy tắc nghiệp vụ chính thức.

---

## 4. Đo thành công của Module M3 bằng những chỉ số nào?

Để đánh giá M3, cần theo dõi cả mức độ sử dụng chức năng, chất lượng cập nhật dữ liệu và kết quả quản lý cơ hội/lịch hẹn. Các chỉ số dưới đây là **đề xuất đo lường**; nhóm chưa cung cấp số liệu nền (baseline) hoặc mục tiêu phần trăm chính thức cho M3, do đó chưa tự đặt ngưỡng đạt.

| **Góc độ đánh giá** | **Chỉ số đề xuất** | **Cách tính / cách đo** | **Ý nghĩa** |
|---|---|---|---|
| Chuyển đổi lead thành cơ hội | Tỷ lệ chuyển lead đủ điều kiện thành cơ hội | `Số lead CO_NHU_CAU đã chuyển thành cơ hội / Tổng số lead CO_NHU_CAU đủ điều kiện × 100%` | Đánh giá khả năng đưa khách có nhu cầu vào quy trình bán hàng. |
| Cập nhật pipeline | Tỷ lệ cơ hội có giai đoạn được cập nhật | `Số cơ hội được cập nhật giai đoạn trong kỳ / Tổng số cơ hội cần theo dõi trong kỳ × 100%` | Đánh giá mức độ cập nhật tiến trình và tính đầy đủ của dữ liệu cơ hội. |
| Quản lý lịch hẹn | Tỷ lệ lịch hẹn được ghi nhận trên hệ thống | `Số lịch hẹn phát sinh được ghi nhận trên LeadPro / Tổng số lịch hẹn phát sinh × 100%` | Đánh giá mức độ chuyển từ ghi chép rời rạc sang quản lý tập trung. |
| Thực hiện lịch hẹn | Tỷ lệ lịch hẹn hoàn thành | `Số lịch hẹn có trạng thái hoàn thành / Tổng số lịch hẹn đến hạn × 100%` | Theo dõi mức độ thực hiện các lịch tư vấn/xem nhà. |
| Kết quả bán hàng | Tỷ lệ cơ hội chốt thành công | `Số cơ hội CHOT_THANH_CONG / Tổng số cơ hội đã kết thúc (CHOT_THANH_CONG + THAT_BAI) × 100%` | Đánh giá kết quả chuyển đổi ở cuối pipeline. |
| Hiệu quả thao tác | Thời gian trung bình tạo một cơ hội hoặc lịch hẹn | Đo thời gian từ lúc người dùng bắt đầu thao tác đến khi hệ thống lưu thành công. | Đánh giá mức độ thuận tiện của giao diện và quy trình thao tác. |
| Chất lượng dữ liệu | Tỷ lệ cơ hội/lịch hẹn có đủ trường bắt buộc | `Số bản ghi hợp lệ, đủ trường bắt buộc / Tổng số bản ghi được tạo × 100%` | Đánh giá độ đầy đủ của dữ liệu phục vụ theo dõi và báo cáo. |

### 4.1. Cách kiểm chứng trong phạm vi bài tập

- **Ở Báo cáo lần 1:** kiểm tra prototype M3 có thể mô phỏng luồng chính từ tạo cơ hội, xem/cập nhật pipeline đến tạo và theo dõi lịch hẹn; có trạng thái đang tải, rỗng và lỗi theo yêu cầu giao diện chung.
- **Ở Báo cáo lần 2:** kiểm thử các chức năng M3 trên sản phẩm chạy được; ghi nhận kết quả thực tế của tối thiểu `8` test case theo yêu cầu môn học; đối chiếu dữ liệu hiển thị với API và quy tắc nghiệp vụ.
- **Khi có dữ liệu vận hành:** nhóm có thể đo các chỉ số ở bảng trên theo ngày/tuần/tháng và so sánh trước – sau khi sử dụng LeadPro.

### 4.2. Kết luận

Module M3 là mắt xích nối từ **khách hàng tiềm năng có nhu cầu** sang **quá trình bán hàng có thể theo dõi được**. Bằng việc quản lý cơ hội theo pipeline và lưu lịch tư vấn/xem nhà gắn với từng cơ hội, M3 giúp nhân viên kinh doanh chủ động hơn trong công việc, hỗ trợ trưởng nhóm theo dõi tiến độ và cung cấp dữ liệu có cấu trúc cho M4 báo cáo KPI.

Hiệu quả của M3 không chỉ nằm ở việc tạo được cơ hội hoặc lịch hẹn, mà còn ở khả năng cập nhật đúng tiến trình, hạn chế bỏ sót thông tin và giúp các thành viên trong sàn phối hợp dựa trên dữ liệu tập trung.

---

## Tài liệu căn cứ

1. `docs/00_QuanLy/project-charter.md` – Bối cảnh doanh nghiệp, phạm vi dự án, người dùng và lịch báo cáo.
2. `docs/00_QuanLy/team-roles.md` – Thông tin thành viên, vai trò VT3 và lịch báo cáo cá nhân.
3. `docs/01_PhanTich/quy-trinh-AS-IS-TO-BE.md` – Điểm đau `P-04` và quy trình đề xuất.
4. `docs/01_PhanTich/requirements.md` – `REQ-05`, `REQ-06`.
5. `docs/01_PhanTich/business-rules.md` – `BR-02`, `BR-04`.
6. `docs/01_PhanTich/user-stories.md` – `US-M3-01` và phần phân công bổ sung `US-M3-02..03`.
7. `docs/01_PhanTich/README.md` và `docs/01_PhanTich/hieu-bai-toan/README.md` – Quy định tài liệu phân tích và bốn câu hỏi bắt buộc của trang “Hiểu bài toán”.
8. Tài liệu ERD / từ điển dữ liệu do VT4 cung cấp – Các trường của `CoHoiBanHang` và `LichHen`.
