# Day 17 Submission — Phiên bản A (End-of-session Draft)

**Student:** Trần Tiến Long
**Date:** 06/05/2026 — 12:50 (cuối buổi sáng, nộp LMS trước 13:00)
**Product idea:** FitForm AI — app dùng AI camera điện thoại để giúp người tập gym Việt Nam tự tập đúng tư thế.

> *Phiên bản A là snapshot tư duy cuối buổi sáng — chưa qua AI Stress-Test. Bản B sẽ cải thiện sau khi nhận critique.*

---

## 1. MVP Boundary Sheet

**Riskiest Assumption:**
> Người tập gym sẽ chịu mở camera điện thoại và tập trước máy.

**In-Scope** (đang có 5 — biết là hơi nhiều):
- [ ] Pose detection cho 5 bài compound (squat, deadlift, bench press, OHP, row)
- [ ] Voice coaching tiếng Việt
- [ ] Form score 1–100 sau mỗi rep
- [ ] Lưu lịch sử buổi tập
- [ ] Workout templates có sẵn (push/pull/leg)

**Out-of-Scope:**
- Personalized AI workout programs — để v2 sau khi có data
- Social feed / community — không phải core
- Nutrition tracking — sản phẩm khác

**Non-Goals:**
- Không làm chẩn đoán y tế
- Không thay thế PT

---

## 2. PRD Skeleton

### Problem Statement
> Người tập gym ở Việt Nam thường không biết tư thế đúng, dễ bị chấn thương và bỏ tập sớm.

### Target User
> Người tập gym ở Hà Nội và TP.HCM, độ tuổi 20–35, đã tập một thời gian.

### User Stories

**Story 1:**
> As a user, I want to use AI to check my form, so that I can lift safely.

**Story 2:**
> As a gym member, I want to see my workout history, so that I can track progress.

### AI-Specific

**Model Selection:**
- Model: MediaPipe Pose
- Lý do chọn: Free và chạy on-device, accuracy cao
- Trade-offs chấp nhận: latency có thể không đủ thấp
- Trade-offs không chấp nhận: cloud API quá đắt

**Data Requirements:**
- Nguồn: Camera điện thoại + thư viện form chuẩn của team
- Owner: Team FitForm
- Update frequency: Khi cần

**Fallback UX:**
- Chiến lược: Human-in-the-loop
- Trigger: Khi AI không tự tin
- Hành động: Hiện thông báo lỗi cho user
- User options: User có thể bỏ qua hoặc thử lại

### Success Metrics
- Primary metric: DAU (Daily Active Users)
- Ngưỡng thành công: 1,000 DAU trong 3 tháng
- Timeframe đo lường: 12 tuần sau launch

### Dependencies & Constraints
- Cần iPhone 12+ hoặc Android flagship để chạy MediaPipe mượt
- Budget: 1 tỷ VND seed
- Timeline: launch MVP trong 4 tháng

---

## 3. Hypothesis Table

### Hypothesis 1 (cho In-Scope #1 — Pose detection)
> "Chúng tôi tin rằng pose detection AI sẽ giúp người tập gym tập đúng hơn. Sẽ biết đúng khi user thấy app hữu ích và quay lại dùng."

Riskiest assumption: User chịu dùng app khi tập.
Cách test cheapest: Build app rồi launch xem có ai dùng không.

### Hypothesis 2 (cho In-Scope #2 — Voice coaching)
> "Voice coaching tiếng Việt sẽ tốt hơn coaching tiếng Anh."

---

## 4. PMF Scorecard

**Aha Moment:**
> User cảm thấy app giúp họ tập tốt hơn.

**Actionable Metric:**
> DAU và số lần dùng app/tuần.

**PMF Method:**
> Sean Ellis Test
> Ngưỡng thành công: >40% trả lời "Very disappointed"

**Vanity Metrics tôi sẽ không dùng:**
- Số follower trên social media

---

## 5. AI Critique Log

*(Phiên bản A nộp trước khi chạy AI Stress-Test — sẽ làm trong buổi chiều cho Phiên bản B.)*

---

## 6. Self-assessment

Mắt xích nào trong [MVP Boundary → PRD → Hypothesis → PMF] bạn đang yếu nhất?
> Có lẽ là Hypothesis — viết hơi chung chung, chưa có ngưỡng đo cụ thể.

Open questions bạn muốn giải đáp tiếp:
1. Có nên cắt số lượng bài tập trong MVP xuống không?
2. Cách viết User Story cho đúng format hành vi?
3. Fallback UX nên cụ thể đến mức nào?
