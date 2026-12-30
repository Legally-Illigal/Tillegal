# Document 6: Software Requirements Specification

Create by: Alpha Tùng
Created time: October 12, 2026 3:41 PM
Last edited by: Alpha Tùng
Last updated time: October 12, 2026 5:10 PM

## Tillegal — Hệ thống hỗ trợ hỏi đáp và xác minh trích dẫn pháp luật Việt Nam

**Phiên bản:** 1.0 — Dự thảo

**Trạng thái:** Draft

**Ngôn ngữ hệ thống:** Tiếng Việt

**Cơ sở xây dựng:** ISO/IEC/IEEE 29148:2018

---

# 1. Introduction

## 1.1 Purpose

Tài liệu Software Requirements Specification (SRS) xác định các yêu cầu phần mềm của Tillegal, bao gồm giao diện bên ngoài, chức năng nghiệp vụ, yêu cầu phi chức năng, ràng buộc công nghệ và phương pháp xác minh yêu cầu.

Tài liệu được sử dụng làm cơ sở cho các hoạt động:

- Thiết kế kiến trúc phần mềm và kiến trúc xử lý AI.
- Phát triển giao diện người dùng, backend, pipeline truy xuất và xử lý tri thức pháp luật.
- Tích hợp các mô hình AI và nguồn dữ liệu pháp luật.
- Xây dựng bộ kiểm thử chức năng, kiểm thử tích hợp, kiểm thử bảo mật và đánh giá chất lượng AI.
- Đánh giá mức độ đáp ứng của sản phẩm so với phạm vi đã xác định cho MVP.

SRS mô tả **phần mềm cần thực hiện những gì và cần đáp ứng điều kiện nào**, không thay thế tài liệu thiết kế kiến trúc hoặc tài liệu triển khai kỹ thuật.

## 1.2 Scope

Tillegal là hệ thống hỗ trợ người dùng tra cứu, giải thích và phân tích các vấn đề pháp luật Việt Nam thông qua giao diện hội thoại. Hệ thống sử dụng dữ liệu pháp luật, cơ chế truy xuất thông tin và mô hình AI để tạo câu trả lời có căn cứ, đồng thời hỗ trợ kiểm tra tính phù hợp của trích dẫn pháp luật.

Phạm vi chức năng chính bao gồm:

1. **Legal Q&A:** Tiếp nhận câu hỏi và cung cấp câu trả lời liên quan đến pháp luật Việt Nam.
2. **Legal Advice / Legal Explanation:** Giải thích quy định pháp luật và hỗ trợ áp dụng quy định vào tình huống cụ thể; hỗ trợ phân tích các phương án và hệ quả có thể xảy ra trong phạm vi thông tin có căn cứ.
3. **Legal Citation Verification:** Kiểm tra trích dẫn hoặc nhận định pháp lý dựa trên nguồn pháp luật có thể truy xuất và đối chiếu.
4. **Conversation Management:** Quản lý hội thoại ở mức cơ bản.
5. **Legal Data Management:** Thu thập, cập nhật và quản lý dữ liệu pháp luật.
6. **System Administration and AI Evaluation:** Hỗ trợ quản trị hệ thống, theo dõi cập nhật dữ liệu, xử lý lỗi và đánh giá chất lượng AI.

Ba chức năng hỏi đáp, giải thích và xác minh trích dẫn có quan hệ chặt chẽ. Câu trả lời pháp lý cần được hỗ trợ bằng căn cứ pháp luật; chức năng xác minh trích dẫn cũng có thể được sử dụng độc lập khi người dùng cung cấp một nhận định hoặc trích dẫn cần kiểm tra.

### Ngoài phạm vi cam kết của MVP

- Thay thế luật sư hoặc cung cấp dịch vụ đại diện pháp lý chuyên nghiệp.
- Đảm bảo mọi câu trả lời đều đúng trong mọi tình huống pháp lý.
- Tự động đưa ra chiến lược xử lý vụ việc có giá trị như quyết định chuyên môn của luật sư.
- Cam kết SLA, RTO, RPO hoặc khả năng phục vụ một số lượng người dùng đồng thời cụ thể khi chưa có số liệu và phương án triển khai được xác nhận.
- Đảm bảo tích hợp API chính thức với mọi cơ quan nhà nước.
- Đảm bảo chức năng tải lên và xử lý tài liệu người dùng trong MVP.
- Đảm bảo đầy đủ mọi tính năng quản trị hoặc mọi phương án dự phòng AI khi chưa được triển khai và kiểm thử.

Các chức năng chưa được đưa vào MVP nhưng vẫn thuộc định hướng sản phẩm được đánh dấu là **Planned** trong tài liệu này.

## 1.3 Product Overview

### 1.3.1 Product perspective

Tillegal là một ứng dụng web tích hợp giao diện hội thoại, backend xử lý yêu cầu, pipeline AI/RAG và dữ liệu pháp luật.

Kiến trúc logic dự kiến:

**Web UI → Backend → AI/RAG Pipeline → Legal Data Sources / Legal Knowledge Store**

Các thành phần có thể được triển khai thành những dịch vụ riêng biệt hoặc kết hợp tùy theo quyết định kiến trúc. SRS không bắt buộc một cách phân chia triển khai cụ thể.

### 1.3.2 User classes

| Nhóm người dùng | Đặc điểm và nhu cầu |
| --- | --- |
| Người dùng phổ thông | Có thể không có kiến thức pháp luật chuyên sâu; cần câu trả lời dễ hiểu, ngắn gọn và có căn cứ. |
| Luật sư / người hành nghề pháp lý | Cần phân tích tình huống phức tạp, trao đổi nhiều lượt, kiểm tra căn cứ và xác minh trích dẫn. |
| Quản trị viên | Quản lý dữ liệu pháp luật, theo dõi hoạt động hệ thống, xử lý lỗi, đánh giá chất lượng AI và quản lý tài khoản luật sư. |
| Nhóm phát triển và vận hành | Phát triển, triển khai, bảo trì và đánh giá hệ thống. Quyền truy cập dữ liệu phải được giới hạn theo nhiệm vụ. |

### 1.3.3 Operating environment

- Hệ thống được cung cấp thông qua trình duyệt web trên máy tính.
- Người dùng cần có kết nối mạng để sử dụng ứng dụng và các dịch vụ trực tuyến có liên quan.
- Backend tích hợp với dịch vụ AI và thành phần lưu trữ, truy xuất dữ liệu pháp luật.
- Hệ thống có thể sử dụng mô hình tự triển khai hoặc dịch vụ AI bên ngoài, tùy điều kiện kỹ thuật và bảo vệ dữ liệu.
- Môi trường cloud, máy chủ và nhà cung cấp hạ tầng cụ thể chưa được chốt.

### 1.3.4 Assumptions and dependencies

- Dữ liệu pháp luật chủ yếu đến từ các nguồn công khai có liên quan của cơ quan nhà nước.
- Khả năng truy cập, thu thập và sử dụng dữ liệu phụ thuộc vào tính sẵn có, điều kiện truy cập và quyền sử dụng của từng nguồn.
- Chất lượng câu trả lời phụ thuộc vào chất lượng dữ liệu, khả năng truy xuất, mô hình AI và quy trình kiểm chứng.
- Hệ thống phụ thuộc vào khả năng hoạt động của cơ sở dữ liệu, dịch vụ AI và kết nối mạng.
- Nhóm phát triển có thể điều chỉnh cách triển khai để phù hợp với thời gian, tài nguyên và kết quả đánh giá của dự án.

# 2. Referenced Documents

| Mã tài liệu | Tài liệu | Mục đích sử dụng |
| --- | --- | --- |
| REF-01 | ISO/IEC/IEEE 29148:2018 — Requirements Engineering | Cơ sở phương pháp luận xây dựng tài liệu yêu cầu. |
| REF-02 | Business Requirements Specification (BRS) — Tillegal | Cơ sở xác định nhu cầu nghiệp vụ và mục tiêu sản phẩm. |
| REF-03 | Operational Concept Description (OpsCon) — Tillegal | Cơ sở mô tả bối cảnh vận hành, vai trò và trách nhiệm. |
| REF-04 | Stakeholder Requirements Specification (StRS) — Tillegal | Cơ sở chuyển nhu cầu các bên liên quan thành yêu cầu ở cấp hệ thống. |
| REF-05 | System Requirements Specification (SyRS) — Tillegal | Cơ sở phân rã yêu cầu hệ thống thành yêu cầu phần mềm. |
| REF-06 | L-MARS: Legal Multi-Agent Reasoning System, arXiv:2509.00761v3 | Tài liệu tham khảo về quy trình và kiến trúc xử lý AI pháp lý. [https://arxiv.org/html/2509.00761v3](https://arxiv.org/html/2509.00761v3) |

Danh mục nguồn dữ liệu pháp luật, dịch vụ AI, thư viện phần mềm và các quy định cụ thể liên quan đến quyền sử dụng dữ liệu sẽ được bổ sung khi nhóm xác nhận các thành phần thực tế.

# 3. Specific Requirements

## 3.1 External Interface Requirements

### 3.1.1 User Interfaces (UI/UX)

**UIR-01 — Giao diện hội thoại**

- **Ưu tiên:** Must-have — MVP.
- Giao diện chính phải hỗ trợ trao đổi giữa người dùng và hệ thống theo mô hình hội thoại.
- Giao diện nên có khu vực hiển thị danh sách hội thoại và khu vực trao đổi nội dung chính.
- Người dùng có thể nhập câu hỏi, xem câu trả lời và tiếp tục trao đổi trong hội thoại hiện tại.

**UIR-02 — Hiển thị câu trả lời pháp lý**

- **Ưu tiên:** Must-have — MVP.
- Câu trả lời cần trình bày rõ phần trả lời chính và phần căn cứ pháp luật liên quan.
- Khi có đủ thông tin, hệ thống phải hiển thị tên hoặc số hiệu văn bản, điều, khoản hoặc đơn vị cấu trúc tương ứng.
- Hệ thống phải hiển thị liên kết đến nguồn pháp luật khi có nguồn liên kết phù hợp.
- Khi có thể xác định, hệ thống cần thể hiện mối liên hệ giữa nhận định trong câu trả lời và căn cứ hỗ trợ nhận định đó.
- Thông tin về hiệu lực, thời điểm áp dụng hoặc giới hạn của câu trả lời phải được trình bày khi có đủ dữ liệu để xác định.

**UIR-03 — Hiển thị kết quả xác minh trích dẫn**

- **Ưu tiên:** Must-have — MVP.
- Kết quả xác minh phải thể hiện nội dung hoặc trích dẫn được kiểm tra, căn cứ đối chiếu và giải thích kết quả.
- Hệ thống cần phân biệt nội dung có căn cứ hỗ trợ, nội dung không được căn cứ tìm thấy hỗ trợ và nội dung chưa đủ thông tin để kết luận.
- Không được trình bày việc không tìm thấy căn cứ như bằng chứng chắc chắn rằng nhận định pháp lý sai.

**UIR-04 — Hiển thị giới hạn và cảnh báo**

- **Ưu tiên:** Must-have — MVP.
- Khi không đủ căn cứ, hệ thống phải thông báo rõ giới hạn của kết quả.
- Hệ thống phải thể hiện rằng câu trả lời do AI tạo ra không thay thế tư vấn chuyên môn của luật sư.
- Người dùng cần được khuyến nghị đối chiếu văn bản pháp luật gốc khi cần đưa ra quyết định pháp lý quan trọng.

**UIR-05 — Thao tác cơ bản với câu trả lời**

- **Ưu tiên:** Must-have — MVP.
- Người dùng có thể xem, sao chép nội dung câu trả lời và mở liên kết nguồn được cung cấp.
- Các thao tác khác có thể được bổ sung sau MVP nếu có nhu cầu và nguồn lực phù hợp.

**UIR-06 — Quản lý hội thoại**

- **Ưu tiên:** Must-have — MVP.
- Giao diện cần hỗ trợ tạo hội thoại, tiếp tục hội thoại, xem lại hội thoại và xóa hội thoại.
- Khi người dùng không đăng nhập, khả năng lưu lịch sử phụ thuộc vào phương án xác thực và lưu trữ được triển khai.

**UIR-07 — Giao diện quản trị**

- **Ưu tiên:** Must-have ở mức tối thiểu — MVP.
- Giao diện quản trị cần hỗ trợ các thao tác quản trị thiết yếu tương ứng với chức năng thực tế đã triển khai.
- Các chức năng dự kiến gồm theo dõi cập nhật dữ liệu, kích hoạt hoặc thử lại cập nhật, xem lỗi hệ thống, theo dõi đánh giá AI và quản lý tài khoản luật sư.
- Mỗi chức năng phải được kiểm thử trước khi được xem là hoàn thành trong MVP.

### 3.1.2 Hardware Interfaces

**HIR-01 — Thiết bị người dùng**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải có khả năng sử dụng trên máy tính có trình duyệt web tương thích.
- Không yêu cầu người dùng cài đặt phần cứng chuyên dụng để sử dụng các chức năng chính.

**HIR-02 — Hạ tầng xử lý**

- **Ưu tiên:** Must-have — MVP.
- Máy chủ hoặc môi trường thực thi phải đáp ứng yêu cầu tài nguyên của ứng dụng web, backend, cơ sở dữ liệu và các thành phần AI được lựa chọn.
- Nếu mô hình AI được tự triển khai, môi trường phải đáp ứng yêu cầu phần cứng của mô hình đó.
- Cấu hình CPU, RAM, GPU và dung lượng lưu trữ cụ thể được xác định trong tài liệu kiến trúc và triển khai sau khi lựa chọn công nghệ.

### 3.1.3 Software Interfaces (APIs/Databases)

**SIR-01 — Tích hợp dịch vụ AI**

- **Ưu tiên:** Must-have — MVP.
- Backend phải có khả năng gửi yêu cầu xử lý đến dịch vụ AI được cấu hình.
- Dữ liệu đầu vào phải bao gồm thông tin cần thiết cho tác vụ, chẳng hạn câu hỏi, ngữ cảnh truy xuất và lịch sử hội thoại được phép sử dụng.
- Kết quả trả về phải được xử lý để phục vụ tạo câu trả lời hoặc xác minh trích dẫn.
- Hệ thống phải xử lý các trường hợp dịch vụ AI không phản hồi, trả lỗi hoặc trả về kết quả không sử dụng được.

**SIR-02 — Tích hợp nguồn dữ liệu pháp luật**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải có khả năng tiếp nhận dữ liệu pháp luật từ nguồn đã được nhóm lựa chọn.
- Phương thức tích hợp có thể là API, tải tài liệu hoặc thu thập dữ liệu từ các trang công khai, tùy điều kiện thực tế.
- Hệ thống phải lưu hoặc quản lý được thông tin nguồn cần thiết để truy xuất và kiểm tra lại căn cứ.
- SRS không bắt buộc phải có API chính thức nếu nguồn dữ liệu được lựa chọn không cung cấp API phù hợp.

**SIR-03 — Lưu trữ dữ liệu pháp luật**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải lưu trữ hoặc truy xuất được nội dung pháp luật và thông tin cấu trúc cần thiết cho các chức năng tìm kiếm, hỏi đáp và xác minh.
- Mô hình lưu trữ phải hỗ trợ tra cứu theo văn bản và truy xuất các đoạn nội dung liên quan khi kiến trúc được lựa chọn hỗ trợ hai cấp này.
- Công nghệ cơ sở dữ liệu cụ thể được xác định trong tài liệu thiết kế.

**SIR-04 — Lưu trữ tài khoản và hội thoại**

- **Ưu tiên:** Must-have đối với chức năng tài khoản và lịch sử được triển khai trong MVP.
- Khi có sử dụng tài khoản, hệ thống phải quản lý thông tin tài khoản và liên kết lịch sử hội thoại với đúng người dùng.
- Các thao tác đọc, tiếp tục hoặc xóa hội thoại phải được xử lý theo quyền truy cập.
- Nếu có dữ liệu sao lưu, chính sách lưu giữ và xóa dữ liệu sao lưu phải được xác định riêng.

**SIR-05 — Tích hợp dịch vụ AI dự phòng**

- **Ưu tiên:** Planned, trừ khi được triển khai và kiểm thử trong MVP.
- Hệ thống có thể được mở rộng để sử dụng dịch vụ AI dự phòng khi dịch vụ chính không khả dụng.
- Khi cả dịch vụ chính và dự phòng đều không sử dụng được, hệ thống phải thông báo rằng yêu cầu chưa thể xử lý.
- Không được coi cơ chế chuyển đổi dự phòng là đã hoàn thành nếu chưa kiểm thử được hành vi chuyển đổi và lỗi.

**SIR-06 — Tích hợp tài liệu do người dùng cung cấp**

- **Ưu tiên:** Planned.
- Hệ thống có thể được mở rộng để tiếp nhận tài liệu người dùng làm ngữ cảnh cho một yêu cầu.
- Nếu triển khai, hệ thống phải xác định rõ phạm vi sử dụng tài liệu, quyền truy cập, thời gian lưu giữ và cách xử lý tài liệu khi người dùng xóa dữ liệu.
- Chức năng này không phải tiêu chí nghiệm thu MVP nếu chưa được đưa vào phạm vi triển khai.

### 3.1.4 Communication Interfaces (Protocols)

**CIR-01 — Giao tiếp giữa trình duyệt và backend**

- **Ưu tiên:** Must-have — MVP.
- Trình duyệt và backend phải giao tiếp thông qua giao thức web phù hợp.
- Môi trường triển khai có truy cập qua mạng công cộng phải sử dụng HTTPS để bảo vệ dữ liệu trong quá trình truyền.
- Cơ chế xác thực và quản lý phiên phải phù hợp với phương án đăng nhập được triển khai.

**CIR-02 — Giao tiếp giữa backend và dịch vụ AI**

- **Ưu tiên:** Must-have — MVP.
- Backend phải gửi yêu cầu và nhận kết quả từ dịch vụ AI thông qua giao thức hoặc cơ chế tích hợp mà dịch vụ hỗ trợ.
- Hệ thống phải xử lý lỗi kết nối, lỗi xác thực, lỗi giới hạn yêu cầu và thời gian chờ vượt ngưỡng cấu hình.
- Thông tin xác thực dịch vụ AI không được hiển thị cho người dùng thông thường.

**CIR-03 — Giao tiếp với nguồn dữ liệu pháp luật**

- **Ưu tiên:** Must-have — MVP.
- Việc lấy dữ liệu từ nguồn bên ngoài phải tuân theo giao thức và điều kiện truy cập của nguồn đó.
- Hệ thống phải ghi nhận lỗi cập nhật để có thể theo dõi và xử lý.
- Khi nguồn dữ liệu không khả dụng, hệ thống không được xem lần cập nhật thất bại là một lần cập nhật thành công.

## 3.2 Software System Features & Functional Requirements

### 3.2.1 Feature A — Legal Q&A

**Mục tiêu:** Trả lời câu hỏi pháp lý bằng tiếng Việt, có căn cứ và có thể đối chiếu.

**FR-QA-01 — Tiếp nhận câu hỏi**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Nội dung câu hỏi; ngữ cảnh hội thoại được phép sử dụng; tài liệu bổ sung nếu chức năng này đã được triển khai.
- **Processing:** Kiểm tra đầu vào, xác định yêu cầu xử lý và chuyển câu hỏi đến pipeline phù hợp.
- **Outputs:** Yêu cầu hợp lệ được chuyển đến bước xử lý tiếp theo; đầu vào không hợp lệ được thông báo cho người dùng.

**FR-QA-02 — Truy xuất căn cứ pháp luật**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Câu hỏi và các thông tin ngữ cảnh liên quan.
- **Processing:** Truy xuất các văn bản hoặc đoạn nội dung pháp luật có khả năng liên quan đến câu hỏi; thực hiện xếp hạng hoặc lựa chọn ngữ cảnh theo khả năng của pipeline.
- **Outputs:** Tập căn cứ truy xuất được, bao gồm thông tin nguồn cần thiết để đối chiếu.
- Hệ thống không được mặc định rằng kết quả truy xuất luôn đầy đủ hoặc chính xác.

**FR-QA-03 — Tạo câu trả lời pháp lý**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Câu hỏi, ngữ cảnh hội thoại được phép sử dụng và căn cứ pháp luật đã truy xuất.
- **Processing:** Sử dụng mô hình AI để tạo câu trả lời phù hợp với câu hỏi và ngữ cảnh. Câu trả lời phải ưu tiên nội dung có căn cứ.
- **Outputs:** Câu trả lời bằng tiếng Việt, có phần giải thích và căn cứ pháp luật khi tìm được nguồn phù hợp.

**FR-QA-04 — Kiểm chứng câu trả lời sau sinh**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Câu trả lời được tạo và các căn cứ pháp luật liên quan.
- **Processing:** Thực hiện bước kiểm tra sau sinh theo pipeline được lựa chọn, nhằm phát hiện nhận định thiếu căn cứ, trích dẫn không phù hợp hoặc nội dung cần làm rõ.
- **Outputs:** Câu trả lời đã qua bước kiểm tra; nội dung cần chỉnh sửa, giới hạn hoặc từ chối kết luận được xử lý theo mức độ bằng chứng còn lại.
- Cách triển khai chi tiết có thể dựa trên định hướng của L-MARS nhưng không bắt buộc sao chép nguyên trạng kiến trúc của nghiên cứu.

**FR-QA-05 — Trả lời khi thiếu căn cứ**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Câu hỏi và kết quả truy xuất hoặc kiểm chứng không đủ để đưa ra kết luận đáng tin cậy.
- **Processing:** Xác định giới hạn của thông tin hiện có; yêu cầu làm rõ khi thiếu dữ kiện quan trọng.
- **Outputs:** Thông báo về thông tin còn thiếu hoặc căn cứ chưa đủ; đề nghị người dùng bổ sung dữ kiện khi phù hợp.
- Hệ thống không được tự tạo căn cứ hoặc đưa ra kết luận pháp lý chắc chắn khi không có đủ cơ sở hỗ trợ.

**FR-QA-06 — Trình bày căn cứ và nguồn**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Câu trả lời và dữ liệu nguồn.
- **Processing:** Liên kết các trích dẫn với thông tin văn bản hoặc đoạn nội dung nguồn tương ứng trong phạm vi có thể xác định.
- **Outputs:** Câu trả lời kèm thông tin văn bản, điều, khoản hoặc cấu trúc tương ứng và liên kết nguồn khi có.

**FR-QA-07 — Hỗ trợ hội thoại nhiều lượt**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Tin nhắn mới và lịch sử hội thoại được phép sử dụng.
- **Processing:** Kết hợp thông tin của lượt trao đổi hiện tại với ngữ cảnh cần thiết từ các lượt trước.
- **Outputs:** Câu trả lời phù hợp với ngữ cảnh hội thoại mà không yêu cầu người dùng lặp lại toàn bộ dữ kiện đã cung cấp khi các dữ kiện đó vẫn có sẵn.
- Hệ thống không được sử dụng lịch sử của người dùng khác làm ngữ cảnh.

### 3.2.2 Feature B — Legal Advice / Legal Explanation

**Mục tiêu:** Giải thích quy định pháp luật và hỗ trợ phân tích việc áp dụng quy định vào tình huống cụ thể.

**FR-AD-01 — Tiếp nhận tình huống pháp lý**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Mô tả tình huống, câu hỏi và các dữ kiện do người dùng cung cấp.
- **Processing:** Xác định vấn đề pháp lý có thể liên quan và nhận diện các dữ kiện cần thiết cho việc phân tích.
- **Outputs:** Yêu cầu phân tích được chuyển đến pipeline hoặc câu hỏi làm rõ khi thông tin chưa đủ.

**FR-AD-02 — Giải thích và áp dụng quy định**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Tình huống, quy định pháp luật được truy xuất và ngữ cảnh liên quan.
- **Processing:** Giải thích quy định và phân tích mối liên hệ giữa quy định với dữ kiện được cung cấp.
- **Outputs:** Phần giải thích và nhận định có căn cứ, kèm các giới hạn nếu dữ kiện chưa đủ.
- Hệ thống không được trình bày giả định chưa được người dùng xác nhận như sự thật của tình huống.

**FR-AD-03 — Hỗ trợ phân tích phương án**

- **Ưu tiên:** Planned hoặc giới hạn theo năng lực MVP.
- **Inputs:** Tình huống, mục tiêu của người dùng và căn cứ pháp luật liên quan.
- **Processing:** Khi có đủ căn cứ, hệ thống có thể nêu các phương án xử lý có thể cân nhắc, hệ quả pháp lý có khả năng phát sinh và bước tiếp theo cần xem xét.
- **Outputs:** Phân tích tham khảo có nêu điều kiện, giới hạn và căn cứ.
- Kết quả không thay thế quyết định chuyên môn của luật sư hoặc cơ quan có thẩm quyền.

**FR-AD-04 — Yêu cầu làm rõ dữ kiện**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Tình huống có thông tin thiếu, mâu thuẫn hoặc chưa rõ.
- **Processing:** Xác định các dữ kiện có ảnh hưởng đáng kể đến việc áp dụng quy định.
- **Outputs:** Câu hỏi làm rõ hoặc thông báo về giới hạn của kết luận.
- Hệ thống không được tự suy diễn dữ kiện trọng yếu chỉ để tạo ra một câu trả lời hoàn chỉnh.

### 3.2.3 Feature C — Legal Citation Verification

**Mục tiêu:** Kiểm tra mức độ hỗ trợ của văn bản pháp luật đối với một trích dẫn hoặc nhận định pháp lý.

**FR-CV-01 — Tiếp nhận yêu cầu xác minh**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Trích dẫn, nhận định pháp lý hoặc đoạn nội dung cần kiểm tra.
- **Processing:** Xác định nội dung cần đối chiếu và thông tin nguồn được cung cấp nếu có.
- **Outputs:** Yêu cầu xác minh được tiếp nhận; thông báo nếu đầu vào không đủ để xác định đối tượng kiểm tra.

**FR-CV-02 — Đối chiếu văn bản và nội dung nguồn**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Trích dẫn hoặc nhận định cần kiểm tra; dữ liệu pháp luật có liên quan.
- **Processing:** Tìm văn bản, điều, khoản hoặc đoạn nội dung phù hợp; đối chiếu nội dung trích dẫn với nội dung nguồn có thể truy xuất.
- **Outputs:** Kết quả đối chiếu và thông tin nguồn được tìm thấy.

**FR-CV-03 — Đánh giá mức độ hỗ trợ của căn cứ**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Nội dung cần xác minh và kết quả đối chiếu.
- **Processing:** Đánh giá liệu nguồn có hỗ trợ nhận định, chỉ hỗ trợ một phần, không tìm thấy hỗ trợ hoặc chưa đủ thông tin để kết luận.
- **Outputs:** Kết quả xác minh có giải thích và căn cứ đối chiếu.
- Việc không tìm thấy nguồn hỗ trợ không được tự động diễn giải thành kết luận rằng nhận định sai.

**FR-CV-04 — Kiểm tra hiệu lực và thời điểm áp dụng**

- **Ưu tiên:** Must-have ở mức dữ liệu sẵn có — MVP.
- **Inputs:** Văn bản hoặc trích dẫn cần xác minh và thông tin thời điểm liên quan.
- **Processing:** Đối chiếu thông tin về hiệu lực, sửa đổi, thay thế hoặc thời điểm áp dụng nếu dữ liệu đã có.
- **Outputs:** Thông tin trạng thái pháp lý có căn cứ hoặc cảnh báo rằng trạng thái chưa xác định được.
- Hệ thống không được khẳng định một văn bản còn hiệu lực khi không có đủ dữ liệu hỗ trợ.

**FR-CV-05 — Trả kết quả khi xác minh không thành công**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Kết quả đối chiếu thiếu hoặc không đủ tin cậy.
- **Processing:** Xác định phần nào đã được kiểm tra và phần nào chưa thể kết luận.
- **Outputs:** Phần kết quả có thể xác minh, kèm giới hạn; hoặc từ chối đưa ra kết luận khi căn cứ còn lại không đủ.
- Hệ thống phải giải thích được lý do không thể kết luận khi thông tin này có thể xác định.

### 3.2.4 Feature D — Conversation Management

**FR-CH-01 — Tạo hội thoại**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu tạo hội thoại mới.
- **Processing:** Khởi tạo một hội thoại và gắn hội thoại với tài khoản hoặc phiên phù hợp.
- **Outputs:** Hội thoại mới sẵn sàng nhận tin nhắn.

**FR-CH-02 — Tiếp tục và xem lại hội thoại**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu mở hội thoại và tin nhắn mới.
- **Processing:** Kiểm tra quyền truy cập, tải dữ liệu được phép và xử lý tin nhắn tiếp theo.
- **Outputs:** Nội dung hội thoại được hiển thị và tin nhắn mới được xử lý theo luồng hỏi đáp.

**FR-CH-03 — Xóa hội thoại**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu xóa hội thoại.
- **Processing:** Kiểm tra quyền và thực hiện xóa khỏi giao diện cùng dữ liệu chính theo chính sách được triển khai.
- **Outputs:** Hội thoại không còn xuất hiện trong danh sách hoặc dữ liệu chính có thể truy cập theo chức năng thông thường.
- Dữ liệu sao lưu, nếu có, được xử lý theo chính sách lưu giữ và xóa dữ liệu đã xác định; việc xóa trên giao diện không đồng nghĩa dữ liệu đã lập tức biến mất khỏi mọi bản sao lưu.

### 3.2.5 Feature E — Authentication and Access Control

**FR-AU-01 — Đăng nhập cho luật sư**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Thông tin xác thực của tài khoản luật sư.
- **Processing:** Xác minh thông tin đăng nhập và trạng thái tài khoản.
- **Outputs:** Cho phép truy cập khi xác thực thành công; từ chối truy cập khi thông tin không hợp lệ hoặc tài khoản không được phép sử dụng.
- Tài khoản luật sư dự kiến được cấp hoặc quản lý bởi quản trị viên, có thể thông qua quy trình thủ công.

**FR-AU-02 — Phân quyền theo vai trò**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu truy cập chức năng và thông tin vai trò của người dùng.
- **Processing:** Kiểm tra quyền đối với chức năng, hội thoại và dữ liệu liên quan.
- **Outputs:** Chỉ cho phép thao tác được cấp quyền; từ chối thao tác không được phép.

**FR-AU-03 — Truy cập của người dùng phổ thông**

- **Ưu tiên:** Must-have đối với phương án truy cập được lựa chọn cho MVP.
- Hệ thống có thể cho phép người dùng phổ thông sử dụng mà không cần tài khoản nếu phương án triển khai hỗ trợ.
- Nếu người dùng không đăng nhập, hệ thống phải giới hạn dữ liệu và chức năng theo chính sách phiên tương ứng.
- Nếu yêu cầu đăng nhập được áp dụng cho mọi người dùng, hệ thống phải thực thi xác thực trước khi cho phép sử dụng các chức năng cần bảo vệ.

**FR-AU-04 — Bảo vệ dữ liệu giữa các tài khoản**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu truy cập dữ liệu hội thoại hoặc tài khoản.
- **Processing:** Xác định chủ sở hữu và kiểm tra quyền truy cập.
- **Outputs:** Chỉ trả về dữ liệu thuộc phạm vi được phép truy cập.

### 3.2.6 Feature F — Legal Data Management

**FR-DM-01 — Tiếp nhận dữ liệu pháp luật**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Tài liệu hoặc dữ liệu pháp luật từ nguồn đã lựa chọn.
- **Processing:** Tiếp nhận, phân tích cấu trúc và chuẩn hóa dữ liệu trong phạm vi hỗ trợ.
- **Outputs:** Dữ liệu được lưu hoặc chuyển sang bước xử lý tiếp theo; lỗi tiếp nhận được ghi nhận.

**FR-DM-02 — Quản lý thông tin văn bản**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải quản lý được các trường thông tin cần thiết nếu có trong nguồn dữ liệu, bao gồm:
    - Tên hoặc số hiệu văn bản.
    - Cơ quan ban hành.
    - Ngày ban hành và các mốc thời gian liên quan.
    - Thông tin hiệu lực, sửa đổi hoặc thay thế nếu có.
    - URL nguồn và thời điểm thu thập hoặc cập nhật.
    - Cấu trúc điều, khoản hoặc đoạn nội dung phục vụ trích dẫn.
- Hệ thống không được tự coi dữ liệu thiếu là dữ liệu đã xác minh.

**FR-DM-03 — Cập nhật dữ liệu**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Yêu cầu cập nhật theo lịch hoặc thao tác kích hoạt cập nhật.
- **Processing:** Thu thập dữ liệu mới, xử lý dữ liệu và cập nhật kho dữ liệu theo quy trình đã triển khai.
- **Outputs:** Trạng thái thành công hoặc thất bại, cùng thông tin lỗi cần thiết.
- Hướng cập nhật dữ liệu là hằng ngày; tần suất thực tế phải phù hợp với khả năng nguồn dữ liệu và hạ tầng được triển khai.

**FR-DM-04 — Xử lý lỗi cập nhật**

- **Ưu tiên:** Must-have — MVP.
- **Inputs:** Lỗi thu thập, phân tích hoặc lưu trữ dữ liệu.
- **Processing:** Ghi nhận lỗi và bảo vệ dữ liệu đã cập nhật thành công trước đó khỏi bị ghi đè bởi một lần cập nhật thất bại.
- **Outputs:** Dữ liệu gần nhất được cập nhật thành công tiếp tục khả dụng trong phạm vi hệ thống cho phép; lỗi được ghi nhận để xử lý hoặc thử lại.

**FR-DM-05 — Quản lý hiệu lực và lịch sử pháp lý**

- **Ưu tiên:** Must-have ở mức dữ liệu nguồn hỗ trợ — MVP; mức tự động hóa nâng cao có thể là Planned.
- Hệ thống cần lưu hoặc truy xuất thông tin về hiệu lực, sửa đổi, thay thế và thời điểm áp dụng khi nguồn dữ liệu cung cấp.
- Nếu không xác định được trạng thái của văn bản, hệ thống phải giữ trạng thái chưa xác định thay vì tự khẳng định hiệu lực.
- Khả năng tự động suy ra toàn bộ quan hệ lịch sử pháp lý phải được đánh giá riêng và không được mặc định là hoàn thành trong MVP.

### 3.2.7 Feature G — Administration and AI Evaluation

**FR-ADMN-01 — Theo dõi cập nhật dữ liệu**

- **Ưu tiên:** Must-have ở mức tối thiểu — MVP.
- Quản trị viên có thể xem trạng thái hoặc lịch sử cập nhật dữ liệu trong phạm vi chức năng được triển khai.
- Thông tin hiển thị phải đủ để nhận biết lần cập nhật thành công, thất bại hoặc chưa hoàn thành.

**FR-ADMN-02 — Kích hoạt hoặc thử lại cập nhật**

- **Ưu tiên:** Must-have nếu chức năng quản trị cập nhật được triển khai trong MVP.
- Quản trị viên có thể kích hoạt hoặc thử lại một tác vụ cập nhật theo quyền được cấp.
- Hệ thống phải ghi nhận kết quả thực thi và không được báo thành công nếu tác vụ thất bại.

**FR-ADMN-03 — Theo dõi lỗi hệ thống**

- **Ưu tiên:** Must-have — MVP.
- Quản trị viên có thể xem các lỗi hệ thống cần thiết cho hoạt động bảo trì.
- Nội dung lỗi không được hiển thị thông tin bí mật hoặc dữ liệu cá nhân không cần thiết.

**FR-ADMN-04 — Đánh giá chất lượng AI**

- **Ưu tiên:** Must-have ở mức đánh giá phù hợp nguồn lực MVP.
- Nhóm phát triển hoặc quản trị viên được phân quyền có thể thực hiện hoặc theo dõi việc đánh giá AI trên bộ dữ liệu đánh giá đã chọn.
- Kết quả cần hỗ trợ xem xét độ đúng của căn cứ pháp lý, mức độ phù hợp với tình huống và chất lượng diễn đạt.
- Việc tự động hóa toàn bộ quy trình đánh giá có thể được triển khai theo từng giai đoạn.

**FR-ADMN-05 — Quản lý tài khoản luật sư**

- **Ưu tiên:** Must-have ở mức tối thiểu — MVP.
- Quản trị viên được phép tạo, cấp quyền hoặc quản lý trạng thái tài khoản luật sư theo quy trình được triển khai.
- Các thao tác quản trị tài khoản phải được giới hạn cho người có quyền phù hợp.

**FR-ADMN-06 — Quản lý dữ liệu dùng cho đánh giá**

- **Ưu tiên:** Must-have về nguyên tắc bảo vệ dữ liệu; các cơ chế tự động hóa nâng cao có thể là Planned.
- Dữ liệu được sử dụng cho đánh giá AI phải nằm trong phạm vi được phép sử dụng.
- Nhóm phát triển không được mặc định sử dụng hội thoại thực tế của người dùng để cải tiến sản phẩm.
- Dữ liệu demo hoặc thử nghiệm có thể được sử dụng cho mục tiêu cải tiến theo phạm vi đã xác định và chính sách thông báo, bảo vệ dữ liệu phù hợp.
- Khi khả thi, thông tin nhận dạng phải được giảm thiểu hoặc ẩn danh trước khi sử dụng dữ liệu cho đánh giá chất lượng.

## 3.3 Software Non-Functional Requirements

### 3.3.1 Performance Requirements

**NFR-PER-01 — Thời gian phản hồi**

- **Ưu tiên:** Goal — MVP, không phải ngưỡng nghiệm thu cứng.
- Thời gian phản hồi dưới 10 giây là mục tiêu ban đầu cho thử nghiệm.
- Thời gian phản hồi phụ thuộc vào mô hình AI, độ phức tạp truy vấn, độ trễ truy xuất và hạ tầng.
- Nhóm cần đo lường thời gian phản hồi trên các luồng kiểm thử đại diện để đánh giá khả năng đáp ứng.
- Không khẳng định mọi yêu cầu đều phải hoàn thành trong dưới 10 giây khi chưa có kết quả thử nghiệm chứng minh.

**NFR-PER-02 — Khả năng mở rộng**

- **Ưu tiên:** Planned.
- Kiến trúc cần cho phép mở rộng khi số lượng người dùng, dữ liệu pháp luật hoặc thành phần AI tăng lên.
- Các giới hạn về số người dùng đồng thời và năng lực xử lý sẽ được xác định khi có phương án triển khai và dữ liệu thử nghiệm phù hợp.

**NFR-PER-03 — Cập nhật dữ liệu**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống cần hỗ trợ định hướng cập nhật dữ liệu hằng ngày.
- Khi nguồn dữ liệu không khả dụng hoặc quá trình cập nhật thất bại, hệ thống phải giữ được dữ liệu gần nhất đã cập nhật thành công trong phạm vi lưu trữ được triển khai.

**NFR-PER-04 — Khả năng phục hồi dịch vụ AI**

- **Ưu tiên:** Must-have đối với xử lý lỗi; tự động chuyển đổi dự phòng là Planned nếu chưa triển khai.
- Khi dịch vụ AI không khả dụng, hệ thống phải xử lý lỗi và thông báo rằng yêu cầu chưa được xử lý.
- Nếu cơ chế dự phòng đã được triển khai, kết quả kiểm thử phải xác nhận hành vi chuyển đổi và xử lý lỗi tương ứng.

### 3.3.2 Security & Data Protection Requirements

**NFR-SEC-01 — Xác thực và phân quyền**

- **Ưu tiên:** Must-have — MVP.
- Các chức năng yêu cầu tài khoản phải xác thực người dùng.
- Quyền truy cập dữ liệu và chức năng phải được kiểm tra tại backend, không chỉ dựa vào việc ẩn hoặc hiện thành phần trên giao diện.

**NFR-SEC-02 — Bảo vệ dữ liệu khi truyền**

- **Ưu tiên:** Must-have — MVP.
- Dữ liệu truyền qua mạng công cộng phải được bảo vệ bằng HTTPS.
- Các kết nối đến dịch vụ bên ngoài phải sử dụng cơ chế bảo vệ phù hợp với khả năng của dịch vụ.

**NFR-SEC-03 — Bảo vệ thông tin xác thực**

- **Ưu tiên:** Must-have — MVP.
- Thông tin xác thực dịch vụ AI, cơ sở dữ liệu và thành phần nội bộ không được công khai trong giao diện người dùng hoặc mã nguồn phía trình duyệt.
- Bí mật cấu hình phải được quản lý theo cơ chế phù hợp với môi trường triển khai.
- Nội dung log không được chứa bí mật xác thực.

**NFR-SEC-04 — Giảm thiểu dữ liệu gửi đến AI**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống chỉ được gửi đến dịch vụ AI những dữ liệu cần thiết cho tác vụ.
- Trước khi sử dụng dịch vụ AI bên ngoài, nhóm phải xem xét điều kiện bảo vệ dữ liệu và tính phù hợp của dịch vụ.
- Không gửi dữ liệu không cần thiết chỉ để tăng độ dài ngữ cảnh hoặc phục vụ mục đích chưa được xác định.

**NFR-SEC-05 — Giới hạn quyền truy cập của quản trị viên**

- **Ưu tiên:** Must-have — MVP.
- Quyền quản trị phải giới hạn theo nhiệm vụ cần thực hiện.
- Quản trị viên không được mặc nhiên có quyền đọc toàn bộ nội dung hội thoại chỉ vì có quyền quản trị hệ thống.
- Khi cần truy cập dữ liệu phục vụ xử lý lỗi hoặc đánh giá, phạm vi dữ liệu phải được giới hạn và bảo vệ phù hợp.

**NFR-SEC-06 — Bảo vệ dữ liệu hội thoại và lịch sử**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải giới hạn truy cập dữ liệu hội thoại theo quyền của người dùng.
- Việc xóa hội thoại phải loại bỏ dữ liệu khỏi giao diện và kho dữ liệu chính theo hành vi đã xác định.
- Chính sách lưu giữ dữ liệu sao lưu, nếu có, phải được xác định để tránh tuyên bố sai về việc xóa hoàn toàn dữ liệu.

**NFR-SEC-07 — Bảo vệ log và dữ liệu đánh giá**

- **Ưu tiên:** Must-have — MVP.
- Log phải phục vụ việc xử lý lỗi và theo dõi các sự kiện quan trọng, bao gồm cập nhật dữ liệu.
- Log không được chứa dữ liệu nhạy cảm hoặc nội dung nhận dạng không cần thiết.
- Dữ liệu phục vụ đánh giá AI phải được quản lý theo phạm vi sử dụng đã cho phép; việc ẩn danh hoặc giảm thiểu dữ liệu cần được áp dụng khi khả thi.

**NFR-SEC-08 — Kiểm soát truy cập không hợp lệ**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải từ chối yêu cầu truy cập dữ liệu hoặc chức năng không được cấp quyền.
- Lỗi xác thực hoặc phân quyền không được làm lộ dữ liệu thuộc người dùng khác.

**NFR-SEC-09 — Quyền sử dụng dữ liệu và tuân thủ**

- **Ưu tiên:** Must-have về quy trình lựa chọn dữ liệu.
- Nhóm phải xác định nguồn dữ liệu được sử dụng và xem xét điều kiện truy cập, quyền sử dụng và các yêu cầu pháp lý liên quan trước khi tích hợp.
- Các nghĩa vụ pháp lý hoặc chính sách cụ thể cần được xác nhận khi nguồn dữ liệu và dịch vụ triển khai được chốt; SRS không mặc định rằng mọi dữ liệu công khai đều được phép sử dụng theo mọi hình thức.

### 3.3.3 Usability & Software Quality Attributes

**NFR-QUA-01 — Tính đúng đắn của căn cứ pháp lý**

- **Ưu tiên:** Highest — MVP.
- Hệ thống phải ưu tiên tính đúng đắn của căn cứ pháp lý và mức độ hỗ trợ của căn cứ đối với nhận định.
- Câu trả lời có căn cứ không đủ hoặc chưa được kiểm chứng phải được giới hạn, làm rõ hoặc từ chối kết luận khi cần thiết.
- Đây là ưu tiên chất lượng cao nhất của sản phẩm.

**NFR-QUA-02 — Tính phù hợp với tình huống**

- **Ưu tiên:** High — MVP.
- Hệ thống phải sử dụng dữ kiện do người dùng cung cấp để phân tích tình huống.
- Không được tự thêm dữ kiện quan trọng hoặc bỏ qua mâu thuẫn có ảnh hưởng đáng kể đến kết luận mà không nêu giới hạn.

**NFR-QUA-03 — Chất lượng diễn đạt**

- **Ưu tiên:** High — MVP.
- Câu trả lời phải bằng tiếng Việt, dễ đọc và có cấu trúc phù hợp với câu hỏi.
- Người dùng phổ thông cần có khả năng hiểu phần kết luận và căn cứ chính.
- Nội dung phân tích chuyên sâu có thể dài hơn khi phù hợp với nhu cầu của luật sư.

**NFR-QUA-04 — Tính đầy đủ**

- **Ưu tiên:** Medium — MVP.
- Câu trả lời cần bao gồm những căn cứ và giới hạn quan trọng đã xác định được.
- Hệ thống không được hy sinh tính đúng đắn để tạo ra câu trả lời có vẻ đầy đủ.
- Thiếu sót về thông tin cần được đánh giá dựa trên mức độ ảnh hưởng đến kết luận.

**NFR-QUA-05 — Tính minh bạch về độ tin cậy**

- **Ưu tiên:** Highest — MVP.
- Hệ thống phải thông báo khi không đủ căn cứ, không xác định được hiệu lực hoặc không thể xác minh một nhận định.
- Hành vi từ chối kết luận có giải thích phù hợp được xem là hành vi đúng khi bằng chứng không đủ.

**NFR-QUA-06 — Khả năng kiểm chứng**

- **Ưu tiên:** Highest — MVP.
- Các trích dẫn pháp lý cần có đủ thông tin để người dùng tìm lại nguồn khi dữ liệu hỗ trợ.
- Kết quả xác minh phải giải thích mối liên hệ giữa nội dung cần kiểm tra và căn cứ được sử dụng trong phạm vi pipeline hỗ trợ.

**NFR-QUA-07 — Khả năng bảo trì**

- **Ưu tiên:** Must-have ở mức phù hợp MVP.
- Các thành phần truy xuất dữ liệu, gọi AI, quản lý hội thoại và quản trị nên được tổ chức sao cho có thể sửa đổi hoặc thay thế mà không cần thay đổi toàn bộ hệ thống.
- Chi tiết phân chia module được xác định trong tài liệu kiến trúc.

**NFR-QUA-08 — Khả năng quan sát và chẩn đoán lỗi**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải ghi nhận các lỗi quan trọng và trạng thái cập nhật dữ liệu để hỗ trợ chẩn đoán.
- Thông tin phục vụ chẩn đoán phải được cân bằng với yêu cầu bảo vệ dữ liệu.

**NFR-QUA-09 — Khả năng kiểm thử**

- **Ưu tiên:** Must-have — MVP.
- Các chức năng chính phải có thể được kiểm thử thông qua đầu vào xác định và kết quả mong đợi.
- Các luồng tích hợp cần có khả năng kiểm thử lỗi hoặc tình huống dịch vụ ngoài không khả dụng.
- Chất lượng AI phải được đánh giá bằng bộ dữ liệu và tiêu chí phù hợp với nguồn lực của nhóm.

## 3.4 Software Design & Technology Constraints

**CON-01 — Ngôn ngữ sản phẩm**

- **Ưu tiên:** Must-have — MVP.
- Ngôn ngữ mặc định của giao diện và câu trả lời là tiếng Việt.
- SRS không yêu cầu hỗ trợ ngôn ngữ khác trong MVP.

**CON-02 — Phương pháp xử lý AI**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải sử dụng cơ chế AI phù hợp để hỗ trợ hỏi đáp pháp lý và xác minh trích dẫn.
- Pipeline dự kiến bao gồm truy xuất dữ liệu, lựa chọn hoặc xếp hạng ngữ cảnh, sinh câu trả lời và kiểm tra sau sinh.
- Chi tiết thuật toán, mô hình, framework và cách phối hợp các tác nhân được xác định trong tài liệu kiến trúc và kế hoạch triển khai.

**CON-03 — Định hướng tham khảo L-MARS**

- **Ưu tiên:** Constraint về định hướng thiết kế.
- L-MARS được sử dụng làm tài liệu tham khảo về quy trình và kiến trúc.
- Hệ thống không bắt buộc tái tạo đầy đủ mô hình hoặc kết quả của L-MARS.
- Các thành phần không phù hợp với phạm vi, dữ liệu hoặc tài nguyên MVP có thể được điều chỉnh.

**CON-04 — Lựa chọn dịch vụ AI**

- **Ưu tiên:** Must-have — MVP.
- Nhóm ưu tiên xem xét mô hình mã nguồn mở hoặc phương án tự triển khai khi phù hợp với tài nguyên và chất lượng yêu cầu.
- Dịch vụ AI thương mại có thể được sử dụng nếu đáp ứng điều kiện kỹ thuật và bảo vệ dữ liệu phù hợp.
- Việc lựa chọn cuối cùng phải được ghi nhận trong tài liệu kiến trúc hoặc tài liệu triển khai.

**CON-05 — Công nghệ triển khai**

- **Ưu tiên:** Must-have về quản lý cấu hình.
- Công nghệ frontend, backend, cơ sở dữ liệu, vector store, framework AI và hạ tầng phải được ghi nhận trong tài liệu thiết kế thực tế.
- SRS không tự ấn định một công nghệ chưa được nhóm xác nhận.
- Các công nghệ được lựa chọn phải hỗ trợ các giao diện và hành vi bắt buộc trong SRS.

**CON-06 — Ràng buộc dữ liệu pháp luật**

- **Ưu tiên:** Must-have — MVP.
- Hệ thống phải duy trì thông tin nguồn cần thiết để phục vụ truy xuất và đối chiếu.
- Dữ liệu thiếu, lỗi hoặc không xác định được trạng thái pháp lý phải được xử lý minh bạch.
- Việc mở rộng sang nguồn dữ liệu mới phải xem xét khả năng tương thích và điều kiện sử dụng của nguồn.

**CON-07 — Giới hạn phạm vi MVP**

- **Ưu tiên:** Must-have — quản lý phạm vi.
- Yêu cầu được đánh dấu Must-have — MVP là cơ sở đánh giá phạm vi tối thiểu, với điều kiện đã được triển khai và có tiêu chí kiểm thử.
- Yêu cầu được đánh dấu Planned không phải tiêu chí nghiệm thu MVP.
- Các yêu cầu Planned phải được xem xét lại trước khi đưa vào phiên bản tiếp theo.

**CON-08 — Thời gian và tài nguyên dự án**

- **Ưu tiên:** Constraint.
- Việc triển khai phải phù hợp với thời gian phát triển khoảng hai tháng và nguồn lực nhóm hiện có.
- Các chức năng nâng cao có thể được chia giai đoạn dựa trên độ ưu tiên, kết quả đánh giá và khả năng tích hợp.
- Việc chưa triển khai một yêu cầu Planned không được xem là lỗi nghiệm thu MVP.

# 4. Verification & Validation Matrix

## 4.1 Phương pháp xác minh

Các yêu cầu được xác minh bằng một hoặc nhiều phương pháp:

- **Inspection:** Kiểm tra tài liệu, cấu hình, giao diện hoặc cấu trúc dữ liệu.
- **Test:** Thực thi tình huống kiểm thử với đầu vào và kết quả mong đợi.
- **Analysis:** Phân tích log, số liệu, kết quả đo lường hoặc báo cáo đánh giá.
- **Demonstration:** Trình diễn luồng sử dụng thực tế để xác nhận hành vi.

Các phương pháp đánh giá chất lượng AI cần kết hợp kiểm tra tự động và rà soát nội dung khi phù hợp. Kết quả AI không nên chỉ được đánh giá bằng việc hệ thống có trả lời hay không.

## 4.2 Ma trận kiểm thử yêu cầu

| Requirement ID | Nội dung yêu cầu | Phương pháp xác minh | Kết quả mong đợi | Test Case ID | Ưu tiên |
| --- | --- | --- | --- | --- | --- |
| UIR-01 | Giao diện hội thoại | Demonstration | Người dùng nhập và xem được nội dung trao đổi | TC-UI-01 | Must-have |
| UIR-02 | Hiển thị câu trả lời và căn cứ | Test / Inspection | Câu trả lời hiển thị căn cứ và nguồn khi dữ liệu hỗ trợ | TC-UI-02 | Must-have |
| UIR-03 | Hiển thị kết quả xác minh | Test | Kết quả thể hiện nội dung kiểm tra, căn cứ và giới hạn | TC-UI-03 | Must-have |
| UIR-04 | Cảnh báo giới hạn AI | Test | Trường hợp thiếu căn cứ có thông báo phù hợp | TC-UI-04 | Must-have |
| UIR-05 | Sao chép và mở nguồn | Test | Thao tác hoạt động đúng với nội dung hoặc liên kết được cung cấp | TC-UI-05 | Must-have |
| UIR-06 | Quản lý hội thoại | Test | Tạo, xem, tiếp tục và xóa hội thoại theo quyền | TC-UI-06 | Must-have |
| UIR-07 | Giao diện quản trị | Demonstration | Các chức năng quản trị đã triển khai có thể sử dụng | TC-UI-07 | Must-have tối thiểu |
| HIR-01 | Hỗ trợ trình duyệt máy tính | Test | Luồng chính hoạt động trên môi trường trình duyệt được hỗ trợ | TC-HW-01 | Must-have |
| HIR-02 | Môi trường thực thi | Inspection / Analysis | Cấu hình thực tế đáp ứng yêu cầu của các thành phần được triển khai | TC-HW-02 | Must-have |
| SIR-01 | Tích hợp dịch vụ AI | Test | Yêu cầu và kết quả AI được trao đổi đúng; lỗi được xử lý | TC-IF-01 | Must-have |
| SIR-02 | Tích hợp nguồn pháp luật | Test | Dữ liệu từ nguồn đã chọn được tiếp nhận hoặc lỗi được ghi nhận | TC-IF-02 | Must-have |
| SIR-03 | Lưu trữ dữ liệu pháp luật | Test / Inspection | Dữ liệu có thể được lưu và truy xuất theo chức năng triển khai | TC-IF-03 | Must-have |
| SIR-04 | Lưu trữ tài khoản và hội thoại | Test | Dữ liệu được liên kết và truy xuất đúng theo quyền | TC-IF-04 | Must-have |
| SIR-05 | AI dự phòng | Test | Nếu triển khai, hệ thống chuyển sang phương án dự phòng và xử lý lỗi đúng | TC-IF-05 | Planned |
| SIR-06 | Tài liệu người dùng | Test | Nếu triển khai, tài liệu được sử dụng đúng phạm vi và quyền | TC-IF-06 | Planned |
| CIR-01 | Giao tiếp web an toàn | Inspection / Test | Kết nối ngoài hệ thống sử dụng HTTPS trong môi trường triển khai phù hợp | TC-COM-01 | Must-have |
| CIR-02 | Giao tiếp dịch vụ AI | Test | Lỗi kết nối và xác thực được xử lý, không lộ thông tin bí mật | TC-COM-02 | Must-have |
| CIR-03 | Giao tiếp nguồn pháp luật | Test | Lỗi nguồn dữ liệu được ghi nhận; không báo thành công sai | TC-COM-03 | Must-have |
| FR-QA-01 | Tiếp nhận câu hỏi | Test | Đầu vào hợp lệ được tiếp nhận, đầu vào không hợp lệ được xử lý | TC-QA-01 | Must-have |
| FR-QA-02 | Truy xuất căn cứ | Test / Analysis | Trả về các căn cứ liên quan trong phạm vi dữ liệu và pipeline | TC-QA-02 | Must-have |
| FR-QA-03 | Tạo câu trả lời | Test | Có câu trả lời phù hợp với câu hỏi và ngữ cảnh | TC-QA-03 | Must-have |
| FR-QA-04 | Kiểm chứng sau sinh | Test / Analysis | Nội dung thiếu căn cứ được phát hiện hoặc xử lý theo năng lực pipeline | TC-QA-04 | Must-have |
| FR-QA-05 | Xử lý thiếu căn cứ | Test | Hệ thống nêu giới hạn hoặc yêu cầu bổ sung thông tin, không tự suy đoán kết luận | TC-QA-05 | Must-have |
| FR-QA-06 | Hiển thị nguồn | Test | Trích dẫn và nguồn được hiển thị khi dữ liệu hỗ trợ | TC-QA-06 | Must-have |
| FR-QA-07 | Hội thoại nhiều lượt | Test | Câu trả lời sử dụng đúng ngữ cảnh được phép | TC-QA-07 | Must-have |
| FR-AD-01 | Tiếp nhận tình huống | Test | Tình huống được xử lý hoặc yêu cầu làm rõ khi cần | TC-AD-01 | Must-have |
| FR-AD-02 | Giải thích và áp dụng luật | Test / Analysis | Phân tích có liên hệ với dữ kiện và căn cứ truy xuất | TC-AD-02 | Must-have |
| FR-AD-03 | Phân tích phương án | Test / Review | Nếu triển khai, phương án có căn cứ và nêu giới hạn | TC-AD-03 | Planned / giới hạn MVP |
| FR-AD-04 | Làm rõ dữ kiện | Test | Câu hỏi làm rõ xuất hiện khi thiếu dữ kiện quan trọng | TC-AD-04 | Must-have |
| FR-CV-01 | Tiếp nhận yêu cầu xác minh | Test | Trích dẫn hoặc nhận định được tiếp nhận đúng | TC-CV-01 | Must-have |
| FR-CV-02 | Đối chiếu nguồn | Test | Tìm và hiển thị nội dung nguồn có thể đối chiếu | TC-CV-02 | Must-have |
| FR-CV-03 | Đánh giá mức độ hỗ trợ | Test / Review | Phân biệt được các kết quả có hỗ trợ, hỗ trợ một phần hoặc chưa đủ bằng chứng theo năng lực triển khai | TC-CV-03 | Must-have |
| FR-CV-04 | Kiểm tra hiệu lực | Test | Hiển thị thông tin có căn cứ hoặc trạng thái chưa xác định | TC-CV-04 | Must-have |
| FR-CV-05 | Xử lý xác minh thất bại | Test | Trả phần có thể xác minh hoặc từ chối kết luận khi thiếu căn cứ | TC-CV-05 | Must-have |
| FR-CH-01 | Tạo hội thoại | Test | Hội thoại mới được tạo đúng | TC-CH-01 | Must-have |
| FR-CH-02 | Tiếp tục và xem lại | Test | Hội thoại được mở và tiếp tục theo quyền | TC-CH-02 | Must-have |
| FR-CH-03 | Xóa hội thoại | Test / Inspection | Hội thoại biến mất khỏi giao diện và dữ liệu chính theo chính sách | TC-CH-03 | Must-have |
| FR-AU-01 | Đăng nhập luật sư | Test | Chỉ tài khoản hợp lệ được phép đăng nhập | TC-AU-01 | Must-have |
| FR-AU-02 | Phân quyền | Test | Tài khoản chỉ sử dụng được chức năng được cấp quyền | TC-AU-02 | Must-have |
| FR-AU-03 | Truy cập người dùng phổ thông | Test | Hành vi xác thực phù hợp phương án MVP đã chọn | TC-AU-03 | Must-have theo phương án |
| FR-AU-04 | Cách ly dữ liệu tài khoản | Test | Người dùng không thể truy cập hội thoại của người khác | TC-AU-04 | Must-have |
| FR-DM-01 | Tiếp nhận dữ liệu | Test | Dữ liệu hợp lệ được tiếp nhận; lỗi được ghi nhận | TC-DM-01 | Must-have |
| FR-DM-02 | Quản lý metadata | Inspection / Test | Trường dữ liệu khả dụng được lưu và truy xuất đúng | TC-DM-02 | Must-have |
| FR-DM-03 | Cập nhật dữ liệu | Test | Cập nhật cho kết quả thành công hoặc thất bại rõ ràng | TC-DM-03 | Must-have |
| FR-DM-04 | Bảo vệ dữ liệu khi cập nhật lỗi | Test | Dữ liệu thành công trước đó không bị thay thế sai bởi lần cập nhật lỗi | TC-DM-04 | Must-have |
| FR-DM-05 | Trạng thái pháp lý | Test / Review | Trạng thái được thể hiện theo dữ liệu; thiếu dữ liệu thì không khẳng định | TC-DM-05 | Must-have / Planned theo mức tự động hóa |
| FR-ADMN-01 | Theo dõi cập nhật | Test | Có thể xem trạng thái hoặc lịch sử đã triển khai | TC-ADM-01 | Must-have tối thiểu |
| FR-ADMN-02 | Thử lại cập nhật | Test | Tác vụ được kích hoạt và kết quả được ghi nhận đúng | TC-ADM-02 | Must-have nếu triển khai |
| FR-ADMN-03 | Theo dõi lỗi | Test / Inspection | Có thể xem lỗi cần thiết mà không làm lộ dữ liệu không cần thiết | TC-ADM-03 | Must-have |
| FR-ADMN-04 | Đánh giá AI | Test / Analysis | Có thể chạy hoặc theo dõi đánh giá trên bộ dữ liệu được chọn | TC-ADM-04 | Must-have ở mức phù hợp MVP |
| FR-ADMN-05 | Quản lý tài khoản luật sư | Test | Quản trị viên được phép quản lý tài khoản; người không có quyền bị từ chối | TC-ADM-05 | Must-have tối thiểu |
| FR-ADMN-06 | Bảo vệ dữ liệu đánh giá | Inspection / Review | Dữ liệu dùng đúng phạm vi; có biện pháp giảm thiểu khi khả thi | TC-ADM-06 | Must-have về nguyên tắc |
| NFR-PER-01 | Thời gian phản hồi | Analysis | Có số liệu đo thực tế để đối chiếu với mục tiêu dưới 10 giây | TC-PER-01 | Goal |
| NFR-PER-02 | Khả năng mở rộng | Analysis | Kiến trúc có phương án mở rộng; chưa yêu cầu số liệu tải cố định | TC-PER-02 | Planned |
| NFR-PER-03 | Cập nhật dữ liệu | Test / Analysis | Có thể kiểm tra cập nhật và xử lý thất bại | TC-PER-03 | Must-have |
| NFR-PER-04 | Phục hồi dịch vụ AI | Test | Lỗi dịch vụ được xử lý; dự phòng hoạt động nếu đã triển khai | TC-PER-04 | Must-have xử lý lỗi |
| NFR-SEC-01 | Xác thực và phân quyền | Test | Yêu cầu trái quyền bị từ chối | TC-SEC-01 | Must-have |
| NFR-SEC-02 | Bảo vệ dữ liệu truyền | Inspection / Test | Kết nối sử dụng HTTPS ở môi trường triển khai phù hợp | TC-SEC-02 | Must-have |
| NFR-SEC-03 | Bảo vệ thông tin xác thực | Inspection | Không phát hiện bí mật trong giao diện hoặc log thông thường | TC-SEC-03 | Must-have |
| NFR-SEC-04 | Giảm thiểu dữ liệu gửi AI | Inspection / Analysis | Dữ liệu gửi đi phù hợp với nhu cầu tác vụ | TC-SEC-04 | Must-have |
| NFR-SEC-05 | Giới hạn quyền quản trị | Test | Quyền truy cập quản trị tuân theo phạm vi được cấp | TC-SEC-05 | Must-have |
| NFR-SEC-06 | Bảo vệ lịch sử | Test / Inspection | Lịch sử được kiểm soát truy cập và xử lý xóa theo chính sách | TC-SEC-06 | Must-have |
| NFR-SEC-07 | Bảo vệ log và dữ liệu đánh giá | Inspection | Không ghi dữ liệu nhạy cảm không cần thiết; phạm vi dùng dữ liệu rõ ràng | TC-SEC-07 | Must-have |
| NFR-SEC-08 | Truy cập không hợp lệ | Test | Yêu cầu trái quyền bị từ chối, không lộ dữ liệu | TC-SEC-08 | Must-have |
| NFR-SEC-09 | Quyền sử dụng dữ liệu | Inspection / Review | Nguồn và điều kiện sử dụng được xem xét trước khi tích hợp | TC-SEC-09 | Must-have |
| NFR-QUA-01 | Độ đúng của căn cứ | Test / Review | Căn cứ phù hợp với nội dung được đánh giá; lỗi căn cứ được ghi nhận | TC-QUA-01 | Highest |
| NFR-QUA-02 | Phù hợp tình huống | Test / Review | Kết quả sử dụng đúng dữ kiện, nêu giới hạn khi cần | TC-QUA-02 | High |
| NFR-QUA-03 | Chất lượng diễn đạt | Review | Câu trả lời tiếng Việt dễ đọc và phù hợp nhu cầu | TC-QUA-03 | High |
| NFR-QUA-04 | Tính đầy đủ | Review | Các thông tin quan trọng được đề cập mà không suy đoán thiếu căn cứ | TC-QUA-04 | Medium |
| NFR-QUA-05 | Minh bạch độ tin cậy | Test / Review | Trường hợp không đủ bằng chứng được thông báo phù hợp | TC-QUA-05 | Highest |
| NFR-QUA-06 | Khả năng kiểm chứng | Test | Người dùng có thể đối chiếu nguồn được cung cấp | TC-QUA-06 | Highest |
| NFR-QUA-07 | Khả năng bảo trì | Inspection | Cấu trúc phần mềm hỗ trợ thay đổi thành phần theo thiết kế | TC-QUA-07 | Must-have phù hợp MVP |
| NFR-QUA-08 | Chẩn đoán lỗi | Test / Inspection | Lỗi quan trọng được ghi nhận, có thể truy vết | TC-QUA-08 | Must-have |
| NFR-QUA-09 | Khả năng kiểm thử | Inspection / Test | Các luồng chính có test case và kết quả mong đợi | TC-QUA-09 | Must-have |

## 4.3 Tiêu chí đánh giá chất lượng AI

Việc đánh giá chất lượng AI cần ưu tiên theo thứ tự:

1. **Tính đúng đắn của căn cứ pháp lý và mức độ hỗ trợ của nguồn.**
2. **Tính phù hợp của việc áp dụng quy định vào tình huống.**
3. **Chất lượng diễn đạt và khả năng giải thích.**
4. **Tính đầy đủ của câu trả lời.**

Các trường hợp AI thông báo không đủ căn cứ, giải thích giới hạn và từ chối kết luận khi cần thiết phải được đánh giá là hành vi phù hợp nếu bằng chứng thực sự không đủ.

Bộ dữ liệu đánh giá cần có những tình huống như:

- Câu hỏi có căn cứ rõ ràng.
- Câu hỏi có nhiều dữ kiện hoặc cần trao đổi nhiều lượt.
- Trích dẫn đúng và có nguồn hỗ trợ.
- Trích dẫn sai hoặc không phù hợp với nhận định.
- Trường hợp văn bản có thông tin sửa đổi, thay thế hoặc hiệu lực chưa xác định.
- Trường hợp không đủ dữ liệu để đưa ra kết luận.
- Trường hợp truy xuất không tìm được nguồn thích hợp.
- Trường hợp dịch vụ AI hoặc nguồn dữ liệu gặp lỗi.

Việc đánh giá có thể sử dụng bộ dữ liệu tham khảo, bộ kiểm thử do nhóm xây dựng và rà soát thủ công các trường hợp quan trọng. Phương pháp đo lường cụ thể và ngưỡng chất lượng sẽ được xác định trong kế hoạch đánh giá AI, dựa trên năng lực thực tế của nhóm.

## 4.4 Quy tắc nghiệm thu MVP

- Các yêu cầu được đánh dấu **Must-have — MVP** là cơ sở nghiệm thu chức năng tương ứng khi yêu cầu đó đã được đưa vào bản triển khai.
- Các yêu cầu **Planned** không phải tiêu chí bắt buộc để nghiệm thu MVP.
- Các mục **Goal** là mục tiêu cần đo lường, không phải cam kết cứng khi chưa xác định điều kiện kiểm thử và kết quả đo.
- Một chức năng chỉ được xem là hoàn thành khi hành vi chính và các trường hợp lỗi quan trọng đã được kiểm thử.
- Đối với chức năng AI, việc kiểm thử phải xem xét cả nội dung trả lời và hành vi từ chối kết luận khi thiếu căn cứ.
- Những công nghệ, nguồn dữ liệu và cơ chế triển khai chưa được chốt phải được cập nhật vào tài liệu kiến trúc hoặc kế hoạch triển khai trước khi trở thành điều kiện kỹ thuật bắt buộc.

---

**Kết thúc tài liệu SRS — Bản dự thảo 1.0**