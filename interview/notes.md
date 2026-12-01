# Interview Record — Nhóm DLV · Case 1

> Mỗi thành viên điền đúng phần của lượt **mình làm interviewer**. Ghi facts trước, diễn giải sau.

## Đỗ Hồng Vỹ · 2A202604107

**Mã người tham gia:** P1 · **Đúng tiêu chí tuyển:** Có — đã nộp một bài lab hôm trước buổi phỏng vấn và lúc làm "khá là phân vân là mình không biết cái checkpoint đó mình đã đạt chưa" (00:41)

**Ngày phỏng vấn:** 01/12/2026 · **Thời lượng:** ~8,5 phút · **Đã xin phép ghi âm:** Có

**Liên lạc để mời thử prototype ngày 19:** người tham gia đã đồng ý (08:25) — ……… *(bổ sung cách liên lạc, bản ghi không có)*

> Facts lấy từ bản ghi, kèm mốc thời gian. Câu trong ngoặc kép là lời nguyên văn của người tham gia.

| Điều cần giữ lại | Ghi chép |
| --- | --- |
| Câu chuyện gần nhất: user đang ở đâu và cố làm gì? | Hôm qua làm một bài lab **xây dựng guardrail cho agent**, có **3 checkpoint** "để tăng độ bảo mật và độ ràng buộc cho câu trả lời của con agent" (01:26). Ngay từ đầu đọc yêu cầu đã phân vân; làm xong phải kiểm tra lại các checkpoint vì không biết đã đạt chưa (00:41). |
| User đã thực sự làm gì? | Đọc README và tài liệu hướng dẫn trước. Mỗi checkpoint có **bộ test / test case cho ra điểm**; xem điểm đã đạt chưa; khi qua hết thì "chỉ nhìn lại cái điểm số tổng quan" (01:26). Case nào sai thì "chỉ sửa chỗ đấy thôi" (01:26). Trước khi nộp: hỏi AI bài lab làm gì → tự xem code đã đáp ứng chưa → hỏi AI "bằng chứng nó nằm ở đâu" → tự mở code và log để xem (03:56). Cả bài từ lúc nhận tới lúc nộp mất **2–3 tiếng** (04:32–04:45). Về thời điểm nộp chỉ trả lời chung: "Thường thì mình sẽ nộp trước cỡ 4–5 tiếng" (02:37) — chưa có giờ nộp cụ thể của bài hôm qua. |
| Khó khăn và workaround đã dùng | **Khó nhất:** "phần tự đánh giá… với lại là độ hiểu bài lab của mình dựa vào những cái checkpoint đấy" (02:54); "mình không nắm hết được tổng quan là mỗi cái checkpoint nó chi tiết như thế nào" (01:26). **Workaround:** nhờ AI đặt câu hỏi về bài lab để hiểu thêm (03:21); hỏi AI chỗ có bằng chứng rồi tự kiểm tra code/log (03:56). **Không tin AI:** "mình không dựa vào câu trả lời của nó—tức là mình không tin vào nó" (03:56); bỏ qua góp ý AI "khá là nhiều": AI tự quyết định thay, văn phong "lủng củng… hơi slop", code "chưa tối ưu" (05:21). Sau khi tự kiểm tra thì tự tin hơn so với chỉ nhờ AI chấm (04:55). |
| Hậu quả hoặc chi phí | Đã có những bài nộp sát giờ: "mình không kịp check lại hết, mình cứ để con AI nó ra quyết định giùm mình và mình ấn nộp thôi" (06:09); lý do: "mình sát giờ quá rồi mình không biết làm gì hơn nữa" (06:27); sau khi nộp chỉ xem lại chút ít "bởi vì mình cũng không sửa được gì ấy" (06:44). **Chưa có:** điểm bị trừ, yêu cầu bổ sung hay nhận xét của TA — chưa được hỏi. Thời gian tự kiểm tra riêng chưa tách được khỏi tổng 2–3 tiếng. |
| Điều bất ngờ, trái giả thuyết hoặc một exact quote | **Bất ngờ:** checkpoint đã có test tự động cho điểm, nên băn khoăn không nằm ở "đạt chưa" mà ở **"mình có hiểu bài / hiểu phần AI làm không"**. **Quote:** "nếu dùng con AI làm—thì xong bài lab đấy mình cũng chưa chắc được là mình có tự tin vào độ AI nó làm không" (07:10). Người mới thì "bị quá tải thông tin và quá tải những nhiệm vụ mình cần phải đạt" (07:10). Kể lại về bạn bè (nghe kể, chưa phải evidence trực tiếp): "có người họ còn không hiểu bài lab họ làm gì, họ chỉ nhờ AI làm từ đầu tới cuối thôi" (08:02). **Feature request** (không tính là evidence): muốn "một cái trợ lý" đặt câu hỏi và giải thích bài lab làm gì, checkpoint đã làm được gì và nằm ở đâu (07:10). |

### Diễn giải của interviewer (tách riêng khỏi facts)

- **Evidence ủng hộ Pain A (một phần, nhưng lệch hướng):** có băn khoăn thật ở bài gần nhất, nhưng không phải "không biết bài ở mức nào so với kỳ vọng người chấm" — test checkpoint đã cho điểm. Băn khoăn thật nằm ở **không nắm tổng quan bài lab và không chắc về phần AI đã làm**. Đây có thể là một pain khác: *hiểu và làm chủ bài mình nộp khi AI làm phần lớn*.
- **Evidence ủng hộ B:** có những lần sát giờ thì để AI quyết định và nộp, sau đó không sửa (06:09–06:44). Nhưng chưa neo được vào một bài cụ thể; với bài hôm qua chỉ có câu "thường thì nộp trước 4–5 tiếng" → B có thể đúng ở một số bài, chưa phải pattern chính của P1.
- **Evidence ủng hộ C:** chưa thấy. P1 quan tâm việc hiểu bài, không chỉ qua ngưỡng — dù có lúc "chỉ nhìn lại cái điểm số tổng quan".
- **Evidence ủng hộ D (mạnh):** checkpoint có test tự động cho điểm; P1 đã dùng AI để soát ngay trong quá trình làm. → Trigger "lúc bấm nộp" có thể đến quá muộn, và phần "chấm theo rubric" bị test tự động thay thế một phần.
- **Evidence ủng hộ E (mạnh):** không tin câu trả lời của AI, phải tự xem code/log; bỏ qua góp ý AI khá nhiều.
- **Tín hiệu làm giả thuyết yếu đi:** (1) chưa có hậu quả về điểm nào được kể; (2) test tự động đã trả lời câu "đạt chưa"; (3) nhu cầu nổi lên là *hiểu bài*, không phải *được chấm sớm* — một AI chấm điểm thêm có thể vấp đúng vấn đề lòng tin P1 đã nói.
- **Chỉ là 1 cuộc phỏng vấn** — chưa đủ để kết luận; cần so với P2, P3.

---

## Tạ Tiến Dũng · 2A202603526

**Mã người tham gia:** P2 · **Đúng tiêu chí tuyển:** Có / Không

**Ngày phỏng vấn:** ……… · **Thời lượng:** ……… phút · **Đã xin phép ghi âm:** Có / Không

**Liên lạc để mời thử prototype ngày 19:** ……… (chỉ ghi khi người tham gia đồng ý)

> Ghi facts trước, diễn giải sau. Lời nói, hành vi, workaround của user tách khỏi kết luận của nhóm.

| Điều cần giữ lại | Ghi chép |
| --- | --- |
| Câu chuyện gần nhất: user đang ở đâu và cố làm gì? | |
| User đã thực sự làm gì? | |
| Khó khăn và workaround đã dùng | |
| Hậu quả hoặc chi phí | |
| Điều bất ngờ, trái giả thuyết hoặc một exact quote | |

### Diễn giải của interviewer (tách riêng khỏi facts)

- Evidence ủng hộ Pain A: ………
- Evidence ủng hộ Pain B / C / D: ………
- Tín hiệu làm giả thuyết yếu đi: ………

---

## Nguyễn Thị Khánh Linh · 2A202603845

**Mã người tham gia:** P3 · **Đúng tiêu chí tuyển:** Có / Không

**Ngày phỏng vấn:** ……… · **Thời lượng:** ……… phút · **Đã xin phép ghi âm:** Có / Không

**Liên lạc để mời thử prototype ngày 19:** ……… (chỉ ghi khi người tham gia đồng ý)

> Ghi facts trước, diễn giải sau. Lời nói, hành vi, workaround của user tách khỏi kết luận của nhóm.

| Điều cần giữ lại | Ghi chép |
| --- | --- |
| Câu chuyện gần nhất: user đang ở đâu và cố làm gì? | |
| User đã thực sự làm gì? | |
| Khó khăn và workaround đã dùng | |
| Hậu quả hoặc chi phí | |
| Điều bất ngờ, trái giả thuyết hoặc một exact quote | |

### Diễn giải của interviewer (tách riêng khỏi facts)

- Evidence ủng hộ Pain A: ………
- Evidence ủng hộ Pain B / C / D: ………
- Tín hiệu làm giả thuyết yếu đi: ………

---

