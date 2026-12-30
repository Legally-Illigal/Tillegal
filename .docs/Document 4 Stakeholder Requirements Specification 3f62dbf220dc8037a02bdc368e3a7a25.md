# Document 4: Stakeholder Requirements Specification

Create by: Alpha Tùng
Created time: October 11, 2026 1:49 PM
Last edited by: Alpha Tùng
Last updated time: October 12, 2026 7:57 PM

# **Tên hệ thống:** Tillegal

**Loại tài liệu:** Stakeholder Requirements Specification (StRS)

**Phiên bản:** 1.0 — Dự thảo

**Trạng thái:** Draft for review

**Cơ sở tham chiếu:** ISO/IEC/IEEE 29148:2018 và các tài liệu yêu cầu của dự án Tillegal

---

# 1. Introduction

## 1.1 Purpose

Tài liệu Stakeholder Requirements Specification (StRS) xác định các nhu cầu, kỳ vọng, ràng buộc và tiêu chí chấp nhận của các bên liên quan đối với hệ thống Tillegal.

Mục đích của tài liệu là:

- Xác định các nhóm stakeholder chính và đặc điểm sử dụng hệ thống của họ.
- Xác định những kỳ vọng về hoạt động, chức năng, chất lượng và môi trường tích hợp của Tillegal.
- Ghi nhận các ràng buộc và rủi ro có ảnh hưởng đến khả năng đáp ứng nhu cầu của stakeholder.
- Tạo cơ sở để xây dựng, rà soát và truy xuất các yêu cầu ở những tài liệu đặc tả hệ thống và phần mềm tiếp theo.
- Làm cơ sở để nhóm phát triển đánh giá mức độ đáp ứng nhu cầu của stakeholder thông qua kiểm thử hệ thống và đánh giá chất lượng AI.

Tài liệu tập trung vào **hệ thống cần đáp ứng nhu cầu gì và stakeholder kỳ vọng điều gì**, không đặc tả chi tiết cách thức triển khai API, cơ sở dữ liệu, thuật toán truy xuất, mô hình AI hoặc kiến trúc phần mềm.

Tài liệu được xây dựng có tham chiếu ISO/IEC/IEEE 29148:2018. Việc tham chiếu tiêu chuẩn nhằm hỗ trợ tổ chức và quản lý yêu cầu, không đồng nghĩa với việc hệ thống đã được chứng nhận tuân thủ tiêu chuẩn.

## 1.2 Scope

Tillegal là hệ thống trợ lý AI pháp lý hướng đến người dùng tại Việt Nam, hỗ trợ tra cứu, giải thích và phân tích các vấn đề pháp luật thông qua giao diện hội thoại trên nền tảng web.

Phạm vi năng lực chính gồm:

1. **Legal Q&A:** Trả lời câu hỏi pháp luật, giải thích quy định và cung cấp căn cứ pháp lý liên quan.
2. **Legal Advice:** Phân tích tình huống do người dùng mô tả, đối chiếu với quy định pháp luật và giải thích cách áp dụng pháp luật vào tình huống.
3. **Legal Citation Verification:** Kiểm tra căn cứ pháp lý được sử dụng trong câu trả lời hoặc nội dung do người dùng cung cấp, bao gồm mức độ phù hợp giữa nội dung viện dẫn và nhận định cần chứng minh.

Các năng lực trên có liên hệ chặt chẽ với nhau. Việc kiểm chứng căn cứ pháp lý không chỉ là một chức năng độc lập mà còn là yêu cầu xuyên suốt đối với câu trả lời của hệ thống.

Tillegal phục vụ hai nhóm người dùng chính:

- **Người dùng phổ thông:** Có nhu cầu tìm hiểu pháp luật, giải đáp câu hỏi và hiểu cách quy định pháp luật liên quan đến tình huống của mình.
- **Luật sư:** Có nhu cầu sử dụng AI như một trợ lý hỗ trợ công việc nghiên cứu và phân tích pháp lý.

Nhóm phát triển đồng thời vận hành hệ thống, quản lý dữ liệu và đánh giá chất lượng AI trong phạm vi dự án.

Phạm vi pháp luật hướng đến là pháp luật Việt Nam nói chung. Tuy nhiên, phạm vi được hệ thống hỗ trợ hiệu quả tại từng thời điểm phụ thuộc vào dữ liệu, nguồn pháp luật đã tích hợp và kết quả đánh giá thực tế. Tillegal không được mặc nhiên tuyên bố có thể giải quyết đầy đủ mọi lĩnh vực hoặc tình huống pháp lý.

Trong MVP, hệ thống được triển khai dưới dạng web phục vụ trình diễn và thử nghiệm trước khi xem xét đưa vào phục vụ người dùng thực tế.

Các nội dung sau không thuộc mục tiêu bắt buộc của MVP nếu chưa được xác nhận riêng:

- Thay thế vai trò chuyên môn hoặc trách nhiệm nghề nghiệp của luật sư.
- Đưa ra chiến lược xử lý pháp lý mang tính chuyên nghiệp cho người dùng phổ thông.
- Bảo đảm giải quyết mọi tình huống thuộc mọi lĩnh vực pháp luật.
- Đạt một cam kết SLA hoặc mức hiệu năng đã được xác lập bằng số liệu.
- Phân tích tài liệu tải lên như một năng lực bắt buộc.
- Phân biệt dữ kiện, giả định và kết luận theo một cấu trúc phân tích nâng cao trong mọi câu trả lời.

## 1.3 System Overview

Tillegal cung cấp một giao diện hội thoại để người dùng đặt câu hỏi pháp luật bằng ngôn ngữ tự nhiên, cung cấp tình huống cụ thể và tiếp tục trao đổi khi cần làm rõ vấn đề.

Ở mức khái quát, hệ thống hướng tới luồng hoạt động sau:

1. Người dùng gửi câu hỏi hoặc mô tả tình huống pháp lý.
2. Hệ thống tiếp nhận yêu cầu và xác định thông tin cần thiết để xử lý.
3. Hệ thống tìm kiếm, đối chiếu hoặc sử dụng dữ liệu pháp luật phù hợp với yêu cầu.
4. Hệ thống tạo câu trả lời có căn cứ pháp lý, kèm nguồn và quy định liên quan.
5. Hệ thống thông báo giới hạn hoặc yêu cầu bổ sung thông tin khi chưa đủ cơ sở kết luận.
6. Người dùng có thể tiếp tục hội thoại để làm rõ vấn đề.

Đối với luật sư, hệ thống hướng tới việc hỗ trợ phân tích pháp lý phục vụ công việc. Đối với người dùng phổ thông, hệ thống hướng tới việc giải thích pháp luật dễ hiểu và giúp người dùng hiểu vấn đề của mình, không thay thế quyết định hoặc tư vấn chuyên môn của luật sư.

Tillegal sử dụng dữ liệu pháp luật từ các nguồn công khai của cơ quan nhà nước và có thể sử dụng các mô hình, mã nguồn AI công khai hoặc dịch vụ AI thương mại phù hợp. Lựa chọn hạ tầng và các thành phần triển khai cụ thể chưa được chốt tại thời điểm lập tài liệu.

Nhóm phát triển chịu trách nhiệm quản lý hệ thống, duy trì dữ liệu, đánh giá chất lượng AI và xử lý các vấn đề kỹ thuật trong phạm vi nguồn lực hiện có.

---

# 2. Referenced Documents

| Mã tài liệu | Tên tài liệu | Vai trò trong StRS |
| --- | --- | --- |
| REF-01 | ISO/IEC/IEEE 29148:2018 — Systems and software engineering — Life cycle processes — Requirements engineering | Tham chiếu hướng dẫn tổ chức và đặc tả yêu cầu. |
| REF-02 | Business Requirements Specification (BRS) — Tillegal | Cơ sở về mục tiêu kinh doanh, phạm vi và nhu cầu ở cấp nghiệp vụ. |
| REF-03 | Operational Concept Description (OpsCon) — Tillegal | Cơ sở về môi trường vận hành, nhóm người dùng, các luồng hoạt động và trách nhiệm vận hành. |
| REF-04 | Software Requirements Specification (SRS) — Tillegal | Tài liệu đặc tả phần mềm liên quan; nội dung cụ thể cần được đối chiếu khi hoàn thiện. |
| REF-05 | Tài liệu đánh giá chất lượng AI và bộ dữ liệu kiểm thử của Tillegal | Cơ sở đánh giá chất lượng câu trả lời, căn cứ pháp lý và các chức năng AI. |
| REF-06 | System Requirements Specification (SyRS) — Tillegal, nếu được xây dựng riêng | Cơ sở chuyển hóa kỳ vọng stakeholder thành yêu cầu hệ thống. |

Danh mục trên cần được cập nhật theo tên chính thức, phiên bản và trạng thái phê duyệt của từng tài liệu trong quá trình quản lý cấu hình dự án.

---

# 3. Stakeholder Identification and Characteristics

## 3.1 Stakeholder Profiles (Hồ sơ các bên liên quan)

### 3.1.1 Người dùng phổ thông

**Mã stakeholder:** STK-01

**Vai trò:** Người sử dụng Tillegal để tìm hiểu pháp luật, đặt câu hỏi hoặc trình bày một tình huống cần giải thích về mặt pháp lý.

**Đặc điểm:**

- Phần lớn không có kiến thức pháp luật chuyên sâu.
- Có thể không quen đọc, tìm kiếm hoặc diễn giải văn bản pháp luật.
- Có thể mô tả tình huống bằng ngôn ngữ tự nhiên, không theo thuật ngữ pháp lý.
- Mong muốn nhận được câu trả lời dễ hiểu, có căn cứ và phù hợp với tình huống được trình bày.

**Nhu cầu chính:**

- Hiểu quy định pháp luật có liên quan.
- Hiểu cách quy định pháp luật liên quan đến tình huống đã nêu.
- Biết căn cứ pháp lý được sử dụng và có thể kiểm tra lại.
- Được thông báo khi thông tin hoặc căn cứ chưa đủ để kết luận.
- Có thể tiếp tục trao đổi mà không phải trình bày lại toàn bộ vấn đề trong mỗi lượt hỏi.

**Kỳ vọng đối với hệ thống:**

Tillegal cần tạo ra trải nghiệm hội thoại thuận tiện, cung cấp thông tin pháp lý đáng tin cậy và giúp người dùng hiểu vấn đề. Hệ thống không được trình bày câu trả lời như một kết luận chuyên môn có tính bảo đảm tuyệt đối hoặc thay thế luật sư.

### 3.1.2 Luật sư

**Mã stakeholder:** STK-02

**Vai trò:** Người sử dụng Tillegal như một trợ lý hỗ trợ nghiên cứu, kiểm tra và phân tích các vấn đề pháp lý trong công việc.

**Đặc điểm:**

- Có kiến thức và kinh nghiệm chuyên môn pháp lý.
- Có thể làm việc với tình huống phức tạp, nhiều dữ kiện và nhiều lượt trao đổi.
- Cần khả năng đối chiếu nội dung trả lời với văn bản pháp luật.
- Có thể cần đánh giá nhiều phương án, điều kiện áp dụng và hệ quả pháp lý.

**Nhu cầu chính:**

- Tra cứu và phân tích pháp luật phục vụ công việc.
- Kiểm tra căn cứ pháp lý và mức độ hỗ trợ của căn cứ đối với nhận định.
- Xem xét các dữ kiện và điều kiện ảnh hưởng đến kết luận.
- Duy trì ngữ cảnh trong các hội thoại nhiều lượt.
- Nhận được câu trả lời đủ chính xác và hữu ích để hỗ trợ công việc chuyên môn.

**Kỳ vọng đối với hệ thống:**

Tillegal cần hoạt động như một trợ lý hỗ trợ công việc pháp lý, không chỉ là công cụ giải thích pháp luật ở mức phổ thông. Chất lượng căn cứ pháp lý, khả năng phân tích tình huống và mức độ hữu ích của câu trả lời là những yếu tố quan trọng.

Việc phân biệt rõ dữ kiện, giả định và kết luận là định hướng phát triển, chưa phải yêu cầu bắt buộc của MVP.

### 3.1.3 Nhóm phát triển và quản trị hệ thống

**Mã stakeholder:** STK-03

**Vai trò:** Nhóm chịu trách nhiệm phát triển, duy trì, quản lý dữ liệu và đánh giá chất lượng AI của Tillegal.

**Đặc điểm:**

- Là nhóm trực tiếp xây dựng và vận hành sản phẩm trong bối cảnh dự án học thuật.
- Có nguồn lực nhân sự và thời gian giới hạn.
- Thực hiện đồng thời các hoạt động phát triển phần mềm, quản lý dữ liệu và đánh giá AI.
- Chưa có đội ngũ vận hành chuyên trách độc lập.

**Nhu cầu chính:**

- Duy trì khả năng hoạt động của hệ thống.
- Theo dõi và cải thiện chất lượng câu trả lời AI.
- Quản lý dữ liệu pháp luật và quá trình cập nhật dữ liệu.
- Phát hiện, kiểm tra và khắc phục các sự cố kỹ thuật trong phạm vi nguồn lực.
- Có cơ sở đánh giá để quyết định mức độ sẵn sàng của hệ thống trước khi phục vụ người dùng thực tế.

**Kỳ vọng đối với hệ thống:**

Hai ưu tiên chính là duy trì hệ thống và bảo đảm chất lượng AI. Các hoạt động quản lý tài khoản, dữ liệu, trạng thái cập nhật và quyền truy cập hỗ trợ hai ưu tiên này nhưng không phải mục tiêu cao nhất của stakeholder.

### 3.1.4 Các bên cung cấp nguồn lực và dịch vụ bên ngoài

**Mã stakeholder:** STK-04 — Nhóm ảnh hưởng gián tiếp

Bao gồm các tổ chức công khai dữ liệu pháp luật và các nhà cung cấp mã nguồn, mô hình hoặc dịch vụ AI.

Các bên này không phải nhóm người dùng trực tiếp mà là các bên có thể ảnh hưởng đến khả năng vận hành, chất lượng dữ liệu, chất lượng AI và chi phí của hệ thống.

**Nhu cầu hoặc điều kiện liên quan:**

- Nguồn dữ liệu cần có khả năng truy xuất nguồn gốc và hỗ trợ xác định tình trạng hiệu lực pháp luật.
- Thành phần AI hoặc dịch vụ thương mại cần phù hợp với yêu cầu bảo vệ dữ liệu của dự án.
- Việc sử dụng nguồn dữ liệu và thành phần bên ngoài phải nằm trong điều kiện sử dụng được phép.

Các yêu cầu tích hợp chi tiết sẽ được xác định ở các tài liệu kiến trúc và đặc tả hệ thống/phần mềm.

## 3.2 User Characteristics & Ergonomic Needs

### 3.2.1 Người dùng phổ thông

Giao diện cần hỗ trợ cách đặt câu hỏi tự nhiên, không đòi hỏi người dùng phải biết trước thuật ngữ pháp lý hoặc cấu trúc của văn bản pháp luật.

Kết quả trả lời cần:

- Dễ đọc và dễ hiểu đối với người không có kiến thức pháp luật chuyên sâu.
- Trình bày căn cứ pháp lý và nguồn tham khảo rõ ràng.
- Hỗ trợ hội thoại tiếp nối khi người dùng cần làm rõ vấn đề.
- Thông báo giới hạn của câu trả lời khi chưa có đủ căn cứ.
- Không khuyến khích người dùng coi nội dung AI là sự thay thế cho tư vấn chuyên môn của luật sư.

Mục tiêu trải nghiệm là các cuộc hội thoại tương đối ngắn, tập trung vào nhu cầu giải đáp hoặc hiểu một vấn đề pháp lý cụ thể.

### 3.2.2 Luật sư

Giao diện cần hỗ trợ hội thoại nhiều lượt và tình huống có mức độ phức tạp cao hơn.

Kết quả trả lời cần:

- Trình bày có cấu trúc, dễ theo dõi.
- Thể hiện căn cứ pháp lý và khả năng kiểm tra nguồn.
- Hỗ trợ phân tích tình huống và các yếu tố pháp lý liên quan.
- Hạn chế mất ngữ cảnh giữa các lượt trao đổi.
- Hỗ trợ luật sư chủ động xem xét, kiểm tra và đánh giá kết quả.

Cách trình bày có thể tham khảo trải nghiệm hội thoại của các trợ lý AI phổ biến. Chưa có yêu cầu riêng về một bộ quy tắc giao diện hoặc thiết kế chuyên biệt.

### 3.2.3 Nhu cầu sử dụng chung

Các nhu cầu sử dụng chung gồm:

- Giao diện web có thể sử dụng qua trình duyệt.
- Hỗ trợ tiếng Việt.
- Cho phép đặt câu hỏi ngắn và mô tả tình huống dài.
- Hỗ trợ hội thoại nhiều lượt.
- Hiển thị câu trả lời và nguồn tham khảo theo cách dễ đọc.
- Có thông báo phù hợp khi hệ thống hoặc dịch vụ AI không khả dụng.

Các yêu cầu chi tiết về thiết kế giao diện, khả năng tương thích thiết bị, khả năng tiếp cận và tiêu chuẩn UX/UI chưa được xác định riêng ở cấp stakeholder.

---

# 4. Stakeholder Requirements

Các yêu cầu trong chương này thể hiện nhu cầu ở cấp stakeholder. Mã yêu cầu được sử dụng để hỗ trợ truy xuất sang các tài liệu SyRS, SRS và kế hoạch đánh giá sau này.

## 4.1 Operational Requirements (Yêu cầu tác nghiệp)

### STR-OPS-01 — Hỗ trợ hai nhóm người dùng chính

Tillegal phải hỗ trợ cả người dùng phổ thông và luật sư.

Hai nhóm có mức độ quan trọng ngang nhau đối với định hướng sản phẩm, nhưng có nhu cầu và kỳ vọng khác nhau về cách sử dụng AI.

### STR-OPS-02 — Hỗ trợ hội thoại bằng tiếng Việt

Tillegal phải cho phép người dùng đặt câu hỏi và trao đổi bằng tiếng Việt.

Việc hỗ trợ ngôn ngữ khác không thuộc phạm vi đã xác nhận của MVP.

### STR-OPS-03 — Hỗ trợ câu hỏi ngắn và tình huống dài

Tillegal phải tiếp nhận được cả câu hỏi pháp luật ngắn và các mô tả tình huống dài hơn.

Hệ thống cần xử lý được nhu cầu hỏi đáp trực tiếp của người dùng phổ thông và nhu cầu phân tích nhiều lượt của luật sư.

### STR-OPS-04 — Duy trì ngữ cảnh hội thoại

Tillegal cần duy trì ngữ cảnh phù hợp giữa các lượt trao đổi để người dùng có thể tiếp tục làm rõ tình huống mà không phải lặp lại toàn bộ thông tin đã cung cấp.

### STR-OPS-05 — Không kết luận khi thiếu căn cứ pháp lý

Khi không tìm được căn cứ pháp lý phù hợp để hỗ trợ kết luận, Tillegal phải tránh đưa ra câu trả lời mang tính suy đoán như thể đó là kết luận đã được xác minh.

Hệ thống cần thông báo giới hạn và có thể đề nghị người dùng bổ sung thông tin.

Khả năng giải thích sâu về lý do từng thông tin còn thiếu ảnh hưởng đến kết luận là định hướng phát triển, chưa phải yêu cầu bắt buộc của MVP.

### STR-OPS-06 — Hỗ trợ hoạt động duy trì hệ thống

Tillegal cần hỗ trợ nhóm phát triển duy trì hệ thống, phát hiện và xử lý sự cố kỹ thuật trong phạm vi nguồn lực của dự án.

Quy trình xử lý sự cố tối thiểu được kế thừa từ OpsCon: phát hiện vấn đề, kiểm tra, khắc phục hoặc phục hồi, sau đó kiểm tra lại.

### STR-OPS-07 — Hỗ trợ duy trì chất lượng AI

Tillegal phải có khả năng được đánh giá bằng bộ dữ liệu và phương pháp đánh giá của dự án.

Kết quả đánh giá cần giúp nhóm phát hiện lỗi, xác định các hạn chế và làm cơ sở cải thiện hệ thống khi nguồn lực cho phép.

### STR-OPS-08 — Hỗ trợ cập nhật dữ liệu pháp luật

Tillegal cần hỗ trợ hoạt động cập nhật dữ liệu pháp luật theo kế hoạch đã xác định trong OpsCon, với định hướng cập nhật hằng ngày.

Việc cập nhật cần chú ý đến tình trạng hiệu lực, sửa đổi, thay thế và thời điểm áp dụng của quy định pháp luật.

Nếu cập nhật thất bại, hệ thống cần giữ lại bộ dữ liệu cập nhật thành công gần nhất và cho phép nhóm tiếp tục kiểm tra, cập nhật hoặc xử lý lỗi.

### STR-OPS-09 — Thông báo khi dịch vụ không khả dụng

Khi dịch vụ AI hoặc thành phần cần thiết không khả dụng, hệ thống phải thông báo phù hợp để người dùng biết rằng dịch vụ đang tạm thời không thể xử lý yêu cầu.

Khả năng tự động chuyển sang một nhà cung cấp hoặc phương án AI khác chưa phải yêu cầu đã xác nhận của MVP.

### STR-OPS-10 — Không thay thế vai trò của luật sư

Tillegal phải được sử dụng như một công cụ hỗ trợ tra cứu và phân tích pháp luật, không phải sự thay thế cho vai trò chuyên môn và trách nhiệm nghề nghiệp của luật sư.

Đối với người dùng phổ thông, hệ thống cần thể hiện giới hạn của AI và hướng người dùng tìm đến luật sư khi vấn đề vượt quá khả năng hỗ trợ đáng tin cậy của hệ thống.

## 4.2 Functional Expectations (Kỳ vọng chức năng)

### STR-FUN-01 — Trả lời câu hỏi pháp luật

Tillegal phải trả lời câu hỏi pháp luật bằng tiếng Việt, sử dụng thông tin pháp luật phù hợp và cung cấp căn cứ, nguồn tham khảo cho các nhận định pháp lý quan trọng.

Câu trả lời phải phục vụ nhu cầu tìm hiểu và giải thích pháp luật của người dùng.

### STR-FUN-02 — Phân tích tình huống pháp lý

Tillegal phải hỗ trợ người dùng trình bày tình huống cụ thể và nhận được phân tích về các quy định có liên quan.

Đối với người dùng phổ thông, kết quả cần tập trung vào việc giải thích pháp luật và cách quy định liên quan đến tình huống, không tự mở rộng thành chiến lược xử lý chuyên nghiệp.

Đối với luật sư, hệ thống hướng đến hỗ trợ phân tích sâu hơn, bao gồm các yếu tố pháp lý liên quan và những phương án hoặc hệ quả có thể cần xem xét.

### STR-FUN-03 — Cung cấp căn cứ pháp lý trong câu trả lời

Các câu trả lời pháp lý phải cung cấp căn cứ và nguồn tham khảo phù hợp, bao gồm thông tin điều khoản hoặc quy định liên quan khi có thể xác định được.

Việc dẫn đúng một văn bản pháp luật nhưng văn bản đó không thực sự hỗ trợ nhận định được đưa ra không được xem là đáp ứng yêu cầu.

### STR-FUN-04 — Kiểm chứng căn cứ pháp lý

Tillegal phải hỗ trợ kiểm tra tính phù hợp của căn cứ pháp lý đối với nhận định được viện dẫn.

Nhu cầu này áp dụng xuyên suốt trong câu trả lời hỏi đáp, phân tích tình huống và trong trường hợp người dùng yêu cầu kiểm tra một trích dẫn hoặc nhận định pháp lý cụ thể.

Khi kiểm chứng, hệ thống cần quan tâm đến việc căn cứ có thực sự hỗ trợ nội dung được khẳng định hay chỉ có liên quan về chủ đề.

### STR-FUN-05 — Xem xét tình trạng hiệu lực và thời điểm áp dụng

Tillegal cần sử dụng thông tin về tình trạng hiệu lực, sửa đổi, thay thế và thời điểm áp dụng khi xác định căn cứ pháp lý.

Nếu người dùng không nêu thời điểm cụ thể, hệ thống ưu tiên pháp luật áp dụng tại thời điểm đặt câu hỏi. Nếu người dùng nêu một thời điểm khác có ý nghĩa pháp lý, hệ thống cần xem xét pháp luật áp dụng tại thời điểm đó.

### STR-FUN-06 — Yêu cầu bổ sung thông tin khi cần thiết

Khi thông tin người dùng cung cấp chưa đủ để xác định căn cứ hoặc kết luận đáng tin cậy, Tillegal cần tránh kết luận bừa và có thể đề nghị bổ sung thông tin cần thiết.

Khả năng tự phân tích và trình bày nhiều trường hợp pháp lý tương ứng với các giả định khác nhau là định hướng phát triển dài hạn, không phải yêu cầu bắt buộc của MVP.

### STR-FUN-07 — Hỗ trợ hội thoại tiếp nối

Tillegal phải cho phép người dùng tiếp tục trao đổi về câu hỏi hoặc tình huống đã trình bày, đồng thời duy trì ngữ cảnh phù hợp.

Kỳ vọng này đặc biệt quan trọng với luật sư khi phân tích tình huống phức tạp qua nhiều lượt.

### STR-FUN-08 — Hỗ trợ quản trị và duy trì dữ liệu

Hệ thống cần hỗ trợ nhóm phát triển quản lý quá trình cập nhật dữ liệu pháp luật, theo dõi và xử lý lỗi cập nhật trong phạm vi chức năng được triển khai.

Các chi tiết về giao diện quản trị, phân quyền cụ thể và quy trình quản lý dữ liệu sẽ được xác định ở tài liệu đặc tả tiếp theo.

### STR-FUN-09 — Hỗ trợ đánh giá chất lượng AI

Tillegal cần cho phép nhóm phát triển thực hiện quy trình đánh giá theo tài liệu đánh giá của dự án: chuẩn bị dữ liệu, chạy các trường hợp kiểm thử, so sánh kết quả với tiêu chí, tổng hợp lỗi, cải thiện và đánh giá lại.

Việc cải thiện một chức năng chưa đạt kỳ vọng phụ thuộc vào nguồn lực còn lại. Nếu một chức năng chưa đạt, nhóm cần tránh tuyên bố quá mức về khả năng thực tế của chức năng đó.

### STR-FUN-10 — Hỗ trợ quản lý tài khoản luật sư

Theo OpsCon, luật sư sử dụng tài khoản được nhóm phát triển cấp thông qua email. Người dùng phổ thông có thể sử dụng hệ thống mà không cần đăng nhập.

Các chi tiết quản lý lịch sử hội thoại và quyền sử dụng dữ liệu theo tài khoản không phải trọng tâm của StRS, nhưng vẫn cần được xem xét khi đặc tả chức năng và bảo mật.

## 4.3 Quality / Non-Functional Expectations (Hiệu năng, Bảo mật, Tiện dụng)

### STR-QUA-01 — Độ chính xác của căn cứ pháp lý

Tillegal phải ưu tiên tính chính xác và khả năng kiểm chứng của căn cứ pháp lý.

Một câu trả lời có kết luận hợp lý nhưng viện dẫn sai căn cứ pháp lý không được xem là đạt yêu cầu. Tương tự, viện dẫn một quy định đúng nhưng không hỗ trợ nhận định cần chứng minh cũng được xem là lỗi chất lượng.

### STR-QUA-02 — Mức độ phù hợp với tình huống

Câu trả lời phải xem xét tình huống người dùng mô tả và lựa chọn quy định pháp luật phù hợp với tình huống, thay vì chỉ dựa vào mức độ tương đồng từ ngữ.

Khi chưa đủ thông tin hoặc dữ liệu, hệ thống cần thể hiện giới hạn thay vì tạo ra sự chắc chắn không có cơ sở.

### STR-QUA-03 — Tính cập nhật của thông tin pháp luật

Chất lượng câu trả lời phụ thuộc vào khả năng sử dụng dữ liệu pháp luật phù hợp với tình trạng hiệu lực và thời điểm áp dụng.

Tillegal cần hạn chế rủi ro sử dụng quy định đã bị sửa đổi, thay thế hoặc hết hiệu lực mà không nhận biết được điều đó.

### STR-QUA-04 — Tính dễ hiểu và hữu ích

Câu trả lời cần phù hợp với nhu cầu của nhóm người dùng:

- Với người dùng phổ thông, nội dung cần dễ hiểu và tập trung vào vấn đề được hỏi.
- Với luật sư, nội dung cần có giá trị hỗ trợ phân tích công việc và thuận tiện cho việc kiểm tra căn cứ.

Chưa có bộ tiêu chuẩn UX/UI riêng được xác định cho MVP. Cách trình bày hội thoại cần hướng tới sự rõ ràng, dễ đọc và phù hợp với cách sử dụng của từng nhóm.

### STR-QUA-05 — Bảo vệ dữ liệu

Tillegal phải bảo vệ dữ liệu hội thoại, tài liệu người dùng, thông tin định danh và dữ liệu pháp lý nội bộ khỏi việc truy cập hoặc tiết lộ không được phép.

Người dùng chỉ được truy cập dữ liệu thuộc phạm vi quyền của mình. Quyền của admin cần được giới hạn theo nhu cầu quản trị và đánh giá chất lượng AI.

Nếu khả thi, việc sử dụng dữ liệu hội thoại để đánh giá AI nên áp dụng biện pháp ẩn danh hoặc giảm thiểu thông tin định danh.

### STR-QUA-06 — Bảo vệ dữ liệu khi sử dụng dịch vụ AI bên ngoài

Việc sử dụng dịch vụ AI thương mại phải đáp ứng các điều kiện bảo vệ dữ liệu phù hợp với mục đích và loại dữ liệu được xử lý.

Nhóm phát triển ưu tiên sử dụng mô hình hoặc giải pháp có thể tự vận hành khi phù hợp, đồng thời có thể cân nhắc dịch vụ bên ngoài nếu đáp ứng điều kiện bảo vệ dữ liệu.

### STR-QUA-07 — Khả năng hoạt động ổn định

Tillegal cần duy trì khả năng phục vụ các luồng sử dụng chính trong điều kiện triển khai và nguồn lực hiện có.

Chưa có cam kết SLA, mức độ sẵn sàng hoặc ngưỡng tải cụ thể. Nhóm phát triển sẽ đánh giá mức độ ổn định dựa trên kết quả kiểm thử và nhận định về khả năng vận hành trước khi phục vụ người dùng thực tế.

### STR-QUA-08 — Thời gian phản hồi

Thời gian phản hồi cần đủ nhanh để không làm gián đoạn trải nghiệm hội thoại.

Mốc dưới 10 giây hiện là ước lượng ban đầu của stakeholder, chưa phải yêu cầu hiệu năng bắt buộc hoặc cam kết đã được kiểm chứng. Nếu được sử dụng làm mục tiêu thử nghiệm, điều kiện đo và phạm vi kiểm thử cần được xác định trong kế hoạch đánh giá hiệu năng.

### STR-QUA-09 — Tính nhất quán trong hội thoại

Tillegal cần duy trì sự nhất quán phù hợp giữa các lượt trao đổi, tránh bỏ qua những dữ kiện quan trọng đã được người dùng cung cấp hoặc đưa ra các nhận định mâu thuẫn mà không giải thích.

Các tiêu chí định lượng và phương pháp đánh giá chi tiết sẽ được xác định trong tài liệu đánh giá AI.

### STR-QUA-10 — Minh bạch về giới hạn của hệ thống

Tillegal cần thông báo phù hợp khi không có đủ căn cứ, dữ liệu không bao phủ vấn đề hoặc dịch vụ không khả dụng.

Người dùng cần được cảnh báo rằng AI không thay thế luật sư và nên kiểm tra văn bản pháp luật gốc khi cần xác minh nội dung.

## 4.4 Environmental & Integration Expectations (Môi trường & Tích hợp)

### STR-ENV-01 — Môi trường sử dụng

Tillegal phải cung cấp giao diện web để người dùng truy cập thông qua trình duyệt.

MVP trước hết phục vụ trình diễn và thử nghiệm. Việc triển khai để phục vụ người dùng thực tế chỉ được xem xét sau khi nhóm phát triển đánh giá hệ thống đủ ổn định.

### STR-ENV-02 — Tích hợp nguồn dữ liệu pháp luật

Tillegal cần tích hợp hoặc sử dụng nguồn dữ liệu pháp luật công khai phù hợp từ các cơ quan nhà nước.

Nguồn dữ liệu cần hỗ trợ việc xác định nguồn gốc, thời điểm cập nhật và tình trạng hiệu lực của văn bản pháp luật.

Cơ chế thu thập, xử lý, lưu trữ và đồng bộ dữ liệu sẽ được quy định trong tài liệu kiến trúc và đặc tả hệ thống/phần mềm.

### STR-ENV-03 — Tích hợp thành phần AI

Tillegal có thể sử dụng mã nguồn AI công khai, mô hình tự vận hành hoặc API thương mại tùy theo khả năng đáp ứng yêu cầu chất lượng, bảo vệ dữ liệu và nguồn lực của dự án.

Việc lựa chọn nhà cung cấp, mô hình và phương án triển khai cụ thể chưa được chốt.

### STR-ENV-04 — Khả năng xử lý khi dịch vụ AI không khả dụng

Khi dịch vụ AI bên ngoài không khả dụng, Tillegal phải thông báo tình trạng dịch vụ cho người dùng.

Khả năng chuyển đổi tự động giữa các nhà cung cấp chưa phải yêu cầu bắt buộc của MVP.

### STR-ENV-05 — Hạ tầng triển khai

Hạ tầng triển khai cụ thể chưa được xác định. Hệ thống cần được thiết kế và triển khai trong giới hạn ngân sách, thời gian và năng lực kỹ thuật của nhóm.

### STR-ENV-06 — Quản lý dữ liệu hội thoại

Dữ liệu hội thoại và thông tin gắn với tài khoản cần được quản lý phù hợp với quyền truy cập và mục đích sử dụng đã xác định.

Việc sử dụng dữ liệu hội thoại cho mục đích cải thiện sản phẩm phải tuân theo ranh giới giữa môi trường demo/thử nghiệm và dịch vụ thực tế đã được thống nhất trong OpsCon.

---

# 5. Constraints (Ràng buộc từ Stakeholder về ngân sách, tiến độ, công nghệ)

## 5.1 Ràng buộc tiến độ

**CON-01 — Thời gian phát triển**

Thời gian phát triển dự kiến của dự án là khoảng hai tháng.

Đây là ràng buộc tiến độ quan trọng đối với phạm vi MVP. Nhóm cần ưu tiên các chức năng cốt lõi và tránh mở rộng phạm vi vượt quá nguồn lực sẵn có.

## 5.2 Ràng buộc ngân sách

**CON-02 — Ưu tiên giải pháp chi phí thấp**

Ngân sách chưa được xác định chính thức. Nhóm ưu tiên sử dụng mã nguồn, mô hình hoặc API miễn phí và các giải pháp sẵn có khi đáp ứng được nhu cầu của dự án.

Việc lựa chọn công nghệ không chỉ dựa trên chi phí mà còn cần xem xét chất lượng AI, khả năng bảo vệ dữ liệu và tính khả thi khi triển khai.

## 5.3 Ràng buộc hạ tầng

**CON-03 — Hạ tầng chưa được chốt**

Nhà cung cấp hạ tầng và phương án triển khai cụ thể chưa được xác định. Quyết định này cần phù hợp với tiến độ, ngân sách và năng lực quản trị của nhóm.

## 5.4 Ràng buộc nguồn lực

**CON-04 — Nhóm phát triển kiêm vận hành**

Nhóm phát triển đồng thời đảm nhận quản trị hệ thống, dữ liệu và đánh giá AI. Chưa có đội ngũ vận hành hoặc hỗ trợ pháp lý chuyên trách.

Do đó, các yêu cầu vận hành cần được giới hạn ở mức có thể thực hiện trong phạm vi nhân lực hiện có.

## 5.5 Ràng buộc công nghệ và dữ liệu

**CON-05 — Phụ thuộc vào dữ liệu và thành phần bên ngoài**

Khả năng của Tillegal phụ thuộc vào mức độ bao phủ, chất lượng và tính cập nhật của dữ liệu pháp luật, cũng như khả năng của các thành phần AI được lựa chọn.

Nhóm cần tránh tuyên bố năng lực vượt quá phạm vi đã được đánh giá.

**CON-06 — Bảo vệ dữ liệu khi sử dụng dịch vụ bên ngoài**

Việc sử dụng API hoặc dịch vụ AI thương mại phải phù hợp với yêu cầu bảo vệ dữ liệu của dự án. Ưu tiên phương án tự vận hành khi phù hợp và khả thi.

## 5.6 Ràng buộc phạm vi MVP

**CON-07 — Phạm vi MVP có giới hạn**

MVP tập trung vào Legal Q&A, Legal Advice và kiểm chứng căn cứ pháp lý trong phạm vi dữ liệu và năng lực có thể đánh giá được.

Các tính năng nâng cao như phân tích đầy đủ mọi trường hợp pháp lý giả định, hỗ trợ chiến lược pháp lý chuyên nghiệp cho người dùng phổ thông hoặc tự động chuyển đổi giữa nhiều dịch vụ AI có thể được xem xét ở giai đoạn sau.

---

# 6. Stakeholder Risks

| Mã rủi ro | Rủi ro | Tác động đến stakeholder | Mức ưu tiên |
| --- | --- | --- | --- |
| RSK-01 | AI trả lời sai, viện dẫn sai hoặc dùng căn cứ không hỗ trợ nhận định | Người dùng hiểu sai pháp luật; luật sư nhận kết quả không đáng tin cậy; giảm niềm tin vào hệ thống | Cao |
| RSK-02 | Dữ liệu pháp luật thiếu, lỗi thời hoặc chưa phản ánh sửa đổi, thay thế | Câu trả lời không phù hợp với quy định đang áp dụng | Cao |
| RSK-03 | Người dùng phổ thông hiểu nhầm câu trả lời AI là tư vấn pháp lý chuyên nghiệp có tính xác quyết | Người dùng có thể dựa vào kết quả không đủ căn cứ để đưa ra quyết định | Cao |
| RSK-04 | Rò rỉ lịch sử hội thoại, tài liệu hoặc thông tin định danh | Ảnh hưởng quyền riêng tư, độ tin cậy và khả năng sử dụng hệ thống | Cần kiểm soát |
| RSK-05 | Dịch vụ AI bên ngoài không khả dụng hoặc thay đổi điều kiện sử dụng | Gián đoạn trải nghiệm và hoạt động của hệ thống | Cần kiểm soát |
| RSK-06 | Quá trình cập nhật dữ liệu thất bại hoặc dữ liệu mới không được kiểm tra phù hợp | Hệ thống có thể tiếp tục sử dụng dữ liệu cũ hoặc dữ liệu không phù hợp | Cần kiểm soát |
| RSK-07 | Thời gian và nguồn lực hạn chế khiến một số chức năng không đạt kỳ vọng | Giảm mức độ hoàn thiện của MVP và khả năng triển khai thực tế | Cần kiểm soát |
| RSK-08 | Nhóm phát triển không đủ nguồn lực để xử lý lỗi pháp lý hoặc vận hành một cách chuyên trách | Lỗi có thể được phát hiện hoặc khắc phục chậm | Cần kiểm soát |

Ba rủi ro có mức ưu tiên cao nhất theo quyết định của stakeholder là RSK-01, RSK-02 và RSK-03.

Các biện pháp định hướng quản lý rủi ro gồm:

- Đánh giá chất lượng căn cứ pháp lý và mức độ hỗ trợ của căn cứ đối với nhận định.
- Theo dõi tình trạng hiệu lực và cập nhật dữ liệu pháp luật.
- Không đưa ra kết luận khi thiếu căn cứ và thông báo giới hạn của hệ thống.
- Hiển thị cảnh báo rằng AI không thay thế luật sư và khuyến nghị kiểm tra văn bản pháp luật gốc.
- Giới hạn quyền truy cập dữ liệu và ưu tiên giảm thiểu thông tin định danh khi đánh giá chất lượng AI.
- Kiểm thử, đánh giá và xác nhận mức độ ổn định trước khi phục vụ người dùng thực tế.

Danh sách này là cơ sở nhận diện và ưu tiên rủi ro ở cấp stakeholder. Kế hoạch xử lý chi tiết, người chịu trách nhiệm và mức rủi ro còn lại cần được quản lý trong tài liệu quản lý rủi ro của dự án nếu được xây dựng riêng.

---

# 7. Verification Criteria

Việc xác minh các yêu cầu stakeholder được thực hiện thông qua đối chiếu tài liệu, kiểm thử các luồng chính và đánh giá chất lượng AI.

Nhóm phát triển là bên chịu trách nhiệm đánh giá và quyết định mức độ đáp ứng trong phạm vi dự án. Không đặt thêm một quy trình nghiệm thu độc lập hoặc yêu cầu khảo sát người dùng bắt buộc ngoài phạm vi đã thống nhất.

## 7.1 Nguyên tắc xác minh

**VER-01 — Truy xuất yêu cầu**

Các yêu cầu trong StRS cần được đối chiếu với BRS, OpsCon, tài liệu đánh giá AI và các tài liệu SyRS/SRS liên quan để tránh mâu thuẫn hoặc bỏ sót nhu cầu quan trọng.

**VER-02 — Xác minh các luồng sử dụng chính**

Cần kiểm tra các luồng sử dụng của người dùng phổ thông, luật sư và admin trong phạm vi chức năng được triển khai.

**VER-03 — Xác minh chất lượng câu trả lời pháp lý**

Sử dụng bộ dữ liệu và phương pháp đánh giá hiện có để đánh giá chất lượng câu trả lời, khả năng áp dụng pháp luật vào tình huống và tính chính xác của căn cứ pháp lý.

**VER-04 — Xác minh hành vi khi thiếu căn cứ**

Cần kiểm tra rằng khi không có đủ căn cứ pháp lý, hệ thống không tự đưa ra kết luận không có cơ sở mà phải thể hiện giới hạn hoặc đề nghị bổ sung thông tin phù hợp.

**VER-05 — Xác minh các yêu cầu vận hành và bảo vệ dữ liệu**

Kiểm tra các chức năng vận hành chính, hành vi khi dịch vụ không khả dụng và việc giới hạn truy cập dữ liệu trong phạm vi chức năng đã triển khai.

**VER-06 — Đánh giá mức độ sẵn sàng**

Nhóm phát triển đánh giá hệ thống có đủ ổn định để phục vụ người dùng thực tế hay không dựa trên kết quả kiểm thử, đánh giá chất lượng AI và nhận định của nhóm. StRS không áp đặt một checklist nghiệm thu cứng chưa được thống nhất.

## 7.2 Bảng tiêu chí xác minh

| Mã tiêu chí | Yêu cầu được xác minh | Phương pháp xác minh | Căn cứ đánh giá |
| --- | --- | --- | --- |
| VER-07 | STR-OPS-01, STR-OPS-02, STR-FUN-01 | Kiểm thử luồng hỏi đáp bằng tiếng Việt | Yêu cầu BRS/SRS và các trường hợp kiểm thử hiện có |
| VER-08 | STR-FUN-02, STR-OPS-03, STR-OPS-04 | Kiểm thử câu hỏi ngắn, tình huống dài và hội thoại nhiều lượt | Bộ dữ liệu và kịch bản đánh giá của dự án |
| VER-09 | STR-FUN-03, STR-FUN-04, STR-QUA-01 | Đối chiếu căn cứ pháp lý với nhận định mà căn cứ cần hỗ trợ | Tiêu chí đánh giá Legal Q&A và Citation Verification |
| VER-10 | STR-FUN-05, STR-QUA-03 | Kiểm tra việc sử dụng tình trạng hiệu lực và thời điểm áp dụng | Dữ liệu pháp luật và bộ trường hợp kiểm thử phù hợp |
| VER-11 | STR-OPS-05, STR-FUN-06, STR-QUA-02 | Kiểm thử tình huống thiếu thông tin hoặc không có căn cứ phù hợp | Tiêu chí đánh giá hành vi từ chối kết luận và nêu giới hạn |
| VER-12 | STR-OPS-08, STR-ENV-02 | Kiểm tra quy trình cập nhật, xử lý lỗi và khả năng giữ dữ liệu cập nhật thành công gần nhất | Quy trình vận hành và kiểm thử dữ liệu |
| VER-13 | STR-OPS-09, STR-ENV-04 | Mô phỏng tình trạng dịch vụ AI không khả dụng | Kịch bản kiểm thử vận hành |
| VER-14 | STR-QUA-05, STR-QUA-06, STR-ENV-06 | Rà soát quyền truy cập và cách xử lý dữ liệu theo phạm vi đã triển khai | Yêu cầu bảo vệ dữ liệu và đặc tả bảo mật |
| VER-15 | STR-OPS-06, STR-OPS-07, STR-FUN-09 | Kiểm tra khả năng thực hiện quy trình đánh giá, tổng hợp lỗi và đánh giá lại | Tài liệu đánh giá AI và quy trình phát triển |
| VER-16 | STR-QUA-04, STR-QUA-09, STR-QUA-10 | Rà soát tính dễ hiểu, nhất quán, cách trình bày nguồn và thông báo giới hạn | Tiêu chí chất lượng đã thống nhất trong dự án |
| VER-17 | STR-QUA-07, STR-QUA-08 | Kiểm thử độ ổn định và ghi nhận thời gian phản hồi nếu có thực hiện đánh giá hiệu năng | Kế hoạch thử nghiệm và nguồn lực hiện có |
| VER-18 | STR-OPS-10, STR-QUA-10 | Rà soát cảnh báo về vai trò của AI và việc kiểm tra văn bản gốc | Nội dung giao diện và yêu cầu sản phẩm |

Các tiêu chí trên là định hướng xác minh ở cấp stakeholder. Ngưỡng định lượng, cấu hình môi trường thử nghiệm, cách lấy mẫu, cách tính điểm và điều kiện đạt/trượt cụ thể sẽ được xác định trong tài liệu đánh giá AI hoặc kế hoạch kiểm thử phù hợp.

## 7.3 Cơ sở đánh giá và quyết định

Việc đánh giá mức độ đáp ứng StRS dựa trên các cơ sở sau:

1. **Tính đúng đắn của căn cứ pháp lý:** Căn cứ phải phù hợp và hỗ trợ được nhận định liên quan.
2. **Khả năng áp dụng vào tình huống:** Câu trả lời cần xem xét tình huống người dùng cung cấp thay vì chỉ khớp từ khóa.
3. **Hành vi khi không đủ căn cứ:** Hệ thống không được kết luận bừa; cần thông báo giới hạn hoặc đề nghị bổ sung thông tin.
4. **Khả năng sử dụng:** Hai nhóm người dùng chính có thể thực hiện các luồng sử dụng đã xác định.
5. **Khả năng vận hành:** Nhóm phát triển có thể duy trì hệ thống, cập nhật dữ liệu và thực hiện đánh giá chất lượng AI trong phạm vi nguồn lực hiện có.
6. **Bảo vệ dữ liệu:** Các yêu cầu bảo vệ dữ liệu và giới hạn quyền truy cập được xem xét trong các chức năng đã triển khai.

Bộ dữ liệu đánh giá hiện có và các tiêu chí đã thống nhất trong tài liệu đánh giá AI là cơ sở chính để xác minh chất lượng. Phản hồi khảo sát người dùng, nếu thu thập được, là nguồn tham khảo bổ sung và không thay thế đánh giá nội bộ.

Nếu một chức năng chưa đạt kỳ vọng, nhóm phát triển có thể cải thiện và đánh giá lại khi còn đủ thời gian và nguồn lực. Nếu chưa thể cải thiện, nhóm cần công bố giới hạn thực tế của chức năng đó và tránh tuyên bố năng lực vượt quá kết quả đánh giá.

**Kết luận:** StRS này xác định nhu cầu và kỳ vọng ở cấp stakeholder cho Tillegal. Các yêu cầu cần được tiếp tục truy xuất và cụ thể hóa trong SyRS/SRS, kế hoạch kiểm thử và tài liệu đánh giá AI. Những nội dung còn chưa chốt cần được giữ ở trạng thái mở cho đến khi nhóm phát triển có đủ căn cứ để ra quyết định.