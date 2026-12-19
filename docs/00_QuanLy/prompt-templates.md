# Bộ Prompt Mẫu & Vòng Làm Việc với AI (Mục 9 – MIS3032)

> **Quy tắc:** Luôn thay phần `[...]` và **đính kèm `docs/00_QuanLy/project-context.md`** trước khi gửi cho AI. Sau mỗi lần dùng đáng kể, ghi lại vào `docs/06_AI_Log/AI_Usage_Log_<TenSV>.md`.

## Vòng làm việc 5 bước
`1. Ngữ cảnh` → `2. Giao việc` → `3. Kiểm tra` → `4. Sửa` → `5. Lưu`

## 10 Prompt mẫu theo giai đoạn

| Bước | Ai dùng | Prompt mẫu |
| --- | --- | --- |
| **1. Project Charter** | VT1 | Bạn là Project Manager tại công ty phần mềm. Dựa trên bối cảnh đính kèm, viết Project Charter gồm: vấn đề, 3 mục tiêu có số đo, phạm vi trong/ngoài, người dùng, mốc thời gian 6 tuần từ `[ngày]`, 5 rủi ro và cách giảm. Không bịa số liệu; chỗ thiếu thông tin ghi `"CẦN XÁC NHẬN"`. |
| **2. Phỏng vấn thử** | VT2 | Hãy đóng vai `[vai trò người dùng]` ở doanh nghiệp trong bối cảnh đính kèm. Tôi là BA phỏng vấn bạn về công việc hằng ngày. Trả lời tự nhiên, có khó khăn cụ thể. Sau 8 câu hỏi, tổng hợp 5 điểm đau chính. |
| **3. Requirement + BR** | VT2 | Từ quy trình TO-BE và ghi chép phỏng vấn đính kèm, liệt kê requirement dạng bảng (Mã `REQ-xx`, mô tả 1 câu, ưu tiên, module `M1–M6`) và business rule (Mã `BR-xx`, quy tắc, ví dụ có số). Chỉ ra requirement nào mâu thuẫn hoặc mơ hồ. |
| **4. User Story + AC** | Mọi người | Viết 3 user story cho module `[Mx – tên]` theo mẫu `"Là..., tôi muốn..., để..."`. Mỗi story có 2–3 Acceptance Criteria dạng Given/When/Then, có số liệu cụ thể để test được, dẫn chiếu BR liên quan. |
| **5. Prototype** | VT3 + mọi người | Tạo prototype web tiếng Việt cho màn hình `[tên]` theo các user story đính kèm. Dùng design system: `[màu, font]`. Có trạng thái rỗng, đang tải, lỗi. Bấm được luồng chính. |
| **6. ERD + API** | VT4 | Từ requirement và user story đính kèm, đề xuất ERD (Mermaid `erDiagram`) và danh sách REST API (method, đường dẫn, input, output, mã lỗi). Kiểm tra mỗi user story đều có bảng và API phục vụ. |
| **7. FS** | Mọi người | Viết Functional Specification cho màn hình `[tên]` gồm: người dùng, truy vết `REQ/US`, bảng trường dữ liệu (kiểu, bắt buộc, kiểm tra hợp lệ, thông báo lỗi), các bước xử lý, phân quyền. Đủ chi tiết để lập trình viên khác code được. |
| **8. Code** | Mọi người | Đây là FS và ERD đính kèm, dự án dùng `[Next.js + Prisma/Supabase]`. Viết code cho `[chức năng]`, đúng từng quy tắc trong FS, kèm unit test. Giải thích ngắn từng phần sau khi viết. |
| **9. Test case** | VT5 + mọi người | Từ các AC đính kèm, viết test case dạng bảng (mã, tình huống, tiền điều kiện, bước, dữ liệu, kết quả mong đợi). Mỗi AC ít nhất 1 trường hợp đúng và 1 trường hợp sai; thêm trường hợp biên và sai quyền. |
| **10. Release Note** | VT1 | Từ danh sách commit và bug đính kèm, viết Release Note v1.0 cho khách hàng không chuyên kỹ thuật: tính năng mới, lỗi đã sửa, lỗi còn tồn, link demo. |
