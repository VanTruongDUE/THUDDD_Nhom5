# Hiểu bài toán — Hồ Văn Trường (VT6 – AI Engineer · Module M5)

| Thông tin | Chi tiết |
| --- | --- |
| **Sinh viên** | **Hồ Văn Trường** · MSSV `241121521250` · Lớp `50K21.2` |
| **Môn học / Phòng** | `MIS3032_1 – Thực hành Lập trình ứng dụng doanh nghiệp với AI` (Kỳ 2, 2026–2027) · Phòng `C202` |
| **Nhóm & Đề tài** | **Nhóm 5** (6 thành viên) — **Đề tài #5: LeadPro – CRM bất động sản** |
| **Vai trò & Phần phụ trách** | **VT6 – AI Engineer** · **Module M5 – AI chấm điểm khách tiềm năng (có giải thích), tách thông tin điền hồ sơ nhanh từ ghi chú & soạn tin nhắn chăm sóc** |
| **Liên kết tài liệu nhóm** | Điểm đau `P-02`, `P-03` · Yêu cầu `REQ-08`, `REQ-09` · Quy tắc nghiệp vụ `BR-02`, `BR-05..09` · User Stories `US-M5-01..04` |
| **Lịch báo cáo cá nhân** | **Báo cáo lần 1:** `02/01/2027` (`14:30`, hạn nộp `31/12/2026`) · **Báo cáo lần 2:** `23/01/2027` (`14:30`, hạn nộp `21/01/2027`) |

---

## 1. Bối cảnh doanh nghiệp: Sàn bất động sản đang gặp khó khăn gì và mất gì?

Dự án **LeadPro** phục vụ một **sàn bất động sản có 40 nhân viên kinh doanh**, chia thành nhiều đội bán hàng. Hiện tại, thông tin khách tiềm năng đổ về từ Facebook, Zalo, Website, Sự kiện và người quen giới thiệu đều được từng nhân viên tự ghi rời rạc trong file Excel cá nhân.

Khi đặt mình vào công việc hằng ngày của nhân viên kinh doanh và trưởng nhóm, **Module M5 (tính năng AI)** tập trung giải quyết trực tiếp **2 nỗi đau lớn nhất gây mất khách và tốn thời gian**:

| Vấn đề hiện tại | Chuyện gì đang xảy ra hằng ngày? | Doanh nghiệp đang mất gì? *(ước lượng tại sàn 40 nhân viên)* |
| --- | --- | --- |
| **1. Không biết nên gọi cho khách nào trước** | Mỗi ngày một nhân viên nhận khoảng `10–20` khách mới nhưng chỉ nhìn lướt bằng mắt trong Excel, không có tiêu chí chung để phân biệt khách sắp mua với khách mới hỏi tham khảo. | **Mất cơ hội bán hàng & doanh thu:** Nhân viên mất nhiều thời gian gọi cho khách chưa có ngân sách hoặc chưa gấp, trong khi khách có nhu cầu mua ngay trong `30 ngày` bị gọi trễ `2–4 tiếng` → dễ chuyển sang sàn đối thủ, làm rơi giao dịch trị giá `2–3,5 tỷ` (mất hàng chục triệu tiền hoa hồng). |
| **2. Soạn tin nhắn chăm sóc chậm và dễ sai sót** | Sau mỗi cuộc gọi hay buổi xem nhà, nhân viên phải tự nghĩ và gõ tay từng tin nhắn Zalo, SMS hoặc Email theo thói quen cá nhân. | **Mất thời gian & mất uy tín:** Gõ tay mỗi tin mất khoảng `3–5 phút`; chăm sóc `10–15` khách/ngày tốn `30–60 phút/người/ngày` (cả sàn 40 người mất `20–40 giờ/ngày`). Khi vội, nhân viên dễ quên nhu cầu khách hoặc lỡ nhắn nhầm giá bán, ưu đãi, pháp lý chưa được duyệt gây tranh chấp. |
| **3. Nhập liệu hồ sơ từ tin nhắn/ghi chú tốn thời gian và dễ bỏ trống** | Sau mỗi cuộc gọi, nhân viên ngại mở từng ô để gõ lại ngân sách, khu vực, thời gian mua và nguồn khách nên hay bỏ trống thông tin. | **Thiếu dữ liệu chấm điểm chính xác:** Hồ sơ bị bỏ trống khiến hệ thống khó xếp đúng thứ tự ưu tiên khách nóng/ấm, tốn thêm thao tác nhập lại khi bàn giao. |

---

## 2. Module M5 (tính năng AI) giải quyết hai vấn đề đó ra sao?

Mục tiêu của Module M5 không phải là thay thế nhân viên kinh doanh, mà đóng vai **trợ lý giúp nhân viên ưu tiên đúng khách và chăm sóc nhanh, chuẩn mực hơn** qua 3 nguyên tắc nghiệp vụ rõ ràng:

1. **Chấm điểm khách tiềm năng minh bạch (thang `0–100`) kèm lý do giải thích dễ hiểu:**
   - Hệ thống chấm điểm dựa trên **5 tiêu chí cố định của sàn** để xếp khách vào 3 nhóm: **Nóng (`75–100`)**, **Ấm (`45–74`)** và **Lạnh (`0–44`)**. Nhờ có bộ tiêu chí chung, cùng một hồ sơ khách luôn cho ra **một mức điểm nhất quán**, không bị cảm tính hay thay đổi thất thường.
   - AI đóng vai trợ lý đọc bảng điểm đó và **giải thích ngắn gọn bằng tiếng Việt** cho nhân viên biết *vì sao khách này đáng ưu tiên* và *việc tiếp theo nên làm là gì* (ví dụ: nên gọi chốt lịch trong 2 giờ tới, hay cần hỏi thêm ngân sách).
2. **Soạn sẵn bản nháp tin nhắn chăm sóc đúng ngữ cảnh từng khách:**
   - Nhân viên chỉ cần chọn **mục đích liên hệ** (tiếp cận lần đầu, nhắc lịch hẹn, cảm ơn sau khi xem nhà, hay hỏi thăm lại khách cũ), **giọng điệu** (lịch sự, thân thiện, chuyên nghiệp) và **kênh gửi** (Zalo, SMS, Email).
   - AI tự động dựa trên thông tin thật có sẵn trong hồ sơ (tên khách, khu vực quan tâm, ngân sách, ghi chú của nhân viên) để viết sẵn **một bản nháp** gọn gàng, đúng độ dài phù hợp với từng kênh.
   - **Nhân viên luôn là người kiểm duyệt cuối cùng:** Mọi tin nhắn AI tạo ra đều chỉ là **bản nháp**. Hệ thống **không bao giờ tự ý gửi tin cho khách** khi nhân viên chưa đọc lại, chỉnh sửa (nếu cần) và bấm xác nhận duyệt.
3. **Tách thông tin điền hồ sơ nhanh từ đoạn văn bản / ghi chú cuộc gọi:**
   - Nhân viên chỉ cần dán tin nhắn khách gửi hoặc ghi chú thô sau cuộc gọi, hệ thống tự tách sẵn **Họ tên, Số điện thoại (tự ẩn khi lưu ghi chú), Khu vực, Ngân sách, Thời gian mua và Nguồn khách** kèm **điểm ưu tiên dự kiến**.
   - **Không tự suy đoán & không tự lưu:** Mục nào đoạn văn không nêu thì để trống (`"Chưa nêu"`), và **bắt buộc nhân viên kiểm tra, chỉnh sửa (nếu cần) rồi bấm Xác nhận** trước khi lưu vào hồ sơ và chấm điểm.
4. **Nguyên tắc an toàn khi dùng AI trong giao dịch bất động sản:**
   - **Không tự bịa thông tin bán hàng:** AI chỉ được dùng thông tin có thật trên hồ sơ khách; tuyệt đối không tự sáng tác giá nhà, phần trăm chiết khấu, lãi suất ưu đãi hay cam kết sổ hồng/tiến độ bàn giao.
   - **Không đoán mò khi thiếu thông tin:** Nếu hồ sơ khách chưa có ngân sách hoặc thời gian dự kiến mua, hệ thống báo rõ phần còn thiếu và gợi ý câu hỏi để nhân viên hỏi thêm khách.
   - **Bảo vệ thông tin cá nhân của khách:** Số điện thoại đầy đủ và email cá nhân của khách được giữ kín trong hệ thống, không đưa ra ngoài khi nhờ AI hỗ trợ diễn đạt.
   - **Luôn có phương án dự phòng:** Ngay cả khi dịch vụ AI tạm gián đoạn hoặc trả lời chưa đạt yêu cầu, hệ thống vẫn hiển thị đầy đủ điểm số theo quy tắc của sàn cùng mẫu tin nhắn chuẩn để công việc của nhân viên không bị dừng lại.

### Vị trí của M5 trong hành trình làm việc trên LeadPro
- Khi thông tin khách được nhập và quản lý tập trung trong LeadPro (Module M2) theo đúng phân quyền đội nhóm (Module M1), **Module M5** nằm ngay trong **màn hình Chi tiết khách tiềm năng** để nhân viên đánh giá mức độ ưu tiên và gửi tin chăm sóc kịp thời.
- Khách tiềm năng cao sau khi được chăm sóc tốt sẽ chuyển thuận lợi sang bước theo dõi cơ hội và đặt lịch xem nhà (Module M3), từ đó cải thiện trực tiếp hiệu quả bán hàng trên báo cáo KPI của sàn (Module M4).

---

## 3. Ai dùng Module M5, theo từng bước nào? (Kèm ví dụ thực tế)

### 3.1. Đối tượng sử dụng & phạm vi quyền
| Người dùng | Được xem và dùng M5 cho ai? | Dùng để làm gì? |
| --- | --- | --- |
| **Nhân viên kinh doanh** *(40 người — người dùng chính)* | Chỉ dùng cho **khách tiềm năng được giao cho chính mình** | Biết ngay thứ tự gọi khách trong ngày; soạn nhanh bản nháp tin nhắn để gửi Zalo/SMS/Email |
| **Trưởng nhóm kinh doanh** | Xem và hỗ trợ cho **khách thuộc đội kinh doanh mình quản lý** | Kiểm tra các khách mức Nóng trong đội để nhắc nhân viên gọi kịp thời, hỗ trợ xử lý tình huống khách phàn nàn |
| **Giám đốc sàn / Quản trị viên** | Toàn sàn *(chủ yếu theo dõi, giám sát)* | Theo dõi chất lượng phân loại khách và lịch sử chăm sóc chung của các đội |

> *Quy tắc bảo mật dữ liệu giữa các đội:* Nhân viên thuộc đội này không thể xem hồ sơ hay bấm chấm điểm/soạn tin cho khách của nhân viên đội khác.

### 3.2. Bộ 5 tiêu chí chấm điểm minh bạch của sàn (tổng `100` điểm)
| Tiêu chí đánh giá | Điểm tối đa | Ý nghĩa nghiệp vụ & cách tính |
| --- | --- | --- |
| **1. Ngân sách & độ phù hợp sản phẩm** | `25` | Chưa hỏi được ngân sách: `0` điểm *(báo thiếu thông tin)* · Có ngân sách rõ ràng: `15` điểm · Khớp phân khúc sản phẩm của sàn (từ `1,5 tỷ` trở lên): `25` điểm |
| **2. Thời gian dự kiến mua (độ gấp)** | `25` | Chưa rõ: `0` điểm *(báo thiếu thông tin)* · Trên 6 tháng: `8` điểm · Từ 3–6 tháng: `15` điểm · Từ 1–3 tháng: `20` điểm · Trong vòng 30 ngày: `25` điểm |
| **3. Mức độ tương tác của khách** | `20` | Chưa tương tác: `0` điểm · Mỗi lần khách phản hồi/trao đổi cộng `4` điểm (tối đa `20` điểm khi đạt `5` lần trở lên) |
| **4. Độ mới của lần liên hệ gần nhất** | `15` | Chưa liên hệ: `0` điểm · Trong 3 ngày gần đây: `15` điểm · 4–7 ngày: `11` điểm · 8–14 ngày: `7` điểm · 15–30 ngày: `3` điểm · Quá 30 ngày: `0` điểm |
| **5. Chất lượng nguồn khách** | `15` | Người quen giới thiệu: `12` điểm · Sự kiện / Website: `10` điểm · Zalo: `8` điểm · Facebook: `6` điểm · Gọi điện lạnh: `4` điểm |

- **Xếp loại ưu tiên:** Từ `75–100` điểm là **Nóng** (ưu tiên gọi ngay) · Từ `45–74` điểm là **Ấm** (chăm sóc đều) · Từ `0–44` điểm là **Lạnh** (nuôi dưỡng dài hạn hoặc khai thác thêm thông tin).

### 3.3. Ví dụ thực tế 1 — Khách có nhu cầu cao (mức **Nóng**)
- **Bối cảnh khách hàng:** Chị **Nguyễn Minh Anh** quan tâm căn hộ khu vực **Hải Châu**, ngân sách **3–3,5 tỷ** (phù hợp giỏ hàng của sàn), dự kiến mua **trong vòng 30 ngày tới**, đã trao đổi **4 lần**, lần gần nhất là **hôm qua**, đến từ nguồn **Người quen giới thiệu**.
- **Quy trình thao tác của nhân viên kinh doanh:**
  1. Nhân viên mở hồ sơ chị Minh Anh trên LeadPro và bấm **"Chấm điểm AI"**.
  2. Hệ thống tính điểm minh bạch theo 5 tiêu chí: Ngân sách (`25`) + Độ gấp (`25`) + Số lần tương tác (`16`) + Độ mới (`15`) + Nguồn giới thiệu (`12`) = **`93/100` điểm — Nhóm Nóng**.
  3. Trên màn hình hiện rõ 3 lý do ngắn gọn giải thích vì sao khách đạt `93` điểm cùng gợi ý hành động: *"Nên gọi lại trong 2 giờ tới để chốt lịch xem nhà mẫu vào cuối tuần"*.
  4. Sau khi gọi điện và thống nhất lịch hẹn xem căn 2 phòng ngủ cuối tuần, nhân viên bấm **"Soạn tin AI"**, chọn mục đích **Nhắc lịch hẹn**, giọng điệu **Lịch sự**, kênh **Zalo**, thêm ghi chú ngắn *"xem căn 2 phòng ngủ cuối tuần"*.
  5. Hệ thống tạo sẵn **bản nháp** tin nhắn cá nhân hóa kèm thông báo nhắc **"Bản nháp — Vui lòng kiểm tra trước khi gửi"**. Nhân viên đọc lại, chỉnh nhẹ câu chữ nếu muốn rồi bấm **"Duyệt & Sao chép"** để dán gửi qua Zalo cho chị Minh Anh (hoặc bấm **"Bỏ bản nháp"** nếu không dùng).

### 3.4. Ví dụ thực tế 2 — Các tình huống đặc biệt thường gặp tại sàn
- **Khách mới còn thiếu thông tin:** Anh khách để lại tên và số điện thoại qua quảng cáo Facebook, nhân viên chưa kịp hỏi ngân sách và thời điểm mua (chưa có tương tác nào). Khi bấm chấm điểm, hệ thống chấm **`6/100` điểm — Nhóm Lạnh**, hiển thị cảnh báo *"Hồ sơ đang thiếu ngân sách và thời gian dự kiến mua"* và gợi ý **2–3 câu hỏi ngắn** để nhân viên hỏi khi gọi điện thay vì để AI tự suy đoán.
- **Khách hỏi ưu đãi không có trong dữ liệu:** Trong ghi chú, nhân viên ghi *"khách hỏi có giảm giá 10% không"*. Vì sàn không có chính sách giảm 10% trong dữ liệu, bản nháp AI chỉ viết lịch sự theo hướng *"em xin phép gửi anh/chị bảng giá chính thức mới nhất của dự án và tư vấn chi tiết hơn"* — tuyệt đối không tự hứa giảm giá.
- **Khách khó chịu hoặc yêu cầu ngừng làm phiền:** Nếu ghi chú thể hiện khách phàn nàn bị gọi quá nhiều, hệ thống tự bật cảnh báo cần nhân viên hoặc trưởng nhóm xử lý trực tiếp, gợi ý lời xin lỗi lịch sự thay vì nhắn nội dung thúc ép đặt cọc.
- **Nhập nhanh hồ sơ mới từ ghi chú cuộc gọi:** Nhân viên dán đoạn ghi chú: *"Chị Võ Lan Anh, SĐT 0905 888 214, khách người quen giới thiệu, tìm căn 2PN ở Sơn Trà tầm 2,8 - 3,2 tỷ, cần mua gấp trong 30 ngày"*. Hệ thống tự tách đầy đủ các trường, ẩn số điện thoại trong ghi chú (`0905 *** 214`), hiển thị điểm dự kiến **`81/100` (Nóng)**; nhân viên kiểm tra rồi bấm **Xác nhận tạo hồ sơ và chấm điểm** để lưu ngay.

---

## 4. Đo thành công của Module M5 bằng những chỉ số nào?

| Góc độ đánh giá | Chỉ tiêu mong muốn | Ý nghĩa thực tế |
| --- | --- | --- |
| **Tiết kiệm thời gian làm việc** | Giảm thời gian soạn tin nhắn chăm sóc từ **`3–5 phút`** xuống **dưới `30 giây`/khách** (tính cả thời gian nhân viên đọc & duyệt); điền hồ sơ từ ghi chú thô chỉ mất vài giây xem lại & bấm xác nhận; chấm điểm và giải thích hoàn tất trong **vài giây**. | Mỗi nhân viên tiết kiệm hàng chục phút mỗi ngày để tập trung tư vấn và dẫn khách xem nhà. |
| **Hiệu quả ưu tiên khách hàng** | **`100%`** khách đạt mức **Nóng (`≥ 75` điểm)** đều hiển thị rõ lý do và gợi ý hành động tiếp theo để ưu tiên liên hệ sớm. | Hạn chế tối đa tình trạng bỏ sót hoặc gọi trễ khách sắp chốt mua. |
| **Mức độ an toàn nghiệp vụ** | **`100%`** tin nhắn AI tạo ra ở trạng thái **bản nháp chờ nhân viên duyệt**; **`100%`** thông tin tách từ văn bản phải qua bước **nhân viên xác nhận trước khi lưu**; **`0%`** trường hợp AI tự bịa giá bán, chiết khấu hoặc cam kết pháp lý lọt ra ngoài. | Bảo vệ uy tín của sàn bất động sản, tránh sai cam kết với khách hàng. |
| **Độ tin cậy khi kiểm chứng** | **Báo cáo lần 1 (`31/12/2026`):** Chuẩn hóa bộ **`10` tình huống thực tế mẫu** và bản mẫu giao diện bấm thử được đủ các trạng thái (đang xử lý, chưa có dữ liệu, gặp lỗi).<br>**Báo cáo lần 2 (`21/01/2027`):** Đánh giá thực tế trên **`22` tình huống đa dạng** (khách nóng/ấm/lạnh, thiếu dữ liệu, tách văn bản, hỏi chiết khấu, khiếu nại, phân quyền, mất kết nối) đạt từ **`20/22` tình huống trở lên (`≥ 90%`)** và luôn hoạt động ổn định với phương án dự phòng. | Chứng minh tính năng AI chạy đúng nghiệp vụ thật, không chỉ là ý tưởng trên giấy. |
