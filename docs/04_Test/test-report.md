# Test Report — LeadPro (CRM bất động sản · Nhóm 5)

- **Người viết:** Bùi Lê Lan Thảo (VT5 – QA + Tester)
- **Đợt kiểm thử cuối:** `[DD/MM/2027]` trên URL deploy Vercel `[Xem demo-URL.md]`
- **Bằng chứng đính kèm:** [`bang-chung/`](bang-chung/)

## 1. Tổng hợp theo Module (`M1–M6`)
| Module | Phụ trách | Tổng TC (≥ 8) | Đạt | Lỗi | Ghi chú |
| --- | --- | --- | --- | --- | --- |
| M1 Người dùng, phân quyền, đội KD | Trà Mi | `[0]` | `[0]` | `[0]` | |
| M2 Khách tiềm năng & nguồn | Diệu Minh | `[0]` | `[0]` | `[0]` | |
| M3 Cơ hội & lịch hẹn | Yến Nhi | `[0]` | `[0]` | `[0]` | |
| M4 Báo cáo KPI nhân viên | Huỳnh Như | `[0]` | `[0]` | `[0]` | |
| M5 AI chấm điểm & soạn tin | Văn Trường | `[12]` | `[0]` | `[0]` | `+ 20 tình huống AI eval` |
| M6 Module bổ sung | Lan Thảo | `[0]` | `[0]` | `[0]` | |

## 2. Lỗi & Đánh giá AI
- Lỗi (`bug-list.md`): phát hiện `[0]`, đã sửa `[0]`, còn tồn (`KI-xx`): `[0]`.
- AI Eval (`ai-eval-result.md`): `QUY_TAC` `[__/20]`, `LLM` (`gemini-4-hydrogen`) `[__/20]`.

## 3. Lệnh chạy lại kiểm thử
```bash
npm run lint
npm test
# npm run ai:eval
# npm run test:api
```
