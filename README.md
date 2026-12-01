# K5 · Track 1 · Day 17 — Product Discovery: Finding and Validating Pain Points

## 1. Thông tin cá nhân và nhóm

| Mục | Nội dung |
| --- | --- |
| Tên nhóm | DLV |
| Case đã chọn | Case 1 — AI Tutor: Chấm nhanh bài nộp |

**Thành viên nhóm:**

| STT | Họ và tên | MHV |
| --- | --- | --- |
| 1 | Đỗ Hồng Vỹ | 2A202604107 |
| 2 | Tạ Tiến Dũng | 2A202603526 |
| 3 | Nguyễn Thị Khánh Linh | 2A202603845 |

## 2. Problem Hypothesis Brief (kết quả Chặng 1 của nhóm)

> Mọi nội dung dưới đây là **hypothesis** của nhóm, chưa phải fact về user. Các nhận định như "TA trả bài sau vài ngày" hay "học viên hay sót tiêu chí" đều là giả định cần kiểm chứng qua phỏng vấn.
>
> **Bản hội tụ từ 3 nháp cá nhân:** [Đỗ Hồng Vỹ](drafts/DoHongVy-2A202604107.md) · [Tạ Tiến Dũng](drafts/TaTienDung-2A202603526.md) · [Nguyễn Thị Khánh Linh](drafts/NguyenThiKhanhLinh-2A202603845.md)

#### Các điểm nhóm đã chốt khi so 3 nháp

| Điểm khác nhau | Các phương án trong nháp | Nhóm chốt | Lý do |
| --- | --- | --- | --- |
| Pain B (cạnh tranh) | Vỹ: không còn thời gian sửa · Dũng: kiểm tra thủ công rời rạc, tốn bước · Linh: không biết phản hồi nào đáng tin | **B = không còn thời gian sửa**; "không tin phản hồi" giữ làm giải thích E; "rời rạc, tốn bước" đưa vào bảng Evidence (dòng Workaround) | B về thời gian có thể bác bỏ cả trigger "lúc bấm nộp"; B "rời rạc" dễ thành pain chứa feature (thiếu một công cụ gộp) |
| Phạm vi actor | Vỹ, Linh: học viên khóa AI Thực chiến · Dũng: học viên các khóa thực hành nói chung | **Học viên khóa AI Thực chiến** | Người phỏng vấn và người thử prototype đều ở trong lớp |
| JTBD | Vỹ: biết bài đủ tốt để nộp chưa · Dũng: xác nhận phần nào còn thiếu theo tiêu chí · Linh: nhận phản hồi cụ thể, kịp thời | **"Biết bài đã đủ tốt để nộp chưa"** | Hai cách còn lại gần với mô tả việc solution làm; job phải còn tồn tại khi bỏ feature |
| Tín hiệu bác bỏ | Vỹ: sát hạn, đã dùng AI trong lúc làm, chỉ cần pass · Dũng: đã có test tự động · Linh: quy trình nộp/chấm khác | **Gộp cả ba** | Mỗi nháp góp một cách giả thuyết có thể sai |

### 2.1 Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive:**

Khi học viên bấm **Nộp bài** cho một bài lab, checkpoint hoặc submission của build phase, AI Tutor ở cột bên cạnh dùng bài làm (code/notebook, báo cáo, giải thích kiến trúc), đề bài và rubric của giảng viên để: chấm sơ bộ theo từng tiêu chí, đánh dấu chỗ chưa đạt ngay trong bài, gợi ý cách sửa từng chỗ. Học viên chọn **Sửa và nộp lại** hoặc **Giữ bản đã nộp** để TA chấm chính thức.

**Phần đang mô tả giao diện / công nghệ:** nút "Nộp bài", cột AI Tutor, "AI chấm sơ bộ", đánh dấu trong bài, hai nút lựa chọn.

**Capability trung tính:** Giúp học viên **biết bài của mình đã đáp ứng kỳ vọng của người chấm hay chưa, và còn thiếu ở đâu**, vào lúc họ vẫn còn có thể sửa.

**Cách triển khai được giao không phải cách duy nhất:** thời điểm có thể là *trong lúc làm* thay vì *lúc bấm nộp*; nguồn nhận định có thể là *người* (TA, bạn cùng lớp, bài mẫu) thay vì AI; cách làm có thể là *làm rõ đề/rubric từ đầu* thay vì *chấm sau khi làm xong*.

### 2.2 Change — Chuỗi thay đổi được kỳ vọng

**Solution → Học viên biết bài thiếu gì → Học viên tin và chịu sửa trước khi chốt → Bài đạt ngay lần TA chấm đầu (Outcome)**

1. **Biết:** học viên nhận ra tiêu chí nào chưa đạt và chỗ nào cần sửa — điều hiện tại (giả định) họ chỉ biết khi TA trả bài.
2. **Làm:** học viên dừng lại sửa trước khi chốt bản nộp, thay vì nộp ngay khi "code chạy được, đủ mục chính".
3. **Kết quả:** bài đạt nhiều tiêu chí hơn ở lần chấm đầu, ít phải bổ sung; TA bớt chấm các lỗi cơ bản lặp lại.

- **Output** (nhóm tạo ra được): điểm sơ bộ theo tiêu chí, vị trí cần sửa, gợi ý sửa.
- **Outcome** (nhóm chỉ ảnh hưởng được): học viên thực sự sửa bài; bài đạt ở lần chấm đầu; build phase không bị gãy nhịp.

**Mắt xích yếu nhất:** thay đổi số 2. Nếu học viên không còn thời gian, không tin nhận định, hoặc không quan tâm điểm chi tiết, họ sẽ bấm "Giữ bản đã nộp" — output có, outcome không.

### 2.3 Actor — Các nhóm người có liên quan

| Actor | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| --- | --- | --- | --- |
| Học viên | Làm bài lab/checkpoint, tự quyết khi nào nộp | Không chắc bài đạt; mất điểm, phải bổ sung, trễ build phase | Nộp yên tâm hơn, ít làm lại |
| TA | Chấm bài theo rubric, trả lời câu hỏi về đề | Chấm lại các lỗi lặp; bị hỏi dồn sát hạn; chấm trễ | Bớt lỗi cơ bản, bớt câu hỏi lặp |
| Giảng viên (người viết đề & rubric) | Thiết kế đề và tiêu chí chấm | Rubric định tính bị hiểu nhiều kiểu → chất lượng bài không đều | Bài nộp bám kỳ vọng hơn; nhìn ra tiêu chí bị hiểu sai |
| Bạn cùng lớp / cùng nhóm | Bị hỏi "bài bạn làm thế nào", so bài | Mất thời gian; có thể hiểu sai rubric; rủi ro chép bài | Gián tiếp, ít bị hỏi hơn |
| Quản trị khóa học | Theo dõi deadline, tiến độ và chất lượng submission | Nhiều bài phải nộp lại/bổ sung, tiến độ build phase bị kéo dài | Tiến độ lớp đều hơn |

**Actor nhóm chọn để điều tra trước:** Học viên.

**Vì sao chọn nhánh này:** học viên là người quyết định sửa hay không sửa — mắt xích yếu nhất trong chuỗi Change nằm ở họ; đồng thời họ có mặt trong lớp để phỏng vấn ngay ở Chặng 3 và thử prototype ở ngày 19. Nhánh TA và giảng viên được giữ lại cho fieldwork sau: nếu gốc vấn đề là rubric mơ hồ, actor sở hữu pain chính có thể là giảng viên chứ không phải học viên.

### 2.4 Situation & Job

Tình huống bắt đầu: học viên vừa làm xong một bài lab/checkpoint sau nhiều giờ, thường buổi tối hoặc gần hạn, không có TA phản hồi tức thì
→ Muốn: chốt một bản nộp mà mình tin là sẽ qua
→ Hiện tại (giả định, cần phỏng vấn): tự đọc lại đề/rubric, hỏi bạn hoặc kênh lớp, nhờ ChatGPT/Claude xem thử, hoặc nộp luôn
→ Điểm vướng: với tiêu chí định tính (độ sâu phân tích, lý giải kết quả, so sánh baseline, edge case), không biết bài đang ở mức nào

**Mô tả Situation & Job:** Khi **vừa làm xong một bài lab hoặc checkpoint sau nhiều giờ và sắp tới hạn nộp**, **học viên khóa AI Thực chiến** đang cố **chốt một bản nộp mà mình tin là sẽ qua** bằng cách **tự đọc lại đề và rubric, hỏi bạn hoặc kênh lớp, nhờ công cụ AI bên ngoài xem thử, hoặc nộp luôn** (cần kiểm chứng cách nào thực sự được dùng).

**JTBD Hypothesis:** Khi **tôi vừa làm xong bài và sắp tới hạn**, tôi muốn **biết bài đã đủ tốt để nộp chưa**, để có thể **dừng làm, yên tâm chuyển sang việc tiếp theo mà không bị trừ điểm hay phải làm lại**.

- **Emotional job:** giảm cảm giác may rủi khi bấm nộp, tránh bị trừ điểm oan dù đã bỏ nhiều công sức.
- **Social job:** giữ hình ảnh người học có trách nhiệm, không làm mất thời gian của TA hay nhóm bằng lỗi cơ bản lặp lại.

*Kiểm tra:* job này vẫn tồn tại nếu bỏ AI Tutor khỏi bối cảnh.

### 2.5 Pain — Các cách giải thích cạnh tranh

**Pain Hypothesis A — không biết bài đang ở mức nào:** Khi **sắp nộp một bài lab hoặc checkpoint có tiêu chí định tính**, **học viên** gặp khó khăn trong việc **chốt một bản nộp sẽ qua** vì **không biết bài mình đang ở mức nào so với kỳ vọng của người chấm (đề/rubric hiểu được nhiều kiểu, tự soát bài của mình thì dễ "mù lỗi")**, dẫn đến **mất điểm hoặc phải bổ sung ở các tiêu chí phụ, và phát hiện muộn khi đã sang mốc tiếp theo**.

**Pain Hypothesis B — biết thiếu nhưng không còn thời gian sửa:** Khi **sắp nộp một bài lab hoặc checkpoint**, **học viên** gặp khó khăn trong việc **chốt một bản nộp tốt** vì **kẹt debug và chạy thực nghiệm nên làm xong sát hạn, không còn thời gian hay năng lượng để sửa dù biết bài còn thiếu**, dẫn đến **nộp bản "tạm đạt" và chấp nhận mất điểm**.

*Hệ quả nếu B đúng:* nút thắt nằm ở quản lý thời gian làm bài, không nằm ở việc thiếu nhận định lúc bấm nộp — chấm sơ bộ lúc nộp sẽ bị bỏ qua.

**Các giải thích khác được ghi nhận (chưa điều tra trước):**

- **C — động lực thấp:** học viên chỉ cần vượt ngưỡng pass, không tối ưu theo từng tiêu chí.
- **D — đã tự giải quyết:** học viên đã dùng AI trong IDE/ChatGPT/Claude để soát theo rubric ngay trong lúc làm, hoặc bài đã có test tự động báo đạt/không đạt, nên lúc bấm nộp không còn là điểm vướng.
- **E — không tin phản hồi:** học viên có nguồn góp ý (bạn, TA, AI bên ngoài) nhưng không biết nguồn nào đáng tin — bạn có thể hiểu sai rubric, TA phản hồi muộn, AI khẳng định chắc chắn mà không có căn cứ — nên vẫn không dám quyết định sửa.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:** A là nền mà solution directive đang đứng trên — nếu A sai thì toàn bộ feature mất lý do tồn tại, nên cần kiểm tra trước. B và D được đưa vào Big 3 ở Chặng 2 làm câu hỏi "đáng sợ" vì chúng có thể khiến nhóm đổi hướng.

### 2.6 Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| --- | --- | --- |
| Situation có thật | Kể được một bài cụ thể trong 7 ngày, chỉ ra đúng tiêu chí/phần khiến họ không chắc | Không nhớ ra bài nào; "bài nào mình cũng chắc" |
| Pain có ý nghĩa | Đã từng mất điểm, phải bổ sung hoặc trượt checkpoint vì hiểu lệch đề / sót tiêu chí dù bài chạy được; kể có cảm xúc rõ | "Qua là được"; không nhớ lần nào bị trừ điểm vì việc này |
| Workaround tồn tại | Đã tự dò rubric, hỏi bạn/TA/kênh lớp, copy đề + bài sang AI bên ngoài nhờ chấm thử; mô tả được tốn bao nhiêu bước, bao nhiêu thời gian | Không làm gì, nộp luôn; workaround hiện tại đã đủ tốt; hoặc test tự động đã báo đạt/không đạt rõ ràng (→ D) |
| Consequence tồn tại | Bị trừ điểm, phải làm lại, lỗi kéo sang mốc build phase sau | Không có hậu quả đáng kể; feedback muộn cũng không ảnh hưởng |
| Pattern có lặp | Xảy ra ở nhiều bài gần đây, nhất là bài có tiêu chí định tính | Chỉ một lần, do một bài đặc biệt |
| (Kiểm tra B) Thời gian còn lại khi xong bài | Ở bài gần nhất xong trước hạn vài giờ, còn kịp sửa | Lần gần nhất xong sát hạn vài phút, không thể sửa thêm |
| (Kiểm tra E) Độ tin vào nguồn góp ý | Kể được lần đã nhận góp ý cụ thể và thật sự sửa bài theo đó | Có góp ý nhưng bỏ qua vì không tin, hoặc góp ý mâu thuẫn nhau |

### 2.7 Chốt Problem Hypothesis và park solution

**Problem Hypothesis nhóm mang sang Chặng 2:** Học viên khóa AI Thực chiến, khi vừa làm xong một bài lab/checkpoint có tiêu chí định tính và chuẩn bị nộp, không biết bài mình đang ở mức nào so với kỳ vọng của người chấm. Họ dùng các cách tự kiểm tra tốn công nhưng không chắc chắn (đọc lại rubric, hỏi bạn, nhờ AI bên ngoài), và vẫn bị mất điểm hoặc phải bổ sung ở các tiêu chí phụ — phát hiện khi đã muộn để sửa.

**Điều gì phải đúng để giả thuyết đứng vững:**

1. Học viên thực sự gặp tình trạng "không chắc bài đạt" ở các bài gần đây, và chỉ ra được tiêu chí cụ thể.
2. Đã có hậu quả thật (mất điểm, phải bổ sung, trễ mốc) do hiểu lệch hoặc sót tiêu chí.
3. Workaround hiện tại tốn công hoặc không đáng tin.
4. Ở thời điểm xong bài, học viên vẫn còn thời gian và động lực để sửa.

**Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết:**

- Phần lớn người được phỏng vấn xong bài sát hạn vài phút → chuyển sang B.
- Họ đã soát bài bằng AI trong lúc làm và thấy đủ tốt, hoặc bài đã có test tự động rõ ràng → chuyển sang D, trigger "lúc bấm nộp" đến quá muộn.
- Quy trình nộp/chấm khác với giả định (bài bị khóa trước hạn, TA chấm theo cách khác rubric) → bước kiểm tra lúc nộp không ảnh hưởng được quyết định sửa bài.
- Họ có góp ý nhưng không dùng vì không tin nguồn nào → chuyển sang E.
- Không ai nhớ được lần bị trừ điểm vì sót tiêu chí, hoặc chỉ quan tâm qua ngưỡng pass → pain không đủ quan trọng (C).
- Họ không chắc vì đề/rubric viết mơ hồ → actor sở hữu pain chính có thể là giảng viên, hướng giải có thể là sửa rubric.

**Solution Parking Lot:**

| Hướng giải quyết có thể có | AI / Không sử dụng AI |
| --- | --- |
| 1. AI chấm sơ bộ theo rubric lúc bấm nộp (directive gốc) | AI |
| 2. Checklist tự kiểm tra viết lại từ rubric thành câu hỏi có/không, hiện ngay trước nút nộp, học viên tự tick từng mục | Không sử dụng AI |
| 3. Bài mẫu "đạt" và "chưa đạt" kèm chú thích cho các tiêu chí định tính | Không sử dụng AI |
| 4. Khung giờ TA trả lời câu hỏi về đề trước hạn nộp / FAQ các lỗi hay gặp từ đợt trước | Không sử dụng AI |
| 5. Trợ lý AI soát theo rubric ngay trong lúc làm bài (trong IDE/notebook), không đợi lúc nộp | AI |
| 6. AI phân tích đề ngay khi mở đề: rút ra yêu cầu ngầm và các chỗ dễ mất điểm thành checklist để bám theo từ đầu | AI |
| 7. Cho nộp bản nháp sớm để hệ thống chạy kiểm tra tự động (cấu trúc file, mục bắt buộc, test case cơ bản) trước bản chính thức | Không sử dụng AI |

## 3. Conversation Guide phiên bản cuối

> ⚠️ **Trạng thái:** đang là phiên bản 1 (Chặng 2, trước phỏng vấn). Sau Chặng 3, nhóm sửa trực tiếp vào đây và ghi từng chỗ sửa ở bảng "Thay đổi so với guide trước phỏng vấn" — guide không thay đổi sau phỏng vấn sẽ trượt Gate 4. Xoá dòng trạng thái này khi đã sửa xong.
>
> Phần chuẩn bị riêng của từng người phỏng vấn: [Vỹ](interview/prep/DoHongVy-2A202604107.md) · [Dũng](interview/prep/TaTienDung-2A202603526.md) · [Linh](interview/prep/NguyenThiKhanhLinh-2A202603845.md)

### Big 3 — điều quan trọng nhất cần học

| Điều cần học | Evidence cần tìm | Điều gì khiến nhóm xem lại giả thuyết? |
| --- | --- | --- |
| 1. **Pain A có thật và có hậu quả không?** Học viên có thực sự không chắc bài đạt ở một tiêu chí cụ thể, và việc đó đã gây hậu quả thật chưa? | Kể được một bài cụ thể trong 7 ngày, chỉ ra đúng phần/tiêu chí khiến mình băn khoăn; kể được lần bị trừ điểm, phải bổ sung hoặc phải sửa dồn vì hiểu lệch / sót yêu cầu | Không chỉ ra được phần nào cụ thể; băn khoăn nhưng kết quả vẫn ổn; không nhớ lần nào bị trừ điểm vì việc này (→ pain nhỏ) |
| 2. **Hiện tại họ tự kiểm tra thế nào, và cách đó có đủ không?** | Các bước cụ thể đã làm trước khi nộp (dò rubric, hỏi bạn/TA, copy sang AI bên ngoài…), tốn bao lâu, sau đó có chắc hơn không; lần đã nhận góp ý mà không làm theo | Nộp luôn không kiểm tra; đã có cách đủ tốt (AI trong lúc làm, test tự động) (→ D); có góp ý nhưng bỏ qua vì không tin nguồn nào (→ E) |
| 3. **(Câu "đáng sợ") Lúc làm xong bài, họ còn thời gian và có chịu sửa không?** | Ở bài gần nhất, xong trước hạn bao lâu; một lần cụ thể đã phát hiện chỗ thiếu trước khi nộp và đã sửa | Xong sát hạn vài phút, biết thiếu cũng không sửa được (→ B); chỉ cần qua ngưỡng, không quan tâm điểm từng tiêu chí (→ C) |

### Tuyển người

**Tiêu chí tuyển người:** Chúng tôi cần nói chuyện với người **ngoài nhóm** đã **nộp một bài lab, checkpoint hoặc submission build phase của khóa** trong vòng **7** ngày gần đây, và lúc nộp **còn băn khoăn chưa chắc bài đã đúng yêu cầu**.

**Recruitment check** (chỉ để tuyển đúng người, không tính là evidence):

> "Trong 7 ngày qua bạn có nộp bài nào của khóa mà lúc bấm nộp vẫn còn băn khoăn không? Bài nào vậy?"

Nếu không có → cảm ơn và báo giảng viên để đổi cặp.

### Kịch bản phỏng vấn (15 phút)

| Phút | Phần | Nội dung |
| --- | --- | --- |
| 0–1 | Lời mở đầu + xin ghi âm | Xem bên dưới. Chỉ bấm ghi khi người tham gia đồng ý. |
| 1–2 | Recruitment check | Xác nhận đúng tiêu chí. |
| 2–6 | Story opener | Để họ kể, mình chỉ hỏi "rồi sao nữa?". |
| 6–13 | Big 3 | Hỏi theo câu chuyện đang kể, không đọc theo thứ tự cứng. |
| 13–15 | Kết thúc | Câu hỏi mở cuối, xin liên lạc cho ngày 19, cảm ơn. |

**Lời mở đầu:**

> "Mình đang tìm hiểu xem các bạn trong khóa thực sự làm và nộp bài lab như thế nào, để hiểu chuyện gì diễn ra ngoài đời. Không có câu trả lời đúng hay sai, mình cũng không giới thiệu sản phẩm gì cả — mình chỉ muốn nghe câu chuyện thật của bạn. Mình xin phép ghi âm để nghe lại, bản ghi chỉ dùng cho bài học và không chia sẻ công khai. Bạn đồng ý chứ?"

**Story opener:**

> "Kể mình nghe về **lần gần nhất** bạn nộp một bài mà lúc đó còn băn khoăn — bài nào, và từ lúc làm gần xong tới lúc bấm nộp đã diễn ra như thế nào?"

**Big 3 Questions:**

| Điều cần học | Câu hỏi sẽ dùng |
| --- | --- |
| 1. Pain A + hậu quả | "Trong bài đó, phần nào làm bạn băn khoăn nhất? Lúc ấy bạn nghĩ gì về phần đó?" → "Sau khi có điểm hoặc nhận xét, phần đó ra sao?" → "Lần gần nhất bạn bị trừ điểm hay phải bổ sung bài là khi nào? Chuyện gì đã xảy ra?" |
| 2. Workaround | "Ngay trước khi bấm nộp bài đó, bạn đã làm gì với bài?" → "Việc đó mất bao lâu?" → "Làm xong bạn thấy chắc hơn chưa? Vì sao?" → "Có lần nào bạn nhận được góp ý mà không làm theo không? Lần đó thế nào?" |
| 3. Thời gian và việc sửa (đáng sợ) | "Bạn làm xong bài đó lúc nào, còn bao lâu nữa tới hạn?" → "Lần gần nhất bạn phát hiện bài còn thiếu ngay trước khi nộp là khi nào? Lúc đó bạn đã làm gì?" |

**Kết thúc:**

- "Về chuyện làm và nộp bài, còn điều gì mình chưa hỏi mà bạn thấy quan trọng không?"
- "Ngày 19 nhóm mình có thể nhờ bạn thử một thứ khoảng 15 phút không? Cho mình xin cách liên lạc nhé."
- "Bạn có biết ai khác trong lớp cũng hay gặp chuyện như vậy không?"

### Probe bank — chỉ dùng khi cần đào sâu câu chuyện

- "Lúc đó chuyện gì xảy ra tiếp theo?"
- "Bạn đã làm gì?"
- "Vì sao bạn chọn cách đó?"
- "Phần nào khó nhất?"
- "Bạn đã thử cách nào khác chưa?"
- "Việc đó kéo theo hậu quả gì?"
- "Lần gần nhất trước đó là khi nào?"
- "Bạn có thể mở lại bài/tin nhắn đó cho mình xem không?" (chỉ khi họ thoải mái)

### Ba phản xạ khi data bắt đầu lệch

| User đưa ra | Phản xạ | Cách quay lại evidence |
| --- | --- | --- |
| Lời khen ("ý hay đấy", "có cái đó thì tốt") | **Deflect** | "Cảm ơn bạn! Quay lại bài hôm đó, lúc ấy bạn đã làm gì?" |
| Câu chung chung / lời hứa tương lai ("thường thì…", "chắc mình sẽ…") | **Anchor** | "Lần gần nhất chuyện đó xảy ra là khi nào?" |
| Ý tưởng hoặc feature request ("giá mà có cái chấm thử…") | **Dig** | "Nếu có thì nó giúp bạn làm được gì? Hiện tại bạn đang xử lý chuyện đó ra sao?" |

### Từ không được nói trong phỏng vấn

AI, AI Tutor, chấm tự động, chấm sơ bộ, tính năng, app, "bạn có muốn…", "nếu có… bạn có dùng không", "bạn thấy ý tưởng này thế nào".

### Tự rà soát (Checkpoint 2)

- [x] Không câu nào làm lộ solution (không nhắc AI, chấm thử, tính năng).
- [x] Không câu nào hỏi ý kiến hay dự đoán tương lai; mọi câu neo vào một bài/lần cụ thể.
- [x] Story opener neo vào "lần gần nhất".
- [x] Ba câu hỏi chính nối trực tiếp với Big 3.
- [x] Có câu hỏi có thể làm giả thuyết yếu đi (Big 3 số 3, và "lần nhận góp ý mà không làm theo").
- [ ] Interviewee đã qua recruitment check — kiểm tra lúc bắt đầu phỏng vấn.
- [x] Mỗi thành viên đã biết mình phỏng vấn ai — xem bảng phân công.

### Phân công phỏng vấn

Mỗi người phỏng vấn **một người ngoài nhóm** (hai bên đổi vai, mỗi lượt 15 phút). Nhóm ưu tiên ba hồ sơ khác nhau để có cơ hội gặp evidence trái giả thuyết. Hồ sơ là ưu tiên, không bắt buộc — miễn đúng tiêu chí tuyển.

| Interviewer | Hồ sơ ưu tiên tìm | Nhánh giả thuyết lắng nghe kỹ | Người tham gia (mã) |
| --- | --- | --- | --- |
| Đỗ Hồng Vỹ | Người hay làm xong bài sát hạn | B (thời gian) · C (động lực) | P1 |
| Tạ Tiến Dũng | Người đã dùng công cụ (AI bên ngoài, test, checklist riêng) để soát bài | D (đã tự giải quyết) | P2 |
| Nguyễn Thị Khánh Linh | Người từng bị trừ điểm / phải bổ sung, hoặc hay hỏi bạn/TA | A (không biết bài ở mức nào) · E (không tin phản hồi) | P3 |

Ai cũng hỏi đủ Big 3; "nhánh lắng nghe kỹ" chỉ là chỗ mình đào sâu thêm khi câu chuyện chạm tới.

### Thay đổi so với guide trước phỏng vấn

| Chỗ sửa | Trước | Sau | Vì sao sửa (dựa trên buổi phỏng vấn) |
| --- | --- | --- | --- |
| | | | |

## 4. Practice Reflection

> Mỗi thành viên **tự viết** phần của mình sau khi nghe lại bản ghi — không dùng AI viết thay.

### Đỗ Hồng Vỹ · 2A202604107

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** ………
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** ………
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** ………

### Tạ Tiến Dũng · 2A202603526

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** ………
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** ………
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** ………

### Nguyễn Thị Khánh Linh · 2A202603845

1. **Câu hỏi nào đã giúp user kể một tình huống cụ thể?** ………
2. **Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?** ………
3. **Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?** ………

## 5. AI Support Log

| Chặng | AI đã giúp gì | Điểm sai / hời hợt của AI | Mình đã tự sửa thế nào |
| --- | --- | --- | --- |
| Chọn case | Claude so sánh 6 case theo ràng buộc của lab, gợi ý Case 1 | ……… | ……… |
| Chặng 1 | Claude review nháp cá nhân của Vỹ (chỉ ra job đang viết lại solution, pain viết như fact, thiếu Actor/Capability/Parking Lot), viết lại nháp đó theo mẫu, so sánh 3 nháp của nhóm và đề xuất các điểm chốt; nhóm duyệt và dùng làm bản hội tụ | ……… | ……… |
| Chặng 2 | Claude soạn Big 3, Conversation Guide phiên bản 1, bảng phân công và phần chuẩn bị riêng cho từng người dựa trên Problem Hypothesis đã chốt; nhóm rà lại câu hỏi dẫn dắt | ……… | ……… |
| Chặng 3 | Vỹ: Claude sắp transcript bản ghi P1 (do Vỹ cung cấp) vào Interview Record, giữ nguyên lời người tham gia kèm mốc thời gian, tách phần diễn giải theo giả thuyết A–E; không thêm chi tiết ngoài transcript | ……… | ……… |
| Chặng 4 | ……… | ……… | ……… |

> AI không được dùng để tạo interview data, bịa quote hay viết reflection thay cho việc tự nghe lại cuộc phỏng vấn.

## Cấu trúc repo

```
README.md                      # 5 phần theo yêu cầu Chặng 4
interview/
├── notes.md                   # Interview Record của 3 lượt phỏng vấn (mỗi người một phần)
├── recording-link.md          # link bản ghi của 3 lượt (hoặc file recording-P1/P2/P3.m4a)
└── prep/HoVaTen-MSSV.md       # phần chuẩn bị riêng của từng người (Chặng 2)
drafts/HoVaTen-MSSV.md         # nháp cá nhân Chặng 1 (trước khi nhóm hội tụ)
```

## Kiểm tra trước khi nộp (hạn 23:59 ngày 1/12)

- [ ] Tên repo đúng format `K5-Track1-D17-...` (tên hiện tại `K5-Track1-Day17-DLV` chưa đúng — đổi trong Settings của repo).
- [x] README.md đủ năm phần.
- [ ] `interview/notes.md` có đủ 3 Interview Record, mỗi phần do chính interviewer điền.
- [ ] Bản ghi hoặc recording link của cả 3 lượt mở được với giảng viên/TA (không công khai).
- [ ] Cả 3 người được phỏng vấn đã đồng ý cho ghi lại.
- [ ] Conversation Guide không làm lộ solution và **đã được sửa sau phỏng vấn** (bảng "Thay đổi" có nội dung, xoá dòng trạng thái).
- [ ] Practice Reflection của cả 3 người đã điền.
- [ ] AI Support Log đã điền cột "Điểm sai / hời hợt" và "Mình đã tự sửa thế nào".
- [ ] Dán link repo vào bài **Lab Submission**.
