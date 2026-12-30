# Document 7: System Architecture Description

Create by: Alpha Tùng
Created time: October 12, 2026 5:22 PM
Last edited by: Alpha Tùng
Last updated time: October 12, 2026 11:01 PM
Version: v0.1

Tài liệu mô tả kiến trúc hệ thống

Draft

ISO/IEC/IEEE 42010:2022

MVP

# 1. Architecture Description Identification

Nhận dạng tài liệu kiến trúc

## 1.1. Date of Issue & Status

| Thuộc tính | Giá trị |
| --- | --- |
| Document ID | TIL-SAD-001 |
| Document Title | Tillegal System Architecture Description |
| System Name | Tillegal — Hệ thống AI hỗ trợ hỏi đáp, giải thích và phân tích pháp luật Việt Nam |
| Document Version | 0.1 |
| Date of Issue | 12/10/2026 |
| Document Status | Draft — Đang xây dựng |
| Applicable Standard | ISO/IEC/IEEE 42010:2022 |
| Development Stage | MVP / Demo / Testing |
| Intended Audience | Nhóm phát triển, người thiết kế hệ thống, người đánh giá và các bên liên quan của dự án |

Tài liệu mô tả kiến trúc hệ thống Tillegal ở mức tổng thể và logic, làm cơ sở để xác định cấu trúc phần mềm, ranh giới thành phần, các giao diện giao tiếp, luồng xử lý và những quyết định kiến trúc phục vụ triển khai MVP.

Tài liệu sẽ được cập nhật khi nhóm hoàn thành việc nghiên cứu công nghệ, thử nghiệm các thành phần AI và thống nhất các quyết định kiến trúc chi tiết hơn.

## 1.2. Authors, Reviewers & Approvers

| Vai trò | Trách nhiệm | Người phụ trách |
| --- | --- | --- |
| Authors | Thu thập yêu cầu, đề xuất và mô tả kiến trúc hệ thống | Nhóm phát triển Tillegal |
| Reviewers | Đối chiếu kiến trúc với yêu cầu, đánh giá tính khả thi và tính nhất quán | Các thành viên được nhóm phân công |
| Approvers | Xem xét và xác nhận baseline kiến trúc | Đại diện nhóm phát triển / người hướng dẫn, nếu được phân công |

Tên cá nhân cụ thể chưa được xác định trong bản dự thảo. Nhóm sẽ bổ sung khi phân công trách nhiệm chính thức.

## 1.3. Change History

| Version | Date | Description | Status |
| --- | --- | --- | --- |
| 0.1 | 12/10/2026 | Khởi tạo tài liệu; xây dựng Chương 1–3 dựa trên các tài liệu yêu cầu và định hướng kiến trúc ban đầu | Draft |

# 2. Architecture Context & Scope

Bối cảnh và phạm vi kiến trúc

## 2.1. System Identification & Overview

### 2.1.1. System Identification

Tillegal là hệ thống AI hỗ trợ tiếp cận, tra cứu và phân tích thông tin pháp luật Việt Nam thông qua giao diện hội thoại trên nền tảng Web.

Hệ thống hướng đến hai nhóm người dùng chính: người dùng phổ thông có nhu cầu tìm hiểu pháp luật và luật sư có nhu cầu tra cứu, phân tích tình huống, đối chiếu căn cứ pháp lý. Tillegal cung cấp câu trả lời bằng ngôn ngữ tự nhiên, kết hợp với các nguồn pháp lý có thể kiểm chứng.

Hệ thống được phát triển theo định hướng Legal AI sử dụng kiến trúc Retrieval-Augmented Generation (RAG) kết hợp với cơ chế điều phối nhiều tác tử AI (Multi-Agent Orchestration). Thay vì chỉ chuyển câu hỏi trực tiếp đến một mô hình ngôn ngữ lớn (LLM), hệ thống dự kiến phân tích câu hỏi, xây dựng tác vụ truy xuất, đánh giá bằng chứng, tổng hợp câu trả lời và kiểm chứng căn cứ trước khi phản hồi.

### 2.1.2. Core System Capabilities

Tillegal tập trung vào ba năng lực nghiệp vụ chính:

| Mã | Năng lực | Mô tả |
| --- | --- | --- |
| CAP-01 | Legal Q&A | Tiếp nhận câu hỏi pháp luật bằng ngôn ngữ tự nhiên và trả lời dựa trên căn cứ pháp lý có thể đối chiếu. |
| CAP-02 | Legal Advice / Explanation | Giải thích quy định và phân tích tình huống pháp lý. Hệ thống có thể hỗ trợ nhận diện các phương án xử lý, hệ quả có thể xảy ra và định hướng bước tiếp theo trong phạm vi thông tin có sẵn. |
| CAP-03 | Legal Citation Verification | Kiểm tra độ chính xác của trích dẫn, tính hỗ trợ của nguồn đối với nhận định và tình trạng hiệu lực của văn bản trong phạm vi dữ liệu có thể xác minh. |

Ba năng lực trên không nhất thiết là ba dịch vụ phần mềm độc lập. Một yêu cầu hỏi đáp hoặc phân tích tình huống có thể đồng thời sử dụng khả năng truy xuất và kiểm chứng trích dẫn.

### 2.1.3. High-Level System Concept

Kiến trúc khái niệm của Tillegal gồm các thành phần chính sau:

1. Web Application

Giao diện hỏi đáp, lịch sử hội thoại, trích dẫn và chức năng quản trị

2. Backend Web Service

API, xác thực, phân quyền, quản lý hội thoại và điều phối yêu cầu

3. Python AI Service

Multi-Agent Workflow · Retrieval · Reasoning · Verification

Query & Search

Judge & Review

Summarization

Citation Verification

Legal Knowledge Store

Văn bản, metadata và chỉ mục tìm kiếm

LLM Services

API bên ngoài và model tự triển khai nếu phù hợp

4. Legal Data Pipeline

Thu thập, chuẩn hóa, kiểm tra và cập nhật dữ liệu pháp luật

Các thành phần trong sơ đồ biểu diễn những trách nhiệm logic. Cách triển khai cụ thể, loại cơ sở dữ liệu, giao thức nội bộ và framework điều phối sẽ được quyết định trong các giai đoạn thiết kế tiếp theo.

### 2.1.4. Intended Users

Người dùng phổ thông

- Đặt câu hỏi pháp luật bằng ngôn ngữ tự nhiên.
- Nhận giải thích dễ hiểu và căn cứ pháp lý liên quan.
- Được thông báo khi thông tin chưa đủ để đưa ra kết luận đáng tin cậy.
- Được cảnh báo rằng hệ thống không thay thế luật sư hoặc dịch vụ tư vấn pháp lý chuyên nghiệp.

Luật sư

- Tra cứu và phân tích tình huống pháp lý phức tạp hơn.
- Duy trì ngữ cảnh qua nhiều lượt hội thoại.
- Đối chiếu nguồn, trích dẫn và căn cứ pháp lý.
- Sử dụng kết quả như công cụ hỗ trợ nghiên cứu, không thay thế việc đánh giá chuyên môn của luật sư.

Quản trị viên

- Quản lý dữ liệu pháp luật và theo dõi quá trình cập nhật.
- Quản lý tài khoản luật sư và quyền truy cập.
- Theo dõi trạng thái hệ thống, lỗi và chất lượng đầu ra AI.
- Thực hiện kiểm thử, đánh giá và cải tiến hệ thống.

## 2.2. Business Goals & Context

### 2.2.1. Business Goals

Mục tiêu của Tillegal là giảm công sức tra cứu thủ công, cải thiện khả năng tiếp cận pháp luật và hỗ trợ người dùng đánh giá căn cứ pháp lý của câu trả lời.

Các mục tiêu được xác định như sau:

| Mã | Mục tiêu | Ý nghĩa đối với kiến trúc |
| --- | --- | --- |
| BG-01 | Tăng độ chính xác của căn cứ pháp lý | Cần retrieval đáng tin cậy, quản lý metadata pháp lý và cơ chế kiểm chứng. |
| BG-02 | Tăng khả năng kiểm chứng câu trả lời | Cần liên kết nhận định với văn bản, điều khoản và nguồn tham chiếu. |
| BG-03 | Hỗ trợ phân tích tình huống pháp lý | Cần duy trì ngữ cảnh và phối hợp nhiều bước xử lý khi cần thiết. |
| BG-04 | Giảm rủi ro trả lời không có căn cứ | Cần đánh giá độ đầy đủ của bằng chứng, làm rõ dữ kiện và cho phép từ chối kết luận. |
| BG-05 | Hỗ trợ cập nhật dữ liệu pháp luật | Cần pipeline có khả năng phát hiện lỗi và bảo vệ phiên bản dữ liệu đang phục vụ. |
| BG-06 | Hoàn thành MVP trong thời gian giới hạn | Cần ưu tiên kiến trúc module hóa, chi phí thấp và có thể kiểm thử độc lập. |

Mục tiêu chất lượng quan trọng nhất là tính đúng đắn của căn cứ pháp lý và khả năng kiểm chứng. Một câu trả lời có kết luận hợp lý nhưng dẫn sai điều khoản, sử dụng văn bản không còn hiệu lực hoặc viện dẫn nguồn không thực sự hỗ trợ nhận định vẫn được xem là đầu ra không đạt yêu cầu.

### 2.2.2. Business and Operational Context

Tillegal hiện ở giai đoạn phát triển MVP, demo và thử nghiệm bởi nhóm phát triển kiêm nhiệm. Hệ thống chưa được giả định là một nền tảng pháp lý thương mại đã hoàn thiện hoặc có đội ngũ vận hành chuyên trách.

Các đặc điểm bối cảnh ảnh hưởng trực tiếp đến kiến trúc gồm:

- Thời gian phát triển mục tiêu khoảng hai tháng.
- Ưu tiên công nghệ mã nguồn mở, giải pháp chi phí thấp và API có hiệu quả kinh tế.
- Sử dụng dữ liệu pháp luật công khai làm nguồn tri thức chính.
- Dự kiến sử dụng dịch vụ LLM bên ngoài trong phần lớn trường hợp, đồng thời cho phép đánh giá model tự triển khai.
- Cần hỗ trợ người dùng phổ thông và luật sư với mức độ phức tạp hội thoại khác nhau.
- Có yêu cầu bảo vệ thông tin hội thoại, thông tin xác thực và dữ liệu quản trị.
- Không sử dụng hội thoại thực tế của người dùng để huấn luyện hoặc cải tiến mô hình.

Định hướng thương mại hóa trong tương lai không phải là điều kiện bắt buộc để triển khai MVP. Vì vậy, kiến trúc cần có khả năng mở rộng hợp lý nhưng không nên đưa vào các thành phần phân tán hoặc cơ chế vận hành phức tạp khi chưa có nhu cầu thực tế.

### 2.2.3. Architectural Context

Tillegal hoạt động trong môi trường phụ thuộc vào các hệ thống bên ngoài:

- Nguồn dữ liệu pháp luật: Cung cấp văn bản và thông tin pháp lý công khai để thu thập, chuẩn hóa và cập nhật.
- Dịch vụ LLM: Thực hiện một số tác vụ phân tích, suy luận, tổng hợp và kiểm chứng bằng mô hình ngôn ngữ.
- Hạ tầng triển khai: Cung cấp môi trường chạy ứng dụng, lưu trữ dữ liệu, xử lý tác vụ nền và giám sát.
- Người dùng và quản trị viên: Cung cấp câu hỏi, dữ kiện tình huống, thực hiện tra cứu và quản lý hệ thống.

Các phụ thuộc bên ngoài có thể gây gián đoạn hoặc thay đổi chất lượng đầu ra. Kiến trúc phải hạn chế sự phụ thuộc trực tiếp vào một nhà cung cấp LLM hoặc một nguồn dữ liệu duy nhất khi việc thay thế khả thi trong phạm vi MVP.

## 2.3. Architecture Purpose & Scope

### 2.3.1. Purpose of the Architecture Description

Tài liệu này được xây dựng nhằm:

1. Mô tả kiến trúc tổng thể của Tillegal và mối quan hệ giữa các thành phần chính.
2. Làm rõ ranh giới hệ thống, các thành phần nội bộ và những dịch vụ bên ngoài.
3. Ghi lại các yếu tố thúc đẩy kiến trúc, ràng buộc và quyết định thiết kế quan trọng.
4. Cung cấp cơ sở để thiết kế chi tiết, phân chia nhiệm vụ phát triển và tích hợp các module.
5. Hỗ trợ kiểm tra tính nhất quán giữa kiến trúc và các tài liệu yêu cầu đã được xây dựng.
6. Xác định các rủi ro và nội dung chưa quyết định để nhóm có thể tiếp tục nghiên cứu, thử nghiệm.

### 2.3.2. In-Scope

Phạm vi kiến trúc được mô tả trong tài liệu bao gồm:

- Web Frontend và các giao diện dành cho người dùng, luật sư và quản trị viên.
- Backend Web Service, quản lý API, phiên hội thoại, xác thực và phân quyền.
- Python AI Service và cơ chế điều phối workflow nhiều tác tử.
- Pipeline RAG phục vụ truy xuất dữ liệu pháp luật và lựa chọn bằng chứng.
- Cơ chế tổng hợp câu trả lời và kiểm chứng trích dẫn.
- Legal Data Pipeline, bao gồm thu thập, chuẩn hóa, quản lý metadata, indexing và cập nhật dữ liệu.
- Các thành phần lưu trữ hội thoại, dữ liệu người dùng, tài liệu pháp luật và chỉ mục tìm kiếm.
- Tích hợp LLM API và khả năng đánh giá model tự triển khai.
- Bảo mật, giám sát, xử lý lỗi, đánh giá chất lượng và triển khai MVP.

### 2.3.3. Out-of-Scope

Các nội dung sau không thuộc phạm vi cam kết của kiến trúc MVP, trừ khi được bổ sung bằng quyết định hoặc yêu cầu mới:

- Cung cấp dịch vụ tư vấn pháp lý chuyên nghiệp thay thế luật sư.
- Tự động thực hiện giao dịch, nộp hồ sơ hoặc đại diện người dùng trước cơ quan nhà nước.
- Bảo đảm tuyệt đối không có sai sót trong mọi kết luận pháp lý.
- Xây dựng mô hình ngôn ngữ nền tảng riêng từ đầu.
- Triển khai hạ tầng phân tán quy mô lớn hoặc bảo đảm SLA thương mại khi chưa có yêu cầu cụ thể.
- Thu thập mọi nguồn pháp luật trên Internet mà không có cơ chế đánh giá nguồn.
- Tự động huấn luyện mô hình trên hội thoại người dùng thực tế.
- Cam kết triển khai production-ready chỉ dựa trên kết quả demo.

### 2.3.4. Scope Boundaries and Assumptions

| Mã | Nội dung | Trạng thái |
| --- | --- | --- |
| ASM-01 | MVP được phát triển và thử nghiệm trong khoảng hai tháng | Baseline |
| ASM-02 | Ứng dụng được truy cập qua trình duyệt Web | Baseline |
| ASM-03 | Backend web và Python AI Service được tách thành các đơn vị triển khai | Đã thống nhất định hướng |
| ASM-04 | LLM API là phương án ưu tiên, nhưng có thể đánh giá model tự triển khai | Định hướng |
| ASM-05 | Multi-Agent là định hướng xử lý AI; số lượng Agent và cơ chế điều phối chưa khóa | Đang thiết kế |
| ASM-06 | Công nghệ lưu trữ và retrieval chưa được lựa chọn cuối cùng | TBD |
| ASM-07 | Dữ liệu pháp luật công khai là nguồn tri thức chính | Baseline |
| ASM-08 | Nguồn web trực tiếp có thể được bổ sung nếu bảo đảm chất lượng và khả năng kiểm chứng | Tùy chọn |
| ASM-09 | Framework như LangChain, LangGraph hoặc các công cụ liên quan sẽ được nghiên cứu trước khi lựa chọn | Đang đánh giá |

# 3. Stakeholders & Architecture Concerns

Các bên liên quan và mối quan tâm kiến trúc

## 3.1. Stakeholder Identification

Theo định hướng dự án, stakeholder được xác định dựa trên vai trò sử dụng, phát triển, quản trị và đánh giá hệ thống. Các nhà cung cấp LLM và nguồn dữ liệu được xem là bên phụ thuộc bên ngoài, thay vì nhóm người dùng chính.

| ID | Stakeholder | Vai trò và trách nhiệm | Mức độ quan tâm |
| --- | --- | --- | --- |
| STK-01 | Người dùng phổ thông | Đặt câu hỏi pháp luật, tìm hiểu quy định và nhận giải thích dễ hiểu | Cao |
| STK-02 | Luật sư | Tra cứu căn cứ, phân tích tình huống nhiều lượt và xác minh trích dẫn | Cao |
| STK-03 | Nhóm phát triển | Thiết kế, triển khai, kiểm thử và tích hợp các thành phần hệ thống | Cao |
| STK-04 | Quản trị viên | Quản lý dữ liệu pháp luật, tài khoản, giám sát hoạt động và đánh giá chất lượng AI | Cao |
| STK-05 | Người hướng dẫn / Người đánh giá dự án | Đánh giá tính phù hợp, tính khả thi và kết quả của hệ thống MVP | Trung bình đến cao |
| STK-06 | Nhà cung cấp LLM | Cung cấp API hoặc mô hình phục vụ các tác vụ AI | Bên phụ thuộc |
| STK-07 | Đơn vị cung cấp nguồn pháp luật | Cung cấp dữ liệu pháp luật công khai và thông tin cập nhật | Bên phụ thuộc |
| STK-08 | Nhà cung cấp hạ tầng | Cung cấp môi trường triển khai, mạng và dịch vụ lưu trữ khi sử dụng hạ tầng bên ngoài | Bên phụ thuộc |

STK-06 đến STK-08 không trực tiếp quyết định mục tiêu nghiệp vụ của Tillegal nhưng có ảnh hưởng đến tính khả dụng, chi phí, chất lượng và tính cập nhật của hệ thống.

Trong giai đoạn MVP, nhóm phát triển đồng thời đảm nhiệm phần lớn hoạt động triển khai và vận hành kỹ thuật. Vai trò quản trị viên là vai trò nghiệp vụ/kỹ thuật trong hệ thống, không nhất thiết là một vị trí nhân sự độc lập.

## 3.2. Architecture Concerns

Architecture concern là vấn đề mà stakeholder quan tâm và cần được kiến trúc giải quyết. Các concern dưới đây được suy ra từ mục tiêu, ràng buộc và yêu cầu của Tillegal.

### 3.2.1. Danh sách Architecture Concerns

| ID | Architecture Concern | Mô tả | Ưu tiên |
| --- | --- | --- | --- |
| ARC-01 | Legal Correctness | Hệ thống phải truy xuất và sử dụng căn cứ pháp lý phù hợp với câu hỏi, tình huống và thời điểm áp dụng | Rất cao |
| ARC-02 | Citation Faithfulness | Trích dẫn phải chính xác và nguồn được dẫn phải thực sự hỗ trợ nhận định tương ứng | Rất cao |
| ARC-03 | Legal Validity & Temporal Correctness | Phân biệt văn bản còn hiệu lực, hết hiệu lực, bị sửa đổi/thay thế và xác định thời điểm pháp lý liên quan trong phạm vi dữ liệu có sẵn | Rất cao |
| ARC-04 | Evidence Sufficiency | Nhận diện khi bằng chứng chưa đủ, mâu thuẫn hoặc không phù hợp; yêu cầu bổ sung dữ kiện hoặc không kết luận khi cần | Rất cao |
| ARC-05 | Multi-turn Context Preservation | Duy trì ngữ cảnh cần thiết qua nhiều lượt hội thoại, đặc biệt với luật sư | Cao |
| ARC-06 | Response Time | Hướng tới thời gian phản hồi dưới 10 giây trong điều kiện thử nghiệm xác định | Cao |
| ARC-07 | Availability & Fault Tolerance | Xử lý lỗi dịch vụ LLM, lỗi cập nhật dữ liệu và gián đoạn các phụ thuộc bên ngoài | Cao |
| ARC-08 | Data Integrity & Update Safety | Bảo vệ phiên bản dữ liệu pháp luật đang phục vụ khi quá trình cập nhật thất bại | Cao |
| ARC-09 | Security & Privacy | Bảo vệ thông tin xác thực, giới hạn dữ liệu gửi đến dịch vụ ngoài và cách ly dữ liệu hội thoại giữa các tài khoản | Cao |
| ARC-10 | Cost Efficiency | Kiểm soát chi phí LLM API, retrieval và hạ tầng trong giới hạn nguồn lực của nhóm | Cao |
| ARC-11 | Maintainability & Modularity | Cho phép kiểm thử, thay thế và phát triển độc lập các thành phần Web, Backend, AI và Data Pipeline | Cao |
| ARC-12 | Evaluation & Observability | Theo dõi lỗi, trạng thái cập nhật dữ liệu và chất lượng đầu ra AI bằng bộ kiểm thử phù hợp | Cao |
| ARC-13 | Source Traceability | Cho phép truy ngược câu trả lời về văn bản, điều khoản và nguồn dữ liệu đã sử dụng | Cao |
| ARC-14 | MVP Feasibility | Giữ kiến trúc đủ đơn giản để hoàn thành, tích hợp và đánh giá trong thời gian dự kiến | Rất cao |

### 3.2.2. Các nhóm concern trọng yếu

Nhóm A — Độ tin cậy pháp lý

Bao gồm ARC-01, ARC-02, ARC-03, ARC-04 và ARC-13.

Đây là nhóm concern chi phối các quyết định về mô hình dữ liệu pháp luật, cấu trúc phân đoạn văn bản, metadata, retrieval, lựa chọn bằng chứng và cơ chế kiểm chứng sau khi sinh câu trả lời.

Kiến trúc không được đánh đồng việc tìm thấy văn bản liên quan với việc chứng minh kết luận pháp lý là đúng. Câu trả lời cần có khả năng truy vết về nguồn, đồng thời nhận diện giới hạn khi dữ liệu không đủ để xác định kết luận.

Nhóm B — Hiệu năng và khả năng vận hành

Bao gồm ARC-06, ARC-07 và ARC-08.

Workflow nhiều tác tử có thể cải thiện khả năng xử lý các câu hỏi phức tạp nhưng cũng làm tăng số lần gọi mô hình, thời gian chờ và khả năng xảy ra lỗi. Kiến trúc cần hỗ trợ giới hạn vòng lặp, timeout, retry có kiểm soát và xử lý khi dịch vụ phụ thuộc không khả dụng.

Mục tiêu dưới 10 giây là mục tiêu thử nghiệm, không phải cam kết rằng mọi tình huống pháp lý phức tạp đều hoàn thành trong thời gian đó.

Nhóm C — Bảo mật và quyền riêng tư

Bao gồm ARC-09.

Backend chịu trách nhiệm kiểm soát xác thực và phân quyền; các dịch vụ AI chỉ được nhận dữ liệu cần thiết cho tác vụ. Secret Key/API Key phải được bảo vệ phía máy chủ và không xuất hiện trong frontend hoặc log thông thường.

Việc sử dụng LLM API cần tính đến khả năng dữ liệu hội thoại được truyền ra ngoài hệ thống. Cơ chế bảo vệ cụ thể còn phụ thuộc vào nhà cung cấp và cấu hình dịch vụ được lựa chọn.

Nhóm D — Khả năng phát triển và đánh giá

Bao gồm ARC-10, ARC-11, ARC-12 và ARC-14.

Nhóm cần có khả năng kiểm thử từng bước của pipeline, thay đổi model hoặc retrieval strategy mà không phải thiết kế lại toàn bộ hệ thống. Đồng thời, các giải pháp phải phù hợp với năng lực học tập và triển khai của nhóm trong thời gian MVP.

### 3.2.3. Tiêu chí đánh giá concern

Các concern cần được chuyển thành tiêu chí đánh giá cụ thể trong các giai đoạn thiết kế và kiểm thử tiếp theo.

| Concern | Hướng xác minh |
| --- | --- |
| Legal Correctness | Bộ câu hỏi pháp lý có đáp án/căn cứ chuẩn và đánh giá bởi người có chuyên môn phù hợp |
| Citation Faithfulness | Kiểm tra tính tồn tại, tính chính xác và mức độ hỗ trợ của từng trích dẫn |
| Legal Validity | Đối chiếu metadata hiệu lực và các quan hệ sửa đổi/thay thế tại thời điểm áp dụng |
| Evidence Sufficiency | Bộ test tình huống thiếu dữ kiện, thiếu nguồn hoặc có bằng chứng mâu thuẫn |
| Response Time | Đo latency theo từng nhóm câu hỏi và ghi nhận phân vị phù hợp |
| Availability | Kiểm thử khi LLM hoặc pipeline cập nhật dữ liệu bị lỗi |
| Data Integrity | Kiểm thử cập nhật thất bại và khả năng tiếp tục dùng phiên bản hợp lệ trước đó |
| Security & Privacy | Kiểm thử phân quyền, cách ly dữ liệu, bảo vệ secret và kiểm tra log |
| Cost Efficiency | Theo dõi số lượt gọi model, token, chi phí trên mỗi yêu cầu và chi phí đánh giá |
| Maintainability | Kiểm thử độc lập module, thay thế model hoặc retrieval component |
| Evaluation & Observability | Chạy bộ test hồi quy và ghi nhận trạng thái xử lý, lỗi kỹ thuật, kết quả đánh giá |

Ngưỡng định lượng cho các tiêu chí, ngoại trừ mục tiêu phản hồi dưới 10 giây đã được nêu trong yêu cầu, sẽ được xác định sau khi nhóm thiết lập baseline và thực hiện các thử nghiệm ban đầu.

## 3.3. Concern-to-Stakeholder Traceability Matrix

Ma trận dưới đây thể hiện mối quan tâm của từng stakeholder đối với các concern. Ký hiệu P biểu thị mối quan tâm chính; S biểu thị mối quan tâm hỗ trợ hoặc gián tiếp.

| Concern | STK-01 | STK-02 | STK-03 | STK-04 | STK-05 | STK-06 | STK-07 | STK-08 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ARC-01 Legal Correctness | P | P | P | P | P | S | S | — |
| ARC-02 Citation Faithfulness | P | P | P | P | P | S | S | — |
| ARC-03 Legal Validity | P | P | P | P | P | — | P | — |
| ARC-04 Evidence Sufficiency | P | P | P | P | P | S | S | — |
| ARC-05 Multi-turn Context | S | P | P | S | S | S | — | — |
| ARC-06 Response Time | P | P | P | S | P | P | S | P |
| ARC-07 Availability | P | P | P | P | P | P | P | P |
| ARC-08 Data Integrity | S | P | P | P | S | — | P | S |
| ARC-09 Security & Privacy | P | P | P | P | S | P | S | P |
| ARC-10 Cost Efficiency | S | S | P | P | P | P | — | P |
| ARC-11 Maintainability | — | S | P | P | S | S | S | P |
| ARC-12 Evaluation & Observability | S | S | P | P | P | S | S | P |
| ARC-13 Source Traceability | P | P | P | P | P | — | P | — |
| ARC-14 MVP Feasibility | S | S | P | P | P | P | S | P |

### Diễn giải ma trận

- Người dùng phổ thông (STK-01): Quan tâm chủ yếu đến câu trả lời đúng, dễ hiểu, có nguồn và không đưa ra kết luận thiếu căn cứ.
- Luật sư (STK-02): Quan tâm thêm đến khả năng duy trì ngữ cảnh, kiểm chứng nguồn và phân tích tình huống.
- Nhóm phát triển (STK-03): Chịu trách nhiệm trực tiếp về khả năng triển khai, tích hợp, đánh giá và bảo trì kiến trúc.
- Quản trị viên (STK-04): Quan tâm đến quản lý dữ liệu, phân quyền, giám sát và đánh giá chất lượng hệ thống.
- Người hướng dẫn/đánh giá (STK-05): Quan tâm đến tính phù hợp của kiến trúc với mục tiêu, ràng buộc và kết quả thử nghiệm.
- Nhà cung cấp LLM (STK-06): Ảnh hưởng đến chi phí, latency, giới hạn sử dụng, tính khả dụng và chính sách dữ liệu của dịch vụ.
- Đơn vị cung cấp nguồn pháp luật (STK-07): Ảnh hưởng đến tính đầy đủ, độ mới, cấu trúc và độ tin cậy của dữ liệu đầu vào.
- Nhà cung cấp hạ tầng (STK-08): Ảnh hưởng đến tính khả dụng, hiệu năng, chi phí và các biện pháp bảo vệ hạ tầng.

Ma trận này là cơ sở để lựa chọn Architecture Viewpoint ở Chương 5. Ví dụ, ARC-01 đến ARC-04 sẽ cần được thể hiện trong góc nhìn logic và hành vi của AI pipeline; ARC-07 đến ARC-09 cần được phản ánh trong góc nhìn triển khai và vận hành/bảo mật.

# 4. Architecture Rationale & Decision Records

## 4.1. Architectural Drivers & Constraints

### 4.1.1. Architectural Drivers

Kiến trúc hệ thống Tillegal được định hướng bởi các yêu cầu nghiệp vụ, mục tiêu chất lượng, đặc điểm xử lý của hệ thống Legal AI và nguồn lực phát triển trong giai đoạn MVP. Các yếu tố này được sử dụng làm cơ sở để lựa chọn cấu trúc hệ thống, ranh giới giữa các thành phần và công nghệ triển khai.

| ID | Architectural Driver | Mô tả | Ảnh hưởng đến kiến trúc |
| --- | --- | --- | --- |
| DR-01 | Legal Correctness | Hệ thống phải cung cấp thông tin pháp luật có căn cứ chính xác, phù hợp với tình huống và thời điểm áp dụng. | Ưu tiên nguồn pháp luật đáng tin cậy, truy xuất có cấu trúc, quản lý metadata pháp lý và kiểm chứng căn cứ. |
| DR-02 | Citation Verifiability | Các nhận định pháp lý cần có nguồn để người dùng đối chiếu; việc dẫn đúng văn bản nhưng không thực sự hỗ trợ nhận định cũng phải được xem là lỗi. | Tách biệt trách nhiệm truy xuất bằng chứng, tổng hợp câu trả lời và kiểm chứng trích dẫn. |
| DR-03 | Evidence-grounded Generation | Câu trả lời phải dựa trên bằng chứng thu thập được; hệ thống cần thể hiện giới hạn khi dữ liệu không đủ. | Thiết kế luồng xử lý có đánh giá mức độ đầy đủ của bằng chứng, cơ chế tìm kiếm bổ sung và nhánh từ chối kết luận khi cần thiết. |
| DR-04 | Multi-Agent Reasoning | Bài toán pháp lý có thể cần phân rã câu hỏi, tìm kiếm nhiều nguồn, đánh giá bằng chứng và kiểm tra lại câu trả lời. | Tổ chức AI Pipeline thành các thành phần có trách nhiệm riêng, được điều phối bởi Workflow Engine. |
| DR-05 | Maintainability | Nhóm cần có khả năng phát triển, kiểm thử và thay đổi từng phần của hệ thống mà không phải sửa toàn bộ ứng dụng. | Phân định ranh giới giữa Frontend, Backend, AI Service và Data Pipeline; xác định hợp đồng giao tiếp giữa các thành phần. |
| DR-06 | Technology Flexibility | Công nghệ AI, nhà cung cấp LLM và chiến lược truy xuất có thể thay đổi theo kết quả thử nghiệm. | Sử dụng các lớp tích hợp, cấu hình có thể thay đổi và giao diện thành phần độc lập với nhà cung cấp khi phù hợp. |
| DR-07 | MVP Feasibility | Nhóm cần hoàn thành bản MVP trong khoảng hai tháng, đồng thời vừa nghiên cứu công nghệ vừa phát triển sản phẩm. | Ưu tiên công nghệ có thể thử nghiệm nhanh, giới hạn phạm vi triển khai và tránh tạo ra các dịch vụ phân tán không cần thiết. |
| DR-08 | Cost Efficiency | Ngân sách có giới hạn và việc gọi LLM API có thể phát sinh chi phí theo lượng sử dụng. | Theo dõi chi phí theo workflow, kiểm soát số lượt gọi model, sử dụng giới hạn lặp và đánh giá hiệu quả của từng thành phần. |
| DR-09 | Operational Reliability | Dữ liệu pháp luật và dịch vụ AI có thể gặp lỗi trong quá trình cập nhật hoặc xử lý yêu cầu. | Cần có timeout, xử lý lỗi, fallback phù hợp và cơ chế bảo toàn bộ dữ liệu hợp lệ gần nhất. |
| DR-10 | Security and Privacy | Hệ thống xử lý lịch sử hội thoại và có thể truyền dữ liệu đầu vào đến nhà cung cấp LLM bên ngoài. | Thực hiện xác thực, phân quyền tại Backend, quản lý bí mật ở phía máy chủ, tối thiểu hóa dữ liệu truyền đi và cách ly dữ liệu người dùng. |
| DR-11 | Evaluability | Nhóm cần đánh giá chất lượng hệ thống một cách có hệ thống thay vì chỉ dựa vào cảm nhận khi thử nghiệm. | Xây dựng bộ dữ liệu đánh giá, ghi nhận kết quả từng phiên bản và đo lường chất lượng pháp lý, độ trung thực của trích dẫn, thời gian phản hồi và chi phí. |

### 4.1.2. Architectural Constraints

Các ràng buộc dưới đây giới hạn phạm vi lựa chọn kiến trúc trong giai đoạn hiện tại.

| ID | Constraint | Nội dung | Hệ quả đối với thiết kế |
| --- | --- | --- | --- |
| CON-01 | Development Timeline | Thời gian phát triển MVP dự kiến khoảng hai tháng. | Kiến trúc phải hỗ trợ triển khai và kiểm thử song song, tránh phụ thuộc vào quá nhiều thành phần chưa được kiểm chứng. |
| CON-02 | Budget | Ưu tiên giải pháp chi phí thấp, mã nguồn mở và API có chi phí phù hợp. Có thể sử dụng ngân sách cho API hoặc hạ tầng khi cần thiết. | Việc lựa chọn công nghệ phải xem xét đồng thời chi phí phát triển, vận hành, inference và bảo trì. |
| CON-03 | Technology Stack | Frontend sử dụng React; Backend sử dụng .NET theo định hướng Microsoft Clean Architecture; AI Service sử dụng Python. | Các thành phần cần có hợp đồng giao tiếp rõ ràng, phù hợp với các công nghệ tương ứng. |
| CON-04 | Deployment Flexibility | Có thể triển khai trên máy chủ sẵn có hoặc hạ tầng Cloud tùy điều kiện thực tế. | Không giả định trước một nhà cung cấp Cloud hoặc một mô hình triển khai duy nhất. |
| CON-05 | LLM Provider Dependency | Hệ thống dự kiến ưu tiên sử dụng LLM API bên ngoài, với tỷ trọng dự kiến khoảng 80%; khả năng tự host model nhỏ vẫn được giữ lại để đánh giá. | AI Service cần cô lập việc tích hợp nhà cung cấp, quản lý API key và hỗ trợ chuyển đổi cấu hình model. Tỷ trọng sử dụng thực tế sẽ phụ thuộc kết quả thử nghiệm. |
| CON-06 | Legal Data Dependency | Hệ thống phụ thuộc vào các nguồn dữ liệu pháp luật công khai và khả năng thu thập, chuẩn hóa dữ liệu từ các nguồn đó. | Data Pipeline cần theo dõi trạng thái cập nhật, kiểm tra chất lượng dữ liệu và giữ lại phiên bản hợp lệ gần nhất khi cập nhật thất bại. |
| CON-07 | Framework Uncertainty | LangChain, LangGraph, LangRAG hoặc các công cụ liên quan đang được nhóm nghiên cứu; chưa có đủ bằng chứng để khẳng định một framework cụ thể là lựa chọn tối ưu. | Quyết định công nghệ cần được xác nhận qua prototype, kiểm thử và đánh giá khả năng đáp ứng workflow. |
| CON-08 | MVP Scope | Kiến trúc được xây dựng trước hết để đáp ứng MVP và thử nghiệm; chưa giả định hệ thống đã sẵn sàng cho môi trường production quy mô lớn. | Các khả năng mở rộng được cân nhắc ở mức cần thiết, tránh đầu tư quá mức vào hạ tầng và cơ chế vận hành chưa cần dùng. |

### 4.1.3. Architectural Priority

Khi các mục tiêu chất lượng xung đột, nhóm thống nhất sử dụng thứ tự ưu tiên sau để định hướng các quyết định kiến trúc:

1. **Tính đúng đắn và khả năng kiểm chứng căn cứ pháp lý:** Ưu tiên hàng đầu. Kết luận không có căn cứ phù hợp hoặc trích dẫn sai có thể làm giảm nghiêm trọng độ tin cậy của hệ thống.
2. **Tính trung thực đối với bằng chứng:** Không đưa ra kết luận chắc chắn khi thiếu dữ kiện, thiếu nguồn hỗ trợ hoặc chưa xác minh được thông tin cần thiết.
3. **Tính khả thi của MVP:** Hoàn thành phạm vi thử nghiệm trong thời gian và ngân sách đã xác định.
4. **Thời gian phản hồi:** Hạn chế độ trễ nhưng không đánh đổi tùy tiện chất lượng căn cứ pháp lý để giảm thời gian xử lý.
5. **Khả năng mở rộng và tối ưu cho tương lai:** Duy trì khả năng thay đổi thành phần và mở rộng hệ thống mà không tạo ra độ phức tạp vượt quá nhu cầu hiện tại.

Thứ tự này không có nghĩa thời gian phản hồi và chi phí có thể bị bỏ qua. Các mục tiêu này vẫn cần được đo lường và kiểm soát trong quá trình thử nghiệm, đặc biệt khi hệ thống sử dụng nhiều lượt truy xuất và nhiều lần gọi LLM.

---

## 4.2. Architecture Decisions / ADRs

Phần này ghi lại các quyết định kiến trúc quan trọng, lý do lựa chọn và hệ quả đối với hệ thống Tillegal. Các quyết định được phân biệt giữa định hướng đã thống nhất và chi tiết công nghệ còn cần đánh giá.

Trạng thái sử dụng trong tài liệu:

- **Accepted:** Nhóm đã thống nhất định hướng kiến trúc.
- **Proposed:** Phương án được đề xuất để triển khai, cần xác nhận thêm bằng kết quả kỹ thuật.
- **Under Evaluation:** Chưa chốt; cần thử nghiệm hoặc so sánh trước khi quyết định cuối cùng.

### ADR-001: Phân tách các thành phần triển khai

**Trạng thái:** Accepted

**Bối cảnh**

Tillegal bao gồm giao diện Web, xử lý nghiệp vụ, xử lý AI/RAG và pipeline cập nhật dữ liệu pháp luật. Các thành phần này có đặc điểm xử lý, dependency và yêu cầu tài nguyên khác nhau. AI Pipeline có thể cần thay đổi thường xuyên trong quá trình thử nghiệm, trong khi Backend Web chủ yếu xử lý giao tiếp với người dùng, tài khoản và quản lý phiên hội thoại.

Nếu tất cả được xây dựng thành một ứng dụng duy nhất, việc thay đổi hoặc triển khai lại một thành phần có thể ảnh hưởng đến những thành phần khác. Ngược lại, tách thành quá nhiều microservice sẽ làm tăng chi phí tích hợp và vận hành trong giai đoạn MVP.

**Các phương án được cân nhắc**

- Phương án A: Xây dựng toàn bộ hệ thống trong một ứng dụng thống nhất.
- Phương án B: Phân tách Frontend, Backend, AI Service và Data Pipeline thành các đơn vị triển khai riêng.
- Phương án C: Tách từng Agent, retrieval engine và các thành phần AI thành các microservice độc lập.

**Quyết định**

Lựa chọn Phương án B. Kiến trúc được phân thành bốn đơn vị triển khai chính:

1. Frontend Web Application.
2. Backend Web Service.
3. Python AI Service.
4. Legal Data Pipeline.

Các thành phần được phân tách về trách nhiệm và khả năng triển khai, nhưng không bắt buộc mỗi thành phần phải chạy trên một máy chủ vật lý riêng.

Các Agent bên trong AI Service sẽ được tổ chức thành các module logic trước. Việc tách chúng thành các dịch vụ độc lập chỉ được xem xét khi có nhu cầu kỹ thuật rõ ràng.

**Hệ quả**

- Tăng khả năng phát triển, kiểm thử và triển khai từng phần.
- Cho phép AI Service thay đổi framework hoặc workflow mà không yêu cầu viết lại toàn bộ Backend.
- Cần xác định hợp đồng API, cơ chế xác thực giữa các dịch vụ, timeout và xử lý lỗi.
- Có thêm chi phí triển khai, cấu hình môi trường, logging và giám sát.
- Việc triển khai độc lập không tự động bảo đảm khả năng mở rộng hoặc độ sẵn sàng cao; các thuộc tính này còn phụ thuộc vào hạ tầng và cấu hình vận hành.

### ADR-002: Xác định ranh giới giữa Backend Web và Python AI Service

**Trạng thái:** Accepted

**Bối cảnh**

Backend Web sử dụng .NET và đảm nhiệm các nghiệp vụ ứng dụng. AI Pipeline sử dụng Python do hệ sinh thái xử lý ngôn ngữ tự nhiên, RAG và tích hợp mô hình AI phù hợp với ngôn ngữ này.

Việc kết hợp toàn bộ xử lý AI vào Backend .NET có thể làm giảm khả năng tận dụng trực tiếp các thư viện Python. Ngược lại, đưa toàn bộ nghiệp vụ Web sang Python có thể làm thay đổi định hướng công nghệ đã thống nhất của nhóm.

**Các phương án được cân nhắc**

- Phương án A: Toàn bộ nghiệp vụ và AI được triển khai trong Backend .NET.
- Phương án B: Backend .NET và Python AI Service có ranh giới riêng, giao tiếp qua API.
- Phương án C: Chuyển toàn bộ Backend và AI sang Python.

**Quyết định**

Lựa chọn Phương án B.

Backend .NET chịu trách nhiệm:

- Tiếp nhận request từ Frontend.
- Xác thực, phân quyền và quản lý phiên hội thoại.
- Quản lý nghiệp vụ tài khoản, lịch sử hội thoại và quyền truy cập.
- Kiểm tra điều kiện đầu vào, giới hạn sử dụng và điều phối request đến AI Service.
- Trả kết quả cho Frontend và thực hiện các trách nhiệm logging, audit thuộc phạm vi Backend.

Python AI Service chịu trách nhiệm:

- Điều phối workflow AI/RAG.
- Phân tích câu hỏi, truy xuất bằng chứng và đánh giá kết quả.
- Gọi LLM và các công cụ xử lý liên quan.
- Tổng hợp câu trả lời và thực hiện kiểm chứng sau sinh.
- Trả kết quả xử lý theo hợp đồng dữ liệu thống nhất.

Backend gọi AI Service thông qua giao diện nội bộ được xác định rõ. AI Service không mặc nhiên được phép truy cập mọi dữ liệu nghiệp vụ; quyền truy cập và dữ liệu được truyền phải tuân theo hợp đồng tích hợp.

**Hệ quả**

- Tận dụng thế mạnh của .NET cho nghiệp vụ Web và Python cho AI.
- Cho phép phát triển song song Backend và AI Pipeline.
- Cần chuẩn hóa request/response, mã lỗi, timeout, correlation ID và quy tắc xử lý khi AI Service không khả dụng.
- Cần kiểm soát việc truyền lịch sử hội thoại và dữ liệu nhạy cảm giữa hai thành phần.
- Tăng độ phức tạp tích hợp so với một ứng dụng đơn khối.

### ADR-003: Chiến lược sử dụng LLM

**Trạng thái:** Accepted về định hướng; cấu hình model cụ thể cần đánh giá.

**Bối cảnh**

Tillegal cần khả năng suy luận và diễn giải các tình huống pháp lý bằng tiếng Việt. Chất lượng model ảnh hưởng trực tiếp đến độ chính xác của lập luận, khả năng tuân thủ cấu trúc đầu ra và hiệu quả của các bước đánh giá bằng chứng.

Nhóm có thể sử dụng các model thông qua API bên ngoài hoặc tự triển khai model mã nguồn mở. Mỗi phương án có các đánh đổi khác nhau về chất lượng, chi phí, độ trễ, quyền kiểm soát dữ liệu và yêu cầu hạ tầng.

**Các phương án được cân nhắc**

- Phương án A: Chỉ sử dụng LLM API bên ngoài.
- Phương án B: Chỉ sử dụng model tự host.
- Phương án C: Ưu tiên LLM API, đồng thời giữ khả năng tích hợp model tự host hoặc nhà cung cấp khác khi phù hợp.

**Quyết định**

Lựa chọn Phương án C.

Nhóm dự kiến sử dụng LLM API bên ngoài cho phần lớn nhu cầu suy luận, với tỷ trọng tham khảo khoảng 80%. Model tự host được giữ lại như một phương án cần đánh giá về chất lượng, chi phí và khả năng triển khai.

AI Service cần có lớp tích hợp LLM để tách logic nghiệp vụ khỏi API riêng của từng nhà cung cấp. Cấu hình model, timeout, giới hạn token và chính sách retry cần được quản lý tập trung.

Việc chuyển sang một model khác phải bảo đảm model đó đáp ứng hợp đồng đầu vào/đầu ra và được kiểm thử lại trên bộ đánh giá của Tillegal.

**Hệ quả**

- Có thể tiếp cận các model có năng lực tốt mà không cần tự vận hành toàn bộ hạ tầng inference.
- Giảm chi phí hạ tầng tự host ban đầu nhưng phát sinh chi phí sử dụng API.
- Phụ thuộc vào tính khả dụng, chính sách, giới hạn sử dụng và thay đổi giá của nhà cung cấp.
- Cần bảo vệ API key ở phía máy chủ, hạn chế dữ liệu gửi ra ngoài và không ghi bí mật vào log.
- Khả năng fallback sang nhà cung cấp hoặc model khác cần được kiểm thử; không thể giả định mọi model thay thế đều cho chất lượng tương đương.

### ADR-004: Tổ chức và điều phối Multi-Agent Workflow

**Trạng thái:** Accepted về kiến trúc logic; framework điều phối đang được đánh giá.

**Bối cảnh**

Một câu hỏi pháp lý có thể liên quan đến nhiều vấn đề, nhiều văn bản và các điều kiện áp dụng khác nhau. Một lần truy xuất và một lần sinh câu trả lời có thể không đủ để giải quyết các câu hỏi phức tạp.

Nhóm lựa chọn hướng tiếp cận Multi-Agent lấy cảm hứng từ L-MARS, trong đó các trách nhiệm phân tích câu hỏi, tìm kiếm, đánh giá bằng chứng, tổng hợp và kiểm chứng được tổ chức thành các thành phần riêng.

**Các phương án được cân nhắc**

- Phương án A: Một lần gọi LLM kết hợp một bước RAG đơn giản.
- Phương án B: Multi-Agent có workflow điều phối và trạng thái rõ ràng.
- Phương án C: Các Agent tự do giao tiếp, tự quyết định bước tiếp theo mà không có cơ chế kiểm soát tập trung.

**Quyết định**

Lựa chọn Phương án B.

Workflow dự kiến gồm các thành phần logic:

- **Orchestrator:** Quản lý trạng thái workflow, gọi các thành phần theo thứ tự, kiểm soát số vòng lặp và điều kiện dừng.
- **Query Agent:** Phân tích intent, xác định các vấn đề pháp lý và tạo tác vụ tìm kiếm.
- **Search Agent:** Truy xuất bằng chứng từ Legal Knowledge Store và các nguồn được cho phép.
- **Judge Agent:** Đánh giá độ liên quan, độ đầy đủ và các điểm còn thiếu hoặc mâu thuẫn trong bằng chứng.
- **Summarizer / Answer Generation Agent:** Tổng hợp câu trả lời từ bằng chứng đã lựa chọn.
- **Faith-Search / Citation Verifier:** Kiểm tra mối liên hệ giữa nhận định và trích dẫn, đồng thời xác định những trích dẫn hoặc nhận định cần sửa.

Các thành phần trên được xác định theo trách nhiệm logic. Không bắt buộc mỗi thành phần tương ứng với một LLM call hoặc một service riêng. Một số bước có thể được thực hiện bằng quy tắc xác định, truy vấn dữ liệu hoặc xử lý chương trình thông thường.

Nhóm sẽ thử nghiệm framework điều phối như LangGraph và các công cụ liên quan trước khi xác nhận lựa chọn triển khai cuối cùng.

**Hệ quả**

- Tăng khả năng kiểm soát, quan sát và kiểm thử từng giai đoạn của quá trình xử lý.
- Hỗ trợ tìm kiếm bổ sung khi bằng chứng chưa đủ.
- Tăng số lần gọi model, thời gian phản hồi và chi phí so với pipeline đơn giản.
- Có nguy cơ lặp không hiệu quả hoặc các Agent đưa ra đánh giá không nhất quán.
- Cần có trạng thái workflow rõ ràng, giới hạn số vòng lặp, timeout, retry và nhánh xử lý khi không đủ căn cứ.
- Cần đánh giá bằng thực nghiệm liệu mỗi thành phần thực sự cải thiện chất lượng tổng thể hay không.

### ADR-005: Chiến lược truy xuất dữ liệu pháp luật

**Trạng thái:** Accepted về hướng tiếp cận đánh giá; cấu hình retrieval cuối cùng cần thử nghiệm.

**Bối cảnh**

Văn bản pháp luật có đặc điểm chứa nhiều số hiệu, điều khoản, thuật ngữ chuyên ngành và các cụm từ có ý nghĩa pháp lý cụ thể. Truy xuất sai văn bản hoặc bỏ sót điều khoản liên quan có thể dẫn đến kết luận không chính xác.

Hệ thống cần truy xuất cả các văn bản chứa từ khóa cụ thể lẫn các đoạn nội dung có ý nghĩa tương đồng với câu hỏi diễn đạt bằng ngôn ngữ tự nhiên.

**Các phương án được cân nhắc**

- Phương án A: Keyword hoặc BM25 search.
- Phương án B: Vector search dựa trên embedding.
- Phương án C: Hybrid search kết hợp keyword search và vector search, có thể bổ sung reranking.
- Phương án D: Chỉ sử dụng LLM để trả lời mà không truy xuất từ kho dữ liệu pháp luật.

**Quyết định**

Lựa chọn Phương án C làm hướng tiếp cận cần đánh giá, sử dụng Phương án A làm baseline so sánh.

Hybrid search được đề xuất vì hai cơ chế truy xuất có thể bổ trợ cho nhau. Keyword/BM25 hỗ trợ các truy vấn chứa số hiệu và thuật ngữ cụ thể, trong khi vector search có thể hỗ trợ tìm nội dung liên quan về ngữ nghĩa.

Reranking được xem xét để sắp xếp lại kết quả truy xuất trước khi chuyển bằng chứng sang bước đánh giá hoặc tổng hợp. Việc sử dụng reranker và cách kết hợp điểm số sẽ được xác định qua thử nghiệm.

Các bộ lọc metadata cần hỗ trợ những điều kiện pháp lý quan trọng, bao gồm định danh văn bản, điều khoản, thời điểm áp dụng và trạng thái hiệu lực khi có dữ liệu đáng tin cậy.

**Hệ quả**

- Có thể cải thiện khả năng tìm kiếm so với việc chỉ dùng một phương thức truy xuất, nhưng mức cải thiện phải được kiểm chứng.
- Tăng độ phức tạp trong xây dựng chỉ mục, hợp nhất kết quả và điều chỉnh tham số.
- Embedding và reranking làm phát sinh thêm chi phí tính toán hoặc chi phí API.
- Chất lượng truy xuất phụ thuộc đáng kể vào chất lượng dữ liệu, cấu trúc điều khoản và metadata.
- Cần có bộ test truy xuất riêng để đo khả năng tìm đúng văn bản, điều khoản và bằng chứng hỗ trợ.

### ADR-006: Chiến lược lưu trữ và quản lý dữ liệu

**Trạng thái:** Proposed; công nghệ lưu trữ cụ thể cần được xác nhận.

**Bối cảnh**

Tillegal cần quản lý nhiều loại dữ liệu: tài khoản, lịch sử hội thoại, metadata pháp lý, văn bản gốc, các đoạn văn bản phục vụ truy xuất và trạng thái cập nhật dữ liệu.

Các loại dữ liệu có đặc điểm truy vấn, yêu cầu nhất quán và vòng đời khác nhau. Việc sử dụng một hệ thống lưu trữ duy nhất có thể đơn giản hóa vận hành nhưng chưa chắc đáp ứng tốt mọi nhu cầu truy xuất.

**Các phương án được cân nhắc**

- Phương án A: Sử dụng một cơ sở dữ liệu quan hệ cho toàn bộ dữ liệu.
- Phương án B: Kết hợp cơ sở dữ liệu quan hệ, lưu trữ tài liệu và chỉ mục tìm kiếm.
- Phương án C: Sử dụng nhiều hệ thống chuyên biệt cho từng loại dữ liệu ngay từ đầu.

**Quyết định**

Lựa chọn Phương án B làm định hướng.

Kiến trúc lưu trữ dự kiến phân chia theo trách nhiệm:

- **Relational Database:** Lưu tài khoản, thông tin nghiệp vụ, lịch sử hội thoại, metadata pháp lý và trạng thái xử lý.
- **Document Storage:** Lưu trữ văn bản pháp luật gốc hoặc các tệp dữ liệu đã thu thập, tùy định dạng và yêu cầu lưu trữ.
- **Search Index / Vector Store:** Lưu chỉ mục phục vụ keyword search, vector search và các tác vụ truy xuất liên quan.

PostgreSQL là ứng viên được ưu tiên đánh giá cho dữ liệu quan hệ. Khả năng sử dụng PostgreSQL với các tiện ích mở rộng tìm kiếm vector cần được so sánh với phương án dùng vector store hoặc search engine độc lập.

Chưa bắt buộc sử dụng ba hệ thống vật lý riêng. Nhóm có thể dùng một nền tảng cho nhiều chức năng nếu đáp ứng yêu cầu và giúp giảm chi phí vận hành.

**Hệ quả**

- Phân định rõ dữ liệu nghiệp vụ, dữ liệu nguồn và dữ liệu phục vụ truy xuất.
- Hỗ trợ quản lý metadata và đối chiếu bằng chứng với văn bản gốc.
- Tăng độ phức tạp đồng bộ dữ liệu giữa các hệ thống nếu triển khai nhiều storage riêng.
- Cần bảo đảm tính nhất quán giữa văn bản gốc, metadata, chỉ mục tìm kiếm và phiên bản đang được sử dụng.
- Lựa chọn cuối cùng phụ thuộc vào kết quả thử nghiệm truy xuất, khối lượng dữ liệu, chi phí và năng lực vận hành của nhóm.

### ADR-007: Tách biệt tổng hợp câu trả lời và kiểm chứng pháp lý

**Trạng thái:** Accepted về trách nhiệm logic.

**Bối cảnh**

LLM có thể tạo ra câu trả lời trôi chảy nhưng dẫn sai điều khoản, viện dẫn văn bản không phù hợp hoặc đưa ra nhận định vượt quá bằng chứng được cung cấp. Chỉ yêu cầu model tự kiểm tra câu trả lời của chính nó không bảo đảm tính chính xác.

Tillegal đặt độ chính xác căn cứ pháp lý và khả năng kiểm chứng lên ưu tiên hàng đầu. Vì vậy, việc sinh câu trả lời và việc kiểm tra bằng chứng cần được xác định thành các trách nhiệm riêng.

**Các phương án được cân nhắc**

- Phương án A: Để LLM sinh câu trả lời và tự kiểm tra trong cùng một bước.
- Phương án B: Tách bước tổng hợp câu trả lời khỏi bước kiểm chứng sau sinh.
- Phương án C: Tách riêng từng chức năng thành các dịch vụ độc lập ngay từ đầu.

**Quyết định**

Lựa chọn Phương án B.

Answer Generation chịu trách nhiệm tạo câu trả lời dựa trên tập bằng chứng được lựa chọn. Citation Verifier chịu trách nhiệm kiểm tra các trích dẫn và mức độ hỗ trợ của bằng chứng đối với từng nhận định pháp lý.

Việc kiểm chứng cần phân biệt tối thiểu các khía cạnh:

1. **Source existence:** Nguồn hoặc văn bản được trích dẫn có xác định được hay không.
2. **Citation accuracy:** Số hiệu, điều, khoản và thông tin tham chiếu có chính xác hay không.
3. **Evidence support:** Nội dung nguồn có thực sự hỗ trợ nhận định được đưa ra hay không.
4. **Legal validity and applicability:** Tình trạng hiệu lực và khả năng áp dụng tại thời điểm liên quan có được xác định bằng dữ liệu đáng tin cậy hay không.

Kết quả kiểm chứng cần gắn với từng nhận định hoặc trích dẫn, không chỉ trả về một đánh giá chung cho toàn bộ câu trả lời.

**Hệ quả**

- Tăng khả năng phát hiện trích dẫn sai và nhận định không đủ căn cứ.
- Cho phép sửa, loại bỏ hoặc yêu cầu tìm thêm bằng chứng trước khi trả lời.
- Tăng thời gian và chi phí xử lý.
- Kiểm chứng tự động không bảo đảm tuyệt đối tính đúng đắn pháp lý; một số trường hợp vẫn cần đánh giá chuyên môn.
- Các chức năng Judge, Citation Verifier và Faith-Search có thể dùng chung một số công cụ nhưng phải có tiêu chí đầu ra riêng.

### ADR-008: Cơ chế cập nhật dữ liệu pháp luật an toàn

**Trạng thái:** Accepted về nguyên tắc bảo toàn dữ liệu.

**Bối cảnh**

Data Pipeline thực hiện thu thập và cập nhật dữ liệu pháp luật định kỳ. Quá trình có thể thất bại do nguồn dữ liệu không khả dụng, lỗi trích xuất, lỗi chuẩn hóa hoặc lỗi lập chỉ mục.

Nếu cập nhật trực tiếp lên bộ dữ liệu đang phục vụ truy vấn, một lần đồng bộ không hoàn chỉnh có thể làm mất dữ liệu hợp lệ hoặc tạo ra trạng thái không nhất quán giữa văn bản, metadata và chỉ mục tìm kiếm.

**Các phương án được cân nhắc**

- Phương án A: Cập nhật trực tiếp bộ dữ liệu đang được sử dụng.
- Phương án B: Chuẩn bị và kiểm tra phiên bản mới trước khi chuyển sang sử dụng.
- Phương án C: Xây dựng hệ thống đồng bộ phân tán có khả năng phục hồi phức tạp ngay từ đầu.

**Quyết định**

Lựa chọn Phương án B.

Data Pipeline dự kiến thực hiện theo quy trình:

1. Thu thập dữ liệu từ nguồn được xác định.
2. Chuẩn hóa, trích xuất metadata và kiểm tra cấu trúc.
3. Tạo hoặc cập nhật bộ dữ liệu và chỉ mục mới.
4. Thực hiện kiểm tra chất lượng và tính toàn vẹn.
5. Chuyển sang phiên bản mới khi các điều kiện kiểm tra đạt yêu cầu.
6. Nếu cập nhật thất bại, tiếp tục sử dụng phiên bản hợp lệ gần nhất và ghi nhận trạng thái lỗi.

Cơ chế triển khai cụ thể có thể là versioned index, staging dataset hoặc phương án tương đương phù hợp với storage được lựa chọn.

**Hệ quả**

- Hạn chế nguy cơ phục vụ dữ liệu cập nhật không hoàn chỉnh.
- Tăng khả năng khôi phục khi pipeline thất bại.
- Cần quản lý phiên bản dữ liệu và trạng thái chuyển đổi.
- Có thể cần thêm dung lượng lưu trữ tạm thời và bước kiểm tra trước khi kích hoạt.
- Cần xác định chính sách xử lý khi phát hiện một văn bản mới, văn bản bị sửa đổi hoặc thông tin hiệu lực thay đổi.

### ADR-009: Giới hạn vòng lặp và điều kiện dừng của workflow

**Trạng thái:** Accepted về nguyên tắc; giá trị cấu hình cần thử nghiệm.

**Bối cảnh**

Trong Multi-Agent Workflow, Judge có thể yêu cầu Query Agent phân tích lại câu hỏi hoặc yêu cầu Search Agent tìm kiếm thêm. Faith-Search cũng có thể phát hiện trích dẫn không hợp lệ và yêu cầu sửa câu trả lời hoặc bổ sung bằng chứng.

Nếu không có giới hạn rõ ràng, workflow có thể lặp quá nhiều lần, tăng chi phí và thời gian phản hồi mà không cải thiện chất lượng tương ứng.

Ngược lại, giới hạn quá thấp có thể khiến hệ thống kết thúc khi chưa thu thập đủ bằng chứng.

**Các phương án được cân nhắc**

- Phương án A: Cho phép lặp đến khi Agent tự đánh giá rằng đã đủ thông tin.
- Phương án B: Sử dụng giới hạn số vòng lặp và các điều kiện dừng xác định.
- Phương án C: Sử dụng giới hạn cố định rất thấp cho mọi loại câu hỏi.

**Quyết định**

Lựa chọn Phương án B.

Workflow Engine cần kiểm soát:

- Số vòng truy xuất và đánh giá bổ sung.
- Số lần sửa câu trả lời hoặc kiểm chứng lại.
- Timeout cho từng bước và toàn bộ request.
- Ngân sách gọi LLM hoặc giới hạn tài nguyên theo request khi khả thi.
- Điều kiện kết thúc thành công.
- Điều kiện kết thúc do không đủ bằng chứng.
- Điều kiện kết thúc do vượt giới hạn hoặc lỗi dịch vụ.

Khi đạt giới hạn mà bằng chứng vẫn chưa đủ, hệ thống phải thể hiện rõ giới hạn đó thay vì tự động đưa ra kết luận chắc chắn. Các giá trị cụ thể sẽ được điều chỉnh thông qua đánh giá trên bộ test.

**Hệ quả**

- Hạn chế workflow chạy kéo dài hoặc tiêu tốn tài nguyên không kiểm soát.
- Tăng khả năng dự đoán latency và chi phí.
- Có thể kết thúc sớm ở một số câu hỏi phức tạp; vì vậy cần đo lường tác động của giới hạn đối với chất lượng.
- Cần lưu lại trạng thái kết thúc và lý do dừng để hỗ trợ debugging và đánh giá chất lượng.

---

## 4.3. Trade-off Analysis & Rejected Alternatives

### 4.3.1. Trade-off Analysis

Các lựa chọn kiến trúc của Tillegal được đánh giá theo những tiêu chí chính: độ chính xác pháp lý, khả năng kiểm chứng, tính khả thi trong MVP, khả năng bảo trì, chi phí và khả năng mở rộng.

| Chủ đề | Phương án được lựa chọn | Lợi ích | Đánh đổi |
| --- | --- | --- | --- |
| Deployment Architecture | Tách Frontend, Backend, AI Service và Data Pipeline | Ranh giới trách nhiệm rõ, hỗ trợ phát triển và triển khai độc lập | Tăng độ phức tạp tích hợp và vận hành |
| Backend–AI Integration | .NET Backend kết hợp Python AI Service | Tận dụng hệ sinh thái phù hợp của từng ngôn ngữ | Cần quản lý API nội bộ, timeout, lỗi và hợp đồng dữ liệu |
| LLM Strategy | Ưu tiên API, giữ khả năng tự host | Tiếp cận model có năng lực tốt, linh hoạt thay đổi nhà cung cấp | Chi phí theo mức sử dụng và phụ thuộc dịch vụ bên ngoài |
| AI Workflow | Multi-Agent có Orchestrator | Phân tách trách nhiệm, hỗ trợ kiểm soát và đánh giá từng bước | Nhiều lần gọi model, tăng latency và độ phức tạp |
| Retrieval | Hybrid search là hướng đánh giá, BM25 làm baseline | Có khả năng kết hợp tìm chính xác theo từ khóa và tìm theo ngữ nghĩa | Tăng chi phí xây dựng chỉ mục, điều chỉnh và đánh giá |
| Storage | Cơ sở dữ liệu quan hệ kết hợp storage/index phù hợp | Phân biệt dữ liệu nghiệp vụ, dữ liệu nguồn và chỉ mục truy xuất | Tăng yêu cầu đồng bộ và quản lý tính nhất quán |
| Citation Verification | Kiểm chứng độc lập sau sinh | Có cơ hội phát hiện lỗi trích dẫn và nhận định thiếu căn cứ | Tăng thời gian xử lý, không bảo đảm loại bỏ mọi lỗi pháp lý |
| Data Update | Chuẩn bị phiên bản mới trước khi kích hoạt | Bảo toàn dữ liệu hợp lệ gần nhất khi cập nhật thất bại | Cần quản lý phiên bản, dung lượng và quy trình chuyển đổi |
| Workflow Control | Giới hạn vòng lặp và điều kiện dừng | Kiểm soát chi phí, latency và lỗi lặp vô hạn | Có thể dừng trước khi thu thập đủ bằng chứng nếu cấu hình chưa phù hợp |

### 4.3.2. Rejected Alternatives

Các phương án dưới đây không được lựa chọn làm kiến trúc định hướng hiện tại. Việc không lựa chọn không có nghĩa phương án đó không phù hợp trong mọi trường hợp; chúng chưa đáp ứng tốt bằng phương án đã chọn trong bối cảnh MVP của Tillegal.

**RA-01: Monolithic Application cho toàn bộ hệ thống**

Không lựa chọn phương án triển khai toàn bộ Frontend, nghiệp vụ Web, AI Pipeline và Data Pipeline như một ứng dụng thống nhất.

Lý do: các thành phần có đặc điểm xử lý và dependency khác nhau. Phân tách đơn vị triển khai giúp nhóm thử nghiệm AI độc lập và phát triển song song. Tuy nhiên, bên trong từng đơn vị triển khai vẫn có thể sử dụng cấu trúc module đơn giản thay vì phân tán mọi chức năng thành microservice.

**RA-02: Một LLM duy nhất xử lý toàn bộ câu hỏi**

Không lựa chọn việc chỉ đưa câu hỏi vào LLM và sử dụng trực tiếp câu trả lời làm luồng xử lý chính của Tillegal.

Lý do: hệ thống cần truy xuất căn cứ pháp lý, đánh giá bằng chứng và kiểm chứng trích dẫn. Cách tiếp cận một lần gọi model không cung cấp đầy đủ các bước kiểm soát này. LLM vẫn được sử dụng ở các giai đoạn thích hợp trong kiến trúc được lựa chọn.

**RA-03: Agent tự điều phối không có kiểm soát tập trung**

Không lựa chọn mô hình trong đó các Agent tự do gọi nhau mà không có một thành phần chịu trách nhiệm về trạng thái và điều kiện dừng.

Lý do: hệ thống cần giới hạn vòng lặp, kiểm soát chi phí, xử lý timeout và bảo đảm workflow có thể quan sát được. Orchestrator giúp tập trung các chính sách điều phối mà không loại bỏ khả năng phân tách trách nhiệm giữa các Agent.

**RA-04: Chỉ sử dụng Vector Search**

Không lựa chọn vector search làm cơ chế truy xuất duy nhất ngay từ đầu.

Lý do: truy vấn pháp luật thường chứa số hiệu văn bản, tên điều khoản và thuật ngữ chính xác. Keyword/BM25 có thể bổ trợ cho vector search trong những trường hợp này. Tuy nhiên, hiệu quả thực tế của hybrid search vẫn cần được so sánh bằng bộ dữ liệu đánh giá.

**RA-05: Chỉ sử dụng một hệ thống lưu trữ cho mọi nhu cầu**

Không giả định rằng một cơ sở dữ liệu duy nhất phải đáp ứng toàn bộ nghiệp vụ, lưu trữ tài liệu và tìm kiếm.

Lý do: dữ liệu quan hệ, văn bản gốc và chỉ mục truy xuất có đặc điểm khác nhau. Kiến trúc cho phép sử dụng các chức năng lưu trữ phù hợp, nhưng không bắt buộc triển khai nhiều hệ thống vật lý nếu một nền tảng duy nhất đáp ứng được yêu cầu của MVP.

**RA-06: Cập nhật trực tiếp dữ liệu đang phục vụ truy vấn**

Không lựa chọn cách thay đổi trực tiếp bộ dữ liệu đang hoạt động mà không có bước kiểm tra tính toàn vẹn và khả năng khôi phục.

Lý do: lỗi thu thập hoặc lập chỉ mục có thể làm hỏng dữ liệu đang sử dụng. Quy trình chuẩn bị và kiểm tra phiên bản mới trước khi chuyển đổi giúp hạn chế rủi ro này.

### 4.3.3. Các giả định và quyết định cần tiếp tục xác minh

Dù định hướng kiến trúc đã được thống nhất, một số giả định cần được kiểm chứng trước khi hoàn thiện triển khai.

| ID | Giả định hoặc vấn đề | Cách xác minh dự kiến | Tiêu chí quyết định |
| --- | --- | --- | --- |
| EV-01 | Multi-Agent cải thiện chất lượng so với pipeline đơn giản. | So sánh baseline với workflow có Judge và Citation Verifier trên cùng bộ test. | Mức cải thiện về căn cứ pháp lý và độ trung thực của trích dẫn phải tương xứng với chi phí và latency tăng thêm. |
| EV-02 | Hybrid search hiệu quả hơn BM25 đơn thuần. | Đánh giá trên các câu hỏi có số hiệu, thuật ngữ pháp lý và câu hỏi diễn đạt tự nhiên. | So sánh khả năng truy xuất đúng văn bản/điều khoản, độ bao phủ bằng chứng và chi phí. |
| EV-03 | LangGraph hoặc framework tương đương phù hợp với workflow. | Xây dựng prototype cho state management, conditional routing, retry và checkpoint nếu cần. | Mức độ đáp ứng workflow, khả năng kiểm thử, tính dễ bảo trì và chi phí tích hợp. |
| EV-04 | PostgreSQL có thể đáp ứng nhu cầu lưu trữ và tìm kiếm của MVP. | Thử nghiệm dữ liệu quan hệ, metadata và phương án tích hợp tìm kiếm vector. | Độ chính xác truy xuất, hiệu năng, độ phức tạp triển khai và chi phí vận hành. |
| EV-05 | LLM API là lựa chọn phù hợp hơn tự host cho phần lớn tác vụ. | Đánh giá model trên cùng tập câu hỏi, đo chất lượng, latency và chi phí. | Đáp ứng tiêu chí chất lượng pháp lý và ngân sách của MVP. |
| EV-06 | Cơ chế fallback có thể duy trì dịch vụ khi nhà cung cấp chính gặp lỗi. | Mô phỏng timeout, lỗi API và chuyển sang model dự phòng. | Workflow không treo vô hạn, lỗi được ghi nhận và hệ thống không trả kết quả chưa được kiểm chứng như thể đã thành công. |
| EV-07 | Cập nhật theo phiên bản bảo đảm tính toàn vẹn dữ liệu. | Mô phỏng lỗi trong thu thập, chuẩn hóa và lập chỉ mục. | Phiên bản hợp lệ trước đó vẫn truy vấn được khi cập nhật mới thất bại. |
| EV-08 | Bộ dữ liệu đánh giá hiện tại đủ đại diện cho các nhóm câu hỏi. | Đánh giá kết quả thử nghiệm, phân loại lỗi và bổ sung trường hợp còn thiếu. | Bộ test bao phủ các lỗi căn cứ, áp dụng tình huống, trích dẫn, thiếu dữ kiện và tình trạng hiệu lực. |

Bộ dữ liệu đánh giá hiện tại được xem là baseline tạm thời, có thể được điều chỉnh hoặc xây dựng lại khi nhóm hiểu rõ hơn về phạm vi câu hỏi và các loại lỗi pháp lý cần kiểm soát. Khi thay đổi bộ test, cần lưu lại phiên bản và ghi rõ ảnh hưởng đến khả năng so sánh kết quả giữa các lần thử nghiệm.

### 4.3.4. Kết luận

Kiến trúc Tillegal được định hướng theo mô hình phân tách Frontend, Backend, Python AI Service và Data Pipeline; trong đó AI Service tổ chức các trách nhiệm phân tích câu hỏi, truy xuất, đánh giá bằng chứng, tổng hợp và kiểm chứng trong một workflow có điều phối tập trung.

Các quyết định trên ưu tiên độ chính xác pháp lý, khả năng kiểm chứng và tính khả thi của MVP. Các công nghệ cụ thể như framework Multi-Agent, phương án vector store, reranker và nhà cung cấp LLM sẽ được xác nhận bằng thử nghiệm, thay vì được xem là quyết định cuối cùng chỉ dựa trên mức độ phổ biến của công nghệ.

Nhóm sẽ triển khai các thành phần song song trong phạm vi có thể, sử dụng hợp đồng giao tiếp thống nhất và bộ dữ liệu đánh giá chung để kiểm tra khả năng tích hợp. Những kết quả thử nghiệm quan trọng cần được ghi nhận lại thành các quyết định kiến trúc cập nhật, nhằm bảo đảm tài liệu phản ánh đúng trạng thái thực tế của hệ thống.

# 5. Architecture View

Chương này mô tả kiến trúc Tillegal thông qua các góc nhìn được xây dựng nhằm đáp ứng những mối quan tâm đã xác định ở các chương trước. Mỗi góc nhìn tập trung vào một khía cạnh cụ thể của hệ thống, từ ranh giới với môi trường bên ngoài, cấu trúc thành phần, hành vi xử lý đến triển khai và vận hành bảo mật.

Kiến trúc được thiết kế theo hướng phân tách Frontend, Backend Web Service, Python AI Service và Legal Data Pipeline. Trong đó, AI Service là thành phần xử lý nghiệp vụ AI trọng tâm, sử dụng workflow Multi-Agent có điều phối tập trung, tham khảo định hướng từ L-MARS.

Các sơ đồ và mô tả dưới đây thể hiện kiến trúc mục tiêu cho MVP. Những công nghệ chưa được kiểm chứng, bao gồm framework điều phối, vector store và nhà cung cấp LLM, được xem là lựa chọn triển khai dự kiến.

## 5.1. Context / Conceptual View

### 5.1.1. Mục đích và phạm vi góc nhìn

Góc nhìn Context / Conceptual mô tả Tillegal trong mối quan hệ với người dùng, hệ thống bên ngoài và các nguồn dữ liệu phụ thuộc. Mục tiêu là xác định rõ phạm vi trách nhiệm của Tillegal, các giao tiếp qua ranh giới hệ thống và những thành phần không thuộc quyền kiểm soát trực tiếp của nhóm phát triển.

Góc nhìn này phục vụ các mối quan tâm về phạm vi sản phẩm, tích hợp, quyền riêng tư và sự phụ thuộc vào nguồn dữ liệu hoặc dịch vụ bên ngoài.

### 5.1.2. Ranh giới hệ thống

Tillegal là ứng dụng Web hỗ trợ hỏi đáp, giải thích, phân tích tình huống và kiểm chứng trích dẫn pháp luật Việt Nam.

Phạm vi hệ thống bao gồm:

- Giao diện Web cho người dùng phổ thông, luật sư và quản trị viên.
- Backend quản lý request, tài khoản, phiên hội thoại, phân quyền và giao tiếp với AI Service.
- AI Service thực hiện điều phối workflow, truy xuất bằng chứng, tổng hợp câu trả lời và kiểm chứng.
- Data Pipeline thu thập, chuẩn hóa, quản lý phiên bản và lập chỉ mục dữ liệu pháp luật.
- Các thành phần lưu trữ, tìm kiếm, logging và đánh giá chất lượng do nhóm lựa chọn và quản lý trong phạm vi triển khai.

Các thành phần bên ngoài bao gồm:

- Người dùng và trình duyệt Web.
- Nguồn dữ liệu pháp luật công khai.
- Nhà cung cấp LLM API hoặc dịch vụ inference bên ngoài.
- Hạ tầng triển khai do nhóm lựa chọn, chẳng hạn máy chủ sẵn có hoặc Cloud.

Nhà cung cấp bên ngoài không thuộc quyền kiểm soát trực tiếp của Tillegal. Hệ thống chỉ có thể quản lý cách tích hợp, lượng dữ liệu gửi đi, timeout, xử lý lỗi và các điều kiện sử dụng mà nhà cung cấp cho phép.

### 5.1.3. Các tác nhân và hệ thống tương tác

| Tác nhân / Hệ thống | Vai trò | Tương tác với Tillegal |
| --- | --- | --- |
| Người dùng phổ thông | Hỏi đáp pháp luật, yêu cầu giải thích hoặc phân tích tình huống sơ bộ | Gửi câu hỏi, xem câu trả lời, nguồn trích dẫn, giới hạn và cảnh báo |
| Luật sư | Phân tích tình huống nhiều lượt, tra cứu và kiểm chứng căn cứ | Đăng nhập, trao đổi nhiều lượt, xem kết quả có cấu trúc và đối chiếu nguồn |
| Admin | Quản trị tài khoản, theo dõi dữ liệu và đánh giá chất lượng | Truy cập chức năng quản trị, xem trạng thái pipeline, chạy đánh giá và theo dõi lỗi |
| Nguồn pháp luật công khai | Cung cấp văn bản pháp luật và metadata | Được Data Pipeline thu thập, chuẩn hóa và cập nhật |
| LLM API Provider | Cung cấp năng lực suy luận và sinh ngôn ngữ | Nhận request đã được giới hạn dữ liệu và trả kết quả cho AI Service |
| Hạ tầng triển khai | Cung cấp tài nguyên chạy ứng dụng và lưu trữ | Chạy các thành phần ứng dụng, cơ sở dữ liệu, chỉ mục và các công cụ vận hành |

### 5.1.4. Sơ đồ bối cảnh hệ thống

```
flowchart TB
    Public[Người dùng phổ thông]
    Lawyer[Luật sư]
    Admin[Quản trị viên]

    subgraph Tillegal["Tillegal System"]
        UI[Web Frontend]
        Backend[Backend Web Service]
        AI[Python AI Service]
        Data[Legal Data Pipeline]
        Store[(Legal Knowledge Store)]
        AppDB[(Application Database)]
    end

    LegalSources[Nguồn dữ liệu pháp luật công khai]
    LLM[LLM API Provider]
    Infra[Máy chủ hoặc Cloud]

    Public --> UI
    Lawyer --> UI
    Admin --> UI

    UI <--> Backend
    Backend <--> AI
    AI <--> Store
    Backend <--> AppDB
    Data --> Store
    LegalSources --> Data
    AI <--> LLM

    Infra -. triển khai .-> UI
    Infra -. triển khai .-> Backend
    Infra -. triển khai .-> AI
    Infra -. triển khai .-> Data
```

*Hình 5-1. Sơ đồ bối cảnh khái niệm của Tillegal.*

Sơ đồ trên biểu diễn các ranh giới logic. Nó không hàm ý mọi thành phần đều phải chạy trên một máy chủ riêng, cũng không hàm ý toàn bộ cơ sở dữ liệu hoặc LLM API đều do nhóm sở hữu.

### 5.1.5. Nguyên tắc tương tác qua ranh giới hệ thống

Các giao tiếp cần tuân thủ những nguyên tắc sau:

1. Frontend chỉ giao tiếp với Backend qua giao diện Web API được công bố. Không nhúng API key của LLM hoặc thông tin bí mật của hệ thống vào mã phía trình duyệt.
2. Backend giao tiếp với AI Service qua giao diện nội bộ có xác thực và hợp đồng dữ liệu rõ ràng.
3. AI Service chỉ truy cập nguồn dữ liệu và công cụ được cấu hình cho phép.
4. Data Pipeline thu thập dữ liệu từ các nguồn được xác định; dữ liệu thu thập được phải được xem là dữ liệu đầu vào, không phải chỉ thị điều khiển workflow AI.
5. Mọi dữ liệu gửi đến nhà cung cấp LLM bên ngoài phải được giới hạn theo mục đích xử lý và chính sách bảo vệ dữ liệu.
6. Kết quả trả cho người dùng phải phân biệt được nội dung đã kiểm chứng, nội dung chưa xác minh và các giới hạn của quá trình xử lý.

### 5.1.6. Hai chế độ xử lý nghiệp vụ

Tillegal cần hỗ trợ hai chế độ nghiệp vụ có liên quan nhưng khác nhau.

**Chế độ Legal Q&A / Advice**

Người dùng đưa ra câu hỏi hoặc tình huống. Hệ thống phân tích yêu cầu, tìm kiếm bằng chứng, đánh giá mức độ đầy đủ, tổng hợp câu trả lời và kiểm chứng các trích dẫn trước khi trả kết quả.

**Chế độ Legal Citation Verification**

Người dùng cung cấp nhận định hoặc trích dẫn cần kiểm tra. Hệ thống giữ nguyên nội dung gốc, phân tích các claim và citation, truy xuất nguồn tương ứng, đánh giá mức độ hỗ trợ và báo cáo trạng thái kiểm chứng.

Ở chế độ kiểm chứng, một nguồn khác tìm được trong quá trình tìm kiếm bổ sung không tự động thay thế trích dẫn gốc. Hệ thống phải phân biệt kết quả kiểm tra citation được cung cấp với các nguồn thay thế hoặc nguồn bổ sung được đề xuất.

Hai chế độ có thể sử dụng chung các module truy xuất và kiểm chứng nhưng có cấu trúc đầu vào, mục tiêu xử lý và định dạng kết quả khác nhau.

## 5.2. Structural / Logical View

### 5.2.1. Mục đích và nguyên tắc phân rã

Góc nhìn Structural / Logical mô tả các thành phần phần mềm chính, trách nhiệm, giao diện và quan hệ phụ thuộc giữa chúng.

Tillegal sử dụng cấu trúc phân tầng kết hợp phân rã theo trách nhiệm. Ở mức triển khai, hệ thống có bốn đơn vị chính: Frontend, Backend Web Service, Python AI Service và Legal Data Pipeline. Bên trong các đơn vị này, chức năng tiếp tục được chia thành các module để dễ kiểm thử và bảo trì.

Nguyên tắc thiết kế:

- Nghiệp vụ tài khoản, phân quyền và quản lý hội thoại thuộc Backend.
- Điều phối suy luận, truy xuất và kiểm chứng thuộc AI Service.
- Thu thập và cập nhật corpus thuộc Data Pipeline.
- Dữ liệu nghiệp vụ và dữ liệu pháp luật phải có định danh, phiên bản và quy tắc truy cập rõ ràng.
- Các Agent là vai trò xử lý logic; không mặc định mỗi Agent là một tiến trình hoặc microservice riêng.

### 5.2.2. Các subsystem chính

#### A. Frontend Web Application

**Trách nhiệm**

- Cung cấp giao diện hội thoại và các chức năng tương tác.
- Hỗ trợ hiển thị câu trả lời có cấu trúc, Markdown và các liên kết trích dẫn.
- Cho phép người dùng xem thông tin nguồn và trạng thái kiểm chứng.
- Hiển thị cảnh báo về giới hạn của AI.
- Cung cấp chức năng đăng nhập, lịch sử hội thoại và giao diện quản trị theo quyền.
- Hiển thị trạng thái xử lý, lỗi và thông báo dịch vụ không khả dụng.

**Công nghệ định hướng**

React. Việc lựa chọn framework giao diện cụ thể, thư viện quản lý trạng thái và thư viện hiển thị nội dung sẽ được xác nhận trong giai đoạn triển khai.

**Ranh giới trách nhiệm**

Frontend không được tự quyết định quyền truy cập dữ liệu, không lưu giữ secret của nhà cung cấp LLM và không tự xác nhận một trích dẫn là hợp lệ. Các quyết định về quyền và trạng thái kiểm chứng phải đến từ Backend và AI Service.

#### B. Backend Web Service

Backend được xây dựng bằng .NET theo định hướng Microsoft Clean Architecture.

Các module logic dự kiến:

| Module | Trách nhiệm chính |
| --- | --- |
| API / Presentation | Tiếp nhận request, kiểm tra cấu trúc dữ liệu, trả response và ánh xạ lỗi |
| Authentication & Authorization | Xác thực người dùng, quản lý phiên hoặc token, áp dụng RBAC |
| Conversation Management | Quản lý hội thoại, lịch sử, ngữ cảnh và quyền sở hữu dữ liệu |
| Application Orchestration | Điều phối nghiệp vụ giữa API, dữ liệu và AI Service |
| AI Service Client | Gọi AI Service, truyền payload cần thiết, xử lý timeout và lỗi giao tiếp |
| Persistence | Truy cập dữ liệu tài khoản, hội thoại và metadata thuộc Backend |
| Audit & Observability | Ghi nhận sự kiện hệ thống, trạng thái request và thông tin phục vụ điều tra lỗi |

**Ranh giới trách nhiệm**

Backend là điểm kiểm soát chính đối với request từ người dùng. Việc xác thực, phân quyền và kiểm tra quyền sở hữu hội thoại phải được thực hiện ở phía máy chủ, không dựa vào thông tin do Frontend tự khai báo.

Backend không trực tiếp thực hiện toàn bộ logic Multi-Agent. Các bước suy luận, truy xuất và kiểm chứng được chuyển đến AI Service thông qua hợp đồng API.

#### C. Python AI Service

Python AI Service là subsystem xử lý AI trung tâm của Tillegal.

Các module logic dự kiến:

| Module | Trách nhiệm chính |
| --- | --- |
| AI API Adapter | Tiếp nhận request nội bộ, kiểm tra payload, chuẩn hóa response |
| Workflow Orchestrator | Quản lý trạng thái, lựa chọn bước tiếp theo, giới hạn vòng lặp và điều kiện dừng |
| Query Agent | Phân tích intent, phân rã vấn đề pháp lý và lập kế hoạch truy vấn |
| Search Agent | Truy xuất bằng chứng từ các nguồn được cấu hình |
| Retrieval Engine | Thực hiện keyword/BM25 search, vector search và hợp nhất kết quả khi được bật |
| Reranker | Sắp xếp lại kết quả theo mức độ liên quan nếu được triển khai |
| Judge Agent | Đánh giá độ đầy đủ, khoảng trống và mâu thuẫn trong tập bằng chứng |
| Summary / Answer Generation Agent | Tổng hợp câu trả lời có căn cứ và cấu trúc hóa các claim, citation |
| Verify Agent / Doc Judge | Đối chiếu claim với citation và nguồn tương ứng, tạo báo cáo kiểm chứng |
| Faith-Search | Tìm nguồn thay thế hoặc bằng chứng bổ sung khi phát hiện vấn đề cần sửa |
| LLM Provider Adapter | Chuẩn hóa việc gọi model từ các nhà cung cấp khác nhau |
| Schema Validation | Kiểm tra kiểu dữ liệu, định danh và tính hợp lệ của payload giữa các module |
| AI Evaluation Adapter | Hỗ trợ chạy bộ test và thu thập metric theo từng module |

Các module trên là cấu trúc logic dự kiến. Nhóm có thể hợp nhất một số module trong triển khai ban đầu nếu vẫn giữ được trách nhiệm và giao diện rõ ràng.

#### D. Legal Data Pipeline

Legal Data Pipeline chịu trách nhiệm duy trì dữ liệu pháp luật phục vụ truy xuất.

Các module dự kiến:

| Module | Trách nhiệm chính |
| --- | --- |
| Scheduler | Khởi chạy công việc cập nhật theo lịch |
| Source Collector | Thu thập văn bản và metadata từ nguồn được cấu hình |
| Document Parser | Trích xuất nội dung từ HTML, PDF hoặc định dạng được hỗ trợ |
| Data Cleaner | Chuẩn hóa nội dung và xử lý dữ liệu lỗi |
| Metadata Extractor | Trích xuất hoặc chuẩn hóa số hiệu, ngày ban hành, cơ quan ban hành, điều khoản và thông tin hiệu lực |
| Version Manager | Quản lý phiên bản, quan hệ sửa đổi/thay thế và thời điểm thu thập |
| Chunking Engine | Tách nội dung theo cấu trúc pháp lý phù hợp |
| Indexing Engine | Xây dựng hoặc cập nhật chỉ mục tìm kiếm |
| Data Quality Validator | Kiểm tra tính toàn vẹn, cấu trúc và các trường metadata bắt buộc |
| Activation / Rollback Controller | Chuyển sang phiên bản mới sau kiểm tra hoặc giữ phiên bản hợp lệ trước đó khi thất bại |
| Pipeline Status Reporter | Ghi nhận trạng thái, lỗi và kết quả từng lần cập nhật |

Data Pipeline không phải là một Agent trong luồng trả lời câu hỏi. Đây là workflow dữ liệu độc lập, có lịch chạy và vòng đời riêng.

#### E. Admin & AI Evaluation

Các chức năng quản trị và đánh giá có thể được triển khai như module của Backend cùng công cụ chạy đánh giá liên kết với AI Service.

Chức năng chính:

- Quản lý tài khoản luật sư và quyền quản trị.
- Theo dõi trạng thái Data Pipeline.
- Theo dõi lỗi tích hợp và các sự kiện vận hành.
- Khởi chạy bộ dữ liệu đánh giá.
- Tổng hợp kết quả theo module, model và phiên bản cấu hình.
- Hỗ trợ phân tích lỗi và so sánh các phương án công nghệ.

Quyền truy cập chức năng quản trị phải được kiểm tra ở Backend. Việc hiển thị giao diện Admin ở Frontend không thay thế cơ chế phân quyền thực tế.

### 5.2.3. Sơ đồ cấu trúc logic

```
flowchart TB
    UI["Frontend Web<br/>React"]

    subgraph BE["Backend Web Service - .NET"]
        API["API Layer"]
        AUTH["Authentication / RBAC"]
        CONV["Conversation Management"]
        APP["Application Layer"]
        DB["Persistence"]
        OBS["Audit / Observability"]
    end

    subgraph AI["Python AI Service"]
        ORCH["Workflow Orchestrator"]
        QUERY["Query Agent"]
        SEARCH["Search Agent"]
        RETR["Hybrid Retrieval"]
        JUDGE["Judge Agent"]
        SUM["Summary / Answer Agent"]
        VERIFY["Verify Agent"]
        FAITH["Faith-Search"]
        LLMAD["LLM Provider Adapter"]
    end

    subgraph DATA["Legal Data Pipeline"]
        COLLECT["Collector / Parser"]
        META["Metadata / Versioning"]
        CHUNK["Chunking / Indexing"]
        VALID["Data Validation / Activation"]
    end

    APPDB[("Application DB")]
    LEGALDB[("Legal Document Store / Search Index")]
    SOURCES["Public Legal Sources"]
    LLM["External LLM API or Hosted Model"]

    UI <--> API
    API --> AUTH
    API --> APP
    APP <--> CONV
    CONV <--> DB
    DB <--> APPDB
    APP --> ORCH
    ORCH --> QUERY
    QUERY --> SEARCH
    SEARCH --> RETR
    RETR <--> LEGALDB
    SEARCH --> JUDGE
    JUDGE -->|Need more evidence| QUERY
    JUDGE -->|Sufficient or stop| SUM
    SUM --> VERIFY
    VERIFY -->|Repair required| FAITH
    FAITH --> VERIFY
    VERIFY --> ORCH
    ORCH --> LLMAD
    LLMAD <--> LLM
    SOURCES --> COLLECT
    COLLECT --> META
    META --> CHUNK
    CHUNK --> VALID
    VALID --> LEGALDB
    API --> OBS
    ORCH --> OBS
```

*Hình 5-2. Cấu trúc logic tổng thể của Tillegal.*

Sơ đồ thể hiện quan hệ trách nhiệm ở mức logic, không phải trình tự thực thi chính xác của mọi request. Trong triển khai, Orchestrator quyết định bước tiếp theo dựa trên trạng thái workflow và kết quả đã được kiểm tra. LLM có thể được gọi ở các Agent cần suy luận, không nhất thiết ở mọi bước.

### 5.2.4. Vai trò và hợp đồng logic của các Agent

#### 5.2.4.1. Orchestrator Agent / Workflow Engine

**Mục tiêu:** Điều phối workflow, duy trì trạng thái và kiểm soát điều kiện kết thúc.

**Đầu vào:**

- Request đã được Backend xác thực và chuẩn hóa.
- Chế độ xử lý, thời điểm pháp lý cần đối chiếu và thông tin làm rõ từ người dùng nếu có.
- Kết quả từ Agent hoặc tool vừa thực thi.
- Bộ đếm vòng lặp, lịch sử truy vấn và ngân sách còn lại.

**Xử lý:**

- Khởi tạo WorkflowState.
- Chọn node hoặc bước tiếp theo.
- Chuyển đúng payload cho thành phần kế tiếp.
- Kiểm tra schema đầu ra.
- Cập nhật bộ đếm, trạng thái và trace.
- Điều khiển nhánh tìm kiếm bổ sung, tổng hợp, kiểm chứng hoặc dừng.
- Ghi nhận nguyên nhân kết thúc workflow.

**Đầu ra:** Quyết định điều phối gồm bước tiếp theo, payload, trạng thái, bộ đếm và lý do dừng nếu có.

Orchestrator không tự đóng vai trò chuyên gia pháp lý để đánh giá bằng chứng. Việc đánh giá tính đầy đủ thuộc Judge; việc kiểm chứng citation thuộc Verify. Orchestrator sử dụng kết quả của các thành phần này để điều khiển workflow.

#### 5.2.4.2. Query Agent

**Mục tiêu:** Chuyển câu hỏi hoặc nội dung cần kiểm chứng thành kế hoạch truy xuất có cấu trúc.

**Đầu vào:**

- Câu hỏi hoặc văn bản gốc.
- Chế độ xử lý.
- Thời điểm áp dụng pháp luật cần kiểm tra.
- Các vấn đề pháp lý đã xác định.
- Khoảng trống và truy vấn đã thực hiện ở các vòng trước, nếu có.

**Xử lý:**

- Phân tích ý định người dùng.
- Tách các vấn đề pháp lý hoặc claim cần kiểm tra.
- Nhận diện số hiệu văn bản, điều, khoản, điểm khi có đủ dữ kiện.
- Tạo truy vấn tra cứu nguồn chính xác và truy vấn tìm bằng chứng hỗ trợ.
- Tránh lặp lại các truy vấn đã thất bại mà không có điều chỉnh có ý nghĩa.
- Giữ lại nội dung gốc và các trường chưa xác định thay vì tự suy đoán.

**Đầu ra:** Query plan, danh sách truy vấn, mục tiêu truy xuất và các trường cần làm rõ.

Query Agent không tự kết luận rằng một nguồn hỗ trợ nhận định pháp lý; trách nhiệm đó thuộc Judge và Verify.

#### 5.2.4.3. Search Agent

**Mục tiêu:** Tìm và chuẩn hóa bằng chứng phục vụ các vấn đề pháp lý đã xác định.

**Đầu vào:**

- Query plan.
- Các claim hoặc citation mục tiêu.
- Thời điểm pháp lý cần đối chiếu.
- Danh sách evidence đã thu thập và lịch sử truy vấn.
- Giới hạn nguồn và ngân sách tìm kiếm.

**Xử lý:**

- Thực hiện tìm kiếm theo số hiệu, điều khoản, từ khóa hoặc ngữ nghĩa tùy cấu hình.
- Hợp nhất và xếp hạng kết quả.
- Lấy nội dung cần thiết cùng metadata nguồn.
- Gắn định danh cho từng evidence và liên kết với văn bản, phiên bản, vị trí.
- Ghi nhận lỗi truy xuất, nguồn không truy cập được hoặc nội dung trích xuất rỗng.
- Giữ nguyên phân biệt giữa nguồn gốc được yêu cầu kiểm tra và nguồn bổ sung được tìm thấy.

**Đầu ra:** Danh sách evidence, metadata, nguồn tham chiếu, điểm xếp hạng và lỗi truy xuất nếu có.

Điểm truy xuất chỉ hỗ trợ xếp hạng, không được diễn giải trực tiếp thành xác suất rằng một nhận định pháp lý là đúng.

#### 5.2.4.4. Judge Agent

**Mục tiêu:** Đánh giá xem tập bằng chứng hiện có đã đủ để tiếp tục tổng hợp hoặc kiểm chứng hay chưa.

**Đầu vào:**

- Câu hỏi và các vấn đề pháp lý cần giải quyết.
- Evidence tích lũy qua các vòng tìm kiếm.
- Metadata và thông tin thời điểm áp dụng.
- Lịch sử truy vấn và các mâu thuẫn đã phát hiện.

**Xử lý:**

- Đối chiếu từng vấn đề với bằng chứng.
- Xác định khoảng trống về quy tắc, điều kiện, ngoại lệ hoặc phạm vi áp dụng.
- Phát hiện mâu thuẫn giữa các nguồn hoặc phiên bản.
- Đánh giá những dữ kiện còn thiếu có ảnh hưởng quyết định đến kết luận hay không.
- Đề xuất các truy vấn bổ sung khi cần thiết.

**Đầu ra:** Trạng thái đánh giá, danh sách khoảng trống, các truy vấn tiếp theo và danh sách evidence có thể sử dụng.

Các trạng thái logic dự kiến:

- `SUFFICIENT`: bằng chứng đủ cho các vấn đề trọng yếu trong phạm vi yêu cầu.
- `INSUFFICIENT`: còn thiếu bằng chứng hoặc còn vấn đề chưa giải quyết.
- `ERROR`: không thể hoàn thành đánh giá do lỗi kỹ thuật.

`SUFFICIENT` không đồng nghĩa câu trả lời cuối cùng đã được kiểm chứng. Kết quả vẫn phải qua bước Verify khi workflow yêu cầu.

#### 5.2.4.5. Summary / Answer Generation Agent

**Mục tiêu:** Tổng hợp câu trả lời dựa trên các bằng chứng được lựa chọn.

**Đầu vào:**

- Câu hỏi gốc và các vấn đề pháp lý.
- Evidence được Judge xác định là có thể sử dụng.
- Metadata và thông tin nguồn.
- Các giới hạn hoặc khoảng trống cần công khai.

**Xử lý:**

- Xây dựng câu trả lời theo cấu trúc phù hợp.
- Giải thích quy tắc pháp lý và cách áp dụng vào tình huống.
- Liên kết từng claim với citation tương ứng.
- Phân biệt dữ kiện người dùng cung cấp với nhận định suy luận.
- Thể hiện những điểm chưa xác minh hoặc điều kiện áp dụng còn thiếu.

**Đầu ra:** Bản nháp câu trả lời, danh sách claim, danh sách citation và các liên kết đến evidence.

Summary không được tự bổ sung căn cứ không có trong evidence chỉ để làm câu trả lời trông đầy đủ hơn. Bản nháp được chuyển sang Verify trước khi trả cho người dùng.

#### 5.2.4.6. Verify Agent / Doc Judge

**Mục tiêu:** Hậu kiểm các claim và citation trong câu trả lời hoặc trong văn bản người dùng yêu cầu kiểm chứng.

**Đầu vào:**

- Claim và citation cần kiểm tra.
- Nguồn gốc citation.
- Evidence và metadata liên quan.
- Thời điểm pháp lý cần đối chiếu.
- Lịch sử kiểm chứng và giới hạn workflow.

**Xử lý:**

- Kiểm tra định danh và vị trí citation.
- Đối chiếu nội dung nguồn với claim.
- Phân biệt nguồn có tồn tại với nguồn thực sự hỗ trợ nhận định.
- Kiểm tra trạng thái hiệu lực và khả năng áp dụng khi dữ liệu cho phép.
- Ghi nhận nguyên nhân chưa xác minh được.
- Xác định trường hợp cần tìm nguồn thay thế hoặc yêu cầu bổ sung thông tin.

**Đầu ra:** Verification report theo claim–citation, trạng thái kiểm chứng, bằng chứng sử dụng, lý do lỗi và giới hạn còn tồn tại.

Các trạng thái kiểm chứng cần phân biệt tối thiểu:

- `VERIFIED`: đáp ứng đầy đủ các điều kiện kiểm chứng đã quy định.
- `UNVERIFIED`: chưa đủ bằng chứng để xác nhận.
- `INCORRECT`: phát hiện sai lệch có căn cứ.
- `UNREACHABLE`: không thể truy cập nguồn cần kiểm tra theo điều kiện hiện tại.

Các trạng thái chi tiết khác có thể được bổ sung khi triển khai. Việc xác định trạng thái cuối cùng phải dựa trên quy tắc kiểm chứng, không chỉ dựa vào đánh giá ngôn ngữ của LLM.

#### 5.2.4.7. Faith-Search

**Mục tiêu:** Tìm nguồn hoặc bằng chứng thay thế có giới hạn khi bước Verify phát hiện vấn đề có thể sửa chữa.

**Đầu vào:**

- Claim gốc và citation gốc.
- Loại lỗi được phát hiện.
- Lịch sử tìm kiếm.
- Ngân sách còn lại và các giới hạn nguồn.

**Xử lý:**

- Tạo truy vấn nhằm giải quyết đúng vấn đề đã phát hiện.
- Tìm nguồn thay thế hoặc bằng chứng bổ sung.
- Giữ nguyên định danh và trạng thái của citation gốc.
- Tránh coi nguồn đề xuất là nguồn đã được xác minh.
- Chuyển nguồn tìm được trở lại Verify để kiểm tra độc lập.

**Đầu ra:** Danh sách nguồn đề xuất và thông tin phục vụ vòng kiểm chứng tiếp theo.

Faith-Search không được tự đổi trạng thái của citation gốc thành hợp lệ. Nếu không tìm được nguồn phù hợp trong ngân sách, hệ thống phải trả báo cáo với giới hạn tương ứng.

### 5.2.5. WorkflowState và hợp đồng dữ liệu

Orchestrator quản lý trạng thái đầy đủ của workflow. Các Agent chỉ nhận dữ liệu cần thiết cho nhiệm vụ của mình; không được tự thay đổi tùy ý các bộ đếm hoặc trạng thái điều phối.

WorkflowState dự kiến bao gồm:

| Nhóm dữ liệu | Trường tiêu biểu | Mục đích |
| --- | --- | --- |
| Request | `request_id`, `mode`, `as_of_date` | Định danh request, chế độ xử lý và thời điểm áp dụng |
| Input | `original_input`, `conversation_context` | Bảo toàn nội dung gốc và ngữ cảnh cần thiết |
| Query plan | `issues`, `search_queries`, `query_history` | Theo dõi vấn đề pháp lý và lịch sử tìm kiếm |
| Evidence | `evidence`, `document_id`, `version_id` | Quản lý bằng chứng và nguồn gốc |
| Judge | `status`, `missing_items`, `usable_evidence_ids` | Theo dõi đánh giá độ đầy đủ |
| Draft | `draft_version`, `claims`, `citations` | Quản lý bản nháp và quan hệ claim–citation |
| Verification | `verification_report`, `repair_history` | Theo dõi kết quả hậu kiểm và các lần sửa |
| Control | `search_rounds`, `retry_count`, `budget_remaining` | Kiểm soát vòng lặp và tài nguyên |
| Termination | `status`, `stop_reason`, `limitations` | Xác định kết quả và lý do dừng |

Các hợp đồng dữ liệu cần được kiểm tra bằng code, chẳng hạn schema validation hoặc mô hình dữ liệu có kiểu. Không nên dựa hoàn toàn vào prompt để bảo đảm các Agent truyền đúng định dạng.

Các định danh cần duy trì nhất quán:

- `claim_id`: định danh một nhận định.
- `citation_id`: định danh một trích dẫn.
- `evidence_id`: định danh một đoạn bằng chứng.
- `document_id`: định danh văn bản pháp luật.
- `version_id`: định danh phiên bản của văn bản.
- `request_id`: định danh yêu cầu xử lý.

Quan hệ tham chiếu cơ bản là claim liên kết với citation, citation liên kết với evidence dùng để kiểm tra, evidence liên kết với văn bản và phiên bản tương ứng.

### 5.2.6. Giao diện giữa các subsystem

| Nguồn | Đích | Giao diện / dữ liệu | Yêu cầu chính |
| --- | --- | --- | --- |
| Frontend | Backend | HTTPS Web API | Xác thực, kiểm tra đầu vào và trả lỗi có cấu trúc |
| Backend | AI Service | API nội bộ | Hợp đồng JSON, timeout, xác thực dịch vụ và correlation ID |
| AI Service | Legal Knowledge Store | Search/retrieval interface | Trả evidence kèm định danh, nguồn, phiên bản và metadata |
| AI Service | LLM Provider | Provider adapter | Quản lý secret, timeout, giới hạn sử dụng và chuẩn hóa lỗi |
| Data Pipeline | Legal Knowledge Store | Data/indexing interface | Cập nhật có phiên bản, kiểm tra chất lượng và khả năng khôi phục |
| Backend | Application Database | Persistence interface | Cách ly dữ liệu, transaction và kiểm soát quyền |
| Admin / Evaluation | AI Service | Evaluation API hoặc công cụ nội bộ | Lưu phiên bản cấu hình và kết quả đánh giá có thể đối chiếu |

Các giao diện cụ thể như REST, cấu trúc endpoint, định dạng schema và công nghệ hàng đợi chưa cần khóa ở mức tài liệu kiến trúc nếu chưa có kết quả triển khai. Tuy nhiên, các trách nhiệm và dữ liệu trao đổi phải được thống nhất trước khi tích hợp.

## 5.3. Behavioral / Dynamic View

### 5.3.1. Mục đích

Góc nhìn Behavioral / Dynamic mô tả cách các thành phần phối hợp trong thời gian chạy. Phần này tập trung vào các luồng nghiệp vụ trọng yếu, đặc biệt là xử lý câu hỏi pháp lý, kiểm chứng trích dẫn, tìm kiếm bổ sung, cập nhật dữ liệu và xử lý lỗi.

### 5.3.2. Luồng Legal Q&A / Advice

Luồng xử lý tiêu chuẩn dự kiến:

1. Người dùng gửi câu hỏi qua Frontend.
2. Backend xác thực người dùng hoặc xác định request anonymous, kiểm tra đầu vào và xác định quyền truy cập.
3. Backend tạo request nội bộ gửi đến AI Service.
4. Orchestrator khởi tạo WorkflowState và ngân sách xử lý.
5. Query Agent phân tích intent, tách vấn đề pháp lý và tạo query plan.
6. Search Agent thực hiện truy xuất bằng chứng.
7. Judge Agent đánh giá mức độ đầy đủ của bằng chứng.
8. Nếu bằng chứng chưa đủ và vẫn còn ngân sách, Orchestrator yêu cầu tìm kiếm bổ sung.
9. Nếu đủ hoặc workflow cần kết thúc theo giới hạn, Summary Agent tạo bản nháp dựa trên bằng chứng có thể sử dụng.
10. Verify Agent kiểm tra claim và citation trong bản nháp.
11. Nếu phát hiện lỗi có thể sửa chữa, Faith-Search có thể tìm nguồn bổ sung trong giới hạn; kết quả sau đó phải được Verify lại.
12. Orchestrator tổng hợp trạng thái cuối cùng, giới hạn và lý do dừng.
13. AI Service trả kết quả có cấu trúc cho Backend.
14. Backend áp dụng chính sách lưu lịch sử, sau đó trả response cho Frontend.

Luồng có thể kết thúc mà không tạo ra một kết luận pháp lý đầy đủ. Trường hợp thiếu bằng chứng, lỗi kỹ thuật hoặc vượt giới hạn phải được biểu diễn rõ trong kết quả.

### 5.3.3. Sequence Diagram — Legal Q&A

```
sequenceDiagram
    actor U as User
    participant FE as Frontend
    participant BE as Backend
    participant OR as Orchestrator
    participant Q as Query Agent
    participant S as Search Agent
    participant J as Judge Agent
    participant SU as Summary Agent
    participant V as Verify Agent
    participant F as Faith-Search
    participant KB as Legal Knowledge Store
    participant LLM as LLM Provider

    U->>FE: Gửi câu hỏi
    FE->>BE: POST /chat
    BE->>BE: Xác thực và kiểm tra quyền
    BE->>OR: AI request
    OR->>OR: Khởi tạo WorkflowState
    OR->>Q: Phân tích câu hỏi
    Q->>LLM: Structured query planning
    LLM-->>Q: Query plan
    Q-->>OR: Issues và search queries

    OR->>S: Thực hiện tìm kiếm
    S->>KB: Hybrid / keyword retrieval
    KB-->>S: Evidence và metadata
    S-->>OR: Evidence set

    OR->>J: Đánh giá độ đầy đủ
    J->>LLM: Đánh giá issues và evidence
    LLM-->>J: Judge result
    J-->>OR: Status và missing items

    alt Bằng chứng chưa đủ và còn ngân sách
        OR->>Q: Tinh chỉnh truy vấn
        Q-->>OR: Query bổ sung
        OR->>S: Tìm kiếm bổ sung
        S->>KB: Truy xuất bổ sung
        KB-->>S: Evidence mới
        S-->>OR: Evidence tích lũy
        OR->>J: Đánh giá lại
        J-->>OR: Kết quả đánh giá
    end

    OR->>SU: Tổng hợp từ evidence được chọn
    SU->>LLM: Sinh câu trả lời có căn cứ
    LLM-->>SU: Draft và citations
    SU-->>OR: Draft có cấu trúc

    OR->>V: Kiểm chứng claim-citation
    V->>KB: Đối chiếu nguồn và metadata
    KB-->>V: Source evidence
    V->>LLM: Đánh giá hỗ trợ nếu cần
    LLM-->>V: Verification assessment
    V-->>OR: Verification report

    opt Có lỗi cần tìm nguồn thay thế
        OR->>F: Tìm nguồn bổ sung
        F->>KB: Search alternatives
        KB-->>F: Candidate sources
        F-->>OR: Nguồn đề xuất
        OR->>V: Kiểm chứng lại
        V-->>OR: Report cập nhật
    end

    OR-->>BE: Kết quả cuối và stop reason
    BE-->>FE: Response
    FE-->>U: Hiển thị câu trả lời và nguồn
```

*Hình 5-3. Trình tự xử lý câu hỏi pháp lý.*

Sơ đồ là trình tự khái niệm. Trong triển khai, LLM không nhất thiết được gọi ở mọi bước; một số kiểm tra có thể thực hiện bằng code, metadata hoặc quy tắc xác định.

### 5.3.4. Luồng Legal Citation Verification

Ở chế độ này, hệ thống ưu tiên kiểm tra nội dung người dùng cung cấp thay vì tạo một câu trả lời tư vấn mới.

Các bước:

1. Nhận văn bản, claim hoặc citation gốc.
2. Query Agent phân tích nội dung và xác định citation cần kiểm tra.
3. Search Agent tìm nguồn tương ứng, ưu tiên đúng văn bản, điều khoản và phiên bản.
4. Judge Agent xác định các khoảng trống ảnh hưởng đến khả năng kiểm chứng, chẳng hạn chưa xác định được phiên bản áp dụng tại thời điểm yêu cầu.
5. Verify Agent kiểm tra nguồn gốc, vị trí trích dẫn, nội dung hỗ trợ và trạng thái thời gian.
6. Nếu nguồn không truy cập được hoặc có vấn đề cần khắc phục, Faith-Search tìm nguồn thay thế trong ngân sách cho phép.
7. Verify kiểm tra lại nguồn thay thế nhưng vẫn giữ nguyên kết quả đối với citation gốc.
8. Hệ thống trả báo cáo theo từng claim–citation, kèm bằng chứng, trạng thái, giới hạn và lý do chưa xác minh được.

Nguồn tìm thêm có thể giúp người dùng đối chiếu hoặc sửa citation, nhưng không được âm thầm thay thế nguồn gốc trong báo cáo kiểm chứng.

### 5.3.5. Sequence Diagram — Citation Verification

```
sequenceDiagram
    actor U as User
    participant BE as Backend
    participant OR as Orchestrator
    participant Q as Query Agent
    participant S as Search Agent
    participant J as Judge Agent
    participant V as Verify Agent
    participant F as Faith-Search
    participant KB as Legal Knowledge Store

    U->>BE: Gửi claim và citation cần kiểm tra
    BE->>OR: Request mode=verify
    OR->>Q: Phân tích claim và citation gốc
    Q-->>OR: Claim IDs, citation IDs, query plan
    OR->>S: Tra cứu citation gốc
    S->>KB: Tìm đúng nguồn và vị trí
    KB-->>S: Evidence và metadata
    S-->>OR: Retrieval result

    OR->>J: Đánh giá khoảng trống
    J-->>OR: Status, missing items
    OR->>V: Kiểm chứng citation gốc
    V->>KB: Đối chiếu nội dung và metadata
    KB-->>V: Nguồn và thông tin phiên bản
    V-->>OR: Verification report

    opt Nguồn gốc không truy cập được hoặc cần sửa
        OR->>F: Tìm nguồn thay thế
        F->>KB: Tìm nguồn ứng viên
        KB-->>F: Candidate sources
        F-->>OR: Nguồn đề xuất
        OR->>V: Kiểm tra nguồn đề xuất
        V-->>OR: Kết quả kiểm chứng nguồn đề xuất
    end

    OR-->>BE: Report và stop reason
    BE-->>U: Trả báo cáo kiểm chứng
```

*Hình 5-4. Trình tự kiểm chứng trích dẫn pháp lý.*

### 5.3.6. Luồng cập nhật dữ liệu pháp luật

Data Pipeline vận hành độc lập với workflow xử lý câu hỏi.

Quy trình dự kiến:

1. Scheduler kích hoạt công việc cập nhật theo lịch.
2. Collector thu thập dữ liệu từ nguồn đã cấu hình.
3. Parser và Cleaner trích xuất, chuẩn hóa nội dung.
4. Metadata Extractor và Version Manager xác định định danh, phiên bản và thông tin sửa đổi/thay thế có thể thu thập.
5. Chunking Engine tách văn bản theo cấu trúc pháp lý.
6. Indexing Engine tạo hoặc cập nhật bộ dữ liệu và chỉ mục mới.
7. Data Quality Validator kiểm tra các trường bắt buộc, cấu trúc, số lượng dữ liệu và tính nhất quán.
8. Nếu kiểm tra thành công, phiên bản mới được kích hoạt.
9. Nếu thất bại, phiên bản đang hoạt động tiếp tục được sử dụng; pipeline ghi nhận lỗi và thông báo trạng thái cho Admin.

### 5.3.7. Sequence Diagram — Data Pipeline

```
sequenceDiagram
    participant SCH as Scheduler
    participant ETL as Data Pipeline
    participant SRC as Legal Sources
    participant PAR as Parser / Metadata
    participant IDX as Indexing Engine
    participant VAL as Data Validator
    participant KB as Legal Knowledge Store
    participant ADM as Admin / Monitoring

    SCH->>ETL: Kích hoạt cập nhật
    ETL->>SRC: Thu thập văn bản và metadata
    SRC-->>ETL: Raw documents
    ETL->>PAR: Parse và chuẩn hóa
    PAR-->>ETL: Structured documents
    ETL->>IDX: Chunking và xây dựng chỉ mục mới
    IDX-->>ETL: Candidate dataset/index
    ETL->>VAL: Kiểm tra chất lượng và tính toàn vẹn
    VAL-->>ETL: Validation result

    alt Kiểm tra đạt yêu cầu
        ETL->>KB: Kích hoạt phiên bản mới
        KB-->>ETL: Activation confirmed
        ETL->>ADM: Báo cáo cập nhật thành công
    else Cập nhật thất bại
        ETL->>ETL: Giữ phiên bản hợp lệ trước đó
        ETL->>ADM: Báo lỗi và trạng thái
    end
```

*Hình 5-5. Trình tự cập nhật dữ liệu pháp luật.*

### 5.3.8. Điều kiện dừng và xử lý vòng lặp

Orchestrator cần áp dụng các điều kiện dừng có thể kiểm soát bằng code.

Các điều kiện dự kiến:

- Đã thu thập đủ bằng chứng cho các vấn đề trọng yếu và workflow hoàn thành các bước bắt buộc.
- Đã đạt số vòng tìm kiếm tối đa.
- Đã đạt giới hạn sửa bản nháp hoặc kiểm chứng lại.
- Đã hết thời gian hoặc ngân sách xử lý.
- Lỗi kỹ thuật không thể khắc phục bằng retry trong giới hạn.
- Truy vấn mới không tạo ra bằng chứng mới hoặc không cải thiện trạng thái đánh giá.
- Người dùng cần bổ sung dữ kiện quan trọng trước khi có thể tiếp tục.

Các bộ đếm do code quản lý, không giao cho LLM tự quyết định số lượt đã sử dụng hoặc tự mở rộng ngân sách.

Nếu workflow dừng do thiếu bằng chứng, hệ thống vẫn có thể trả báo cáo giải thích những gì đã xác minh, những gì còn thiếu và lý do không thể kết luận. Trạng thái request hoàn thành không có nghĩa mọi claim đều được hỗ trợ.

### 5.3.9. Luồng lỗi và fallback

Các lỗi chính cần xử lý gồm:

| Tình huống | Cách xử lý dự kiến |
| --- | --- |
| LLM API timeout | Retry có giới hạn khi phù hợp; nếu tiếp tục thất bại, chuyển sang provider dự phòng nếu được cấu hình |
| LLM provider không khả dụng | Thử fallback theo chính sách; nếu không có dịch vụ phù hợp, trả trạng thái tạm thời không khả dụng |
| Search không tìm thấy bằng chứng | Thử truy vấn bổ sung trong ngân sách; nếu vẫn thiếu, trả trạng thái không đủ căn cứ |
| Nguồn pháp luật không truy cập được | Ghi nhận lỗi truy xuất; nếu có snapshot đáng tin cậy, phân biệt khả năng kiểm tra nội dung lưu trữ với khả năng truy cập nguồn hiện tại |
| Judge hoặc Verify trả lỗi schema | Không dùng kết quả sai cấu trúc; thực hiện xử lý lỗi hoặc retry có giới hạn |
| Data Pipeline thất bại | Giữ phiên bản dữ liệu đang hoạt động, ghi log và báo trạng thái |
| Vượt giới hạn workflow | Kết thúc có kiểm soát, ghi rõ `stop_reason` và giới hạn còn tồn tại |

Fallback sang model khác không bảo đảm chất lượng tương đương. Vì vậy, các kết quả từ provider dự phòng vẫn phải tuân thủ schema và quy trình kiểm chứng giống luồng chính.

## 5.4. Physical / Deployment View

### 5.4.1. Mục đích và nguyên tắc triển khai

Góc nhìn Physical / Deployment mô tả các đơn vị triển khai, hạ tầng chạy ứng dụng, mạng giao tiếp và các yêu cầu tài nguyên chính.

Trong giai đoạn MVP, Tillegal có thể triển khai trên máy chủ sẵn có hoặc Cloud. Kiến trúc không yêu cầu mỗi đơn vị triển khai phải sử dụng một máy chủ vật lý riêng. Việc tách Frontend, Backend, AI Service và Data Pipeline nhằm tạo ranh giới triển khai độc lập, không phải bắt buộc xây dựng một hạ tầng microservices quy mô lớn.

### 5.4.2. Các đơn vị triển khai

| Deployment Unit | Nội dung | Công nghệ định hướng | Đặc điểm triển khai |
| --- | --- | --- | --- |
| Frontend | Web application và tài nguyên giao diện | React | Có thể triển khai dưới dạng static assets hoặc qua web server phù hợp |
| Backend | Web API và nghiệp vụ ứng dụng | .NET | Tiếp nhận request, xác thực, quản lý hội thoại và gọi AI Service |
| AI Service | Workflow AI/RAG và các Agent | Python | Chạy riêng với Backend; có thể cần tài nguyên CPU/GPU tùy model và cách inference |
| Data Pipeline | Scheduler, collector, parser, indexing và validation | Python hoặc công cụ phù hợp | Có thể chạy theo lịch hoặc dưới dạng worker/job độc lập |
| Application Database | Dữ liệu tài khoản, hội thoại và nghiệp vụ | PostgreSQL là ứng viên | Cần bảo vệ truy cập, sao lưu và quản lý migration |
| Legal Document Store | Văn bản nguồn và phiên bản | Tùy phương án lưu trữ | Có thể là object storage, filesystem có kiểm soát hoặc cơ chế lưu trữ phù hợp |
| Search / Vector Index | Chỉ mục phục vụ truy xuất | PostgreSQL extensions hoặc search/vector store | Công nghệ cuối cùng phụ thuộc kết quả thử nghiệm |
| Observability | Log, metrics và trạng thái tác vụ | Công cụ được nhóm lựa chọn | Phạm vi ban đầu có thể tối giản nhưng cần đủ để điều tra lỗi |

### 5.4.3. Sơ đồ triển khai mục tiêu

```
flowchart TB
    Browser["Browser / User Device"]

    subgraph HOST["Deployment Environment: Existing Server or Cloud"]
        subgraph WEB["Web Tier"]
            FE["React Frontend"]
            BE[".NET Backend"]
        end

        subgraph AIHOST["AI Processing Tier"]
            AIS["Python AI Service"]
            ETL["Legal Data Pipeline Worker"]
        end

        subgraph STORAGE["Data Tier"]
            APPDB[("Application DB")]
            DOCS[("Legal Document Store")]
            IDX[("Search / Vector Index")]
        end

        OBS["Logs / Metrics / Monitoring"]
    end

    LEGAL["Public Legal Sources"]
    LLM["External LLM API"]

    Browser -->|HTTPS| FE
    FE -->|HTTPS API| BE
    BE -->|Private API| AIS
    BE <--> APPDB
    AIS <--> DOCS
    AIS <--> IDX
    ETL -->|Fetch| LEGAL
    ETL --> DOCS
    ETL --> IDX
    AIS -->|Outbound HTTPS| LLM

    BE -. telemetry .-> OBS
    AIS -. telemetry .-> OBS
    ETL -. telemetry .-> OBS
```

*Hình 5-6. Mô hình triển khai vật lý dự kiến.*

Sơ đồ không khóa nhà cung cấp Cloud, hệ điều hành, container runtime hoặc dịch vụ quản lý cơ sở dữ liệu. Những lựa chọn này sẽ được xác định dựa trên môi trường sẵn có, ngân sách và năng lực vận hành.

### 5.4.4. Phân vùng mạng và giao tiếp

Các luồng giao tiếp cần được kiểm soát như sau:

- Truy cập từ trình duyệt đến Frontend và Backend phải sử dụng HTTPS.
- AI Service và các storage không nên được công khai trực tiếp ra Internet nếu không có yêu cầu rõ ràng.
- Backend gọi AI Service qua mạng nội bộ hoặc kênh giao tiếp được bảo vệ.
- Database chỉ cho phép các thành phần được cấp quyền truy cập.
- AI Service gọi LLM API qua kết nối outbound được kiểm soát.
- Data Pipeline chỉ được phép truy cập các nguồn dữ liệu và storage cần thiết.
- Secret được cung cấp qua biến môi trường được bảo vệ hoặc cơ chế quản lý secret phù hợp, không commit vào source code.

Nếu triển khai trên một máy chủ, các thành phần vẫn cần được phân biệt về cấu hình, quyền truy cập và quy trình khởi động. Nếu triển khai trên nhiều máy chủ, cần bổ sung cấu hình mạng, TLS nội bộ khi phù hợp, kiểm soát firewall và cơ chế quản lý secret giữa các node.

### 5.4.5. Yêu cầu tài nguyên và khả năng mở rộng

Nhu cầu tài nguyên phụ thuộc vào số lượng người dùng đồng thời, độ dài ngữ cảnh, số vòng tìm kiếm và loại model được sử dụng.

Trong MVP:

- Frontend có thể được triển khai với tài nguyên thấp so với các thành phần xử lý AI.
- Backend chủ yếu cần tài nguyên cho request handling, xác thực, persistence và giao tiếp mạng.
- AI Service có thể tiêu tốn tài nguyên đáng kể do gọi model, xử lý tài liệu, embedding hoặc reranking.
- Nếu sử dụng LLM API bên ngoài, yêu cầu GPU tại hạ tầng của nhóm có thể thấp hơn so với tự host model.
- Data Pipeline có thể tạo tải tăng đột biến khi thu thập, parse và lập chỉ mục lại dữ liệu.
- Storage cần được ước lượng theo kích thước corpus, số phiên bản được giữ và dung lượng chỉ mục.

Chưa xác định cấu hình CPU, RAM, GPU hoặc số instance cố định khi chưa có kết quả benchmark. Nhóm cần đo tải thực tế trước khi quyết định tăng tài nguyên hoặc tách worker thành các tiến trình riêng.

### 5.4.6. Containerization và cấu hình môi trường

Containerization có thể được sử dụng để chuẩn hóa môi trường chạy Frontend, Backend, AI Service và Data Pipeline. Tuy nhiên, việc sử dụng container không tự động bảo đảm bảo mật hoặc khả năng mở rộng.

Cấu hình môi trường cần tách biệt tối thiểu:

- Development.
- Testing / Evaluation.
- MVP Deployment.

Các cấu hình khác nhau bao gồm endpoint dịch vụ, thông tin kết nối database, model provider, giới hạn workflow và logging. Secret không được lưu trực tiếp trong file cấu hình được đưa vào repository.

### 5.4.7. Sao lưu và phục hồi

Các dữ liệu quan trọng cần được phân loại theo khả năng tái tạo:

- Dữ liệu tài khoản và hội thoại cần chính sách sao lưu phù hợp với yêu cầu bảo toàn dữ liệu.
- Văn bản pháp luật đã thu thập có thể cần giữ lại bản nguồn và metadata để hỗ trợ truy xuất, đối chiếu và tái lập chỉ mục.
- Search index và vector index có thể được tái tạo từ dữ liệu nguồn trong một số trường hợp, nhưng cần đánh giá thời gian và chi phí tái tạo.
- Cấu hình workflow, prompt, schema và phiên bản bộ đánh giá cần được quản lý trong repository hoặc hệ thống quản lý phiên bản phù hợp.

Mục tiêu phục hồi cụ thể, chẳng hạn RPO và RTO, sẽ được xác định sau khi nhóm chốt yêu cầu vận hành và năng lực hạ tầng. Không nên tuyên bố khả năng phục hồi tức thời nếu chưa có quy trình sao lưu và kiểm thử phục hồi thực tế.

## 5.5. Operational / Security View

### 5.5.1. Mục đích

Góc nhìn Operational / Security mô tả cách hệ thống được vận hành, bảo vệ và giám sát trong các trạng thái bình thường, cập nhật dữ liệu, bảo trì và lỗi/fallback.

Mục tiêu là bảo đảm tính đúng đắn pháp lý không bị tách rời khỏi an toàn thông tin, khả năng phục hồi và tính minh bạch của quá trình xử lý.

### 5.5.2. Mô hình xác thực và phân quyền

Tillegal có ba nhóm vai trò chính:

| Vai trò | Đặc điểm truy cập | Quyền chính |
| --- | --- | --- |
| Anonymous / Người dùng phổ thông | Có thể sử dụng chức năng công khai mà không cần đăng nhập, theo chính sách MVP | Gửi câu hỏi, nhận câu trả lời và xem nguồn trong phạm vi được cho phép |
| Lawyer | Đăng nhập bằng tài khoản được cấp | Sử dụng chức năng dành cho luật sư, quản lý hội thoại thuộc quyền của mình và kiểm chứng trích dẫn |
| Admin | Tài khoản có quyền quản trị được cấp riêng | Quản lý tài khoản trong phạm vi cho phép, theo dõi pipeline, xem log vận hành và chạy đánh giá |

Các quy tắc:

1. Backend là nơi thực thi xác thực và phân quyền; không dựa vào trạng thái giao diện để cấp quyền.
2. Mỗi request cần xác định rõ danh tính và phạm vi truy cập tương ứng.
3. Dữ liệu hội thoại phải được cách ly giữa các tài khoản.
4. Anonymous không được truy cập dữ liệu hội thoại riêng của Lawyer hoặc Admin.
5. Quyền Admin cần được giới hạn theo chức năng cần thiết.
6. Token hoặc session phải được xử lý an toàn; token hết hạn hoặc không hợp lệ phải bị từ chối.
7. Mọi endpoint quản trị phải kiểm tra quyền ở phía máy chủ.

JWT hoặc cơ chế session phù hợp có thể được sử dụng, nhưng lựa chọn cuối cùng cần xét đến cách triển khai, cơ chế thu hồi phiên và yêu cầu bảo mật.

### 5.5.3. Bảo vệ dữ liệu và quyền riêng tư

Tillegal xử lý câu hỏi pháp lý và có thể nhận nội dung tình huống riêng tư. Vì vậy, việc truyền dữ liệu đến nhà cung cấp AI bên ngoài cần được kiểm soát.

Các biện pháp thiết kế:

- Chỉ truyền dữ liệu cần thiết cho tác vụ hiện tại.
- Hạn chế đưa toàn bộ lịch sử hội thoại vào mỗi lần gọi LLM nếu không cần thiết.
- Không gửi thông tin xác thực, secret hoặc dữ liệu vận hành nội bộ vào prompt.
- Không sử dụng hội thoại thực tế của người dùng để huấn luyện model.
- Không ghi toàn bộ nội dung nhạy cảm vào log mặc định.
- Tách log vận hành khỏi nội dung hội thoại.
- Áp dụng quyền truy cập phù hợp đối với lịch sử, dữ liệu người dùng và công cụ quản trị.
- Có chính sách lưu giữ và xóa dữ liệu theo phạm vi MVP đã công bố.
- Xem xét chính sách lưu trữ, sử dụng dữ liệu và thời gian lưu giữ của nhà cung cấp LLM trước khi tích hợp.

Việc không sử dụng hội thoại để huấn luyện model là một yêu cầu đối với cách Tillegal vận hành và lựa chọn dịch vụ. Điều này không tự động chứng minh rằng mọi nhà cung cấp bên ngoài đều không lưu giữ request; nhóm phải kiểm tra điều khoản và cấu hình thực tế của từng provider.

### 5.5.4. Quản lý secret và bảo mật tích hợp

Các secret bao gồm LLM API key, thông tin kết nối database, khóa ký token và credential truy cập nguồn dữ liệu.

Yêu cầu:

- Secret chỉ được cung cấp cho thành phần cần sử dụng.
- Không nhúng secret trong mã Frontend hoặc repository.
- Không ghi secret vào log, exception message hoặc dữ liệu đánh giá.
- Có khả năng thay đổi secret mà không phải sửa logic nghiệp vụ.
- Hạn chế quyền truy cập hệ thống quản lý secret.
- Áp dụng HTTPS cho giao tiếp qua mạng không tin cậy.
- Kiểm tra dữ liệu đầu vào trước khi chuyển sang các module xử lý.
- Giới hạn quyền outbound của AI Service và Data Pipeline theo nhu cầu.

### 5.5.5. Bảo vệ AI Pipeline

AI Pipeline có những rủi ro đặc thù ngoài các rủi ro Web thông thường.

**Prompt injection và dữ liệu nguồn không tin cậy**

Nội dung từ trang Web hoặc văn bản pháp luật được thu thập phải được coi là dữ liệu, không phải chỉ thị có quyền thay đổi mục tiêu hoặc chính sách của Agent. Agent không được tự ý mở rộng quyền truy cập công cụ dựa trên nội dung tìm thấy.

**Structured output và schema validation**

Kết quả từ LLM phải được kiểm tra cấu trúc trước khi chuyển tiếp. Nếu payload sai schema hoặc tham chiếu đến ID không tồn tại, hệ thống không được tiếp tục xử lý như thể kết quả hợp lệ.

**Giới hạn công cụ**

Agent chỉ được sử dụng công cụ được cấp phép cho bước xử lý tương ứng. Việc truy cập dữ liệu, gửi request ra ngoài và thực hiện tác vụ tốn chi phí phải tuân theo chính sách do hệ thống kiểm soát.

**Bảo vệ citation và evidence**

Citation gốc, evidence gốc và nguồn thay thế phải được phân biệt. Không được sửa nội dung nguồn hoặc thay đổi định danh nhằm biến một nguồn chưa xác minh thành nguồn đã được xác minh.

**Giới hạn chi phí**

Số vòng tìm kiếm, số lần sửa và số lần retry phải được kiểm soát bằng code. LLM không được tự mở rộng ngân sách xử lý.

### 5.5.6. Logging, Audit và Monitoring

Hệ thống cần ghi nhận đủ thông tin để hỗ trợ điều tra lỗi và đánh giá chất lượng mà không lưu trữ dữ liệu nhạy cảm quá mức.

Các sự kiện cần theo dõi:

- Request được tiếp nhận và trạng thái kết thúc.
- Thời gian xử lý tổng thể và theo module.
- Số vòng tìm kiếm và số lần gọi LLM.
- Provider/model được sử dụng và mã lỗi tương ứng.
- Trạng thái Data Pipeline và phiên bản corpus đang hoạt động.
- Lỗi truy xuất, lỗi schema và lỗi kiểm chứng.
- `stop_reason` khi workflow kết thúc do thiếu bằng chứng hoặc vượt giới hạn.
- Phiên bản prompt, workflow, model configuration và bộ đánh giá khi chạy test.

Các trường như API key, token, dữ liệu xác thực và nội dung nhạy cảm không được ghi vào log. Nếu cần lưu nội dung phục vụ đánh giá, việc đó phải tuân theo chính sách dữ liệu riêng và phạm vi được cho phép.

### 5.5.7. Trạng thái vận hành của hệ thống

Tillegal dự kiến sử dụng các trạng thái vận hành sau:

| Trạng thái | Mô tả | Hành vi chính |
| --- | --- | --- |
| Normal | Các thành phần thiết yếu hoạt động bình thường | Tiếp nhận và xử lý request theo chính sách |
| Data Updating | Data Pipeline đang cập nhật dữ liệu pháp luật | Tiếp tục dùng phiên bản hợp lệ đang hoạt động nếu có |
| Maintenance | Một hoặc nhiều chức năng đang được bảo trì có kế hoạch | Hiển thị thông báo phù hợp và giới hạn chức năng bị ảnh hưởng |
| Error / Fallback | Provider, AI Service hoặc thành phần phụ thuộc gặp lỗi | Thử fallback có giới hạn hoặc trả thông báo không khả dụng |

Trạng thái Data Updating không đồng nghĩa hệ thống phải dừng phục vụ. Cơ chế chuẩn bị phiên bản mới và kích hoạt sau kiểm tra cho phép tiếp tục sử dụng dữ liệu hợp lệ trước đó.

### 5.5.8. Reliability và fallback

Các nguyên tắc độ tin cậy:

- Timeout phải được đặt cho các giao tiếp có thể chờ vô hạn.
- Retry chỉ được áp dụng cho lỗi phù hợp và phải có giới hạn.
- Retry kỹ thuật được đếm riêng với vòng tìm kiếm nghiệp vụ nhưng vẫn chịu giới hạn thời gian và chi phí.
- Khi provider chính không khả dụng, hệ thống có thể chuyển sang provider dự phòng nếu đã cấu hình và kiểm thử.
- Nếu không còn provider phù hợp, hệ thống trả trạng thái không khả dụng thay vì sinh kết quả không được kiểm chứng.
- Lỗi cập nhật dữ liệu không được làm mất phiên bản hợp lệ gần nhất.
- Lỗi một claim hoặc citation không được che giấu bằng trạng thái thành công chung của toàn bộ request.

Fallback không đồng nghĩa tự động hạ thấp tiêu chuẩn kiểm chứng. Nếu model dự phòng không đáp ứng điều kiện chất lượng hoặc đầu ra không hợp lệ, workflow phải tiếp tục xử lý lỗi hoặc kết thúc có kiểm soát.

### 5.5.9. Quản trị chất lượng AI

Admin và nhóm phát triển cần có khả năng đánh giá chất lượng theo từng module thay vì chỉ đánh giá câu trả lời cuối cùng.

Các nhóm metric dự kiến:

| Module | Metric tham khảo | Mục tiêu đánh giá |
| --- | --- | --- |
| Query Agent | Precision, Recall, F1 của trích xuất; tỷ lệ schema hợp lệ | Đánh giá khả năng phân tích yêu cầu và tạo kế hoạch truy vấn |
| Search Agent | Recall@k, MRR, latency và độ chính xác phiên bản | Đánh giá khả năng tìm đúng nguồn và bằng chứng |
| Judge Agent | Macro-F1, độ chính xác nhận diện đủ/thiếu, retrieval gain | Đánh giá khả năng phát hiện khoảng trống và quyết định tìm thêm |
| Summary Agent | Claim coverage, citation error rate, mức độ bám sát evidence | Đánh giá chất lượng tổng hợp có căn cứ |
| Verify Agent | Macro-F1, confusion matrix và các metric citation phù hợp | Đánh giá khả năng phát hiện lỗi và trạng thái chưa xác minh |
| Toàn hệ thống | Legal correctness, citation faithfulness, latency, chi phí/request | Đánh giá chất lượng và tính khả thi của sản phẩm |

Các metric cần được định nghĩa rõ về đơn vị đánh giá, nhãn chuẩn, mẫu số và cách xử lý trường hợp không có citation. Việc xác minh hiệu lực pháp lý cần được báo cáo riêng khi không thuộc định nghĩa của metric citation đang sử dụng.

Bộ dữ liệu đánh giá hiện tại là baseline tạm thời. Nhóm có thể xây dựng lại hoặc mở rộng bộ test sau khi xác định phạm vi corpus và phân loại lỗi. Mỗi lần so sánh cần ghi lại phiên bản bộ test, cấu hình model, prompt, workflow và corpus để tránh so sánh các kết quả không tương đương.

### 5.5.10. Các kiểm soát vận hành cần có trước khi thử nghiệm

Trước khi đưa MVP vào thử nghiệm, nhóm cần kiểm tra tối thiểu:

- Cơ chế xác thực và phân quyền ở Backend.
- Cách ly lịch sử hội thoại giữa các tài khoản.
- Bảo vệ API key và secret.
- Timeout và giới hạn retry.
- Giới hạn vòng lặp workflow.
- Cơ chế giữ phiên bản dữ liệu hợp lệ khi cập nhật thất bại.
- Schema validation cho payload giữa các Agent.
- Log không chứa secret hoặc thông tin nhạy cảm không cần thiết.
- Kết quả thiếu bằng chứng hoặc chưa xác minh được phải được thể hiện rõ.
- Fallback phải được kiểm thử trong điều kiện provider chính không khả dụng.

---

# 6. Architecture Consistency & Integration

# Tính nhất quán và tích hợp kiến trúc

## 6.1. Cross-View Consistency Checks

### 6.1.1. Mục đích

Chương này xác định các quy tắc dùng để kiểm tra tính nhất quán giữa các góc nhìn kiến trúc. Mục tiêu là bảo đảm các quyết định về ranh giới hệ thống, cấu trúc module, workflow và triển khai không mâu thuẫn với nhau.

Các kiểm tra này cũng tạo cơ sở cho việc đánh giá kiến trúc trong quá trình triển khai MVP.

### 6.1.2. Ma trận nhất quán giữa các góc nhìn

| ID | Nội dung kiểm tra | Góc nhìn liên quan | Tiêu chí chấp nhận |
| --- | --- | --- | --- |
| CC-01 | Frontend không gọi trực tiếp LLM API bằng secret của hệ thống | Context, Logical, Deployment, Security | Mọi request AI đi qua Backend và AI Service |
| CC-02 | Backend là nơi thực thi xác thực và phân quyền | Logical, Behavioral, Security | Request không có quyền bị từ chối ở phía máy chủ |
| CC-03 | AI workflow được điều phối tập trung | Logical, Behavioral | Có trạng thái workflow, điều kiện chuyển bước và điều kiện dừng |
| CC-04 | Agent có giao diện đầu vào/đầu ra rõ ràng | Logical, Behavioral | Payload được schema validation và định danh không thay đổi ý nghĩa |
| CC-05 | Claim và citation có thể truy ngược về evidence và document version | Logical, Behavioral, Data | Báo cáo kiểm chứng có liên kết đến nguồn tương ứng |
| CC-06 | Nguồn thay thế không âm thầm thay citation gốc | Logical, Behavioral, Security | Báo cáo phân biệt citation gốc với nguồn đề xuất |
| CC-07 | Kết thúc request không đồng nghĩa tất cả claim đã được xác minh | Context, Behavioral, Security | Response thể hiện trạng thái theo claim và giới hạn tổng thể |
| CC-08 | Data Pipeline không ghi đè dữ liệu hoạt động trước khi xác nhận phiên bản mới hợp lệ | Logical, Behavioral, Deployment | Kiểm thử lỗi cập nhật vẫn giữ khả năng truy vấn phiên bản hợp lệ |
| CC-09 | AI Service và Data Pipeline chỉ truy cập tài nguyên cần thiết | Context, Deployment, Security | Quyền truy cập được giới hạn theo thành phần |
| CC-10 | LLM fallback tuân thủ cùng yêu cầu kiểm chứng | Logical, Behavioral, Security | Kết quả fallback vẫn qua schema validation và Verify |
| CC-11 | Các giới hạn workflow do code kiểm soát | Logical, Behavioral | Bộ đếm và ngân sách không thể được LLM tự mở rộng |
| CC-12 | Log phục vụ quan sát nhưng không làm lộ dữ liệu nhạy cảm | Deployment, Security | Log được kiểm tra bằng test và rà soát cấu hình |
| CC-13 | Các công nghệ đang đánh giá không được mô tả như lựa chọn đã chốt | Rationale, Logical, Deployment | Tài liệu và cấu hình triển khai phản ánh đúng trạng thái quyết định |
| CC-14 | Bộ đánh giá có thể xác định cấu hình đã tạo ra kết quả | Logical, Operational | Kết quả test gắn với phiên bản model, workflow, prompt và corpus |

### 6.1.3. Kiểm tra tính nhất quán của luồng dữ liệu

Các thành phần cần duy trì chuỗi truy xuất có thể kiểm tra:

`Request → Issue / Query → Evidence → Document Version → Claim → Citation → Verification Report`

Chuỗi này giúp hệ thống giải thích kết quả kiểm chứng và hỗ trợ điều tra lỗi.

Các nguyên tắc:

1. Mỗi evidence phải có định danh ổn định trong phạm vi workflow.
2. Evidence cần giữ thông tin nguồn và phiên bản khi có thể xác định.
3. Citation phải liên kết với claim mà nó được dùng để hỗ trợ hoặc kiểm tra.
4. Nguồn thay thế phải có định danh riêng, không ghi đè citation gốc.
5. Nếu không xác định được phiên bản hoặc thời điểm hiệu lực, hệ thống phải lưu trạng thái chưa xác minh thay vì tự suy diễn.
6. Báo cáo cuối cùng phải bảo toàn thông tin về các giới hạn và lý do dừng.

### 6.1.4. Kiểm tra nhất quán giữa logic và triển khai

Việc phân tách logic thành nhiều module không đồng nghĩa phải triển khai mỗi module thành một dịch vụ riêng.

Trong MVP:

- Frontend, Backend, AI Service và Data Pipeline là các đơn vị triển khai logic chính.
- Query, Search, Judge, Summary, Verify và Faith-Search có thể cùng chạy trong Python AI Service.
- Các cơ sở dữ liệu và chỉ mục có thể dùng chung nền tảng nếu đáp ứng yêu cầu.
- Việc tách thêm service hoặc worker cần có lý do về tài nguyên, độ tin cậy, khả năng phát triển hoặc yêu cầu vận hành.

Cách tiếp cận này giúp kiến trúc giữ được ranh giới trách nhiệm mà không làm tăng độ phức tạp hạ tầng một cách không cần thiết.

### 6.1.5. Quy trình kiểm tra kiến trúc

Nhóm áp dụng quy trình sau khi có thay đổi lớn:

1. Xác định ADR hoặc yêu cầu kiến trúc bị ảnh hưởng.
2. Xác định các góc nhìn, module và giao diện liên quan.
3. Cập nhật sơ đồ hoặc hợp đồng dữ liệu.
4. Kiểm tra tính tương thích API và schema.
5. Chạy kiểm thử tích hợp các luồng bị ảnh hưởng.
6. Chạy bộ đánh giá AI nếu thay đổi tác động đến retrieval, model, prompt hoặc verification.
7. Ghi nhận kết quả và cập nhật trạng thái quyết định kiến trúc.

Các thay đổi liên quan đến nhà cung cấp LLM, schema claim–citation, chính sách hiệu lực pháp lý hoặc cơ chế cập nhật dữ liệu cần được xem là thay đổi có ảnh hưởng kiến trúc, không chỉ là thay đổi cấu hình nhỏ.

## 6.2. Known Issues & Architecture Risks

### 6.2.1. Các vấn đề còn tồn tại

Các vấn đề dưới đây đã được nhận diện nhưng chưa có đủ kết quả thử nghiệm để kết luận cuối cùng.

| ID | Vấn đề | Tác động tiềm tàng | Hướng xử lý |
| --- | --- | --- | --- |
| KI-01 | Chưa chốt framework điều phối AI | Có thể phát sinh chi phí thay đổi nếu framework không đáp ứng workflow | Xây prototype nhỏ và đánh giá state management, conditional routing, retry, logging |
| KI-02 | Chưa chốt phương án vector store | Ảnh hưởng kiến trúc index, truy xuất và chi phí | So sánh PostgreSQL extensions với phương án search/vector store độc lập |
| KI-03 | Chưa có benchmark đầy đủ cho LLM provider | Chưa biết phương án tốt nhất về chất lượng, latency và chi phí | Đánh giá trên cùng bộ test và ghi lại cấu hình |
| KI-04 | Định nghĩa “đủ bằng chứng” còn cần chuẩn hóa | Judge có thể đánh giá không nhất quán | Xây hướng dẫn gán nhãn, tập ví dụ và quy tắc đánh giá |
| KI-05 | Xác định hiệu lực pháp lý có thể thiếu metadata | Có thể dẫn đúng nội dung nhưng sai thời điểm áp dụng | Quản lý phiên bản, quan hệ sửa đổi/thay thế và trạng thái chưa xác minh |
| KI-06 | Corpus pháp luật có thể không đầy đủ hoặc cập nhật chậm | Retrieval bỏ sót văn bản hoặc sử dụng dữ liệu cũ | Theo dõi trạng thái đồng bộ, kiểm tra chất lượng và công khai giới hạn corpus |
| KI-07 | Số vòng Agent ảnh hưởng đáng kể đến latency | Có thể không đạt mục tiêu phản hồi | Đo thời gian từng bước, giới hạn vòng lặp và tối ưu truy vấn |
| KI-08 | Bộ đánh giá hiện tại chỉ là baseline | Kết quả đánh giá có thể chưa đại diện cho thực tế | Mở rộng test theo nhóm câu hỏi và phân loại lỗi |
| KI-09 | Fallback model có thể cho chất lượng khác biệt | Câu trả lời có thể giảm chất lượng khi chuyển provider | Kiểm thử riêng từng provider và giữ cơ chế Verify bắt buộc |
| KI-10 | Chưa xác định chính xác tải và quy mô triển khai | Có thể thiếu tài nguyên hoặc phát sinh chi phí dư thừa | Benchmark và điều chỉnh hạ tầng theo tải đo được |

### 6.2.2. Ma trận rủi ro kiến trúc

Mức độ khả năng xảy ra và tác động trong bảng là đánh giá định tính ban đầu. Nhóm cần cập nhật sau khi có dữ liệu thử nghiệm.

| ID | Rủi ro | Khả năng | Tác động | Biện pháp giảm thiểu |
| --- | --- | --- | --- | --- |
| AR-01 | LLM đưa ra nhận định không được bằng chứng hỗ trợ | Cao | Rất cao | Retrieval có căn cứ, kiểm chứng claim–citation, báo cáo thiếu bằng chứng |
| AR-02 | Trích dẫn đúng văn bản nhưng sai phiên bản hoặc hiệu lực | Trung bình–cao | Rất cao | Metadata phiên bản, đối chiếu thời điểm và trạng thái chưa xác minh |
| AR-03 | Judge đánh giá nhầm bằng chứng chưa đủ là đủ | Trung bình | Cao | Tập test riêng cho sufficiency, quy tắc dừng và kiểm thử lỗi |
| AR-04 | Multi-Agent làm tăng chi phí và độ trễ quá mức | Cao | Cao | Giới hạn vòng lặp, ngân sách theo request, đo chi phí theo module |
| AR-05 | LLM API bên ngoài không khả dụng | Trung bình | Cao | Timeout, fallback có kiểm soát và thông báo không khả dụng |
| AR-06 | Dữ liệu nhạy cảm được truyền hoặc ghi log không phù hợp | Trung bình | Rất cao | Data minimization, log sanitization, quản lý secret và kiểm tra provider |
| AR-07 | Cập nhật dữ liệu thất bại làm ảnh hưởng corpus đang hoạt động | Trung bình | Cao | Staging, validation, versioning và rollback |
| AR-08 | Framework hoặc storage được chọn không phù hợp | Trung bình | Trung bình–cao | Prototype, benchmark và giữ các thành phần sau adapter |
| AR-09 | Agent lặp lại truy vấn không tạo thêm bằng chứng | Trung bình–cao | Trung bình–cao | Query history, phát hiện truy vấn trùng, giới hạn vòng lặp |
| AR-10 | Quyền truy cập hội thoại bị cấu hình sai | Thấp–trung bình | Rất cao | Backend RBAC, kiểm tra quyền sở hữu ở mỗi request và test isolation |
| AR-11 | Nguồn bên ngoài bị thay đổi hoặc không thể truy cập | Trung bình | Cao | Lưu metadata, versioning, snapshot khi phù hợp và báo lỗi truy xuất |
| AR-12 | Bộ đánh giá bị rò rỉ vào quá trình điều chỉnh gây kết quả quá lạc quan | Trung bình | Cao | Tách tập phát triển và tập kiểm tra, quản lý phiên bản test, ghi nhận quy trình đánh giá |

### 6.2.3. Các ưu tiên giảm thiểu rủi ro

Trong giai đoạn MVP, nhóm cần ưu tiên các rủi ro có ảnh hưởng trực tiếp đến độ tin cậy pháp lý và an toàn dữ liệu.

**Ưu tiên 1 — Căn cứ pháp lý và kiểm chứng**

- Xác định cấu trúc claim–citation–evidence.
- Kiểm tra khả năng truy ngược nguồn.
- Phân biệt nội dung được hỗ trợ với trạng thái hiệu lực đã xác minh.
- Kiểm thử các trường hợp thiếu căn cứ, mâu thuẫn và sai phiên bản.

**Ưu tiên 2 — Kiểm soát workflow**

- Thiết lập giới hạn vòng lặp.
- Định nghĩa trạng thái kết thúc.
- Phân biệt lỗi kỹ thuật với thiếu bằng chứng.
- Không cho phép LLM tự thay đổi bộ đếm hoặc mở rộng ngân sách.

**Ưu tiên 3 — Bảo mật**

- Hoàn thiện xác thực và phân quyền.
- Kiểm tra cách ly dữ liệu hội thoại.
- Bảo vệ secret.
- Hạn chế dữ liệu gửi đến LLM API.
- Kiểm tra log và quyền truy cập quản trị.

**Ưu tiên 4 — Tính toàn vẹn dữ liệu**

- Chuẩn hóa định danh và phiên bản văn bản.
- Kiểm tra cập nhật trước khi kích hoạt.
- Kiểm thử giữ phiên bản cũ khi pipeline lỗi.
- Ghi nhận trạng thái và lỗi đồng bộ.

**Ưu tiên 5 — Hiệu năng và chi phí**

- Đo latency theo từng Agent.
- Theo dõi số lần gọi LLM.
- So sánh các cấu hình retrieval.
- Đánh giá hiệu quả thực tế của Judge và Faith-Search.

### 6.2.4. Điều kiện xem xét lại kiến trúc

Kiến trúc cần được xem xét lại khi xảy ra một trong các trường hợp:

- Bộ đánh giá cho thấy Multi-Agent không cải thiện đủ chất lượng so với baseline.
- Chi phí hoặc độ trễ vượt mục tiêu thử nghiệm.
- Corpus tăng lên khiến phương án lưu trữ và tìm kiếm hiện tại không đáp ứng.
- Nhà cung cấp LLM thay đổi chính sách hoặc không còn đáp ứng yêu cầu.
- Nhu cầu người dùng làm thay đổi đáng kể cách quản lý hội thoại hoặc phân quyền.
- Cơ chế cập nhật dữ liệu không bảo đảm tính toàn vẹn hoặc khả năng đối chiếu phiên bản.
- Xuất hiện yêu cầu vận hành mới như nhiều môi trường, nhiều nhóm quản trị hoặc yêu cầu phục hồi nghiêm ngặt hơn.

Mọi thay đổi quan trọng cần được ghi nhận trong ADR tương ứng và phản ánh lại ở các Architecture View bị ảnh hưởng.

---

# 7. Appendices & References

# Phụ lục và tài liệu tham chiếu

## 7.1. Acronyms & Glossary

### 7.1.1. Từ viết tắt

| Thuật ngữ | Tên đầy đủ | Giải thích |
| --- | --- | --- |
| ADR | Architecture Decision Record | Hồ sơ ghi lại bối cảnh, quyết định kiến trúc, lý do và hệ quả |
| AI | Artificial Intelligence | Trí tuệ nhân tạo |
| API | Application Programming Interface | Giao diện lập trình ứng dụng |
| BM25 | Best Matching 25 | Phương pháp xếp hạng phục vụ truy xuất thông tin theo từ khóa |
| CI/CD | Continuous Integration / Continuous Delivery or Deployment | Quy trình tích hợp và phân phối/triển khai phần mềm liên tục |
| ETL | Extract, Transform, Load | Quy trình thu thập, chuyển đổi và nạp dữ liệu |
| F1 | F1 Score | Trung bình điều hòa của Precision và Recall |
| HTTPS | Hypertext Transfer Protocol Secure | Giao thức truyền thông Web có bảo vệ bằng TLS |
| JWT | JSON Web Token | Định dạng token thường dùng trong trao đổi thông tin xác thực |
| LLM | Large Language Model | Mô hình ngôn ngữ lớn |
| L-MARS | Legal Multi-Agent Reasoning System | Hệ thống Multi-Agent cho suy luận pháp lý được sử dụng làm tài liệu tham khảo |
| MRR | Mean Reciprocal Rank | Chỉ số đánh giá vị trí của kết quả liên quan đầu tiên |
| MVP | Minimum Viable Product | Phiên bản sản phẩm tối thiểu phục vụ thử nghiệm |
| RBAC | Role-Based Access Control | Kiểm soát truy cập dựa trên vai trò |
| RAG | Retrieval-Augmented Generation | Sinh nội dung có tăng cường bằng truy xuất thông tin |
| Recall@k | Recall at k | Độ bao phủ của các kết quả liên quan trong top-k kết quả truy xuất |
| RPO | Recovery Point Objective | Mức mất dữ liệu tối đa có thể chấp nhận khi phục hồi |
| RTO | Recovery Time Objective | Thời gian mục tiêu để phục hồi dịch vụ |
| SAD | System / Software Architecture Description | Tài liệu mô tả kiến trúc hệ thống/phần mềm |
| TLS | Transport Layer Security | Giao thức bảo vệ kết nối mạng |
| UI | User Interface | Giao diện người dùng |
| URL | Uniform Resource Locator | Địa chỉ định vị tài nguyên |
| Vector DB | Vector Database | Cơ sở dữ liệu hỗ trợ lưu trữ và truy vấn vector |

### 7.1.2. Thuật ngữ kiến trúc và Legal AI

| Thuật ngữ | Định nghĩa sử dụng trong Tillegal |
| --- | --- |
| Agent | Thành phần phần mềm thực hiện một trách nhiệm xử lý có đầu vào và đầu ra xác định; có thể sử dụng LLM, code hoặc công cụ khác |
| Orchestrator | Thành phần quản lý trạng thái workflow và điều phối các bước xử lý |
| WorkflowState | Cấu trúc trạng thái tổng hợp của một request trong quá trình xử lý AI |
| Query Plan | Kế hoạch truy vấn được tạo từ câu hỏi hoặc nội dung cần kiểm chứng |
| Evidence | Đoạn nội dung hoặc dữ liệu nguồn được sử dụng làm bằng chứng cho một vấn đề pháp lý |
| Claim | Một nhận định hoặc mệnh đề có thể cần được đối chiếu với nguồn pháp lý |
| Citation | Tham chiếu đến văn bản, điều, khoản, điểm hoặc vị trí nguồn được viện dẫn |
| Citation Verification | Quá trình kiểm tra tính chính xác của trích dẫn và mức độ hỗ trợ của nguồn đối với nhận định |
| Legal Validity | Tình trạng hiệu lực và khả năng áp dụng của quy định pháp luật trong phạm vi thời điểm và tình huống cụ thể |
| Hybrid Search | Kết hợp các cơ chế tìm kiếm, chẳng hạn keyword/BM25 và vector search |
| Reranking | Sắp xếp lại kết quả truy xuất theo mức độ phù hợp với truy vấn |
| Faith-Search | Thành phần tìm kiếm bổ sung hoặc nguồn thay thế nhằm hỗ trợ xử lý vấn đề phát hiện ở bước kiểm chứng |
| Fallback | Cơ chế chuyển sang phương án dự phòng khi thành phần chính gặp lỗi |
| Data Versioning | Quản lý phiên bản dữ liệu để hỗ trợ đối chiếu, cập nhật và khôi phục |
| Schema Validation | Kiểm tra dữ liệu trao đổi có đáp ứng cấu trúc và kiểu dữ liệu đã quy định |
| Stop Reason | Lý do workflow kết thúc, chẳng hạn hoàn thành, thiếu bằng chứng, hết ngân sách hoặc lỗi kỹ thuật |
| Evidence Sufficiency | Mức độ đầy đủ của bằng chứng đối với các vấn đề cần giải quyết |
| Citation Faithfulness | Mức độ mà citation thực sự hỗ trợ nhận định được viện dẫn |
| Corpus | Tập hợp dữ liệu pháp luật được thu thập, chuẩn hóa và đưa vào phạm vi truy xuất |

## 7.2. Referenced Standards & Models

### 7.2.1. Tiêu chuẩn kiến trúc

**ISO/IEC/IEEE 42010:2022 — Software, systems and enterprise — Architecture description**

Đây là tiêu chuẩn định hướng cấu trúc và cách mô tả kiến trúc của tài liệu SAD Tillegal. Tài liệu sử dụng các khái niệm stakeholder, concern, architecture viewpoint, architecture view, rationale và architecture decision để tổ chức nội dung.

Các chương và bảng trong SAD được xây dựng theo format dự án đã thống nhất, với mục tiêu bảo đảm các quyết định và góc nhìn kiến trúc có thể truy vết về các mối quan tâm của stakeholder.

### 7.2.2. Tiêu chuẩn yêu cầu

**ISO/IEC/IEEE 29148:2018 — Requirements engineering**

Tiêu chuẩn này là cơ sở tham chiếu cho các tài liệu yêu cầu của Tillegal, bao gồm BRS, OpsCon, StRS, SyRS và SRS.

SAD sử dụng các yêu cầu và ràng buộc từ các tài liệu đó làm đầu vào cho việc lựa chọn kiến trúc. Các yêu cầu có ảnh hưởng đến kiến trúc cần được duy trì liên kết với module, giao diện, quyết định hoặc cơ chế kiểm soát tương ứng.

### 7.2.3. Mô hình tham khảo Legal AI

**L-MARS — Legal Multi-Agent Reasoning System**

L-MARS được sử dụng làm nguồn tham khảo cho định hướng xử lý câu hỏi pháp lý bằng nhiều thành phần có trách nhiệm riêng, tìm kiếm bổ sung và kiểm tra tính trung thực của trích dẫn.

Tillegal không mặc nhiên sao chép toàn bộ kiến trúc hoặc kết quả đánh giá của L-MARS. Workflow cụ thể được điều chỉnh theo phạm vi MVP, nguồn dữ liệu pháp luật Việt Nam, nguồn lực nhóm và kết quả kiểm thử thực tế.

Tài liệu nghiên cứu chính:

[https://arxiv.org/html/2509.00761v3](https://arxiv.org/html/2509.00761v3)

### 7.2.4. Công nghệ và framework dự kiến đánh giá

Các công nghệ sau là đối tượng nghiên cứu hoặc ứng viên triển khai, không phải toàn bộ đều đã được lựa chọn chính thức:

| Công nghệ / Nhóm công nghệ | Mục đích xem xét |
| --- | --- |
| React | Xây dựng Frontend Web |
| .NET / Microsoft Clean Architecture | Xây dựng Backend và tổ chức tầng nghiệp vụ |
| Python | Xây dựng AI Service và Data Pipeline |
| LangChain | Đánh giá khả năng tích hợp LLM, prompt và các công cụ xử lý |
| LangGraph | Đánh giá khả năng quản lý state và điều phối workflow nhiều bước |
| LangRAG và công cụ RAG liên quan | Nghiên cứu các cách xây dựng và tổ chức pipeline truy xuất |
| PostgreSQL | Ứng viên cho dữ liệu nghiệp vụ và metadata |
| Vector search / Search engine | Đánh giá khả năng truy xuất ngữ nghĩa và từ khóa |
| Pydantic hoặc giải pháp tương đương | Kiểm tra schema và dữ liệu trao đổi trong Python |
| LLM API providers | Đánh giá chất lượng, latency, chi phí và chính sách dữ liệu |
| Open-source LLMs | Đánh giá khả năng tự host hoặc sử dụng làm model dự phòng |

Việc lựa chọn công nghệ cuối cùng phải được ghi nhận bằng ADR tương ứng khi có đủ bằng chứng từ prototype, benchmark hoặc kiểm thử tích hợp.

### 7.2.5. Tài liệu dự án nội bộ

Các tài liệu nội bộ được sử dụng làm đầu vào cho SAD:

1. **PIPELINE_LEGAL_AI** — tài liệu mô tả workflow AI, Orchestrator, Query Agent, Search Agent, Judge Agent, Summary Agent, Verify Agent, Faith-Search, hợp đồng dữ liệu và hướng đánh giá.
2. **Business Requirement Specification (BRS)** — xác định mục tiêu nghiệp vụ, giá trị cốt lõi và phạm vi chức năng.
3. **System Operational Concept (OpsCon)** — mô tả bối cảnh vận hành, vai trò người dùng và xử lý tình huống vận hành.
4. **Stakeholder Requirements Specification (StRS)** — xác định nhu cầu stakeholder và tiêu chí xác minh.
5. **System Requirements Specification (SyRS)** — mô tả yêu cầu hệ thống và các thuộc tính chất lượng.
6. **Software Requirements Specification (SRS)** — mô tả yêu cầu phần mềm, giao diện, module và các yêu cầu bảo mật.

Các tài liệu trên cần được quản lý phiên bản để bảo đảm SAD phản ánh đúng phạm vi và yêu cầu hiện hành của dự án.

---

## Kết luận tài liệu kiến trúc

Kiến trúc Tillegal được định hướng theo mô hình phân tách các đơn vị triển khai, kết hợp Backend Web trên .NET với Python AI Service và Legal Data Pipeline. AI Service sử dụng workflow Multi-Agent có Orchestrator, truy xuất bằng chứng và kiểm chứng citation nhằm ưu tiên độ chính xác pháp lý và tính minh bạch.

Các góc nhìn trong Chương 5 mô tả phạm vi, cấu trúc, hành vi, triển khai và vận hành bảo mật. Chương 6 xác định các quy tắc kiểm tra tính nhất quán và những rủi ro còn tồn tại. Chương 7 cung cấp thuật ngữ và nguồn tham chiếu để hỗ trợ việc đọc, bảo trì và phát triển tài liệu.

Đây là kiến trúc định hướng cho MVP và là cơ sở để nhóm triển khai, thử nghiệm và điều chỉnh. Các lựa chọn công nghệ chưa được xác minh sẽ được chốt dựa trên kết quả thực nghiệm và được cập nhật vào các ADR tương ứng, nhằm bảo đảm tài liệu kiến trúc phản ánh trung thực hệ thống được xây dựng.