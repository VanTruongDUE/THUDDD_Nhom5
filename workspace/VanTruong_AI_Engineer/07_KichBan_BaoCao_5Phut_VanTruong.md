# Kịch bản Báo cáo 5 Phút — Hồ Văn Trường (VT6 – AI Engineer · M5)

- **Giờ trình bày:** **`14:30`** (người thứ 6 của Nhóm 5, phòng `C202`)
  - BC1: Buổi 3 — **`02/01/2027`**
  - BC2: Buổi 6 — **`23/01/2027`**
- **Lưu ý:** Hết 5 phút là dừng. **Mở tài liệu/demo thật, không chỉ đọc slide.**

## Kịch bản Báo cáo lần 1 (BC1 — `02/01/2027`)
1. **0:00–0:30 (30s):** *"Em là Hồ Văn Trường, vai trò VT6 – AI Engineer của Nhóm 5 dự án **LeadPro – CRM bất động sản**, phụ trách module **M5: AI chấm điểm khách tiềm năng có giải thích và soạn tin nhắn chăm sóc**."*
2. **0:30–2:00 (90s — mở `ai-eval-design.md` & `03_ThietKe_AI_M5_LeadPro.md`):** Trình bày 2 quyết định kiến trúc quan trọng:
   - Không giao AI tự chấm điểm cảm tính — server tính điểm cố định `0–100` (`BR-05`), AI chỉ giải thích lý do và soạn bản nháp.
   - Chống bịa giá/chính sách BĐS bằng guardrail và luôn bắt buộc nhân viên duyệt trước khi gửi (`BR-08`, `BR-09`), kèm fallback `QUY_TAC` khi lỗi API.
3. **2:00–4:30 (150s — mở Prototype M5 bấm được & `HieuBaiToan_VanTruong.md`):** Demo luồng bấm **"Chấm điểm AI"** (lead `93/100 NONG`), luồng **thiếu dữ liệu** (`thieuDuLieu = true`), luồng **"Soạn tin AI"** và trạng thái lỗi/rỗng; lướt nhanh 10 tình huống mẫu `AI-01..AI-10`.
4. **4:30–5:00 (30s — mở `AI_Usage_Log_VanTruong.md`):** Kể ngắn gọn 1 lần dùng AI đáng nhớ trong giai đoạn thiết kế (AI đề xuất gì sai/thiếu và Trường đã sửa lại thế nào).

## Kịch bản Báo cáo lần 2 (BC2 — `23/01/2027`)
1. **0:00–0:30 (30s):** Giới thiệu nhanh Trường – VT6 – M5 (`LeadPro`).
2. **0:30–2:00 (90s — mở `ai-eval-result.md` & `FS_M5_VanTruong.md`):** Trình bày kết quả chạy thật **20 tình huống** (lần 1 → lần cuối, tỉ lệ đạt và các lỗi guardrail đã bắt được).
3. **2:00–4:30 (150s — mở URL Vercel thật + GitHub commit cá nhân + Test Cases):** Demo live chấm điểm & soạn tin trên CSDL thật, thử 1 ca bị chặn (403 hoặc guardrail chống bịa giá/fallback), mở commit tài khoản `VanTruongDUE` và bảng `TC-M5-01..12`.
4. **4:30–5:00 (30s — mở `AI_Usage_Log_VanTruong.md`):** Chia sẻ 1 lỗi AI nghiêm trọng nhất đã gặp khi code M5 và bài học rút ra.

## 6 Câu hỏi GV hay hỏi AI Engineer (Chuẩn bị sẵn)
1. **Tại sao không để LLM tự chấm điểm luôn cho nhanh?** → *LLM không ổn định (cùng 1 khách có thể lúc cho 70 lúc cho 85), khó kiểm thử và khó giải thích với NVKD. Tách công thức server + LLM diễn đạt giúp kết quả nhất quán 100%, vẫn tận dụng được ngôn ngữ tự nhiên.*
2. **Làm sao đảm bảo AI không bịa giá hoặc chiết khấu BĐS?** → *Chỉ truyền dữ liệu thật từ server; prompt cấm bịa; guardrail hậu kỳ quét số tiền/% lạ không có trong input; lỗi là fallback `QUY_TAC`.*
3. **Nếu hết hạn mức API hoặc mất mạng lúc demo thì sao?** → *Có timeout `15s` và chế độ `QUY_TAC` trả bảng điểm + mẫu giải thích/tin nhắn an toàn, gắn nhãn `cheDo = QUY_TAC` rõ ràng.*
4. **Dữ liệu khách gửi sang Gemini có lộ SĐT/email không?** → *Không. Server chỉ gửi thông tin cần thiết (tên xưng hô, ngân sách, khu vực, ghi chú đã lọc), không gửi SĐT/email đầy đủ.*
5. **Làm sao chứng minh M5 đáng tin?** → *Dùng bộ đánh giá cố định `ai-eval-set.json` 20 tình huống (đúng, biên, thiếu dữ liệu, RBAC, chống bịa, khiếu nại, lỗi API) chạy lại sau mỗi lần sửa prompt/code.*
6. **Bạn kiểm soát thế nào để AI không gửi tin nhắn bậy cho khách?** → *Hệ thống chỉ tạo bản nháp (`NHAP`, `canDuyetTruocGui = true`), bắt buộc nhân viên xem, sửa và bấm duyệt trước khi sao chép/gửi.*
