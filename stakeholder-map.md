# Stakeholder Map — Mendelow's Matrix
**Ngô Hải Văn — 2A202600386**
**Sản phẩm:** GradeAI — AI Agent chấm bài tự luận Ngữ Văn THPT

---

## Mendelow's Matrix

```
                    INTEREST
                Low                High
           ┌──────────────────┬──────────────────┐
      High │  KEEP SATISFIED  │  MANAGE CLOSELY  │
           │  (Quả mìn nổ    │  (Trùm cuối)     │
  POWER    │   chậm)          │                  │
           ├──────────────────┼──────────────────┤
      Low  │ MINIMAL EFFORT   │  KEEP INFORMED   │
           │                  │  (Lực lượng      │
           │                  │   khởi nghĩa)    │
           └──────────────────┴──────────────────┘
```

---

## MANAGE CLOSELY — Trùm cuối
*(High Power + High Interest)*

| Stakeholder | Họ quan tâm gì? | Họ có thể giết bạn bằng... | Cách quản lý |
|---|---|---|---|
| **Lead Angel / Seed VC** | ROI, milestone, portfolio fit | Không follow-on khi cần bridge | Weekly update email; dashboard traction; báo bad news trước khi họ hỏi |
| **Tech Co-founder** | Equity, technical vision, workload | Bỏ đi giữa chừng hoặc giữ IP | 1-on-1 hàng tuần; split equity rõ ràng ngay từ đầu; co-own codebase |
| **GV Văn Champion (Power User)** | Sản phẩm giải đúng pain; được credit | Đăng review xấu trong hội nhóm FB/Zalo 10K+ member | Direct line với founder; dùng miễn phí lifetime; tên trong Press kit |

**Rule:** No surprises. Báo bad news (chậm milestone, lỗi model) trước khi họ tự phát hiện.

---

## KEEP SATISFIED — Quả mìn nổ chậm
*(High Power + Low Interest)*

| Stakeholder | Họ có thể làm gì? | Nguy cơ thực tế | Cách giữ "yên ổn" |
|---|---|---|---|
| **Bộ GD&ĐT** | Ra quy định cấm AI trong chấm bài chính thức; yêu cầu kiểm định | Privacy học sinh, tính pháp lý của điểm số AI | Định vị là "công cụ hỗ trợ" (GV vẫn ký tên); comply quy định bảo vệ dữ liệu; không dùng từ "AI tự chấm" |
| **Anthropic / Claude API** | Đổi pricing đột ngột; deprecate model; khóa account vì ToS | COGS tăng 2-3× nếu pricing đổi; mất service nếu bị ban | Tuân thủ ToS (không dùng output để train model khác); chuẩn bị fallback sang OpenAI GPT-4o |
| **Google Cloud Vision (OCR)** | Tăng giá OCR; giảm support tiếng Việt | COGS tăng ảnh hưởng gross margin 62.5% | Monitor usage cost hàng tháng; test Tesseract VN như backup |
| **Hiệu trưởng / BGH trường** | Block adoption tại trường; yêu cầu kiểm định trước khi GV dùng | Mất cả cluster GV nếu 1 trường phản đối | Pilot letter chính thức; cam kết không lưu data bài HS; opt-in từ BGH |

---

## KEEP INFORMED — Lực lượng khởi nghĩa
*(Low Power cá nhân + High Interest)*

| Stakeholder | Họ care vì | Rủi ro tập thể | Cách build community |
|---|---|---|---|
| **GV Ngữ Văn THPT (early adopters)** | Tiết kiệm 12h/đợt kiểm tra | 1 GV review xấu trong hội 10K người = PR crisis | Discord/Zalo riêng cho beta user; weekly product update; feedback form sau mỗi đợt chấm |
| **Hội nhóm GV Văn Facebook** (thuvientailieu, GV Văn VN) | Xu hướng EdTech, tool hữu ích | Nếu bị đánh giá là "không tôn trọng nghề giáo" → viral backlash | Build-in-public minh bạch: đăng case study thật (GV thật, số thật); không spam |
| **Báo / Media giáo dục** (Giáo Dục VN, Dân Trí, VnExpress Education) | Story về AI trong giáo dục | Đưa tin "AI thay thế GV" sai ngữ cảnh | Proactive media brief: định vị "AI hỗ trợ, không thay thế"; sẵn sàng phỏng vấn |
| **GV beta tester** | Được dùng sớm; feedback có trọng lượng | Nếu không được credit, họ chuyển sang đối thủ | Credit trong changelog; invite tham gia roadmap vote |

---

## MINIMAL EFFORT
*(Low Power + Low Interest)*

| Stakeholder | Lý do minimal | Hành động |
|---|---|---|
| **Đối thủ EdTech VN khác** (tập trung STEM, LMS) | Segment khác, không cạnh tranh trực tiếp ở MVP | Subscribe newsletter; monitor nếu pivot về Văn |
| **Phụ huynh học sinh** | Không quyết định tool GV dùng; ít biết về quy trình chấm bài | Đảm bảo privacy policy rõ ràng — tránh leak thành vấn đề |
| **GV môn khác (Toán, Lý, Hóa)** | Ngoài In-Scope của MVP | Keep on radar cho expansion roadmap M18+ |

---

## Phân tích đặc thù GradeAI

**Rủi ro cao nhất:** Bộ GD&ĐT (High Power + Low Interest) và Anthropic API (High Power + Low Interest).
- Một thông tư về AI trong chấm thi có thể đóng cửa sản phẩm trong 1 tuần.
- Anthropic tăng pricing 2× = COGS tăng từ 75K lên ~120K VND/GV/tháng → gross margin từ 62.5% xuống ~40% → phải tăng ARPU hoặc cắt opex.

**Cơ hội ẩn:** GV Champion (Manage Closely) + Hội nhóm GV Văn (Keep Informed) là cặp đôi growth engine. 1 GV champion authentic trong hội 10K người = 0 chi phí marketing nhưng đạt reach tốt hơn paid ads.

**Quadrant shift cần theo dõi:** BGH trường (hiện Keep Satisfied) — nếu convert thành B2B, họ chuyển sang Manage Closely vì quyết định ngân sách ~500K-1M VND/tháng/trường.
