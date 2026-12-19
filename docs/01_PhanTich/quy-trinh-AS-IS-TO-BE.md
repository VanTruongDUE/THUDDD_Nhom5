# Quy trình AS-IS và TO-BE — LeadPro (CRM bất động sản)

- **Người viết:** Nguyễn Diệu Minh (VT2 – BA)

## 1. Quy trình hiện tại (AS-IS)

```mermaid
flowchart LR
  A["Khách để lại thông tin (FB/Zalo/Web)"] --> B["NVKD nhập tay vào file Excel cá nhân (HAY TRÙNG / BỎ SÓT)"]
  B --> C["Tự đọc danh sách chọn người gọi (KHÔNG PHÂN LOẠI NÓNG/LẠNH)"]
  C --> D["Tự gõ tin nhắn chăm sóc từng khách (CHẬM, KHÔNG ĐỒNG NHẤT)"]
  D --> E["Ghi chú rời rạc, quên lịch hẹn xem nhà"]
  E --> F["Cuối tháng gom Excel báo KPI cho Giám đốc (TỐN THỜI GIAN)"]
```

### Điểm đau chính
| Mã | Bước gặp vấn đề | Ai chịu ảnh hưởng | Thiệt hại (thời gian / tiền / sai sót) | Cách giải quyết ở TO-BE |
| --- | --- | --- | --- | --- |
| P-01 | Nhập lead trên Excel cá nhân | 40 NVKD, Trưởng nhóm | Trùng khách, tranh khách giữa nhân viên `[CẦN XÁC NHẬN số vụ/tháng]` | Lưu tập trung CSDL, chặn trùng SĐT (`BR-01`) |
| P-02 | Không phân loại ưu tiên lead | NVKD | Gọi dàn trải, bỏ lỡ khách nóng sẵn sàng mua trong 30 ngày | AI M5 chấm điểm `0–100` (`NONG/AM/LANH`) kèm lý do |
| P-03 | Tự gõ tin nhắn chăm sóc | NVKD | Tốn thời gian soạn tin, dễ nhắn sai chính sách/giá | AI M5 soạn sẵn bản nháp cá nhân hóa, NV duyệt & gửi |
| P-04 | Theo dõi cơ hội/lịch hẹn thủ công | NVKD, Khách hàng | Quên lịch dẫn khách xem nhà, rớt giao dịch | Pipeline cơ hội + quản lý lịch hẹn (M3) |
| P-05 | Tổng hợp KPI cuối tháng bằng tay | Giám đốc, Trưởng nhóm | Mất nhiều giờ tổng hợp, không có số liệu tức thời | Dashboard KPI theo ngày/tuần/đội/nguồn (M4) |

## 2. Quy trình đề xuất (TO-BE)

```mermaid
flowchart LR
  A["Thu thập lead (FB/Zalo/Web/Giới thiệu)"] --> B["Nhập LeadPro tập trung (M2) – tự kiểm tra trùng SĐT"]
  B --> C["AI M5 chấm điểm 0-100 & giải thích ưu tiên"]
  C --> D["AI M5 soạn nháp tin nhắn → NV duyệt & gửi"]
  D --> E["Chuyển Cơ hội & đặt lịch hẹn xem nhà (M3)"]
  E --> F["Dashboard KPI nhân viên & nguồn khách tức thời (M4)"]
```
