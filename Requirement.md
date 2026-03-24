# Pomodoro Intelligence

## Problem Statement

Người dùng khó tối ưu năng suất vì thiếu insight về chính mình: không biết giờ nào làm việc tốt nhất, task nào phù hợp energy hiện tại, khi nào nên dừng. Các tool hiện tại chỉ đếm giờ, không học từ behavior.

## Core Questions (cần trả lời được)

- Giờ nào tốt nhất cho loại task X?
- Khi nào dễ fail / bỏ dở task X?
- Nguyên nhân chính làm giảm hiệu suất?
- Loại task nào phù hợp khi energy thấp?
- Task nào dễ bị trì hoãn? Dễ gây mệt mỏi? Dễ bỏ dở giữa chừng?
- Task nào nên làm trước? Tạo ra nhiều giá trị nhất? Nên làm khi ít thời gian?
- Khi nào nên dừng để tránh lãng phí? Khi nào nên giảm độ khó?
- Task nào cần external help?
- Bạn nên tiếp tục hay dừng?

## Features

### 1. Pomodoro Timer
1 poro = 1 task trong TODO list. Basic UI/UX, tập trung vào flow.

### 2. Post-Poro Feedback (Feedback Loop)
Sau mỗi poro, user fill một report ngắn. Report này là nguồn data chính.

Constraints:
- Tổng thời gian fill < X giây (cần define)
- User vừa xong poro nên khá mệt → form phải cực minimal, ưu tiên quick-select thay vì text input
- Không hỏi user nhớ lại sau nhiều poro → hỏi ngay lúc done

Data dimensions cần define rõ (energy level, task type, outcome, blockers...).

### 3. AI Background Thread
Rule: collect data → build prompt → call LLM → save to user memory

Chạy hoàn toàn ở background, user không cần biết. Mục tiêu là build user profile theo thời gian.

Auto-prediction: nếu poro gần giống các poro đã có trong history và confidence > threshold → tự điền sẵn kết quả vào form report, user chỉ cần confirm.

### 4. Recommendation System
Trigger: khi user tạo poro mới hoặc bắt đầu task.

Behavior:
- Không để user tự đặt câu hỏi từ đầu → gợi ý sẵn từ hot questions list
- Nếu user muốn hỏi thêm → AI reply dựa trên data của họ
- Agent có thể tự tạo / sort poro thay user
- Mọi interaction đều hướng đến tiết kiệm thời gian nhập liệu

### 5. Dashboard
- Admin view: xem AI output + raw user data
- User view: optional, không push. User chỉ cần thấy recommended actions ngay lúc tạo poro, không cần vào dashboard.

---

## Continue (cần define trước khi dev)

### Data & Form
- [ ] Data dimensions của post-poro form là gì? (energy level, task type, outcome, blockers, v.v.)
- [ ] Tổng thời gian fill form tối đa là bao nhiêu giây?
- [ ] Confidence threshold cho auto-prediction là bao nhiêu?

### AI & Memory
- [ ] "User memory" lưu ở đâu và dưới dạng gì? (vector DB, structured DB, prompt context?)
- [ ] Hot questions list là static hay dynamic theo từng user?
- [ ] Agent create/sort poro hoạt động như thế nào? Trigger khi nào, output là gì?

### Product Scope
- [ ] Platform: web hay mobile?
- [ ] Auth: có account không hay anonymous?
- [ ] MVP scope là gì? (feature nào làm trước, feature nào để sau)

### Technical
- [ ] Tech stack?
- [ ] AI latency có acceptable không khi user đang chờ recommendation?
- [ ] Offline support không?

### Dashboard
- [ ] Admin dashboard cần hiển thị những gì cụ thể?
- [ ] User flow / user journey từ đầu đến cuối trông như thế nào?


---

## Recommend (gợi ý từ AI, để tham khảo)

### Data & Form
- Data dimensions gợi ý: energy level (1-5), task type (deep work / shallow / meeting / admin), outcome (done / partial / failed), blocker (distraction / unclear / tired / external), mood (optional). Tổng 4-5 fields, mỗi field là quick-select.
- Thời gian fill form: target < 15 giây. 4 fields × 3 giây mỗi field là đủ.
- Confidence threshold: bắt đầu với 85%, không nên đặt 98% vì data ban đầu ít, model sẽ không bao giờ đạt. Tăng dần khi có đủ data.

### AI & Memory
- User memory: dùng structured DB (Postgres/Supabase) cho raw data, sau đó summarize thành user profile dạng JSON lưu kèm. Không cần vector DB ở MVP, chỉ cần khi scale lên semantic search.
- Hot questions: static list trước, sau khi có đủ data thì dynamic theo user behavior. MVP dùng static là đủ.
- Agent create/sort poro: trigger khi user mở app buổi sáng hoặc sau khi done poro. Output là danh sách poro được sort theo priority + energy fit. Giai đoạn đầu chỉ cần sort, create tự động để sau.

### Product Scope
- Platform: web trước (Next.js), mobile sau nếu cần. Web đủ cho MVP và dev nhanh hơn.
- Auth: có account (email hoặc Google OAuth). Data cần gắn với user để build profile, anonymous không dùng được.
- MVP scope: Timer + TODO + Post-poro form + Basic recommendation khi tạo poro. Dashboard và auto-prediction để phase 2.

### Technical
- Tech stack gợi ý: Next.js + Supabase (auth, DB, edge functions) + OpenAI API. Supabase Edge Functions xử lý AI background thread.
- AI latency: recommendation khi tạo poro có thể pre-fetch khi user mở app, không cần realtime. Acceptable < 2 giây.
- Offline support: không cần ở MVP. Timer có thể offline nhưng sync data cần online.

### Dashboard
- Admin dashboard: list users, poro history, AI-generated insights per user, raw form data export.
- User journey cơ bản: Mở app → thấy TODO list + recommended poro order → chọn task → start poro → done → fill form (< 15s) → thấy next recommendation → lặp lại.


---

## Dev Warning

### Phase 1 - Core Timer + TODO
- Design DB schema cho `poro` record cẩn thận ngay từ đầu. AI sau này cần query theo nhiều dimension, schema lỏng lẻo sẽ phải refactor rất đau.
- Mỗi poro record cần lưu đủ: timestamp bắt đầu/kết thúc, task info, user id, toàn bộ form data.

### Phase 1 - Post-Poro Form
- Form phải render ngay lập tức sau khi timer done, không delay. User chờ load là đóng app luôn.
- Pre-load form component trước khi timer kết thúc.

### Phase 2 - AI Background Thread
- Không call LLM synchronously trong request cycle. Dùng queue hoặc background job.
- Nếu LLM chậm hoặc lỗi thì không được ảnh hưởng đến UX chính.
- Cần có retry logic và error handling rõ ràng. LLM API fail là chuyện bình thường.

### Phase 2 - User Memory / Profile
- Cần versioning cho user profile. Khi AI update profile, không overwrite thẳng mà append/version để có thể rollback hoặc debug tại sao AI recommend sai.

### Phase 3 - Recommendation
- Recommendation phải có fallback. Nếu user mới, chưa đủ data thì hiện static hot questions, không để màn hình trống hoặc spinner.
- Track xem user có follow recommendation không để đánh giá chất lượng model sau này.

### Xuyên suốt
- Rate limiting cho LLM calls. Chi phí API tăng nhanh nếu không kiểm soát, cân nhắc batch thay vì 1 poro = 1 LLM call.
- Logging từ đầu. Khi AI recommend sai, cần trace lại được data nào đã dùng để build prompt đó.

---

## Recommend - Dev Warning (gợi ý từ AI)

- DB schema: tạo bảng `poros` với các cột cố định cho form dimensions thay vì lưu JSON blob. Query và index sẽ dễ hơn nhiều về sau.
- Pre-load form: dùng timer event ở T-5 giây để mount form component ẩn, khi timer done thì show ngay.
- Background job: Supabase Edge Functions + pg_cron là đủ cho MVP. Không cần setup queue phức tạp như Redis/BullMQ ở giai đoạn đầu.
- Versioning profile: lưu dạng append-only table `user_profile_snapshots` với timestamp, query snapshot mới nhất khi cần. Đơn giản và dễ debug.
- Fallback recommendation: chuẩn bị sẵn một JSON file static với hot questions + default suggestions, load ngay khi chưa có đủ data (< 5 poros).
- Tracking follow-through: thêm field `recommendation_id` vào poro record, sau poro done so sánh actual vs recommended để tính accuracy score.
- LLM batching: trigger AI processing sau mỗi 3 poros hoặc cuối ngày thay vì sau mỗi poro. Giảm cost đáng kể mà không ảnh hưởng nhiều đến chất lượng.
- Logging: mỗi AI call lưu lại prompt + response + poro_ids liên quan vào bảng `ai_logs`. Không log thì debug rất mù.
