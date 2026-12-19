# Project Charter — LeadPro (CRM bất động sản)

- **Người viết:** Nguyễn Thị Trà Mi (VT1 – PM)
- **Phiên bản:** v1.0 (nháp theo đề tài bốc thăm #5) — `19/12/2026`
- **Đề tài:** **LeadPro – CRM bất động sản** (`MIS3032_Nhom05_LeadPro`)

## 1. Vấn đề doanh nghiệp
Sàn bất động sản có **40 nhân viên kinh doanh**, đang ghi nhận khách hàng tiềm năng (lead) rời rạc trong file Excel. Hậu quả:
- Bỏ sót / quên gọi lại khách tiềm năng do không có lịch nhắc và phân loại ưu tiên.
- Trùng khách giữa các nhân viên khi không có cơ sở dữ liệu tập trung.
- Trưởng nhóm / giám đốc không nắm được nguồn khách nào hiệu quả và KPI từng nhân viên theo ngày/tuần.
- *(Số liệu cụ thể về tỉ lệ bỏ sót, thời gian tổng hợp KPI hiện tại: `[CẦN XÁC NHẬN]` từ phỏng vấn/giả định hợp lý của nhóm.)*

## 2. Mục tiêu có số đo
| Mã | Mục tiêu | Hiện tại (AS-IS) | Mục tiêu (TO-BE) | Cách đo |
| --- | --- | --- | --- | --- |
| OBJ-01 | Tập trung hóa dữ liệu khách tiềm năng, giảm trùng lặp | Ghi Excel rời rạc `[CẦN XÁC NHẬN số vụ trùng/tháng]` | `0` bản ghi trùng SĐT khi tạo mới | Kiểm tra ràng buộc `BR-01` & API test |
| OBJ-02 | Rút ngắn thời gian phân loại & ưu tiên khách nóng | Đọc tay từng dòng Excel `[CẦN XÁC NHẬN phút/ngày]` | Chấm điểm & giải thích AI `< 5s/lead` (fallback `< 1s`) | Đo trên bản deploy M5 |
| OBJ-03 | Tự động hóa soạn nháp tin nhắn chăm sóc cá nhân hóa | Tự gõ tay từng tin `[CẦN XÁC NHẬN phút/tin]` | Giảm còn `< 30 giây/tin` (AI soạn, NV duyệt & gửi) | Đo thử nghiệm luồng M5 |
| OBJ-04 | Báo cáo KPI nhân viên & nguồn khách theo thời gian thực | Tổng hợp cuối tháng bằng Excel `[CẦN XÁC NHẬN giờ/tháng]` | Xem ngay theo ngày/tuần/tháng/đội | Demo M4 trên Vercel |

## 3. Phạm vi dự án

| Trong phạm vi (In-scope) | Ngoài phạm vi (Out-of-scope) |
| --- | --- |
| M1: Đăng nhập, phân quyền, quản lý đội kinh doanh | Tích hợp tổng đài VoIP / ghi âm cuộc gọi thật |
| M2: Quản lý khách tiềm năng (lead), nguồn, chống trùng SĐT | Gửi SMS/Zalo OA tự động thật (chỉ soạn nháp, NV duyệt & sao chép/giả lập gửi) |
| M3: Cơ hội bán hàng theo pipeline và lịch hẹn xem nhà | Ký hợp đồng mua bán BĐS điện tử & công chứng |
| M4: Báo cáo KPI nhân viên, tỉ lệ chuyển đổi, hiệu quả nguồn | Tính hoa hồng đa tầng và bảng lương kế toán |
| M5 (AI): Chấm điểm tiềm năng (0–100, có giải thích) & soạn tin nhắn chăm sóc | AI tự động trả lời khách không qua người duyệt |
| M6 (bổ sung): `[CẦN GV DUYỆT trước 26/12/2026]` | |

## 4. Người dùng
| Vai trò | Số lượng dự kiến | Nhu cầu chính |
| --- | --- | --- |
| Giám đốc sàn (`GIAM_DOC`) | 1–2 | Xem KPI toàn sàn, so sánh đội và nguồn khách |
| Trưởng nhóm KD (`TRUONG_NHOM`) | 4–5 | Phân bổ lead, theo dõi cơ hội và KPI đội mình |
| NV Kinh doanh (`NV_KINH_DOANH`) | ~40 | Quản lý lead, lịch hẹn, dùng AI chấm điểm & soạn tin |
| Quản trị (`ADMIN`) | 1 | Quản lý tài khoản, vai trò, đội kinh doanh |

## 5. Mốc thời gian (lịch chính thức Nhóm 5 — phòng `C202`)
| Mốc | Ngày | Sản phẩm đầu ra |
| --- | --- | --- |
| Buổi 1 & Chốt vai trò | `19/12 – 21/12/2026` | Repo, Drive `MIS3032_Nhom05_LeadPro`, bảng việc, chốt vai trò & gửi duyệt M6 |
| Duyệt M6 | Trước `26/12/2026` | GV duyệt phạm vi M6 (VT5 – Lan Thảo) |
| **Hạn nộp BC1** | **`31/12/2026 23:59`** | Tài liệu GĐ1–GĐ3, prototype, Test Plan, AI design (≥ 10 mẫu), 6 Hiểu bài toán, 6 AI Log v1 |
| **Trình bày BC1 (Buổi 3)** | **`02/01/2027` (`14:05–14:40`)** | Bảo vệ cá nhân Điểm 1 (10%) + Điểm 2 (30%) |
| Buổi 4 | `09/01/2027` | **Nghỉ** *(nhóm vẫn có thể tranh thủ code Sprint 1–2 online)* |
| **Hạn nộp BC2** | **`21/01/2027 23:59`** | Bản deploy Vercel, FS M1–M6, ≥ 8 TC/module, AI Eval ≥ 20 tình huống, Release Note, User Guide, 6 AI Log cuối |
| **Trình bày BC2 (Buổi 6)** | **`23/01/2027` (`14:05–14:40`)** | Bảo vệ cá nhân Điểm 3 (60%) |
| Demo Day (Buổi 7) | `30/01/2027` | Demo sản phẩm 10 phút |

## 6. Rủi ro & Cách giảm thiểu
| Mã | Rủi ro | Mức độ | Cách giảm thiểu | Phụ trách |
| --- | --- | --- | --- | --- |
| R-01 | Lộ API key / mật khẩu lên GitHub (`-1` điểm Điểm 3) | Cao | Dùng `.env` gitignored, Vercel env, chạy `git-commit-guard` trước commit | Cả nhóm / VT4 |
| R-02 | AI bịa giá/chính sách BĐS hoặc tự gửi tin sai cho khách | Cao | Guardrail kiểm tra số liệu, chặn gửi tự động (`can_duyet_truoc_gui = true`), dữ liệu giá lấy từ server | VT6 – Văn Trường |
| R-03 | Hết hạn mức API AI khi demo | Trung bình | Có chế độ fallback `QUY_TAC` đảm bảo vẫn chấm điểm/soạn mẫu được khi mất mạng/API | VT6 – Văn Trường |
| R-04 | Phạm vi M6 chưa chốt kịp trước buổi 2 | Trung bình | Gửi đề xuất ngắn gọn cho GV duyệt ngay trước `24/12/2026` | VT1 & VT5 |
| R-05 | Nhóm bị ngắt nhịp do Buổi 4 (`09/01`) nghỉ | Trung bình | Tự tổ chức họp online tối `09/01/2027` kiểm tra tiến độ code M1–M6 | VT1 – Trà Mi |
