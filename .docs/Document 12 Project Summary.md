# Tổng kết dự án Tillegal

## 5.1. Kết quả đạt được và những đánh đổi

### 5.1.1. Kết quả đạt được

Hệ thống đã triển khai đầy đủ các yêu cầu cơ bản của sản phẩm: người dùng có thể đăng ký/đăng nhập (kể cả qua Google), hỏi đáp pháp luật Việt Nam bằng tiếng Việt theo hội thoại nhiều lượt, và nhận câu trả lời kèm trích dẫn căn cứ pháp lý có đường dẫn nguồn để tự kiểm chứng. Ba năng lực cốt lõi theo tài liệu yêu cầu — **Legal Q&A, Legal Advice, Legal Citation Verification** — đều được hiện thực, có phân hóa trải nghiệm giữa người dân (nhanh gọn) và luật sư (phân tích đầy đủ, nhiều bước).

Điểm khác biệt của Tillegal là **cơ chế kiểm chứng sau sinh**: câu trả lời được đối chiếu ngược với nguồn trước khi hiển thị, nhận định không được bảo trợ sẽ bị đánh dấu, và khi bằng chứng không đủ hệ thống nêu rõ giới hạn thay vì suy đoán. Kết quả đánh giá cho thấy độ chính xác kiểm chứng tăng từ ~67% lên ~89%, tỷ lệ "bảo trợ sai" giảm về 0%.

Về chất lượng kỹ thuật, hệ thống được bảo vệ bởi hơn 2.300 kiểm thử tự động chạy trong CI, kiến trúc được thực thi bằng công cụ, và có bộ tài liệu yêu cầu/kiến trúc đầy đủ theo ISO/IEC/IEEE 29148/42010.

Hệ thống có **cấu trúc dễ mở rộng, dễ tích hợp**: các thành phần (web – backend – dịch vụ AI – pipeline dữ liệu) tách bạch qua hợp đồng API chuẩn (REST/SSE, JWT). Nhờ vậy, năng lực hỏi đáp và kiểm chứng trích dẫn có thể được nhúng vào các hệ thống web pháp luật cổ điển có sẵn (cổng thông tin pháp luật, website doanh nghiệp luật, phần mềm văn phòng luật…), đồng thời dịch vụ AI có thể thay mô hình, thêm năng lực mới mà không ảnh hưởng phần còn lại; pipeline dữ liệu cũng cho phép nạp thêm nguồn pháp luật hoặc kết nối kho dữ liệu hiện hữu.

### 5.1.2. Những đánh đổi chính

Nguyên tắc xuyên suốt: **tính đúng đắn của căn cứ pháp lý ưu tiên hàng đầu**, trước hiệu năng, chi phí và tiện lợi. Theo đó, nhóm chấp nhận:

- **Tin cậy hơn nhanh:** quy trình nhiều bước (truy xuất → đánh giá bằng chứng → kiểm chứng) thay vì một lượt gọi mô hình, nên câu hỏi phức tạp phản hồi chậm hơn; cân bằng bằng hai chế độ theo nhóm người dùng.
- **Chính xác hơn rẻ:** từ chối gộp các bước kiểm chứng dù tiết kiệm đáng kể chi phí, vì làm giảm rõ rệt độ chính xác.
- **Không sai hơn luôn có câu trả lời:** thiếu căn cứ thì dừng và báo trạng thái thay vì ước lượng.
- **Nhanh hơn độc lập:** dùng LLM API bên ngoài suốt MVP, đổi lại phụ thuộc một nhà cung cấp.
- **Sâu hơn rộng:** giới hạn kho dữ liệu ở một lĩnh vực để đánh giá có ý nghĩa; chưa phủ đều toàn bộ pháp luật (không thuộc cam kết MVP).

Các đánh đổi trên đều có chủ đích, phù hợp bối cảnh nhóm nhỏ, thời hạn hai tháng, mục tiêu chứng minh giá trị cốt lõi.

## 5.2. Những hạn chế và ưu tiên cải tiến

### 5.2.1. Những hạn chế

- **Tầng dữ liệu pháp lý còn yếu nhất:** thiếu metadata hiệu lực và quan hệ thay thế giữa các văn bản khiến nhiều kết quả kiểm chứng dừng ở "chưa xác minh"; kho dữ liệu mới phủ một số lĩnh vực nhất định.
- **Phụ thuộc một nhà cung cấp LLM**, chưa có cơ chế dự phòng khi dịch vụ lỗi.
- **Một số tính năng chưa kết nối trọn vẹn:** luồng kiểm chứng trích dẫn độc lập trên giao diện, phê duyệt của con người trong pipeline, tác vụ nền.
- **Hiệu năng và đánh giá thực tế:** câu hỏi phức tạp vượt mục tiêu dưới 10 giây; chưa khảo sát người dùng thật; ngưỡng nghiệm thu định lượng chưa được chuẩn hóa.

### 5.2.2. Ưu tiên cải tiến

- **Hàng đầu:** hoàn thiện tầng dữ liệu pháp lý — bổ sung metadata hiệu lực, cơ chế phân giải trạng thái theo thời điểm — để đưa kết quả kiểm chứng từ "chưa xác minh" về trạng thái xác định; chuẩn hóa ngưỡng nghiệm thu.
- **Trung hạn:** đa dạng hóa nhà cung cấp mô hình; mở rộng nguồn dữ liệu; hoàn thiện luồng kiểm chứng độc lập; và phát triển **bộ API tích hợp cho hệ thống bên ngoài** để nhúng Tillegal vào các nền tảng web pháp luật hiện có.
- **Dài hạn:** mở rộng phạm vi pháp luật theo lĩnh vực kèm đánh giá chất lượng; khảo sát người dùng; hoàn thiện hạ tầng triển khai khi chuyển sang vận hành thực tế.

**Kết luận.** Tillegal đạt mục tiêu MVP: hệ thống hỏi đáp pháp luật trong đó mỗi nhận định gắn với căn cứ kiểm chứng được — thứ các công cụ AI thông thường chưa làm được. Kiến trúc phân tách rõ ràng giúp hệ thống vừa dễ mở rộng, vừa sẵn sàng tích hợp vào hệ sinh thái nền tảng web pháp luật hiện hữu. Hạn chế lớn nhất nằm ở tầng dữ liệu pháp lý, nên lộ trình cải tiến cần tập trung vào đây trước khi mở rộng quy mô.
