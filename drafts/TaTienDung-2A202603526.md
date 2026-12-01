# Lab Ngày 17 — Chặng 1: Đặt giả thuyết (Problem Hypothesis)

- **Tên nhóm:** DLV
- **Thành viên:** Tạ Tiến Dũng (2A202603526)
- **Case đã chọn:** Case 1 — AI Tutor: Chấm nhanh bài nộp
- **Lưu ý:** Toàn bộ nội dung dưới đây là **hypothesis (giả thuyết)** dùng làm đầu vào cho Chặng 2, chưa phải fact đã kiểm chứng về người dùng.

---

## 1. Solution — Gỡ solution khỏi hình thức cụ thể

### Solution directive (nguyên văn)

> Trên trang học có AI Tutor ở cột bên cạnh. Khi học viên bấm “Nộp bài”, AI Tutor dùng bài làm, đề bài và rubric của giảng viên để: (1) Chấm sơ bộ theo từng tiêu chí của rubric; (2) Đánh dấu những chỗ chưa đạt ngay trong bài; (3) Gợi ý cách sửa cho từng chỗ; (4) Cho học viên chọn sửa rồi nộp lại, hoặc giữ bản đã nộp để TA chấm.

### Capability trung tính (bỏ giao diện, tên nút và từ khóa AI)

> Cung cấp khả năng tự kiểm tra mức độ đáp ứng yêu cầu chấm điểm của bài làm ngay trước thời điểm khóa bản nộp chính thức, khoanh vùng cụ thể các phần còn thiếu hoặc chưa đạt tiêu chí đánh giá và cho phép người làm bài chỉnh sửa lại trước khi gửi đi chấm điểm cuối cùng.

---

## 2. Change — Làm lộ chuỗi thay đổi được kỳ vọng

### Chuỗi tác động kỳ vọng

`Solution (Phản hồi đối chiếu rubric tức thì lúc nộp bài)` $\rightarrow$ `Học viên phát hiện sớm các tiêu chí bị thiếu/lệch trước khi khóa bản nộp` $\rightarrow$ `Học viên chủ động sửa lại các chỗ chưa đạt ngay trên bài` $\rightarrow$ `Outcome (Bài nộp chính thức đạt điểm cao hơn & giảm tải lỗi cơ bản cho TA)`

### Các thay đổi được kỳ vọng (tách bạch Output vs. Outcome)

1. **[Output hệ thống tạo ra]:** Ngay tại thời điểm bấm nộp bài, học viên nhận được kết quả rà soát theo từng tiêu chí đánh giá, kèm vị trí đoạn/phần chưa đạt và hướng chỉnh sửa.
2. **[Hành vi phải thay đổi — nhóm chỉ có thể ảnh hưởng]:** Thay vì nộp xong rồi đóng trang hoặc chờ điểm mới biết mình hiểu sai đề, học viên dừng lại đọc phản hồi, sửa các phần thiếu sót rồi mới xác nhận nộp bản cuối cho TA.
3. **[Outcome kỳ vọng]:** Tỷ lệ bài nộp bị mất điểm do thiếu ý bắt buộc, sai định dạng hoặc hiểu lệch rubric giảm xuống; chất lượng đầu ra của bài nộp cho TA tăng lên.

---

## 3. Actor — Xác định các nhóm người có liên quan

| Actor                                      | Họ đang làm gì?                                                                             | Pain hoặc hậu quả có thể có                                                                                                                        | Họ hưởng lợi thế nào?                                                                                             |
| :----------------------------------------- | :------------------------------------------------------------------------------------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- |
| **1. Học viên (Student / Learner)**        | Hoàn thành bài tập/lab theo đề bài và nộp lên hệ thống trước deadline để lấy điểm/đánh giá. | Không chắc bài làm đã khớp với cách chấm (rubric) của giảng viên chưa; nộp xong mới phát hiện thiếu ý hoặc hiểu sai yêu cầu dẫn đến mất điểm oan.  | Biết ngay lỗ hổng trong bài trước khi chấm thật, có cơ hội sửa kịp để giữ điểm tối đa và yên tâm hơn sau khi nộp. |
| **2. Trợ giảng (TA — Teaching Assistant)** | Đọc bài nộp của cả lớp và chấm điểm thủ công dựa trên rubric của giảng viên.                | Tốn nhiều thời gian lặp đi lặp lại để bắt các lỗi sơ đẳng (thiếu mục, sai format, bỏ sót tiêu chí cơ bản) và giải thích lại từng lỗi cho học viên. | Nhận được các bài làm đã được lọc bớt lỗi cơ bản, giảm thời gian chấm và giải đáp khiếu nại điểm.                 |
| **3. Giảng viên (Instructor)**             | Thiết kế đề bài, viết rubric chấm điểm và theo dõi tiến độ nắm bài của cả lớp.              | Khó nhận ra sớm tiêu chí nào trong đề bài đang khiến đa số học viên hiểu nhầm cho tới khi TA chấm xong toàn bộ.                                    | Nắm được chất lượng đầu ra đồng đều hơn và giảm tỷ lệ học viên làm lệch trọng tâm bài lab.                        |

- **Actor nhóm chọn để điều tra trước:** **Học viên (Student / Learner)** — cụ thể là học viên đã nộp một bài tập/lab trong 7 ngày gần đây mà không chắc mình làm đúng hết yêu cầu.
- **Vì sao chọn nhánh này thay vì actor khác:** Học viên là người trực tiếp thực hiện hành vi "nộp bài" và nắm quyền quyết định việc có sửa bài hay không. Nếu thực tế học viên không kiểm tra lại bài trước khi nộp, hoặc sát deadline không còn quỹ thời gian sửa, thì toàn bộ chuỗi thay đổi phía sau (giảm tải cho TA, cải thiện điểm số) sẽ không xảy ra.

---

## 4. Situation & Job — User đang cố làm gì trong tình huống nào?

### Luồng tình huống

`Tình huống bắt đầu: Học viên vừa làm xong bản nháp cuối của bài tập/lab và chuẩn bị bấm nộp trên hệ thống` $\rightarrow$ `User muốn hoàn thành việc: Đảm bảo bài làm đã đáp ứng đủ các yêu cầu chấm điểm trước khi chốt nộp` $\rightarrow$ `Hiện tại họ làm như thế nào: Tự đọc lướt lại đề bài, đối chiếu thủ công từng mục, hỏi chéo bạn cùng lớp hoặc copy đề + bài làm sang công cụ AI bên ngoài để nhờ rà soát` $\rightarrow$ `Điểm bắt đầu gặp vướng mắc: Không biết ranh giới "đạt" và "chưa đạt" của người chấm nằm ở đâu, hoặc sát giờ nộp nên không kịp đối chiếu kỹ từng chi tiết.`

### Mô tả Situation & Job

> Khi **vừa hoàn thành bài tập/lab và chuẩn bị bấm nộp lên hệ thống**, **học viên** đang cố **kiểm tra xem bài làm của mình đã đủ ý và đúng tiêu chí đánh giá chưa** bằng cách **tự đọc đối chiếu lại đề bài, hỏi bạn cùng lớp hoặc nhờ công cụ AI bên ngoài rà soát thủ công**.

### JTBD Hypothesis

> Khi **chuẩn bị chốt nộp một bài tập quan trọng**, tôi muốn **xác nhận rõ những phần nào trong bài còn thiếu hoặc chưa khớp với tiêu chí chấm điểm**, để có thể **sửa kịp thời trước hạn chót và tránh bị trừ điểm đáng tiếc**.

---

## 5. Pain — Viết các cách giải thích cạnh tranh

### Pain Hypothesis A (Thiếu độ rõ ràng về tiêu chí chấm / Blind spot với Rubric)

> Khi **chuẩn bị nộp bài tập**, **học viên** gặp khó khăn trong việc **tự đánh giá bài làm đã đạt yêu cầu chưa** vì **không biết người chấm (TA) sẽ soi kỹ tiêu chí nào hay lỗi nào bị trừ điểm nặng nhất (rubric ẩn hoặc diễn giải mơ hồ)**, dẫn đến **tâm lý bất an sau khi nộp hoặc mất điểm oan ở những tiêu chí tưởng chừng đã làm đủ**.

### Pain Hypothesis B — cách giải thích cạnh tranh (Áp lực thời gian & thao tác kiểm tra rời rạc sát deadline)

> Khi **vừa làm xong bài sát hạn nộp**, **học viên** gặp khó khăn trong việc **rà soát toàn diện bài làm** vì **việc đối chiếu thủ công giữa đề bài, file code/báo cáo và công cụ kiểm tra bên ngoài tốn quá nhiều bước và thời gian**, dẫn đến **họ chấp nhận nộp luôn bản nháp chưa hoàn chỉnh thay vì kiểm tra lại**.

- **Giả thuyết nhóm chọn để điều tra trước:** **Hypothesis A** (đồng thời giữ Hypothesis B làm giả thuyết đối chứng trong cuộc phỏng vấn).
- **Lý do chọn:** Với các bài lab thực hành, học viên thường không thiếu công cụ làm bài mà thiếu sự chắc chắn về tiêu chuẩn chấm điểm của người chấm, dẫn đến hành vi phải đi hỏi bạn hoặc nhờ AI ngoài "chấm thử". Nếu phỏng vấn cho thấy đa số nộp sát phút chót nên bỏ qua bước tự kiểm tra (Hypothesis B), nhóm sẽ điều chỉnh giả thuyết.

---

## 6. Evidence — Xác định điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra            | Evidence làm nhóm tin hơn                                                                                                           | Evidence làm nhóm nghi ngờ hoặc bác bỏ                                                                                     |
| :---------------------- | :---------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------- |
| **Situation có thật**   | User kể được rành mạch lần nộp bài gần nhất (trong 7 ngày qua), khoảnh khắc chuẩn bị bấm nộp và cảm giác phân vân lúc đó.           | User nộp bài xong là thoát ngay, hoàn toàn tự tin hoặc không quan tâm bài đúng/sai tới đâu.                                |
| **Pain có ý nghĩa**     | User kể được một lần gần đây bị trừ điểm/nhắc nhở vì hiểu lệch yêu cầu hoặc bỏ sót một tiêu chí cụ thể.                             | User biết rõ mình làm thiếu phần nào nhưng chủ động bỏ qua vì không muốn đầu tư thêm công sức.                             |
| **Workaround tồn tại**  | User từng tốn công copy đề + bài làm sang ChatGPT/Gemini, tự tạo checklist riêng, hoặc nhắn hỏi bạn để kiểm tra chéo trước khi nộp. | User không bao giờ kiểm tra lại bài trước khi bấm nộp, hoặc hệ thống sẵn có (test tự động/CI) đã báo pass/fail quá rõ rồi. |
| **Consequence tồn tại** | Việc nộp sai/thiếu tiêu chí từng khiến user mất điểm đánh giá, phải làm lại bài, hoặc tốn thời gian giải trình với TA.              | Hậu quả gần như bằng 0 (ví dụ bài chỉ tính chuyên cần/nộp là đạt, không chấm khắt khe).                                    |
| **Pattern có lặp**      | Tình trạng phân vân lúc chuẩn bị nộp và phải tự check thủ công lặp lại ở nhiều bài lab/bài tập gần đây.                             | Chỉ xảy ra duy nhất 1 lần do đề bài hôm đó bị lỗi hiển thị hoặc sự cố cá nhân.                                             |

---

## 7. Chốt Problem Hypothesis và Solution Parking Lot

### Problem Hypothesis nhóm mang sang Chặng 2

> Học viên đang tham gia các khóa học có bài tập thực hành thường không chắc chắn bài làm của mình có khớp với tiêu chí chấm điểm của người chấm hay không ngay tại thời điểm chuẩn bị nộp bài, khiến họ phải mất công tự đối chiếu thủ công hoặc dùng công cụ bên ngoài để rà soát, hoặc chấp nhận rủi ro bị trừ điểm oan.

### Điều gì phải đúng để giả thuyết đứng vững

1. Trước khi chốt nộp bài, học viên thực sự có bước dừng lại để tự kiểm tra xem bài đã đạt yêu cầu chưa.
2. Họ gặp khó khăn khi tự đối chiếu bài làm với yêu cầu/rubric (vẫn thấy mơ hồ dù đã đọc đề).
3. Họ sẵn sàng dành thêm thời gian sửa bài nếu phát hiện ra lỗi trước khi nộp.

### Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết

1. Học viên hầu như làm bài sát giờ chót — lúc bấm nộp là hết sạch thời gian, nên dù biết lỗi cũng không thể sửa thêm.
2. Bài tập đã có sẵn bộ test tự động / tiêu chí quá hiển nhiên nên học viên không bao giờ rơi vào trạng thái "không chắc mình làm đúng yêu cầu".
3. Học viên chỉ làm bài cho xong thủ tục nộp, không quan tâm đến điểm số hay phản hồi chi tiết của TA.

### Solution Parking Lot (5 hướng — bao gồm cả hướng không dùng AI)

| STT | Hướng giải quyết có thể có                                                                                                                                                    | AI / Không sử dụng AI |
| :-- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------- |
| 1   | **Bảng Self-check Rubric Checklist:** Hiển thị danh sách tiêu chí chấm điểm chính ngay trước nút "Nộp bài", bắt buộc học viên tự tick xác nhận từng mục trước khi nộp.        | **Không sử dụng AI**  |
| 2   | **Nộp nháp kiểm tra tự động (Rule-based / Unit-test):** Cho phép nộp nháp trước deadline để hệ thống chạy bộ kiểm tra cấu trúc file, từ khóa bắt buộc hoặc test case cơ bản.  | **Không sử dụng AI**  |
| 3   | **Bài mẫu tham khảo có chú thích rubric (Annotated Examples):** Đính kèm 1–2 ví dụ minh họa đoạn bài đạt và chưa đạt theo từng tiêu chí ngay trong phần đề bài.               | **Không sử dụng AI**  |
| 4   | **AI Tutor chấm sơ bộ lúc nộp bài (Case 1):** Đối chiếu bài làm với đề bài và rubric ngay khi bấm nộp, đánh dấu chỗ chưa đạt và gợi ý cách sửa trước khi chốt bản nộp cho TA. | **Sử dụng AI**        |
| 5   | **AI phân rã đề bài trước khi làm (AI Rubric Clarifier):** Ngay khi mở đề bài, AI trích xuất các yêu cầu ngầm và bẫy dễ mất điểm thành checklist để học viên bám theo từ đầu. | **Sử dụng AI**        |

---

## Checkpoint 1 — Tự kiểm tra trước khi sang Chặng 2

- [x] Đã lần theo đủ chuỗi `Solution → Change → Actor → Situation & Job → Pain → Evidence`.
- [x] Đã có hai cách giải thích cạnh tranh (`Pain Hypothesis A` và `Pain Hypothesis B`).
- [x] Đã nêu rõ các điều kiện có thể làm giả thuyết được chọn trở nên sai.
- [x] Đã đưa giải pháp ban đầu vào `Solution Parking Lot` (có ít nhất 1 hướng không dùng AI) để không mang solution đi pitch ở Chặng 3.
