# K5 · Track 1 · Day 17 — Product Discovery: Finding and Validating Pain Points

## 1. Case đã chọn

**Case 1 — AI Tutor: Chấm nhanh bài nộp** (một trong 6 case của lab). Nhóm **DLV** — danh sách thành viên ở [TEAM.md](TEAM.md).

## 2. Problem Hypothesis Brief (kết quả Chặng 1 của nhóm)

> Mọi nội dung dưới đây là **hypothesis** của nhóm, chưa phải fact về user. Các nhận định như "TA trả bài sau vài ngày" hay "học viên hay sót tiêu chí" đều là giả định cần kiểm chứng qua phỏng vấn.
>
> **Bản hội tụ từ 3 nháp cá nhân:** [Đỗ Hồng Vỹ](drafts/DoHongVy-2A202604107.md) · [Tạ Tiến Dũng](drafts/TaTienDung-2A202603526.md) · [Nguyễn Thị Khánh Linh](drafts/NguyenThiKhanhLinh-2A202603845.md)

#### Các điểm nhóm đã chốt khi so 3 nháp

| Điểm khác nhau      | Các phương án trong nháp                                                                                                 | Nhóm chốt                                                                                                                               | Lý do                                                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| Pain B (cạnh tranh) | Vỹ: không còn thời gian sửa · Dũng: kiểm tra thủ công rời rạc, tốn bước · Linh: không biết phản hồi nào đáng tin         | **B = không còn thời gian sửa**; "không tin phản hồi" giữ làm giải thích E; "rời rạc, tốn bước" đưa vào bảng Evidence (dòng Workaround) | B về thời gian có thể bác bỏ cả trigger "lúc bấm nộp"; B "rời rạc" dễ thành pain chứa feature (thiếu một công cụ gộp) |
| Phạm vi actor       | Vỹ, Linh: học viên khóa AI Thực chiến · Dũng: học viên các khóa thực hành nói chung                                      | **Học viên khóa AI Thực chiến**                                                                                                         | Người phỏng vấn và người thử prototype đều ở trong lớp                                                                |
| JTBD                | Vỹ: biết bài đủ tốt để nộp chưa · Dũng: xác nhận phần nào còn thiếu theo tiêu chí · Linh: nhận phản hồi cụ thể, kịp thời | **"Biết bài đã đủ tốt để nộp chưa"**                                                                                                    | Hai cách còn lại gần với mô tả việc solution làm; job phải còn tồn tại khi bỏ feature                                 |
| Tín hiệu bác bỏ     | Vỹ: sát hạn, đã dùng AI trong lúc làm, chỉ cần pass · Dũng: đã có test tự động · Linh: quy trình nộp/chấm khác           | **Gộp cả ba**                                                                                                                           | Mỗi nháp góp một cách giả thuyết có thể sai                                                                           |

### 2.1 Solution — Gỡ solution khỏi hình thức cụ thể

**Solution directive:**

Khi học viên bấm **Nộp bài** cho một bài lab, checkpoint hoặc submission của build phase, AI Tutor ở cột bên cạnh dùng bài làm (code/notebook, báo cáo, giải thích kiến trúc), đề bài và rubric của giảng viên để: chấm sơ bộ theo từng tiêu chí, đánh dấu chỗ chưa đạt ngay trong bài, gợi ý cách sửa từng chỗ. Học viên chọn **Sửa và nộp lại** hoặc **Giữ bản đã nộp** để TA chấm chính thức.

**Phần đang mô tả giao diện / công nghệ:** nút "Nộp bài", cột AI Tutor, "AI chấm sơ bộ", đánh dấu trong bài, hai nút lựa chọn.

**Capability trung tính:** Giúp học viên **biết bài của mình đã đáp ứng kỳ vọng của người chấm hay chưa, và còn thiếu ở đâu**, vào lúc họ vẫn còn có thể sửa.

**Cách triển khai được giao không phải cách duy nhất:** thời điểm có thể là _trong lúc làm_ thay vì _lúc bấm nộp_; nguồn nhận định có thể là _người_ (TA, bạn cùng lớp, bài mẫu) thay vì AI; cách làm có thể là _làm rõ đề/rubric từ đầu_ thay vì _chấm sau khi làm xong_.

### 2.2 Change — Chuỗi thay đổi được kỳ vọng

**Solution → Học viên biết bài thiếu gì → Học viên tin và chịu sửa trước khi chốt → Bài đạt ngay lần TA chấm đầu (Outcome)**

1. **Biết:** học viên nhận ra tiêu chí nào chưa đạt và chỗ nào cần sửa — điều hiện tại (giả định) họ chỉ biết khi TA trả bài.
2. **Làm:** học viên dừng lại sửa trước khi chốt bản nộp, thay vì nộp ngay khi "code chạy được, đủ mục chính".
3. **Kết quả:** bài đạt nhiều tiêu chí hơn ở lần chấm đầu, ít phải bổ sung; TA bớt chấm các lỗi cơ bản lặp lại.

- **Output** (nhóm tạo ra được): điểm sơ bộ theo tiêu chí, vị trí cần sửa, gợi ý sửa.
- **Outcome** (nhóm chỉ ảnh hưởng được): học viên thực sự sửa bài; bài đạt ở lần chấm đầu; build phase không bị gãy nhịp.

**Mắt xích yếu nhất:** thay đổi số 2. Nếu học viên không còn thời gian, không tin nhận định, hoặc không quan tâm điểm chi tiết, họ sẽ bấm "Giữ bản đã nộp" — output có, outcome không.

### 2.3 Actor — Các nhóm người có liên quan

| Actor                               | Họ đang làm gì?                                     | Pain hoặc hậu quả có thể có                                    | Họ hưởng lợi thế nào?                                 |
| ----------------------------------- | --------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------- |
| Học viên                            | Làm bài lab/checkpoint, tự quyết khi nào nộp        | Không chắc bài đạt; mất điểm, phải bổ sung, trễ build phase    | Nộp yên tâm hơn, ít làm lại                           |
| TA                                  | Chấm bài theo rubric, trả lời câu hỏi về đề         | Chấm lại các lỗi lặp; bị hỏi dồn sát hạn; chấm trễ             | Bớt lỗi cơ bản, bớt câu hỏi lặp                       |
| Giảng viên (người viết đề & rubric) | Thiết kế đề và tiêu chí chấm                        | Rubric định tính bị hiểu nhiều kiểu → chất lượng bài không đều | Bài nộp bám kỳ vọng hơn; nhìn ra tiêu chí bị hiểu sai |
| Bạn cùng lớp / cùng nhóm            | Bị hỏi "bài bạn làm thế nào", so bài                | Mất thời gian; có thể hiểu sai rubric; rủi ro chép bài         | Gián tiếp, ít bị hỏi hơn                              |
| Quản trị khóa học                   | Theo dõi deadline, tiến độ và chất lượng submission | Nhiều bài phải nộp lại/bổ sung, tiến độ build phase bị kéo dài | Tiến độ lớp đều hơn                                   |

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

_Kiểm tra:_ job này vẫn tồn tại nếu bỏ AI Tutor khỏi bối cảnh.

### 2.5 Pain — Các cách giải thích cạnh tranh

**Pain Hypothesis A — không biết bài đang ở mức nào:** Khi **sắp nộp một bài lab hoặc checkpoint có tiêu chí định tính**, **học viên** gặp khó khăn trong việc **chốt một bản nộp sẽ qua** vì **không biết bài mình đang ở mức nào so với kỳ vọng của người chấm (đề/rubric hiểu được nhiều kiểu, tự soát bài của mình thì dễ "mù lỗi")**, dẫn đến **mất điểm hoặc phải bổ sung ở các tiêu chí phụ, và phát hiện muộn khi đã sang mốc tiếp theo**.

**Pain Hypothesis B — biết thiếu nhưng không còn thời gian sửa:** Khi **sắp nộp một bài lab hoặc checkpoint**, **học viên** gặp khó khăn trong việc **chốt một bản nộp tốt** vì **kẹt debug và chạy thực nghiệm nên làm xong sát hạn, không còn thời gian hay năng lượng để sửa dù biết bài còn thiếu**, dẫn đến **nộp bản "tạm đạt" và chấp nhận mất điểm**.

_Hệ quả nếu B đúng:_ nút thắt nằm ở quản lý thời gian làm bài, không nằm ở việc thiếu nhận định lúc bấm nộp — chấm sơ bộ lúc nộp sẽ bị bỏ qua.

**Các giải thích khác được ghi nhận (chưa điều tra trước):**

- **C — động lực thấp:** học viên chỉ cần vượt ngưỡng pass, không tối ưu theo từng tiêu chí.
- **D — đã tự giải quyết:** học viên đã dùng AI trong IDE/ChatGPT/Claude để soát theo rubric ngay trong lúc làm, hoặc bài đã có test tự động báo đạt/không đạt, nên lúc bấm nộp không còn là điểm vướng.
- **E — không tin phản hồi:** học viên có nguồn góp ý (bạn, TA, AI bên ngoài) nhưng không biết nguồn nào đáng tin — bạn có thể hiểu sai rubric, TA phản hồi muộn, AI khẳng định chắc chắn mà không có căn cứ — nên vẫn không dám quyết định sửa.

- **F — chưa làm chủ bài mình nộp** _(bổ sung sau phỏng vấn P1)_: bài đã có test tự động cho điểm, nhưng học viên — nhất là khi để AI làm phần lớn — không nắm tổng quan bài lab và không chắc phần được làm giúp có đúng, có thật hay không, nên vẫn băn khoăn khi nộp.
- **G — lo về quy cách nộp, không lo về nội dung** _(bổ sung sau phỏng vấn P2)_: trước khi nộp, học viên băn khoăn tên repo, cấu trúc folder, các trường thông tin đã đúng yêu cầu chưa, và dùng AI bên ngoài đọc đề + file hướng dẫn nộp để rà.

**Giả thuyết nhóm chọn để điều tra trước:** **A**

**Lý do chọn:** A là nền mà solution directive đang đứng trên — nếu A sai thì toàn bộ feature mất lý do tồn tại, nên cần kiểm tra trước. B và D được đưa vào Big 3 ở Chặng 2 làm câu hỏi "đáng sợ" vì chúng có thể khiến nhóm đổi hướng.

### 2.6 Evidence — Điều cần tìm trước khi viết câu hỏi

| Cần kiểm tra                                | Evidence làm nhóm tin hơn                                                                                                              | Evidence làm nhóm nghi ngờ hoặc bác bỏ                                                                      |
| ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| Situation có thật                           | Kể được một bài cụ thể trong 7 ngày, chỉ ra đúng tiêu chí/phần khiến họ không chắc                                                     | Không nhớ ra bài nào; "bài nào mình cũng chắc"                                                              |
| Pain có ý nghĩa                             | Đã từng mất điểm, phải bổ sung hoặc trượt checkpoint vì hiểu lệch đề / sót tiêu chí dù bài chạy được; kể có cảm xúc rõ                 | "Qua là được"; không nhớ lần nào bị trừ điểm vì việc này                                                    |
| Workaround tồn tại                          | Đã tự dò rubric, hỏi bạn/TA/kênh lớp, copy đề + bài sang AI bên ngoài nhờ chấm thử; mô tả được tốn bao nhiêu bước, bao nhiêu thời gian | Không làm gì, nộp luôn; workaround hiện tại đã đủ tốt; hoặc test tự động đã báo đạt/không đạt rõ ràng (→ D) |
| Consequence tồn tại                         | Bị trừ điểm, phải làm lại, lỗi kéo sang mốc build phase sau                                                                            | Không có hậu quả đáng kể; feedback muộn cũng không ảnh hưởng                                                |
| Pattern có lặp                              | Xảy ra ở nhiều bài gần đây, nhất là bài có tiêu chí định tính                                                                          | Chỉ một lần, do một bài đặc biệt                                                                            |
| (Kiểm tra B) Thời gian còn lại khi xong bài | Ở bài gần nhất xong trước hạn vài giờ, còn kịp sửa                                                                                     | Lần gần nhất xong sát hạn vài phút, không thể sửa thêm                                                      |
| (Kiểm tra E) Độ tin vào nguồn góp ý         | Kể được lần đã nhận góp ý cụ thể và thật sự sửa bài theo đó                                                                            | Có góp ý nhưng bỏ qua vì không tin, hoặc góp ý mâu thuẫn nhau                                               |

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

| Hướng giải quyết có thể có                                                                                                     | AI / Không sử dụng AI |
| ------------------------------------------------------------------------------------------------------------------------------ | --------------------- |
| 1. AI chấm sơ bộ theo rubric lúc bấm nộp (directive gốc)                                                                       | AI                    |
| 2. Checklist tự kiểm tra viết lại từ rubric thành câu hỏi có/không, hiện ngay trước nút nộp, học viên tự tick từng mục         | Không sử dụng AI      |
| 3. Bài mẫu "đạt" và "chưa đạt" kèm chú thích cho các tiêu chí định tính                                                        | Không sử dụng AI      |
| 4. Khung giờ TA trả lời câu hỏi về đề trước hạn nộp / FAQ các lỗi hay gặp từ đợt trước                                         | Không sử dụng AI      |
| 5. Trợ lý AI soát theo rubric ngay trong lúc làm bài (trong IDE/notebook), không đợi lúc nộp                                   | AI                    |
| 6. AI phân tích đề ngay khi mở đề: rút ra yêu cầu ngầm và các chỗ dễ mất điểm thành checklist để bám theo từ đầu               | AI                    |
| 7. Cho nộp bản nháp sớm để hệ thống chạy kiểm tra tự động (cấu trúc file, mục bắt buộc, test case cơ bản) trước bản chính thức | Không sử dụng AI      |

## 3. Conversation Guide phiên bản cuối

> **Trạng thái:** phiên bản 2 — đã sửa sau phỏng vấn P1 (Vỹ). Từng chỗ sửa và lý do ghi ở bảng "Thay đổi so với guide trước phỏng vấn" cuối mục. Sau P2, P3 nhóm bổ sung thêm vào bảng đó.
>
> Phần chuẩn bị riêng của từng người phỏng vấn: [Vỹ](interview/prep/DoHongVy-2A202604107.md) · [Dũng](interview/prep/TaTienDung-2A202603526.md) · [Linh](interview/prep/NguyenThiKhanhLinh-2A202603845.md)

### Big 3 — điều quan trọng nhất cần học

| Điều cần học                                                                                                                                                                                                    | Evidence cần tìm                                                                                                                                                        | Điều gì khiến nhóm xem lại giả thuyết?                                                                                                                |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. **Pain A có thật và có hậu quả không — và họ băn khoăn về điều gì?** Học viên không chắc bài _đạt chưa_ (A), hay không chắc mình _hiểu bài / hiểu phần được làm giúp_ (F)? Việc đó đã gây hậu quả thật chưa? | Bài được chấm thế nào (test/điểm tự động, rubric, TA chấm tay); chỉ ra đúng phần khiến mình băn khoăn; kể được lần bị trừ điểm, phải bổ sung hoặc nhận nhận xét bất ngờ | Bài đã có test tự động trả lời câu "đạt chưa" (→ D); băn khoăn nằm ở việc hiểu bài chứ không ở điểm (→ F); không nhớ lần nào bị trừ điểm (→ pain nhỏ) |
| 2. **Hiện tại họ tự kiểm tra thế nào, và cách đó có đủ không?**                                                                                                                                                 | Các bước cụ thể đã làm trước khi nộp (dò rubric, hỏi bạn/TA, copy sang AI bên ngoài…), tốn bao lâu, sau đó có chắc hơn không; lần đã nhận góp ý mà không làm theo       | Nộp luôn không kiểm tra; đã có cách đủ tốt (AI trong lúc làm, test tự động) (→ D); có góp ý nhưng bỏ qua vì không tin nguồn nào (→ E)                 |
| 3. **(Câu "đáng sợ") Lúc làm xong bài, họ còn thời gian và có chịu sửa không?**                                                                                                                                 | Ở bài gần nhất, xong trước hạn bao lâu; một lần cụ thể đã phát hiện chỗ thiếu trước khi nộp và đã sửa                                                                   | Xong sát hạn vài phút, biết thiếu cũng không sửa được (→ B); chỉ cần qua ngưỡng, không quan tâm điểm từng tiêu chí (→ C)                              |

### Tuyển người

**Tiêu chí tuyển người:** Chúng tôi cần nói chuyện với người **ngoài nhóm** đã **nộp một bài lab, checkpoint hoặc submission build phase của khóa** trong vòng **7** ngày gần đây, và lúc nộp **còn băn khoăn chưa chắc bài đã đúng yêu cầu**.

**Recruitment check** (chỉ để tuyển đúng người, không tính là evidence):

> "Trong 7 ngày qua bạn có nộp bài nào của khóa mà lúc bấm nộp vẫn còn băn khoăn không? Bài nào vậy?"

Nếu không có → cảm ơn và báo giảng viên để đổi cặp.

### Kịch bản phỏng vấn (15 phút)

| Phút  | Phần                    | Nội dung                                                 |
| ----- | ----------------------- | -------------------------------------------------------- |
| 0–1   | Lời mở đầu + xin ghi âm | Xem bên dưới. Chỉ bấm ghi khi người tham gia đồng ý.     |
| 1–2   | Recruitment check       | Xác nhận đúng tiêu chí.                                  |
| 2–6   | Story opener            | Để họ kể, mình chỉ hỏi "rồi sao nữa?".                   |
| 6–13  | Big 3                   | Hỏi theo câu chuyện đang kể, không đọc theo thứ tự cứng. |
| 13–15 | Kết thúc                | Câu hỏi mở cuối, xin liên lạc cho ngày 19, cảm ơn.       |

**Lời mở đầu:**

> "Mình đang tìm hiểu cách các bạn trong khóa làm và nộp bài lab, để hiểu chuyện gì diễn ra ngoài đời. Không có câu trả lời đúng hay sai, mình cũng không giới thiệu sản phẩm gì cả — mình chỉ muốn nghe câu chuyện của bạn."
>
> "Mình xin phép ghi âm để nghe lại cho chính xác, bản ghi chỉ dùng cho bài học và không chia sẻ công khai. **Bạn có đồng ý cho mình ghi âm không?**"

\*Chỉ bấm ghi **sau khi** họ nói đồng ý, rồi xin họ xác nhận lại một câu trong bản ghi. Tránh các cách nói nghe như đang kiểm tra họ, ví dụ "các bạn có thực sự làm bài không".

**Story opener:**

> "Kể mình nghe về **lần gần nhất** bạn nộp một bài mà lúc đó còn băn khoăn — bài nào, và từ lúc làm gần xong tới lúc bấm nộp đã diễn ra như thế nào?"

**Big 3 Questions:**

| Điều cần học                       | Câu hỏi sẽ dùng                                                                                                                                                                                                                                                                                                                                                                                                                       |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1. Băn khoăn + hậu quả             | "Bài đó được chấm thế nào — có test hay điểm tự động không, hay TA chấm?" → "Trong bài đó, phần nào làm bạn băn khoăn nhất? Lúc ấy bạn nghĩ gì về phần đó?" → _(nếu đã có điểm test)_ "Đã có điểm rồi thì phần bạn còn băn khoăn là gì?" → "Sau khi có điểm hoặc nhận xét, phần đó ra sao?" → **bắt buộc hỏi:** "Lần gần nhất bạn bị trừ điểm, phải bổ sung bài, hoặc nhận nhận xét làm bạn bất ngờ là bài nào? Chuyện gì đã xảy ra?" |
| 2. Workaround                      | "Ngay trước khi bấm nộp bài đó, bạn đã làm gì với bài?" → "Riêng việc kiểm tra đó mất bao lâu?" _(tách khỏi tổng thời gian làm bài)_ → "Làm xong bạn thấy chắc hơn chưa? Vì sao?" → "Có lần nào bạn nhận được góp ý mà không làm theo không? Lần đó thế nào?" → _(nếu họ kể có nhờ người/công cụ làm giúp)_ "Phần được làm giúp đó, bạn kiểm tra lại thế nào?"                                                                        |
| 3. Thời gian và việc sửa (đáng sợ) | "Bài hôm đó bạn bấm nộp lúc mấy giờ, hạn lúc mấy giờ?" → "Lần gần nhất bạn phát hiện bài còn thiếu ngay trước khi nộp là khi nào? Lúc đó bạn đã làm gì?" → _(nếu họ kể có bài nộp sát giờ)_ "Bài nào vậy? Sau đó điểm hoặc nhận xét bài đó ra sao?"                                                                                                                                                                                   |

**Kết thúc:**

- "Về chuyện làm và nộp bài, còn điều gì mình chưa hỏi mà bạn thấy quan trọng không?"
- "Ngày 19 nhóm mình có thể nhờ bạn thử một thứ khoảng 15 phút không? Cho mình xin cách liên lạc nhé." _(ghi liên lạc vào notes **ngay lúc đó**; không nói "sau khi bọn mình cải thiện" hay nhắc tới việc nhóm đang làm sản phẩm)_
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

| User đưa ra                                                                                  | Phản xạ     | Cách quay lại evidence                                                                               |
| -------------------------------------------------------------------------------------------- | ----------- | ---------------------------------------------------------------------------------------------------- |
| Lời khen ("ý hay đấy", "có cái đó thì tốt")                                                  | **Deflect** | "Cảm ơn bạn! Quay lại bài hôm đó, lúc ấy bạn đã làm gì?"                                             |
| Câu chung chung / lời hứa tương lai ("thường thì mình nộp trước 4–5 tiếng", "chắc mình sẽ…") | **Anchor**  | "Còn bài hôm đó thì bạn nộp lúc mấy giờ?" / "Lần gần nhất chuyện đó xảy ra là khi nào?"              |
| Ý tưởng hoặc feature request ("mình muốn có một cái trợ lý…", "giá mà có cái chấm thử…")     | **Dig**     | "Nếu có thì nó giúp bạn làm được gì? Lần gần nhất bạn cần điều đó là khi nào, lúc đó bạn đã làm gì?" |

### Cách đặt câu hỏi cần tránh (rút ra từ P1)

- **Hỏi gộp nhiều lựa chọn:** "bạn có nộp lab hay checkpoint hay submission…" → hỏi một ý: "bài gần nhất bạn nộp là bài nào?"
- **Câu có/không:** "bạn có nộp sát giờ không?" → "bạn bấm nộp lúc mấy giờ, hạn lúc mấy giờ?"
- **Đưa sẵn hai đáp án:** "bạn tự đánh giá hay hỏi người xung quanh?" → "sau khi nộp, bạn đã làm gì với bài?"
- **Bỏ qua tín hiệu:** khi họ nhắc tới một lần cụ thể ("có những bài nộp sát giờ quá…") → hỏi ngay "bài nào? rồi sao?" trước khi sang câu khác.

### Từ không được nói trong phỏng vấn

AI, AI Tutor, chấm tự động, chấm sơ bộ, tính năng, app, "cải thiện", "sản phẩm của nhóm", "bạn có muốn…", "nếu có… bạn có dùng không", "bạn thấy ý tưởng này thế nào".

_Ngoại lệ:_ nếu người tham gia **tự nhắc** tới AI hay công cụ họ dùng, mình được hỏi tiếp bằng chính từ của họ ("cái AI bạn vừa nói, lần đó bạn hỏi nó gì?") — nhưng không giới thiệu ý tưởng nào.

### Tự rà soát (Checkpoint 2)

- [x] Không câu nào làm lộ solution (không nhắc AI, chấm thử, tính năng).
- [x] Không câu nào hỏi ý kiến hay dự đoán tương lai; mọi câu neo vào một bài/lần cụ thể.
- [x] Story opener neo vào "lần gần nhất".
- [x] Ba câu hỏi chính nối trực tiếp với Big 3.
- [x] Có câu hỏi có thể làm giả thuyết yếu đi (Big 3 số 3, và "lần nhận góp ý mà không làm theo").
- [x] Interviewee đã qua recruitment check — P1, P2, P3 đều xác nhận ở đầu buổi (xem notes).
- [x] Mỗi thành viên đã biết mình phỏng vấn ai — xem bảng phân công.

### Phân công phỏng vấn

Mỗi người phỏng vấn **một người ngoài nhóm** (hai bên đổi vai, mỗi lượt 15 phút). Nhóm ưu tiên ba hồ sơ khác nhau để có cơ hội gặp evidence trái giả thuyết. Hồ sơ là ưu tiên, không bắt buộc — miễn đúng tiêu chí tuyển.

| Interviewer           | Hồ sơ ưu tiên tìm                                                       | Nhánh giả thuyết lắng nghe kỹ                         | Người tham gia (mã) |
| --------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------- | ------------------- |
| Đỗ Hồng Vỹ            | Người hay làm xong bài sát hạn                                          | B (thời gian) · C (động lực)                          | P1                  |
| Tạ Tiến Dũng          | Người đã dùng công cụ (AI bên ngoài, test, checklist riêng) để soát bài | D (đã tự giải quyết)                                  | P2                  |
| Nguyễn Thị Khánh Linh | Người từng bị trừ điểm / phải bổ sung, hoặc hay hỏi bạn/TA              | A (không biết bài ở mức nào) · E (không tin phản hồi) | P3                  |

Ai cũng hỏi đủ Big 3; "nhánh lắng nghe kỹ" chỉ là chỗ mình đào sâu thêm khi câu chuyện chạm tới.

**Bổ sung sau P1:** P2 và P3 nghe thêm nhánh **F** — người tham gia có băn khoăn về việc _hiểu bài / hiểu phần được làm giúp_ không, hay chỉ về điểm.

### Thay đổi so với guide trước phỏng vấn

| Chỗ sửa                              | Trước                                                                                | Sau                                                                                                            | Vì sao sửa (dựa trên buổi phỏng vấn)                                                                                                                |
| ------------------------------------ | ------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Big 3 số 1 — điều cần học            | Chỉ hỏi học viên có chắc bài "đạt" không (A)                                         | Hỏi thêm bài được chấm thế nào, và băn khoăn là về "đạt chưa" (A) hay "hiểu bài / hiểu phần được làm giúp" (F) | P1: checkpoint đã có test cho điểm, nhưng P1 vẫn băn khoăn vì "không nắm hết được tổng quan" và "chưa chắc… tự tin vào độ AI nó làm" (01:26, 07:10) |
| Big 3 số 1 — hậu quả                 | Câu hậu quả đặt cuối, dễ bị bỏ qua                                                   | Đánh dấu **bắt buộc hỏi**, thêm "nhận xét làm bạn bất ngờ"                                                     | Phỏng vấn P1 không có câu nào về điểm bị trừ hay nhận xét của TA → thiếu evidence về consequence                                                    |
| Big 3 số 2 — thời gian kiểm tra      | "Việc đó mất bao lâu?"                                                               | "Riêng việc kiểm tra đó mất bao lâu?"                                                                          | P1 trả lời 2–3 tiếng nhưng là tổng thời gian làm bài, không tách được thời gian tự kiểm tra (04:32–04:45)                                           |
| Big 3 số 2 — phần được làm giúp      | Không có                                                                             | Thêm câu hỏi kiểm tra lại phần được làm giúp                                                                   | P1 tự mở code/log để kiểm tra phần AI làm vì "mình không tin vào nó" (03:56)                                                                        |
| Big 3 số 3 — thời điểm nộp           | "Bạn làm xong bài đó lúc nào…" (khi hỏi thực tế bị nói thành "có nộp sát giờ không") | "Bấm nộp lúc mấy giờ, hạn lúc mấy giờ?" + hỏi tiếp khi họ nhắc bài nộp sát giờ                                 | Câu có/không nhận về câu trả lời chung "thường thì nộp trước 4–5 tiếng" (02:37); lần nộp sát giờ ở 06:09 chưa được neo vào bài cụ thể               |
| Lời mở đầu                           | Xin ghi âm dạng câu khẳng định                                                       | Tách thành câu hỏi "Bạn có đồng ý cho mình ghi âm không?", chỉ bấm ghi sau khi đồng ý                          | P1: xin phép ghi âm ở dạng "…bạn nhé" và câu mở đầu bị nói thành "có thực sự làm và nộp bài lab thật không" (00:04)                                 |
| Ba phản xạ                           | Ví dụ chung                                                                          | Thêm ví dụ thật từ P1 cho Anchor và Dig                                                                        | Bỏ lỡ Anchor ở 02:37 và Dig ở 07:10 (feature request "một cái trợ lý")                                                                              |
| Mục mới "Cách đặt câu hỏi cần tránh" | Không có                                                                             | 4 lỗi cụ thể và cách hỏi lại                                                                                   | P1: hỏi gộp (00:26), có/không (02:31), đưa sẵn hai đáp án (03:12), bỏ qua tín hiệu (06:09)                                                          |
| Kết thúc + từ không được nói         | Chỉ xin liên lạc                                                                     | Ghi liên lạc ngay; cấm "cải thiện", "sản phẩm của nhóm"                                                        | Câu kết "sau khi bọn mình cải thiện" lộ việc nhóm đang làm sản phẩm; chưa ghi được liên lạc (08:11)                                                 |
| Phân công                            | Chưa có nhánh F                                                                      | P2, P3 nghe thêm nhánh F                                                                                       | Cần kiểm tra xem phát hiện từ P1 có lặp ở người khác không                                                                                          |

## 4. Insight Summary

> **Trạng thái: bản nháp từ notes P1, P2, P3 — cả nhóm cần duyệt lại.** Câu trích của P2 lấy từ transcript **dựng lại bằng AI** (xem AI Support Log), chưa phải nguyên văn; câu trích của P3 lấy từ bản chép lời tự động, giữ nguyên lỗi nhận dạng (ghi chú trong `[ ]`). Ba cuộc phỏng vấn **chưa đủ để kết luận validated**.

### 4.1 Bảng gom insight

| Thành viên                 | Người dùng đã nói hoặc làm gì? (nguyên văn)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Nhóm hiểu điều đó nghĩa là gì?                                                                                                                | Với giả thuyết của nhóm                                                                |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Đỗ Hồng Vỹ (P1)            | Mỗi checkpoint có test cho ra điểm; khi qua hết thì "chỉ nhìn lại cái điểm số tổng quan" (01:26). "mình không nắm hết được tổng quan là mỗi cái checkpoint nó chi tiết như thế nào" (01:26). Hỏi AI "bằng chứng nó nằm ở đâu" rồi tự mở code và log: "mình không dựa vào câu trả lời của nó—tức là mình không tin vào nó" (03:56).                                                                                                                                                                                                                                                                                           | Test tự động đã trả lời câu "đạt chưa". Băn khoăn còn lại là P1 có hiểu bài và hiểu phần AI làm hay không. P1 có góp ý từ AI nhưng không tin. | A: **bác bỏ một phần** (với lab có test tự động) · D, E, F: **ủng hộ**                 |
| Tạ Tiến Dũng (P2)          | ⚠️ *Theo transcript dựng lại, chưa đối chiếu bản ghi:* "Lúc sắp nộp thì mình lại không lo phần nội dung làm bài mà chủ yếu băn khoăn về quy cách nộp thôi. Kiểu mình không biết tên repo mình đặt đã đúng yêu cầu chưa, rồi trong folder đã có đủ hết các thông tin, các file cần thiết chưa, với cả các trường thông tin nó đã hiển thị đúng chuẩn chưa." (01:12). Copy đề bài và file `SUBMISSION` đưa cho AI bên ngoài đọc (01:51). "Thực ra thì mình chưa gặp hậu quả gì cả, tại vì kết quả chấm chi tiết các bài lab cũng không được public ra ngoài. Nên nếu có vướng mắc gì lúc nộp thì cùng lắm chắc chỉ là bị nộp muộn thôi chứ chưa thấy bị trừ điểm gì rõ rệt." (02:29). | P2 lo về quy cách nộp bài, không lo về nội dung so với rubric. P2 còn thời gian kiểm tra trước hạn và chưa thấy hậu quả điểm số.              | A: **không ủng hộ** · B: **không ủng hộ** · D: **ủng hộ** · nhánh mới G (quy cách nộp) |
| Nguyễn Thị Khánh Linh (P3) | "Mình chạy bài Tết [test] có điểm rồi nhưng lúc nộp vẫn chưa yên tâm". "Test cho bài qua những trường hợp được kiểm tra nhưng mình chưa hiểu vì sao nó qua." Hỏi AI chỉ ra code và log của từng checkpoint, rồi "tự mở những chỗ đó xem có thật không" — vì "có lúc nó nói đã làm đủ nhưng giải thích rất chung". Riêng việc kiểm tra mất "Khoảng 25 phút". Nộp "khoảng 19:30 hạn là 23:59". "Là Tết [test] đạt rồi nhưng mình chưa làm chủ bài." | Giống P1: test đã trả lời "đạt chưa"; băn khoăn còn lại là hiểu phần AI làm. P3 không tin giải thích chung của AI và tự kiểm tra bằng code/log. Còn thời gian sửa ở bài này. | A: **không ủng hộ** · B: **không ủng hộ** ở bài này · D, E, F: **ủng hộ** |

### 4.2 Đối chiếu với giả thuyết

- **Lặp lại ở 2 người trở lên:**
  - Cả 3 người đều tự soát bài bằng công cụ AI bên ngoài trước khi nộp (D).
  - P1 và P3 cùng một cách làm: hỏi AI chỉ ra code/log làm bằng chứng, rồi **tự mở code và log** vì không tin câu trả lời của AI (E); cả hai nhờ AI đặt câu hỏi lại để tự kiểm tra độ hiểu.
  - P1 và P3 đều đã có điểm test nhưng vẫn băn khoăn vì **chưa hiểu phần AI làm** (F).
  - Cả 3 người đều chưa kể được lần nào bị trừ điểm hay phải bổ sung bài; P2 và P3 nói chưa có kết quả/nhận xét chi tiết.
- **Có bằng chứng ủng hộ:** D (3/3), E (P1, P3), F (P1, P3). **Không ai nhắc tới:** tiêu chí định tính mơ hồ — lõi của A; C — chỉ cần qua ngưỡng. **B chưa rõ:** ở bài gần nhất, cả 3 đều còn thời gian (P1 "thường" nộp trước 4–5 tiếng, P2 xong trên lớp, P3 nộp 19:30, hạn 23:59); P1 và P3 kể có lần nộp sát hạn, để AI quyết định/sửa rồi nộp luôn, nhưng không neo được vào bài cụ thể.
- **Bất ngờ:** (1) với lab có test tự động, băn khoăn chuyển sang "mình có hiểu và làm chủ phần AI làm không" (F); (2) P2 lo về quy cách nộp chứ không phải nội dung (G, một người); (3) học viên không thấy điểm/nhận xét chi tiết, nên khó cảm nhận hậu quả.
- **Vẫn chỉ là giả định:** hậu quả thật về điểm; với bài **không** có test tự động (báo cáo, build phase) thì pain A có xuất hiện không.
- **Lưu ý về độ tin cậy:** P1 và P3 kể về cùng một bài lab (guardrail, 3 checkpoint) — ☐ nhóm xác nhận đây là hai người khác nhau. Câu trích P2 là bản dựng lại, cần đối chiếu bản ghi.

### 4.3 Insight

1. **Học viên đã tự soát bài bằng công cụ AI bên ngoài trước khi nộp, nhưng không tin hẳn câu trả lời của AI nên vẫn tự kiểm tra lại bằng code và log.** — P1: "mình không dựa vào câu trả lời của nó—tức là mình không tin vào nó, mình muốn tận mắt nhìn xem cái code và những cái log đó nó thực sự tồn tại chưa" (03:56). P3: "có lúc nó nói đã làm đủ nhưng giải thích rất chung. Mình không biết nó đang dựa vào bài thật hay chỉ trả lời cho có."
2. **Với lab có test tự động, học viên không băn khoăn "đạt chưa" mà băn khoăn "mình có hiểu và làm chủ phần AI làm không".** — P1: "nếu dùng con AI làm—thì xong bài lab đấy mình cũng chưa chắc được là mình có tự tin vào độ AI nó làm không" (07:10). P3: "Là Tết [test] đạt rồi nhưng mình chưa làm chủ bài."
3. **Học viên chưa thấy hậu quả về điểm của việc thiếu sót, vì chỉ có điểm test và không nhận được kết quả chấm chi tiết.** — P3: "chưa có nhận xét chi tiết ờ mình chỉ biết điểm tết [test] nên chưa thể nói việc chưa hiểu đó làm mình bi trừ điểm". P2 *(transcript dựng lại)*: "kết quả chấm chi tiết các bài lab cũng không được public ra ngoài" (02:29).

**Giả thuyết của nhóm (Pain A): không được ủng hộ — bị bác bỏ ở dạng ban đầu với lab có test tự động; chưa rõ với bài không có test.** Không ai trong 3 người nhắc tới tiêu chí định tính mơ hồ; P1 và P3 đã có điểm test và băn khoăn vì chuyện khác (F); không ai kể được hậu quả về điểm.

**Ẩn số còn lại (kiểm tiếp ở ngày 19):**

- Học viên có từng mất điểm hay phải bổ sung bài vì thiếu sót không? Họ có biết điều đó không?
- Ở bài không có test tự động (báo cáo, build phase), pain A có xuất hiện không?
- F có lặp ở người làm bài lab khác (không phải bài guardrail) không? G (quy cách nộp) có lặp ở người khác P2 không?
- Lần nộp sát hạn, để AI quyết định/sửa rồi nộp luôn (P1, P3), xảy ra thường đến mức nào, và hậu quả ra sao?

## 5. Reflection

> Mỗi thành viên **tự viết** phần của mình sau khi nghe lại bản ghi — không dùng AI viết thay. Ba câu theo Chặng 4.

### Đỗ Hồng Vỹ · 2A202604107

#### 1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?

Qua buổi phỏng vấn P1, mình nhận ra giả thuyết ban đầu (Pain A — không biết bài đang ở mức nào so với tiêu chí định tính) chưa phản ánh đúng bối cảnh của các bài lab hiện tại và cần được điều chỉnh:

- **Test tự động đã giải quyết câu hỏi "đạt chưa" (làm yếu Pain A, ủng hộ nhánh D):** Ở bài lab P1 vừa làm (01:26–02:30), hệ thống đã có sẵn các checkpoint và bộ test case cho ra điểm rõ ràng. Chỉ cần chạy test là P1 biết ngay chỗ nào sai để sửa và có đủ điểm qua checkpoint hay chưa, chứ không rơi vào trạng thái mù mờ về tiêu chí định tính như giả thuyết ban đầu của nhóm.
- **Nỗi băn khoăn thực sự chuyển sang việc "làm chủ bài nộp" (phát hiện nhánh F và củng cố nhánh E):** Dù đã có điểm test, P1 vẫn thấy khó khăn nhất ở bước tự đánh giá — không phải vì lo thiếu điểm, mà vì không nắm hết chi tiết bài lab và không chắc mình có thực sự hiểu / tin phần do AI làm giúp hay không (01:26, 02:54, 07:10). Vì không tin hoàn toàn vào AI (nhánh E), bạn phải tự nghĩ cách hỏi ngược AI "bằng chứng nằm ở đâu" để mở code/log kiểm tra bằng mắt (03:56), hoặc nhờ AI đặt câu hỏi lại để tự kiểm tra độ hiểu (03:21).
- **Yếu tố thời gian vẫn là nút thắt ở các lần nộp vội (tín hiệu nhánh B) và còn thiếu bằng chứng về hậu quả:** Bình thường P1 làm khá nhanh và nộp trước 4–5 tiếng (02:37), nhưng ở những bài từng bị sát giờ (06:09–06:32), bạn đành phó mặc cho AI tự quyết định rồi bấm nộp luôn dù biết chưa ổn, và sau đó cũng không xem lại hết (06:44). Ngoài ra, vì trong buổi này mình chưa hỏi tới việc bị trừ điểm hay nhận xét của TA nên hậu quả thực tế của việc không hiểu sâu bài làm vẫn là một khoảng trống chưa được kiểm chứng.

#### 2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?

Câu hỏi hiệu quả nhất của mình là câu hỏi ở mốc **01:11**, vì nó khiến bạn ấy kể lại được một tình huống cụ thể và quy trình làm bài thực tế cho bài lab ngày hôm qua.

**Câu hỏi nguyên văn (01:11):**

> "Ờ thế thì bạn cho mình hỏi là bạn có thể kể thêm một chút về vấn đề của cái bài đó, và khi mà bạn làm gần xong ấy, cho tới khi mà bạn bấm nút nộp ấy, thì cách bạn làm trong khoảng thời gian đó là như thế nào?"

**Điều người được phỏng vấn kể ra (01:26 – 02:30):** bạn ấy kể cụ thể về bài lab ngày hôm qua làm về việc xây dựng guardrail cho AI agent (nhằm tăng độ bảo mật và ràng buộc cho câu trả lời của agent). Bạn mô tả từng bước thực tế từ lúc nhận đề đến khi nộp:

- Đọc file README và tài liệu hướng dẫn trước.
- Làm qua từng checkpoint (bài có 3 checkpoint) và chạy các bộ test / test case để xem điểm đã đạt hay vượt mốc chưa.
- Trong quá trình làm, test case nào sai thì chỉ sửa đúng chỗ đó.
- Khi thấy qua đủ các checkpoint rồi thì chỉ nhìn lại điểm số tổng quan rồi nộp, chứ thực chất không nắm hết được chi tiết từng checkpoint.

**Chỗ mình đã dẫn dắt hoặc bỏ lỡ tín hiệu:**

**a. Lỗi hỏi câu có/không và thói quen chung (02:31).** Nghe lại, mình thấy ở mốc 02:31 mình đã hỏi một câu đóng/chung chung về thói quen ("bạn có nộp sát giờ hay không hay là bạn nộp trước đó khoảng bao nhiêu thời gian?"), nên chỉ nhận được câu trả lời chung chung là "Thường thì mình sẽ nộp trước cỡ 4–5 tiếng" mà không có dữ liệu cụ thể cho bài hôm qua. Lần sau mình sẽ hỏi thẳng vào sự việc gần nhất: _"Bài lab hôm qua hạn nộp là mấy giờ, và thực tế bạn bấm nút nộp lúc mấy giờ?"_

**b. Lỗi bỏ lỡ đào sâu tình huống cụ thể và hậu quả (06:09 – 06:55).** Nghe lại, mình thấy ở mốc 06:09 mình đã bỏ qua không hỏi tiếp khi bạn ấy kể có những lần nộp sát giờ phải để AI tự quyết định hộ, cũng như cả buổi mình chưa hỏi lần nào bị trừ điểm hay phải bổ sung bài, nên chỉ nhận được câu trả lời chung chung về cảm giác bị động khi sát giờ ("sát giờ quá rồi mình không biết làm gì hơn nữa"). Lần sau mình sẽ hỏi sâu hơn ngay lúc đó: _"Lần gần nhất bạn phải để AI quyết định hộ là bài nào, hôm đó kết quả chấm ra sao? Bạn có từng bị trừ điểm hay phải làm bổ sung lại bài nào vì nộp vội như vậy chưa?"_

**c. Lưu ý thêm (07:10).** Khi P1 tự đề xuất muốn có "một cái trợ lý" đặt câu hỏi và giải thích lại bài lab, mình đã chuyển sang hỏi về bạn bè ở 07:53 thay vì hỏi tiếp: _"Cụ thể trợ lý đó cần giúp bạn làm được gì, và lần gần nhất bạn thấy cần nó là vào lúc nào?"_

#### 3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?

**Hỏi ai:** Nếu được phỏng vấn lại (hoặc kiểm chứng tiếp ở Ngày 19), mình sẽ ưu tiên chọn đúng 3 đối tượng sau để vá các khoảng trống còn lại từ P1:

- **Học viên vừa nộp một bài không có test tự động** (như bài báo cáo, thiết kế kiến trúc hoặc submission của build phase do TA chấm tay theo rubric định tính) — để kiểm tra xem khi không còn test case báo điểm sẵn, Pain A có thực sự xuất hiện trở lại hay không.
- **Học viên thực sự từng nộp sát hạn hoặc từng bị trừ điểm / phải bổ sung bài** — ở P1 mình gặp một bạn thường nộp trước 4–5 tiếng và chưa khai thác được hậu quả điểm số, nên cần phỏng vấn đúng hồ sơ có trải nghiệm trượt checkpoint / bị trừ điểm để xác thực mức độ nghiêm trọng của pain (cũng như phân biệt giữa Pain A và Pain B).
- **TA trực tiếp chấm bài** (nếu tiếp tục làm fieldwork mở rộng): Vì từ phía học viên (như P2 cũng ghi nhận không thấy điểm chi tiết từng tiêu chí), nếu hỏi thêm TA mình sẽ biết được lỗi lặp lại phổ biến của học viên khi nộp bài thực chất nằm ở đâu (sót tiêu chí rubric, hiểu sai đề, hay lạm dụng AI làm hộ mà không hiểu bài).

**Hỏi gì** (các câu nhóm đã sửa trong Conversation Guide sau buổi của mình):

**a. Đổi câu hỏi có/không thành "bấm nộp lúc mấy giờ, hạn lúc mấy giờ?"** Nhóm sửa câu hỏi về thời gian nộp từ dạng có/không sang hỏi thẳng giờ bấm nộp và giờ deadline vì trong buổi phỏng vấn của mình, ở mốc 02:31 khi hỏi "có nộp sát giờ hay không", P1 chỉ trả lời ước lượng theo thói quen ("thường nộp trước 4–5 tiếng"). Hỏi thẳng hai mốc giờ cụ thể sẽ giúp lấy được hành vi thực tế của bài gần nhất thay vì câu trả lời khái quát.

**b. Thêm câu "bài được chấm thế nào?" và nhánh F.** Nhóm sửa guide bằng cách thêm câu hỏi về cách chấm bài và nhánh F vì trong buổi phỏng vấn của mình (01:26, 02:54, 03:21), P1 dù đã có bộ test case tự động để kiểm tra điểm từng checkpoint, bạn vẫn gặp khó khăn nhất ở việc tự đánh giá và không chắc mình có thực sự hiểu bài hay không (đến mức phải tự nhờ AI đặt câu hỏi ngược lại). Việc hỏi rõ cơ chế chấm bài và đi vào nhánh F giúp bóc tách khoảng trống giữa "đạt điểm test" và "thực sự hiểu bài".

**c. Đưa câu hỏi hậu quả thành bắt buộc hỏi.** Nhóm sửa câu hỏi về hậu quả thành phần bắt buộc vì trong buổi phỏng vấn của mình, cả buổi mình đã thiếu hẳn phần hỏi về việc P1 có từng bị trừ điểm hay phải bổ sung bài không — ngay cả khi bạn ấy kể ở mốc 06:09 rằng từng có những bài sát giờ phải để AI quyết định rồi ấn nộp luôn và sau đó không sửa được gì. Bắt buộc hỏi hậu quả giúp đánh giá đúng mức độ ảnh hưởng thực tế của vấn đề.

### Tạ Tiến Dũng · 2A202603526

#### 1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?

Trước khi phỏng vấn, mình mặc định học viên lo lắng về việc làm sai nội dung kiến thức so với rubric chấm điểm (Pain A). Tuy nhiên qua lời kể của P2 (`01:12`), nỗi lo thực tế lúc chuẩn bị nộp bài lại nằm ở **quy cách nộp (submission compliance)**: sợ đặt sai tên repository, thiếu file trong folder hoặc hiển thị sai các trường thông tin. Ngoài ra, vì điểm chấm chi tiết của các bài lab không được công bố công khai (`02:29`) nên P2 không cảm nhận rõ hậu quả mất điểm, và bạn ấy cũng đã tự xử lý bằng cách copy đề bài kèm file `SUBMISSION` cho AI bên ngoài rà soát trước khi nộp (`01:51`).

#### 2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?

- **Câu hỏi làm tốt (`00:56` và `01:38`):** Câu hỏi về việc băn khoăn gì ngay trước khi bấm nộp và thao tác tự kiểm tra trước khi chốt nộp đã giúp P2 chia sẻ cụ thể hành vi kiểm tra tên repo, folder và cách dùng AI đọc file `SUBMISSION` mà không hề nhắc tới tính năng của nhóm.
- **Chỗ hỏi chưa tới (`00:40` và `01:51`):** Khi P2 trả lời ở mức thói quen chung chung (_"thường làm xong ngay tại lớp"_, _"thường hay copy..."_), mình chưa dùng phản xạ Anchor (_"Ở bài lab gần nhất hôm qua thì sao?"_) để kéo câu chuyện về một sự kiện duy nhất có đầu-cuối; đồng thời mình chưa đào sâu xem sau khi nhờ AI ngoài check file `SUBMISSION` thì còn bước thủ công nào bất tiện hay từng bị AI check sót không.

#### 3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?

- **Hỏi ai:** Phỏng vấn thêm một học viên hay nộp bài sát giờ chót (để kiểm tra nhánh thời gian) hoặc phỏng vấn lại P2 sâu hơn về trải nghiệm ở một bài lab gần nhất có nhiều yêu cầu cấu trúc repo phức tạp.
- **Hỏi gì:** Mở đầu bằng cách neo thẳng vào một bài nộp gần nhất (_"Trong bài lab ngày hôm qua, lúc mở file SUBMISSION lên để chuẩn bị nộp, bạn đã kiểm tra những mục nào trước?"_), sau đó đào sâu vào ma sát của workaround hiện tại (_"Lúc bạn dán đề bài và file SUBMISSION cho AI ngoài kiểm tra, có lần nào AI báo thiếu/sai khiến bạn phải sửa lại hoặc tự dò tay từng folder không?"_).

### Nguyễn Thị Khánh Linh · 2A202603845

1. **Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?** ………
2. **Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?** ………
3. **Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?** ………

## 6. AI Support Log

| Chặng                   | Ai dùng                    | AI đã giúp gì                                                                                                                                                                                                                                 | Điểm sai / hời hợt của AI                                                                                                                                                                                                                             | Nhóm đã tự sửa thế nào                                                                                                                                                                                                |
| ----------------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Chọn case               | Vỹ                         | Claude so sánh 6 case theo ràng buộc của lab, gợi ý Case 1                                                                                                                                                                                    | AI chỉ đọc 6 file lab, chưa đọc slide và các bài học; nhận định "dễ tuyển người đúng tiêu chí" dựa trên giả định, không có dữ liệu; chưa tính khả năng nhiều nhóm cùng chọn Case 1                                                                    | Nhóm tự quyết chọn Case 1 vì cả lớp nộp lab hằng ngày; giả định tuyển người được kiểm chứng khi tuyển được P1 đúng tiêu chí ngay trong buổi                                                                           |
| Chặng 1                 | Vỹ (nhóm duyệt bản hội tụ) | Claude review nháp cá nhân của Vỹ (chỉ ra job đang viết lại solution, pain viết như fact, thiếu Actor/Capability/Parking Lot), viết lại nháp đó theo mẫu, so sánh 3 nháp của nhóm và đề xuất các điểm chốt; nhóm duyệt và dùng làm bản hội tụ | AI viết lại gần như toàn bộ nháp của Vỹ, khiến nháp không còn thể hiện suy luận độc lập; AI đề xuất chốt 4 điểm hội tụ khi chưa có ý kiến của Dũng và Linh; Problem Hypothesis mặc định bài được chấm theo rubric/TA, bỏ qua việc lab có test tự động | Giữ bản nháp viết tay ban đầu trong lịch sử git (commit `2691c1b`); ghi rõ phần AI làm trong log này; giả định về cách chấm được sửa sau phỏng vấn P1 (thêm nhánh F ở mục 2.5)                                        |
| Chặng 2                 | Vỹ                         | Claude soạn Big 3, Conversation Guide phiên bản 1, bảng phân công và phần chuẩn bị riêng cho từng người dựa trên Problem Hypothesis đã chốt; nhóm rà lại câu hỏi dẫn dắt                                                                      | Guide v1 không có câu hỏi "bài được chấm thế nào", nên không lường trước trường hợp đã có test tự động; story opener có cụm "còn băn khoăn" hơi dẫn dắt cảm xúc; guide chưa được chạy thử trước khi phỏng vấn                                         | Sau P1, thêm câu hỏi về cách chấm và đưa câu hậu quả thành bắt buộc (guide v2); cụm "còn băn khoăn" chưa sửa, nhóm theo dõi tiếp ở P2, P3                                                                             |
| Chặng 3                 | Vỹ                         | Claude sắp transcript bản ghi P1 (do Vỹ cung cấp) vào Interview Record, giữ nguyên lời người tham gia kèm mốc thời gian, tách phần diễn giải theo giả thuyết A–E; không thêm chi tiết ngoài transcript                                        | AI không nghe được bản ghi; ghi chép phụ thuộc vào transcript (đã lược tạp âm) nên câu trích dẫn có thể lệch lời gốc                                                                                                                                  | Chỉ dùng đúng nội dung transcript, không thêm chi tiết; mọi câu trích dẫn đều kèm mốc thời gian để đối chiếu với bản ghi; feature request của P1 được tách riêng, không tính là evidence                              |
| Chặng 4                 | Vỹ                         | Claude rà transcript P1 để chỉ ra chỗ hỏi gộp, câu có/không, bỏ lỡ Anchor/Dig, rồi sửa Conversation Guide thành phiên bản 2 và ghi bảng "Thay đổi"; Practice Reflection do từng người tự viết                                                 | AI đề xuất sửa guide chỉ dựa trên 1 cuộc phỏng vấn (P1), dễ khái quát hoá nhánh F từ một người                                                                                                                                                        | Ghi rõ guide là "phiên bản 2 sau P1" và F chỉ là quan sát từ một người, chờ đối chiếu P2, P3; Practice Reflection do Vỹ tự viết, AI chỉ chỉnh trình bày và sửa 2 chỗ lệch transcript (mốc "01:46", cụm "đã pass hết") |
| **Chọn case & Chặng 1** | Dũng                       | Gemini phân tích 6 case theo độ dễ tuyển người PV tại lớp, độ rõ của pain và khả năng dựng prototype Ngày 19; sau đó lên bản nháp cá nhân Chặng 1 theo chuỗi `Solution → Change → Actor → Situation & Job → Pain → Evidence`                  | AI mặc định Pain A (lo lắng lệch rubric nội dung) là nỗi đau chính của học viên, chưa lường trước việc học viên thực tế chỉ lo về quy cách nộp (tên repo, cấu trúc folder, file `SUBMISSION`)                                                         | Dũng dùng bản nháp làm khung tham khảo để đối chiếu với Vỹ khi chốt bản hội tụ nhóm; giữ lại Pain Hypothesis B và nhánh D để kiểm chứng qua phỏng vấn                                                                 |
| **Chặng 2**             | Dũng                       | Gemini rút gọn kịch bản phỏng vấn chung thành bộ câu hỏi bỏ túi riêng cho lượt PV P2 (ưu tiên đào sâu nhánh D về workaround dùng công cụ ngoài soát bài) và liệt kê từ cấm để tránh dẫn dắt                                                   | Kịch bản rút gọn vẫn neo vào "nội dung bài làm" và "điểm nhận xét", chưa có câu hỏi tách bạch giữa băn khoăn về _nội dung_ với _quy cách nộp bài_, cũng chưa xử lý tình huống điểm lab không được public                                              | Dũng trực tiếp đi phỏng vấn P2 không đọc vẹt script; phát hiện thực tế P2 chỉ lo sai tên repo/folder/trường thông tin và đưa phát hiện này vào phần Reflection                                                        |
| **Chặng 3**             | Dũng                       | Gemini dựng lại bản gỡ băng `2A202603526-transcript.md` có mốc thời gian và sắp xếp bảng `2A202603526-notes.md` (tách riêng Facts khỏi Diễn giải đối chiếu Big 3) dựa trên các ý chính từ raw notes buổi phỏng vấn P2 của Dũng                | AI không tự nghe file ghi âm gốc nên phần diễn đạt lời thoại trong transcript được mở rộng từ tóm tắt của Dũng, có thể lệch câu chữ chi tiết so với lời nói gốc                                                                                       | Dũng rà soát lại toàn bộ ý chính trong transcript và trích dẫn nguyên văn (`01:12`, `02:29`) đảm bảo bám sát đúng sự thật P2 đã chia sẻ, đồng thời ghi nhận liên lạc Zalo của P2 cho Ngày 19                          |
| **Chặng 4**             | Dũng                       | Gemini gợi ý cấu trúc trả lời cho 3 câu hỏi mới của phần **Reflection** dựa trên dữ liệu phỏng vấn P2                                                                                                                                         | Nháp Reflection đầu tiên của AI còn nhắc tới các sửa đổi Conversation Guide chưa cập nhật vào file chung và nhắc tới P3 khi chưa có dữ liệu                                                                                                           | Dũng tự rà soát lại cho khớp 100% với trạng thái hiện tại của repo (chỉ đối chiếu trên dữ liệu P1 và P2 hiện có, bỏ đoạn nói về sửa guide chưa thực hiện) và tự hoàn thiện phần Reflection cá nhân                    |
| Chặng 4 (cập nhật đề)   | Vỹ                         | Claude đối chiếu repo với đề Chặng 4 bản cập nhật, soạn bản nháp Insight Summary (mục 4) từ notes P1, P2, thêm nhánh G ở mục 2.5, và xếp lại Reflection của Vỹ theo 3 câu hỏi mới (giữ nguyên văn Vỹ đã viết)                                 | Insight 3 và dòng P2 ban đầu chưa có câu nguyên văn vì notes P2 chưa có quote; AI chỉ đọc notes, không nghe bản ghi P2                                                                                                                                | Dũng đã bổ sung transcript + exact quote P2 (`01:12`, `02:29`) vào notes và Insight Summary; chờ bổ sung P3                                                                                                           |
| Chặng 4 (rà soát cuối) | Vỹ | Claude rà toàn repo theo đề: đổi tên transcript P3 cho đúng chuẩn và thay dòng lời của công cụ chép lời bằng tiêu đề; sắp notes P3 từ transcript P3 (chỉ dùng câu có trong transcript); cập nhật Insight Summary với P3; ghi rõ transcript P2 là bản AI dựng lại; ẩn tên và Zalo của P2 khỏi repo public | AI không nghe được bản ghi P2, P3; notes P3 và phần diễn giải là nháp của AI, chưa phải cách hiểu của Linh | ☐ Linh duyệt notes P3 và điền ngày, thời lượng; ☐ Dũng thay transcript P2 bằng bản chép từ bản ghi; nhóm duyệt Insight Summary |
| Chặng 3–4 | Linh | ☐ *Linh khai báo: công cụ chép lời bản ghi P3 (đầu file transcript gốc có dòng do công cụ AI sinh ra), GitHub Copilot sửa file chuẩn bị phỏng vấn (commit `e54e644`), và các công cụ AI khác nếu có* | | |

> AI không được dùng để tạo interview data, bịa quote hay viết reflection thay cho việc tự nghe lại cuộc phỏng vấn.

## Cấu trúc repo

```
TEAM.md                                   # tên nhóm, họ tên và mã học viên từng người
README.md                                 # 6 phần theo yêu cầu Chặng 4
interview/
├── 2A202604107-notes.md                  # Interview Record — Đỗ Hồng Vỹ (P1)
├── 2A202604107-recording-link.md
├── 2A202604107-transcript.md             # transcript nguyên văn bản ghi P1
├── 2A202603526-notes.md                  # Interview Record — Tạ Tiến Dũng (P2)
├── 2A202603526-recording-link.md
├── 2A202603526-transcript.md
├── 2A202603845-notes.md                  # Interview Record — Nguyễn Thị Khánh Linh (P3)
├── 2A202603845-recording-link.md
├── 2A202603845-transcript.md
└── prep/HoVaTen-MSSV.md                  # phần chuẩn bị riêng của từng người (Chặng 2)
drafts/HoVaTen-MSSV.md                    # nháp cá nhân Chặng 1 (trước khi nhóm hội tụ)
```

## Kiểm tra trước khi nộp (hạn 23:59 ngày 1/12)

- [x] Repo đúng tên `K5-Track1-Day17-DLV`.
- [x] TEAM.md đủ họ tên và mã học viên của cả nhóm.
- [x] README.md đủ sáu phần.
- [x] Mỗi thành viên có file `interview/MãHọcViên-notes.md` của chính lượt mình làm interviewer — Vỹ ✅ · Dũng ✅ · Linh ✅ (nháp, Linh cần duyệt và điền ngày, thời lượng)
- [ ] Bản ghi hoặc recording link của từng người mở được với giảng viên/TA, không công khai — Vỹ ✅ · Dũng ✅ · Linh ✅ (cả 3 tự kiểm tra quyền Drive là "Bị hạn chế")
- [ ] Mỗi bản ghi có file transcript đi kèm (`interview/MãHọcViên-transcript.md`, nguyên văn cả hai bên, không tóm tắt) — Vỹ ✅ · Dũng ☐ (đang là bản AI dựng lại từ ghi chú, cần thay bằng bản chép từ bản ghi) · Linh ✅
- [x] Người được phỏng vấn đã đồng ý cho ghi lại — P1 ✅ · P2 ✅ · P3 ✅
- [x] Conversation Guide không làm lộ solution và đã được sửa sau phỏng vấn (phiên bản 2).
- [ ] Insight Summary có bằng chứng nguyên văn và ghi rõ giả thuyết được ủng hộ / bị bác bỏ / chưa rõ — đủ P1, P2, P3; còn chờ nhóm duyệt và transcript thật của P2
- [ ] Reflection 3 câu mới của từng người — Vỹ ✅ · Dũng ✅ · Linh ☐
- [ ] Mỗi thành viên dán link `https://github.com/Do-Hong-Vy/K5-Track1-Day17-DLV` vào bài **Lab Submission**.
