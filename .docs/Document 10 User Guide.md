# Tillegal — User Guide

| Thuộc tính | Giá trị |
| --- | --- |
| Mã tài liệu | TIL-UG-001 |
| Phiên bản | 0.1 |
| Trạng thái | Draft — xác nhận theo chức năng MVP thực tế |
| Ngày | 12/10/2026 |
| Đối tượng | Người dùng phổ thông, luật sư và quản trị viên |
| Cơ sở tham chiếu | BRS; OpsCon; StRS; SyRS; SRS; TIL-SAD-001 |

Hướng dẫn này là thông tin hỗ trợ sử dụng trong bộ hồ sơ vòng đời hệ thống/phần mềm theo định hướng ISO/IEC/IEEE 15288 và ISO/IEC/IEEE 12207; việc tham chiếu không phải tuyên bố tuân thủ hoặc chứng nhận.

## 1. Giới thiệu

Tillegal là trợ lý AI hỗ trợ tìm hiểu pháp luật Việt Nam qua giao diện web. MVP hướng tới hỏi đáp pháp luật, giải thích/phân tích tình huống và kiểm tra trích dẫn dựa trên dữ liệu có thể truy xuất. Phạm vi hỗ trợ thực tế phụ thuộc nguồn dữ liệu và kết quả đánh giá; không mặc định bao phủ mọi lĩnh vực hoặc mọi tình huống.

Tillegal không thay thế luật sư, không bảo đảm kết quả pháp lý và không thay thế việc kiểm tra văn bản gốc. Với quyết định quan trọng hoặc tình huống phức tạp, hãy đối chiếu nguồn chính thức và tham khảo chuyên gia pháp lý.

## 2. Truy cập và tài khoản

1. Mở URL Tillegal do nhóm vận hành cung cấp bằng trình duyệt web tương thích.
2. Người dùng phổ thông có thể sử dụng không cần đăng nhập nếu môi trường MVP đã bật chế độ này.
3. Luật sư đăng nhập bằng tài khoản do nhóm dự án/quản trị viên cấp. Không chia sẻ tài khoản hoặc thông tin xác thực.
4. Vai trò quản trị viên chỉ cấp cho người được ủy quyền.
5. Nếu không truy cập được, báo nhóm hỗ trợ với thời điểm, thông báo lỗi và thao tác vừa thực hiện; không gửi mật khẩu, API key hoặc thông tin nhạy cảm qua kênh không được duyệt.

Tính năng tài khoản, lưu lịch sử, xóa hội thoại và quyền truy cập có thể khác nhau giữa các bản triển khai; chỉ những thao tác hiển thị và được cấp quyền mới khả dụng.

## 3. Hỏi đáp pháp luật

1. Bắt đầu hội thoại mới hoặc chọn hội thoại hiện có nếu giao diện cung cấp.
2. Nhập câu hỏi bằng tiếng Việt. Nêu rõ lĩnh vực/vấn đề, địa điểm nếu có ý nghĩa, ngày/thời điểm liên quan và mục tiêu muốn tìm hiểu.
3. Với tình huống cụ thể, tách rõ sự kiện đã biết, điều chưa chắc chắn và câu hỏi cần giải đáp. Không đưa thông tin cá nhân không cần thiết.
4. Gửi câu hỏi và đọc câu trả lời cùng phần căn cứ, nguồn, điều/khoản và cảnh báo giới hạn nếu được cung cấp.
5. Mở liên kết nguồn và đối chiếu văn bản gốc. Nếu thiếu dữ kiện, trả lời câu hỏi làm rõ hoặc yêu cầu hệ thống nêu rõ giả định.
6. Tiếp tục hội thoại để làm rõ một điểm cụ thể; không giả định hệ thống nhớ thông tin ngoài hội thoại hiện có.

**Cách hỏi hữu ích:** “Tôi ký hợp đồng thuê nhà ngày [thời điểm], hợp đồng ghi [điều khoản liên quan]. Quy định nào áp dụng về [vấn đề]? Xin nêu căn cứ và cho biết thông tin nào còn thiếu.” Không đưa dữ liệu định danh thật nếu không cần thiết.

## 4. Phân tích tình huống

Mô tả tình huống trung lập, có trình tự thời gian và dữ kiện liên quan. Hỏi hệ thống giải thích quy định có thể liên quan, điều kiện áp dụng, dữ kiện còn thiếu và các giới hạn. Đối với người dùng phổ thông, kết quả nhằm giúp hiểu thông tin pháp luật, không phải chiến lược hành động chuyên nghiệp. Luật sư cần tự thẩm định và chịu trách nhiệm chuyên môn đối với việc sử dụng kết quả.

Nếu câu trả lời đưa ra phương án hoặc hệ quả có thể xảy ra, hãy kiểm tra các điều kiện và căn cứ đi kèm; không xem khả năng AI nêu ra là kết luận chắc chắn.

## 5. Kiểm chứng trích dẫn pháp lý

1. Cung cấp chính xác nhận định hoặc trích dẫn cần kiểm tra, gồm tên/số hiệu văn bản, điều khoản và thời điểm áp dụng nếu biết.
2. Nêu rõ nội dung muốn xác minh: văn bản có tồn tại, trích dẫn có chính xác, nguồn có hỗ trợ nhận định, hay quy định có hiệu lực tại thời điểm nào.
3. Đọc kết quả và căn cứ đối chiếu. Phân biệt “có hỗ trợ”, “hỗ trợ một phần”, “không tìm thấy hỗ trợ” và “chưa đủ dữ liệu để kết luận” nếu hệ thống phân loại.
4. Mở nguồn gốc để tự đối chiếu. “Không tìm thấy căn cứ” không tự động chứng minh nhận định là sai.

## 6. Hiểu giới hạn câu trả lời

- Trích dẫn đúng văn bản không đồng nghĩa văn bản đó hỗ trợ đúng nhận định.
- Dữ liệu có thể chưa bao phủ hoặc chưa cập nhật đầy đủ; thông tin hiệu lực chưa xác định phải được xem là chưa xác định.
- Nếu hệ thống yêu cầu bổ sung thông tin hoặc từ chối kết luận, không yêu cầu nó khẳng định khi chưa đủ căn cứ; bổ sung dữ kiện hoặc kiểm tra nguồn chính thức.
- Nếu dịch vụ AI/dữ liệu không khả dụng, thử lại sau hoặc liên hệ nhóm vận hành. Không coi thông báo lỗi là kết quả pháp lý.
- Không sử dụng câu trả lời AI như văn bản tư vấn được bảo đảm hoặc nộp thay ý kiến chuyên môn.

## 7. Hội thoại và quyền riêng tư

Chỉ nhập dữ liệu cần thiết cho câu hỏi; cân nhắc ẩn tên, địa chỉ, số định danh, thông tin khách hàng và bí mật nghề nghiệp. Cách lưu lịch sử và khả năng xóa phụ thuộc vào trạng thái đăng nhập và bản triển khai. Nếu dùng tài khoản, chỉ mở hội thoại của chính mình và đăng xuất trên thiết bị dùng chung.

Theo yêu cầu hệ thống, hội thoại người dùng thực không được sử dụng để cải tiến sản phẩm. Cách xử lý hội thoại trong môi trường demo/test và thời hạn lưu dữ liệu cần theo thông báo/chính sách đã được dự án phê duyệt. Không tải tài liệu lên trừ khi phiên bản hiện tại hiển thị chức năng đó và điều kiện sử dụng đã được nhóm xác nhận; tải tài liệu chưa phải năng lực bắt buộc của MVP.

## 8. Quản trị viên — thao tác ở mức người dùng

Quản trị viên được ủy quyền có thể xem trạng thái cập nhật dữ liệu, kích hoạt/thử lại cập nhật, theo dõi lỗi hoặc đánh giá AI nếu các chức năng đó đã được triển khai. Trước khi kích hoạt cập nhật, xác nhận nguồn và quyền thao tác; sau khi chạy, kiểm tra trạng thái, phiên bản dữ liệu và lỗi. Không đánh dấu thành công khi pipeline thất bại và không truy cập hội thoại ngoài phạm vi nhiệm vụ. Thao tác vận hành chi tiết nằm trong TIL-OPS-001.

## 9. Xử lý sự cố thường gặp

| Tình huống | Cách xử lý |
| --- | --- |
| Không gửi được câu hỏi | Kiểm tra kết nối/trình duyệt; thử lại một lần. Nếu tiếp tục lỗi, ghi thời điểm và thông báo cho nhóm vận hành. |
| Hệ thống báo dịch vụ tạm không khả dụng | Chờ dịch vụ khôi phục hoặc liên hệ vận hành; không diễn giải thông báo thành kết luận pháp lý. |
| Không thấy nguồn hoặc điều khoản | Hỏi hệ thống nêu giới hạn và nguồn đã truy xuất; tự kiểm tra nguồn chính thức. Không dùng nhận định chưa có căn cứ. |
| Trích dẫn không khớp | Không dựa vào câu trả lời đó; lưu câu hỏi và thông tin phiên bản nếu có, báo nhóm đánh giá. |
| Không truy cập được hội thoại/tài khoản | Không thử truy cập tài khoản khác; liên hệ quản trị viên qua kênh hỗ trợ được chỉ định. |
| Lịch sử không còn hiển thị sau khi xóa/đăng xuất | Hành vi lưu trữ phụ thuộc bản triển khai; liên hệ vận hành nếu cần xác nhận việc xử lý dữ liệu. |

## 10. Phản hồi chất lượng

Khi báo cáo câu trả lời chưa chính xác, cung cấp câu hỏi, nội dung phản hồi, trích dẫn/nguồn liên quan, thời điểm và loại lỗi (sai nguồn, không hỗ trợ nhận định, hiệu lực/thời điểm, thiếu dữ kiện, lỗi kỹ thuật). Ẩn danh dữ liệu cá nhân trước khi gửi. Đừng gửi lại bí mật hoặc thông tin khách hàng không cần thiết.

**Tham chiếu yêu cầu:** StRS STR-FUN-01..10; SyRS SYS-FR-001..016, SYS-FR-025..032; SRS UIR-01..07, FR-QA-01..07, FR-AD-01..04, FR-CV-01..05, FR-CH-01..03, FR-AU-01..04.
