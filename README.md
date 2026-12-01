# Nhóm Mua Hài -- Lab Day 17: Product Discovery

## 1. Thông tin nhóm

-   **Tên nhóm:** Mua Hài
-   **Thành viên:** xem [`TEAM.md`](TEAM.md)
-   **Case:** Case 5 -- Ghi chú: Gom việc từ ghi chú

| Interviewer | Lượt phỏng vấn | Notes | Transcript | Bản ghi |
|---|---|---|---|---|
| Nguyễn Xuân Khánh Linh (2A202603801) | Interview 1 (P01), Interview 2 (P02) | [`2A202603801-notes.md`](interview/2A202603801-notes.md) | [`2A202603801-transcript.md`](interview/2A202603801-transcript.md) | [`2A202603801-recording-1.mp3`](interview/2A202603801-recording-1.mp3), [`2A202603801-recording-2.mp3`](interview/2A202603801-recording-2.mp3) |
| Đặng Minh Thu (2A202604009) | Interview 3 (P03), Interview 4 (P04) | [`2A202604009-notes.md`](interview/2A202604009-notes.md) | [`2A202604009-transcript.md`](interview/2A202604009-transcript.md) | [`2A202604009-recording-1.mp3`](interview/2A202604009-recording-1.mp3), [`2A202604009-recording-2.m4a`](interview/2A202604009-recording-2.m4a) |

Tài liệu làm việc chi tiết nằm trong [`docs/`](docs/): Chặng 1, Chặng 2, Problem Hypothesis Brief và Conversation Guide cuối.

## 2. Problem Hypothesis Brief

### Solution directive

AI đọc ghi chú chữ, ảnh chụp và tin nhắn thoại trong ngày; nhận diện
việc cần làm, dự đoán deadline khi có thông tin ngày giờ, gom thành danh
sách và đặt nhắc việc. Người dùng có thể sửa, xoá hoặc bỏ nhắc.

### Capability trung tính

Giúp người dùng quản lý những việc cần làm đã ghi nhận và quay lại xử lý
chúng đúng lúc, thay vì phụ thuộc hoàn toàn vào trí nhớ.

### Situation

Một việc cần làm phát sinh khi người dùng đang học tập, làm việc hoặc
sinh hoạt. Họ ghi lại để không phải giữ mọi thông tin trong đầu, sau đó
cần nhớ đến việc đó, tìm lại thông tin cần thiết và thực hiện.

### JTBD Hypothesis

Khi có một việc cần làm phát sinh trong lúc tôi đang bận với những hoạt
động khác, tôi muốn ghi nhận nó và có cách nhớ lại vào thời điểm phù
hợp, để có thể thực hiện mà không phải phụ thuộc hoàn toàn vào trí nhớ.

### Problem Hypothesis ưu tiên

Khi người dùng ghi lại một việc cần làm để thực hiện sau nhưng không có
tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những việc
đã lưu khi các hoạt động khác tiếp tục diễn ra, dẫn đến bỏ sót hoặc thực
hiện muộn các dự định và công việc.

### Giả thuyết cạnh tranh

-   **Information Fragmentation / Retrieval Friction:** Task nằm ở nhiều
    nền tảng hoặc ghi chú thiếu cấu trúc, khiến người dùng khó nhớ nơi
    lưu và phải tìm qua nhiều nơi.
-   **Capture Friction / Context Switching:** Ghi task mới có thể làm
    gián đoạn công việc đang thực hiện.
-   **Planning & Estimation:** Người dùng có thể nhớ task nhưng trễ vì
    chưa xác định đủ các bước hoặc ước lượng thiếu thời gian.

### Evidence hiện tại

Xem mục 4 -- Insight Summary.

### Solution Parking Lot

1.  Lịch review task định kỳ -- Không AI.
2.  Reminder thủ công với thời gian do người dùng chọn -- Không AI.
3.  Inbox tập trung để tự ghi task từ nhiều nguồn -- Không AI.
4.  Widget / thao tác chia sẻ nhanh -- Không AI.
5.  Checklist có deadline, mức ưu tiên và trạng thái -- Không AI.
6.  AI nhận diện task từ chữ, ảnh và voice, đề xuất deadline để người
    dùng xác nhận -- AI.
7.  AI gợi ý chia task thành bước nhỏ và ước lượng thời gian để người
    dùng xác nhận -- AI.

## 3. Conversation Guide phiên bản cuối

Xem file
[`docs/Conversation_Guide_Final.md`](docs/Conversation_Guide_Final.md).

Conversation Guide có 3 Big:

1. **Follow-through:** Sau khi ghi task, người dùng làm gì để nhớ và thực hiện?
2. **Retrieval & Fragmentation:** Người dùng quản lý và tìm lại task như thế nào?
3. **Capture Friction:** Ghi task mới có làm gián đoạn việc đang thực hiện không?

Có bổ sung probe để phân biệt quên task với trễ task do ước lượng sai
phạm vi / thời gian.

## 4. Insight Summary

Bốn cuộc phỏng vấn là evidence ban đầu, không đủ để kết luận validated. Lời trích trong ngoặc kép là nguyên văn người tham gia, lấy từ transcript trong `interview/`.

| Giả thuyết | Kết quả | Evidence |
|---|---|---|
| **A. Follow-through** -- quên việc đã ghi vì không có tín hiệu nhắc | **Được ủng hộ** (cả 4 người đều kể có lúc quên việc đã ghi) | P03: "Khó khăn ở cái việc quên luôn thôi." · P03: "Cái lúc mình gửi thì mình vẫn nhớ nhưng mà sau đấy nhiều việc quá mình lại quên mất." · P01: "mình học về xong rồi mình mệt quá thì mình chỉ muốn là ăn xong rồi nghỉ ngơi thì lúc đấy là sẽ stress nhưng mà quên mất là có việc phải làm." và "Không đặt lời nhắc." · P02: "anh cũng hay quên không set Reminder. Thế nên thỉnh thoảng nó bị quên những cái việc cần..." · P04: "những bên mà mà kiểu mình mình note ví dụ như trên điện thoại hay gì đó thì phần lớn là mình đều bị quên" và "hầu như là mình sẽ đều dựa vào những cái nơi mà nền tảng có thông báo." |
| **B. Retrieval / Fragmentation** -- khó tìm lại vì lưu nhiều nơi | **Chưa rõ, có evidence trái chiều** | Ủng hộ -- P01: "Mình sẽ không nhớ là nó ở đâu, mình phải tìm cả ba chỗ." · P02: "anh ghi một cách là không có... một hệ thống gì cả." Trái chiều -- P03 nói khó khăn chính là quên, không phải tìm. P04 lưu ở nhiều nơi ("mình không ghi tổng quan à tập trung ở một cái nền tảng nào cả.") nhưng không kể lần nào mất công tìm. |
| **C. Capture friction** -- ghi việc mới làm gián đoạn việc đang làm | **Chưa rõ** (mới 1 người) | P02: "anh đang làm mà anh phải ghi thêm một cái mới, anh lại quên mất cái cũ." |
| **D. Planning & Estimation** -- nhớ việc nhưng vẫn trễ vì ước lượng thiếu | **Chưa rõ** (mới 1 người) | P04: "lúc đấy mình tính thuê VPS thôi mình cũng chưa tính đến trường hợp mà phải kiểu à đẩy image lên xong rồi check xem là nó có tốn dung lượng hay cái gì gì đấy không, dẫn đến là à bị lố thời gian [...] khoảng tầm hai ba tiếng gì đấy" · P04: "cái này mình nghĩ là mình chỉ làm trong vòng khoảng ba bốn tiếng ấy, nhưng mà mấy cái công việc khó thì mình lại phải làm trong khoảng nửa ngày gì đấy" |

**Điều bất ngờ / trái giả thuyết**

-   Lưu task ở nhiều nơi không đồng nghĩa với pain tìm kiếm: P03 và P04 đều dùng nhiều nền tảng nhưng điểm nghẽn họ kể là quên, không phải tìm.
-   Notification có vẻ là yếu tố quyết định việc có quay lại hay không (P04).
-   Workaround dựa vào người khác: P03 nhờ người quen gửi tin nhắn "Gửi hộ, không cần trả lời" và thường cần người khác nhắc mới nhớ.

**Giới hạn**

-   Tiêu chí tuyển chỉ rõ ở Interview 1; Interview 2--4 chưa kể được một lần cụ thể trong 7 ngày gần đây ghi rồi tìm lại task.
-   Tỷ lệ hoàn thành 60--70% (P01) và 80% (P02) là tự ước lượng, không dùng làm metric.

**Hướng đi tiếp:** giữ A làm giả thuyết ưu tiên; ở fieldwork thật tìm thêm câu chuyện cụ thể cho B, C, D và hỏi recruitment check ngay đầu buổi.

## 5. Practice Reflection

### Nguyễn Xuân Khánh Linh

#### 1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?

Trong Interview 1, câu hỏi "Khó khăn như thế nào nhỉ?" giúp người tham
gia làm rõ rằng đôi khi họ không nhớ thông tin được lưu ở đâu và phải
tìm qua Notes, Zalo hoặc ghi âm. Khi được hỏi thêm về việc quên task,
người tham gia kể rằng sau khi ghi deadline, họ có nhiều bài học trên
trường, về nhà mệt và muốn nghỉ ngơi nên quên mất công việc cần làm.

Trong Interview 2, câu hỏi về tình huống đang làm việc A nhưng chợt nhớ
ra việc B và cần ghi chú lại giúp người tham gia kể rằng việc mở Notes
để ghi task mới có thể làm mất luồng suy nghĩ và khiến họ quên công việc
đang làm dở.

Qua hai cuộc phỏng vấn, mình nhận ra vấn đề có thể xuất hiện ở nhiều
giai đoạn: sau khi ghi chú, người dùng có thể quên thực hiện; ngay trong
lúc ghi chú, họ cũng có thể bị gián đoạn công việc hiện tại.

#### 2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?

Trong cả hai cuộc phỏng vấn, mình đã đưa trải nghiệm cá nhân vào câu
hỏi, chẳng hạn kể về việc tự nhắn cho bản thân qua Messenger hoặc sử
dụng Zalo để ghi chú trước khi hỏi người tham gia. Điều này có thể vô
tình gợi ý câu trả lời và ảnh hưởng đến cách họ mô tả workflow.

Mình cũng có lúc hỏi người tham gia ước lượng tỷ lệ công việc hoàn
thành, sau đó diễn giải hoặc gợi ý nguyên nhân thay vì để họ tự kể lại
một tình huống cụ thể. Một số câu hỏi chứa nhiều ý cùng lúc.

Ở những lần phỏng vấn tiếp theo, mình cần để người tham gia tự mô tả
cách ghi chú trước khi đưa ví dụ; hạn chế kể trải nghiệm cá nhân; thay
câu hỏi về tỷ lệ phần trăm bằng câu hỏi về lần gần nhất họ quên hoặc trễ
một công việc; và không tự suy đoán nguyên nhân mà cần hỏi tiếp về diễn
biến thực tế.

#### 3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?

Nhóm bổ sung ba hướng tìm hiểu:

1.  **Follow-through:** Cách người dùng nhớ quay lại xem ghi chú, việc
    có thiết lập reminder hay không và lần gần nhất họ quên một việc đã
    ghi.
2.  **Retrieval & Fragmentation:** Việc lưu thông tin ở nhiều nền tảng,
    cách tìm lại và công sức phải bỏ ra để tổng hợp.
3.  **Capture Friction:** Tình huống đang thực hiện một công việc nhưng
    chợt nhớ ra việc khác cần làm, cách ghi lại và ảnh hưởng đến công
    việc hiện tại.

Những thay đổi này giúp nhóm không chỉ tập trung vào việc tìm kiếm ghi
chú mà còn khám phá những khó khăn xảy ra trước và sau khi người dùng
ghi lại thông tin.

### Đặng Minh Thu

#### 1. Câu hỏi nào đã giúp user kể một tình huống cụ thể?

Trong Interview 3, câu hỏi "Có khi nào bạn gặp khó khăn trong việc tìm
lại ghi chú không?" ban đầu nhận được câu trả lời rằng người tham gia
không gặp khó khăn khi tìm lại. Tuy nhiên, khi được hỏi sâu hơn, họ giải
thích rằng vấn đề thực sự là họ quên luôn việc mình đã ghi chú. Đôi khi
chỉ khi đọc lại tin nhắn cũ, họ mới nhớ ra mình từng lưu một việc cần
làm; họ cũng thường phải nhờ người khác nhắc mới nhớ đến công việc.

Trong Interview 4, câu hỏi "Có lần nào mà bạn nhớ rõ công
việc và deadline nhưng vẫn không thể hoàn thành đúng hạn không? Và
nguyên nhân lúc đó là gì?" giúp người tham gia kể về việc dựng structure
cho view page. Ban đầu, họ chỉ dự tính cần thuê VPS nhưng khi thực hiện
mới phát sinh thêm các bước như upload image và kiểm tra dung lượng.
Công việc bị kéo dài khoảng 2--3 tiếng so với dự kiến.

Qua hai cuộc phỏng vấn, mình nhận ra hai nguyên nhân khác nhau khiến
người dùng không hoàn thành công việc: quên quay lại xem việc đã ghi và
nhớ rõ công việc nhưng vẫn trễ do chưa xác định đầy đủ các bước cần thực
hiện hoặc ước lượng thiếu thời gian.

#### 2. Chỗ nào mình cần làm tốt hơn ở lần phỏng vấn thật?

Trong các cuộc phỏng vấn, mình đôi khi đưa ra nhiều ví dụ hoặc tình
huống cụ thể trước khi người tham gia tự mô tả trải nghiệm. Điều này có
thể khiến người tham gia bị ảnh hưởng bởi cách đặt vấn đề của
interviewer.

Ở một số câu hỏi, mình cũng đưa nhiều tình huống vào cùng một câu, khiến
người tham gia phải xử lý nhiều bối cảnh cùng lúc thay vì tập trung kể
lại một sự kiện cụ thể.

Ở những lần phỏng vấn tiếp theo, mình cần bắt đầu bằng một tình huống
gần đây và để người tham gia tự kể; hạn chế đưa ví dụ hoặc giả định
nguyên nhân trước khi họ trả lời; tách câu hỏi dài thành câu hỏi ngắn;
và khi người tham gia kể một khó khăn, hỏi sâu về hành động, nguyên nhân
và hậu quả.

#### 3. Sau khi phỏng vấn, nhóm đã sửa Conversation Guide ở đâu và vì sao?

Nhóm bổ sung các câu hỏi để phân biệt rõ những nguyên nhân khiến người
dùng không thực hiện được công việc đã ghi:

1.  **Follow-through:** Tìm hiểu người dùng có nhớ quay lại xem ghi chú
    không, điều gì nhắc họ và tại sao họ quên những việc đã lưu.
2.  **Retrieval & Fragmentation:** Tìm hiểu cách người dùng lưu thông
    tin trên nhiều nền tảng, cách tìm lại và liệu việc phân tán thông
    tin có thực sự gây khó khăn hay không.
3.  **Planning & Estimation:** Bổ sung câu hỏi về trường hợp người dùng
    nhớ rõ task và deadline nhưng vẫn không hoàn thành đúng hạn do chưa
    xác định đầy đủ các bước hoặc ước lượng thiếu thời gian.

Nhóm cũng bổ sung câu hỏi có thể tìm evidence trái chiều, chẳng hạn
trường hợp người dùng hoàn thành đúng hạn mà không cần ai nhắc. Những
thay đổi này giúp nhóm tránh mặc định mọi trường hợp quên hoặc trễ công
việc đều xuất phát từ việc thiếu reminder.

## 6. AI Support Log

| Công cụ | Cách sử dụng | Đầu ra | Cách kiểm tra |
|---|---|---|---|
| Gemini | Chuyển bản ghi âm thành văn bản | Transcript phỏng vấn | Đối chiếu với audio; không mặc định transcript hoàn toàn chính xác |
| ChatGPT | Tổng hợp transcript, phân loại Fact / Interpretation / Hypothesis, so sánh interview, phản biện pain hypotheses, cải thiện guide và Reflection | Evidence Map, Problem Hypothesis Brief, Conversation Guide, bản nháp Reflection | Đối chiếu từng insight với transcript gốc; tự chỉnh và quyết định nội dung cuối |
| Claude Code | Sắp xếp cấu trúc repo, sửa tên nhóm, chỉnh cách diễn đạt, gom Insight Summary từ notes | Cấu trúc repo, bản chỉnh sửa văn bản | Nhóm đọc lại toàn bộ thay đổi trước khi nộp |

**Giới hạn:** AI không được dùng để tạo interview data, bịa quote hoặc suy diễn chi tiết người tham gia chưa nói. Nhóm chịu trách nhiệm kiểm tra tính chính xác của transcript, notes, evidence và nội dung nộp.
