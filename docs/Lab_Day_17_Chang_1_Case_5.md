# Lab Day 17 -- Chặng 1: Đặt giả thuyết

## Case 5 -- Ghi chú: Gom việc từ ghi chú

### Cập nhật sau 4 cuộc phỏng vấn

------------------------------------------------------------------------

# 0. Thông tin nhóm và cách làm việc

-   **Tên nhóm:** Mua Hài
-   **Thành viên:** Nguyễn Xuân Khánh Linh (2A202603801), Đặng Minh Thu
    (2A202604009)
-   **Case:** Case 5 -- Ghi chú: Gom việc từ ghi chú
-   **Số cuộc phỏng vấn hiện có:** 4

## Cách làm việc nhóm

-   Hai thành viên cùng brainstorm, phản biện và thống nhất tất cả các
    phần.
-   Không chia một người làm Problem, người còn lại làm Pain.
-   Khi có bất đồng, ghi lại các cách giải thích cạnh tranh và xác định
    evidence cần tìm.
-   Không biến một lời kể cá nhân thành pattern phổ biến.
-   Không dùng các tỷ lệ tự ước lượng của người tham gia làm metric đại
    diện cho toàn bộ người dùng.

------------------------------------------------------------------------

# 1. SOLUTION -- Gỡ solution khỏi hình thức cụ thể

## 1.1. Solution directive

Trong app ghi chú, người dùng ghi nhanh bằng chữ, ảnh chụp hoặc tin nhắn
thoại. Mỗi tối, AI đọc các ghi chú mới trong ngày để:

1.  Tìm những câu có dạng việc cần làm.
2.  Đoán hạn chót nếu ghi chú có nhắc ngày giờ.
3.  Gom thành danh sách việc cần làm, xếp theo hạn.
4.  Đặt nhắc việc cho từng mục.

Người dùng có thể sửa, xoá hoặc bỏ nhắc từng mục.

## 1.2. Tách solution thành các thành phần

  ---------------------------------------------------------------------
  Thành phần                         Nội dung trong directive
  ---------------------------------- ----------------------------------
  Trigger                            Mỗi tối, tự chạy

  Input                              Ghi chú dạng chữ, ảnh chụp, tin
                                     nhắn thoại trong ngày

  AI action                          Nhận diện câu có dạng việc cần
                                     làm; đoán hạn chót nếu có thông
                                     tin ngày giờ

  Output                             Danh sách việc cần làm được gom
                                     lại, xếp theo hạn và có nhắc việc

  User control                       Người dùng sửa, xoá hoặc bỏ nhắc
                                     từng mục
  ---------------------------------------------------------------------

## 1.3. Capability trung tính -- bản cập nhật

> **Giúp người dùng quản lý những việc cần làm đã ghi nhận và quay lại
> xử lý chúng đúng lúc, thay vì phụ thuộc hoàn toàn vào trí nhớ.**

Capability này không mặc định người dùng cần AI, một app cụ thể hay một
cách nhắc việc cụ thể. Nó tập trung vào năng lực cần có: duy trì nhận
thức về những việc đã ghi lại và chuyển chúng thành hành động.

### Vì sao cập nhật capability?

Các cuộc phỏng vấn cho thấy việc lưu và tìm lại thông tin không phải lúc
nào cũng là điểm nghẽn chính. Một số người tìm được ghi chú nhưng quên
rằng họ cần quay lại xem; một người dựa vào notification; một người khác
có thể nhớ việc nhưng vẫn trễ do đánh giá thiếu các đầu việc hoặc thời
gian thực hiện.

### Điểm chưa chắc chắn

-   Người dùng cần được nhắc quay lại xem, hay cần một thói quen review
    chủ động?
-   Họ cần một nơi tập hợp task, hay chỉ cần tín hiệu nhắc phù hợp?
-   Việc quên thực hiện có phải pain quan trọng hơn khó tìm lại thông
    tin?
-   Có những trường hợp không hoàn thành vì nguyên nhân khác như thiếu
    thời gian, thiếu kiến thức hoặc ước lượng sai hay không?

------------------------------------------------------------------------

# 2. CHANGE -- Làm rõ chuỗi thay đổi được kỳ vọng

## 2.1. Change chain

**Ghi chú / thông tin có thể chứa việc cần làm được tạo ra**\
→ **Các nội dung có dạng task được nhận diện**\
→ **Các task được tập hợp và gắn thông tin thời hạn nếu có căn cứ**\
→ **Người dùng nhìn thấy hoặc được nhắc về task vào thời điểm phù hợp**\
→ **Người dùng quay lại xem, xác nhận, ưu tiên và thực hiện task**\
→ **Giảm nguy cơ quên hoặc bỏ sót các việc đã ghi**

## 2.2. Phân biệt output, hành vi và outcome

  -----------------------------------------------------------------------
  Mắt xích                Thay đổi được kỳ vọng   Phân loại
  ----------------------- ----------------------- -----------------------
  1                       Nội dung dạng việc cần  Output của solution
                          làm được nhận diện từ   
                          ghi chú                 

  2                       Các việc được gom thành Output của solution
                          danh sách; hạn được đề  
                          xuất khi ghi chú có     
                          thông tin phù hợp       

  3                       Người dùng nhìn thấy    Thay đổi về thông tin /
                          các việc đã ghi và có   nhận thức
                          tín hiệu quay lại xem   

  4                       Người dùng xác nhận,    Thay đổi hành vi --
                          điều chỉnh, ưu tiên và  không được đảm bảo
                          thực hiện task          

  5                       Ít việc bị quên hoặc bỏ Desired outcome --
                          sót hơn; công việc được solution chỉ có thể ảnh
                          xử lý đúng thời điểm    hưởng, không thể đảm
                          hơn                     bảo
  -----------------------------------------------------------------------

## 2.3. Các giả định trong change chain cần kiểm tra

1.  Người dùng có ghi lại những việc họ muốn thực hiện sau đó.
2.  Một phần việc bị quên vì người dùng không có tín hiệu hoặc thói quen
    phù hợp để quay lại xem.
3.  Việc tập hợp task và nhắc đúng lúc có thể giúp người dùng nhớ lại ý
    định.
4.  Người dùng sẽ xem xét và hành động sau khi được nhắc, thay vì bỏ qua
    thông báo.
5.  Các task và deadline có đủ thông tin để được nhận diện chính xác.
6.  Nhắc việc không giải quyết được mọi trường hợp trễ hạn; người dùng
    vẫn có thể thiếu thời gian, kỹ năng hoặc ước lượng sai độ phức tạp.

## 2.4. Phân biệt hai tình huống không hoàn thành task

-   **Tình huống A -- Quên quay lại xem:** Người dùng đã ghi task nhưng
    không nhớ đến nó khi cần. Đây là hướng có evidence lặp lại trong
    nhiều cuộc phỏng vấn.
-   **Tình huống B -- Nhớ task nhưng vẫn trễ:** Người dùng nhớ công việc
    nhưng chưa xác định đủ các bước hoặc ước lượng thiếu thời gian. P04
    kể một tình huống cụ thể như vậy.

Không nên gộp hai tình huống này thành một nguyên nhân duy nhất.

------------------------------------------------------------------------

# 3. ACTOR -- Xác định các nhóm người liên quan

  -----------------------------------------------------------------------
  Actor /           Họ đang làm gì?   Pain hoặc hậu quả Họ hưởng lợi thế
  stakeholder                         có thể có         nào?
  ----------------- ----------------- ----------------- -----------------
  Người ghi lại     Ghi nhanh việc    Có thể quên task, Duy trì nhận thức
  việc cần làm --   phát sinh trong   khó tìm lại, phải về các việc cần
  actor chính       học tập, công     tự tổng hợp hoặc  làm và xử lý
                    việc hoặc đời     ước lượng thiếu   chúng đúng lúc
                    sống; sau đó cần  công việc         
                    nhớ lại và thực                     
                    hiện                                

  Người giao việc / Giao hoặc nhờ     Có thể phải nhắc  Công việc được
  nhắc việc         người dùng thực   lại nếu người     tiếp nhận và xử
                    hiện một công     nhận quên         lý rõ ràng hơn
                    việc                                

  Người phụ thuộc   Chờ người dùng    Có thể bị ảnh     Nhận được kết quả
  vào kết quả công  hoàn thành việc   hưởng nếu việc bị đúng thời điểm
  việc              có liên quan      bỏ sót hoặc trễ   hơn

  Nền tảng ghi chú  Cung cấp nơi lưu  Dữ liệu và task   Có thể tăng giá
  / công cụ nhắc    trữ, tìm kiếm     có thể nằm ở      trị sử dụng nếu
  việc              hoặc thông báo    nhiều nơi khác    hỗ trợ workflow
                                      nhau              tốt hơn
  -----------------------------------------------------------------------

## 3.1. Actor nhóm chọn để điều tra trước

**Người trực tiếp ghi lại việc cần làm và sau đó phải nhớ lại, tìm lại
hoặc thực hiện việc đó.**

## 3.2. Lý do lựa chọn

-   Đây là người trực tiếp thực hiện hành vi ghi lại và quản lý task.
-   Đây là người có thể kể lại một sự kiện cụ thể: ghi ở đâu, có đặt
    nhắc không, sau đó đã làm gì và kết quả ra sao.
-   Tiêu chí Case 5 yêu cầu người trong 7 ngày gần đây đã ghi lại một
    việc cần làm bằng ghi chú, ảnh chụp hoặc tin nhắn thoại rồi sau đó
    phải tìm lại.
-   Nhóm có thể trực tiếp hỏi về hành vi, workaround và hậu quả thay vì
    hỏi ý kiến về solution.

## 3.3. Actor chưa ưu tiên

Người giao việc và người phụ thuộc vào kết quả có thể cung cấp góc nhìn
bổ sung, nhưng chưa phải đối tượng phỏng vấn chính của case này.

------------------------------------------------------------------------

# 4. SITUATION & JOB -- Người dùng đang cố làm gì trong tình huống nào?

## 4.1. Situation hypothesis

Một việc cần làm có thể phát sinh khi người dùng đang học, làm việc hoặc
sinh hoạt. Ví dụ:

-   Được giao một task bằng lời nói.
-   Nhận được yêu cầu qua tin nhắn.
-   Nhớ ra một việc cần làm trong khi đang thực hiện công việc khác.
-   Nhìn thấy deadline trong slide hoặc tài liệu.
-   Có một dự định cá nhân muốn thực hiện sau.

Người dùng ghi lại để không phải giữ mọi thông tin trong đầu. Sau đó, họ
cần nhớ đến việc đó, tìm lại thông tin cần thiết và thực hiện.

**Lưu ý:** Việc ghi task ở nhiều nền tảng, thiếu reminder hoặc ghi chú
gây gián đoạn là các khả năng cần kiểm tra, không phải đặc điểm của mọi
người dùng.

## 4.2. Mô tả Situation & Job

> Khi một việc cần làm phát sinh trong lúc đang học tập, làm việc hoặc
> sinh hoạt, người dùng muốn ghi nhận nó để không phải cố nhớ trong đầu,
> sau đó có thể quay lại và xử lý việc đó khi phù hợp.

## 4.3. JTBD Hypothesis -- bản cập nhật

> Khi có một việc cần làm phát sinh trong lúc tôi đang bận với những
> hoạt động khác, tôi muốn ghi nhận nó và có cách nhớ lại vào thời điểm
> phù hợp, để có thể thực hiện mà không phải phụ thuộc hoàn toàn vào trí
> nhớ.

## 4.4. Các khía cạnh cần kiểm tra

-   Người dùng ghi task ngay hay trì hoãn vì đang bận?
-   Họ có nhớ quay lại xem ghi chú không?
-   Điều gì khiến họ nhớ hoặc quên?
-   Họ có tìm lại được task nhưng vẫn không thực hiện không?
-   Họ có đánh giá đúng khối lượng và thời gian thực hiện không?
-   Việc ghi task mới có làm gián đoạn task đang làm không?

------------------------------------------------------------------------

# 5. PAIN -- Các cách giải thích cạnh tranh

Pain là barrier cản actor hoàn thành job và consequence đi kèm; không
phải sự vắng mặt của feature.

## 5.1. Bảng phân loại các hướng pain

  -----------------------------------------------------------------------
  Hướng pain        Barrier có thể có Consequence có    Evidence hiện tại
                                      thể có            
  ----------------- ----------------- ----------------- -----------------
  A. Lack of        Không có tín hiệu Quên, bỏ sót hoặc Có dấu hiệu lặp
  Follow-through    hoặc thói quen    thực hiện muộn    lại ở cả 4 cuộc
                    phù hợp để quay                     phỏng vấn
                    lại xem task đã                     
                    ghi                                 

  B. Information    Task nằm ở nhiều  Mất thời gian tìm Rõ ở một số
  Fragmentation /   nền tảng hoặc ghi kiếm, phải mở     người, nhưng
  Retrieval         chú thiếu cấu     nhiều nơi hoặc bỏ không phải pain
  Friction          trúc              cuộc tìm kiếm     chính của tất cả

  C. Capture        Phải dừng việc    Mất luồng suy     Một câu chuyện cụ
  Friction /        đang làm để ghi   nghĩ hoặc quên    thể từ Interview
  Context Switching một task mới      task đang làm     2

  D. Planning &     Task chưa được    Trễ hạn dù vẫn    Một câu chuyện cụ
  Estimation        phân rã đầy đủ    nhớ task          thể từ P04     
                    hoặc thời gian                      
                    thực hiện bị ước                    
                    lượng thiếu                         

  E. Prioritization Khó xác định task Có thể xử lý sai  Chưa có evidence
                    nào cần làm trước thứ tự hoặc bỏ lỡ đủ rõ để coi là
                                      việc quan trọng   pain chính
  -----------------------------------------------------------------------

## 5.2. Pain Hypothesis A -- Lack of Follow-through

> Khi người dùng ghi lại một việc cần làm để thực hiện sau nhưng không
> có tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những
> việc đã lưu khi có nhiều hoạt động khác phát sinh, dẫn đến bỏ sót hoặc
> thực hiện muộn.

**Điều phải đúng để A đứng vững:**

1.  Người dùng thực sự ghi task để thực hiện sau.
2.  Sau khi ghi, họ dựa vào trí nhớ hoặc không có cách quay lại xem ổn
    định.
3.  Họ có thể kể một tình huống cụ thể quên task đã ghi.
4.  Việc quên dẫn đến hậu quả như bỏ sót, học gấp, trễ việc hoặc phải
    nhờ người khác nhắc.

**Evidence trái chiều / cần phân biệt:**

-   P04 nói những task nằm trên nền tảng có notification thường
    được nhớ và thực hiện.
-   Khi P04 nhớ rõ task và deadline, phần lớn trường hợp không bị
    miss; một số lần trễ do task chưa được mô tả đủ hoặc ước lượng thời
    gian sai.
-   Vì vậy, không nên kết luận mọi trường hợp không hoàn thành đều do
    thiếu reminder.

## 5.3. Pain Hypothesis B -- Information Fragmentation / Retrieval Friction

> Khi người dùng lưu việc cần làm ở nhiều nền tảng hoặc trong các ghi
> chú thiếu cấu trúc, họ có thể khó nhớ task được lưu ở đâu và phải tìm
> qua nhiều nơi, dẫn đến mất thời gian hoặc không truy xuất được thông
> tin cần thiết khi muốn thực hiện.

**Điều phải đúng để B đứng vững:**

1.  Người dùng thực sự lưu task ở nhiều nơi hoặc khó xác định nơi lưu.
2.  Họ phải thực hiện nhiều bước để tìm lại.
3.  Việc tìm kiếm gây tốn công hoặc khiến họ không tiếp tục tìm.
4.  Khó khăn này ảnh hưởng đến việc thực hiện task.

**Evidence trái chiều / cần phân biệt:**

-   Interview 3 nói khó khăn chính là quên luôn việc đã ghi, không phải
    không biết cách tìm.
-   P04 xác nhận sử dụng nhiều nền tảng nhưng chưa kể rõ một lần cụ
    thể mất thời gian tìm lại task giữa các nền tảng.
-   Dùng nhiều nền tảng tự nó chưa đủ chứng minh có pain.

## 5.4. Pain Hypothesis C -- Capture Friction / Context Switching

> Khi người dùng đang thực hiện một công việc nhưng chợt nhớ ra việc
> khác cần làm, họ có thể phải ngắt luồng công việc hiện tại để mở công
> cụ và ghi lại việc mới, dẫn đến mất tập trung hoặc quên việc đang làm
> dở.

**Evidence hiện tại:** Interview 2 kể rằng khi đang làm việc A, việc mở
Notes để ghi B có thể làm mất luồng suy nghĩ và khiến họ quên việc cũ.

**Giới hạn:** Mới có một câu chuyện cụ thể; cần phỏng vấn thêm để biết
tình huống này có lặp lại ở người khác không.

## 5.5. Pain Hypothesis D -- Planning & Estimation

> Khi người dùng ghi lại một công việc nhưng chưa xác định đầy đủ các
> bước cần thực hiện hoặc đánh giá thiếu độ phức tạp, họ có thể ước
> lượng thiếu thời gian, dẫn đến trễ deadline dù vẫn nhớ công việc cần
> làm.

**Evidence hiện tại:** P04 kể về task dựng structure cho view page.
Ban đầu dự kiến chỉ thuê VPS, nhưng khi thực hiện phát sinh việc upload
image và kiểm tra dung lượng, khiến công việc kéo dài thêm khoảng 2--3
tiếng.

**Giới hạn:** Đây là một cách giải thích khác cho việc trễ deadline,
chưa đủ để khái quát thành pattern.

## 5.6. So sánh các giả thuyết

  --------------------------------------------------------------------------
  Tiêu chí      A --             B --            C -- Capture  D -- Planning
                Follow-through   Fragmentation   friction      & estimation
  ------------- ---------------- --------------- ------------- -------------
  Điểm nghẽn    Sau khi ghi,     Khi tìm và tập  Ngay lúc task Khi xác định
                trước khi thực   hợp task        mới phát sinh phạm vi và
                hiện                                           thời gian

  Hành vi cần   Không đặt nhắc,  Mở nhiều app,   Dừng việc     Ước lượng
  tìm           không xem lại,   tìm kiếm, tổng  hiện tại để   thiếu bước
                quên task        hợp             ghi việc mới  hoặc thời
                                                               gian

  Consequence   Quên, bỏ sót,    Mất thời gian,  Mất luồng suy Trễ hạn dù
                học gấp, trễ     không tìm được  nghĩ, quên    vẫn nhớ task
                                 task            việc cũ       

  Evidence hiện Lặp lại ở nhiều  Khác biệt giữa  Một trường    Một trường
  tại           người            người dùng      hợp cụ thể    hợp cụ thể

  Vai trò trong Ưu tiên điều tra Giả thuyết cạnh Hướng khám    Hướng khám
  nghiên cứu                     tranh           phá phụ       phá phụ
  --------------------------------------------------------------------------

**Giả thuyết ưu tiên điều tra:** A -- Lack of Follow-through.

**Giả thuyết cạnh tranh chính:** B -- Information Fragmentation /
Retrieval Friction.

C và D được giữ lại như các hướng giải thích bổ sung, không gộp vào A.

------------------------------------------------------------------------

# 6. EVIDENCE -- Đối chiếu 4 cuộc phỏng vấn

## 6.1. Bảng Fact -- Interpretation -- Hypothesis

### Interview 1

  -----------------------------------------------------------------------
  Fact / lời người tham   Interpretation của nhóm Hypothesis liên quan
  gia kể                                          
  ----------------------- ----------------------- -----------------------
  Được giao task bằng     Người dùng dùng ghi chú A
  miệng, ghi vào Notes và làm nơi lưu việc cần    
  hai ngày sau mở app để  thực hiện sau           
  tìm lại                                         

  Dùng Notes, Zalo và ghi Thông tin được lưu ở    B
  âm / video cho các loại nhiều nơi; việc chọn    
  thông tin khác nhau     nơi lưu phụ thuộc bối   
                          cảnh                    

  Có lúc không nhớ task ở Việc xác định nguồn lưu B
  đâu và phải tìm cả      có thể gây retrieval    
  Notes, Zalo, ghi âm     friction                

  Nói rằng chỉ nhớ / thực Có thể có khoảng cách   A -- cần hỏi bằng sự
  hiện theo dự định       giữa việc ghi lại và    kiện cụ thể
  khoảng 60--70% (tự ước  việc thực hiện          
  lượng)                                          

  Khi nhiều bài học, mệt  Cạnh tranh từ các hoạt  A
  hoặc stress thì quên    động khác có thể khiến  
  task; không đặt         task đã ghi bị quên     
  reminder                                        
  -----------------------------------------------------------------------

**Nguồn:** Transcript Interview 1, đặc biệt các đoạn về workflow, tìm
lại, quên task và reminder.

### Interview 2

  -----------------------------------------------------------------------
  Fact / lời người tham   Interpretation của nhóm Hypothesis liên quan
  gia kể                                          
  ----------------------- ----------------------- -----------------------
  Dùng Notes cho mua sắm  Người dùng có workflow  A
  và sửa xe; tự ước lượng ghi task nhưng vẫn có   
  hoàn thành khoảng 80%   một phần việc bị quên / 
                          trễ theo tự báo cáo     

  Hay quên thiết lập      Việc thiết lập reminder A
  Reminder                có thể là một bước bổ   
                          sung mà người dùng      
                          không thực hiện đều     

  Ghi chú không có hệ     Thiếu cấu trúc có thể   B
  thống nên khó tìm lại   làm tăng công sức truy  
                          xuất                    

  Đang làm A, mở Notes    Ghi task mới có thể gây C
  ghi B rồi mất luồng suy context switching       
  nghĩ và có thể quên A                           

  Thích typing vì voice   Phương thức capture phụ C -- cần tìm thêm
  có thể bị ồn và riêng   thuộc hoàn cảnh, không  
  tư; nói khi gấp hoặc    có một phương thức phù  
  không rảnh tay          hợp mọi lúc             
  -----------------------------------------------------------------------

**Nguồn:** Transcript Interview 2, đặc biệt các đoạn về reminder, tổ
chức ghi chú và context switching.

### Interview 3

  -----------------------------------------------------------------------
  Fact / lời người tham   Interpretation của nhóm Hypothesis liên quan
  gia kể                                          
  ----------------------- ----------------------- -----------------------
  Dùng Notes và ghim / tự Người dùng dùng nhiều   B
  nhắn tin trên Messenger cách lưu task           
  để nhớ việc                                     

  Có lúc ngại nhờ người   Workaround dựa vào      A
  khác gửi tin nhắn nhắc, người khác không ổn     
  rồi quên luôn việc      định                    

  Nói rằng khó khăn chính Điểm nghẽn có thể xảy   A, không nhất thiết là
  là quên luôn, không     ra trước khi người dùng B
  phải tìm lại            bắt đầu tìm kiếm        

  Khi đọc lại tin nhắn cũ Người dùng thiếu tín    A
  mới nhớ đã ghi task;    hiệu đưa task đã lưu    
  thường cần ai đó nhắc   trở lại sự chú ý        
  -----------------------------------------------------------------------

**Nguồn:** Transcript Interview 3, đặc biệt các đoạn về Messenger, quên
task và lời nhắc từ người khác.

### Interview 4 -- P04

  -----------------------------------------------------------------------
  Fact / lời người tham   Interpretation của nhóm Hypothesis liên quan
  gia kể                                          
  ----------------------- ----------------------- -----------------------
  Ghi ở Notes điện thoại, Hành vi lưu task / dự   B -- mới là evidence về
  Notepad máy tính và     định có thể phân tán    hành vi phân tán
  mạng xã hội; không tập                          
  trung ở một nền tảng                            

  Với nền tảng có         Notification có vai trò A
  notification, người     đưa task trở lại sự chú 
  dùng dựa vào thông báo; ý                       
  ở nơi không có thông                            
  báo thường quên                                 

  Các dự định học thêm có Quên quay lại xem có    A
  thể bị bỏ lỡ; khi nhớ   thể ảnh hưởng đến kế    
  lại thì phải học gấp    hoạch tự học            

  Nếu nhớ rõ task và      Không phải mọi lần trễ  D
  deadline thì thường     đều do quên; thiếu phân 
  không miss; có trường   rã task / ước lượng có  
  hợp task chưa được mô   thể là nguyên nhân khác 
  tả đủ, phát sinh thêm                           
  việc và trễ 2--3 tiếng                          

  Dùng Claude để sắp xếp  Ưu tiên và phân bổ thời D / hướng phụ
  việc theo mức độ quan   gian không loại bỏ được 
  trọng và quỹ thời gian; sai số về độ phức tạp   
  task khó vẫn có thể                             
  vượt thời gian dự kiến                          
  -----------------------------------------------------------------------

**Giới hạn về tiêu chí tuyển:** Record P04 chưa có một sự kiện cụ
thể phải mở lại / tìm lại task đã lưu trong 7 ngày gần đây, nên chưa
được tính là đáp ứng đầy đủ tiêu chí tuyển của Case 5.

## 6.2. Evidence tổng hợp theo giả thuyết

  -----------------------------------------------------------------------
  Giả thuyết              Evidence ủng hộ         Evidence trái chiều /
                                                  giới hạn
  ----------------------- ----------------------- -----------------------
  A. Follow-through       I1 quên khi nhiều việc  I4       thường thực
                          và không đặt reminder;  hiện được task khi nhớ
                          I2 quên set reminder;   rõ và có notification;
                          I3 quên task và cần     một số task trễ vì ước
                          người khác nhắc; I4     lượng sai, không phải
                          quên những dự định      quên
                          lưu ở nền tảng không có 
                          notification            

  B. Fragmentation        I1 phải tìm ở nhiều     I3 nói khó khăn chính
                          nguồn; I2 ghi chú không là quên, không phải
                          có hệ thống; I3 dùng    tìm; I4       chưa kể
                          Notes và Messenger;     một lần cụ thể tìm task
                          I4       dùng Notes,    mất thời gian
                          Notepad và mạng xã hội  

  C. Capture friction     I2 kể mất luồng suy     Mới có một người kể rõ;
                          nghĩ khi dừng việc A để chưa biết mức độ lặp
                          ghi B                   lại

  D. Planning &           I4       kể task phát   Mới có một câu chuyện
  estimation              sinh thêm bước và trễ   cụ thể; chưa biết có
                          2--3 tiếng dù nhớ việc  phổ biến hay không
  -----------------------------------------------------------------------

## 6.3. Kết luận evidence ở thời điểm hiện tại

-   A có dấu hiệu lặp lại rõ nhất trong bốn record, nhưng vẫn cần kiểm
    tra mức độ thường xuyên và hậu quả.
-   B tồn tại ở một số người nhưng không phải pain chính của tất cả.
-   C và D là những hướng khám phá có giá trị nhưng evidence còn ít.
-   Không thể kết luận người dùng nói chung có cùng hành vi hoặc mức độ
    pain từ bốn cuộc phỏng vấn.

## 6.4. Những câu hỏi cần kiểm tra tiếp

1.  Người dùng có thực sự quên task đã ghi, hay họ chủ động không ưu
    tiên task đó?
2.  Khi không có notification, họ có cách review nào khác không?
3.  Notification có giúp họ thực hiện task, hay chỉ khiến họ nhìn thấy
    task?
4.  Người dùng có bỏ qua notification hoặc tắt thông báo không?
5.  Task bị trễ do quên, do thiếu thời gian, do thiếu kỹ năng hay do ước
    lượng thiếu phạm vi?
6.  Nếu dùng nhiều nền tảng, họ có thật sự mất công tổng hợp không?
7.  Ghi chú có làm gián đoạn công việc đang làm ở nhiều người hay chỉ
    trong một tình huống?

------------------------------------------------------------------------

# 7. PROBLEM HYPOTHESIS -- Giả thuyết vấn đề mang sang Chặng 2

## 7.1. Problem Hypothesis ưu tiên -- bản cập nhật

> Khi người dùng ghi lại một việc cần làm để thực hiện sau, nhưng không
> có tín hiệu nhắc hoặc thói quen xem lại phù hợp, họ có thể quên những
> việc đã lưu khi các hoạt động khác tiếp tục diễn ra, dẫn đến bỏ sót
> hoặc thực hiện muộn các dự định và công việc.

## 7.2. Điều gì phải đúng để giả thuyết đứng vững?

1.  Người dùng có ghi lại việc cần làm để thực hiện sau.
2.  Họ không có cơ chế hoặc thói quen đáng tin cậy để nhớ quay lại xem.
3.  Họ có thể kể một tình huống cụ thể quên task đã ghi.
4.  Việc quên dẫn đến hậu quả có ý nghĩa với họ, chẳng hạn bỏ lỡ kế
    hoạch học, phải học gấp, trễ việc hoặc phụ thuộc vào người khác
    nhắc.
5.  Vấn đề xảy ra đủ thường xuyên hoặc đủ quan trọng để người dùng muốn
    cải thiện.

## 7.3. Điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết?

1.  Người dùng thường xuyên review ghi chú và hiếm khi quên.
2.  Họ có notification / reminder hoặc workflow khác hiệu quả.
3.  Việc chưa hoàn thành chủ yếu do thiếu thời gian, nguồn lực hoặc độ
    phức tạp, không phải quên quay lại xem.
4.  Người dùng cố ý không thực hiện một số dự định vì chúng không còn
    quan trọng.
5.  Việc quên không gây hậu quả đáng kể hoặc không đủ quan trọng để họ
    muốn thay đổi.

## 7.4. Giả thuyết cạnh tranh

> Khi người dùng lưu task ở nhiều nền tảng hoặc ghi chú thiếu cấu trúc,
> họ có thể khó xác định nơi lưu và tìm lại thông tin, dẫn đến mất thời
> gian hoặc không truy xuất được task khi cần.

## 7.5. Các giả thuyết phụ cần giữ lại

-   **Capture Friction:** Ghi task mới có thể làm gián đoạn công việc
    hiện tại.
-   **Planning & Estimation:** Task chưa được phân rã hoặc ước lượng đủ
    có thể gây trễ dù người dùng nhớ deadline.

------------------------------------------------------------------------

# 8. SOLUTION PARKING LOT

Các hướng giải quyết có thể có, chưa chọn giải pháp cuối cùng.

  -----------------------------------------------------------------------
  STT               Hướng giải quyết  AI / Không AI     Pain / barrier
                                                        hướng tới
  ----------------- ----------------- ----------------- -----------------
  1                 Thiết lập một     Không AI          Quên quay lại xem
                    lịch review task                    
                    định kỳ để người                    
                    dùng xem lại các                    
                    việc đã ghi                         

  2                 Tạo reminder thủ  Không AI          Thiếu tín hiệu
                    công ngay khi ghi                   nhắc
                    task, với thời                      
                    gian do người                       
                    dùng chọn                           

  3                 Một inbox tập     Không AI          Thông tin phân
                    trung để người                      tán
                    dùng tự ghi task                    
                    từ các nguồn khác                   
                    nhau                                

  4                 Widget / thao tác Không AI          Capture friction
                    chia sẻ nhanh để                    
                    lưu task mà không                   
                    phải chuyển đổi                     
                    nhiều bước                          

  5                 Checklist có      Không AI          Khó quản lý task
                    trường task,                        
                    deadline, mức ưu                    
                    tiên và trạng                       
                    thái hoàn thành                     

  6                 AI nhận diện task AI                Khó chuyển ghi
                    từ chữ, ảnh và                      chú thành task
                    voice; đề xuất                      
                    deadline để người                   
                    dùng xác nhận                       

  7                 AI gợi ý chia     AI                Planning &
                    task thành các                      estimation
                    bước nhỏ và ước                     
                    lượng thời gian,                    
                    người dùng tự xác                   
                    nhận                                
  -----------------------------------------------------------------------

**Giới hạn cần ghi nhớ:** Solution directive được giao đọc ghi chú trong
app. Nếu task nằm trong Zalo, Notepad hoặc nền tảng khác, solution chỉ
tiếp cận được khi có cơ chế tích hợp / chia sẻ phù hợp và được người
dùng cho phép. Không mặc định AI có quyền truy cập mọi nguồn dữ liệu.

------------------------------------------------------------------------

# 9. CHECKPOINT 1 -- REVIEW SAU PHỎNG VẤN

Tiêu chí review:

-   Đã lần theo chuỗi Solution → Change → Actor → Situation & Job →
    Pain → Evidence.
-   Capability không chứa tên feature hoặc công nghệ cụ thể.
-   Đã phân biệt output, thay đổi hành vi và outcome.
-   Đã xác định actor chính và lý do chọn.
-   JTBD vẫn tồn tại khi bỏ solution khỏi bối cảnh.
-   Có ít nhất hai Pain Hypotheses cạnh tranh.
-   Evidence Map phân biệt lời người tham gia với diễn giải của
    nhóm.
-   Đã ghi evidence trái chiều và giới hạn của từng interview.
-   Đã nêu rõ điều gì có thể khiến nhóm sửa hoặc bác bỏ giả thuyết.
-   Solution Parking Lot có ít nhất 5 hướng, trong đó có hướng không
    dùng AI.
-   Hai thành viên cùng thống nhất bản Problem Hypothesis mang sang
    Chặng 2.

**Việc cần làm tiếp:**

-   Ở fieldwork thật, hỏi recruitment check ngay đầu buổi để có một sự
    kiện cụ thể ghi task rồi tìm lại trong 7 ngày gần đây.
-   Tìm thêm evidence phân biệt quên task (A) với trễ do ước lượng (D).
-   Tìm câu chuyện tìm task qua nhiều nơi có mô tả công sức cụ thể
    trước khi coi B là pain.

------------------------------------------------------------------------

# 10. GHI CHÚ VỀ CHẤT LƯỢNG DỮ LIỆU VÀ AI

-   Bốn record là dữ liệu tự báo cáo từ các cuộc phỏng vấn, không phải
    quan sát độc lập về toàn bộ hành vi.
-   Tỷ lệ 60--70% và 80% là ước lượng của người tham gia; không dùng làm
    metric đại diện.
-   Interview 4 (P04) chưa được tính là đáp ứng đầy đủ tiêu chí
    tuyển vì record chưa có một lần tìm lại task đã ghi.
-   Không có quote hoặc sự kiện nào được tạo thêm ngoài nội dung người
    tham gia kể.
-   Các cách diễn giải, pain hypotheses và problem hypothesis là phân
    tích của nhóm, cần tiếp tục kiểm chứng.
-   AI được sử dụng để hỗ trợ tổng hợp, phân loại evidence và gợi ý cách
    diễn đạt; nhóm tự đối chiếu với record gốc. Chi tiết trong AI Support
    Log của README.
