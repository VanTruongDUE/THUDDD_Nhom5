# Hiểu bài toán — Hồ Văn Trường (VT6 – AI Engineer · M5)

- **Dự án:** **LeadPro – CRM bất động sản** (Nhóm 5)
- **MSSV:** `241121521250` · **Lớp:** `50K21.2`
- **Module phụ trách:** **M5 – AI chấm điểm khách tiềm năng (có giải thích); soạn tin nhắn chăm sóc**

## 1. Doanh nghiệp đang đau ở đâu, mất gì?
Tại sàn bất động sản **40 nhân viên kinh doanh**, khách tiềm năng (lead) đang ghi trong Excel cá nhân. Có **2 điểm đau trực tiếp** mà tính năng AI giải quyết:
1. **Không biết khách nào đáng gọi trước (lãng phí thời gian & rớt khách nóng):** Mỗi ngày 1 nhân viên nhận nhiều lead từ Facebook/Zalo/Web nhưng chỉ đọc lướt bằng mắt. Khách sắp mua trong 30 ngày bị gọi trễ, còn khách chưa có ngân sách lại tốn công gọi nhiều lần.
2. **Soạn tin nhắn chăm sóc chậm và thiếu nhất quán:** Gõ tay từng tin nhắn Zalo/SMS theo cảm hứng tốn nhiều thời gian, dễ quên tên/nhu cầu khách hoặc vô tình ghi sai thông tin giá/ưu đãi chưa được duyệt.

## 2. Module M5 (AI) giải quyết điều đó ra sao?
1. **AI Chấm điểm khách tiềm năng (`0–100`, có giải thích):** Kết hợp **công thức server cố định** (đảm bảo minh bạch, nhất quán) với **LLM diễn đạt lý do & hành động gợi ý** giúp NVKD thấy ngay khách `NONG (75–100)`, `AM (45–74)` hay `LANH (0–44)` và *vì sao*.
2. **AI Soạn tin nhắn chăm sóc cá nhân hóa:** Dựa trên đúng ngữ cảnh khách (tên, dự án/khu vực, ngân sách, mục tiêu liên hệ) để tạo bản nháp trong vài giây; **luôn gắn cờ `NHAP` / `canDuyetTruocGui = true`** để nhân viên kiểm tra trước khi gửi.
3. **An toàn khi AI sai hoặc thiếu dữ liệu:** Không bịa giá/chiết khấu BĐS ngoài dữ liệu; khi API lỗi/timeout `15s` vẫn fallback về chế độ `QUY_TAC` hoạt động bình thường.

## 3. Ai dùng module, theo bước nào (có ví dụ số liệu cụ thể)?
- **Người dùng chính:** `NV_KINH_DOANH` (40 người) và `TRUONG_NHOM`.
- **Ví dụ thực tế:** Khách *Nguyễn Minh Anh* (`ngân sách 3–3,5 tỷ`, `mua trong 30 ngày`, `đã tương tác 4 lần`, `gần nhất hôm qua`, `nguồn Giới thiệu`).
  1. NV mở hồ sơ khách trên LeadPro → bấm **"Chấm điểm AI"**.
  2. Server tính điểm minh bạch: Ngân sách `25` + Mức độ gấp `25` + Tương tác `16` + Độ mới `15` + Nguồn `12` = **`93/100` (`NONG`)**.
  3. LLM diễn đạt 3 lý do ngắn gọn + hành động gợi ý (*"Gọi lại trong 2 giờ tới để chốt lịch xem nhà mẫu cuối tuần"*).
  4. NV bấm **"Soạn tin AI"**, chọn mục tiêu `SAU_XEM_NHA` + giọng điệu `LICH_SU` → nhận bản nháp cá nhân hóa → chỉnh sửa nếu cần → bấm **"Duyệt & Sao chép"**.

## 4. Đo thành công bằng gì?
- Chấm điểm & giải thích `< 5s/lead` (fallback `< 1s`), soạn nháp tin `< 30 giây` kể cả thời gian NV duyệt.
- Bộ đánh giá cố định **20 tình huống (`ai-eval-set.json`)**: đạt **≥ 18/20** ở chế độ LLM thật và **20/20** ở chế độ fallback `QUY_TAC`.
- **`0%`** ca tự bịa giá/chiết khấu BĐS lọt qua guardrail; **`100%`** tin nhắn tạo ra ở trạng thái `NHAP` chờ người duyệt.
