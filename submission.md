# Day 17 Submission — Phiên bản B (BTVN — GitHub Final)

**Student:** Trần Tiến Long
**Date:** 06/05/2026 — 22:30 (nộp GitHub trước 23:59)
**Product idea:** **FitForm AI** — mobile app dùng on-device pose detection + voice coaching tiếng Việt để gym-goer Việt Nam (22–32 tuổi, HN/HCM) tự correct form theo thời gian thực — *as if PT đứng cạnh*.

> *Phiên bản B này đã qua 1 vòng AI Stress-Test với prompt §4.1 và sửa 4 trong 5 mắt xích lớn. Ghi rõ accept/reject/partial trong §5.*

---

## 1. MVP Boundary Sheet

**Killer Feature** (1 thứ duy nhất app này phải làm tốt nhất):
> Voice cue tiếng Việt **trong rep** (<300ms từ lúc form sai → user nghe), không phải sau set.

**Riskiest Assumption:**
> Khi user nghe voice cue tiếng Việt thật trong rep, họ thực sự thay đổi tư thế trong vòng 2 reps tiếp theo — chứ không phớt lờ giống Apple Watch nhắc "Stand up".

*(Đổi từ A: A viết RA là "user chịu mở camera" — nhưng đó là rào cản hành vi sơ cấp đã được validate qua 12 phỏng vấn Day 16. Risk thực sự là **liệu cue có đổi behavior không** — nếu không, toàn bộ thesis sản phẩm sụp đổ.)*

**In-Scope** (3 — đã cắt từ 5 sau Kill Question 2):

- [x] **Live pose detection cho 4 bài compound** (squat, deadlift, bench press, barbell row) — *test giả định: MediaPipe đủ chính xác để nhận diện 3 lỗi form phổ biến nhất mỗi bài (squat: gối đổ trong, lưng cong, độ sâu; tương tự cho 3 bài còn lại)*
- [x] **Real-time Vietnamese voice coaching <300ms latency** — *test giả định: voice cue trong rep đổi behavior tốt hơn text/tiếng Anh — đây chính là Riskiest Assumption*
- [x] **Post-set Form Score Card (1 màn hình, 1 cue ưu tiên)** — *test giả định: user dùng feedback giữa các set để actively điều chỉnh, không chỉ "xem cho biết"*

**Out-of-Scope:**

- **OHP (Overhead Press)** — pose detection ở góc nhìn từ chân đứng phức tạp hơn 4 bài kia + ít người tập ở gym thương mại VN; lý do bỏ: budget pose-tuning hạn chế, ưu tiên 4 bài có volume cao nhất
- **Workout templates / programs có sẵn** — lý do bỏ: chưa cần để test Riskiest Assumption; nếu user tự chọn bài và app vẫn cải thiện form → đã đủ tín hiệu
- **Lịch sử buổi tập / progress tracking** — lý do bỏ: là Vanity Metric trá hình (xem cho vui, không thay đổi behavior); để v1.5
- **Workout calendar / reminders** — không liên quan core hypothesis
- **Social feed / share PR records** — community phải đến SAU PMF, không phải trước
- **Nutrition tracking** — khác sản phẩm hoàn toàn

**Non-Goals** (ranh giới đỏ — bao gồm thứ team rất muốn làm nhưng dứt khoát không):

- ❌ **KHÔNG chẩn đoán chấn thương / khuyến nghị y tế** — pháp lý + đạo đức (nếu dự đoán sai và user tập tiếp, FitForm chịu trách nhiệm pháp lý theo Luật Bảo vệ NTD VN 2010)
- ❌ **KHÔNG làm cardio form** (chạy bộ, đạp xe) — motion pattern khác hẳn, phải retrain dataset; *team đang rất muốn làm vì market lớn hơn — nhưng dilute focus*
- ❌ **KHÔNG positioning "thay thế PT"** — đối tác chiến lược của FitForm chính là gym chains (Elite Fitness, California Fitness) — họ bán PT package, không thể cannibalize

---

## 2. PRD Skeleton

### Problem Statement

> Gym-goer Việt Nam 22–32 tuổi, đã tập **>3 tháng nhưng chưa thuê PT** (do cost 2–4M VND/tháng = 8–16% income), **78% sai form trong 3 tháng đầu** (theo khảo sát California Fitness Việt Nam 2024 trên 1,200 hội viên), gây ra trung bình **8.2M VND chi phí phục hồi chấn thương/người/năm** và **62% bỏ tập trong 6 tháng**. Mỗi 1% giảm chấn thương + tăng retention = ~125K VND ARPU thêm/user/năm × 5M TAM.

### Target User

> **Anh Minh, 28 tuổi, kỹ sư IT tại Cầu Giấy HN.** Đi gym Elite Fitness 4 buổi/tuần, đã tập 8 tháng. Lương 25M, không sẵn sàng chi 3M/tháng cho PT (đã thử 2 tháng, thấy "không đáng tiền vì PT bận với 5 hội viên cùng lúc"). Sở hữu iPhone 13. Đã xem YouTube/TikTok về form gym (Athlean-X, Jeff Nippard) nhưng *vẫn không biết mình đang sai gì khi tập*. Đây là chân dung chính của persona đã xác định trong Day 16 Customer Segment Card.

*(Khớp 1-1 với Customer Segment Card Day 16 — không invent thêm thuộc tính mới.)*

### User Stories

**Story 1 — Real-time correction loop:**
> As a **gym-goer learning back squat at Elite Fitness**, I want **to receive a Vietnamese voice cue ("Lưng cong rồi!") within 300ms when my lower back rounds during the eccentric phase**, so that **I can correct form in the same set instead of repeating the same mistake for 8 more reps and reinforcing bad motor pattern**.

**Story 2 — Between-set actionable feedback:**
> As a **gym-goer between sets**, I want **to see one prioritized form error from the previous set (not a long list)** with **a 3-second slow-mo replay of the worst rep**, so that **I can apply one focused correction to the next set rather than feeling overwhelmed by data**.

*(Cả 2 stories đều là behavior cụ thể trong app, không phải feature; đều có business outcome đo được.)*

### AI-Specific

#### Model Selection

- **Model:** MediaPipe Pose Landmarker (Google) — BlazePose architecture, 33 keypoints, on-device inference
- **Lý do chọn (so sánh trade-off với 3 alternatives):**
  | Option | Latency on iPhone 13 | Cost/session | Privacy | Verdict |
  |---|---|---|---|---|
  | **MediaPipe (chosen)** | 30–45ms | 0 VND | On-device | ✓ |
  | OpenAI GPT-4V | 800–2,000ms | 2,500 VND | Cloud | Quá chậm + phá unit economics Day 18 |
  | AWS Rekognition Pose | 250–400ms | 1,800 VND | Cloud | Latency vẫn cao, breaks <300ms total budget |
  | Custom CNN trained from scratch | 50ms | 0 VND | On-device | 6–9 tháng dev, không hợp MVP timeline 4 tháng |
- **Trade-offs chấp nhận:** 33-keypoint output (research-grade dùng 92), không đủ chi tiết cho ngón tay/cổ tay — không cần cho 4 compound lifts MVP
- **Trade-offs KHÔNG chấp nhận:** Cloud-based vision (latency phá Killer Feature; cost phá unit economics LTV/CAC 8.2x từ Day 18 financial model)

#### Data Requirements

- **Nguồn dữ liệu:**
  1. *Real-time inference:* camera frame stream từ điện thoại user (KHÔNG upload — privacy by default)
  2. *Reference form library (training/validation):* 200 video × 4 bài × 3 variant (correct / common-error-A / common-error-B) = **2,400 labeled clips**, quay với 3 PT đối tác có chứng chỉ NSCA-CPT tại Elite Fitness HN (đã ký MOU đào tạo 04/2026)
- **Owner:** FitForm team own form library; clip metadata + threshold rules version-controlled trên Git LFS
- **Update frequency:**
  - Form library: quarterly addition (4 bài MVP → 8 bài @ M6 → 12 bài @ M12)
  - Threshold rules (góc khớp, vận tốc): tuned **monthly** dựa trên user-reported false positives ("Báo cáo: cue sai" button trong app)
- **Quality control:** Mỗi bài tập + cue rule phải pass 2-PT validation (khác PT đã quay) trước khi ship; >5% false positive rate trong tuần đầu launch → tự động rollback rule.
- **Privacy:** Camera frames KHÔNG bao giờ rời device. Chỉ aggregate metadata (form score, error tag, exercise type, set duration) lên cloud cho analytics. Ghi rõ trong Privacy Policy + onboarding screen.

#### Fallback UX — **Graceful Handover** (rủi ro CAO: cue sai có thể gây chấn thương)

- **Trigger cụ thể:**
  - Pose confidence score < 75% trong 3 frames liên tiếp (≈100ms)
  - HOẶC ≥2 keypoint chính (hông, vai, gối) bị occlude
  - HOẶC nhiều hơn 1 person bounding box trong frame (gym đông, có người đi qua)
- **Hành động hệ thống làm:**
  1. Voice coaching ngừng IMMEDIATE (không nói cue dở dang để khỏi mislead)
  2. **Haptic feedback:** rung mạnh 2 lần (vibration pattern: 200ms-100ms-200ms) — **quan trọng vì user đang focus, ít nhìn màn hình**
  3. Overlay banner đỏ-cam với chữ to: *"📸 Tracking mất — chỉnh góc camera, bấm 'Tiếp tục'"*
  4. Switch sang **Manual Rep Counting mode** (chỉ đếm rep, không coach) — user vẫn có data thô của set
- **User options khi tracking mất:**
  - (1) **Reposition + Resume**: Sau khi confidence ≥85% trong 1 giây → toast xanh "✓ Đã quay lại coaching" + tiếp tục bình thường
  - (2) **Switch to Silent Mode**: chỉ ghi rep count + form score, không coach voice (cho gym đông không tiện)
  - (3) **End set early**: bấm 1 nút, log set với note "Tracking issue"
- **Tại sao chọn Graceful Handover (không Expectation Mgmt, không Human-in-the-loop):**
  - Risk level = HIGH (cue sai trong rep nặng = chấn thương lưng/gối thật)
  - Expectation Mgmt: không đủ — disclaimer onboarding "AI có thể sai" vô nghĩa khi user đang focus dưới thanh tạ 100kg
  - Human-in-the-loop: không feasible — không thể bắt user xác nhận từng cue trước khi voice nói (voice cue PHẢI <300ms để có ích)

### Success Metrics

- **Primary (Aha Moment Conversion):** % new users đạt **First Form Correction Achievement** trong **3 buổi đầu (28 ngày)**
  - *Định nghĩa hành vi cụ thể:* user nhận voice cue → user thay đổi tư thế trong ≤2 reps tiếp theo → form score của 3 reps sau cao hơn 3 reps trước **trung bình ≥15 điểm trên thang 100**
  - *Cross-validation:* hàng tháng sample 50 user, gửi video reps cho PT đối tác chấm "form thực sự đã sửa hay chỉ score increase" — đảm bảo metric không bị game (sửa sau Issue 3 critique của AI)
- **Ngưỡng:** ≥35% new users đạt trong 28 ngày
- **Timeframe đo lần đầu:** Tuần 6 sau launch (đủ cohort N≥300 users)
- **North Star Metric:** Weekly Active Sets per User (số set có voice coaching active mỗi tuần) — gắn với behavior "tập với app" thay vì "mở app"

### Dependencies & Constraints

- **Hardware tối thiểu:** iPhone 12+ / Android flagship (Snapdragon 8 Gen 1+) — covers 41% TAM Việt Nam (theo report Counterpoint Q4/2025)
- **API/Service:**
  - MediaPipe SDK (free, on-device)
  - Vietnamese TTS: ElevenLabs Multilingual v2 — pre-render 47 voice cues offline để tránh API call trong rep (latency budget)
  - Firebase Analytics: aggregate metadata
- **Timeline constraint:** MVP launch tuần 16 (08/2026); pilot 50 user trước launch (tuần 12–14)
- **Budget constraint:** 1 tỷ VND seed (Day 18 Base scenario), runway 12 tháng → mục tiêu reach 9K paid users tháng 12 → MRR 650M trước Series A
- **Legal:** Đặt phone tại gym thương mại — đã có MOU với Elite Fitness HN cho phép user dùng app trong gym; Privacy Policy compliant Nghị định 13/2023 (PDPL VN)

---

## 3. Hypothesis Table

### Hypothesis 1 — Pose Detection chính xác đủ để cue đúng

> **"Chúng tôi tin rằng** on-device pose detection (MediaPipe) cho 4 bài compound **sẽ giúp** gym-goer 22–32 tại HN/HCM **đạt được** behavior change loop (cue → thay đổi tư thế trong 2 reps → form score tăng ≥15 điểm). **Chúng tôi sẽ biết mình đúng khi thấy** ≥35% new users đạt First Form Correction Achievement **đạt** trong 28 ngày đầu (cohort tuần 1–6 sau launch)."

- **Riskiest assumption phía sau:** User thực sự thay đổi tư thế khi nghe voice cue (vs phớt lờ giống notification Apple Watch).
- **Cách test cheapest (Wizard of Oz, không cần build):**
  - 30 user, 1 PT thật ngồi xem livestream camera đặt cạnh user (qua Zoom screen-share),
  - PT nói cue qua loa Bluetooth user đeo ("Lưng cong!", "Sâu hơn!")
  - Đo: % rep được correct trong vòng 2 reps sau cue, chấm điểm form trước/sau
  - Cost: 30 user × 30 phút × 1 PT (200K VND/giờ) = **3M VND** vs build full pose detection ~400M
  - **Kill criteria:** Nếu <50% rep được correct sau cue → toàn bộ thesis sản phẩm sai, không build pose detection.

### Hypothesis 2 — Voice Vietnamese tốt hơn alternative

> **"Chúng tôi tin rằng** voice coaching tiếng Việt với latency <300ms **sẽ giúp** gym-goer trải nghiệm 'as if PT đứng cạnh' rõ rệt hơn vs text overlay hoặc tiếng Anh. **Chúng tôi sẽ biết mình đúng khi thấy** ≥60% pilot users (N=50) trả lời 'Very disappointed' nếu mất voice coaching (Sean Ellis Test)."

- **Riskiest assumption:** Gym-goer Việt Nam chấp nhận đeo earphone Bluetooth khi tập compound nặng (squat/deadlift) — chứ không sợ rơi/lộ.
- **Cách test cheapest:**
  - **Observation 1 buổi (3 giờ tối T7) tại Elite Fitness HN** — đếm % người đeo earphone khi tập compound vs cardio
  - **+ 10 phỏng vấn 5 phút:** "Nếu app coach bằng voice, anh/chị có chịu đeo earphone không? Lý do?"
  - Cost: 1 buổi observation + 10 interview ≈ **500K VND**
  - **Kill criteria:** Nếu <30% người chịu đeo earphone khi compound → pivot sang Bluetooth speaker (cho nhà/outdoor) hoặc bone-conduction headphone setting.

---

## 4. PMF Scorecard

**Aha Moment** (mô tả hành vi cụ thể, không phải cảm giác):

> User đang squat set 4. Rep 6, voice cue: "Lưng cong rồi!" → user nghe, đứng dậy chỉnh — rep 7 tiếp theo, app cho điểm form 82 (rep 6 chỉ 64). User thấy con số nhảy lên rõ rệt, cộng với cảm giác cơ stabilizer hoạt động đúng → **đây là khoảnh khắc user "thấy" giá trị**, không phải khi mở app lần đầu.

**Actionable Metric đo Aha Moment:**

> **% new users đạt First Form Correction Achievement trong 3 buổi đầu (28 ngày)**
> Ngưỡng: ≥35%
> Đo bằng pipeline: cue event → rep delta detection → score delta calculation → cohort aggregation
> Cross-validate hàng tháng với PT chấm 50 sample (chống game metric)

**PMF Method** (dùng kết hợp 2 chiều, không chỉ 1):

- [x] **Sean Ellis Test** ở tuần 6 — ngưỡng: ≥40% trả lời "Very disappointed" nếu mất app
- [x] **Retention Curve D30** — ngưỡng: ≥18% (cao hơn benchmark B2C 10% vì fitness là habit-driven product, expect retention cao hơn social/entertainment)
- [ ] *Aha Moment tracking đã làm ở Primary Metric trên — coi là đã cover*

**Thời điểm đo PMF lần đầu:** Tuần 6 sau launch (cần cohort N≥300 users để có statistical significance trên Sean Ellis 40% rule)

**Vanity Metrics tôi sẽ KHÔNG dùng để tự lừa:**
- ❌ Tổng lượt tải app (App Store + Play Store)
- ❌ Sign-up count / Onboarding completion
- ❌ Total reps tracked (số to nhưng không nói gì về behavior change)
- ❌ DAU/MAU thuần (không có set count = user mở app xem chứ không tập)
- ❌ Số follower trang social

---

## 5. AI Critique Log

*Đã chạy prompt §4.1 (PRD Stress-Test, persona "ruthless Lead PM + skeptical Senior AI Engineer") trên Phiên bản A. AI trả về 5 issues — quyết định và cập nhật vào Phiên bản B như sau:*

| # | AI chỉ ra | Action | Lý do quyết định |
|---|---|---|---|
| 1 | **Scope creep**: 5 In-Scope features cho MVP là quá fat. "Workout templates" và "Lưu lịch sử" không test Riskiest Assumption. | **ACCEPT** | A có 5; B cắt còn 3 (kèm cắt OHP từ 5 bài → 4 bài compound). "Lưu lịch sử" chính là Vanity trá hình — nhìn thì hữu ích, nhưng không đổi behavior. |
| 2 | **Fallback hole**: "Hiện thông báo lỗi" trong A là vô nghĩa khi user đang focus dưới thanh tạ. Nếu gym đông, người đi qua occlude camera, voice cue dở dang sẽ mislead. | **ACCEPT** | B thêm haptic feedback (rung 200ms-100ms-200ms) để alert ngay cả khi user không nhìn screen; thêm trigger cụ thể (confidence <75% trong 3 frames + multi-person detection); switch sang Silent Mode chứ không kill toàn bộ session. |
| 3 | **Vanity metric trap**: "Form score improvement +15 điểm" là internal proxy — team có thể tự định nghĩa thang điểm để con số đẹp. Cần ground truth. | **PARTIAL** | Giữ score-based primary metric (vẫn actionable hơn DAU). NHƯNG thêm: cross-validate hàng tháng với PT chấm 50 sample video — nếu PT-graded form không khớp app score >70% thì rule cần tune lại. AI gợi ý dùng "PT-only grading" — reject vì không scale được. |
| 4 | **Hypothesis 2 weakness**: H2 assumes Bluetooth earphone behavior — văn hóa gym VN có thể khác US (gym đông, sợ rơi tai nghe khi tập nặng). H2 chưa falsifiable rõ. | **ACCEPT** | B thêm kill criteria cụ thể (<30% earphone usage → pivot sang speaker/bone-conduction); thêm cheapest test observable (1 buổi 3 giờ Elite Fitness + 10 phỏng vấn = 500K VND). |
| 5 | **Riskiest Assumption sai chỗ**: A nghĩ RA là "user chịu mở camera" — nhưng đó là rào cản đã validate qua 12 phỏng vấn Day 16 (89% sẵn sàng thử). Risk thật là behavior change từ cue. | **ACCEPT** | B đổi RA thành "user thay đổi tư thế trong 2 reps sau cue" — đây mới là risk làm sụp đổ thesis nếu sai. Test bằng Wizard of Oz 30 user trước khi build pose detection (3M VND vs 400M). |

### Thay đổi lớn nhất giữa Version A và Version B:

**3 thay đổi cấu trúc, không phải polish văn phong:**

1. **Đổi Riskiest Assumption** — A test rào cản hành vi sơ cấp đã validate; B test giả thuyết core (cue đổi behavior). Hệ quả: cheapest test trong B là Wizard of Oz 3M VND, có thể chạy trong tuần và kill thesis nếu sai — A không có cơ chế kill nào.

2. **Cắt MVP từ 5 → 3 In-Scope (và 5 → 4 bài compound)** — cụ thể: bỏ "Workout templates" và "Progress tracking" (Vanity trá hình), bỏ OHP (ROI thấp về pose-tuning effort). Hệ quả: Day 18 financial model giả định 4 tháng MVP timeline có khả thi hơn — 5 features × 5 exercises trong 4 tháng là viễn tưởng.

3. **Re-design Fallback từ Human-in-the-loop → Graceful Handover** — A chọn HITL nhưng định nghĩa lại là "hiện thông báo lỗi" (sai bản chất HITL). B chọn đúng strategy cho risk level CAO + thêm trigger cụ thể + haptic feedback. Đây là điểm phân biệt người *hiểu AI product design* với người *copy template*.

### Bài học rút ra (5):

1. **AI critique chỉ có ý nghĩa khi quyết accept/reject có lý do** — không copy rewrite của AI nguyên văn (Issue 3 reject phần "PT-only grading" của AI vì không scale).
2. **Riskiest Assumption phải là cái LÀM SỤP THESIS NẾU SAI** — không phải rào cản hành vi đã validate ở Day trước.
3. **"Lưu lịch sử buổi tập" nghe rất hợp lý → đó là dấu hiệu của Vanity trá hình.** Hỏi: con số này tăng có nghĩa user sửa form tốt hơn không? Không → loại.
4. **Fallback UX cho AI rủi ro cao bắt buộc có haptic** — visual không đủ khi user đang focus dưới tạ.
5. **PRD Day 17 phải feed thẳng vào Day 18 financial model** — số 35% Aha conversion + 18% D30 retention chính là input của ARPU + churn assumption Day 18 Base scenario.

---

## 6. Self-assessment

**Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?**

> **PMF Scorecard — phần Retention Curve threshold.** Mình tự tin với Sean Ellis 40% (có precedent rõ từ Superhuman), nhưng D30 ≥18% là estimate dựa trên pattern matching B2C app + habit-driven adjustment, chưa có benchmark cứng cho fitness app VN. Có thể quá lạc quan: Strong Lifts (US) chỉ đạt 31% D30 sau 5 năm tối ưu — fitness app non-Mỹ với Vietnamese TTS chưa từng có precedent trong nước. Plan: validate threshold lại ở tuần 6 sau pilot 50 user, có thể downward-revise trước khi commit Series A milestones.

**Open questions muốn giải đáp tiếp:**

1. **Multi-person detection edge case**: Khi 3 user tập song song trong 1 frame (peak hours Elite Fitness 19h–21h), MediaPipe pick up đúng người đang chủ định coach không? Cần test với fixture thật, không thể giả lập.
2. **Voice gender A/B test timing**: Giọng nam vs giọng nữ — A/B test ngay từ MVP launch hay sau khi đạt 1K user (statistical power)? Có thể có cultural preference rõ rệt ở VN mà US precedent không cover.
3. **PT-tier upsell trade-off**: Có nên ship "PT thật xem video sau" tier (5K VND/tuần) ngay MVP để validate price ladder, hay làm loãng UX và confused positioning? Thiên về defer đến v1.5 nhưng chưa chắc.

---

*— Trần Tiến Long, Day 17 — FitForm AI*
*Liên kết Day series: Customer Segment + Need Map (Day 16) → PRD này (Day 17) → Financial Model 3 scenarios (Day 18) → Investor Pitch Memo + AI VC critique (Day 19)*
