# Lab Day 17 – Chặng 1: Đặt giả thuyết

## Case 5 – Ghi chú: Gom việc từ ghi chú

### Cập nhật sau 4 cuộc phỏng vấn

---

# 0. Thông tin nhóm và cách làm việc

- **Tên nhóm:** Mua Hài
- **Thành viên:** Nguyễn Xuân Khánh Linh (2A202603801), Đặng Minh Thu (2A202604009)
- **Case:** Case 5 – Ghi chú: Gom việc từ ghi chú
- **Số cuộc phỏng vấn hiện có:** 4

## Cách làm việc nhóm

- Hai thành viên cùng brainstorm, phản biện và thống nhất tất cả các phần.
- Không chia một người làm Problem, người còn lại làm Pain.
- Khi có bất đồng, ghi lại các cách giải thích cạnh tranh và xác định evidence cần tìm.
- Không biến một lời kể cá nhân thành pattern phổ biến.
- Không dùng các tỷ lệ tự ước lượng của người tham gia làm metric đại diện cho toàn bộ người dùng.

---

# 1. SOLUTION – Gỡ solution khỏi hình thức cụ thể

## 1.1. Solution directive

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để:

1. Tìm những câu có dạng việc cần làm.
2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ.
3. Gom thành danh sách việc cần làm, xếp theo hạn.
4. Đặt nhắc việc cho từng mục.

Người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục.

## 1.2. Tách solution thành các thành phần

| Thành phần | Nội dung trong directive |
|---|---|
| Trigger | Mỗi tối, tự chạy |
| Input | Ghi chú dạng chữ, ảnh chụp, tin nhắn thoại trong ngày |
| AI action | Nhận diện câu có dạng việc cần làm; đoán hạn chót nếu có thông tin ngày giờ |
| Output | Danh sách việc cần làm được gom lại, xếp theo hạn và có nhắc việc |
| User control | Người dùng sửa, xoá hoặc bỏ nhắc từng mục |

## 1.3. Capability trung tính – bản cập nhật

> **Giúp người dùng quản lý những việc cần làm đã ghi nhận và quay lại xử lý chúng đúng lúc, thay vì phụ thuộc hoàn toàn vào trí nhớ.**

Capability này không mặc định người dùng cần AI, một app cụ thể hay một cách nhắc việc cụ thể. Nó tập trung vào năng lực cần có: duy trì nhận thức về những việc đã ghi lại và chuyển chúng thành hành động.

### Vì sao cập nhật capability?

Các cuộc phỏng vấn cho thấy việc lưu và tìm lại thông tin không phải lúc nào cũng là điểm nghẽn chính. Một số người tìm được ghi chú nhưng quên rằng họ cần quay lại xem; một người dựa vào notification; một người khác có thể nhớ việc nhưng vẫn trễ do đánh giá thiếu các đầu việc hoặc thời gian thực hiện.

### Điểm chưa chắc chắn

- Người dùng cần được nhắc quay lại xem, hay cần một thói quen review chủ động?
- Họ cần một nơi tập hợp task, hay chỉ cần tín hiệu nhắc phù hợp?
- Việc quên thực hiện có phải pain quan trọng hơn khó tìm lại thông tin?
- Có những trường hợp không hoàn thành vì nguyên nhân khác như thiếu thời gian, thiếu kiến thức hoặc ước lượng sai hay không?

---

# 2. CHANGE – Làm rõ chuỗi thay đổi được kỳ vọng

## 2.1. Change chain

**Ghi chú / thông tin có thể chứa việc cần làm được tạo ra**\ → **Các nội dung có dạng task được nhận diện**\ → **Các task được tập hợp và gắn thông tin thời hạn nếu có căn cứ**\ → **Người dùng nhìn thấy hoặc được nhắc về task vào thời điểm phù hợp**\ → **Người dùng quay lại xem, xác nhận, ưu tiên và thực hiện task**\ → **Giảm nguy cơ quên hoặc bỏ sót các việc đã ghi**

## 2.2. Phân biệt output, hành vi và outcome

| Mắt xích | Thay đổi được kỳ vọng | Phân loại |
|---|---|---|
| 1 | Nội dung dạng việc cần làm được nhận diện từ ghi chú | Output của solution |
| 2 | Các việc được gom thành danh sách; hạn được đề xuất khi ghi chú có thông tin phù hợp | Output của solution |
| 3 | Người dùng nhìn thấy các việc đã ghi và có tín hiệu quay lại xem | Thay đổi về thông tin / nhận thức |
| 4 | Người dùng xác nhận, điều chỉnh, ưu tiên và thực hiện task | Thay đổi hành vi – không được đảm bảo |
| 5 | Ít việc bị quên hoặc bỏ sót hơn; công việc được xử lý đúng thời điểm hơn | Desired outcome – solution chỉ có thể ảnh hưởng, không thể đảm bảo |

## 2.3. Các giả định trong change chain cần kiểm tra

1. Người dùng có ghi lại những việc họ muốn thực hiện sau đó.
2. Một phần việc bị quên vì người dùng không có tín hiệu hoặc thói quen phù hợp để quay lại xem.
3. Việc tập hợp task và nhắc đúng lúc có thể giúp người dùng nhớ lại ý định.
4. Người dùng sẽ xem xét và hành động sau khi được nhắc, thay vì bỏ qua thông báo.
5. Các task và deadline có đủ thông tin để được nhận diện chính xác.
6. Nhắc việc không giải quyết được mọi trường hợp trễ hạn; người dùng vẫn có thể thiếu thời gian, kỹ năng hoặc ước lượng sai độ phức tạp.

## 2.4. Phân biệt hai tình huống không hoàn thành task

- **Tình huống A – Quên quay lại xem:** Người dùng đã ghi task nhưng không nhớ đến nó khi cần. Đây là hướng có evidence lặp lại trong nhiều cuộc phỏng vấn.
- **Tình huống B – Nhớ task nhưng vẫn trễ:** Người dùng nhớ công việc nhưng chưa xác định đủ các bước hoặc ước lượng thiếu thời gian. P04 kể một tình huống cụ thể như vậy.

Không nên gộp hai tình huống này thành một nguyên nhân duy nhất.

---

# 3. ACTOR – Xác định các nhóm người liên quan

| Actor / stakeholder | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
|---|---|---|---|
| Người ghi lại việc cần làm – actor chính | Ghi nhanh việc phát sinh trong học tập, công việc hoặc đời sống; sau đó cần nhớ lại và thực hiện | Có thể quên task, khó tìm lại, phải tự tổng hợp hoặc ước lượng thiếu công việc | Duy trì nhận thức về các việc cần làm và xử lý chúng đúng lúc |
| Người giao việc / nhắc việc | Giao hoặc nhờ người dùng thực hiện một công việc | Có thể phải nhắc lại nếu người nhận quên | Công việc được tiếp nhận và xử lý rõ ràng hơn |
| Người phụ thuộc vào kết quả công việc | Chờ người dùng hoàn thành việc có liên quan | Có thể bị ảnh hưởng nếu việc bị bỏ sót hoặc trễ | Nhận được kết quả đúng thời điểm hơn |
| Nền tảng ghi chú / công cụ nhắc việc | Cung cấp nơi lưu trữ, tìm kiếm hoặc thông báo | Dữ liệu và task có thể nằm ở nhiều nơi khác nhau | Có thể tăng giá trị sử dụng nếu hỗ trợ workflow tốt hơn |

## 3.1. Actor nhóm chọn để điều tra trước

**Người trực tiếp ghi lại việc cần làm và sau đó phải nhớ lại, tìm lại hoặc thực hiện việc đó.**

## 3.2. Lý do lựa chọn

- Đây là người trực tiếp thực hiện hành vi ghi lại và quản lý task.
- Đây là người có thể kể lại một sự kiện cụ thể: ghi ở đâu, có đặt nhắc không, sau đó đã làm gì và kết quả ra sao.
- Tiêu chí Case 5 yêu cầu người trong 7 ngày gần đây đã ghi lại một việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn thoại rồi sau đó phải tìm lại.
- Nhóm có thể trực tiếp hỏi về hành vi, workaround và hậu quả thay vì hỏi ý kiến về solution.

## 3.3. Actor chưa ưu tiên

Người giao việc và người phụ thuộc vào kết quả có thể cung cấp góc nhìn bổ sung, nhưng chưa phải đối tượng phỏng vấn chính của case này.

---

# 4. SITUATION & JOB – Người dùng đang cố làm gì trong tình huống nào?

## 4.1. Situation hypothesis

Một việc cần làm có thể phát sinh khi người dùng đang học, làm việc hoặc sinh hoạt. Ví dụ:

- Được giao một task bằng lời nói.
- Nhận được yêu cầu qua tin nhắn.
- Nhớ ra một việc cần làm trong khi đang thực hiện công việc khác.
- Nhìn thấy deadline trong slide hoặc tài liệu.
- Có một dự định cá nhân muốn thực hiện sau.

Người dùng ghi lại để không phải giữ mọi thông tin trong đầu. Sau đó, họ cần nhớ đến việc đó, tìm lại thông tin cần thiết và thực hiện.

**Lưu ý:** Việc ghi task ở nhiều nền tảng, thiếu reminder hoặc ghi chú gây gián đoạn là các khả năng cần kiểm tra, không phải đặc điểm của mọi người dùng.

## 4.2. Mô tả Situation & Job

> Khi một việc cần làm phát sinh trong lúc đang học tập, làm việc hoặc sinh hoạt, người dùng muốn ghi nhận nó để không phải cố nhớ trong đầu, sau đó có thể quay lại và xử lý việc đó khi phù hợp.

## 4.3. JTBD Hypothesis – bản cập nhật

> Khi có một việc cần làm phát sinh trong lúc tôi đang bận với những hoạt động khác, tôi muốn ghi nhận nó và có cách nhớ lại vào thời điểm phù hợp, để có thể thực hiện mà không phải phụ thuộc hoàn toàn vào trí nhớ.

## 4.4. Các khía cạnh cần kiểm tra

- Người dùng ghi task ngay hay trì hoãn vì đang bận?
- Họ có nhớ quay lại xem ghi chú không?
- Điều gì khiến họ nhớ hoặc quên?
- Họ có tìm lại được task nhưng vẫn không thực hiện không?
- Họ có đánh giá đúng khối lượng và thời gian thực hiện không?
- Việc ghi task mới có làm gián đoạn task đang làm không?

---

# 5. PAIN – Các cách giải thích cạnh tranh

Pain là barrier cản actor hoàn thành job và consequence đi kèm; không phải sự vắng mặt của feature.

## 5.1. Bảng phân loại các hướng pain

| Hướng pain | Barrier có thể có | Consequence có thể có | Evidence hiện tại |
|---|---|---|---|
| A. Lack of Follow-through | Không có tín hiệu hoặc thói quen phù hợp để quay lại xem task đã ghi | Quên, bỏ sót hoặc thực hiện muộn | Có dấu hiệu lặp lại ở cả 4 cuộc phỏng vấn |
| B. Information Fragmentation / Retrieval Friction | Task nằm ở nhiều nền tảng hoặc ghi chú thiếu cấu trúc | Mất thời gian tìm kiếm, phải mở nhiều nơi hoặc bỏ cuộc tìm kiếm | Rõ ở một số người, nhưng không phải pain chính của tất cả |
| C. Capture Friction / Context Switching | Phải dừng việc đang làm để ghi một task mới | Mất luồng suy nghĩ hoặc quên task đang làm | Một câu chuyện cụ thể từ Interview 2 |
| D. Planning & Estimation | Task chưa được phân rã đầy đủ hoặc thời gian thực hiện bị ước lượng thiếu | Trễ hạn dù vẫn nhớ task | Một câu chuyện cụ thể từ P04 |
| E. Prioritization | Khó xác định task nào cần làm trước | Có thể xử lý sai thứ tự hoặc bỏ lỡ việc quan trọng | Chưa có evidence đủ rõ để coi là pain chính |

## 5.2. Pain Hypothesis A – Lack of Follow-through

> Khi người dùng ghi lại một việc cần làm để thực hiện sau nhưng không có tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những việc đã lưu khi có nhiều hoạt động khác phát sinh, dẫn đến bỏ sót hoặc thực hiện muộn.

**Điều phải đúng để A đứng vững:**

1. Người dùng thực sự ghi task để thực hiện sau.
2. Sau khi ghi, họ dựa vào trí nhớ hoặc không có cách quay lại xem ổn định.
3. Họ có thể kể một tình huống cụ thể quên task đã ghi.
4. Việc quên dẫn đến hậu quả như bỏ sót, học gấp, trễ việc hoặc phải nhờ người khác nhắc.

**Evidence trái chiều / cần phân biệt:**

- P04 nói những task nằm trên nền tảng có notification thường được nhớ và thực hiện.
- Khi P04 nhớ rõ task và deadline, phần lớn trường hợp không bị miss; một số lần trễ do task chưa được mô tả đủ hoặc ước lượng thời gian sai.
- Vì vậy, không nên kết luận mọi trường hợp không hoàn thành đều do thiếu reminder.

## 5.3. Pain Hypothesis B – Information Fragmentation / Retrieval Friction

> Khi người dùng lưu việc cần làm ở nhiều nền tảng hoặc trong các ghi chú thiếu cấu trúc, họ có thể khó nhớ task được lưu ở đâu và phải tìm qua nhiều nơi, dẫn đến mất thời gian hoặc không truy xuất được thông tin cần thiết khi muốn thực hiện.

**Điều phải đúng để B đứng vững:**

1. Người dùng thực sự lưu task ở nhiều nơi hoặc khó xác định nơi lưu.
2. Họ phải thực hiện nhiều bước để tìm lại.
3. Việc tìm kiếm gây tốn công hoặc khiến họ không tiếp tục tìm.
4. Khó khăn này ảnh hưởng đến việc thực hiện task.

**Evidence trái chiều / cần phân biệt:**

- Interview 3 nói khó khăn chính là quên luôn việc đã ghi, không phải không biết cách tìm.
- P04 xác nhận sử dụng nhiều nền tảng nhưng chưa kể rõ một lần cụ thể mất thời gian tìm lại task giữa các nền tảng.
- Dùng nhiều nền tảng tự nó chưa đủ chứng minh có pain.

## 5.4. Pain Hypothesis C – Capture Friction / Context Switching

> Khi người dùng đang thực hiện một công việc nhưng chợt nhớ ra việc khác cần làm, họ có thể phải ngắt luồng công việc hiện tại để mở công cụ và ghi lại việc mới, dẫn đến mất tập trung hoặc quên việc đang làm dở.

**Evidence hiện tại:** Interview 2 kể rằng khi đang làm việc A, việc mở Notes để ghi B có thể làm mất luồng suy nghĩ và khiến họ quên việc cũ.

**Giới hạn:** Mới có một câu chuyện cụ thể; cần phỏng vấn thêm để biết tình huống này có lặp lại ở người khác không.

## 5.5. Pain Hypothesis D – Planning & Estimation

> Khi người dùng ghi lại một công việc nhưng chưa xác định đầy đủ các bước cần thực hiện hoặc đánh giá thiếu độ phức tạp, họ có thể ước lượng thiếu thời gian, dẫn đến trễ deadline dù vẫn nhớ công việc cần làm.

**Evidence hiện tại:** P04 kể về task dựng structure cho view page. Ban đầu dự kiến chỉ thuê VPS, nhưng khi thực hiện phát sinh việc upload image và kiểm tra dung lượng, khiến công việc kéo dài thêm khoảng 2–3 tiếng.

**Giới hạn:** Đây là một cách giải thích khác cho việc trễ deadline, chưa đủ để khái quát thành pattern.

## 5.6. So sánh các giả thuyết

| Tiêu chí | A – Follow-through | B – Fragmentation | C – Capture friction | D – Planning & estimation |
|---|---|---|---|---|
| Điểm nghẽn | Sau khi ghi, trước khi thực hiện | Khi tìm và tập hợp task | Ngay lúc task mới phát sinh | Khi xác định phạm vi và thời gian |
| Hành vi cần tìm | Không đặt nhắc, không xem lại, quên task | Mở nhiều app, tìm kiếm, tổng hợp | Dừng việc hiện tại để ghi việc mới | Ước lượng thiếu bước hoặc thời gian |
| Consequence | Quên, bỏ sót, học gấp, trễ | Mất thời gian, không tìm được task | Mất luồng suy nghĩ, quên việc cũ | Trễ hạn dù vẫn nhớ task |
| Evidence hiện tại | Lặp lại ở nhiều người | Khác biệt giữa người dùng | Một trường hợp cụ thể | Một trường hợp cụ thể |
| Vai trò trong nghiên cứu | Ưu tiên điều tra | Giả thuyết cạnh tranh | Hướng khám phá phụ | Hướng khám phá phụ |

**Giả thuyết ưu tiên điều tra:** A – Lack of Follow-through.

**Giả thuyết cạnh tranh chính:** B – Information Fragmentation / Retrieval Friction.

C và D được giữ lại như các hướng giải thích bổ sung, không gộp vào A.

---

# 6. EVIDENCE – Đối chiếu 4 cuộc phỏng vấn

## 6.1. Bảng Fact – Interpretation – Hypothesis

### Interview 1

| Fact / lời người tham gia kể | Interpretation của nhóm | Hypothesis liên quan |
|---|---|---|
| Được giao task bằng miệng, ghi vào Notes và hai ngày sau mở app để tìm lại | Người dùng dùng ghi chú làm nơi lưu việc cần thực hiện sau | A |
| Dùng Notes, Zalo và ghi âm / video cho các loại thông tin khác nhau | Thông tin được lưu ở nhiều nơi; việc chọn nơi lưu phụ thuộc bối cảnh | B |
| Có lúc không nhớ task ở đâu và phải tìm cả Notes, Zalo, ghi âm | Việc xác định nguồn lưu có thể gây retrieval friction | B |
| Nói rằng chỉ nhớ / thực hiện theo dự định khoảng 60–70% (tự ước lượng) | Có thể có khoảng cách giữa việc ghi lại và việc thực hiện | A – cần hỏi bằng sự kiện cụ thể |
| Khi nhiều bài học, mệt hoặc stress thì quên task; không đặt reminder | Cạnh tranh từ các hoạt động khác có thể khiến task đã ghi bị quên | A |

**Nguồn:** Transcript Interview 1, đặc biệt các đoạn về workflow, tìm lại, quên task và reminder.

### Interview 2

| Fact / lời người tham gia kể | Interpretation của nhóm | Hypothesis liên quan |
|---|---|---|
| Dùng Notes cho mua sắm và sửa xe; tự ước lượng hoàn thành khoảng 80% | Người dùng có workflow ghi task nhưng vẫn có một phần việc bị quên / trễ theo tự báo cáo | A |
| Hay quên thiết lập Reminder | Việc thiết lập reminder có thể là một bước bổ sung mà người dùng không thực hiện đều | A |
| Ghi chú không có hệ thống nên khó tìm lại | Thiếu cấu trúc có thể làm tăng công sức truy xuất | B |
| Đang làm A, mở Notes ghi B rồi mất luồng suy nghĩ và có thể quên A | Ghi task mới có thể gây context switching | C |
| Thích typing vì voice có thể bị ồn và riêng tư; nói khi gấp hoặc không rảnh tay | Phương thức capture phụ thuộc hoàn cảnh, không có một phương thức phù hợp mọi lúc | C – cần tìm thêm |

**Nguồn:** Transcript Interview 2, đặc biệt các đoạn về reminder, tổ chức ghi chú và context switching.

### Interview 3

| Fact / lời người tham gia kể | Interpretation của nhóm | Hypothesis liên quan |
|---|---|---|
| Dùng Notes và ghim / tự nhắn tin trên Messenger để nhớ việc | Người dùng dùng nhiều cách lưu task | B |
| Có lúc ngại nhờ người khác gửi tin nhắn nhắc, rồi quên luôn việc | Workaround dựa vào người khác không ổn định | A |
| Nói rằng khó khăn chính là quên luôn, không phải tìm lại | Điểm nghẽn có thể xảy ra trước khi người dùng bắt đầu tìm kiếm | A, không nhất thiết là B |
| Khi đọc lại tin nhắn cũ mới nhớ đã ghi task; thường cần ai đó nhắc | Người dùng thiếu tín hiệu đưa task đã lưu trở lại sự chú ý | A |

**Nguồn:** Transcript Interview 3, đặc biệt các đoạn về Messenger, quên task và lời nhắc từ người khác.

### Interview 4 – P04

| Fact / lời người tham gia kể | Interpretation của nhóm | Hypothesis liên quan |
|---|---|---|
| Ghi ở Notes điện thoại, Notepad máy tính và mạng xã hội; không tập trung ở một nền tảng | Hành vi lưu task / dự định có thể phân tán | B – mới là evidence về hành vi phân tán |
| Với nền tảng có notification, người dùng dựa vào thông báo; ở nơi không có thông báo thường quên | Notification có vai trò đưa task trở lại sự chú ý | A |
| Các dự định học thêm có thể bị bỏ lỡ; khi nhớ lại thì phải học gấp | Quên quay lại xem có thể ảnh hưởng đến kế hoạch tự học | A |
| Nếu nhớ rõ task và deadline thì thường không miss; có trường hợp task chưa được mô tả đủ, phát sinh thêm việc và trễ 2–3 tiếng | Không phải mọi lần trễ đều do quên; thiếu phân rã task / ước lượng có thể là nguyên nhân khác | D |
| Dùng Claude để sắp xếp việc theo mức độ quan trọng và quỹ thời gian; task khó vẫn có thể vượt thời gian dự kiến | Ưu tiên và phân bổ thời gian không loại bỏ được sai số về độ phức tạp | D / hướng phụ |

**Giới hạn về tiêu chí tuyển:** Record P04 chưa có một sự kiện cụ thể phải mở lại / tìm lại task đã lưu trong 7 ngày gần đây, nên chưa được tính là đáp ứng đầy đủ tiêu chí tuyển của Case 5.

## 6.2. Evidence tổng hợp theo giả thuyết

| Giả thuyết | Evidence ủng hộ | Evidence trái chiều / giới hạn |
|---|---|---|
| A. Follow-through | I1 quên khi nhiều việc và không đặt reminder; I2 quên set reminder; I3 quên task và cần người khác nhắc; I4 quên những dự định lưu ở nền tảng không có notification | I4 thường thực hiện được task khi nhớ rõ và có notification; I4 đặt việc quan trọng ở nơi có thông báo nên "cái dự định quan trọng sẽ không sao", việc bị quên là dự định tự học; I1–I3 chưa kể hậu quả cụ thể; một số task trễ vì ước lượng sai, không phải quên |
| B. Fragmentation | I1 phải tìm ở nhiều nguồn; I2 ghi chú không có hệ thống; I3 dùng Notes và Messenger; I4 dùng Notes, Notepad và mạng xã hội | I3 nói khó khăn chính là quên, không phải tìm; I4 chưa kể một lần cụ thể tìm task mất thời gian |
| C. Capture friction | I2 kể mất luồng suy nghĩ khi dừng việc A để ghi B | Mới có một người kể rõ, và câu trả lời đến sau câu hỏi gợi ý "bị ngắt mất cái mạch làm việc A"; chưa biết mức độ lặp lại |
| D. Planning & estimation | I4 kể task phát sinh thêm bước và trễ 2–3 tiếng dù nhớ việc | Mới có một câu chuyện cụ thể; chưa biết có phổ biến hay không |

## 6.3. Kết luận evidence ở thời điểm hiện tại

- A có dấu hiệu lặp lại rõ nhất trong bốn record (về tình huống), nhưng mức độ pain chưa rõ: P04 cho thấy việc quan trọng đã có cách xử lý, và chưa ai kể hậu quả cụ thể.
- B tồn tại ở một số người nhưng không phải pain chính của tất cả.
- C và D là những hướng khám phá có giá trị nhưng evidence còn ít.
- Không thể kết luận người dùng nói chung có cùng hành vi hoặc mức độ pain từ bốn cuộc phỏng vấn.

## 6.4. Những câu hỏi cần kiểm tra tiếp

1. Người dùng có thực sự quên task đã ghi, hay họ chủ động không ưu tiên task đó?
2. Khi không có notification, họ có cách review nào khác không?
3. Notification có giúp họ thực hiện task, hay chỉ khiến họ nhìn thấy task?
4. Người dùng có bỏ qua notification hoặc tắt thông báo không?
5. Task bị trễ do quên, do thiếu thời gian, do thiếu kỹ năng hay do ước lượng thiếu phạm vi?
6. Nếu dùng nhiều nền tảng, họ có thật sự mất công tổng hợp không?
7. Ghi chú có làm gián đoạn công việc đang làm ở nhiều người hay chỉ trong một tình huống?

---

# 7. PROBLEM HYPOTHESIS – Giả thuyết vấn đề mang sang Chặng 2

## 7.1. Problem Hypothesis ưu tiên – bản cập nhật

> Khi người dùng ghi lại một việc cần làm để thực hiện sau, nhưng không có tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những việc đã lưu khi các hoạt động khác tiếp tục diễn ra, dẫn đến bỏ sót hoặc thực hiện muộn các dự định và công việc.

## 7.2. Điều gì phải đúng để giả thuyết đứng vững?

1. Người dùng có ghi lại việc cần làm để thực hiện sau.
2. Họ không có cơ chế hoặc thói quen đáng tin cậy để nhớ quay lại xem.
3. Họ có thể kể một tình huống cụ thể quên task đã ghi.
4. Việc quên dẫn đến hậu quả có ý nghĩa với họ, chẳng hạn bỏ lỡ kế hoạch học, phải học gấp, trễ việc hoặc phụ thuộc vào người khác nhắc.
5. Vấn đề xảy ra đủ thường xuyên hoặc đủ quan trọng để người dùng muốn cải thiện.

## 7.3. Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?

1. Người dùng thường xuyên review ghi chú và hiếm khi quên.
2. Họ có notification / reminder hoặc workflow khác hiệu quả.
3. Việc chưa hoàn thành chủ yếu do thiếu thời gian, nguồn lực hoặc độ phức tạp, không phải quên quay lại xem.
4. Người dùng cố ý không thực hiện một số dự định vì chúng không còn quan trọng.
5. Việc quên không gây hậu quả đáng kể hoặc không đủ quan trọng để họ muốn thay đổi.

## 7.4. Giả thuyết cạnh tranh

> Khi người dùng lưu task ở nhiều nền tảng hoặc ghi chú thiếu cấu trúc, họ có thể khó xác định nơi lưu và tìm lại thông tin, dẫn đến mất thời gian hoặc không truy xuất được task khi cần.

## 7.5. Các giả thuyết phụ cần giữ lại

- **Capture Friction:** Ghi task mới có thể làm gián đoạn công việc hiện tại.
- **Planning & Estimation:** Task chưa được phân rã hoặc ước lượng đủ có thể gây trễ dù người dùng nhớ deadline.

---

# 8. SOLUTION PARKING LOT

Các hướng giải quyết có thể có, chưa chọn giải pháp cuối cùng.

| STT | Hướng giải quyết | AI / Không AI | Pain / barrier hướng tới |
|---|---|---|---|
| 1 | Thiết lập một lịch review task định kỳ để người dùng xem lại các việc đã ghi | Không AI | Quên quay lại xem |
| 2 | Tạo reminder thủ công ngay khi ghi task, với thời gian do người dùng chọn | Không AI | Thiếu tín hiệu nhắc |
| 3 | Một inbox tập trung để người dùng tự ghi task từ các nguồn khác nhau | Không AI | Thông tin phân tán |
| 4 | Widget / thao tác chia sẻ nhanh để lưu task mà không phải chuyển đổi nhiều bước | Không AI | Capture friction |
| 5 | Checklist có trường task, deadline, mức ưu tiên và trạng thái hoàn thành | Không AI | Khó quản lý task |
| 6 | AI nhận diện task từ chữ, ảnh và voice; đề xuất deadline để người dùng xác nhận | AI | Khó chuyển ghi chú thành task |
| 7 | AI gợi ý chia task thành các bước nhỏ và ước lượng thời gian, người dùng tự xác nhận | AI | Planning & estimation |

**Giới hạn cần ghi nhớ:** Solution directive được giao đọc ghi chú trong app. Nếu task nằm trong Zalo, Notepad hoặc nền tảng khác, solution chỉ tiếp cận được khi có cơ chế tích hợp / chia sẻ phù hợp và được người dùng cho phép. Không mặc định AI có quyền truy cập mọi nguồn dữ liệu.

---

# 9. CHECKPOINT 1 – REVIEW SAU PHỎNG VẤN

Tiêu chí review:

- Đã lần theo chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence.
- Capability không chứa tên feature hoặc công nghệ cụ thể.
- Đã phân biệt output, thay đổi hành vi và outcome.
- Đã xác định actor chính và lý do chọn.
- JTBD vẫn tồn tại khi bỏ solution khỏi bối cảnh.
- Có ít nhất hai Pain Hypotheses cạnh tranh.
- Evidence Map phân biệt lời người tham gia với diễn giải của nhóm.
- Đã ghi evidence trái chiều và giới hạn của từng interview.
- Đã nêu rõ điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết.
- Solution Parking Lot có ít nhất 5 hướng, trong đó có hướng không dùng AI.
- Hai thành viên cùng thống nhất bản Problem Hypothesis mang sang Chặng 2.

**Việc cần làm tiếp:**

- Ở fieldwork thật, hỏi recruitment check ngay đầu buổi để có một sự kiện cụ thể ghi task rồi tìm lại trong 7 ngày gần đây.
- Tìm thêm evidence phân biệt quên task (A) với trễ do ước lượng (D).
- Tìm câu chuyện tìm task qua nhiều nơi có mô tả công sức cụ thể trước khi coi B là pain.

---

# 10. GHI CHÚ VỀ CHẤT LƯỢNG DỮ LIỆU VÀ AI

- Bốn record là dữ liệu tự báo cáo từ các cuộc phỏng vấn, không phải quan sát độc lập về toàn bộ hành vi.
- Tỷ lệ 60–70% và 80% là ước lượng của người tham gia; không dùng làm metric đại diện.
- Interview 4 (P04) chưa được tính là đáp ứng đầy đủ tiêu chí tuyển vì record chưa có một lần tìm lại task đã ghi.
- Không có quote hoặc sự kiện nào được tạo thêm ngoài nội dung người tham gia kể.
- Các cách diễn giải, pain hypotheses và problem hypothesis là phân tích của nhóm, cần tiếp tục kiểm chứng.
- AI được sử dụng để hỗ trợ tổng hợp, phân loại evidence và gợi ý cách diễn đạt; nhóm tự đối chiếu với record gốc. Chi tiết trong AI Support Log của README.
