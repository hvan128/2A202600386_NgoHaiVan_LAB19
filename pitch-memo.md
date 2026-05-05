# Investor One-Pager — GradeAI (Seed Round)
**Ngô Hải Văn — 2A202600386**
**Audience:** Seed VC / Angel Investor

---

## TLDR

> GradeAI giúp giáo viên Ngữ Văn THPT Việt Nam chấm 60–120 bài tự luận **nhanh 3×** bằng AI gợi ý nhận xét theo rubric tiếng Việt — GV review thay vì viết từ đầu. Pilot 50 GV đạt 80% retention. Gọi **2B VND seed**.

---

## Problem

40,000 giáo viên Ngữ Văn THPT Việt Nam mất **15–30 giờ mỗi đợt kiểm tra** để chấm tay 60–120 bài tự luận. Nhận xét kém dần về cuối tập bài vì kiệt sức — học sinh nhận về "cần cải thiện diễn đạt" mà không biết sửa gì cụ thể.

**Tại sao chưa được giải quyết:**
- Tool nước ngoài không hiểu chữ viết tay tiếng Việt và rubric chấm THPT 2018.
- Không có công cụ nào giữ nguyên quyền quyết định điểm số của giáo viên — điều kiện tiên quyết để GV chịu dùng.

---

## Solution

**4 bước, mỗi bài < 5 phút:**

```
Upload ảnh/PDF bài viết tay
        ↓
OCR tiếng Việt (Google Cloud Vision)
        ↓
AI phân tích theo rubric 3 tiêu chí: Ý chính / Lập luận / Diễn đạt
        ↓
GV review, chỉnh sửa, xác nhận điểm → Export nhận xét
```

**AI hỗ trợ, không thay thế:** GV luôn là người ký quyết định cuối. Khi AI không tự tin (confidence < 70%), cảnh báo màu vàng hiện ra — GV tự điền, không bao giờ ẩn sự không chắc chắn.

---

## Market

| Layer | Ước tính | Assumptions |
|---|---|---|
| **TAM** | ~8B VND/năm (Base) | 40,000 GV Ngữ Văn THPT × 200K VND/tháng |
| **TAM Optimistic** | ~3,100B VND/năm | 1.3M giáo viên toàn VN (K12 + ĐH) khi mở rộng sang môn tự luận khác |
| **SOM (M24)** | ~573M VND/năm | 2,393 GV active × 200K VND/tháng × 12 |

**Why now:** Chương trình GDPT 2018 tăng tỉ trọng bài viết sáng tạo; áp lực đổi mới đánh giá nhưng biên chế không tăng → cơn đau ngày càng lớn hơn.

---

## Traction

| Signal | Số liệu |
|---|---|
| GV pilot | 50 giáo viên (3 trường THPT tư thục) |
| Thời gian tiết kiệm | Trung bình 12 giờ/đợt kiểm tra |
| Retention đợt tiếp theo | **80%** (Lab 17 PMF target: ≥ 40%) |
| Sean Ellis proxy | **>40%** trả lời "rất thất vọng" nếu GradeAI biến mất |
| Chỉnh sửa nhận xét AI | Trung bình GV chỉ chỉnh < 25% nội dung gợi ý |

---

## Business Model

**B2C SaaS — Personal Pay**
- ARPU: **200,000 VND/tháng** (~$8 USD) — ngưỡng mass-market, thấp hơn Notion AI (250K) và Canva Pro (320K)
- Billing: hàng tháng, cancel anytime

**B2B Upside (từ M18)**
- Trường tư thục: 500K–1M VND/tháng cho cả tổ bộ môn
- Kích hoạt khi đạt 500+ GV active để có proof B2C trước

**Moat — Domain-Data Flywheel:**
Mỗi đợt chấm → thêm cặp (bài làm thực, điểm GV xác nhận) → model hiểu rubric VN tốt hơn → nhận xét chính xác hơn → GV ít phải chỉnh sửa hơn → retention tăng → thêm dữ liệu. Đối thủ nước ngoài không có nguồn dữ liệu này; đối thủ nội địa cần nhiều năm để tích lũy.

---

## Unit Economics (Base Scenario — Lab 18)

| Metric | Giá trị | Benchmark |
|---|---|---|
| **Gross Margin** | 62.5% | AI SaaS: 40–60% ✅ |
| **LTV** | 1,250,000 VND | — |
| **CAC** | 300,000 VND | — |
| **LTV / CAC** | **4.17** | VC gold standard > 3 ✅ |
| **CAC Payback** | **2.4 tháng** | Target < 12 tháng ✅ |
| **IRR (24 tháng)** | **48%** | WACC 20% ✅ |
| **NPV (M24)** | +246M VND | > 0 ✅ |
| **Break-even** | Tháng 9 | — |

---

## Financials Snapshot

| | Optimistic | **Base** | Pessimistic |
|---|---:|---:|---:|
| GV active @ M24 | 3,682 | **2,393** | 176 |
| Revenue @ M24 | 1,104M VND | **478M VND** | 21M VND |
| Runway | ≥ 24 tháng | **≥ 24 tháng** | 16 tháng |
| Cum Cash @ M24 | +11,970M | **+2,536M** | -783M |

Pessimistic runway 16 tháng đủ để raise seed round tiếp theo nếu cần (VN AI startup target $200K–500K seed).

---

## Team

| Vai trò | Background |
|---|---|
| **Founder / CPO** | Domain expertise: hiểu sâu quy trình chấm bài GV THPT VN; access vào hội nhóm GV Văn (40K+ thành viên); product design |
| **Co-founder / CTO** | AI/ML: Claude API, OCR pipeline, prompt engineering cho bài văn tiếng Việt; full-stack |

**Founder-market fit:** Không phải "AI founder thấy EdTech thú vị." Đây là người hiểu cụ thể đêm trước hạn trả bài của GV Văn trông như thế nào — và build đúng cho pain đó.

---

## The Ask

**2,000,000,000 VND (~$80,000 USD) Seed**

| Mục đích | Timeline |
|---|---|
| Team: 2 dev + 1 CS (lương 3 tháng đầu) | M1–M3 |
| Mở rộng từ 50 → 500 GV active | M6 |
| Đạt 2,393 GV active | M24 |
| Launch B2B tier trường tư thục | M18 |
| Raise Series A khi MRR tăng trưởng ổn định | M20+ |

**Next milestone (12 tháng):** 500 GV active paying, MoM churn < 8%, B2B pilot tại 3 trường tư thục.

---

## Vision Path

```
MVP (hiện tại):     GV Ngữ Văn THPT — kiểm tra thường xuyên
        ↓  (M18, khi accuracy kiểm chứng)
Expand:             Thi học kỳ chính thức; môn tự luận khác (Sử, Địa, GDCD)
        ↓  (khi vượt ngưỡng nhất quán của người chấm)
Long-term:          THPTQG — AI chấm song song, loại bỏ cảm tính
                    + Đại học (chấm tiểu luận) + THCS
```

> Đây không phải EdTech thông thường. Đây là lớp hạ tầng đánh giá giáo dục tiếng Việt — bắt đầu từ điểm đau nhỏ nhất để xây moat dữ liệu không ai copy được.
