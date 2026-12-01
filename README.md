# Nhóm Mua Hài – Lab Day 17: Product Discovery

## 1. Case đã chọn

- **Tên nhóm:** Mua Hài
- **Thành viên:** xem [`TEAM.md`](TEAM.md)
- **Case:** Case 5 – Ghi chú: Gom việc từ ghi chú

| Interviewer | Lượt phỏng vấn | Notes | Transcript | Bản ghi |
|---|---|---|---|---|
| Nguyễn Xuân Khánh Linh (2A202603801) | Interview 1 (P01), Interview 2 (P02) | [`2A202603801-notes.md`](interview/2A202603801-notes.md) | [`2A202603801-transcript-1.md`](interview/2A202603801-transcript-1.md), [`2A202603801-transcript-2.md`](interview/2A202603801-transcript-2.md) | [`2A202603801-recording-1.mp3`](interview/2A202603801-recording-1.mp3), [`2A202603801-recording-2.mp3`](interview/2A202603801-recording-2.mp3) |
| Đặng Minh Thu (2A202604009) | Interview 3 (P03), Interview 4 (P04) | [`2A202604009-notes.md`](interview/2A202604009-notes.md) | [`2A202604009-transcript-1.md`](interview/2A202604009-transcript-1.md), [`2A202604009-transcript-2.md`](interview/2A202604009-transcript-2.md) | [`2A202604009-recording-1.mp3`](interview/2A202604009-recording-1.mp3), [`2A202604009-recording-2.m4a`](interview/2A202604009-recording-2.m4a) |

Tài liệu làm việc chi tiết nằm trong [`docs/`](docs/): Chặng 1, Chặng 2, Problem Hypothesis Brief và Conversation Guide cuối.

## 2. Problem Hypothesis Brief

### Solution directive

AI đọc ghi chú chữ, ảnh chụp và tin nhắn thoại trong ngày; nhận diện việc cần làm, dự đoán deadline khi có thông tin ngày giờ, gom thành danh sách và đặt nhắc việc. Người dùng có thể sửa, xoá hoặc bỏ nhắc.

### Capability trung tính

Giúp người dùng quản lý những việc cần làm đã ghi nhận và quay lại xử lý chúng đúng lúc, thay vì phụ thuộc hoàn toàn vào trí nhớ.

### Situation

Một việc cần làm phát sinh khi người dùng đang học tập, làm việc hoặc sinh hoạt. Họ ghi lại để không phải giữ mọi thông tin trong đầu, sau đó cần nhớ đến việc đó, tìm lại thông tin cần thiết và thực hiện.

### JTBD Hypothesis

Khi có một việc cần làm phát sinh trong lúc tôi đang bận với những hoạt động khác, tôi muốn ghi nhận nó và có cách nhớ lại vào thời điểm phù hợp, để có thể thực hiện mà không phải phụ thuộc hoàn toàn vào trí nhớ.

### Problem Hypothesis ưu tiên

Khi người dùng ghi lại một việc cần làm để thực hiện sau nhưng không có tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những việc đã lưu khi các hoạt động khác tiếp tục diễn ra, dẫn đến bỏ sót hoặc thực hiện muộn các dự định và công việc.

### Giả thuyết cạnh tranh

- **Information Fragmentation / Retrieval Friction:** Task nằm ở nhiều nền tảng hoặc ghi chú thiếu cấu trúc, khiến người dùng khó nhớ nơi lưu và phải tìm qua nhiều nơi.
- **Capture Friction / Context Switching:** Ghi task mới có thể làm gián đoạn công việc đang thực hiện.
- **Planning & Estimation:** Người dùng có thể nhớ task nhưng trễ vì chưa xác định đủ các bước hoặc ước lượng thiếu thời gian.

### Evidence hiện tại

Xem mục 4 – Insight Summary.

### Solution Parking Lot

1. Lịch review task định kỳ – Không AI.
2. Reminder thủ công với thời gian do người dùng chọn – Không AI.
3. Inbox tập trung để tự ghi task từ nhiều nguồn – Không AI.
4. Widget / thao tác chia sẻ nhanh – Không AI.
5. Checklist có deadline, mức ưu tiên và trạng thái – Không AI.
6. AI nhận diện task từ chữ, ảnh và voice, đề xuất deadline để người dùng xác nhận – AI.
7. AI gợi ý chia task thành bước nhỏ và ước lượng thời gian để người dùng xác nhận – AI.

## 3. Conversation Guide

Bản đầy đủ: [`docs/Conversation_Guide_Final.md`](docs/Conversation_Guide_Final.md).

Guide gồm recruitment check, story opener neo vào "lần gần nhất", 3 Big, scary question, probe bank và ba phản xạ Deflect / Anchor / Dig:

1. **Follow-through:** Sau khi ghi task, người dùng làm gì để nhớ và thực hiện?
2. **Retrieval & Fragmentation:** Người dùng quản lý và tìm lại task như thế nào?
3. **Capture Friction:** Ghi task mới có làm gián đoạn việc đang thực hiện không?

**Phiên bản đã dùng cho từng lượt:**

- **P01, P02, P03:** phỏng vấn trước khi guide được chốt. Interviewer chỉ dùng câu recruitment check bản nháp ("trong 7 ngày gần đây… có việc gì cần ghi lại để làm sau") rồi hỏi theo ba hướng Big 3. Chưa dùng story opener "lần gần nhất" và scary question.
- **P04:** dùng guide trong [`docs/Lab_Day_17_Chang_2_Case_5.md`](docs/Lab_Day_17_Chang_2_Case_5.md), bản đã cập nhật sau ba cuộc đầu: có xin phép ghi âm, recruitment check, câu hỏi hậu quả và "lần gần nhất".
- **Bản cuối** ([`docs/Conversation_Guide_Final.md`](docs/Conversation_Guide_Final.md)) là bản nhóm sẽ dùng cho các lượt tiếp theo.

**Chỉnh sau các lượt phỏng vấn:** bỏ câu hỏi tỷ lệ % hoàn thành, thay bằng "lần gần nhất"; interviewer không kể trải nghiệm cá nhân trước; tách câu hỏi nhiều ý; thêm probe phân biệt quên task với nhớ task nhưng trễ do ước lượng thiếu (sau Interview 4); thêm scary question về lần hoàn thành đúng hạn mà không cần ai nhắc.

## 4. Insight Summary

Bốn cuộc phỏng vấn là evidence ban đầu, chưa đủ để kết luận validated. Lời trong ngoặc kép là nguyên văn người tham gia, lấy từ transcript trong `interview/`.

### 4.1. Bảng gom insight

| Thành viên | Người dùng đã nói hoặc làm gì? (nguyên văn) | Nhóm hiểu điều đó nghĩa là gì? | Với giả thuyết của nhóm |
|---|---|---|---|
| Nguyễn Xuân Khánh Linh (P01) | "mình học về xong rồi mình mệt quá thì mình chỉ muốn là ăn xong rồi nghỉ ngơi thì lúc đấy là sẽ stress nhưng mà quên mất là có việc phải làm." · "Không đặt lời nhắc." | Ghi lại rồi nhưng không có gì kéo họ quay lại; quên khi bị cuốn vào việc khác. | Ủng hộ A |
| Nguyễn Xuân Khánh Linh (P01) | "Những lúc mà mình không hài lòng là phải tự nhớ là mình có deadline gì đó và mở ra ghi chú để xem lại." | Người dùng tự nói ra (không bị gợi ý nguyên nhân): điểm không hài lòng là phải tự nhớ để quay lại ghi chú. | Ủng hộ A |
| Nguyễn Xuân Khánh Linh (P01) | "Giống như là mình sẽ không nhớ là nó ở đâu, mình phải tìm cả ba chỗ." | Lưu ở Notes, Zalo, ghi âm nên mất công khoanh vùng khi tìm. *Lưu ý: câu hỏi trước đó đã nêu sẵn khó khăn "tìm lại xem là mình đã note cái đấy ở đâu".* | Ủng hộ B (mức tin cậy thấp hơn) |
| Nguyễn Xuân Khánh Linh (P02) | "anh cũng hay quên không set Reminder. Thế nên thỉnh thoảng nó bị quên những cái việc cần..." | Có công cụ nhắc nhưng không dùng đều; quên vẫn xảy ra. Người dùng tự nói ra. | Ủng hộ A |
| Nguyễn Xuân Khánh Linh (P02) | "anh đang làm mà anh phải ghi thêm một cái mới, anh lại quên mất cái cũ." | Ghi việc mới làm đứt mạch việc đang làm. *Lưu ý: trả lời sau câu hỏi gợi ý "Kiểu ví dụ như là nó bị ngắt mất cái mạch làm việc A chẳng hạn?".* | Ủng hộ C (mới 1 người, mức tin cậy thấp) |
| Đặng Minh Thu (P03) | "Tớ nghĩ là không có việc khó khăn để tìm lại đâu." · "Khó khăn ở cái việc quên luôn thôi." | Tìm lại không phải vấn đề; vấn đề là không nhớ mình từng ghi. | Ủng hộ A, bác bỏ B với người này |
| Đặng Minh Thu (P03) | "hầu hết là sẽ là nó sẽ nhờ ai đấy để nhắc lại." | Lần thành công chủ yếu nhờ người khác nhắc. | Ủng hộ A |
| Đặng Minh Thu (P04) | "những bên mà mà kiểu mình mình note ví dụ như trên điện thoại hay gì đó thì phần lớn là mình đều bị quên" · "hầu như là mình sẽ đều dựa vào những cái nơi mà nền tảng có thông báo." | Có thông báo thì làm, không có thì quên. | Ủng hộ A |
| Đặng Minh Thu (P04) | "những cái dự định mà có thông báo thì mình sẽ không bị miss thì mà cái dự định quan trọng sẽ không sao." | Việc quan trọng được chủ động đặt ở nơi có thông báo nên không bị quên; việc bị quên là dự định ít quan trọng (tự học), hậu quả là "học gấp gáp". | Làm yếu A về mức độ pain |
| Đặng Minh Thu (P04) | "cái này mình nghĩ là mình chỉ làm trong vòng khoảng ba bốn tiếng ấy, nhưng mà mấy cái công việc khó thì mình lại phải làm trong khoảng nửa ngày gì đấy" | Nhớ việc nhưng vẫn trễ vì ước lượng thiếu. | Ủng hộ D (mới 1 người) |

### 4.2. Đối chiếu với giả thuyết

- **Lặp lại ở 2 người trở lên:** quên việc đã ghi khi không có gì nhắc (cả 4 người); không tự đặt reminder (P01, P02); dựa vào tín hiệu nhắc từ bên ngoài – thông báo hoặc người khác (P03, P04); lưu ở nhiều nơi (P01, P03, P04).
- **Có bằng chứng ủng hộ:** A, nhưng chỉ ở phần tình huống (quên việc đã ghi khi không có gì nhắc). **Lẫn lộn:** B (P01, P02 ủng hộ; P03 nói ngược lại). **Mới 1 người nhắc:** C (P02), D (P04).
- **Bằng chứng làm yếu A:** P04 nói việc quan trọng được đặt ở nơi có thông báo nên "sẽ không sao"; việc bị quên là dự định tự học. P01–P03 chưa kể được một hậu quả cụ thể (trễ bao lâu, ảnh hưởng đến ai). Chưa có bằng chứng cho thấy việc quên gây hậu quả đáng kể.
- **Mức tin cậy của bằng chứng:** câu trả lời của P02 về C và B, và của P01 về B, đến sau câu hỏi đã nêu sẵn khó khăn, nên được tính nhẹ hơn câu người dùng tự nói ra. Bằng chứng cho A ở P01 ("phải tự nhớ… mở ra ghi chú để xem lại") và P02 ("hay quên không set Reminder") là lời người dùng tự đưa ra.
- **Bất ngờ:** lưu nhiều nơi không đồng nghĩa với khó tìm – P03 và P04 đều lưu nhiều nơi nhưng điểm nghẽn họ kể là quên. Người dùng tự tạo tín hiệu nhắc bằng cách nhờ người khác: P03 gửi tin nhắn cho bạn với nội dung "Gửi hộ, không cần trả lời".

### 4.3. Insight

1. **Người dùng không quay lại việc đã ghi nếu không có gì nhắc.** P03: "Cái lúc mình gửi thì mình vẫn nhớ nhưng mà sau đấy nhiều việc quá mình lại quên mất đi ấy, không có cái gì để nhắc lại cho mình là ừ có cái việc này hay là có cái việc kia."
2. **Việc được hoàn thành chủ yếu nhờ tín hiệu từ bên ngoài, không phải nhờ tự xem lại ghi chú.** P04: "hầu như là mình sẽ đều dựa vào những cái nơi mà nền tảng có thông báo." P03: "hầu hết là sẽ là nó sẽ nhờ ai đấy để nhắc lại."
3. **Lưu nhiều nơi gây mất công tìm ở một số người, nhưng không phải pain chung.** P01: "mình phải tìm cả ba chỗ." Ngược lại P03: "Tớ nghĩ là không có việc khó khăn để tìm lại đâu."

### 4.4. Kết luận về giả thuyết

| Giả thuyết | Kết quả | Lý do |
|---|---|---|
| A. Follow-through (giả thuyết ưu tiên) | **Được ủng hộ một phần** | Tình huống được ủng hộ: cả 4 người kể có lúc quên việc đã ghi khi không có tín hiệu nhắc. Mức độ pain chưa rõ: P04 nói việc quan trọng "sẽ không sao", chưa ai kể hậu quả cụ thể. Chưa đủ để kết luận validated. |
| B. Retrieval / Fragmentation | **Chưa rõ** | 2 người ủng hộ (đều sau câu hỏi đã nêu sẵn khó khăn), 1 người nói ngược lại, 1 người không kể lần nào mất công tìm. |
| C. Capture friction | **Chưa đủ bằng chứng** | Chỉ P02 kể, và câu trả lời đến sau câu hỏi gợi ý. |
| D. Planning & Estimation | **Chưa đủ bằng chứng** | Chỉ P04 kể. |

### 4.5. Ẩn số còn lại

- Người dùng thật sự quên, hay chủ động không ưu tiên việc đó nữa?
- Thông báo giúp họ làm việc, hay chỉ giúp họ nhìn thấy việc? Có ai bỏ qua hoặc tắt thông báo không?
- Quên dẫn đến hậu quả lớn đến mức nào, và xảy ra thường xuyên ra sao? Việc bị quên có phải chủ yếu là việc ít quan trọng (như P04 kể) không? Lần phỏng vấn sau cần hỏi một lần quên cụ thể và hậu quả của lần đó.
- C và D có lặp lại ở người khác không?
- Giới hạn mẫu: tiêu chí tuyển chỉ rõ ở Interview 1; Interview 2–4 chưa kể được một lần cụ thể trong 7 ngày gần đây ghi rồi tìm lại task. Tỷ lệ 60–70% (P01) và 80% (P02) là tự ước lượng, không dùng làm metric.
- Consent: cả bốn người tham gia đều đồng ý ghi âm, nhưng chỉ bản ghi P04 có lời xin phép; với P01–P03, lời xin phép diễn ra trước khi bật máy.

## 5. Reflection

### Nguyễn Xuân Khánh Linh – 2A202603801

**1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**

Qua hai cuộc phỏng vấn, mình nhận ra vấn đề có thể xuất hiện ở nhiều giai đoạn: sau khi ghi chú, người dùng có thể quên thực hiện; ngay trong lúc ghi chú, họ cũng có thể bị gián đoạn công việc hiện tại.

**2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**

Trong Interview 1, câu hỏi "Khó khăn như thế nào nhỉ?" giúp người tham gia làm rõ rằng đôi khi họ không nhớ thông tin được lưu ở đâu và phải tìm qua Notes, Zalo hoặc ghi âm. Khi được hỏi thêm về việc quên task, người tham gia kể rằng sau khi ghi deadline, họ có nhiều bài học trên trường, về nhà mệt và muốn nghỉ ngơi nên quên mất công việc cần làm.

Trong Interview 2, câu hỏi về tình huống đang làm việc A nhưng chợt nhớ ra việc B và cần ghi chú lại giúp người tham gia kể rằng việc mở Notes để ghi task mới có thể làm mất luồng suy nghĩ và khiến họ quên công việc đang làm dở.

Trong cả hai cuộc phỏng vấn, mình đã đưa trải nghiệm cá nhân vào câu hỏi, chẳng hạn kể về việc tự nhắn cho bản thân qua Messenger hoặc sử dụng Zalo để ghi chú trước khi hỏi người tham gia. Điều này có thể vô tình gợi ý câu trả lời và ảnh hưởng đến cách họ mô tả workflow.

Mình cũng có lúc hỏi người tham gia ước lượng tỷ lệ công việc hoàn thành, sau đó diễn giải hoặc gợi ý nguyên nhân thay vì để họ tự kể lại một tình huống cụ thể. Một số câu hỏi chứa nhiều ý cùng lúc.

**3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**

Ở những lần phỏng vấn tiếp theo, mình cần để người tham gia tự mô tả cách ghi chú trước khi đưa ví dụ; hạn chế kể trải nghiệm cá nhân; thay câu hỏi về tỷ lệ phần trăm bằng câu hỏi về lần gần nhất họ quên hoặc trễ một công việc; và không tự suy đoán nguyên nhân mà cần hỏi tiếp về diễn biến thực tế.

Lần sau mình sẽ hỏi người có thói quen đặt reminder.

### Đặng Minh Thu – 2A202604009

**1. Qua cuộc phỏng vấn, mình nhìn ra điều gì mới về người dùng hoặc về giả thuyết?**

Qua hai cuộc phỏng vấn, mình nhận ra hai nguyên nhân khác nhau khiến người dùng không hoàn thành công việc: quên quay lại xem việc đã ghi và nhớ rõ công việc nhưng vẫn trễ do chưa xác định đầy đủ các bước cần thực hiện hoặc ước lượng thiếu thời gian.

**2. Câu hỏi nào đã giúp người dùng kể một tình huống cụ thể? Chỗ nào mình đã dẫn dắt hoặc bỏ lỡ tín hiệu?**

Trong Interview 3, câu hỏi "Thế có khi nào mà cậu gặp khó khăn trong việc tìm lại cái ghi chú đấy không?" ban đầu nhận được câu trả lời rằng người tham gia không gặp khó khăn khi tìm lại. Tuy nhiên, khi được hỏi sâu hơn, họ giải thích rằng vấn đề thực sự là họ quên luôn việc mình đã ghi chú. Đôi khi chỉ khi đọc lại tin nhắn cũ, họ mới nhớ ra mình từng lưu một việc cần làm; họ cũng thường phải nhờ người khác nhắc mới nhớ đến công việc.

Trong Interview 4, câu hỏi "Có lần nào mà bạn kiểu nhớ rõ công việc và deadline nhưng mà mình vẫn không thể hoàn thành đúng hạn không? Và nguyên nhân lúc đó là gì?" giúp người tham gia kể về việc dựng structure cho view page. Ban đầu, họ chỉ dự tính cần thuê VPS nhưng khi thực hiện mới phát sinh thêm các bước như upload image và kiểm tra dung lượng. Công việc bị kéo dài khoảng 2–3 tiếng so với dự kiến.

Trong các cuộc phỏng vấn, mình đôi khi đưa ra nhiều ví dụ hoặc tình huống cụ thể trước khi người tham gia tự mô tả trải nghiệm. Điều này có thể khiến người tham gia bị ảnh hưởng bởi cách đặt vấn đề của interviewer.

Ở một số câu hỏi, mình cũng đưa nhiều tình huống vào cùng một câu, khiến người tham gia phải xử lý nhiều bối cảnh cùng lúc thay vì tập trung kể lại một sự kiện cụ thể.

**3. Nếu phỏng vấn lại, mình sẽ đổi gì: hỏi ai, hỏi gì?**

Ở những lần phỏng vấn tiếp theo, mình cần bắt đầu bằng một tình huống gần đây và để người tham gia tự kể; hạn chế đưa ví dụ hoặc giả định nguyên nhân trước khi họ trả lời; tách câu hỏi dài thành câu hỏi ngắn; và khi người tham gia kể một khó khăn, hỏi sâu về hành động, nguyên nhân và hậu quả.

Mình cũng sẽ hỏi recruitment check ngay đầu buổi, để chọn đúng người đã từng ghi lại một việc rồi phải tìm lại trong 7 ngày gần đây.

## 6. AI Support Log

| Công cụ | Ai dùng | AI đã giúp gì | Điểm sai / hời hợt | Nhóm đã tự sửa thế nào |
|---|---|---|---|---|
| Gemini | Nguyễn Xuân Khánh Linh | Chuyển 4 bản ghi thành transcript | Một số câu bị đứt hoặc khó hiểu; lẫn lời người xung quanh và mentor ở Interview 1 | Giữ nguyên transcript theo yêu cầu không sửa ý; khi trích quote thì đối chiếu lại với transcript |
| ChatGPT | Nguyễn Xuân Khánh Linh, Đặng Minh Thu | Tổng hợp transcript, phân loại Fact / Interpretation / Hypothesis, phản biện pain hypotheses; viết nháp Problem Hypothesis Brief, Conversation Guide | Ghi nhầm người được phỏng vấn ở Interview 4 là "Minh Thu"; có quote không đúng nguyên văn (P02); ghi Interview 1 "đồng ý ghi âm trong transcript" dù bản ghi không có đoạn này; tóm tắt P02 "ít khi mở lại" ghi âm trong khi P02 nói "chả bao giờ anh xem lại"; để lại nhiều chỗ trống và ghi chú thừa | Đối chiếu từng quote và chi tiết với transcript rồi sửa lại; ẩn danh người tham gia Interview 4 thành P04; xoá chỗ trống và ghi chú thừa |
| Claude Code | Nguyễn Xuân Khánh Linh | Sắp xếp repo theo cấu trúc nộp bài, sửa tên nhóm, tách transcript theo từng bản ghi, đối chiếu quote, gom Insight Summary và xếp Reflection theo ba câu hỏi Chặng 4 | Lúc đầu dựng repo cá nhân theo đề cũ; giữ nguyên nhãn "Minh Thu" cho Interview 4 theo notes cũ cho tới khi nhóm chỉ ra | Nhóm đưa đề mới và đính chính Interview 4; repo được chuyển sang cấu trúc repo nhóm; mỗi thành viên đọc lại Reflection của mình |

**Giới hạn:** AI không được dùng để tạo interview data, bịa quote hoặc suy diễn chi tiết người tham gia chưa nói. Nhóm chịu trách nhiệm kiểm tra tính chính xác của transcript, notes, evidence và nội dung nộp.
