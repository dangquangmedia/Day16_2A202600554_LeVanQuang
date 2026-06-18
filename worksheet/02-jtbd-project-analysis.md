---
artifact: 02 — JTBD Project Analysis
bai-tap: Lab 2 — Dùng JTBD để soi lại dự án nhóm
format: Theo nhóm dự án → share trong bàn → chốt hypothesis cuối
time: 25 phút trên lớp
nop-cuoi: Có — đây là file nộp cuối của Lab 2
companion-reference: Strategyn_JTBD_Playbook.pdf (giảng viên gửi kèm)
---

# Lab 2 — JTBD Project Analysis / Dùng JTBD để soi lại dự án nhóm

**Tên dự án / sản phẩm:** AI Lecture Summarizer / Smart Lecture Companion  

> Đây là **file duy nhất** của Lab 2.  
> File này đồng thời đóng vai trò:
>
> - guide từng bước,
> - worksheet để điền trực tiếp,
> - và file nộp cuối cho người chấm.

Mục tiêu của bài này không phải brainstorm thêm thật nhiều tính năng AI.
Mục tiêu là:

1. **xác định người dùng thực sự đang cố hoàn thành job gì**
2. **hiểu họ đang dùng giải pháp nào để hoàn thành job đó hôm nay**
3. **chỉ ra AI nên chen vào đúng bước nào trong workflow**
4. **viết ra product hypothesis và assumption còn phải validate**

Quy tắc xuyên suốt: **không rõ job thì đừng bàn feature.**

---

## Căn cứ thật từ project đang làm

Project hiện tại là một ứng dụng hỗ trợ học lại bài giảng từ dữ liệu đầu vào dạng **audio / video / text / transcript**. Workflow đã được nhóm định hình như sau:

- Người dùng đăng nhập, upload file audio/video hoặc paste transcript.
- Backend chạy AI pipeline để xử lý nội dung bài giảng.
- Database lưu `raw transcript`, `cleaned transcript`, notes và quiz.
- Frontend có Result Page, tab Transcript cho phép xem Raw/Cleaned, timestamp, speaker, confidence.
- Output chính gồm Smart Notes, Concept Cards, Practice/Quiz, Flashcards, Study Plan.
- Pipeline có các stage như classification, cost optimization, notes generation và feedback agent.
- Notes generation cần có evidence/timestamps và JSON schema validation để giảm rủi ro hallucination.

Vì vậy, bài này không phân tích chung chung “AI cho giáo dục”, mà khoanh vào một lát cắt cụ thể: **học viên có file bài giảng dài và cần biến nó thành bộ ôn tập đáng tin để làm lab/quiz nhanh hơn**.

---

## Cần mở song song 2 thứ

1. **File này** — để điền trực tiếp
2. **`Strategyn_JTBD_Playbook.pdf`** — giảng viên gửi kèm

### Cách dùng playbook cho đúng

Bạn **không cần đọc hết 48 trang**.  
Trong bài này, playbook chủ yếu dùng để tra 4 thứ:

1. **Cách nhìn thị trường qua JTBD lens**
2. **`Job executor` là ai**
3. **Cách viết `job statement`: `verb + object + contextual clarifier`**
4. **8 bước của `job map`**:
   `define -> locate -> prepare -> confirm -> execute -> monitor -> modify -> conclude`

### 2 chương nên mở nhiều nhất

- **Chapter 2 — Define Your Market**
- **Chapter 3 — Build Your Job Map**

> Dùng playbook để **tra framework và ví dụ**.  
> Dùng file này để **làm bài và chốt output**.

---

## Đầu ra bắt buộc

Người chấm cần thấy đủ 6 phần trong chính file này:

1. **`Project slice` + market context**
2. **`Job executor` + `core JTBD`**
3. **3 `job stories`**
4. **`JTBD lite map` + pain points**
5. **`AI leverage point` + `product hypothesis`**
6. **`Assumptions to validate` + verdict cuối sau thảo luận**

Nếu thiếu một trong sáu phần trên, bài sẽ bị xem là chưa hoàn chỉnh.

---

## Cách làm trong lớp (25 phút)

```text
3'  Chốt 1 lát cắt cụ thể của dự án
7'  Viết market context + job executor + core JTBD
6'  Viết 3 job stories + current alternatives
6'  Điền JTBD lite map + AI leverage point + hypothesis
3'  Share trong bàn và sửa version cuối
```

> Nếu dự án làm theo nhóm, cả nhóm có thể thảo luận chung.  
> Nhưng file này vẫn nên có **version chốt rõ ràng** của người nộp.

---

## Bước 0 — Khoanh đúng 1 lát cắt của dự án

Phần lớn dự án nhóm viết quá rộng ở bước này, rồi sau đó mọi thứ mơ hồ theo.

### Khoanh đúng 1 lát cắt theo 4 điểm

- [x] **1 nhóm người dùng chính**
- [x] **1 hoàn cảnh / tình huống rõ**
- [x] **1 job cốt lõi**
- [x] **1 workflow đủ cụ thể để vẽ ra được**

### Điền nhanh trước khi làm

- **Dự án của nhóm tôi là:** AI Lecture Summarizer / Smart Lecture Companion - ứng dụng biến bài giảng audio/video/text thành transcript, smart notes, concept cards, quiz/flashcards và study plan.
- **Lát cắt tôi chọn để phân tích hôm nay là:** Học viên sau một buổi học dài có file audio/video hoặc transcript, cần nhanh chóng tạo bộ ôn tập đáng tin để làm lab/quiz/thuyết trình.
- **Vì sao tôi chọn lát cắt này:**  
  > Đây là lát cắt sát nhất với workflow thật của project: input audio/video/text -> raw transcript -> cleaned transcript -> notes/concept cards/quiz. Nó cũng là điểm đau rõ nhất trong quá trình học: học viên có rất nhiều nội dung nhưng thiếu thời gian để chuyển thành tài liệu học có cấu trúc.

### Viết quá rộng vs viết sắc hơn

| Viết quá rộng | Viết sắc hơn |
|---|---|
| Giúp SME dùng AI để marketing | Giúp chủ shop online phản hồi câu hỏi trước mua hàng nhanh và nhất quán trong giờ cao điểm |
| Dùng AI để làm slide | Tạo bản nháp deck nội bộ mạch lạc cho buổi họp gấp trong thời gian rất ngắn |
| AI cho tuyển dụng | Giúp recruiter sàng lọc CV đầu vào nhanh hơn trước vòng gọi sơ bộ |

> Nếu bạn không mô tả được **một hoàn cảnh cụ thể**, khả năng cao bạn đang viết quá rộng.

---

## Bước 1 — Viết `Project Snapshot`

### Tóm tắt dự án trong 3 dòng

1. **Nhóm tôi đang nghĩ mình đang giải quyết vấn đề gì?**  
   > Học viên có quá nhiều nội dung bài giảng, slide, video và transcript nhưng không có đủ thời gian để tự lọc ý chính, hệ thống hóa kiến thức và tạo bài luyện tập trước khi làm lab hoặc ôn thi.

2. **Người dùng chính hiện nhóm đang nhắm tới là ai?**  
   > Học viên/sinh viên tham gia các khóa học có nội dung dài, đặc biệt là học viên VinUni AI20k cần học lại bài giảng kỹ thuật, làm lab và ôn quiz sau mỗi buổi.

3. **Hiện tại người dùng đó đang giải quyết vấn đề này bằng cách nào?**  
   > Họ xem lại video, đọc slide PDF, ghi chú tay, copy transcript vào ChatGPT theo từng đoạn, lưu note trong Notion/Google Docs, hoặc hỏi bạn cùng lớp khi không hiểu phần lab.

---

## Bước 2 — Viết `Market Context`

Ở đây chưa cần solution. Chỉ cần bối cảnh thị trường đủ để hiểu:
**ai đang gặp chuyện gì, trong hoàn cảnh nào, và vì sao bây giờ đáng giải.**

### Trả lời 4 câu ngắn

1. **Ai đang gặp vấn đề này?**  
   > Học viên học các khóa kỹ thuật/AI có bài giảng dài, nhiều thuật ngữ, nhiều slide và nhiều yêu cầu lab sau buổi học.

2. **Vấn đề xuất hiện trong hoàn cảnh nào?**  
   > Sau mỗi buổi học hoặc trước deadline lab/quiz, khi học viên cần ôn lại nhanh nhưng nguồn học nằm rải rác ở video, audio, slide, transcript và ghi chú cá nhân.

3. **Hiện tại họ đang dùng giải pháp thay thế nào?**  
   > Video/audio playback, slide PDF, ghi chú thủ công, Google Docs/Notion, ChatGPT/Claude/Gemini nhập thủ công từng phần, hoặc bỏ qua phần không kịp học.

4. **Vì sao đây là thời điểm đáng giải?**  
   > Vì mô hình AI hiện có thể xử lý transcript dài, tóm tắt, phân loại nội dung, tạo câu hỏi luyện tập và sinh output có cấu trúc. Đồng thời, người học đã quen dùng AI để học nhưng workflow hiện tại vẫn rời rạc, thiếu timestamp/source và khó tin cậy nếu chỉ hỏi chatbot chung chung.

### Tóm tắt market context trong 3-4 dòng

> Người học không thiếu nội dung, mà thiếu một cách nhanh và đáng tin để biến nội dung bài giảng dài thành tài liệu học có cấu trúc.  
> Các giải pháp hiện tại hoặc quá thủ công, hoặc mạnh ở hỏi đáp tự do nhưng yếu ở workflow học tập đầy đủ: transcript -> notes -> concept map -> quiz -> study plan.  
> Cơ hội của project nằm ở việc gắn AI vào đúng workflow học lại bài giảng, có bằng chứng/timestamp, thay vì chỉ tạo một chatbot hỏi đáp chung chung.

---

## Bước 3 — Xác định `Job Executor`

`Job executor` là người **trực tiếp dùng một giải pháp để hoàn thành job**.

### Đừng nhầm với:

- người mua tiền nhưng không trực tiếp làm job
- người ảnh hưởng quyết định
- cả một công ty hay một phòng ban quá rộng

### Gợi ý viết cho đúng

- Sai hoặc quá rộng: `SME`, `doanh nghiệp`, `thị trường`
- Tốt hơn: `chủ shop online`, `nhân viên CSKH`, `recruiter`, `sales ops manager`

### Điền

- **Job executor của dự án này là:** Học viên/sinh viên trực tiếp cần học lại một bài giảng dài để làm lab, quiz hoặc chuẩn bị thuyết trình.
- **Vì sao tôi tin đây là người trực tiếp "thuê" giải pháp để làm job:**  
  > Chính học viên là người upload file/paste transcript, xem raw/cleaned transcript, đọc Smart Notes, dùng Concept Cards và làm Practice/Quiz. Giảng viên hoặc nhà trường có thể là người mua/triển khai, nhưng người trực tiếp hoàn thành job học lại bài giảng là học viên.

---

## Bước 4 — Viết `Core JTBD`

`Core JTBD` là công việc cốt lõi người dùng đang cố hoàn thành.

### Công thức gợi ý

```text
[verb] + [object] + [contextual clarifier]
```

### Ví dụ

- Chưa tốt: `trả lời inbox bằng AI`
- Tốt hơn: `giải quyết câu hỏi trước mua hàng nhanh và chính xác trong giờ cao điểm`

- Chưa tốt: `dùng AI để viết nội dung`
- Tốt hơn: `tạo bản nháp nội dung chiến dịch phù hợp với brand trong thời gian rất ngắn`

### 3 tiêu chí tự kiểm

- [x] Nếu bỏ tool hiện tại đi, job này vẫn còn tồn tại
- [x] Trong câu không có tên sản phẩm, AI, chatbot, app, màn hình
- [x] Câu đang mô tả **điều user muốn hoàn thành**, không phải thứ product đang làm

### Bản nháp 1

**Core JTBD bản nháp:**  
> Tạo ghi chú, flashcard và quiz từ bài giảng bằng AI để học nhanh hơn.

### Gạch bỏ từ solution nếu có

- Các từ solution tôi đang lỡ nhét vào câu: `ghi chú`, `flashcard`, `quiz`, `AI`.

### Bản chốt

**Core JTBD cuối cùng:**  
> Hệ thống hóa nội dung bài giảng dài thành một kế hoạch ôn tập đáng tin cậy và dễ hành động trước khi làm lab hoặc kiểm tra.

---

## Bước 5 — Viết 3 `Job Stories`

Nếu `core JTBD` là job ở mức cốt lõi, thì `job story` giúp bạn thấy
**job này xuất hiện trong hoàn cảnh nào**.

### Format

```text
When [trigger], I want to [motivation], so I can [outcome].
```

### Ví dụ

`When inbox đổ dồn vào buổi tối, tôi muốn có câu trả lời nhất quán ngay lập tức, so I can không mất đơn vì phản hồi chậm.`

### Bảng 3 job stories

| # | Trigger / When | Motivation / I want to | Outcome / so I can | Điều story này cho thấy |
|---|---|---|---|---|
| JS1 | Khi vừa học xong một buổi dài và chỉ có video/audio hoặc transcript thô | Tôi muốn nắm nhanh ý chính, thuật ngữ quan trọng và các bước cần học lại | Tôi có thể bắt đầu làm lab đúng thứ tự mà không phải xem lại toàn bộ video | Product đáng xuất hiện ngay sau buổi học, ở bước biến raw input thành learning structure |
| JS2 | Khi chuẩn bị làm lab nhưng slide dài, transcript rối và nhiều phần không biết phần nào quan trọng | Tôi muốn biết phần nào là kiến thức nền, phần nào là thao tác lab, phần nào cần đọc kỹ | Tôi có thể ưu tiên đúng nội dung và giảm thời gian mò lại tài liệu | Pain nằm ở phân loại/prioritize nội dung, không chỉ ở tóm tắt ngắn |
| JS3 | Khi trước quiz/thuyết trình tôi không chắc mình đã hiểu bài hay chỉ đọc lướt | Tôi muốn tự kiểm tra bằng câu hỏi bám nguồn và xem lại đoạn gốc khi sai | Tôi có thể phát hiện lỗ hổng kiến thức và ôn lại đúng chỗ | Output cần có practice + evidence/timestamp, không chỉ note đẹp |

### Tự kiểm nhanh

- [x] Mỗi story là một **tình huống thật**, không phải slogan chung chung
- [x] 3 story không trùng hệt nhau
- [x] Sau khi đọc 3 story, tôi hình dung được lúc nào product của mình đáng xuất hiện

---

## Bước 6 — Liệt kê `Current Alternatives`

Qua JTBD lens, đối thủ không chỉ là app cùng ngành.
Đối thủ là **bất kỳ thứ gì user đang "thuê" để làm job**:

- thao tác tay
- file Excel / Google Sheets
- intern / nhân viên
- agency
- ChatGPT / Claude / Gemini
- công cụ chuyên dụng khác
- hoặc thậm chí là **không làm gì cả**

### Bảng alternatives

| Alternative hiện tại | User đang thuê nó để làm gì? | Nó làm tốt gì? | Nó fail ở đâu? | Switching cost hiện tại cao hay thấp? |
|---|---|---|---|---|
| Xem lại video/audio + ghi chú tay | Nghe lại bài giảng, tự lọc ý chính, tự ghi note | Nguồn gốc đáng tin vì nghe trực tiếp từ giảng viên; phù hợp khi cần xem chi tiết | Rất tốn thời gian, khó tìm lại đúng timestamp, dễ bỏ sót ý quan trọng, không tạo quiz/practice tự động | Thấp về tiền, cao về thời gian |
| Slide PDF + Google Docs/Notion | Lưu kiến thức theo cấu trúc cá nhân | Dễ tổ chức, dễ chỉnh sửa, quen thuộc với học viên | Vẫn phải đọc và viết thủ công; note thường rời rạc với video/transcript; không tự kiểm tra hiểu bài | Trung bình, vì đã là thói quen hiện tại |
| ChatGPT/Claude/Gemini nhập thủ công từng đoạn | Tóm tắt, giải thích thuật ngữ, tạo câu hỏi thử | Linh hoạt, nhanh, có thể hỏi follow-up | Dễ mất context khi nội dung dài, output không ổn định, thiếu timestamp/source, người dùng phải tự copy/chunk transcript | Thấp, vì nhiều người đã dùng |
| Không làm đầy đủ / chỉ học phần gần deadline | Tiết kiệm thời gian trước mắt | Đỡ quá tải khi có nhiều môn/lab cùng lúc | Rủi ro hổng kiến thức, làm lab sai, ôn thi kém, không biết mình chưa hiểu phần nào | Thấp, vì đây là hành vi mặc định khi quá tải |

### Kết luận nhanh

**Nếu project của tôi biến mất hôm nay, user nhiều khả năng sẽ quay về:**  
> ChatGPT/Claude/Gemini nhập thủ công từng đoạn kết hợp với xem lại video và ghi chú bằng Google Docs/Notion. Đây là combo hiện tại đủ linh hoạt nhưng chưa đủ tin cậy và chưa liền mạch cho workflow học lại bài giảng dài.

---

## Bước 7 — Điền `JTBD Lite Map`

Đây là bản rút gọn của `job map` trong playbook.

### Mục tiêu

Không phải để làm consultant workshop hoàn chỉnh.  
Mục tiêu là nhìn ra:

1. workflow hiện tại của user đi qua những bước nào
2. bước nào đang đau nhất
3. AI có nên chen vào đó không

### 8 bước tham chiếu từ playbook

1. `Define`
2. `Locate`
3. `Prepare`
4. `Confirm`
5. `Execute`
6. `Monitor`
7. `Modify`
8. `Conclude`

> Không nhất thiết bước nào cũng quan trọng như nhau trong dự án của bạn.  
> Nếu ít liên quan, ghi `N/A`, đừng để trống.

### Bảng JTBD Lite Map

| Step | Trong workflow này user đang cố làm gì? | Hôm nay họ đang dùng gì? | Friction / pain hiện tại | Mức đau |
|---|---|---|---|---|
| Define | Xác định cần học lại bài nào, mục tiêu là làm lab, ôn quiz hay chuẩn bị thuyết trình | Deadline lab/quiz, slide agenda, ghi chú cá nhân | Mục tiêu học thường mơ hồ: không biết cần nắm khái niệm, quy trình hay code/lab trước | Med |
| Locate | Tìm đúng file video/audio, slide, transcript, đoạn giảng viên giải thích phần quan trọng | Folder lớp, LMS, Zoom/Meet recording, slide PDF, chat nhóm | Nguồn phân tán, khó tìm lại timestamp, file dài khiến user ngại mở lại | High |
| Prepare | Chuyển audio/video/text thành raw transcript rồi cleaned transcript có speaker/timestamp/confidence | Tool transcript rời rạc, copy thủ công, hoặc chưa có transcript | Đây là nút thắt lớn: nếu input chưa thành raw_text sạch thì các bước sau không chạy tốt; dễ lỗi thuật ngữ kỹ thuật | High |
| Confirm | Kiểm tra nội dung đã được nhận diện đúng, thuật ngữ/ký hiệu/code không bị sai | Tự đọc lại transcript hoặc so với slide/video | Người học không đủ thời gian kiểm hết; nếu transcript sai thì notes/quiz sai theo | High |
| Execute | Biến nội dung đã sạch thành smart notes, concept cards, quiz/flashcards, study plan | ChatGPT thủ công, note tay, template Notion | Output thiếu nhất quán, thiếu source, khó bám rubric/lab, phải prompt nhiều lần | High |
| Monitor | Theo dõi phần nào đã hiểu, phần nào còn yếu, phần nào cần ôn lại | Cảm giác cá nhân, checklist tự tạo, kết quả làm quiz rời rạc | Không có learning signal rõ; user dễ tưởng đã hiểu vì đã đọc summary | Med |
| Modify | Sửa note, hỏi lại phần khó, regenerate quiz theo mức độ hoặc theo topic | Chatbot riêng, chỉnh note tay | Khó giữ context giữa transcript, note và quiz; sửa một phần không tự cập nhật phần liên quan | Med |
| Conclude | Lưu lại bộ ôn tập cuối, xuất thành tài liệu học hoặc dùng để làm lab/quiz | Google Docs/Notion/PDF, bookmark link | Output dễ phân tán; không có một learning package hoàn chỉnh gắn với bài giảng gốc | Med |

### Chốt 2 bước đau nhất

**Bước đau nhất #1:** Prepare - chuyển audio/video/text thành raw transcript và cleaned transcript đáng tin.  
**Bước đau nhất #2:** Execute - biến transcript đã sạch thành bộ ôn tập có cấu trúc, có source/evidence và có bài luyện tập.

**Vì sao đây là nơi đáng chú ý nhất:**  
> Prepare là điểm nghẽn đầu vào của toàn bộ project: nếu chưa có raw_text/cleaned transcript tốt thì Smart Notes, Concept Cards và Practice đều dễ sai.  
> Execute là nơi tạo giá trị rõ nhất với học viên: thay vì chỉ có transcript dài, user nhận được learning package có thể dùng ngay để làm lab/quiz.

---

## Bước 8 — Chỉ ra `AI Leverage Point`

Sau khi map workflow, mới hỏi:
**AI nên vào đâu, với vai trò gì, và vì sao là ở đó?**

### Nhắc nhanh

- Đừng nhét AI vào chỉ vì "có AI thì nghe hay"
- Nếu pain lớn nhất không nằm ở chỗ AI giải tốt, hãy thành thật ghi ra
- Nếu current alternative đã đủ tốt, project cần xem lại

### Bảng leverage point

| Step | AI nên giúp bằng cách nào? | Vì sao AI hợp ở đây? | Rủi ro chính nếu dùng AI |
|---|---|---|---|
| Prepare | Tự động nhận input audio/video/text, tạo raw transcript, cleaned transcript, speaker/timestamp/confidence; phát hiện đoạn mơ hồ cần user kiểm lại | AI/ASR phù hợp với tác vụ chuyển đổi và làm sạch nội dung dài; có thể giảm rất nhiều thao tác copy/chunk thủ công | Sai transcript, sai thuật ngữ kỹ thuật, mất timestamp, chi phí xử lý file dài cao |
| Execute + Confirm | Sinh Smart Notes, TL;DR, sections, Priority Learning Map, Concept Cards, Quiz/Flashcards và Study Plan; mỗi output gắn evidence/timestamp và schema rõ ràng | LLM mạnh ở tóm tắt, phân loại, tạo cấu trúc học tập và sinh câu hỏi. Evidence/timestamp giúp tăng trust thay vì chỉ đưa summary chung chung | Hallucination, tạo quiz sai đáp án, ưu tiên sai kiến thức, user tin nhầm nếu không có source hoặc bước kiểm chứng |

### Kết luận nhanh

**AI leverage point quan trọng nhất của dự án tôi là:**  
> AI nên chen vào sau khi user đưa bài giảng vào hệ thống: chuyển input dài thành transcript sạch, rồi biến transcript đó thành learning package có cấu trúc và có evidence/timestamp.

**Vì sao không phải ở bước khác:**  
> Nếu chỉ đặt AI ở bước cuối như chatbot hỏi đáp, project sẽ giống ChatGPT/Claude thông thường và không giải quyết được pain input rời rạc. Nếu chỉ làm giao diện upload đẹp mà không xử lý transcript/notes đáng tin, user vẫn phải quay về workflow thủ công. Điểm khác biệt phải nằm ở pipeline học tập end-to-end: input -> transcript -> notes -> practice -> feedback.

---

## Bước 9 — Viết `Product Hypothesis`

Bây giờ mới đến lúc viết hypothesis.

### Công thức gợi ý

```text
Nếu chúng ta giúp [job executor] làm [job / sub-job] tốt hơn ở bước [x],
bằng cách [AI leverage],
thì họ sẽ chuyển từ [current alternative] sang [hướng giải pháp của nhóm],
vì [giá trị rõ nhất].
```

### Bản hypothesis của tôi

> Nếu chúng ta giúp học viên đang học lại bài giảng dài hệ thống hóa nội dung thành bộ ôn tập đáng tin ở bước Prepare và Execute, bằng cách dùng AI pipeline để tạo raw/cleaned transcript, Smart Notes, Concept Cards, Quiz/Flashcards và Study Plan có evidence/timestamp, thì họ sẽ chuyển từ việc xem lại video + copy từng đoạn vào ChatGPT sang Smart Lecture Companion, vì họ tiết kiệm thời gian, giảm thao tác thủ công và tin được output hơn nhờ luôn quay lại được nguồn gốc.

### Tín hiệu sớm nếu hypothesis này đúng

1. Trong lần dùng đầu tiên, học viên upload/paste được một bài giảng thật và nhận được raw transcript + smart notes + quiz mà không cần tự copy/chunk thủ công.
2. Học viên quay lại dùng cho buổi học tiếp theo hoặc dùng lại Result Page để mở timestamp, làm quiz và sửa note trước khi làm lab/quiz.

---

## Bước 10 — Liệt kê `Assumptions to Validate`

Job story chưa có research vẫn chỉ là **giả thuyết tốt hơn**, chưa phải sự thật.

### 5 assumption thường đáng kiểm

- Tôi đã chọn đúng `job executor`
- Pain này thật sự đủ đau và xảy ra đủ thường xuyên
- User sẽ đổi khỏi alternative hiện tại nếu có giải pháp tốt hơn
- AI thực sự tạo giá trị ở step tôi chọn
- User đủ tin kết quả AI để đưa vào workflow thật

### Bảng assumptions

| Assumption | Vì sao assumption này rủi ro? | Tôi đang có bằng chứng gì? | Cần validate bằng cách nào tiếp theo? |
|---|---|---|---|
| A1 - Học viên là job executor đúng nhất | Có thể người dùng chính thực ra là giảng viên/trợ giảng muốn tạo tài liệu học cho cả lớp, không phải học viên tự upload | Project hiện tại thiết kế flow user upload/paste input, xem transcript, dùng Smart Notes/Practice; hành vi này nghiêng về học viên tự học | Interview 5-7 học viên và 2-3 giảng viên/TA để xem ai có pain thường xuyên hơn và ai sẵn sàng dùng |
| A2 - Pain lớn nhất là chuyển input dài thành tài liệu học có cấu trúc | Có thể học viên không muốn upload file dài, chỉ muốn hỏi đáp nhanh từng câu | Các trao đổi UI trước đó cho thấy input audio/video -> raw_text là bước còn thiếu và là điều kiện để làm sách/note/bài tập | Test prototype upload/paste với 3 bài giảng thật, đo thời gian từ input đến lúc user có note dùng được |
| A3 - Evidence/timestamp làm user tin output hơn | Có thể user vẫn chỉ đọc summary và không bấm kiểm chứng nguồn | Project có Result Page với Raw/Cleaned transcript, timestamp, speaker, confidence; đây là cơ sở để gắn output với nguồn | A/B test notes có timestamp vs notes không có timestamp; đo click về nguồn và mức độ tin tưởng |
| A4 - AI tạo quiz/flashcards thật sự giúp ôn tốt hơn summary đơn thuần | Có thể user thích note hơn quiz, hoặc quiz AI sinh ra chưa sát nội dung lab | Project có output Practice/Quiz, Concept Cards và Study Plan; nhưng hiệu quả học tập chưa được chứng minh | Cho học viên làm quiz sau khi dùng notes vs sau khi dùng notes+quiz; đo completion và perceived usefulness |
| A5 - User sẽ đổi khỏi ChatGPT thủ công nếu workflow end-to-end tốt hơn | ChatGPT/Claude/Gemini đã rất quen, miễn phí/rẻ và linh hoạt | Điểm yếu hiện tại của chatbot chung là thiếu pipeline, thiếu raw/cleaned transcript lưu lại, thiếu schema/evidence đồng nhất | Usability test so sánh: cùng một bài giảng, một nhóm dùng ChatGPT thủ công, một nhóm dùng prototype; đo thời gian, số thao tác, chất lượng output |

### Assumption nguy hiểm nhất nếu tôi đang sai

> Assumption nguy hiểm nhất là: học viên thực sự có đủ pain và đủ động lực để upload/paste bài giảng vào một workflow riêng thay vì tiếp tục dùng ChatGPT thủ công. Nếu assumption này sai, project sẽ bị xem là một wrapper nặng hơn chatbot hiện có.

---

## Bước 11 — Share trong bàn (3')

### Mỗi người / mỗi nhóm chỉ nói 4 thứ

1. **Job executor của bạn là ai**
2. **Core JTBD của bạn là gì**
3. **Step đau nhất đang nằm ở đâu**
4. **AI leverage point + assumption rủi ro nhất là gì**

### Nếu chưa biết hỏi ngược gì, dùng 4 câu này

1. **"Câu JTBD này có đang lỡ nhét solution vào không?"**
2. **"Alternative hiện tại của user là gì, và tại sao họ chưa bỏ nó?"**
3. **"Pain mạnh nhất nằm ở bước nào trong workflow, có chắc AI giải tốt được không?"**
4. **"Assumption nào nếu sai thì cả hypothesis sẽ sập?"**

### Ghi nhanh sau khi nghe bàn phản biện

| Ý phản biện tôi nghe được | Nó chạm vào phần nào? | Tôi sẽ giữ / sửa gì? |
|---|---|---|
| Không nên mô tả job executor quá rộng là “mọi sinh viên”; nên khoanh vào học viên có bài giảng dài và có deadline lab/quiz | Job executor + project slice | Sửa job executor thành “học viên/sinh viên trực tiếp cần học lại bài giảng dài để làm lab, quiz hoặc thuyết trình” |
| Core JTBD bản nháp còn nhét solution như AI, ghi chú, quiz; cần viết solution-free hơn | Core JTBD | Sửa thành “Hệ thống hóa nội dung bài giảng dài thành một kế hoạch ôn tập đáng tin cậy và dễ hành động...” |
| Rủi ro lớn không chỉ là tóm tắt sai, mà là user không đủ tin output nếu không có nguồn/timestamp | AI leverage point + assumption | Giữ evidence/timestamp là phần bắt buộc, thêm assumption cần validate về trust |

---

## Bước 12 — Chốt version cuối sau thảo luận

### Sau khi nghe phản biện, tôi thay đổi gì?

- [x] Giữ nguyên `job executor`
- [ ] Sửa `job executor`
- [ ] Giữ nguyên `core JTBD`
- [x] Sửa `core JTBD`
- [x] Giữ nguyên `AI leverage point`
- [ ] Sửa `AI leverage point`
- [ ] Giữ nguyên `product hypothesis`
- [x] Sửa `product hypothesis`

### Vì sao tôi giữ / sửa?

> Tôi giữ job executor là học viên vì đây là người trực tiếp upload/paste input và dùng output để học lại, nhưng tôi làm rõ hơn hoàn cảnh: học viên có bài giảng dài và có deadline lab/quiz.  
> Tôi sửa core JTBD để bỏ từ solution như AI, note, quiz; đồng thời sửa hypothesis để nhấn mạnh giá trị khác biệt là workflow end-to-end có transcript, evidence/timestamp và practice.

### Version cuối cùng tôi nộp

**Job executor:**  
> Học viên/sinh viên trực tiếp cần học lại một bài giảng dài để làm lab, quiz hoặc chuẩn bị thuyết trình.

**Core JTBD:**  
> Hệ thống hóa nội dung bài giảng dài thành một kế hoạch ôn tập đáng tin cậy và dễ hành động trước khi làm lab hoặc kiểm tra.

**2 bước đau nhất trong workflow:**  
> Prepare - chuyển audio/video/text thành raw transcript và cleaned transcript đáng tin.  
> Execute - biến transcript đã sạch thành Smart Notes, Concept Cards, Quiz/Flashcards và Study Plan có evidence/timestamp.

**AI leverage point chính:**  
> AI pipeline xử lý input bài giảng dài thành transcript sạch, sau đó sinh learning package có cấu trúc và có thể kiểm chứng bằng timestamp/source.

**Product hypothesis:**  
> Nếu chúng ta giúp học viên đang học lại bài giảng dài hệ thống hóa nội dung thành bộ ôn tập đáng tin ở bước Prepare và Execute, bằng cách dùng AI pipeline để tạo raw/cleaned transcript, Smart Notes, Concept Cards, Quiz/Flashcards và Study Plan có evidence/timestamp, thì họ sẽ chuyển từ việc xem lại video + copy từng đoạn vào ChatGPT sang Smart Lecture Companion, vì họ tiết kiệm thời gian, giảm thao tác thủ công và tin được output hơn nhờ luôn quay lại được nguồn gốc.

**Assumption cần validate đầu tiên:**  
> Học viên có đủ pain và đủ động lực để upload/paste bài giảng vào một workflow riêng thay vì tiếp tục dùng ChatGPT thủ công.

---

## Checklist trước khi nộp

- [x] Tôi đã khoanh đúng 1 lát cắt cụ thể của dự án.
- [x] Tôi đã phân biệt được `job executor` với buyer / influencer.
- [x] `Core JTBD` của tôi không nhét solution vào câu.
- [x] Tôi đã viết đủ 3 `job stories`.
- [x] Tôi đã điền `JTBD lite map` và khoanh ra 2 bước đau nhất.
- [x] Tôi đã chỉ ra `AI leverage point` thay vì nhảy thẳng vào feature list.
- [x] Tôi đã ghi rõ `assumptions to validate`.
- [x] Tôi đã sửa version cuối sau khi share trong bàn.

---

## Nếu còn thời gian / làm về nhà

- Phỏng vấn nhanh 1 người dùng thật để kiểm xem `job story` nào là sát nhất.
- So sánh `current alternatives` với project của nhóm theo 3 tiêu chí: nhanh hơn, rẻ hơn, tin hơn.
- Tự hỏi lại một câu khó: **nếu không dùng AI, project này còn tạo giá trị không?**
- Nếu câu trả lời là "không", hãy xem lại liệu nhóm đang giải **job thật** hay chỉ đang tìm chỗ để nhét AI.
