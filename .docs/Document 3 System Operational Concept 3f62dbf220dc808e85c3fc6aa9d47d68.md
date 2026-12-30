# Document 3: System Operational Concept

Create by: Alpha Tùng
Created time: October 11, 2026 10:51 AM
Last edited by: Trang Thuỳ
Last updated time: October 12, 2026 4:20 PM

# Tillegal — Vietnamese Legal AI Assistant

**Phiên bản:** 1.0 — Bản dự thảo

**Trạng thái:** Dự thảo theo kết quả phỏng vấn nhóm dự án

**Cơ sở xây dựng:** ISO/IEC/IEEE 29148:2018 và tài liệu BRS của Tillegal

---

# 1. Introduction

## 1.1 Purpose

Tài liệu Operational Concept Description (OpsCon) mô tả quan niệm vận hành của hệ thống Tillegal, bao gồm bối cảnh sử dụng, các nhóm người dùng, môi trường vận hành, hoạt động nghiệp vụ, các kịch bản vận hành đầu cuối và những tác động dự kiến khi đưa hệ thống vào sử dụng.

Tài liệu nhằm:

- Thống nhất cách hiểu về hoạt động của Tillegal trong giai đoạn MVP, demo và thử nghiệm.
- Xác định mối quan hệ giữa người dùng, nhóm quản lý hệ thống, dữ liệu pháp luật và các dịch vụ AI được tích hợp.
- Làm cơ sở cho việc phát triển các tài liệu kỹ thuật và yêu cầu hệ thống ở những giai đoạn tiếp theo.
- Phân biệt phạm vi vận hành hiện tại với định hướng phát triển khi Tillegal chuyển sang phục vụ người dùng thực tế.

OpsCon tập trung vào **cách hệ thống được sử dụng và vận hành**, không quy định chi tiết về kiến trúc phần mềm, thuật toán AI, cấu trúc cơ sở dữ liệu, API hoặc cấu hình triển khai kỹ thuật.

Tài liệu được xây dựng theo định hướng của ISO/IEC/IEEE 29148:2018 về kỹ nghệ yêu cầu. Việc sử dụng tiêu chuẩn làm cơ sở tham chiếu không đồng nghĩa tài liệu đã được đánh giá hoặc chứng nhận tuân thủ đầy đủ tiêu chuẩn.

## 1.2 Scope

Tillegal là hệ thống trợ lý AI pháp lý tập trung vào pháp luật Việt Nam, hỗ trợ người dùng tìm hiểu quy định pháp luật, phân tích tình huống pháp lý và kiểm tra căn cứ pháp lý.

Phạm vi chức năng chính bao gồm:

- **Legal Q&A:** Hỏi đáp về quy định pháp luật bằng ngôn ngữ tự nhiên.
- **Legal Advice:** Hỗ trợ phân tích tình huống dựa trên thông tin người dùng cung cấp và các căn cứ pháp luật liên quan.
- **Legal Citation Verification:** Kiểm tra tính chính xác và mức độ phù hợp của trích dẫn pháp luật đối với nội dung được viện dẫn.

Đối tượng sử dụng chính gồm người dùng phổ thông và luật sư. Hệ thống có thêm vai trò quản trị viên phục vụ quản lý dữ liệu và đánh giá chất lượng AI.

Phạm vi vận hành được chia thành hai định hướng:

**Giai đoạn MVP, demo và thử nghiệm**

- Triển khai hệ thống web để nhóm dự án trình diễn và đánh giá.
- Cho phép người dùng truy cập thông qua trình duyệt web.
- Sử dụng bộ dữ liệu pháp luật được quản lý và cập nhật theo kế hoạch.
- Thực hiện đánh giá chất lượng bằng bộ dữ liệu và tiêu chí đánh giá đã xây dựng.
- Có thể giới thiệu hệ thống trên các nhóm hoặc nền tảng bên ngoài để người dùng tự trải nghiệm.

**Định hướng phục vụ người dùng thực tế**

- Tiếp tục cung cấp các chức năng trợ lý AI pháp lý qua web.
- Mở rộng phạm vi dữ liệu và khả năng phục vụ khi nhóm xác nhận hệ thống đủ ổn định.
- Hoàn thiện các hoạt động quản lý dữ liệu, bảo vệ thông tin và vận hành phù hợp với quy mô sử dụng thực tế.

MVP không mặc nhiên bao phủ toàn bộ hệ thống pháp luật Việt Nam. Phạm vi hỗ trợ được xác định theo dữ liệu thực tế và kết quả đánh giá có thể chứng minh.

Ngoài phạm vi OpsCon này là các đặc tả chi tiết về thuật toán truy xuất và sinh câu trả lời, cấu hình mô hình, thiết kế API, cấu trúc dữ liệu, thông số hiệu năng định lượng và biện pháp triển khai bảo mật ở cấp kỹ thuật.

## 1.3 Operational Vision

Tillegal hướng đến trở thành một dịch vụ trợ lý AI pháp lý có thể tiếp cận qua web, hỗ trợ hai nhóm đối tượng với mục đích sử dụng khác nhau.

Đối với người dùng phổ thông, Tillegal đóng vai trò chatbot hỏi đáp và tư vấn thông tin pháp lý. Hệ thống giúp người dùng hiểu các quy định liên quan đến vấn đề của mình, nhận biết căn cứ pháp luật và hiểu những giới hạn của thông tin hiện có. Hệ thống không thay thế luật sư và không định hướng người dùng phổ thông bằng các chiến lược hành động pháp lý như một luật sư đại diện.

Đối với luật sư, Tillegal đóng vai trò trợ lý AI hỗ trợ nghiên cứu pháp luật, phân tích tình huống nhiều lượt và kiểm tra căn cứ pháp lý. Luật sư vẫn chịu trách nhiệm chuyên môn đối với việc thẩm định, lựa chọn và sử dụng kết quả do AI cung cấp.

Về vận hành, hệ thống được phát triển theo lộ trình từ demo và đánh giá nội bộ đến khả năng phục vụ người dùng thực tế. Nhóm dự án hiện kiêm nhiệm các hoạt động quản lý hệ thống, cập nhật dữ liệu và đánh giá AI; chưa có cơ cấu nhân sự chuyên trách như một doanh nghiệp đang vận hành dịch vụ thương mại.

Tầm nhìn vận hành dựa trên các nguyên tắc:

1. Ưu tiên tính chính xác của căn cứ pháp lý và khả năng kiểm chứng nguồn.
2. Không đưa ra kết luận thiếu căn cứ chỉ để hoàn thành câu trả lời.
3. Xem xét hiệu lực, thời điểm áp dụng và sự phù hợp của quy định đối với tình huống.
4. Công khai các giới hạn của phạm vi dữ liệu và khả năng kết luận.
5. Bảo vệ câu hỏi, lịch sử hội thoại, tài liệu người dùng và thông tin có khả năng định danh.
6. Chỉ chuyển sang phục vụ người dùng thực tế khi nhóm dự án xác nhận hệ thống đủ ổn định.

---

# 2. Referenced Documents

Các tài liệu sau được sử dụng hoặc dự kiến sử dụng làm cơ sở cho việc xác định và triển khai quan niệm vận hành.

| Tài liệu | Vai trò |
| --- | --- |
| ISO/IEC/IEEE 29148:2018 — Requirements Engineering | Cơ sở tham chiếu cho việc xây dựng tài liệu yêu cầu và mô tả quan niệm vận hành. |
| Business Requirements Specification (BRS) của Tillegal | Xác định mục tiêu nghiệp vụ, đối tượng sử dụng, phạm vi chức năng, các rủi ro và yêu cầu ở cấp nghiệp vụ. |
| System Requirements Specification (SRS) của Tillegal | Dự kiến đặc tả các yêu cầu hệ thống, giao diện và hành vi hệ thống ở mức chi tiết hơn. |
| Tài liệu kiến trúc hệ thống Tillegal | Dự kiến mô tả cấu trúc các thành phần và quan hệ giữa chúng. |
| Tài liệu kế hoạch phát triển dự án | Cơ sở lập kế hoạch thực hiện, phân công công việc và tổ chức các giai đoạn phát triển. |
| Bộ dữ liệu và tài liệu đánh giá AI | Cơ sở đánh giá chất lượng Legal Q&A, Legal Advice và Legal Citation Verification. |
| Tài liệu nguồn dữ liệu pháp luật | Xác định nguồn, phạm vi, cách cập nhật và thông tin cần thiết để quản lý dữ liệu pháp luật. |
| Tài liệu về bảo vệ dữ liệu và quy định pháp luật áp dụng | Cần được xác định và nghiên cứu trước khi hệ thống chuyển sang phục vụ người dùng thực tế. |

Danh mục trên là danh mục tham chiếu phục vụ xây dựng OpsCon. Các tài liệu kỹ thuật hoặc chính sách chưa hoàn thiện cần được bổ sung khi dự án phát triển.

---

# 3. Operational Policies and Constraints

## 3.1 Operational Constraints

### 3.1.1 Ràng buộc về giai đoạn phát triển

Tillegal hiện là dự án học thuật được định hướng phát triển theo cách tiếp cận sản phẩm hướng đến người dùng và doanh nghiệp. Vì vậy:

- Nhóm dự án trực tiếp quản lý và quyết định phạm vi phát triển.
- Hoạt động vận hành chủ yếu phục vụ phát triển, demo và thử nghiệm.
- Chưa giả định có đội ngũ vận hành, hỗ trợ khách hàng hoặc chuyên gia pháp lý chuyên trách.
- Việc triển khai các quy trình vận hành nâng cao phụ thuộc vào thời gian, nguồn lực và năng lực thực tế của nhóm.
- Việc chuyển sang phục vụ người dùng thực tế cần được xem là một bước phát triển tiếp theo, không phải trạng thái đã được xác nhận của MVP.

### 3.1.2 Ràng buộc về dữ liệu pháp luật

Chất lượng câu trả lời phụ thuộc vào phạm vi, tính chính xác, tính cập nhật và khả năng truy xuất dữ liệu pháp luật.

Hệ thống dự kiến cập nhật dữ liệu theo lịch hằng ngày. Hoạt động cập nhật có thể được tự động hóa, đồng thời cần có cơ chế phát hiện hoặc thông báo lỗi để nhóm có thể kiểm tra và xử lý.

Các nguyên tắc vận hành gồm:

- Ưu tiên nguồn dữ liệu pháp luật chính thức và nguồn có quyền sử dụng phù hợp.
- Kiểm tra trạng thái hiệu lực, văn bản sửa đổi hoặc thay thế và thời điểm áp dụng trước khi đưa dữ liệu cập nhật vào sử dụng.
- Không mặc nhiên coi văn bản có nội dung tương tự là căn cứ phù hợp nhất cho mọi tình huống.
- Khi cập nhật thất bại, giữ lại bộ dữ liệu gần nhất đã cập nhật thành công.
- Phạm vi hỗ trợ phải phản ánh khả năng thực tế của dữ liệu và kết quả đánh giá.

### 3.1.3 Ràng buộc về nhân sự

Nhóm dự án hiện kiêm nhiệm các hoạt động quản lý hệ thống, kiểm tra nguồn dữ liệu và đánh giá AI. Chưa có phân công chính thức cho các vị trí chuyên trách như quản trị hạ tầng, quản lý dữ liệu pháp luật, giám sát chất lượng AI hoặc hỗ trợ người dùng.

Do đó, OpsCon không giả định có quy trình xử lý nghiệp vụ yêu cầu nhiều bộ phận chuyên biệt hoặc có nhân sự tiếp nhận và giải quyết các khiếu nại về kết luận pháp lý.

### 3.1.4 Ràng buộc về môi trường triển khai

Hệ thống được triển khai dưới dạng dịch vụ web trên hạ tầng phù hợp, có thể là cloud hoặc nền tảng triển khai khác.

Trong phạm vi hiện tại:

- Chưa chốt nhà cung cấp hạ tầng cụ thể.
- Các hoạt động phát triển, kiểm tra và trình diễn chưa được phân tách thành các môi trường triển khai độc lập.
- Có định hướng sử dụng CI/CD, nhưng mức độ tự động hóa phụ thuộc năng lực thực hiện của nhóm.
- Chưa đặt mục tiêu SLA hoặc chỉ tiêu thời gian phản hồi định lượng; hệ thống cần có thời gian phản hồi hợp lý đối với người dùng.

### 3.1.5 Ràng buộc về dịch vụ AI bên ngoài

Tillegal có thể sử dụng mô hình ngôn ngữ lớn (LLM) và các dịch vụ AI liên quan.

Định hướng lựa chọn là ưu tiên mô hình có thể tự triển khai nếu đáp ứng yêu cầu chất lượng và năng lực vận hành. Nếu cần sử dụng dịch vụ bên thứ ba, dịch vụ đó phải đáp ứng các điều kiện bảo vệ dữ liệu phù hợp.

Khi một dịch vụ AI thiết yếu không khả dụng, hệ thống thông báo tình trạng tạm thời không khả dụng thay vì cố tạo câu trả lời khi không thể thực hiện xử lý cần thiết.

### 3.1.6 Ràng buộc về phạm vi hỗ trợ người dùng

Hệ thống hoạt động bằng tiếng Việt trong phạm vi MVP.

Người dùng phổ thông và luật sư có phạm vi quyền truy cập và cách hỗ trợ khác nhau. Chi tiết phân quyền cần được đặc tả trong tài liệu yêu cầu hệ thống, dựa trên định hướng đã thống nhất trong BRS và OpsCon.

Việc tải tài liệu lên để bổ sung ngữ cảnh cho câu hỏi đang được xem xét; phạm vi, điều kiện và cách xử lý tài liệu chưa được chốt.

## 3.2 Regulatory and Safety Policies

### 3.2.1 Nguyên tắc cung cấp thông tin pháp lý

Tillegal phải thể hiện rõ tính chất của một hệ thống AI hỗ trợ tìm hiểu và phân tích thông tin pháp lý, không phải sự thay thế cho luật sư.

Các câu trả lời cần có căn cứ pháp lý có thể kiểm chứng. Việc trích dẫn đúng một văn bản nhưng văn bản đó không hỗ trợ cho nhận định được đưa ra vẫn được xem là lỗi về chất lượng pháp lý.

Khi không đủ căn cứ để kết luận, hệ thống cần yêu cầu bổ sung thông tin hoặc từ chối kết luận. Không được tự tạo căn cứ hoặc đưa ra kết luận chắc chắn khi dữ liệu hiện có không hỗ trợ kết luận đó.

Các cảnh báo hướng đến người dùng bao gồm:

- AI không thay thế luật sư.
- Người dùng cần kiểm tra văn bản pháp luật gốc trước khi sử dụng kết quả cho các mục đích quan trọng.

### 3.2.2 Bảo vệ dữ liệu và quyền riêng tư

Các loại dữ liệu cần được bảo vệ bao gồm:

- Câu hỏi và nội dung hội thoại của người dùng.
- Lịch sử hội thoại gắn với tài khoản.
- Tài liệu do người dùng cung cấp, nếu chức năng tải tài liệu được triển khai.
- Thông tin định danh và thông tin có thể tiết lộ danh tính người dùng.
- Dữ liệu pháp lý nội bộ và dữ liệu phục vụ đánh giá của nhóm.

Việc lưu trữ, truy cập và sử dụng dữ liệu phải phù hợp với mục đích vận hành và các quy định pháp luật áp dụng.

Trong giai đoạn demo, dữ liệu hội thoại có thể được xem xét sử dụng cho mục đích cải tiến sản phẩm. Đối với định hướng vận hành thực tế, nhóm hiện không dự kiến sử dụng dữ liệu hội thoại để cải tiến sản phẩm. Việc sử dụng dữ liệu cho các mục đích khác, chẳng hạn liên hệ người dùng, cần được xem xét riêng và thông báo trước theo định hướng đã trao đổi.

Chính sách đồng ý, từ chối, thời hạn lưu trữ, xóa dữ liệu và các nghĩa vụ cụ thể theo pháp luật hiện vẫn cần được xác định chi tiết.

### 3.2.3 Quản lý dữ liệu pháp luật

Dữ liệu pháp luật đưa vào sử dụng phải có nguồn gốc phù hợp và được kiểm tra theo quy trình quản lý dữ liệu của nhóm.

Việc cập nhật không được làm mất bộ dữ liệu gần nhất đã cập nhật thành công chỉ vì một lần cập nhật mới thất bại. Cần có cơ chế báo lỗi hoặc cho phép thực hiện lại quá trình cập nhật.

### 3.2.4 Quy định pháp luật cần nghiên cứu thêm

Các văn bản pháp luật, nghĩa vụ tuân thủ và chính sách nội bộ áp dụng cụ thể cho hoạt động thu thập dữ liệu, xử lý dữ liệu cá nhân, sử dụng dịch vụ AI bên ngoài và vận hành dịch vụ web chưa được xác định đầy đủ trong giai đoạn lập OpsCon.

Vì vậy, tài liệu này chỉ xác lập các nguyên tắc vận hành cần tuân thủ, không tuyên bố Tillegal đã đáp ứng đầy đủ mọi yêu cầu pháp lý liên quan. Việc rà soát các quy định áp dụng là công việc cần thực hiện trước khi chuyển sang phục vụ người dùng thực tế.

---

# 4. Current Operational Situation

Trước khi Tillegal được đưa vào sử dụng, việc tìm hiểu pháp luật và kiểm tra căn cứ pháp lý có thể được thực hiện bằng cách:

- Tìm kiếm thủ công trên các nguồn thông tin pháp luật.
- Đọc và đối chiếu nội dung văn bản pháp luật.
- Sử dụng chatbot phổ thông để hỗ trợ giải thích hoặc phân tích câu hỏi.
- Tự kiểm tra tính phù hợp của căn cứ pháp lý đối với tình huống.

Các phương pháp trên có thể hỗ trợ người dùng tiếp cận thông tin, nhưng vẫn đòi hỏi người sử dụng tự xác minh nguồn, kiểm tra hiệu lực văn bản và đánh giá mức độ phù hợp của kết luận.

Tillegal được phát triển để hỗ trợ các hoạt động này trong một giao diện thống nhất, với khả năng trả lời câu hỏi pháp lý, phân tích tình huống và kiểm tra trích dẫn.

Ở cấp tổ chức, nhóm dự án đã xác định các nguồn dữ liệu pháp luật và có bộ dữ liệu cùng phương pháp đánh giá cho các chức năng chính. Hoạt động phát triển dự kiến kết hợp việc xây dựng hệ thống với kiểm thử và cải tiến dựa trên kết quả đánh giá.

Tuy nhiên, ở giai đoạn hiện tại:

- Hệ thống chưa được xác định là dịch vụ thương mại đang vận hành.
- Chưa có chương trình thử nghiệm chính thức với nhóm luật sư hoặc người dùng được tuyển chọn riêng.
- Việc giới thiệu cho người dùng bên ngoài có thể được thực hiện thông qua các nhóm hoặc nền tảng khác.
- Nhóm dự án chưa có bộ phận chuyên trách để xử lý yêu cầu hỗ trợ khách hàng hoặc khiếu nại về kết luận pháp lý.
- Quy trình vận hành kỹ thuật và quy trình đánh giá chất lượng còn phụ thuộc vào năng lực thực tế của nhóm.

Như vậy, Tillegal chuyển hoạt động tìm kiếm và nghiên cứu pháp luật từ các thao tác rời rạc sang một dịch vụ AI hỗ trợ có tổ chức hơn, nhưng trách nhiệm kiểm tra và sử dụng kết quả pháp lý vẫn thuộc về người dùng.

---

# 5. Description of Proposed System Operations

## 5.1 Operational Environment

### 5.1.1 Môi trường sử dụng

Tillegal được cung cấp qua giao diện web và sử dụng tiếng Việt trong phạm vi MVP. Người dùng truy cập hệ thống bằng trình duyệt web; không yêu cầu một nền tảng ứng dụng riêng biệt trong phạm vi hiện tại.

Hệ thống hướng đến hai nhóm sử dụng chính:

- Người dùng phổ thông cần tìm hiểu hoặc phân tích vấn đề pháp lý.
- Luật sư cần trợ lý AI phục vụ nghiên cứu và kiểm tra căn cứ pháp lý.

### 5.1.2 Hạ tầng vận hành

Hệ thống được triển khai trên hạ tầng cloud hoặc nền tảng phù hợp khác. Nhà cung cấp và cấu hình cụ thể chưa được quyết định.

Môi trường triển khai hiện tại được sử dụng chung cho các hoạt động của nhóm. Việc tách biệt môi trường phát triển, kiểm thử và phục vụ thực tế chưa thuộc phạm vi đã xác nhận.

Nhóm có định hướng xây dựng CI/CD nhằm hỗ trợ kiểm tra và triển khai phiên bản mới. Trước khi đưa thay đổi lên môi trường đang sử dụng, các kiểm tra cần thiết phải thành công. Nếu chưa thể tự động hóa toàn bộ, nhóm có thể thực hiện một phần kiểm tra thủ công.

### 5.1.3 Dịch vụ AI và dữ liệu

Hệ thống sử dụng dữ liệu pháp luật để hỗ trợ truy xuất căn cứ và tạo câu trả lời. Mô hình LLM và các dịch vụ cần thiết được tích hợp như thành phần phục vụ hoạt động của hệ thống, không phải API riêng do từng người dùng cung cấp.

Định hướng triển khai dịch vụ AI:

1. Ưu tiên mô hình tự triển khai nếu phù hợp với chất lượng và năng lực vận hành.
2. Sử dụng dịch vụ AI bên thứ ba khi cần thiết và đáp ứng điều kiện bảo vệ dữ liệu phù hợp.
3. Thông báo cho người dùng khi dịch vụ AI thiết yếu tạm thời không khả dụng.

### 5.1.4 Hoạt động cập nhật và kiểm tra

Dữ liệu pháp luật dự kiến được cập nhật hằng ngày. Quá trình cập nhật có thể được tự động hóa, bao gồm kiểm tra trạng thái hiệu lực và các quan hệ sửa đổi, thay thế theo khả năng của quy trình dữ liệu.

Khi cập nhật thất bại, hệ thống giữ bộ dữ liệu gần nhất đã cập nhật thành công. Nhóm cần có khả năng nhận biết lỗi và thực hiện cập nhật lại hoặc xử lý vấn đề tương ứng  (có cơ chế báo lỗi và cho phép cập nhật lại (3.2.3)).

### 5.1.5 Giới hạn vận hành

Hiện chưa có cam kết về thời gian hoạt động, SLA hoặc thời gian phản hồi định lượng. Mục tiêu ở giai đoạn hiện tại là hệ thống có thể sử dụng ổn định trong các hoạt động demo và thử nghiệm, với thời gian phản hồi hợp lý.

## 5.2 User Classes & Operational Profiles

### 5.2.1 Người dùng phổ thông

**Mục đích sử dụng:** Tìm hiểu quy định pháp luật, hỏi đáp và phân tích sơ bộ tình huống pháp lý.

**Hồ sơ vận hành:**

- Truy cập hệ thống qua web.
- Có thể sử dụng chức năng hỏi đáp mà không cần đăng nhập.
- Chỉ lịch sử của người dùng đã đăng nhập mới được lưu theo tài khoản.
- Nhận câu trả lời bằng tiếng Việt, kèm căn cứ pháp lý và nguồn có thể kiểm tra.
- Được yêu cầu bổ sung thông tin hoặc nhận thông báo về giới hạn kết luận khi dữ liệu không đủ.
- Không được định hướng như một luật sư đưa ra chiến lược hành động pháp lý cụ thể.
- Được thông báo rằng AI không thay thế luật sư và cần kiểm tra văn bản pháp luật gốc.

**Giới hạn:** Người dùng phổ thông sử dụng hệ thống để tìm hiểu và phân tích thông tin pháp lý, không xem kết quả như một ý kiến pháp lý chuyên nghiệp có tính quyết định.

### 5.2.2 Luật sư

**Mục đích sử dụng:** Nghiên cứu pháp luật, phân tích các tình huống nhiều lượt và kiểm tra tính chính xác, phù hợp của căn cứ pháp lý.

**Hồ sơ vận hành:**

- Bắt buộc đăng nhập bằng tài khoản được nhóm dự án cấp qua email.
- Sử dụng Tillegal như một trợ lý AI trong quá trình nghiên cứu và phân tích.
- Có phạm vi hỗ trợ và quyền truy cập dữ liệu khác với người dùng phổ thông theo chính sách phân quyền.
- Có thể sử dụng các chức năng hỏi đáp, phân tích tình huống và kiểm tra trích dẫn pháp luật trong phạm vi được hỗ trợ.
- Tự đánh giá, xác minh và quyết định cách sử dụng kết quả do AI cung cấp.

Việc sử dụng Tillegal không thay thế quy trình hành nghề, trách nhiệm chuyên môn hoặc quan hệ tư vấn giữa luật sư và khách hàng. Hệ thống không được giả định là có khả năng can thiệp hoặc điều phối luồng tương tác giữa luật sư và người dùng.

### 5.2.3 Quản trị viên (Admin)

**Mục đích sử dụng:** Hỗ trợ nhóm dự án quản lý dữ liệu pháp luật và đánh giá chất lượng AI.

**Hồ sơ vận hành:**

- Kiểm tra nguồn dữ liệu pháp luật và kết quả cập nhật.
- Thực hiện hoặc phối hợp thực hiện đánh giá AI.
- Theo dõi kết quả đánh giá, ghi nhận các vấn đề phát hiện được và hỗ trợ cải tiến hệ thống.
- Có thể được cấp quyền xem một số nội dung hội thoại để phục vụ đánh giá chất lượng khi cần thiết.

Quyền truy cập chính xác đối với lịch sử hội thoại và dữ liệu người dùng chưa được chốt. Việc cấp quyền cần tuân theo nguyên tắc chỉ truy cập dữ liệu cần thiết cho mục đích được giao.

Ở giai đoạn hiện tại, admin có thể đồng thời đảm nhiệm các nhiệm vụ quản lý dữ liệu và đánh giá AI. Chưa có yêu cầu phải tách các nhiệm vụ này thành các vị trí nhân sự độc lập.

### 5.2.4 Nhóm dự án

Nhóm dự án là chủ thể quản lý và quyết định phạm vi phát triển của Tillegal. Các thành viên có thể kiêm nhiệm nhiều nhiệm vụ, bao gồm triển khai hệ thống, quản lý dữ liệu, đánh giá AI và xử lý sự cố kỹ thuật.

Nhóm dự án chưa được tổ chức thành bộ phận vận hành thương mại với các vai trò hỗ trợ khách hàng hoặc xử lý khiếu nại pháp lý chuyên trách.

## 5.3 Operational Modes and States

### 5.3.1 Các trạng thái vận hành

Tillegal được xem xét qua các trạng thái vận hành chính sau:

| Trạng thái | Mô tả |
| --- | --- |
| Phát triển | Nhóm xây dựng chức năng, dữ liệu và các thành phần hệ thống. |
| Kiểm tra và đánh giá | Nhóm kiểm thử chức năng và đánh giá chất lượng AI dựa trên bộ dữ liệu, tiêu chí đã xác định. |
| Demo và thử nghiệm | Hệ thống được triển khai để trình diễn và cho phép trải nghiệm thử. |
| Phục vụ người dùng thực tế | Trạng thái định hướng trong tương lai, chỉ triển khai khi nhóm xác nhận hệ thống đủ ổn định. |
| Tạm thời không khả dụng | Hệ thống hoặc dịch vụ thiết yếu không thể phục vụ yêu cầu; người dùng được thông báo tình trạng. |
| Cập nhật dữ liệu thất bại | Lần cập nhật mới không hoàn thành thành công; hệ thống giữ bộ dữ liệu gần nhất đã cập nhật thành công. |

Các trạng thái trên mô tả những tình huống vận hành cần xem xét, không có nghĩa mỗi trạng thái đã được triển khai thành một chế độ kỹ thuật độc lập.

### 5.3.2 Chuyển đổi giữa các trạng thái

Trong giai đoạn hiện tại, nhóm sử dụng chung một môi trường triển khai và chưa phân tách các môi trường độc lập cho phát triển, kiểm thử, demo và phục vụ thực tế.

Luồng chuyển đổi dự kiến:

- Từ phát triển sang kiểm tra khi nhóm có thay đổi cần xác minh.
- Từ kiểm tra sang demo khi nhóm đánh giá phiên bản đủ điều kiện để trình diễn.
- Từ demo sang phục vụ người dùng thực tế khi nhóm xác nhận hệ thống đủ ổn định.
- Từ trạng thái hoạt động sang tạm thời không khả dụng khi một dịch vụ thiết yếu không thể phục vụ.
- Từ cập nhật dữ liệu thất bại sang thử cập nhật lại hoặc xử lý lỗi, trong khi bộ dữ liệu đã cập nhật thành công trước đó tiếp tục được giữ lại.

### 5.3.3 Nguyên tắc triển khai phiên bản mới

Nhóm có định hướng sử dụng CI/CD để hỗ trợ kiểm tra và triển khai thay đổi. Nguyên tắc vận hành là chỉ triển khai phiên bản mới sau khi các kiểm tra cần thiết thành công.

Nếu năng lực tự động hóa chưa đáp ứng đầy đủ, nhóm có thể thực hiện một phần các bước kiểm tra thủ công. Phạm vi kiểm tra, cách phê duyệt triển khai và cơ chế khôi phục phiên bản cần được cụ thể hóa trong tài liệu kỹ thuật và quy trình triển khai.

---

# 6. Operational Scenarios (End-to-End) (Có thể gộp 5.2 vào đây)

Các kịch bản sau mô tả luồng hoạt động từ khi phát sinh nhu cầu đến khi kết thúc hoạt động hoặc chuyển sang một trạng thái xử lý khác.

## 6.1 Kịch bản 1 — Người dùng phổ thông hỏi đáp pháp luật

**Tác nhân chính:** Người dùng phổ thông.

**Mục tiêu:** Tìm hiểu một quy định pháp luật hoặc vấn đề pháp lý bằng ngôn ngữ tự nhiên.

**Luồng hoạt động:**

1. Người dùng truy cập Tillegal qua trình duyệt web.
2. Người dùng nhập câu hỏi pháp lý.
3. Hệ thống tiếp nhận câu hỏi và thực hiện xử lý dựa trên các nguồn dữ liệu, dịch vụ AI hiện có.
4. Hệ thống xác định căn cứ pháp lý có liên quan và tạo câu trả lời.
5. Hệ thống cung cấp câu trả lời cùng nguồn hoặc trích dẫn pháp lý có thể kiểm chứng.
6. Nếu người dùng cần làm rõ, họ có thể tiếp tục hội thoại.
7. Nếu thông tin chưa đủ để kết luận, hệ thống yêu cầu bổ sung thông tin hoặc thông báo rằng chưa thể đưa ra kết luận.
8. Người dùng tự đánh giá thông tin và quyết định có cần tham khảo luật sư hay không.

**Luồng ngoại lệ:**

- Nếu không có đủ căn cứ pháp lý, hệ thống không tự đưa ra kết luận thiếu cơ sở.
- Nếu dịch vụ AI thiết yếu không khả dụng, hệ thống thông báo tạm thời không khả dụng.
- Nếu vấn đề vượt ngoài phạm vi dữ liệu được hỗ trợ, hệ thống cần thể hiện giới hạn đó.

**Kết quả:** Người dùng nhận được thông tin pháp lý có căn cứ trong phạm vi hệ thống hỗ trợ hoặc được thông báo rõ về giới hạn của câu trả lời.

## 6.2 Kịch bản 2 — Luật sư sử dụng Tillegal làm trợ lý AI

**Tác nhân chính:** Luật sư.

**Mục tiêu:** Hỗ trợ nghiên cứu và phân tích vấn đề pháp lý.

**Luồng hoạt động:**

1. Luật sư nhận tài khoản được nhóm dự án cấp qua email.
2. Luật sư đăng nhập vào hệ thống.
3. Luật sư nhập câu hỏi, mô tả tình huống hoặc tiếp tục một hội thoại nhiều lượt.
4. Hệ thống xử lý yêu cầu dựa trên dữ liệu và chức năng được hỗ trợ.
5. Hệ thống cung cấp nội dung phân tích và căn cứ pháp lý liên quan.
6. Luật sư kiểm tra các trích dẫn, đánh giá tính phù hợp của căn cứ và đối chiếu với văn bản gốc khi cần.
7. Luật sư quyết định có sử dụng, điều chỉnh hoặc loại bỏ kết quả AI trong công việc chuyên môn.

**Luồng ngoại lệ:**

- Nếu chưa đủ thông tin để kết luận, hệ thống yêu cầu bổ sung dữ kiện hoặc từ chối kết luận.
- Nếu căn cứ pháp lý không hỗ trợ nhận định, câu trả lời không được coi là đạt chất lượng chỉ vì trích dẫn có vẻ liên quan.
- Nếu dịch vụ AI thiết yếu không khả dụng, hệ thống thông báo tình trạng và không giả lập một kết quả như thể đã xử lý thành công.

**Kết quả:** Luật sư có thêm công cụ hỗ trợ nghiên cứu và phân tích nhưng vẫn giữ quyền quyết định và trách nhiệm chuyên môn.

## 6.3 Kịch bản 3 — Cập nhật dữ liệu pháp luật

**Tác nhân chính:** Quy trình cập nhật dữ liệu; nhóm dự án giám sát và xử lý ngoại lệ.

**Mục tiêu:** Duy trì dữ liệu pháp luật được sử dụng trong hệ thống ở trạng thái phù hợp với các nguồn được quản lý.

**Luồng hoạt động:**

1. Quy trình cập nhật được kích hoạt theo lịch hằng ngày.
2. Hệ thống thu thập hoặc xử lý dữ liệu từ các nguồn đã được xác định.
3. Dữ liệu mới được kiểm tra theo các bước mà quy trình hỗ trợ, bao gồm kiểm tra nguồn và thông tin về hiệu lực, sửa đổi hoặc thay thế.
4. Kết quả cập nhật được xác định là thành công hoặc thất bại.
5. Khi cập nhật thành công, dữ liệu mới được đưa vào phạm vi sử dụng theo quy trình đã triển khai.
6. Khi cập nhật thất bại, hệ thống giữ lại bộ dữ liệu gần nhất đã cập nhật thành công.
7. Nhóm có thể nhận thông báo lỗi, kiểm tra nguyên nhân và thực hiện cập nhật lại.

**Luồng ngoại lệ:**

- Không thay thế bộ dữ liệu đang sử dụng bằng một kết quả cập nhật chưa thành công.
- Nếu phát hiện dữ liệu sai hoặc có vấn đề về hiệu lực, nhóm cần kiểm tra và xử lý theo năng lực và quy trình hiện có.

**Kết quả:** Hệ thống duy trì khả năng sử dụng bộ dữ liệu gần nhất đã cập nhật thành công, đồng thời hỗ trợ cập nhật và xử lý lỗi dữ liệu.

## 6.4 Kịch bản 4 — Đánh giá chất lượng AI

**Tác nhân chính:** Nhóm dự án hoặc admin.

**Mục tiêu:** Đánh giá chất lượng của các chức năng Legal Q&A, Legal Advice và Legal Citation Verification.

**Luồng hoạt động:**

1. Nhóm chuẩn bị bộ dữ liệu đánh giá.
2. Nhóm chạy các trường hợp kiểm thử hoặc đánh giá tương ứng với từng chức năng.
3. Kết quả của hệ thống được đối chiếu với tiêu chí và phương pháp đánh giá đã xác định.
4. Nhóm tổng hợp kết quả và phân loại các vấn đề phát hiện được.
5. Nhóm xác định các nội dung cần cải tiến trong phạm vi nguồn lực cho phép.
6. Sau khi thực hiện cải tiến, nhóm chạy đánh giá lại để kiểm tra kết quả.

**Nguyên tắc đánh giá:**

- Ưu tiên tính chính xác của căn cứ pháp lý.
- Trích dẫn phải thực sự hỗ trợ cho nhận định.
- Câu trả lời có kết luận đúng nhưng sử dụng căn cứ pháp lý sai vẫn được coi là lỗi.
- Việc từ chối kết luận khi không đủ căn cứ và giải thích đúng giới hạn có thể được xem là hành vi phù hợp.

**Mức độ cam kết:** Đây là luồng đánh giá dự kiến của nhóm. Việc biến toàn bộ hoạt động ghi nhận lỗi và cải tiến thành quy trình chính thức phụ thuộc thời gian và năng lực thực hiện.

**Kết quả:** Nhóm có cơ sở đánh giá chất lượng và xác định các hướng cải tiến dựa trên kết quả quan sát được.

## 6.5 Kịch bản 5 — Xử lý sự cố kỹ thuật

**Tác nhân chính:** Nhóm dự án.

**Mục tiêu:** Khôi phục hoạt động khi hệ thống gặp sự cố kỹ thuật.

**Luồng hoạt động:**

1. Nhóm phát hiện hoặc nhận biết sự cố, chẳng hạn website không truy cập được hoặc triển khai phiên bản mới thất bại.
2. Nhóm kiểm tra nguyên nhân trong phạm vi khả năng hiện có.
3. Nhóm lựa chọn phương án sửa lỗi hoặc khôi phục phiên bản trước nếu phù hợp.
4. Nhóm kiểm tra lại chức năng bị ảnh hưởng.
5. Hệ thống tiếp tục phục vụ khi nhóm xác nhận hoạt động đã được khôi phục.

**Luồng ngoại lệ:**

- Nếu sự cố chưa thể khắc phục, hệ thống có thể tiếp tục ở trạng thái không khả dụng.
- Khi dịch vụ AI thiết yếu bị gián đoạn, người dùng được thông báo tình trạng tạm thời không khả dụng.

**Kết quả:** Nhóm có một quy trình xử lý sự cố tối thiểu, không đòi hỏi phải có bộ phận vận hành chuyên trách.

## 6.6 Kịch bản 6 — Chuyển từ demo sang phục vụ người dùng thực tế

**Tác nhân chính:** Nhóm dự án.

**Mục tiêu:** Xác định liệu hệ thống có đủ điều kiện để chuyển sang phục vụ người dùng thực tế hay không.

**Luồng hoạt động:**

1. Nhóm triển khai và sử dụng Tillegal trong hoạt động demo, thử nghiệm.
2. Nhóm xem xét kết quả hoạt động và các kết quả đánh giá AI hiện có.
3. Nhóm kiểm tra các vấn đề phát sinh trong quá trình sử dụng và đánh giá.
4. Nhóm xem xét tình trạng dữ liệu, khả năng vận hành và các rủi ro đã biết.
5. Nhóm đưa ra quyết định hệ thống đã đủ ổn định để chuyển sang phục vụ người dùng thực tế hay chưa.
6. Nếu chưa đủ ổn định, tiếp tục cải tiến và đánh giá.
7. Nếu đủ ổn định, nhóm có thể triển khai bước chuyển sang phục vụ người dùng thực tế.

**Điều kiện quyết định:** Việc xác nhận hệ thống đủ ổn định do nhóm dự án thực hiện. Các tiêu chí định lượng và quy trình phê duyệt chính thức chưa được xác định trong phạm vi hiện tại.

**Kết quả:** Quyết định chuyển giai đoạn dựa trên đánh giá của nhóm thay vì mặc nhiên coi phiên bản demo là phiên bản đã sẵn sàng phục vụ thực tế.

---

# 7. Summary of Impacts

## 7.1 Impacts on Personnel

Việc đưa Tillegal vào sử dụng tạo ra các nhiệm vụ mới cho nhóm dự án, nhưng chưa đòi hỏi phải thành lập một tổ chức vận hành chuyên trách trong giai đoạn MVP.

| Đối tượng | Tác động dự kiến |
| --- | --- |
| Nhóm dự án | Kiêm nhiệm phát triển, triển khai, kiểm tra hoạt động hệ thống và xử lý sự cố kỹ thuật. |
| Admin | Kiểm tra nguồn dữ liệu pháp luật, giám sát kết quả cập nhật và tham gia đánh giá chất lượng AI. |
| Người dùng phổ thông | Có thêm công cụ hỗ trợ tìm hiểu quy định pháp luật và phân tích sơ bộ vấn đề pháp lý. |
| Luật sư | Có thêm trợ lý AI hỗ trợ nghiên cứu và kiểm tra căn cứ pháp lý; vẫn chịu trách nhiệm chuyên môn đối với việc sử dụng kết quả. |
| Người phụ trách dữ liệu và đánh giá | Có thể được nhóm phân công kiêm nhiệm; chưa yêu cầu tách thành các vị trí độc lập. |

Trong giai đoạn MVP, không giả định có nhân sự chuyên trách hỗ trợ khách hàng hoặc tiếp nhận và giải quyết khiếu nại pháp lý.

Nếu Tillegal được mở rộng thành dịch vụ thực tế, nhóm cần xem xét lại việc phân công trách nhiệm, quyền truy cập dữ liệu, giám sát chất lượng và khả năng duy trì hoạt động.

## 7.2 Impacts on Infrastructure

Tillegal tạo ra nhu cầu về hạ tầng và dịch vụ hỗ trợ hoạt động của hệ thống.

Các tác động chính gồm:

- Cần một môi trường triển khai web để người dùng truy cập.
- Cần tài nguyên để chạy các thành phần xử lý dữ liệu pháp luật và các dịch vụ AI được tích hợp.
- Cần lưu trữ dữ liệu pháp luật và lịch sử hội thoại theo chính sách vận hành đã xác định.
- Cần có cơ chế cập nhật dữ liệu định kỳ và giữ lại bộ dữ liệu gần nhất đã cập nhật thành công khi có lỗi.
- Cần có khả năng phát hiện và xử lý các sự cố kỹ thuật cơ bản.
- Cần quản lý quyền truy cập đối với tài khoản luật sư, admin và các dữ liệu tương ứng.
- Có định hướng CI/CD để hỗ trợ kiểm tra và triển khai phiên bản mới.

Nhà cung cấp cloud, mô hình triển khai AI, công nghệ lưu trữ và cấu hình hạ tầng cụ thể chưa được chốt trong OpsCon. Các quyết định này cần được thể hiện trong tài liệu kiến trúc và tài liệu yêu cầu kỹ thuật.

## 7.3 Impacts on Processes

### 7.3.1 Quy trình tìm hiểu và nghiên cứu pháp luật

Tillegal bổ sung một phương thức tương tác bằng ngôn ngữ tự nhiên để tìm hiểu quy định và phân tích tình huống. Người dùng có thể tiếp cận thông tin và căn cứ pháp lý qua hội thoại thay vì chỉ thực hiện tìm kiếm và đối chiếu thủ công.

Tuy nhiên, việc sử dụng Tillegal không loại bỏ nhu cầu kiểm tra văn bản gốc hoặc trách nhiệm đánh giá kết quả pháp lý.

### 7.3.2 Quy trình quản lý dữ liệu

Nhóm cần tổ chức hoạt động cập nhật dữ liệu pháp luật theo lịch hằng ngày, kiểm tra dữ liệu mới và xử lý lỗi cập nhật. Quy trình phải bảo đảm bộ dữ liệu gần nhất đã cập nhật thành công được giữ lại khi lần cập nhật tiếp theo thất bại.

### 7.3.3 Quy trình đánh giá và cải tiến AI

Nhóm sử dụng bộ dữ liệu và tiêu chí đánh giá để đo lường chất lượng hệ thống. Việc ghi nhận lỗi, cải tiến và đánh giá lại được định hướng là hoạt động phát triển quan trọng; mức độ chuẩn hóa thành quy trình chính thức phụ thuộc năng lực và thời gian của nhóm.

### 7.3.4 Quy trình triển khai và xử lý sự cố

Nhóm cần kiểm tra các thay đổi trước khi triển khai lên môi trường đang sử dụng. CI/CD được xem là hướng triển khai, trong khi kiểm tra thủ công có thể được sử dụng khi tự động hóa chưa đầy đủ.

Khi xảy ra sự cố kỹ thuật, nhóm thực hiện quy trình tối thiểu gồm phát hiện, kiểm tra, sửa lỗi hoặc khôi phục và kiểm tra lại.

### 7.3.5 Quy trình bảo vệ dữ liệu

Việc lưu lịch sử hội thoại theo tài khoản, quản lý quyền truy cập và xem xét việc sử dụng dữ liệu cho mục đích cải tiến làm phát sinh nhu cầu xác định chính sách lưu trữ, xóa dữ liệu và truy cập nội bộ.

Các chính sách này cần được cụ thể hóa trước khi hệ thống phục vụ người dùng thực tế. Việc bảo vệ dữ liệu không chỉ là yêu cầu kỹ thuật mà còn là một phần của quy trình vận hành.

### 7.3.6 Các vấn đề cần hoàn thiện trước khi mở rộng vận hành

Các nội dung sau chưa được quyết định đầy đủ và cần tiếp tục xem xét:

1. Chính sách lưu trữ và xóa dữ liệu, bao gồm lịch sử hội thoại và tài liệu người dùng.
2. Cơ chế cấp quyền và giới hạn truy cập dữ liệu của admin.
3. Phạm vi tải lên tài liệu và cách sử dụng tài liệu làm ngữ cảnh.
4. Danh mục quy định pháp luật và nghĩa vụ tuân thủ cụ thể áp dụng cho hệ thống.
5. Các tiêu chí chi tiết để xác nhận hệ thống đủ ổn định trước khi phục vụ người dùng thực tế.
6. Mức độ tự động hóa của cập nhật dữ liệu, CI/CD và xử lý sự cố.
7. Cách thông báo, ghi nhận và xử lý các lỗi dữ liệu hoặc chất lượng AI khi nhóm mở rộng quy mô sử dụng.

**Kết luận:** OpsCon xác lập quan niệm vận hành của Tillegal theo hướng một dịch vụ web trợ lý AI pháp lý, trước mắt phục vụ demo và thử nghiệm, với nhóm dự án trực tiếp quản lý. Hệ thống hỗ trợ người dùng phổ thông và luật sư theo những cách khác nhau, đồng thời đặt trọng tâm vào căn cứ pháp lý, cập nhật dữ liệu và bảo vệ thông tin. Việc mở rộng sang phục vụ người dùng thực tế sẽ phụ thuộc vào quyết định của nhóm về độ ổn định và việc hoàn thiện các chính sách vận hành còn thiếu.