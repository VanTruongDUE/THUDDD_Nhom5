# Bảng Truy vết (Traceability Matrix) — LeadPro

- **Người viết:** Nguyễn Thị Trà Mi (VT1 – PM)

| REQ | User Story | Module | Màn hình / API | Business Rule | Test Case | Kết quả |
| --- | --- | --- | --- | --- | --- | --- |
| `REQ-01` | `US-M1-01` | M1 (Trà Mi) | `/dang-nhap`; `POST /api/auth/dang-nhap` | `BR-02` | `TC-M1-01..` | `[Chưa test]` |
| `REQ-02` | `US-M1-02` | M1 (Trà Mi) | `/quan-ly/nguoi-dung`, `/quan-ly/doi`; `/api/nguoi-dung`, `/api/doi` | `BR-02` | `TC-M1-..` | `[Chưa test]` |
| `REQ-03` | `US-M2-01` | M2 (Diệu Minh) | `/quan-ly/lead`; `POST /api/lead` | `BR-01`, `BR-02` | `TC-M2-01..` | `[Chưa test]` |
| `REQ-04` | `US-M2-02` | M2 (Diệu Minh) | `/quan-ly/lead`; `GET /api/lead`, `/api/nguon` | `BR-02`, `BR-03` | `TC-M2-..` | `[Chưa test]` |
| `REQ-05` | `US-M3-01`, `US-M3-02` | M3 (Yến Nhi) | `/quan-ly/co-hoi`; `/api/co-hoi` | `BR-02`, `BR-04` | `TC-M3-01..` | `[Chưa test]` |
| `REQ-06` | `US-M3-03` | M3 (Yến Nhi) | `/quan-ly/lich-hen`; `/api/lich-hen` | `BR-02` | `TC-M3-..` | `[Chưa test]` |
| `REQ-07` | `US-M4-01` | M4 (Huỳnh Như) | `/quan-ly/bao-cao-kpi`; `GET /api/bao-cao/kpi` | `BR-02`, `BR-10` | `TC-M4-01..` | `[Chưa test]` |
| `REQ-08` | `US-M5-01`, `US-M5-02` | M5 (Văn Trường – AI) | Card AI trong `/quan-ly/lead/[id]`; `POST /api/ai/cham-diem-lead` | `BR-05`, `BR-06`, `BR-07` | `TC-M5-01..06`, `AI-01..10` | `[Chưa test]` |
| `REQ-09` | `US-M5-03`, `US-M5-04` | M5 (Văn Trường – AI) | Modal Soạn tin AI; `POST /api/ai/soan-tin-nhan`, `GET /api/ai/lich-su` | `BR-08`, `BR-09`, `BR-02` | `TC-M5-07..12`, `AI-11..20` | `[Chưa test]` |
| `REQ-10` | `US-M6-01` | M6 (Lan Thảo) | `[Chờ GV duyệt M6 trước 26/12]` | `[...]` | `TC-M6-01..` | `[Chưa test]` |
