# Document 5: System Requirements Specification

Create by: Alpha Tùng
Created time: October 12, 2026 12:33 PM
Last edited by: Alpha Tùng
Last updated time: October 12, 2026 3:41 PM

# 1. Introduction

### 1.1 Purpose

Tài liệu System Requirements Specification (SyRS) xác định các yêu cầu ở cấp hệ thống đối với Tillegal — hệ thống hỗ trợ hỏi đáp, giải thích và áp dụng quy định pháp luật Việt Nam vào tình huống cụ thể, đồng thời hỗ trợ kiểm chứng căn cứ pháp lý và trích dẫn.

Tài liệu được xây dựng nhằm:

- Xác định ranh giới, các trạng thái hoạt động, chức năng và giao diện của toàn hệ thống.
- Xác định các yêu cầu chất lượng quan trọng, đặc biệt là tính chính xác của căn cứ pháp lý, khả năng kiểm chứng nguồn và bảo vệ dữ liệu.
- Làm cơ sở cho việc thiết kế kiến trúc, phân rã yêu cầu xuống SRS, xây dựng kế hoạch kiểm thử và đánh giá hệ thống.
- Hỗ trợ nhóm phát triển thống nhất phạm vi triển khai trong thời gian dự án và nhận diện các vấn đề còn cần quyết định.

Tài liệu được xây dựng theo định hướng của ISO/IEC/IEEE 29148:2018. Việc sử dụng tiêu chuẩn làm hướng dẫn không đồng nghĩa với việc hệ thống đã được chứng nhận tuân thủ tiêu chuẩn.

### 1.2 Scope

Tillegal là hệ thống ứng dụng trí tuệ nhân tạo nhằm hỗ trợ người dùng tiếp cận, tìm hiểu và phân tích thông tin pháp luật Việt Nam thông qua giao diện web.

Phạm vi hệ thống bao gồm:

- Giao diện web phục vụ người dùng tương tác với hệ thống.
- Thành phần backend tiếp nhận yêu cầu, điều phối xử lý và quản lý các chức năng hệ thống.
- Thành phần AI/RAG phục vụ truy xuất thông tin pháp luật, xây dựng câu trả lời và kiểm tra căn cứ pháp lý.
- Thành phần thu thập, lưu trữ, cập nhật và cung cấp dữ liệu pháp luật.
- Thành phần quản trị tối thiểu phục vụ theo dõi hoạt động, quản lý dữ liệu và hỗ trợ đánh giá chất lượng AI.
- Các giao diện tích hợp với nguồn dữ liệu pháp luật, dịch vụ AI và những dịch vụ bên ngoài có liên quan.

Các nhóm chức năng chính:

1. **Hỏi đáp pháp luật (Legal Q&A):** tiếp nhận câu hỏi và cung cấp câu trả lời dựa trên căn cứ pháp lý có thể kiểm chứng.
2. **Giải thích và áp dụng pháp luật (Legal Advice):** giải thích quy định pháp luật và hỗ trợ người dùng hiểu cách quy định có thể được áp dụng vào tình huống được mô tả. Hệ thống không thay thế luật sư hoặc dịch vụ tư vấn pháp lý chuyên nghiệp.
3. **Kiểm chứng trích dẫn pháp lý (Legal Citation Verification):** kiểm tra căn cứ pháp lý do hệ thống đưa ra hoặc căn cứ, trích dẫn và nhận định do người dùng cung cấp.
4. **Quản lý dữ liệu pháp luật:** thu thập, cập nhật và quản lý thông tin về nguồn, thời điểm cập nhật và tình trạng hiệu lực của văn bản pháp luật.
5. **Quản trị và đánh giá:** hỗ trợ nhóm quản trị theo dõi các hoạt động quan trọng, xử lý sự cố dữ liệu và đánh giá chất lượng hệ thống.

Các giới hạn phạm vi:

- Hệ thống hướng đến pháp luật Việt Nam. Mức độ bao phủ thực tế phụ thuộc vào phạm vi và chất lượng dữ liệu đã thu thập, cập nhật và kiểm chứng.
- Giao diện và nội dung hỗ trợ của sản phẩm sử dụng tiếng Việt.
- Việc tải tài liệu do người dùng cung cấp để làm ngữ cảnh là khả năng dự kiến, chưa phải yêu cầu bắt buộc của phiên bản MVP.
- Các tính năng phụ trợ có thể chưa đầy đủ trong phiên bản trình diễn; hệ thống cần ưu tiên hoàn thiện những luồng chức năng chính.
- Tillegal không cam kết thay thế việc tra cứu văn bản gốc, đánh giá của chuyên gia pháp lý hoặc quyết định của người có thẩm quyền.

### 1.3 System Overview and Context

Tillegal được phát triển trong khuôn khổ dự án nhóm học thuật, với kế hoạch triển khai khoảng hai tháng. Mục tiêu trước mắt là xây dựng và đánh giá một phiên bản có thể trình bày các luồng nghiệp vụ chính. Việc mở rộng phục vụ người dùng thực tế phụ thuộc vào kết quả đánh giá, chất lượng hệ thống và nguồn lực của nhóm.

Các nhóm người dùng chính:

- **Người dùng phổ thông:** đặt câu hỏi, tìm hiểu quy định pháp luật, mô tả tình huống và nhận giải thích dễ hiểu.
- **Luật sư:** sử dụng hệ thống như công cụ hỗ trợ phân tích tình huống phức tạp, trao đổi nhiều lượt và kiểm chứng căn cứ pháp lý.
- **Quản trị viên:** hỗ trợ vận hành hệ thống, quản lý dữ liệu pháp luật, theo dõi cập nhật và đánh giá chất lượng AI.

Bối cảnh hệ thống:

- Người dùng tương tác thông qua giao diện web.
- Backend tiếp nhận yêu cầu và điều phối các thành phần xử lý.
- Thành phần AI/RAG sử dụng dữ liệu pháp luật được quản lý trong hệ thống để xây dựng và kiểm chứng câu trả lời.
- Nguồn pháp luật công khai và dịch vụ AI bên ngoài là các phụ thuộc bên ngoài hệ thống.
- Hệ thống cần giới hạn dữ liệu gửi ra ngoài ở mức cần thiết và áp dụng các biện pháp bảo vệ phù hợp.
- Việc sử dụng dịch vụ AI dự phòng được định hướng để tăng khả năng tiếp tục phục vụ khi dịch vụ chính gặp sự cố.

Luồng xử lý tổng quát:

1. Người dùng gửi câu hỏi, tình huống pháp lý hoặc nội dung cần kiểm chứng.
2. Hệ thống tiếp nhận và xác định nội dung cần xử lý.
3. Hệ thống truy xuất dữ liệu pháp luật phù hợp.
4. Thành phần AI tạo câu trả lời hoặc kết quả kiểm chứng dựa trên thông tin truy xuất được.
5. Hệ thống thực hiện bước kiểm tra căn cứ và nội dung theo pipeline được lựa chọn.
6. Nếu phát hiện nội dung chưa được hỗ trợ đầy đủ, hệ thống thử điều chỉnh hoặc tạo lại trong giới hạn xử lý được cấu hình.
7. Hệ thống trả về nội dung đã kiểm chứng được, thông báo về giới hạn xác minh hoặc từ chối đưa ra kết luận khi chưa đủ căn cứ.

Luồng trên là mô tả khái quát. Thứ tự xử lý chi tiết, số lần thử lại và cơ chế kiểm chứng cụ thể sẽ được xác định trong tài liệu thiết kế và SRS.

## 2. Referenced Documents

| Mã tài liệu | Tên tài liệu / nguồn tham chiếu | Mục đích sử dụng |
| --- | --- | --- |
| REF-01 | ISO/IEC/IEEE 29148:2018 — Requirements Engineering | Hướng dẫn xây dựng và quản lý tài liệu yêu cầu hệ thống. |
| REF-02 | Business Requirements Specification (BRS) — Tillegal | Xác định nhu cầu nghiệp vụ và mục tiêu của dự án. |
| REF-03 | Operational Concept Description (OpsCon) — Tillegal | Mô tả bối cảnh và cách thức vận hành dự kiến của hệ thống. |
| REF-04 | Stakeholder Requirements Specification (StRS) — Tillegal | Xác định nhu cầu và kỳ vọng của các nhóm người dùng, bên liên quan. |
| REF-05 | L-MARS, arXiv:2509.00761v3, [https://arxiv.org/html/2509.00761v3](https://arxiv.org/html/2509.00761v3) | Nguồn tham khảo cho định hướng kiến trúc và quy trình xử lý câu hỏi pháp lý. Không mặc định yêu cầu triển khai phải trùng hoàn toàn với nghiên cứu. |
| REF-06 | System Requirements Specification (SRS) — Tillegal, tài liệu dự kiến | Phân rã yêu cầu hệ thống thành yêu cầu chi tiết có thể thiết kế, triển khai và kiểm thử. |
| REF-07 | Bộ dữ liệu và tài liệu đánh giá chất lượng AI pháp lý của dự án | Làm cơ sở đánh giá câu trả lời, căn cứ pháp lý và khả năng kiểm chứng. |

Phiên bản, ngày phát hành và trạng thái phê duyệt của các tài liệu nội bộ cần được bổ sung khi nhóm hoàn thiện bộ hồ sơ dự án.

## 3. System Capabilities and Conditions

### 3.1 System Operational Modes and States

Hệ thống cần phân biệt các trạng thái hoạt động chính để hỗ trợ vận hành, xử lý lỗi và duy trì tính nhất quán của dữ liệu.

**SYS-OPS-001 — Trạng thái hoạt động bình thường**

Hệ thống phải hỗ trợ trạng thái hoạt động bình thường, trong đó các thành phần cần thiết sẵn sàng tiếp nhận và xử lý yêu cầu theo khả năng hiện có.

**SYS-OPS-002 — Trạng thái cập nhật dữ liệu pháp luật**

Hệ thống phải nhận biết khi quá trình cập nhật dữ liệu pháp luật đang diễn ra. Trong thời gian cập nhật, hệ thống phải tiếp tục phục vụ yêu cầu người dùng bằng bộ dữ liệu đã cập nhật thành công gần nhất, thay vì sử dụng dữ liệu chưa sẵn sàng.

**SYS-OPS-003 — Trạng thái bảo trì**

Hệ thống cần hỗ trợ trạng thái bảo trì để nhóm phát triển hoặc quản trị thực hiện các hoạt động cần thiết. Cách thông báo và mức độ hạn chế truy cập trong trạng thái này sẽ được xác định ở giai đoạn thiết kế.

**SYS-OPS-004 — Trạng thái lỗi**

Hệ thống phải có khả năng nhận diện và xử lý các lỗi ảnh hưởng đến việc tiếp nhận hoặc xử lý yêu cầu, bao gồm lỗi backend, lỗi truy xuất dữ liệu và lỗi dịch vụ AI. Khi không thể xử lý yêu cầu, hệ thống cần thông báo phù hợp thay vì trả về kết quả gây hiểu nhầm là đã được kiểm chứng.

**SYS-OPS-005 — Khôi phục sau lỗi cập nhật dữ liệu**

Nếu quá trình cập nhật dữ liệu pháp luật thất bại, hệ thống phải giữ lại bộ dữ liệu cập nhật thành công gần nhất để tiếp tục phục vụ. Hệ thống cần hỗ trợ ghi nhận sự cố và cho phép thực hiện lại hoặc xử lý cập nhật thất bại theo khả năng triển khai.

**SYS-OPS-006 — Xử lý lỗi dịch vụ AI**

Khi dịch vụ AI chính không khả dụng, hệ thống phải thử sử dụng dịch vụ dự phòng đã cấu hình nếu dịch vụ này sẵn sàng và tương thích với yêu cầu xử lý. Nếu dịch vụ dự phòng cũng không khả dụng, hệ thống phải thông báo rằng yêu cầu không thể được xử lý bình thường.

Cơ chế chuyển đổi dự phòng tự động, thời gian chờ và số lần thử lại cụ thể cần được xác định trong thiết kế chi tiết.

### 3.2 System Functional Requirements (Yêu cầu chức năng toàn hệ thống)

#### 3.2.1 Tiếp nhận và xử lý yêu cầu pháp lý

**SYS-FR-001 — Tiếp nhận yêu cầu**

Hệ thống phải cho phép người dùng gửi câu hỏi pháp luật, mô tả tình huống hoặc nội dung cần kiểm chứng thông qua giao diện web.

**SYS-FR-002 — Hỗ trợ trao đổi nhiều lượt**

Hệ thống phải hỗ trợ trao đổi nhiều lượt trong một cuộc hội thoại và sử dụng ngữ cảnh hội thoại liên quan để xử lý câu hỏi tiếp theo.

**SYS-FR-003 — Hỗ trợ tình huống có độ phức tạp khác nhau**

Hệ thống phải tiếp nhận cả câu hỏi ngắn và mô tả tình huống dài. Khả năng xử lý các tình huống phức tạp phụ thuộc vào giới hạn của mô hình, dữ liệu và nguồn lực triển khai.

**SYS-FR-004 — Xử lý bằng dữ liệu pháp luật**

Khi xử lý yêu cầu pháp lý, hệ thống phải sử dụng dữ liệu pháp luật phù hợp được truy xuất từ nguồn dữ liệu mà hệ thống quản lý hoặc tích hợp.

**SYS-FR-005 — Trả lời có căn cứ**

Câu trả lời pháp lý phải cung cấp căn cứ pháp lý tương ứng khi có đủ thông tin xác minh. Hệ thống không được trình bày một nhận định pháp lý chưa có đủ căn cứ như thể đó là kết luận đã được xác minh.

#### 3.2.2 Giải thích và áp dụng pháp luật

**SYS-FR-006 — Giải thích quy định pháp luật**

Hệ thống phải hỗ trợ giải thích nội dung quy định pháp luật theo cách phù hợp với câu hỏi và đối tượng sử dụng.

**SYS-FR-007 — Áp dụng quy định vào tình huống**

Hệ thống phải hỗ trợ phân tích mối liên hệ giữa tình huống người dùng cung cấp và quy định pháp luật được truy xuất. Kết quả phải dựa trên thông tin hiện có và không được khẳng định vượt quá mức độ căn cứ hỗ trợ.

**SYS-FR-008 — Hỗ trợ nhu cầu của người dùng phổ thông và luật sư**

Hệ thống cần phục vụ cả nhu cầu giải thích ngắn gọn, dễ hiểu của người dùng phổ thông và nhu cầu phân tích chuyên sâu hơn của luật sư. Mức độ chi tiết có thể phụ thuộc vào câu hỏi, ngữ cảnh và khả năng của phiên bản triển khai.

**SYS-FR-009 — Thông báo thiếu thông tin hoặc căn cứ**

Khi thông tin đầu vào hoặc căn cứ pháp lý chưa đủ để đưa ra kết luận đáng tin cậy, hệ thống phải thông báo giới hạn đó và đề nghị người dùng bổ sung thông tin cần thiết hoặc tham khảo nguồn pháp lý phù hợp.

#### 3.2.3 Kiểm chứng căn cứ pháp lý và trích dẫn

**SYS-FR-010 — Kiểm chứng trích dẫn do hệ thống tạo ra**

Hệ thống phải hỗ trợ kiểm tra sự phù hợp giữa trích dẫn pháp lý trong câu trả lời và nội dung mà trích dẫn đó được dùng để hỗ trợ.

**SYS-FR-011 — Kiểm chứng nội dung do người dùng cung cấp**

Hệ thống phải hỗ trợ tiếp nhận nhận định, trích dẫn hoặc căn cứ pháp lý do người dùng cung cấp để kiểm tra mức độ phù hợp với nguồn pháp luật được truy xuất.

**SYS-FR-012 — Liên kết nguồn pháp lý**

Khi thông tin nguồn có sẵn, hệ thống phải cung cấp thông tin nhận diện văn bản pháp luật và liên kết đến văn bản gốc hoặc nguồn pháp lý tương ứng. Khả năng cung cấp liên kết phụ thuộc vào dữ liệu và nguồn truy xuất hiện có.

**SYS-FR-013 — Xác định hiệu lực và thời điểm áp dụng**

Hệ thống phải sử dụng thông tin về tình trạng pháp lý và thời điểm áp dụng của văn bản khi đánh giá căn cứ pháp lý. Nếu người dùng không nêu thời điểm cần xem xét, hệ thống ưu tiên pháp luật có hiệu lực tại thời điểm đặt câu hỏi. Nếu người dùng chỉ định một thời điểm khác, hệ thống cần xem xét quy định áp dụng tại thời điểm đó trong phạm vi dữ liệu cho phép.

**SYS-FR-014 — Kiểm tra căn cứ sau khi tạo câu trả lời**

Quy trình xử lý cần có bước kiểm tra căn cứ và nội dung sau khi tạo câu trả lời. Phạm vi và phương pháp kiểm tra cụ thể sẽ được quyết định dựa trên pipeline tham khảo, khả năng kỹ thuật và phạm vi MVP.

**SYS-FR-015 — Xử lý kết quả kiểm chứng không đạt**

Khi phát hiện trích dẫn không hỗ trợ nhận định tương ứng, hệ thống cần thử điều chỉnh hoặc tạo lại kết quả nếu khả thi. Nếu vẫn không thể xác minh sau giới hạn xử lý được cấu hình, hệ thống phải loại bỏ nội dung không được hỗ trợ hoặc từ chối đưa ra kết luận nếu không còn đủ căn cứ cho câu trả lời.

**SYS-FR-016 — Phân biệt nội dung đã xác minh và nội dung chưa xác minh**

Hệ thống phải tránh trình bày nội dung chưa được xác minh như một căn cứ pháp lý đã được kiểm chứng. Nếu kết quả chỉ xác minh được một phần, hệ thống cần giới hạn câu trả lời ở phần có đủ căn cứ hoặc thông báo rõ rằng chưa thể kết luận.

#### 3.2.4 Quản lý dữ liệu pháp luật

**SYS-FR-017 — Thu thập dữ liệu pháp luật**

Hệ thống phải hỗ trợ thu thập dữ liệu pháp luật từ các nguồn công khai phù hợp. Phương thức thu thập cụ thể, bao gồm việc sử dụng API hoặc xử lý trang web và tài liệu công khai, sẽ phụ thuộc vào nguồn dữ liệu thực tế.

**SYS-FR-018 — Quản lý thông tin nguồn**

Dữ liệu pháp luật phải có thông tin nguồn để hỗ trợ truy xuất và kiểm tra tính xác thực. Khi có dữ liệu tương ứng, hệ thống cần lưu thông tin liên kết đến văn bản gốc.

**SYS-FR-019 — Quản lý thời điểm cập nhật**

Hệ thống phải ghi nhận thời điểm dữ liệu pháp luật được thu thập hoặc cập nhật thành công để hỗ trợ đánh giá tính mới của dữ liệu.

**SYS-FR-020 — Quản lý tình trạng pháp lý và lịch sử thay đổi**

Hệ thống cần quản lý thông tin về tình trạng hiệu lực và lịch sử sửa đổi, bổ sung, thay thế hoặc bãi bỏ văn bản trong phạm vi dữ liệu thu thập được.

**SYS-FR-021 — Cập nhật dữ liệu định kỳ**

Hệ thống cần hỗ trợ định hướng cập nhật dữ liệu pháp luật hằng ngày. Lịch chạy cụ thể và phạm vi cập nhật sẽ phụ thuộc vào khả năng truy cập nguồn dữ liệu và phương thức thu thập được lựa chọn.

**SYS-FR-022 — Bảo toàn dữ liệu khi cập nhật thất bại**

Quá trình cập nhật không được làm mất hoặc khiến bộ dữ liệu đang sử dụng trở nên không nhất quán chỉ vì lần cập nhật mới thất bại. Hệ thống phải tiếp tục sử dụng bộ dữ liệu cập nhật thành công gần nhất.

**SYS-FR-023 — Theo dõi hoạt động cập nhật**

Hệ thống cần ghi nhận trạng thái và lỗi của các hoạt động cập nhật dữ liệu để hỗ trợ quản trị, kiểm tra và khắc phục sự cố.

#### 3.2.5 Quản trị và kiểm soát truy cập

**SYS-FR-024 — Giao diện quản trị tối thiểu**

Hệ thống phải cung cấp các chức năng quản trị tối thiểu phục vụ việc vận hành, theo dõi cập nhật dữ liệu và hỗ trợ đánh giá chất lượng AI.

**SYS-FR-025 — Phân biệt vai trò người dùng**

Hệ thống cần phân biệt các vai trò người dùng phổ thông, luật sư và quản trị viên để hỗ trợ kiểm soát chức năng và dữ liệu phù hợp với phạm vi triển khai.

**SYS-FR-026 — Quản lý tài khoản luật sư**

Phiên bản dự kiến hỗ trợ cấp tài khoản luật sư theo cơ chế được quản trị viên hoặc nhóm vận hành thiết lập. Cơ chế xác thực và quy trình cấp, thu hồi tài khoản sẽ được cụ thể hóa ở SRS.

**SYS-FR-027 — Quản lý lịch sử hội thoại**

Hệ thống cần hỗ trợ các chức năng quản lý lịch sử hội thoại trong phạm vi phù hợp với cơ chế tài khoản được triển khai. Việc lưu lịch sử phải tuân theo các yêu cầu bảo vệ dữ liệu.

**SYS-FR-028 — Xóa lịch sử hội thoại**

Hệ thống cần hỗ trợ xóa lịch sử hội thoại theo phạm vi chức năng được triển khai, đặc biệt đối với lịch sử gắn với tài khoản luật sư. Cách xử lý dữ liệu trong bản sao lưu và nhật ký cần được xác định ở thiết kế chi tiết.

**SYS-FR-029 — Quản lý chất lượng AI**

Hệ thống cần hỗ trợ nhóm quản trị thực hiện hoặc theo dõi hoạt động đánh giá chất lượng câu trả lời và căn cứ pháp lý bằng bộ dữ liệu đánh giá của dự án.

#### 3.2.6 Xử lý lỗi và ghi nhật ký

**SYS-FR-030 — Thông báo lỗi cho người dùng**

Khi yêu cầu không thể được xử lý do lỗi dịch vụ AI, lỗi truy xuất dữ liệu hoặc lỗi hệ thống, hệ thống phải thông báo trạng thái phù hợp và không giả lập rằng yêu cầu đã được xử lý thành công.

**SYS-FR-031 — Ghi nhận lỗi và sự kiện quan trọng**

Hệ thống phải hỗ trợ ghi nhật ký các lỗi vận hành và sự kiện quan trọng, bao gồm hoạt động cập nhật dữ liệu pháp luật.

**SYS-FR-032 — Bảo vệ dữ liệu trong nhật ký**

Nội dung nhật ký phải được giới hạn ở mức cần thiết cho mục đích vận hành và xử lý sự cố. Nếu cần ghi nội dung phục vụ gỡ lỗi, hệ thống phải có biện pháp kiểm soát truy cập và hạn chế nguy cơ lộ dữ liệu.

#### 3.2.7 Các khả năng dự kiến, chưa bắt buộc cho MVP

**SYS-FR-033 — Sử dụng tài liệu người dùng cung cấp**

Hệ thống có thể hỗ trợ người dùng tải tài liệu lên để làm ngữ cảnh cho yêu cầu pháp lý. Đây là khả năng dự kiến, chưa phải yêu cầu bắt buộc của MVP; nếu triển khai, việc xử lý tài liệu phải tuân theo các yêu cầu bảo vệ dữ liệu tương ứng.

### 3.3 System External Interface Requirements (Giao diện với hệ thống bên ngoài)

#### 3.3.1 Giao diện với nguồn dữ liệu pháp luật

**SYS-IF-001 — Tiếp nhận dữ liệu từ nguồn pháp luật**

Hệ thống phải có cơ chế tiếp nhận dữ liệu từ nguồn pháp luật công khai được lựa chọn. Cơ chế tích hợp có thể dựa trên API, tải tài liệu hoặc xử lý nội dung công khai, tùy khả năng thực tế của nguồn.

**SYS-IF-002 — Xử lý lỗi nguồn dữ liệu**

Hệ thống phải xử lý trường hợp nguồn dữ liệu không thể truy cập hoặc dữ liệu không thể thu thập. Lỗi này không được làm mất bộ dữ liệu cập nhật thành công gần nhất đang được sử dụng.

**SYS-IF-003 — Bảo toàn thông tin nguồn**

Khi tiếp nhận dữ liệu, hệ thống phải duy trì thông tin nguồn và các thuộc tính cần thiết để xác định văn bản, thời điểm cập nhật và tình trạng pháp lý trong phạm vi dữ liệu có sẵn.

#### 3.3.2 Giao diện với dịch vụ AI/LLM

**SYS-IF-004 — Gửi yêu cầu xử lý AI**

Hệ thống phải có giao diện tích hợp cho phép thành phần backend gửi dữ liệu cần thiết đến dịch vụ AI được cấu hình và tiếp nhận kết quả xử lý.

**SYS-IF-005 — Giới hạn dữ liệu gửi ra ngoài**

Hệ thống chỉ được gửi dữ liệu cần thiết cho yêu cầu xử lý đến dịch vụ AI bên ngoài. Việc tích hợp phải xem xét các điều kiện bảo vệ dữ liệu phù hợp với loại dữ liệu được gửi.

**SYS-IF-006 — Hỗ trợ dịch vụ AI dự phòng**

Kiến trúc tích hợp cần cho phép cấu hình một dịch vụ AI dự phòng khi khả thi. Việc lựa chọn dịch vụ phải cân nhắc khả năng tương thích, chất lượng xử lý, chi phí và điều kiện bảo vệ dữ liệu.

**SYS-IF-007 — Xử lý kết quả lỗi hoặc không hợp lệ**

Hệ thống phải xử lý trường hợp dịch vụ AI không phản hồi, trả về lỗi hoặc không cung cấp kết quả có thể sử dụng. Các trường hợp này không được tự động coi là câu trả lời pháp lý hợp lệ.

#### 3.3.3 Giao diện người dùng và quản trị

**SYS-IF-008 — Giao diện web**

Hệ thống phải cung cấp giao diện web cho các chức năng chính dành cho người dùng phổ thông và luật sư, bao gồm gửi câu hỏi, xem câu trả lời và tiếp tục trao đổi trong hội thoại.

**SYS-IF-009 — Giao diện quản trị**

Hệ thống phải cung cấp giao diện quản trị tối thiểu cho các hoạt động quản lý và theo dõi cần thiết trong phạm vi dự án.

**SYS-IF-010 — Giao diện xác thực và tài khoản**

Nếu hệ thống sử dụng cơ chế tài khoản, giao diện xác thực phải tích hợp với thành phần quản lý tài khoản được lựa chọn. Công nghệ xác thực cụ thể chưa được quyết định ở cấp SyRS.

#### 3.3.4 Giao diện lưu trữ và các thành phần nội bộ

**SYS-IF-011 — Giao diện lưu trữ dữ liệu**

Các thành phần hệ thống phải có cơ chế trao đổi dữ liệu với hệ thống lưu trữ phục vụ dữ liệu pháp luật, thông tin hội thoại, cấu hình và nhật ký theo phạm vi triển khai.

**SYS-IF-012 — Giao diện giữa backend và AI/RAG**

Backend phải có khả năng điều phối yêu cầu đến thành phần AI/RAG và nhận lại kết quả xử lý hoặc trạng thái lỗi để phản hồi cho người dùng.

Các công nghệ, giao thức, cấu trúc thông điệp và nhà cung cấp cụ thể sẽ được xác định trong tài liệu kiến trúc và SRS sau khi nhóm lựa chọn giải pháp triển khai.

## 4. System Quality Characteristics (Yêu cầu chất lượng hệ thống)

### 4.1 Performance & Scalability (Hiệu năng & Khả năng mở rộng)

**SYS-QP-001 — Thời gian phản hồi**

Thời gian phản hồi dưới 10 giây được sử dụng làm mục tiêu ban đầu khi thử nghiệm các luồng xử lý chính. Đây chưa phải ngưỡng nghiệm thu cứng. Thời gian thực tế có thể phụ thuộc vào độ phức tạp của câu hỏi, độ dài ngữ cảnh, tốc độ truy xuất dữ liệu và dịch vụ AI.

**SYS-QP-002 — Khả năng xử lý yêu cầu**

Hệ thống cần hỗ trợ xử lý các yêu cầu pháp lý ngắn và dài trong giới hạn tài nguyên hiện có. Khi không thể xử lý yêu cầu, hệ thống phải phản hồi trạng thái phù hợp thay vì để người dùng hiểu rằng yêu cầu đã hoàn tất.

**SYS-QP-003 — Khả năng mở rộng**

Kiến trúc hệ thống cần cho phép mở rộng quy mô người dùng, dữ liệu pháp luật và thành phần AI mà không phải thiết kế lại toàn bộ hệ thống. Các phương án mở rộng cụ thể phụ thuộc vào kiến trúc được lựa chọn.

**SYS-QP-004 — Sử dụng tài nguyên phù hợp**

Giải pháp triển khai cần cân nhắc thời gian phát triển, tài nguyên tính toán và chi phí. Trong giai đoạn MVP, nhóm ưu tiên các công nghệ, mô hình và thành phần mã nguồn mở hoặc có thể sử dụng với chi phí phù hợp, nếu đáp ứng được yêu cầu chất lượng.

**SYS-QP-005 — Đánh giá hiệu năng**

Nhóm cần đo lường thời gian phản hồi của các luồng chính trong quá trình kiểm thử. Mục tiêu đánh giá chi tiết và môi trường thử nghiệm sẽ được xác định dựa trên hạ tầng thực tế.

### 4.2 Reliability, Availability & Maintainability (Độ tin cậy & Độ khả dụng)

**SYS-QR-001 — Độ tin cậy của câu trả lời pháp lý**

Hệ thống phải ưu tiên độ chính xác của căn cứ pháp lý và mức độ phù hợp giữa căn cứ với nhận định. Câu trả lời không có đủ căn cứ không được xem là thành công chỉ vì nội dung trôi chảy hoặc hợp lý về mặt ngôn ngữ.

**SYS-QR-002 — Xử lý trường hợp thiếu căn cứ**

Khi không tìm được căn cứ phù hợp hoặc thông tin đầu vào chưa đủ để kết luận, hệ thống phải thể hiện giới hạn và tránh suy đoán kết luận pháp lý.

**SYS-QR-003 — Tính nhất quán của dữ liệu**

Quá trình cập nhật dữ liệu pháp luật phải duy trì tính nhất quán của bộ dữ liệu đang phục vụ người dùng. Dữ liệu chưa sẵn sàng hoặc cập nhật chưa thành công không được làm thay đổi không kiểm soát dữ liệu đang sử dụng.

**SYS-QR-004 — Khả năng tiếp tục hoạt động khi dịch vụ AI lỗi**

Hệ thống cần hỗ trợ thử sử dụng dịch vụ AI dự phòng đã cấu hình khi dịch vụ chính gặp sự cố. Nếu các dịch vụ đều không khả dụng, hệ thống phải thông báo lỗi phù hợp.

**SYS-QR-005 — Khả năng bảo trì**

Hệ thống cần cho phép nhóm phát triển theo dõi lỗi, kiểm tra hoạt động cập nhật dữ liệu và đánh giá chất lượng AI nhằm hỗ trợ bảo trì và cải tiến.

**SYS-QR-006 — Ghi nhận và xử lý sự cố**

Các lỗi quan trọng ảnh hưởng đến xử lý yêu cầu hoặc cập nhật dữ liệu cần được ghi nhận để hỗ trợ điều tra và khắc phục.

**SYS-QR-007 — Tính sẵn sàng**

Hệ thống cần hướng đến khả năng phục vụ ổn định trong môi trường triển khai được lựa chọn. Mức sẵn sàng mục tiêu, thời gian khôi phục và mức mất dữ liệu cho phép chưa được xác định do hạ tầng triển khai chưa được quyết định.

### 4.3 Security & Safety (An ninh & An toàn hệ thống)

**SYS-QS-001 — Bảo vệ dữ liệu người dùng**

Hệ thống phải bảo vệ dữ liệu người dùng và hạn chế việc dữ liệu bị tiết lộ ngoài phạm vi xử lý cần thiết. Các biện pháp cụ thể sẽ được phân rã ở SRS và tài liệu thiết kế.

**SYS-QS-002 — Hạn chế dữ liệu gửi đến dịch vụ bên ngoài**

Khi sử dụng dịch vụ AI hoặc thành phần bên ngoài, hệ thống phải chỉ gửi dữ liệu cần thiết và xem xét điều kiện bảo vệ dữ liệu phù hợp. Việc lựa chọn dịch vụ phải tính đến nguy cơ dữ liệu người dùng bị sử dụng hoặc lưu giữ ngoài dự kiến.

**SYS-QS-003 — Bảo vệ nhật ký**

Nhật ký hệ thống phải được bảo vệ khỏi truy cập không phù hợp. Nội dung ghi nhận cần được giới hạn ở mức cần thiết; thông tin nhạy cảm không được đưa vào nhật ký nếu không cần thiết cho mục đích vận hành.

**SYS-QS-004 — Không sử dụng hội thoại người dùng thực để cải tiến sản phẩm**

Hội thoại của người dùng thực không được sử dụng cho mục đích cải tiến sản phẩm. Dữ liệu hội thoại trong môi trường trình diễn hoặc thử nghiệm có thể được sử dụng để đánh giá và cải tiến trong phạm vi phù hợp, có kiểm soát.

**SYS-QS-005 — Kiểm soát truy cập**

Hệ thống cần bảo vệ dữ liệu và chức năng theo cơ chế truy cập được triển khai. Yêu cầu phân quyền chi tiết giữa người dùng phổ thông, luật sư và quản trị viên cần được cụ thể hóa trong SRS; tại cấp SyRS, ưu tiên là ngăn truy cập trái phép và bảo vệ dữ liệu.

**SYS-QS-006 — Giới hạn quyền truy cập quản trị**

Quản trị viên chỉ nên truy cập dữ liệu cần thiết cho nhiệm vụ quản trị và đánh giá chất lượng. Khi khả thi, dữ liệu phục vụ đánh giá cần được giảm thiểu hoặc ẩn danh thông tin nhận dạng.

**SYS-QS-007 — An toàn trong sử dụng thông tin pháp lý**

Hệ thống phải thông báo rõ rằng kết quả do AI tạo ra chỉ có mục đích hỗ trợ tìm hiểu và phân tích pháp luật, không thay thế luật sư hoặc tư vấn pháp lý chuyên nghiệp. Hệ thống cần khuyến khích người dùng kiểm tra văn bản gốc khi sử dụng kết quả cho các quyết định quan trọng.

**SYS-QS-008 — Tránh kết luận pháp lý không được hỗ trợ**

Hệ thống phải có cơ chế xử lý khi không đủ căn cứ, trích dẫn không hỗ trợ nhận định hoặc không thể xác minh kết quả. Trong các trường hợp này, hệ thống phải giới hạn nội dung hoặc từ chối kết luận thay vì tạo ra mức độ chắc chắn không phù hợp.

**SYS-QS-009 — Tuân thủ điều kiện sử dụng dữ liệu và dịch vụ**

Việc thu thập dữ liệu pháp luật và tích hợp dịch vụ AI phải xem xét quyền sử dụng dữ liệu, điều kiện của nguồn cung cấp và các quy định bảo vệ dữ liệu áp dụng. Các nghĩa vụ pháp lý cụ thể cần được nhóm xác minh trước khi triển khai cho người dùng thực tế.

## 5. System Design Constraints & Standards Compliance

**SYS-DC-001 — Thời gian phát triển**

Phiên bản đầu tiên được xây dựng trong khuôn khổ dự án nhóm với thời gian dự kiến khoảng hai tháng. Phạm vi triển khai cần ưu tiên các chức năng cốt lõi và các luồng đủ để trình bày, kiểm thử và đánh giá.

**SYS-DC-002 — Hạn chế về chi phí và tài nguyên**

Do ngân sách và hạ tầng chưa được xác định đầy đủ, giải pháp cần ưu tiên các công nghệ mã nguồn mở, mô hình có thể tự triển khai hoặc dịch vụ có chi phí phù hợp, miễn là đáp ứng các yêu cầu về chất lượng và bảo vệ dữ liệu.

**SYS-DC-003 — Kiến trúc tổng thể**

Kiến trúc định hướng gồm giao diện web, backend, thành phần AI/RAG và dữ liệu pháp luật. Đây là định hướng ở cấp hệ thống; việc phân tách dịch vụ, lựa chọn công nghệ và phương thức triển khai vẫn cần được xác định.

**SYS-DC-004 — Nguồn dữ liệu pháp luật**

Hệ thống hướng đến sử dụng nguồn pháp luật công khai của cơ quan có thẩm quyền. Phương thức thu thập và nguồn cụ thể chưa được chốt; nhóm cần đánh giá khả năng truy cập, độ tin cậy, độ mới và điều kiện sử dụng của nguồn dữ liệu được chọn.

**SYS-DC-005 — Lựa chọn dịch vụ AI**

Hệ thống sử dụng dịch vụ AI thông qua tích hợp nội bộ, không yêu cầu người dùng cuối tự cung cấp API key. Việc lựa chọn dịch vụ phải cân nhắc chất lượng câu trả lời pháp lý, khả năng tích hợp, chi phí và điều kiện bảo vệ dữ liệu.

**SYS-DC-006 — Tham khảo nghiên cứu L-MARS**

Nhóm sử dụng L-MARS làm tài liệu tham khảo cho định hướng quy trình và kiến trúc xử lý câu hỏi pháp lý. Việc áp dụng cụ thể phải phù hợp với phạm vi, dữ liệu, nguồn lực và thời gian phát triển của Tillegal; không bắt buộc sao chép toàn bộ phương pháp của nghiên cứu.

**SYS-DC-007 — Ngôn ngữ**

Giao diện và nội dung hỗ trợ của phiên bản trong phạm vi tài liệu sử dụng tiếng Việt.

**SYS-DC-008 — Tiêu chuẩn và quy định liên quan**

Tài liệu yêu cầu được xây dựng theo định hướng ISO/IEC/IEEE 29148:2018. Nhóm cần tiếp tục xác định và rà soát các quy định pháp luật, điều kiện sử dụng dữ liệu và yêu cầu bảo vệ dữ liệu có liên quan trước khi đưa hệ thống vào sử dụng thực tế. Chưa có cơ sở để tuyên bố hệ thống đã đáp ứng đầy đủ mọi nghĩa vụ pháp lý hoặc tiêu chuẩn liên quan.

**SYS-DC-009 — Phân biệt yêu cầu hệ thống và quyết định triển khai**

Các lựa chọn như framework, cơ sở dữ liệu, vector database, mô hình nhúng, mô hình ngôn ngữ, giao thức tích hợp và nền tảng triển khai sẽ được quyết định trong tài liệu kiến trúc và SRS. SyRS không cố định các lựa chọn này khi chưa có quyết định chính thức.

## 6. System Verification and Validation Provisions

Việc xác minh và thẩm định hệ thống cần đánh giá cả khả năng thực hiện chức năng, độ tin cậy của kết quả pháp lý và mức độ phù hợp với nhu cầu của người dùng.

**SYS-VV-001 — Xác minh các luồng chức năng chính**

Nhóm cần kiểm thử các luồng chính, bao gồm gửi câu hỏi, trao đổi nhiều lượt, truy xuất căn cứ pháp lý, tạo câu trả lời, kiểm chứng trích dẫn và xử lý trường hợp không đủ căn cứ.

**SYS-VV-002 — Xác minh giao diện tích hợp**

Nhóm cần kiểm thử khả năng tích hợp với nguồn dữ liệu pháp luật và dịch vụ AI, bao gồm tình huống dịch vụ không khả dụng, lỗi truy xuất, phản hồi không hợp lệ và các trường hợp cần thông báo lỗi.

**SYS-VV-003 — Xác minh quá trình cập nhật dữ liệu**

Nhóm cần kiểm tra khả năng cập nhật dữ liệu pháp luật và bảo toàn bộ dữ liệu đang sử dụng khi quá trình cập nhật thất bại.

**SYS-VV-004 — Đánh giá chất lượng câu trả lời pháp lý**

Nhóm cần sử dụng bộ dữ liệu đánh giá hiện có để đánh giá câu trả lời theo các tiêu chí ưu tiên:

1. Tính chính xác của căn cứ pháp lý và trích dẫn.
2. Mức độ phù hợp giữa căn cứ và tình huống pháp lý.
3. Tính rõ ràng, phù hợp của nội dung giải thích.
4. Mức độ đầy đủ của câu trả lời trong phạm vi câu hỏi.

Một câu trả lời từ chối kết luận vì thiếu căn cứ, đồng thời giải thích giới hạn phù hợp, có thể được xem là hành vi đúng nếu phù hợp với dữ liệu và tình huống kiểm thử.

**SYS-VV-005 — Kiểm tra tính xác minh được của trích dẫn**

Nhóm cần kiểm tra xem trích dẫn có xác định được nguồn pháp lý hay không, nguồn có hỗ trợ nhận định tương ứng hay không và thông tin hiệu lực có phù hợp với thời điểm cần xem xét hay không.

**SYS-VV-006 — Kiểm thử lỗi và khôi phục**

Nhóm cần kiểm thử các trường hợp lỗi quan trọng, bao gồm dịch vụ AI chính và dự phòng không khả dụng, nguồn dữ liệu không truy cập được và cập nhật dữ liệu thất bại.

**SYS-VV-007 — Kiểm thử bảo vệ dữ liệu và truy cập**

Nhóm cần kiểm tra các rủi ro truy cập trái phép, khả năng lộ dữ liệu trong quá trình tích hợp và việc bảo vệ nhật ký trong phạm vi khả thi của dự án.

**SYS-VV-008 — Đánh giá hiệu năng**

Nhóm cần đo thời gian phản hồi của các luồng chính trong môi trường thử nghiệm. Mục tiêu dưới 10 giây được sử dụng làm chỉ báo ban đầu, không phải tiêu chí nghiệm thu cứng khi chưa có điều kiện đo và cấu hình thử nghiệm thống nhất.

**SYS-VV-009 — Xác minh theo phạm vi và nguồn lực**

Mức độ kiểm thử chi tiết sẽ phụ thuộc vào thời gian, hạ tầng và nguồn lực của nhóm. Nhóm cần ưu tiên kiểm thử các luồng chính và lỗi có thể ảnh hưởng nghiêm trọng đến tính chính xác pháp lý, tính nhất quán dữ liệu hoặc việc bảo vệ dữ liệu.

**SYS-VV-010 — Xử lý lỗi nghiêm trọng trước khi triển khai**

Nhóm cần cố gắng xử lý các lỗi nghiêm trọng được phát hiện trước khi triển khai phiên bản thử nghiệm hoặc trình diễn. Quyết định về mức độ sẵn sàng của hệ thống sẽ dựa trên kết quả đánh giá, nguồn lực thực tế và sự thống nhất của nhóm; tài liệu này không thiết lập một cổng nghiệm thu định lượng cố định khi chưa có tiêu chí được thống nhất.

**SYS-VV-011 — Đối chiếu với yêu cầu cấp trên**

Kết quả xác minh và thẩm định cần được đối chiếu với BRS, OpsCon, StRS và các yêu cầu trong SyRS. Các yêu cầu chi tiết ở SRS cần được liên kết với yêu cầu hệ thống tương ứng để hỗ trợ truy vết và kiểm thử.

**SYS-VV-012 — Ghi nhận giới hạn của phiên bản**

Những chức năng chưa triển khai, chưa kiểm thử đầy đủ hoặc chưa đạt kỳ vọng cần được ghi nhận để nhóm đánh giá và quyết định cải tiến theo thời gian, nguồn lực và kết quả thử nghiệm.