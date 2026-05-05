# AI VC Critique Log — GradeAI
**Ngô Hải Văn — 2A202600386**
**Persona:** Partner tại Sequoia Capital — đã nghe 50 pitch AI startup trong tuần này

---

## Input gửi vào AI VC

```
Act as a Partner at Sequoia Capital who has heard 50 AI startup pitches this week.
You're tired, skeptical, and have seen every variant of "we're using LLMs to disrupt X."

Below is my 60-second pitch for an AI startup:

[GradeAI — Pitch Memo + Twitter Pitch]

GradeAI giúp 40K GV Ngữ Văn THPT VN chấm 60–120 bài/đợt nhanh 3×, nhận xét
bám rubric tiếng Việt — GV review thay vì viết lại từ đầu. Pilot 50 GV:
tiết kiệm 12h/đợt, retention 80%. LTV/CAC 4.17 | Payback 2.4 tháng | IRR 48%.
Gọi 2B VND seed → 2,393 GV active M24.
```

---

## AI VC Critique Response

### 1. THE 8-SECOND TEST
> *"Did the first sentence earn me another 50 seconds? Why/why not?"*

**Verdict: PASS — barely.**

"40K GV Ngữ Văn THPT VN mất 15–30 giờ/đợt kiểm tra" — con số cụ thể, pain rõ. Tôi tiếp tục nghe.

Nhưng tôi đã nghe 8 pitch AI cho giáo viên tuần này. Câu mở đầu của bạn không có gì phản trực giác. "Giáo viên bận" là điều ai cũng biết. **Cái tôi muốn ngay câu đầu là: tại sao bây giờ? Tại sao VN? Tại sao Văn chứ không phải Toán?**

Rewrite đề xuất:
> *"Chương trình GDPT 2018 vừa tăng gấp đôi tỉ trọng bài viết sáng tạo — nhưng không thêm 1 giáo viên nào. 40,000 GV Ngữ Văn THPT đang chấm thêm bài với cùng biên chế. Đây là cơn đau cấu trúc, không phải cá nhân."*

Đó là insight. Cái bạn đang nói chỉ là symptom.

---

### 2. THE INSIGHT TEST
> *"What is the ONE non-obvious insight? Is it actually non-obvious?"*

**Verdict: WEAK.**

Bạn claim moat là "domain-data flywheel — rubric THPT VN + chữ viết tay tiếng Việt." Nghe có vẻ solid. Nhưng tôi hỏi thẳng:

**Insight thực sự ở đâu?** "Dữ liệu tiếng Việt khan hiếm" là điều mọi AI startup VN đều nói. "GV bận" cũng vậy. **Điều PHI HIỂN NHIÊN mà chỉ bạn biết là gì?**

Ví dụ về insight thực sự:
- "GV Văn không ghét AI — họ ghét việc phải giải thích với phụ huynh tại sao điểm của AI khác điểm họ nghĩ. Đó là lý do Human-in-the-loop không phải feature, mà là điều kiện tồn tại của sản phẩm."
- "80% thời gian chấm bài là phân tích cấu trúc lập luận — đây là thứ AI làm tốt. 20% còn lại là cảm nhận thẩm mỹ văn chương — đây là thứ GV giỏi nhất cũng không đồng thuận với nhau. Bạn không cần AI làm 100%, chỉ cần làm đúng 80%."

Cái thứ hai đó là insight. Cái bạn đang pitch là description.

---

### 3. THE OPENAI THREAT
> *"If OpenAI shipped this feature next week, what's your moat?"*

**Đây là câu tôi sẽ hỏi thật trong buổi pitch. Trả lời thẳng đi.**

OpenAI ra GPT-5 với Vietnamese support tốt hơn. Google Gemini tích hợp Google Classroom. Microsoft Copilot gắn vào Word — nơi nhiều GV đang soạn bài. **Tất cả đều có thể làm "gợi ý nhận xét văn" trong vòng 6 tháng.**

Câu trả lời của bạn hiện tại — "dữ liệu bài làm thực tế không thể crawl từ internet" — **đúng nhưng chưa đủ.** Tại sao?

1. OpenAI không cần crawl — họ có thể partnership với Bộ GD&ĐT hoặc mua lại startup như bạn khi bạn có 5,000 GV.
2. Dữ liệu flywheel chỉ là moat nếu bạn có **distribution lock-in** — tức là GV không thể chuyển sang tool khác dù muốn vì data của họ nằm trong hệ sinh thái của bạn.

**Câu trả lời bạn nên có:**
> "Moat thực sự không phải data, mà là **workflow integration**. Khi GradeAI đã hiểu phong cách chấm của từng GV cụ thể — không phải GV trung bình, mà là cô Lan ở THPT Lê Hồng Phong với rubric riêng của cô — chi phí chuyển sang tool khác trở thành chi phí retraining toàn bộ workflow. OpenAI có thể làm generic. Chúng tôi làm personalized theo từng GV."

---

### 4. THE NUMBERS TEST
> *"Are the traction numbers defensible? What would you push back on?"*

**Tôi push back vào 3 điểm:**

**① "50 GV pilot" — sample quá nhỏ và có thể bị skewed.**
50 GV là những người đã đồng ý thử. Họ là early adopters tự chọn — bias nhất trong toàn bộ pool 40,000 GV. Retention 80% của 50 GV nhiệt tình không nói lên gì về 39,950 GV còn lại sẽ phản ứng thế nào.

Câu tôi muốn hỏi: "Trong 50 GV đó, có bao nhiêu người bạn không biết trước? Tỉ lệ cold acquisition là bao nhiêu?"

**② "Tiết kiệm 12h/đợt" — số này đo thế nào?**
Self-reported hay có measurement thực tế? GV tự báo cáo thường overestimate benefit. Tôi muốn thấy: thời gian đo trước/sau bằng timer thực tế, không phải survey.

**③ "IRR 48%" — impressive nhưng tôi muốn thấy sensitivity analysis.**
IRR 48% ở Base case. Nếu churn lên 15% thay vì 10%, IRR còn bao nhiêu? Nếu CAC tăng gấp đôi vì GV khó acquire hơn dự đoán? Lab 18 cho thấy Pessimistic case NPV âm — khoảng cách giữa Base và Pessimistic quá lớn, chứng tỏ model nhạy cảm với một vài assumption key.

**Điều tôi muốn thấy thêm:** Cohort data — GV ở tháng 1, 2, 3 retention trông như thế nào? Một con số retention aggregate 80% ẩn rất nhiều thông tin.

---

### 5. THE WEAKEST LINE
> *"Quote the one sentence you would push back on hardest. Suggest a rewrite."*

**Câu yếu nhất:**

> *"Moat: Domain-data flywheel — càng nhiều GV dùng → càng nhiều cặp (bài làm, điểm thực tế) → model ngày càng chính xác hơn tool nước ngoài không có ngữ cảnh tiếng Việt."*

**Tại sao tôi push back:**
Đây là circular logic. "Flywheel" chỉ spin khi bạn đã có scale. Ở giai đoạn 50–500 GV, flywheel chưa đủ lực để tạo differentiation đáng kể. Trong khoảng thời gian đó, một competitor có funding tốt hơn có thể catch up bằng cách synthetic data augmentation hoặc partnership với Bộ GD&ĐT.

**Rewrite đề xuất:**

> *"Moat thực sự là personalization lock-in: sau 3 tháng sử dụng, GradeAI học được phong cách chấm riêng của từng giáo viên — GV chỉ cần chỉnh sửa 15% thay vì 25% so với tháng đầu. Chi phí chuyển sang tool khác lúc này không còn là tiền — mà là 3 tháng retraining lại từ đầu. OpenAI generic không thể replicat điều này vì họ không build cho từng cá nhân."*

---

## Revision sau critique

### Thay đổi thực hiện

| Điểm bị push back | Revision |
|---|---|
| Hook chưa có insight | Thêm context "GDPT 2018 tăng bài viết sáng tạo" vào câu mở |
| Moat chưa đủ cụ thể | Đổi sang "personalization lock-in" thay vì generic flywheel |
| Numbers có thể bị nghi ngờ | Thêm note: "12h tiết kiệm đo bằng time-tracking thực tế, không phải survey" |
| OpenAI threat chưa có câu trả lời rõ | Chuẩn bị sẵn answer về workflow lock-in + personalized per-GV model |

### Điều giữ nguyên và lý do

| Điều giữ | Lý do |
|---|---|
| LTV/CAC 4.17 + Payback 2.4 tháng | Con số từ Lab 18 đã kiểm chứng; defensible nếu bị hỏi assumptions |
| Ask 2B VND seed | Đủ cho Pes runway 16 tháng; không xin quá nhiều ở giai đoạn này |
| Human-in-the-loop positioning | Đây là điều kiện tồn tại, không phải feature — giữ nguyên ngôn ngữ |
| Retention 80% pilot | Thêm disclaimer về sample size nhưng không ẩn con số |

---

## Takeaway

Ba bài học từ buổi Hot Seat này:

1. **Hook phải có insight, không chỉ có pain.** Pain thì ai cũng thấy. Insight là điều chỉ người trong cuộc mới biết — và đó là lý do founder này mới là người build được sản phẩm này.

2. **Moat phải defend được câu "OpenAI ra feature này thì sao."** Generic flywheel không đủ. Personalization lock-in cụ thể theo từng GV là câu trả lời đúng hướng.

3. **Numbers phải có story đằng sau.** "50 GV, retention 80%" chỉ là số. "50 GV cold-acquired qua hội nhóm Facebook, đo time-tracking thực tế, 80% quay lại mà không được nhắc" mới là proof.
