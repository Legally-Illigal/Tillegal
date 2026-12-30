# Document 2: Business Requirement Specification

Create by: Alpha Tùng
Created time: October 10, 2026 4:38 PM
Last edited by: Trang Thuỳ
Last updated time: October 12, 2026 3:34 PM
Version: v0.1

# Tillegal — Vietnamese Legal AI Assistant

| Thuộc tính | Giá trị |
| --- | --- |
| Tên dự án | Tillegal |
| Tên tài liệu | Business Requirements Specification (BRS) |
| Phiên bản | 1.0 — Draft |
| Trạng thái | Bản dự thảo phục vụ rà soát và xác nhận |
| Đơn vị phát triển | Nhóm phát triển Tillegal |
| Đối tượng sử dụng chính | Người dân và luật sư |
| Phạm vi sản phẩm | Trợ lý AI hỗ trợ hỏi đáp, giải thích và phân tích pháp luật Việt Nam; kiểm chứng căn cứ pháp lý |
| Cơ sở xây dựng | Thông tin thu thập qua phỏng vấn nhóm phát triển và template BRS 7 chương đã thống nhất |

# 1. Introduction

## 1.1 Purpose

Tài liệu Business Requirements Specification (BRS) xác định bối cảnh kinh doanh, mục tiêu, phạm vi, giá trị mang lại và các yêu cầu nghiệp vụ cấp cao của dự án Tillegal.

Tài liệu nhằm:

- Thống nhất nhận thức giữa các thành viên phát triển về vấn đề kinh doanh mà Tillegal hướng tới giải quyết.
- Xác định các nhóm người dùng, nhu cầu và giá trị mà sản phẩm cần cung cấp.
- Xác định các năng lực nghiệp vụ cốt lõi và phạm vi phát triển của Minimum Viable Product (MVP).
- Thiết lập cơ sở để xây dựng và đối chiếu các tài liệu yêu cầu ở những tầng tiếp theo, bao gồm Operational Concept (OpsCon), Stakeholder Requirements Specification (StRS), System Requirements Specification (SyRS) và Software Requirements Specification (SRS).
- Làm cơ sở đánh giá mức độ đáp ứng mục tiêu của MVP thông qua chất lượng câu trả lời pháp lý, khả năng kiểm chứng căn cứ và phản hồi từ người dùng.

BRS tập trung vào **nhu cầu kinh doanh và kết quả mong muốn**, không quy định chi tiết kiến trúc phần mềm, thuật toán AI, cấu trúc dữ liệu, API hoặc phương án triển khai kỹ thuật.

## 1.2 Scope

### 1.2.1 Product scope

Tillegal là sản phẩm trợ lý AI tập trung vào pháp luật Việt Nam, cung cấp khả năng tương tác bằng ngôn ngữ tự nhiên nhằm hỗ trợ người dùng tìm hiểu quy định pháp luật, phân tích tình huống và kiểm tra tính chính xác của các căn cứ pháp lý.

Sản phẩm bao gồm ba năng lực nghiệp vụ chính:

1. **Legal Q&A - Hỏi đáp pháp luật:** Trả lời câu hỏi bằng ngôn ngữ tự nhiên, giải thích quy định liên quan và cung cấp căn cứ pháp lý có thể kiểm chứng.
2. **Legal Advice - Hỗ trợ phân tích tình huống pháp lý:** Giải thích và phân tích cách áp dụng quy định vào tình huống cụ thể. Đối với luật sư, sản phẩm có thể hỗ trợ phân tích các phương án xử lý, hệ quả pháp lý và bước tiếp theo.
3. **Legal Citation Verification - Kiểm chứng trích dẫn pháp lý:** Kiểm tra căn cứ được sử dụng trong câu trả lời hoặc trích dẫn, nhận diện trường hợp căn cứ không chính xác, không hỗ trợ nhận định, không phù hợp với tình huống hoặc không còn hiệu lực tại thời điểm liên quan.

Ba năng lực trên thuộc cùng một sản phẩm hội thoại. Kiểm chứng trích dẫn có thể được thực hiện ngay trong câu trả lời hoặc khi người dùng cung cấp một nhận định, điều khoản hay trích dẫn có sẵn để kiểm tra.

### 1.2.2 MVP scope

MVP hướng tới việc chứng minh giá trị thực tiễn của Tillegal và tạo cơ sở đánh giá sản phẩm thông qua bộ dữ liệu, phương pháp đánh giá và phản hồi người dùng.

Phạm vi MVP bao gồm:

- Hỏi đáp pháp luật Việt Nam bằng ngôn ngữ tự nhiên.
- Giải thích quy định và căn cứ pháp lý liên quan.
- Hỗ trợ phân tích tình huống pháp lý ở mức phù hợp với đối tượng sử dụng.
- Kiểm chứng trích dẫn pháp lý độc lập hoặc tích hợp trong câu trả lời.
- Cung cấp thông tin nguồn, điều khoản và đường dẫn để người dùng kiểm tra.
- Xem xét tính phù hợp của căn cứ với tình huống và thời điểm pháp lý liên quan.
- Xử lý trường hợp thiếu dữ kiện hoặc thiếu căn cứ bằng cách trả lời một phần, yêu cầu bổ sung thông tin hoặc nêu rõ giới hạn kết luận.
- Đánh giá sản phẩm theo các tiêu chí chất lượng đã được nhóm xác định.
- Thu thập phản hồi người dùng để bổ sung bằng chứng đánh giá MVP.

MVP hướng tới phạm vi pháp luật Việt Nam rộng, nhưng mức độ hỗ trợ thực tế phụ thuộc vào dữ liệu, chất lượng nguồn và kết quả đánh giá. Không mặc định rằng MVP đã bao phủ đầy đủ mọi lĩnh vực pháp luật hoặc đạt chất lượng đồng đều trên toàn bộ phạm vi đó.

### 1.2.3 Out of scope

Các nội dung sau không thuộc phạm vi cam kết của BRS hiện tại:

- Thay thế luật sư hoặc đưa ra kết luận pháp lý có giá trị thay thế hoạt động tư vấn chuyên nghiệp.
- Thực hiện các quy trình cung cấp dịch vụ pháp lý ngoài phạm vi tương tác hỏi đáp và hỗ trợ phân tích của sản phẩm.
- Cam kết kết quả pháp lý hoặc bảo đảm người dùng sẽ đạt được một kết quả cụ thể trong tranh chấp, giao dịch hay thủ tục pháp lý.
- Cam kết MVP đã chứng minh được hiệu quả thương mại hoặc tỷ lệ chuyển đổi người dùng thành khách hàng.
- Cam kết bao phủ toàn bộ pháp luật Việt Nam với chất lượng đồng đều ngay trong MVP.
- Quy định chi tiết kiến trúc, mô hình AI, pipeline xử lý dữ liệu, phương pháp truy xuất, API, thiết kế giao diện và hạ tầng triển khai; các nội dung này thuộc những tài liệu yêu cầu và thiết kế tương ứng.

## 1.3 Product/Business Overview

### 1.3.1 Business background

Pháp luật có hệ thống quy định phức tạp, thường xuyên thay đổi và đòi hỏi người sử dụng phải xác định đúng văn bản, điều khoản, điều kiện áp dụng và hiệu lực tại thời điểm liên quan.

Đối với người dân, việc tiếp cận thông tin pháp luật và hiểu cách áp dụng quy định vào tình huống thực tế có thể gặp khó khăn. Người dùng có thể phải tìm kiếm trên nhiều nguồn, tự đối chiếu thông tin hoặc tìm đến người có chuyên môn.

Đối với luật sư, quá trình nghiên cứu pháp luật có thể yêu cầu tìm kiếm văn bản, xác định quy định áp dụng, đối chiếu căn cứ và kiểm tra lại nguồn trước khi sử dụng trong công việc chuyên môn.

Các công cụ AI phổ thông có thể hỗ trợ hỏi đáp, nhưng độ tin cậy của câu trả lời, khả năng xác minh căn cứ và việc nhận diện hiệu lực pháp luật là những vấn đề cần được đánh giá cẩn trọng trong bối cảnh pháp luật Việt Nam.

Những nội dung trên là cơ sở hình thành bài toán kinh doanh của Tillegal. Mức độ phổ biến, tác động và quy mô của từng vấn đề cần được kiểm chứng thêm thông qua hoạt động đánh giá và khảo sát.

### 1.3.2 Product vision

Tillegal hướng tới trở thành trợ lý AI hỗ trợ tiếp cận, giải thích và nghiên cứu pháp luật Việt Nam, trong đó câu trả lời không chỉ cung cấp thông tin mà còn giúp người dùng kiểm tra căn cứ làm cơ sở cho thông tin đó.

Định hướng dài hạn là mở rộng phạm vi hỗ trợ trên các lĩnh vực pháp luật Việt Nam, duy trì khả năng kiểm chứng nguồn và nâng cao độ tin cậy của câu trả lời.

Tillegal không định vị mình là công cụ thay thế hoàn toàn chuyên gia pháp lý. Sản phẩm hướng tới hỗ trợ người dân hiểu thông tin pháp luật và hỗ trợ luật sư trong hoạt động nghiên cứu, đối chiếu căn cứ và phân tích tình huống.

### 1.3.3 Stakeholders and user groups

| Nhóm | Vai trò | Nhu cầu và lợi ích chính |
| --- | --- | --- |
| Người dân | Người dùng chính | Tiếp cận thông tin pháp luật dễ hiểu, hiểu quy định liên quan và có căn cứ để tự kiểm tra. |
| Luật sư | Người dùng chính | Kiểm tra căn cứ, tra cứu nguồn, hỗ trợ phân tích tình huống và giảm công sức nghiên cứu thủ công. |
| Nhóm phát triển Tillegal | Chủ sở hữu và đơn vị phát triển dự án | Xác định mục tiêu, phạm vi, tiêu chí đánh giá và định hướng phát triển sản phẩm. |
| Doanh nghiệp giả định đứng sau sản phẩm | Bên hưởng lợi gián tiếp theo định hướng kinh doanh | Thu hút người dùng tiềm năng, xây dựng niềm tin và có thể phát triển cơ hội sử dụng các dịch vụ pháp lý khác. |

Người dân và luật sư là hai nhóm người dùng có mức độ ưu tiên ngang nhau. Tuy nhiên, nhu cầu tương tác khác nhau: người dân cần lời giải thích dễ hiểu và không quá phức tạp; luật sư cần khả năng làm việc với nhiều dữ kiện, hội thoại nhiều lượt và căn cứ pháp lý có thể kiểm tra.

### 1.3.4 Business model and value proposition

Mô hình kinh doanh định hướng của Tillegal là cung cấp chatbot hỗ trợ pháp luật miễn phí nhằm thu hút người dùng tiềm năng cho các dịch vụ pháp lý khác của doanh nghiệp giả định.

Giá trị được kỳ vọng:

- **Đối với người dân:** Giúp tiếp cận thông tin pháp luật dễ hiểu hơn, nhận diện căn cứ liên quan và hiểu rõ hơn những điểm chưa thể kết luận.
- **Đối với luật sư:** Hỗ trợ xác định căn cứ, kiểm tra trích dẫn và giảm công sức tra cứu thủ công.
- **Đối với doanh nghiệp:** Tạo kênh tiếp cận khách hàng tiềm năng, xây dựng niềm tin và mở ra cơ hội phát triển dịch vụ pháp lý.

Mô hình trên là định hướng kinh doanh dài hạn. MVP không bắt buộc phải chứng minh doanh thu, tỷ lệ chuyển đổi hoặc tính khả thi thương mại bằng số liệu thực tế.

## 1.4 Definitions, Acronyms, and Abbreviations

| Thuật ngữ | Định nghĩa |
| --- | --- |
| BRS | Business Requirements Specification — Tài liệu đặc tả yêu cầu kinh doanh. |
| OpsCon | Operational Concept — Khái niệm vận hành hệ thống. |
| StRS | Stakeholder Requirements Specification — Tài liệu đặc tả yêu cầu các bên liên quan. |
| SyRS | System Requirements Specification — Tài liệu đặc tả yêu cầu hệ thống. |
| SRS | Software Requirements Specification — Tài liệu đặc tả yêu cầu phần mềm. |
| MVP | Minimum Viable Product — Phiên bản sản phẩm khả dụng tối thiểu phục vụ kiểm chứng giá trị cốt lõi. |
| Legal Q&A | Năng lực hỏi đáp và giải thích pháp luật. |
| Legal Advice | Năng lực hỗ trợ phân tích tình huống pháp lý và cách áp dụng quy định. |
| Legal Citation Verification | Năng lực kiểm tra tính chính xác, phù hợp và khả năng hỗ trợ nhận định của căn cứ pháp lý. |
| Căn cứ pháp lý | Văn bản, điều khoản hoặc quy định được sử dụng để hỗ trợ một nhận định pháp lý. |
| Tính hiệu lực | Trạng thái hiệu lực của văn bản hoặc quy định tại thời điểm có liên quan. |
| Retrieval | Hoạt động truy xuất tài liệu hoặc thông tin liên quan đến câu hỏi. |
| Baseline | Mốc tham chiếu dùng để định hướng phát triển hoặc đánh giá hệ thống. |
| L-MARS | Nghiên cứu được nhóm lựa chọn làm tài liệu tham khảo về kiến trúc và workflow cho hệ thống. |
| As-Is | Trạng thái hoặc quy trình hiện tại. |
| To-Be | Trạng thái hoặc quy trình mong muốn sau khi có giải pháp. |

# 2. Referenced Documents

Các tài liệu sau là cơ sở tham chiếu cho việc xây dựng và phát triển Tillegal. Phiên bản, ngày ban hành và trạng thái áp dụng cần được quản lý trong danh mục tài liệu chính thức của dự án.

| Mã | Tài liệu | Mục đích tham chiếu |
| --- | --- | --- |
| REF-01 | ISO/IEC/IEEE 29148:2018 — Requirements Engineering | Tham khảo nguyên tắc xây dựng và quản lý yêu cầu. |
| REF-02 | L-MARS — nghiên cứu tại [https://arxiv.org/html/2509.00761v3](https://arxiv.org/html/2509.00761v3) | Tham khảo kiến trúc và workflow phục vụ phát triển hệ thống. |
| REF-03 | Danh mục nguồn pháp luật Việt Nam do nhóm xác định | Cung cấp nguồn pháp lý phục vụ xây dựng dữ liệu và đánh giá hệ thống. |
| REF-04 | Bộ dữ liệu đánh giá Tillegal | Phục vụ đánh giá Legal Q&A, Legal Advice và Legal Citation Verification. |
| REF-05 | Bộ tiêu chí và phương pháp đánh giá Tillegal | Xác định cách đánh giá chất lượng và kết quả của các năng lực cốt lõi. |
| REF-06 | Các tài liệu yêu cầu tiếp theo của Tillegal: OpsCon, StRS, SyRS và SRS | Phân rã và đặc tả các yêu cầu vận hành, bên liên quan, hệ thống và phần mềm. |

**Lưu ý:** REF-03 đến REF-05 là các nhóm tài liệu được nhóm cho biết đã xác định hoặc xây dựng. Tên chính thức, phiên bản và vị trí lưu trữ cần được bổ sung vào danh mục tài liệu dự án.

# 3. Business Context and Operational Concept

## 3.1 Business Goals and Objectives

Các mục tiêu kinh doanh dưới đây được xác định làm cơ sở định hướng phát triển và đánh giá Tillegal. Các mã BO được sử dụng để hỗ trợ truy vết giữa mục tiêu kinh doanh, yêu cầu và tiêu chí đánh giá.

### 3.1.1 Business goals

| ID | Mục tiêu | Mô tả | Kết quả kỳ vọng |
| --- | --- | --- | --- |
| BO-01 | Nâng cao độ tin cậy của câu trả lời pháp lý | Bảo đảm câu trả lời được xây dựng trên căn cứ phù hợp và hạn chế nhận định sai lệch. | Người dùng có thể kiểm tra căn cứ và hiểu giới hạn của câu trả lời. |
| BO-02 | Nâng cao hiệu quả tra cứu và kiểm chứng | Hỗ trợ xác định nguồn, điều khoản và kiểm tra trích dẫn để giảm công sức tra cứu thủ công. | Luật sư có thêm công cụ hỗ trợ nghiên cứu và đối chiếu căn cứ. |
| BO-03 | Cải thiện khả năng tiếp cận thông tin pháp luật | Giúp người dân tiếp cận và hiểu các quy định pháp luật liên quan đến vấn đề của mình. | Người dùng có thể hiểu quy định và xác định khi nào cần bổ sung thông tin hoặc tìm hỗ trợ chuyên môn. |
| BO-04 | Kiểm chứng giá trị và tính khả thi của MVP | Đánh giá sản phẩm thông qua bộ đánh giá hiện có và phản hồi người dùng. | Có cơ sở nhận xét về chất lượng, giới hạn và hướng cải tiến của Tillegal. |
| BO-05 | Khảo sát tiềm năng kinh doanh dài hạn | Xem xét khả năng dùng Tillegal làm kênh thu hút khách hàng cho các dịch vụ pháp lý khác. | Hình thành cơ sở định hướng thương mại trong tương lai. |

BO-01 đến BO-04 là các mục tiêu chính của MVP. BO-05 là cơ hội dài hạn, không phải điều kiện nghiệm thu bắt buộc của MVP.

### 3.1.2 Evaluation principles

Việc đánh giá Tillegal cần tuân thủ các nguyên tắc sau:

- **Ưu tiên chất lượng pháp lý:** Độ chính xác của căn cứ là ưu tiên hàng đầu. Câu trả lời đúng kết luận nhưng dẫn sai căn cứ vẫn được xem là thất bại.
- **Ưu tiên khả năng kiểm chứng:** Trích dẫn phải thực sự hỗ trợ nhận định tương ứng, không chỉ đơn thuần là một văn bản pháp luật có liên quan.
- **Đánh giá tính phù hợp:** Căn cứ cần phù hợp với tình huống và thời điểm pháp lý liên quan.
- **Minh bạch về giới hạn:** Khi thiếu dữ kiện hoặc không đủ căn cứ, hệ thống cần nêu rõ giới hạn thay vì khẳng định thiếu cơ sở.
- **Sử dụng phương pháp đánh giá hiện có:** Các metric và phương pháp đánh giá cụ thể được quản lý trong tài liệu đánh giá chuyên biệt, không lặp lại chi tiết trong BRS.
- **Kết hợp đánh giá chuyên môn và phản hồi người dùng:** Nhóm phát triển chịu trách nhiệm đánh giá chính; khảo sát người dùng cung cấp bằng chứng bổ sung.

Các mục tiêu này không tự tạo ra ngưỡng định lượng mới. Ngưỡng chất lượng và điều kiện nghiệm thu chi tiết phải căn cứ vào bộ tiêu chí đã được nhóm xác định.

### 3.1.3 Business success indicators

| Mục tiêu | Chỉ báo thành công | Cách xác định |
| --- | --- | --- |
| BO-01 | Kết quả đánh giá chất lượng pháp lý | Sử dụng bộ tiêu chí và dữ liệu đánh giá hiện có. |
| BO-02 | Khả năng xác định và kiểm chứng căn cứ | Đánh giá chất lượng trích dẫn, tính hỗ trợ nhận định và khả năng truy cập nguồn. |
| BO-03 | Mức độ hữu ích và dễ hiểu đối với người dân | Kết hợp đánh giá câu trả lời và phản hồi khảo sát người dùng. |
| BO-04 | Khả năng đáp ứng các kịch bản đánh giá của MVP | Tổng hợp kết quả đánh giá ba năng lực cốt lõi (product scope) và phản hồi người dùng. |
| BO-05 | Bằng chứng sơ bộ về tiềm năng kinh doanh | Là nội dung nghiên cứu dài hạn, chưa phải chỉ báo nghiệm thu MVP. |

Các ngưỡng số, cỡ mẫu khảo sát và quy tắc tổng hợp điểm không được xác định trong BRS này vì nhóm đã có tài liệu đánh giá riêng.

## 3.2 Business Model & Value Proposition

### 3.2.1 Business model

Mô hình kinh doanh định hướng của Tillegal là cung cấp công cụ hỏi đáp pháp luật miễn phí để thu hút người dùng có nhu cầu tìm hiểu hoặc giải quyết vấn đề pháp lý. Trong dài hạn, doanh nghiệp giả định có thể phát triển mối quan hệ với những người dùng có nhu cầu sử dụng dịch vụ pháp lý chuyên nghiệp.

Các thành phần của mô hình:

| Thành phần | Mô tả |
| --- | --- |
| Giá trị cung cấp | Hỏi đáp pháp luật, giải thích quy định, hỗ trợ phân tích tình huống và kiểm chứng căn cứ. |
| Nhóm người dùng | Người dân và luật sư. |
| Kênh tiếp cận | Chatbot Tillegal. |
| Cơ chế tạo giá trị | Giúp người dùng tiếp cận thông tin pháp luật có căn cứ và giảm công sức tra cứu. |
| Cơ chế thương mại dài hạn | Có thể kết nối người dùng có nhu cầu với các dịch vụ pháp lý khác của doanh nghiệp. |
| Nguồn doanh thu | Chưa xác định chi tiết; không phải điều kiện bắt buộc của MVP. |
| Quy trình chuyển đổi người dùng thành khách hàng | Chưa xác định; có thể do người dùng chủ động liên hệ hoặc doanh nghiệp tiếp cận phù hợp. |

Phạm vi dịch vụ pháp lý trong mô hình dài hạn chưa được xác định thành danh mục chính thức. Vì vậy, BRS chỉ ghi nhận định hướng kết nối với các dịch vụ pháp lý khác, không cam kết một danh mục dịch vụ cụ thể.

### 3.2.2 Value proposition

**Đối với người dân**

- Đặt câu hỏi bằng ngôn ngữ tự nhiên.
- Nhận giải thích về quy định pháp luật liên quan.
- Xem căn cứ và đường dẫn để tự kiểm tra thông tin.
- Hiểu cách quy định có thể áp dụng vào tình huống của mình khi dữ kiện đủ.
- Biết thông tin nào còn thiếu hoặc khi nào cần tìm đến người có chuyên môn.

**Đối với luật sư**

- Tra cứu căn cứ pháp lý liên quan đến vấn đề cần nghiên cứu.
- Kiểm tra trích dẫn và mức độ hỗ trợ của nguồn đối với nhận định.
- Tiếp cận đường dẫn nguồn để giảm công sức tìm kiếm và đối chiếu thủ công.
- Hỗ trợ phân tích các tình huống có nhiều dữ kiện và nhiều lượt trao đổi.
- Hỗ trợ xem xét các phương án và hệ quả pháp lý, trong phạm vi căn cứ cho phép.

**Đối với doanh nghiệp**

- Xây dựng một kênh tiếp cận người dùng quan tâm đến pháp luật.
- Tạo cơ hội xây dựng niềm tin thông qua khả năng kiểm chứng nguồn.
- Tạo tiền đề cho việc phát triển dịch vụ pháp lý trong tương lai.

Các giá trị trên là kết quả kỳ vọng, không phải tuyên bố rằng sản phẩm đã chứng minh được mức độ cải thiện hoặc hiệu quả kinh tế.

## 3.3 As-Is vs. To-Be Process Flow

Các quy trình As-Is dưới đây là mô hình nghiệp vụ giả định dùng để xác định bài toán cần giải quyết. Chúng chưa được xác nhận bằng nghiên cứu người dùng đại diện.

### 3.3.1 General users

**As-Is — Quy trình hiện tại**

1. Người dùng phát sinh câu hỏi hoặc vấn đề pháp lý.
2. Người dùng tìm kiếm trên Internet, hỏi người quen hoặc sử dụng công cụ AI phổ thông.
3. Người dùng đọc và đối chiếu thông tin từ các nguồn khác nhau.
4. Người dùng tự đánh giá mức độ tin cậy, tính phù hợp và hiệu lực của căn cứ.
5. Nếu chưa đủ thông tin hoặc vấn đề phức tạp, người dùng tiếp tục tra cứu hoặc tìm đến người có chuyên môn.

**To-Be — Quy trình mong muốn**

1. Người dùng đặt câu hỏi pháp lý bằng ngôn ngữ tự nhiên trên Tillegal.
2. Tillegal xác định vấn đề và cung cấp câu trả lời dựa trên các căn cứ liên quan.
3. Hệ thống hiển thị nguồn, điều khoản và đường dẫn để người dùng kiểm chứng.
4. Nếu có đủ dữ kiện, hệ thống giải thích quy định và hỗ trợ áp dụng vào tình huống.
5. Nếu thiếu dữ kiện hoặc căn cứ chưa đủ, hệ thống nêu rõ giới hạn và yêu cầu bổ sung thông tin khi cần.
6. Người dùng tiếp tục trao đổi hoặc chủ động tìm hỗ trợ chuyên môn nếu vấn đề vượt quá khả năng kết luận của hệ thống.

### 3.3.2 Lawyers

**As-Is — Quy trình hiện tại**

1. Luật sư xác định vấn đề pháp lý cần nghiên cứu.
2. Luật sư tìm kiếm văn bản và điều khoản liên quan.
3. Luật sư đối chiếu các căn cứ, xác định tính phù hợp với tình huống và thời điểm.
4. Luật sư xây dựng lập luận và kiểm tra lại nguồn trước khi sử dụng trong công việc chuyên môn.

**To-Be — Quy trình mong muốn**

1. Luật sư đặt câu hỏi, mô tả tình huống hoặc cung cấp trích dẫn cần kiểm tra cho Tillegal.
2. Tillegal cung cấp phân tích và căn cứ pháp lý liên quan.
3. Hệ thống đưa ra đường dẫn nguồn và hỗ trợ kiểm tra mức độ phù hợp của căn cứ.
4. Luật sư sử dụng nguồn để kiểm tra, đối chiếu và hoàn thiện phân tích chuyên môn.
5. Luật sư chịu trách nhiệm xác minh và quyết định việc sử dụng kết quả trong công việc thực tế.

### 3.3.3 Citation verification

Kiểm chứng trích dẫn có thể diễn ra theo hai luồng:

- **Luồng tích hợp:** Tillegal trả lời câu hỏi và cung cấp căn cứ; người dùng kiểm tra liệu căn cứ có hỗ trợ các nhận định trong câu trả lời hay không.
- **Luồng độc lập:** Người dùng cung cấp một nhận định, điều khoản hoặc trích dẫn có sẵn; Tillegal kiểm tra tính chính xác, mức độ hỗ trợ, sự phù hợp và tình trạng hiệu lực khi có đủ thông tin.

Trong cả hai luồng, việc xác định một văn bản có liên quan về chủ đề không đồng nghĩa với việc văn bản đó đủ căn cứ để chứng minh một nhận định cụ thể.

# 4. Business Requirements

## 4.1 Core Business Capabilities

Các yêu cầu dưới đây mô tả năng lực nghiệp vụ ở cấp sản phẩm. Chi tiết kỹ thuật, giao diện, API, dữ liệu và quy trình xử lý nội bộ sẽ được đặc tả trong các tài liệu tiếp theo.

### 4.1.1 Legal Q&A

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-01 | Tillegal phải cho phép người dùng đặt câu hỏi pháp luật bằng ngôn ngữ tự nhiên. | Must |
| BR-02 | Tillegal phải cung cấp câu trả lời dựa trên căn cứ pháp lý phù hợp với câu hỏi và tình huống. | Must |
| BR-03 | Câu trả lời phải cung cấp thông tin nguồn và căn cứ pháp lý có thể kiểm chứng. | Must |
| BR-04 | Căn cứ được trích dẫn phải thực sự hỗ trợ nhận định tương ứng trong câu trả lời. | Must |
| BR-05 | Hệ thống phải xem xét tính phù hợp của căn cứ với tình huống và thời điểm pháp lý liên quan. | Must |
| BR-06 | Hệ thống phải hỗ trợ hội thoại nhiều lượt để người dùng tiếp tục làm rõ câu hỏi. | Must |
| BR-07 | Khi dữ kiện chưa đủ, hệ thống phải có khả năng yêu cầu bổ sung thông tin hoặc nêu rõ giới hạn kết luận. | Must |
| BR-08 | Câu trả lời phải ưu tiên tính đúng đắn của quy định và căn cứ hơn tính trôi chảy hoặc sự tự tin trong diễn đạt. | Must |

### 4.1.2 Legal Advice

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-09 | Tillegal phải hỗ trợ giải thích quy định pháp luật liên quan đến tình huống cụ thể. | Must |
| BR-10 | Với người dân, hệ thống phải ưu tiên giải thích quy định và cách áp dụng; không mặc định đưa ra chiến lược xử lý pháp lý như một luật sư đại diện. | Must |
| BR-11 | Với luật sư, hệ thống cần hỗ trợ phân tích tình huống có nhiều dữ kiện và nhiều lượt trao đổi. | Must |
| BR-12 | Với luật sư, hệ thống có thể hỗ trợ xem xét các phương án, hệ quả pháp lý và bước tiếp theo khi có đủ căn cứ. | Should |
| BR-13 (Giống BR-07) | Khi chưa đủ căn cứ để kết luận, hệ thống phải thể hiện rõ điều chưa thể xác định và những thông tin cần bổ sung. | Must |
| BR-14 | Hệ thống phải tránh trình bày suy đoán hoặc nhận định chưa được hỗ trợ bởi căn cứ như kết luận chắc chắn. | Must |

### 4.1.3 Legal Citation Verification

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-15 | Tillegal phải hỗ trợ kiểm chứng trích dẫn pháp lý trong câu trả lời do hệ thống tạo ra. | Must |
| BR-16 | Tillegal phải hỗ trợ kiểm chứng nhận định hoặc trích dẫn do người dùng cung cấp. | Must |
| BR-17 | Hệ thống phải phân biệt việc văn bản có liên quan với việc văn bản thực sự hỗ trợ nhận định cần kiểm chứng. | Must |
| BR-18 | Trường hợp căn cứ sai hoặc không hỗ trợ nhận định phải được xem là lỗi chất lượng, kể cả khi kết luận cuối cùng tình cờ đúng. | Must |
| BR-19 | Hệ thống phải xem xét tình trạng hiệu lực và các thay đổi pháp lý liên quan khi xác minh trích dẫn. | Must |
| BR-20 (Giống BR-07) | Khi không thể xác định chắc chắn tính đúng đắn hoặc mức độ hỗ trợ của trích dẫn, hệ thống phải thể hiện rõ giới hạn đó. | Must |

### 4.1.4 Nguồn pháp luật và tính cập nhật

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-21 | Hệ thống phải sử dụng nguồn pháp luật được nhóm xác định và cho phép người dùng kiểm tra nguồn được viện dẫn. | Must |
| BR-22 | Hệ thống phải ưu tiên căn cứ phù hợp với tình huống thay vì chỉ lựa chọn tài liệu có mức độ tương đồng nội dung cao. | Must |
| BR-23 | Khi người dùng không chỉ định thời điểm, hệ thống phải ưu tiên pháp luật áp dụng tại thời điểm hỏi, có xét đến quy định chuyển tiếp hoặc yếu tố thời gian có liên quan khi cần. | Must |
| BR-24 | Khi người dùng chỉ định một thời điểm pháp lý khác, hệ thống phải xem xét quy định áp dụng tại thời điểm đó nếu dữ liệu cho phép. | Must |
| BR-25 | Hệ thống phải nhận diện và thông báo tình trạng hết hiệu lực, sửa đổi hoặc thay thế khi có đủ căn cứ xác định. | Must |
| BR-26 (Giống BR-07) | Khi dữ liệu không đủ để xác định quy định áp dụng, hệ thống phải nêu rõ giới hạn thay vì đưa ra kết luận không có căn cứ. | Must |

### 4.1.5 Đối tượng sử dụng và giới hạn trách nhiệm

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-27 | Sản phẩm phải phục vụ cả người dân và luật sư. | Must |
| BR-28 | Nội dung trả lời cho người dân phải ưu tiên tính dễ hiểu và tập trung vào vấn đề cần giải thích. | Must |
| BR-29 | Sản phẩm phải hỗ trợ nhu cầu nghiên cứu và kiểm tra căn cứ chuyên sâu hơn của luật sư. | Must |
| BR-30 | Hệ thống phải thông báo rõ rằng câu trả lời AI không thay thế ý kiến pháp lý chuyên nghiệp. | Must |
| BR-31 | Hệ thống cần làm rõ giới hạn và mức độ bất định nổi bật hơn khi không đủ căn cứ hoặc khi tình huống có độ phức tạp cao. | Should |

### 4.1.6 Đánh giá và cải tiến sản phẩm

| ID | Yêu cầu nghiệp vụ | Mức ưu tiên |
| --- | --- | --- |
| BR-32 | Tillegal phải được đánh giá theo bộ tiêu chí hiện có của nhóm cho ba năng lực cốt lõi. | Must |
| BR-33 | Kết quả đánh giá phải phản ánh chất lượng pháp lý và khả năng kiểm chứng trích dẫn. | Must |
| BR-34 | Nhóm phát triển chịu trách nhiệm thực hiện và tổng hợp đánh giá chuyên môn. | Must |
| BR-35 | Phản hồi khảo sát người dùng được sử dụng làm bằng chứng bổ sung khi đánh giá MVP. | Should |
| BR-36 | Kết quả đánh giá phải giúp nhận diện hạn chế và định hướng cải tiến tiếp theo. | Must |

## 4.2 Financial & Commercial Requirements

### 4.2.1 Commercial direction

Tillegal được định hướng là chatbot hỏi đáp pháp luật miễn phí, đóng vai trò kênh thu hút người dùng tiềm năng cho các dịch vụ pháp lý khác trong dài hạn.

| ID | Yêu cầu kinh doanh | Trạng thái |
| --- | --- | --- |
| BR-COM-01 | MVP cần thể hiện được giá trị sử dụng cốt lõi của sản phẩm. | Đã xác định |
| BR-COM-02 | MVP cần tạo cơ sở đánh giá mức độ hữu ích thông qua kết quả đánh giá và phản hồi người dùng. | Đã xác định |
| BR-COM-03 | Sản phẩm cần có định hướng phát triển dài hạn gắn với khả năng thu hút khách hàng cho dịch vụ pháp lý. | Định hướng |
| BR-COM-04 | MVP không bắt buộc chứng minh doanh thu hoặc tỷ lệ chuyển đổi khách hàng thực tế. | Đã xác định |
| BR-COM-05 | Danh mục dịch vụ pháp lý thương mại, quy trình tiếp nhận khách hàng và cơ chế chuyển đổi khách hàng sẽ được xác định sau. | Chưa chốt |

### 4.2.2 Financial constraints

Tại thời điểm lập BRS, nhóm chưa xác định các yêu cầu kinh doanh cụ thể về:

- Ngân sách đầu tư và vận hành.
- Mô hình doanh thu dài hạn.
- Giá bán hoặc các gói dịch vụ.
- Chỉ tiêu doanh thu, lợi nhuận hoặc tỷ lệ chuyển đổi.
- Chi phí tối đa cho mỗi lượt tương tác hoặc mỗi người dùng.

Do đó, BRS không đặt ra các ngưỡng tài chính giả định. Các vấn đề này cần được xem xét khi dự án chuyển sang giai đoạn lập kế hoạch thương mại hoặc triển khai sản phẩm thực tế.

## 4.3 Regulatory & Compliance Requirements

### 4.3.1 Legal information integrity

| ID | Yêu cầu | Mức ưu tiên |
| --- | --- | --- |
| BR-REG-01 | Câu trả lời phải phân biệt được thông tin có căn cứ với nội dung chưa đủ căn cứ để kết luận. | Must |
| BR-REG-02 | Trích dẫn phải có khả năng kiểm tra nguồn và mức độ hỗ trợ nhận định. | Must |
| BR-REG-03 | Hệ thống phải xem xét tính hiệu lực và thời điểm áp dụng của văn bản khi đưa ra nhận định pháp lý. | Must |
| BR-REG-04 | Hệ thống không được trình bày câu trả lời AI như ý kiến pháp lý chuyên nghiệp có tính thay thế luật sư. | Must |
| BR-REG-05 | Hệ thống phải thông báo giới hạn sử dụng và khả năng cần tư vấn chuyên nghiệp khi thích hợp. | Must |

### 4.3.2 Data protection and privacy

| ID | Yêu cầu | Mức ưu tiên |
| --- | --- | --- |
| BR-REG-06 | Dữ liệu câu hỏi, lịch sử hội thoại, tài liệu người dùng, thông tin định danh và dữ liệu pháp lý nội bộ phải được bảo vệ. | Must |
| BR-REG-07 | Hoạt động xử lý dữ liệu qua dịch vụ AI bên thứ ba chỉ được thực hiện khi đáp ứng các điều kiện bảo vệ dữ liệu phù hợp. | Must |
| BR-REG-08 | Việc sử dụng nội dung hội thoại để cải thiện sản phẩm hoặc phục vụ mục đích liên hệ khách hàng phải được thông báo trước cho người dùng. | Must |
| BR-REG-09 | Cơ chế đồng ý, từ chối, lưu giữ, xóa dữ liệu và phạm vi sử dụng dữ liệu phải được xác định trong chính sách và tài liệu yêu cầu chi tiết. | Cần xác minh |
| BR-REG-10 | Nhóm phải xác định các quy định pháp luật và chính sách áp dụng cho hoạt động xử lý dữ liệu, bảo vệ thông tin và vận hành sản phẩm trước khi triển khai thực tế. | Cần nghiên cứu |

Yêu cầu không để dữ liệu rò rỉ ra ngoài hệ thống là mục tiêu nghiệp vụ về bảo vệ dữ liệu. Các biện pháp kỹ thuật, quyền truy cập, lưu trữ, truyền dữ liệu và quản lý nhà cung cấp cần được đặc tả trong SyRS/SRS.

### 4.3.3 Regulatory validation

Nhóm chưa xác định danh mục đầy đủ các quy định pháp luật và chính sách cụ thể áp dụng cho Tillegal. Vì vậy, chưa thể tuyên bố sản phẩm đã đáp ứng toàn bộ nghĩa vụ tuân thủ.

Trước khi triển khai thực tế, cần thực hiện việc xác định và đánh giá các nghĩa vụ liên quan đến:

- Xử lý và bảo vệ dữ liệu cá nhân.
- Bảo mật thông tin và dữ liệu người dùng.
- Sử dụng dịch vụ AI và nhà cung cấp bên thứ ba.
- Quyền sử dụng các nguồn dữ liệu pháp luật.
- Thông báo về giới hạn và trách nhiệm khi cung cấp thông tin pháp lý.
- Các nghĩa vụ khác phát sinh từ mô hình cung cấp dịch vụ thực tế.

Kết quả đánh giá tuân thủ cần được cập nhật vào danh mục yêu cầu và tài liệu hệ thống tương ứng.

# 5. Business Constraints and Assumptions

## 5.1 Business constraints

| ID | Ràng buộc | Ảnh hưởng |
| --- | --- | --- |
| BC-01 | Tillegal tập trung vào pháp luật Việt Nam. | Phạm vi dữ liệu và đánh giá ưu tiên nguồn pháp luật Việt Nam. |
| BC-02 | Chất lượng căn cứ và khả năng kiểm chứng là ưu tiên cao nhất. | Không thể xem câu trả lời đúng kết luận nhưng sai căn cứ là kết quả đạt yêu cầu. |
| BC-03 | Chất lượng câu trả lời phụ thuộc vào dữ liệu và căn cứ có thể xác định. | Hệ thống cần thể hiện giới hạn khi nguồn hoặc dữ kiện chưa đủ. |
| BC-04 | Người dân và luật sư có nhu cầu và mức độ phức tạp khác nhau. | Cách hỗ trợ phân tích phải phù hợp với từng nhóm người dùng. |
| BC-05 | MVP có phạm vi dữ liệu và năng lực hữu hạn. | Không được suy diễn rằng MVP đã bao phủ toàn bộ pháp luật Việt Nam chỉ từ định hướng dài hạn. |
| BC-06 | Nhóm phát triển trực tiếp thực hiện đánh giá chuyên môn. | Kết quả cần được diễn giải trong giới hạn phương pháp và bộ dữ liệu đánh giá hiện có. |
| BC-07 | Các yêu cầu chi tiết về bảo mật và tuân thủ chưa được xác định đầy đủ. | Cần hoàn thiện trước khi triển khai thực tế và xử lý dữ liệu nhạy cảm. |

## 5.2 Business assumptions

Các giả định dưới đây là cơ sở lập kế hoạch, chưa được xem là sự thật đã được kiểm chứng.

| ID | Giả định | Cách xác minh |
| --- | --- | --- |
| BA-01 | Người dân có nhu cầu tiếp cận thông tin pháp luật dễ hiểu và có nguồn kiểm chứng. | Khảo sát người dùng và đánh giá phản hồi. |
| BA-02 | Luật sư có thể hưởng lợi từ công cụ hỗ trợ tra cứu và kiểm chứng căn cứ. | Đánh giá các kịch bản sử dụng và thu thập phản hồi luật sư. |
| BA-03 | Việc cung cấp căn cứ và đường dẫn nguồn có thể tăng khả năng kiểm chứng câu trả lời. | Đánh giá chất lượng trích dẫn và khả năng truy cập nguồn. |
| BA-04 | Chatbot miễn phí có thể tạo cơ hội tiếp cận khách hàng tiềm năng cho các dịch vụ pháp lý khác. | Nghiên cứu thương mại dài hạn; không bắt buộc xác minh trong MVP. |
| BA-05 | Các nguồn pháp luật đã xác định có thể được sử dụng theo quyền mà nhóm đã kiểm tra. | Duy trì danh mục nguồn và rà soát quyền sử dụng trước khi triển khai thực tế. |
| BA-06 | Việc tham khảo kiến trúc và workflow từ L-MARS có thể hỗ trợ quá trình thiết kế Tillegal. | Đánh giá mức độ phù hợp trong quá trình thiết kế và phát triển. |

## 5.3 Limitations

- BRS không thay thế bộ tiêu chí và tài liệu đánh giá chuyên môn của Tillegal.
- BRS không xác lập ngưỡng số cho các metric khi nhóm chưa cung cấp hoặc xác nhận ngưỡng.
- BRS không xác nhận tính đúng đắn của toàn bộ nguồn dữ liệu hoặc toàn bộ kết quả AI.
- BRS không khẳng định rằng mọi lĩnh vực pháp luật đều có chất lượng ngang nhau trong MVP.
- BRS không thay thế hoạt động rà soát tuân thủ pháp luật trước khi triển khai thực tế.
- Các quy trình As-Is được trình bày là mô hình giả định để định hướng phân tích, không phải kết quả nghiên cứu đại diện về hành vi của toàn bộ người dùng.

# 6. Business Risks and Opportunities

## 6.1 Business risks

| ID | Rủi ro | Tác động tiềm tàng | Hướng xử lý ở cấp kinh doanh |
| --- | --- | --- | --- |
| R-01 | Câu trả lời sai căn cứ pháp lý. | Người dùng có thể hiểu sai quy định hoặc đưa ra quyết định dựa trên thông tin không chính xác. | Ưu tiên đánh giá độ đúng của căn cứ; coi sai căn cứ là lỗi nghiêm trọng. |
| R-02 | Trích dẫn đúng văn bản nhưng không hỗ trợ nhận định. | Tạo cảm giác câu trả lời có căn cứ dù thực tế không chứng minh được kết luận. | Đánh giá riêng tính hỗ trợ của trích dẫn đối với nhận định. |
| R-03 | Sử dụng văn bản hết hiệu lực hoặc không phù hợp với thời điểm. | Câu trả lời có thể không phản ánh quy định áp dụng cho tình huống. | Xem xét hiệu lực, sửa đổi, thay thế và thời điểm pháp lý liên quan. |
| R-04 | Thiếu dữ liệu hoặc thiếu căn cứ. | Hệ thống không đủ thông tin để đưa ra câu trả lời đáng tin cậy. | Cho phép trả lời một phần, yêu cầu bổ sung thông tin và nêu rõ giới hạn. |
| R-05 | Người dùng hiểu câu trả lời AI là kết luận pháp lý chính thức. | Người dùng có thể dựa vào câu trả lời vượt quá mức độ tin cậy cho phép. | Thông báo giới hạn của AI và khuyến nghị tìm hỗ trợ chuyên nghiệp khi phù hợp. |
| R-06 (Giống R-03) | Nguồn pháp luật không được cập nhật kịp thời. | Tăng nguy cơ sử dụng quy định đã sửa đổi hoặc không còn hiệu lực. | Theo dõi tình trạng cập nhật nguồn và đưa tính cập nhật vào hoạt động đánh giá. |
| R-07 | Chất lượng không đồng đều giữa các lĩnh vực pháp luật. | Người dùng có thể nhận được kết quả đáng tin cậy ở lĩnh vực này nhưng không ở lĩnh vực khác. | Định hướng nâng cao chất lượng tổng thể; không tuyên bố mức bao phủ vượt quá bằng chứng đánh giá. |
| R-08 | Rò rỉ dữ liệu người dùng hoặc dữ liệu nội bộ. | Ảnh hưởng quyền riêng tư, niềm tin và khả năng tuân thủ. | Xác định yêu cầu bảo vệ dữ liệu và điều kiện sử dụng dịch vụ bên thứ ba. |
| R-09 | Người dùng hiểu chưa đầy đủ việc sử dụng dữ liệu hội thoại. | Có thể phát sinh lo ngại về quyền riêng tư và mục đích xử lý dữ liệu. | Minh bạch về mục đích sử dụng và xác định cơ chế đồng ý, từ chối phù hợp. |
| R-10 | Giá trị sử dụng chưa đáp ứng nhu cầu thực tế. | MVP có thể không tạo được lợi ích rõ ràng cho một hoặc cả hai nhóm người dùng. | Kết hợp đánh giá chuyên môn với phản hồi khảo sát. |
| R-11 | Các giả định thương mại không được xác nhận. | Mô hình thu hút khách hàng có thể không chuyển thành cơ hội kinh doanh thực tế. | Xem đây là cơ hội cần nghiên cứu dài hạn, không dùng làm tiêu chí nghiệm thu MVP. |

## 6.2 Business opportunities

| ID | Cơ hội | Giá trị kỳ vọng | Điều kiện phát triển |
| --- | --- | --- | --- |
| O-01 | Tập trung vào pháp luật Việt Nam. | Xây dựng sản phẩm phù hợp hơn với nhu cầu và nguồn pháp luật trong nước. | Cần bảo đảm chất lượng và cập nhật nguồn. |
| O-02 | Câu trả lời kèm căn cứ kiểm chứng. | Tăng khả năng người dùng tự kiểm tra thông tin thay vì chỉ tin vào nội dung AI. | Trích dẫn phải chính xác và thực sự hỗ trợ nhận định. |
| O-03 | Kiểm chứng trích dẫn như năng lực cốt lõi. | Tạo khác biệt so với trải nghiệm hỏi đáp chỉ cung cấp câu trả lời. | Cần đánh giá độ đúng và mức độ hỗ trợ của trích dẫn. |
| O-04 | Phục vụ đồng thời người dân và luật sư. | Mở rộng nhóm người dùng và các tình huống sử dụng. | Cần cân bằng tính dễ hiểu với nhu cầu phân tích chuyên sâu. |
| O-05 | Kênh thu hút khách hàng tiềm năng. | Tạo cơ hội phát triển dịch vụ pháp lý dài hạn. | Cần xác định danh mục dịch vụ và quy trình tiếp nhận khách hàng sau này. |
| O-06 | Phát triển theo hướng mở rộng phạm vi pháp luật. | Tạo tiền đề cho một sản phẩm hỗ trợ nhiều lĩnh vực pháp luật Việt Nam. | Cần mở rộng dữ liệu và tiếp tục kiểm chứng chất lượng, không chỉ tăng phạm vi dữ liệu. |

# 7. Verification and Validation Criteria

## 7.1 Verification objectives

Hoạt động verification nhằm xác định Tillegal có đáp ứng các yêu cầu nghiệp vụ đã xác định hay không.

Các nội dung cần kiểm tra gồm:

- Hệ thống có hỗ trợ ba năng lực cốt lõi đã xác định.
- Câu trả lời có căn cứ pháp lý và đường dẫn nguồn có thể kiểm tra.
- Căn cứ được trích dẫn có thực sự hỗ trợ nhận định tương ứng.
- Sai căn cứ được nhận diện là lỗi nghiêm trọng, kể cả khi kết luận đúng.
- Hệ thống có xem xét tính phù hợp của quy định với tình huống và thời điểm.
- Hệ thống có xử lý trường hợp thiếu dữ kiện hoặc chưa đủ căn cứ bằng cách thể hiện giới hạn.
- Sản phẩm có phục vụ được nhu cầu cơ bản của cả người dân và luật sư.
- Các yêu cầu nghiệp vụ về thông báo giới hạn AI và bảo vệ dữ liệu được phản ánh trong các tài liệu yêu cầu tiếp theo.

## 7.2 Validation objectives

Hoạt động validation nhằm xác định Tillegal có giải quyết đúng nhu cầu và tạo ra giá trị mong muốn cho các nhóm người dùng hay không.

| ID | Tiêu chí validation | Bằng chứng dự kiến |
| --- | --- | --- |
| VAL-01 | Tillegal có thể trả lời câu hỏi pháp luật theo các kịch bản đánh giá đã xác định. | Kết quả đánh giá Legal Q&A. |
| VAL-02 | Tillegal có thể hỗ trợ phân tích tình huống pháp lý theo phạm vi đánh giá. | Kết quả đánh giá Legal Advice. |
| VAL-03 | Tillegal có thể kiểm tra tính chính xác và mức độ hỗ trợ của trích dẫn. | Kết quả đánh giá Legal Citation Verification. |
| VAL-04 | Người dùng có thể truy cập nguồn được viện dẫn để kiểm tra. | Kiểm tra đường dẫn và nguồn tương ứng. |
| VAL-05 | Hệ thống thể hiện giới hạn khi thiếu dữ kiện hoặc chưa đủ căn cứ. | Các trường hợp kiểm thử có dữ kiện thiếu hoặc căn cứ chưa đủ. |
| VAL-06 | Sản phẩm đáp ứng các nhu cầu sử dụng cơ bản của người dân và luật sư. | Đánh giá kịch bản sử dụng và phản hồi khảo sát. |
| VAL-07 | MVP cung cấp đủ bằng chứng để xác định điểm mạnh, hạn chế và hướng cải tiến. | Báo cáo tổng hợp đánh giá và phản hồi người dùng. |

## 7.3 Evaluation approach

Việc đánh giá MVP sử dụng bộ dữ liệu và phương pháp đánh giá mà nhóm đã xây dựng cho ba năng lực cốt lõi.

Nguyên tắc thực hiện:

1. Sử dụng các kịch bản và tiêu chí đánh giá đã được xác định trong tài liệu đánh giá chuyên biệt.
2. Ưu tiên chất lượng pháp lý và khả năng kiểm chứng trích dẫn.
3. Xem sai căn cứ là thất bại, ngay cả khi kết luận cuối cùng đúng.
4. Chấp nhận việc hệ thống trả lời một phần hoặc nêu rõ chưa thể kết luận khi điều đó phù hợp với giới hạn dữ kiện và căn cứ.
5. Kết hợp đánh giá chuyên môn do nhóm phát triển thực hiện với phản hồi người dùng mang tính bổ sung.
6. Sử dụng L-MARS làm tài liệu tham khảo về kiến trúc và workflow; không mặc định yêu cầu tái triển khai L-MARS để làm đối chứng.
7. Không tự bổ sung ngưỡng số, trọng số hoặc quy tắc tính điểm ngoài bộ tiêu chí mà nhóm đã xác định.

Việc đánh giá chất lượng tổng thể không đồng nghĩa với việc đã chứng minh chất lượng đồng đều trên mọi lĩnh vực pháp luật Việt Nam. Định hướng chất lượng đồng đều là mục tiêu phát triển; phạm vi được chứng minh ở MVP phải căn cứ vào dữ liệu và kết quả đánh giá thực tế.

## 7.4 Acceptance principles

MVP được xem xét nghiệm thu về mặt nghiệp vụ dựa trên các nguyên tắc:

- Các năng lực cốt lõi đã xác định được triển khai và đánh giá theo bộ tiêu chí hiện có.
- Có bằng chứng đánh giá cho Legal Q&A, Legal Advice và Legal Citation Verification.
- Căn cứ pháp lý có thể kiểm chứng và phải thực sự hỗ trợ nhận định tương ứng.
- Các trường hợp sai căn cứ được ghi nhận là thất bại theo nguyên tắc đánh giá đã thống nhất.
- Hệ thống thể hiện giới hạn khi chưa đủ dữ kiện hoặc căn cứ.
- Có bằng chứng về mức độ hữu ích đối với các nhóm người dùng mục tiêu thông qua đánh giá và phản hồi bổ sung.
- Các vấn đề chưa xác định về ngưỡng số, tuân thủ và chính sách dữ liệu được ghi nhận rõ, không được xem là đã hoàn tất chỉ vì có đề cập trong tài liệu.

Các tiêu chí định lượng cụ thể và quyết định đạt/không đạt cuối cùng phải căn cứ vào bộ tiêu chí đánh giá và kế hoạch nghiệm thu riêng của dự án.

## 7.5 Open issues requiring confirmation

Các nội dung sau cần được xác minh hoặc hoàn thiện trong các tài liệu tiếp theo:

| ID | Nội dung | Hướng xử lý |
| --- | --- | --- |
| OI-01 | Ngưỡng định lượng và điều kiện đạt của từng metric | Sử dụng bộ đánh giá hiện có; bổ sung ngưỡng nếu chưa được xác định. |
| OI-02 | Quy tắc đánh giá từng nhận định trong câu trả lời có nhiều nhận định | Làm rõ trong tài liệu đánh giá chuyên biệt. |
| OI-03 | Phương pháp khảo sát và đối tượng khảo sát cụ thể | Xác định trong kế hoạch đánh giá MVP. |
| OI-04 | Danh mục nghĩa vụ pháp lý và chính sách tuân thủ | Nghiên cứu và xác nhận trước khi triển khai thực tế. |
| OI-05 | Cơ chế đồng ý, từ chối và quản lý dữ liệu hội thoại | Xác định trong chính sách dữ liệu và SRS. |
| OI-06 | Điều kiện cụ thể khi sử dụng dịch vụ AI bên thứ ba | Đánh giá nhà cung cấp và đặc tả yêu cầu bảo vệ dữ liệu. |
| OI-07 | Danh mục dịch vụ pháp lý thương mại và quy trình tiếp nhận khách hàng | Xác định trong nghiên cứu mô hình kinh doanh dài hạn. |
| OI-08 | Phạm vi pháp luật được chứng minh bằng kết quả đánh giá MVP | Xác định từ dữ liệu và báo cáo đánh giá thực tế. |

---

**Kết luận:** BRS này xác lập nền tảng nghiệp vụ cho Tillegal: hỗ trợ hỏi đáp và phân tích pháp luật Việt Nam, lấy chất lượng căn cứ và khả năng kiểm chứng làm ưu tiên, phục vụ đồng thời người dân và luật sư, đồng thời duy trì định hướng phát triển thương mại dài hạn. Các yêu cầu kỹ thuật và vận hành sẽ được phân rã trong OpsCon, StRS, SyRS và SRS; các ngưỡng đánh giá và nghĩa vụ tuân thủ chưa được xác nhận sẽ tiếp tục được xử lý trong tài liệu chuyên biệt tương ứng.