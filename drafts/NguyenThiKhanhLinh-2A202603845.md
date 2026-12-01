# Nháp cá nhân Chặng 1 — Nguyễn Thị Khánh Linh · 2A202603845


## 1. Solution (Giải pháp đề xuất)

**Trigger:** Học viên sắp nộp bài lab, checkpoint hoặc sản phẩm build phase nhưng chưa chắc bản nộp đã đáp ứng rubric.

**Input:** Submission hiện tại gồm code/notebook, mô hình hoặc kết quả chạy, báo cáo phân tích, video/demo, tài liệu thiết kế và liên kết sản phẩm; kèm đề bài, rubric và yêu cầu định dạng.

**AI action:** Soát submission theo từng tiêu chí chấm, phân loại mức đạt như "đạt, cần bổ sung, chưa rõ", trích dẫn đoạn hoặc vị trí trong bài liên quan và đề xuất nội dung cần sửa hoặc minh chứng cần thêm.

**Output:** Trên cột AI Tutor, học viên thấy điểm dự kiến, lý do cho từng mức đánh giá, danh sách việc cần hoàn thiện được ưu tiên theo mức độ ảnh hưởng đến điểm và lời nhắc trước khi nộp.

**User control:** Học viên có thể bấm xem chi tiết từng tiêu chí, sửa trực tiếp trong môi trường nộp hoặc quay lại bài làm, bỏ qua nhận xét chưa chắc chắn, rồi nộp lại; khi đã đủ tin cậy thì chọn nộp bản chính thức cho TA.

## 2. Change (Thay đổi hành vi kỳ vọng)

**Trước khi có giải pháp:** Học viên thường xem lại code và kết quả chạy, nhưng ít dành thời gian đối chiếu từng câu trong rubric. Nếu chưa chắc, họ tự hỏi bạn, chờ TA hoặc nộp luôn để tránh trễ hạn. Sau khi nhận feedback trễ, việc sửa bài trở nên tốn công vì đã chuyển sang nội dung/lab mới.

**Sau khi có giải pháp:** Trước lần nộp chính thức, học viên dành vài phút rà lại báo cáo chấm sơ bộ theo nhóm tiêu chí. Họ sửa phần dễ thiếu hoặc chưa rõ, bổ sung bằng chứng và xác nhận lại trước khi khóa submission.

**Kết quả kỳ vọng:** Giảm số lần nộp lại/sửa bổ sung, tăng tỷ lệ đáp ứng rubric ở lần chấm đầu, rút ngắn vòng feedback và giúp TA tập trung vào phần cần đánh giá chuyên môn thay vì sai sót hình thức hay thiếu mục cơ bản.

**Ý bổ sung:** AI Tutor còn tạo ra thói quen tự đánh giá bài theo rubric, từ đó học viên cải thiện cách làm bài ở các checkpoint tiếp theo thay vì chỉ sửa một lần cho submission hiện tại.

## 3. Actor (Đối tượng mục tiêu)

**Nhóm đối tượng:** Học viên khóa AI Thực chiến, đặc biệt những người vừa thực hành lab/checkpoint/build phase với submission phức hợp gồm code, notebook, báo cáo và demo.

**Nhóm liên quan:** TA là người chấm và phản hồi; giảng viên là người biên soạn đề/rubric; bạn cùng lớp là nguồn hỗ trợ không chính thức; quản trị khóa học chịu trách nhiệm theo dõi deadline và chất lượng submission.

**Điều kiện tuyển mẫu phỏng vấn:** Trong 7 ngày gần đây đã tự hoàn thành ít nhất một bài nộp và từng không chắc một hoặc nhiều tiêu chí rubric đã đạt yêu cầu trước khi bấm nộp.

**Ưu tiên phỏng vấn:** Học viên có kết quả khác nhau: người từng mất điểm do thiếu rubric, người tự tin nộp và đạt, người thường nộp sát hạn, và người đã dùng AI/bạn bè/TA để kiểm tra trước.

## 4. Situation & Job (Bối cảnh & Việc cần làm)

**Situation (Bối cảnh kích hoạt):** Học viên vừa chạy được bài làm hoặc hoàn thiện demo, đang ở cửa sổ trước deadline. Có thể đã làm nhiều giờ, thay đổi code nhiều lần, nhưng rubric dùng ngôn ngữ khái quát hoặc tiêu chí có nhiều cách hiểu. Họ cần chốt submission mà không thể chờ TA ngay lúc đó.

**Functional Job:** Kiểm tra nhanh submission có đáp ứng đủ đề bài, rubric, định dạng và bằng chứng thực nghiệm hay chưa; phát hiện điểm thiếu rồi sửa hoặc chuẩn bị minh bạch lý do không sửa.

**Emotional Job:** Giảm lo lắng và cảm giác may rủi trước khi nộp, tránh cảm giác đã bỏ công sức nhưng vẫn bị trừ điểm oan do sót chi tiết.

**Social/aspiration Job:** Bảo vệ hình ảnh người học chủ động, có trách nhiệm với kết quả của mình và không làm mất thời gian của TA hay nhóm bằng lỗi cơ bản lặp lại.

**JTBD:** Khi tôi đã hoàn thành gần hết bài nhưng chưa biết bản nộp có đạt rubric hay không, tôi muốn nhận một phản hồi cụ thể và kịp thời, để quyết định sửa hay nộp mà vẫn tự tin vào kết quả.

## 5. Pain (Nỗi đau hiện tại)

**Khó quy đổi tiêu chí sang hành động:** Rubric thường mô tả mục tiêu tốt nhưng không nói rõ một submission phải có minh chứng gì. Học viên không biết “phân tích chuyên sâu”, “baseline hợp lý” hay “xử lý edge case” đủ hay chưa.

**Mù lỗi sau giờ làm việc dài:** Khi đã debug và chỉnh code nhiều vòng, học viên dễ bỏ sót chỗ nhỏ hoặc xem nhẹ yêu cầu ở phần báo cáo. Việc kiểm tra lại chính submission của mình ít khách quan.

**Thông tin hỗ trợ phân tán:** Đề bài, rubric, code, notebook và feedback của TA có thể nằm ở nhiều nơi. Học viên phải tổng hợp thủ công hoặc đưa dữ liệu sang công cụ AI bên ngoài, nhưng không bảo đảm công cụ hiểu đúng ngữ cảnh và thang chấm của khóa học.

**Không biết phản hồi nào đáng tin:** Bạn cùng lớp có thể hiểu sai rubric; TA phản hồi muộn; AI bên ngoài có thể khẳng định chắc chắn dù không có bằng chứng. Học viên thiếu cơ sở để tin và quyết định sửa.

**Giới hạn thời gian và năng lượng:** Gần hạn nộp, học viên có thể chỉ còn đủ sức kiểm tra code chạy được. Chất lượng nhận xét không hữu ích nếu yêu cầu sửa nhiều hoặc quá chung chung.

**Hậu quả phát sinh:** Bị trừ điểm ở tiêu chí phụ, nộp lại trễ, làm lại nhiều, hoặc mang sai thiết kế sang checkpoint tiếp theo. Một submission chưa được xử lý triệt để có thể kéo dài sang build phase và làm học viên mất nhịp.

## 6. Evidence (Bằng chứng cần kiểm chứng qua phỏng vấn)

Tập trung hỏi về một bài lab/checkpoint/build phase cụ thể trong 7 ngày gần nhất:

**Kiểm chứng Situation & Job:**

1. Học viên làm phần nào của bài trước; lúc nào bắt đầu xem rubric; và họ đã biết các tiêu chí chấm trước hay chỉ đọc lại ngay trước nộp?
2. Ngay trước khi bấm nộp, họ kiểm tra bằng cách nào: xem lại báo cáo, chạy lại toàn bộ pipeline, hỏi bạn/TA, dùng AI riêng, đối chiếu checklist, hay nộp theo cảm giác?
3. Submission có những loại nội dung nào; phần nào khó xác định có đạt rubric không (code, phân tích, baseline, hình ảnh kết quả, demo, format)?

**Kiểm chứng Pain:**

4. Có lúc nào họ tin bài đã đạt rồi nhưng bị trừ điểm hoặc được yêu cầu bổ sung không? Cụ thể từng tiêu chí là gì và hậu quả ra sao?
5. Họ mất bao nhiêu thời gian để tự kiểm tra; việc tự kiểm tra khiến họ chắc chắn hơn hay chỉ càng hoang mang hơn?
6. Khi hỏi bạn hoặc TA, họ nhận được câu trả lời cụ thể hay chỉ lời khuyên chung chung; phản hồi nào từng khiến họ thật sự sửa bài?
7. Họ từng sao chép rubric và bài làm sang công cụ AI bên ngoài chưa? Cách trả lời của công cụ giúp họ quyết định hay làm họ khó tin hơn?

**Kiểm chứng Change:**

8. Nếu có đúng mười phút trước deadline, học viên có dùng chấm sơ bộ để sửa không, hay ưu tiên nộp để tránh trễ hạn?
9. Điểm sơ bộ, danh sách thiếu sót hay vị trí trong bài sẽ là dạng phản hồi có ích nhất? Họ tin/không tin thông tin nào và vì sao?
10. Sau khi nhận góp ý cụ thể, họ thường chỉ nộp lại hay chịu đầu tư bổ sung thêm vì muốn cải thiện kết quả lâu dài?

**Big 3 — cảnh báo giả thuyết sai:**

- **Red flag thời gian:** Học viên gần như luôn hoàn thành bài sát hạn; ngay cả phản hồi chính xác cũng không kịp chuyển thành việc sửa trước nộp.
- **Red flag workaround:** Học viên đã có quy trình dùng IDE/ChatGPT/Claude tự rà rubric trong lúc làm bài và không gặp pain trong bước nộp.
- **Red flag động lực:** Học viên chỉ quan tâm qua checkpoint, không quan tâm điểm từng tiêu chí, nên output phân tích chi tiết không làm họ thay đổi hành vi nộp.
- **Red flag tin cậy:** AI Tutor đưa ra kết luận sai hoặc mơ hồ và không trích dẫn bằng chứng trong submission/rubric, khiến học viên chọn nộp bản cũ thay vì sửa.
- **Red flag quy trình:** Các submission đã được khóa trước deadline hoặc TA chấm theo cách khác hoàn toàn, khiến AI Tutor không ảnh hưởng được quyết định sửa bài.
