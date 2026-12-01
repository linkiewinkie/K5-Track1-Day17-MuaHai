# Lab Day 17 — Chặng 1: Đặt giả thuyết

**Template làm việc nhóm — Case 5: Ghi chú / Gom việc từ ghi chú**

> **Mục tiêu:** Reverse solution directive thành Problem Hypothesis và JTBD Hypothesis có thể kiểm chứng.
>
> **Lưu ý:** Toàn bộ nội dung ở Chặng 1 là **giả thuyết**, chưa phải sự thật về người dùng. Không viết lại solution thành problem và không cố bảo vệ giả thuyết ban đầu.

---

## 0. Thông tin nhóm

- **Tên nhóm:** [Điền]
- **Thành viên:** [Tên thành viên 1], [Tên thành viên 2]
- **Case:** Case 5 — Ghi chú: Gom việc từ ghi chú
- **Ngày thực hiện:** [Điền]

### Cách làm việc với 2 thành viên

1. **15 phút đầu:** Mỗi người tự suy luận và ghi nháp riêng, chưa dùng AI.
2. **Sau 15 phút:** Hai người lần lượt chia sẻ, so sánh các nhánh suy nghĩ và cùng brainstorm.
3. Khi có bất đồng, ghi lại các cách giải thích cạnh tranh thay vì vội chọn một.
4. Một người có thể ghi chép, người còn lại phản biện; đổi vai ở các phần tiếp theo.
5. Chỉ chốt nội dung sau khi cả hai hiểu và đồng ý với lập luận.

---

## 1. SOLUTION — Gỡ solution khỏi hình thức cụ thể

### 1.1. Solution directive

**Directive của Case 5:**

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để:

1. Tìm những câu có dạng việc cần làm.
2. Đoán hạn chót nếu ghi chú có nhắc ngày giờ.
3. Gom thành danh sách việc cần làm, xếp theo hạn.
4. Đặt nhắc việc cho từng mục.

Người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục.

### 1.2. Gỡ các thành phần solution

| Thành phần trong directive | Mô tả |
| --- | --- |
| Giao diện / công cụ | [Ví dụ: app ghi chú — không mặc định đây là cách duy nhất] |
| Input | [Chữ, ảnh chụp, tin nhắn thoại...] |
| AI action | [Nhận diện việc cần làm, đoán hạn...] |
| Output | [Danh sách việc, thứ tự, nhắc việc...] |
| User control | [Sửa, xoá, bỏ nhắc...] |

### 1.3. Capability trung tính

**Câu hỏi gợi mở:**

- Nếu bỏ AI, app ghi chú, tự động chạy mỗi tối và thông báo, người dùng vẫn cần có khả năng gì?
- Người dùng ghi lại việc cần làm để đạt được điều gì?
- Chỉ lưu và tìm lại thông tin đã đủ chưa, hay còn cần điều gì để thực hiện việc đã ghi?
- Capability có thể diễn đạt mà không nhắc đến tên tính năng, giao diện hoặc công nghệ không?

**Nháp của thành viên 1:**

[Điền suy nghĩ độc lập]

**Nháp của thành viên 2:**

[Điền suy nghĩ độc lập]

**Các điểm giống nhau / khác nhau:**

[Điền]

**Capability trung tính nhóm thống nhất (bản nháp):**

[Viết một câu mô tả năng lực người dùng cần có, không nhắc đến AI hay tính năng cụ thể]

---

## 2. CHANGE — Làm rõ chuỗi thay đổi được kỳ vọng

Không nhảy thẳng từ feature đến outcome. Hãy viết các mắt xích mà nhóm đang ngầm tin sẽ xảy ra.

### 2.1. Chuỗi thay đổi

**Solution → [Thay đổi 1] → [Thay đổi 2] → [Thay đổi 3] → Outcome**

| Mắt xích | Điều gì được kỳ vọng thay đổi? | Đây là output hay outcome? |
| --- | --- | --- |
| Output trực tiếp từ solution | [Điền] | Output |
| Thay đổi trong nhận thức / thông tin | [Điền] | [Điền] |
| Thay đổi trong hành vi | [Điền] | [Điền] |
| Kết quả cuối cùng | [Điền] | Outcome |

### 2.2. Các thay đổi được kỳ vọng

1. [Người dùng sẽ biết / nhìn thấy / hiểu được điều gì khác?]
2. [Người dùng sẽ làm điều gì khác trước đây?]
3. [Trạng thái hoặc kết quả nào được kỳ vọng thay đổi?]

### 2.3. Kiểm tra logic

- Nếu người dùng không thay đổi hành vi, solution có tạo ra outcome không? Vì sao?
- Output nào sản phẩm trực tiếp tạo ra?
- Outcome nào chỉ có thể ảnh hưởng chứ không thể đảm bảo?
- Có mắt xích nào đang được nhóm mặc định nhưng chưa có cơ sở không?

**Điểm còn chưa chắc chắn:**

[Điền]

---

## 3. ACTOR — Xác định các nhóm người liên quan

Người trực tiếp sử dụng tính năng chưa chắc là người chịu pain chính. Hãy xem ai thực hiện công việc, ai trải nghiệm khó khăn, ai chịu hậu quả và ai hưởng lợi.

| Actor / Stakeholder | Họ đang làm gì? | Pain hoặc hậu quả có thể có | Họ hưởng lợi thế nào? |
| --- | --- | --- | --- |
| 1. [Điền] | [Điền] | [Điền] | [Điền] |
| 2. [Điền] | [Điền] | [Điền] | [Điền] |
| 3. [Điền] | [Điền] | [Điền] | [Điền] |
| 4. [Điền nếu có] | [Điền] | [Điền] | [Điền] |

### Actor nhóm chọn để điều tra trước

[Điền actor]

### Vì sao chọn actor này thay vì actor khác?

[Giải thích dựa trên mức độ liên quan đến job / pain và khả năng tiếp cận để phỏng vấn]

### Những actor chưa chọn và lý do

[Điền]

---

## 4. SITUATION & JOB — Người dùng đang cố làm gì trong tình huống nào?

Chọn một khoảnh khắc cụ thể mà actor có thể đã trải qua. Mô tả hoàn cảnh và việc họ đang cố hoàn thành, chưa kết luận pain nằm ở đâu.

### 4.1. Phân tích tình huống

**Tình huống bắt đầu khi:**

[Trigger / bối cảnh cụ thể]

**Người dùng muốn hoàn thành việc gì:**

[Job cần hoàn thành]

**Hiện tại họ đang làm như thế nào:**

[Workflow / công cụ / cách làm hiện tại]

**Điểm bắt đầu gặp vướng mắc (nếu có):**

[Chỉ ghi như giả thuyết, chưa xem là fact]

### 4.2. Mô tả Situation & Job

Dùng cấu trúc:

> Khi [tình huống / trigger], [actor] đang cố [việc cần hoàn thành] bằng cách [cách họ đang làm hiện tại].

**Bản nháp:**

[Điền]

### 4.3. JTBD Hypothesis

Dùng cấu trúc:

> Khi [situation], tôi muốn [progress], để có thể [desired outcome].

**JTBD Hypothesis:**

[Điền]

#### Tự kiểm tra JTBD

- Job có còn tồn tại nếu bỏ AI và feature khỏi bối cảnh không?
- Đây có phải việc người dùng thực sự muốn hoàn thành, hay chỉ là một tính năng họ muốn có?
- Situation đã đủ cụ thể để tìm người có trải nghiệm tương ứng chưa?
- Desired outcome có mô tả kết quả người dùng muốn đạt được không?

---

## 5. PAIN — Viết các cách giải thích cạnh tranh

Pain là barrier cản actor hoàn thành job và consequence đi kèm; không phải sự vắng mặt của feature.

### 5.1. Brainstorm các barrier có thể có

| Barrier có thể có | Vì sao có thể cản trở job? | Điều cần kiểm tra |
| --- | --- | --- |
| [Điền] | [Điền] | [Điền] |
| [Điền] | [Điền] | [Điền] |
| [Điền] | [Điền] | [Điền] |
| [Điền] | [Điền] | [Điền] |
| [Điền] | [Điền] | [Điền] |

### 5.2. Pain Hypothesis A

Dùng cấu trúc:

> Khi [situation], [actor] gặp khó khăn trong việc [job] vì [barrier], dẫn đến [consequence].

**Pain Hypothesis A:**

[Điền]

### 5.3. Pain Hypothesis B — Cách giải thích cạnh tranh

Dùng cùng cấu trúc:

> Khi [situation], [actor] gặp khó khăn trong việc [job] vì [barrier], dẫn đến [consequence].

**Pain Hypothesis B:**

[Điền]

### 5.4. So sánh A và B

| Tiêu chí | Hypothesis A | Hypothesis B |
| --- | --- | --- |
| Barrier chính | [Điền] | [Điền] |
| Consequence | [Điền] | [Điền] |
| Điều phải đúng để giả thuyết đứng vững | [Điền] | [Điền] |
| Evidence có thể phân biệt A và B | [Điền] | [Điền] |

**Giả thuyết nhóm chọn để điều tra trước:** [A / B / Chưa chọn]

**Lý do:** [Điền]

> Không cần chọn giả thuyết nghe hợp lý nhất. Hãy chọn hướng cần được kiểm tra trước và sẵn sàng thay đổi nếu evidence không ủng hộ.

---

## 6. EVIDENCE — Xác định điều cần tìm trước khi viết câu hỏi

Evidence phải đến từ sự kiện, hành vi, workaround và hậu quả đã xảy ra. Một problem statement nghe hợp lý chưa phải evidence.

| Cần kiểm tra | Evidence làm nhóm tin hơn | Evidence làm nhóm nghi ngờ hoặc bác bỏ |
| --- | --- | --- |
| Situation có thật | [Điền] | [Điền] |
| Pain có ý nghĩa | [Điền] | [Điền] |
| Workaround tồn tại | [Điền] | [Điền] |
| Consequence tồn tại | [Điền] | [Điền] |
| Pattern có lặp lại | [Điền] | [Điền] |

### 6.1. Evidence cần thu thập từ người dùng

- **Sự kiện gần nhất cần nghe kể:** [Điền]
- **Hành vi thực tế cần tìm hiểu:** [Điền]
- **Workaround cần tìm hiểu:** [Điền]
- **Công sức / thời gian / chi phí cần tìm hiểu:** [Điền]
- **Hậu quả thực tế cần tìm hiểu:** [Điền]
- **Dấu hiệu cho thấy pain không đủ quan trọng:** [Điền]

### 6.2. Điều gì sẽ khiến nhóm sửa hoặc bác bỏ giả thuyết?

[Điền cụ thể. Tránh viết chung chung như "nếu người dùng không đồng ý". Hãy mô tả hành vi hoặc bằng chứng trái với giả thuyết.]

---

## 7. CHỐT PROBLEM HYPOTHESIS

### 7.1. Problem Hypothesis nhóm mang sang Chặng 2

Dùng cấu trúc:

> Khi [situation], [actor] gặp khó khăn trong việc [job] vì [barrier], dẫn đến [consequence].

**Problem Hypothesis:**

[Điền]

### 7.2. Điều gì phải đúng để giả thuyết đứng vững?

1. [Điền]
2. [Điền]
3. [Điền]

### 7.3. Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?

1. [Điền]
2. [Điền]
3. [Điền]

### 7.4. Những điểm nhóm chưa thống nhất

| Vấn đề còn tranh luận | Góc nhìn thành viên 1 | Góc nhìn thành viên 2 | Cách kiểm tra |
| --- | --- | --- | --- |
| [Điền] | [Điền] | [Điền] | [Điền] |
| [Điền] | [Điền] | [Điền] | [Điền] |

---

## 8. SOLUTION PARKING LOT

Brainstorm ít nhất 5 hướng giải quyết. Có ít nhất 1 hướng không sử dụng AI.

**Chưa chọn giải pháp cuối cùng và chưa biến phần này thành kế hoạch xây dựng sản phẩm.** Mục tiêu là tránh mặc định solution directive được giao là cách duy nhất để giải quyết problem.

| STT | Hướng giải quyết có thể có | AI / Không sử dụng AI | Problem / barrier hướng tới |
| --- | --- | --- | --- |
| 1 | [Điền] | [AI / Không AI] | [Điền] |
| 2 | [Điền] | [AI / Không AI] | [Điền] |
| 3 | [Điền] | [AI / Không AI] | [Điền] |
| 4 | [Điền] | [AI / Không AI] | [Điền] |
| 5 | [Điền] | [AI / Không AI] | [Điền] |

---

## 9. CHECKPOINT 1 — Problem Hypothesis

Đánh dấu sau khi cả hai cùng review:

- [ ] Đã lần theo đủ chuỗi Solution → Change → Actor → Situation & Job → Pain → Evidence.
- [ ] Capability trung tính không chứa tên feature hoặc công nghệ.
- [ ] Change chain phân biệt output với outcome.
- [ ] Đã xem xét nhiều actor và giải thích actor được chọn.
- [ ] Situation cụ thể, job vẫn tồn tại nếu bỏ solution.
- [ ] Có ít nhất hai cách giải thích pain cạnh tranh.
- [ ] Evidence Map có cả bằng chứng ủng hộ và phản bác.
- [ ] Đã nêu rõ điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết.
- [ ] Solution Parking Lot có ít nhất 5 hướng, trong đó có ít nhất 1 hướng không sử dụng AI.

**Trạng thái checkpoint:** [Đạt / Chưa đạt]

**Những việc cần làm thêm trước Chặng 2:**

[Điền]

---

## Ghi chú sử dụng AI

Theo yêu cầu của lab, 15 phút đầu mỗi thành viên tự suy luận, chưa dùng AI. Sau đó, nếu sử dụng AI để gợi ý diễn đạt hoặc phản biện, cần ghi lại cách sử dụng trong AI Support Log của README. Không dùng AI để tạo interview data, bịa quote hoặc suy diễn chi tiết người dùng chưa nói.
