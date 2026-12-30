# Tillegal — Operations Guide

| Thuộc tính | Giá trị |
| --- | --- |
| Mã tài liệu | TIL-OPS-001 |
| Phiên bản | 0.1 |
| Trạng thái | Draft — cần rà soát và xác nhận |
| Ngày | 12/10/2026 |
| Cơ sở tham chiếu | ISO/IEC/IEEE 15288; ISO/IEC/IEEE 12207; OpsCon; TIL-SAD-001; SyRS; SRS |
| Đối tượng | Nhóm vận hành, quản trị viên, quản lý dữ liệu và nhóm phát triển |

## 1. Mục đích và giới hạn

Hướng dẫn các hoạt động vận hành Tillegal trong giai đoạn MVP, demo và thử nghiệm: theo dõi dịch vụ, cập nhật dữ liệu pháp luật, xử lý lỗi, bảo vệ dữ liệu và đánh giá chất lượng AI. Tài liệu áp dụng theo định hướng quy trình Operation, Maintenance, Configuration Management, Information Management và Quality Assurance trong ISO/IEC/IEEE 15288/12207; không phải tuyên bố chứng nhận tuân thủ.

Nhóm phát triển hiện kiêm nhiệm vận hành; chưa có SLA, on-call, RTO/RPO hay nền tảng giám sát được xác nhận. Những giá trị chưa chốt được ghi [TBD]. Không coi demo là production-ready hoặc tự cam kết thời gian khôi phục.

## 2. Vai trò và nguyên tắc

| Vai trò | Trách nhiệm vận hành |
| --- | --- |
| Operator | Kiểm tra trạng thái, xử lý sự cố kỹ thuật, ghi nhận và báo cáo. |
| Data owner | Xác minh nguồn, phạm vi, metadata, trạng thái dữ liệu và kết quả cập nhật. |
| AI/evaluation owner | Chạy bộ đánh giá đã phê duyệt, phân loại lỗi và ghi nhận model/prompt/data version. |
| Admin | Quản lý quyền/tài khoản theo nguyên tắc tối thiểu; chỉ truy cập dữ liệu cần cho nhiệm vụ. |
| Release owner | Quyết định go/no-go, phê duyệt thay đổi và điều phối khôi phục. |

Nguyên tắc bắt buộc: không tạo hoặc giữ kết luận pháp lý gây hiểu nhầm khi thiếu căn cứ; thông báo khi dịch vụ AI thiết yếu không khả dụng; cập nhật dữ liệu theo phiên bản và không thay thế dữ liệu đang hoạt động bằng lần cập nhật thất bại; hạn chế dữ liệu gửi ra dịch vụ ngoài; không ghi secrets hoặc nội dung nhạy cảm không cần thiết vào log.

## 3. Trạng thái dịch vụ

| Trạng thái | Hành động |
| --- | --- |
| Hoạt động bình thường | Tiếp nhận yêu cầu; theo dõi Backend, AI Service, storage và nguồn dữ liệu. |
| Bảo trì | Thông báo phù hợp; hạn chế thao tác theo kế hoạch; xác minh sau bảo trì. Cơ chế maintenance mode [TBD]. |
| Lỗi thành phần | Xác định component và phạm vi ảnh hưởng; dừng xử lý không an toàn; trả thông báo lỗi phù hợp. |
| AI chính không khả dụng | Nếu fallback đã được cấu hình và kiểm thử, dùng theo chính sách đã duyệt; nếu không, hoặc fallback cũng lỗi, báo chưa thể xử lý. |
| Cập nhật dữ liệu đang chạy | Tiếp tục phục vụ bằng bộ dữ liệu đã kích hoạt gần nhất. |
| Cập nhật dữ liệu thất bại | Giữ nguyên dữ liệu tốt gần nhất; ghi nhận lỗi; điều tra và chỉ chạy lại sau khi xử lý nguyên nhân phù hợp. |

## 4. Kiểm tra vận hành định kỳ

### 4.1 Theo mỗi lần khởi động hoặc triển khai

1. Kiểm tra phiên bản ứng dụng, cấu hình và phiên bản dữ liệu đang hoạt động.
2. Kiểm tra health/status của Frontend, Backend, Python AI Service, storage và kết nối cần thiết.
3. Thực hiện smoke test chức năng hỏi đáp và một trường hợp thiếu căn cứ.
4. Kiểm tra xác thực/phân quyền tối thiểu và trạng thái HTTPS theo môi trường.
5. Kiểm tra lỗi mới, timeout và cảnh báo; không đưa secrets hoặc nội dung hội thoại nhạy cảm vào kênh báo cáo không được bảo vệ.

### 4.2 Theo lịch dữ liệu

OpsCon đặt định hướng cập nhật hằng ngày, nhưng lịch thực tế phụ thuộc nguồn và năng lực pipeline. Với mỗi lần cập nhật:

1. Xác nhận nguồn được phê duyệt và truy cập được; ghi nhận timestamp/phiên bản.
2. Thu thập và chuẩn hóa dữ liệu vào phiên bản staging, không ghi đè dữ liệu đang phục vụ.
3. Kiểm tra nguồn gốc, cấu trúc, metadata, điều/khoản, ngày ban hành/hiệu lực và quan hệ sửa đổi/thay thế nếu nguồn cung cấp.
4. Chạy kiểm tra chất lượng và lập chỉ mục; không tự coi metadata thiếu là đã xác minh.
5. Chỉ kích hoạt phiên bản mới nếu các kiểm tra được phê duyệt đạt.
6. Nếu thất bại, giữ phiên bản hoạt động trước đó; ghi lỗi, xử lý nguyên nhân và thử lại có kiểm soát.
7. Lưu báo cáo cập nhật: nguồn, phạm vi, timestamp, phiên bản, kết quả, số lỗi và người thực hiện.

### 4.3 Theo phiên bản AI

Ghi lại provider/model, cấu hình/prompt version, retrieval/index version, bộ test và kết quả đánh giá. Chạy đánh giá hồi quy trước khi thay đổi được chấp nhận. Không suy ra chất lượng pháp lý chỉ từ câu trả lời trôi chảy; tập trung tính đúng căn cứ, mức hỗ trợ của trích dẫn, thời điểm hiệu lực, tính phù hợp và hành vi khi thiếu dữ kiện. Ngưỡng số phải lấy từ tài liệu đánh giá được phê duyệt, không đặt mới trong runbook này.

## 5. Quy trình xử lý sự cố

1. **Phát hiện và ghi nhận:** thời điểm, môi trường, component, symptom, phiên bản ứng dụng/dữ liệu/model, phạm vi ảnh hưởng; loại bỏ dữ liệu cá nhân không cần thiết.
2. **Phân loại:** lỗi Frontend/Backend, AI provider, retrieval/storage, data pipeline, quyền truy cập hoặc chất lượng đầu ra. Mức độ ưu tiên và kênh báo sự cố [TBD].
3. **Khoanh vùng:** kiểm tra trạng thái dịch vụ, kết nối, log được phép và lần thay đổi gần nhất; không thử nghiệm trên dữ liệu người dùng thực nếu chưa được phê duyệt.
4. **Giảm tác động:** tắt/giới hạn chức năng lỗi nếu có cơ chế được kiểm thử; thông báo người dùng nếu không thể xử lý yêu cầu. Không phát câu trả lời chưa xác minh như thể thành công.
5. **Khắc phục:** sửa cấu hình hoặc triển khai phiên bản đã phê duyệt; với lỗi cập nhật dữ liệu, giữ bộ dữ liệu hợp lệ gần nhất.
6. **Xác minh phục hồi:** chạy smoke test phù hợp, xác minh quyền truy cập, căn cứ và trạng thái pipeline trước khi đóng sự cố.
7. **Đóng và học hỏi:** lưu nguyên nhân gốc, tác động, hành động, bằng chứng, người xử lý và việc cần theo dõi.

### Kịch bản đặc biệt

- **LLM timeout/lỗi:** kiểm tra trạng thái và credentials không hiển thị trong log; dùng provider dự phòng chỉ khi đã cấu hình và kiểm thử; nếu không, báo tạm thời không khả dụng.
- **Nguồn pháp luật lỗi:** không đánh dấu cập nhật thành công; giữ index/dataset hiện hành; thử lại theo kế hoạch nguồn đã duyệt.
- **Citation sai hoặc không hỗ trợ:** ghi nhận test case và phiên bản; không dùng câu trả lời đó làm bằng chứng nghiệm thu; đánh giá tác động đến các luồng tương tự.
- **Truy cập trái phép/nghi lộ dữ liệu:** hạn chế quyền/đường truy cập theo quy trình được duyệt; bảo toàn bằng chứng; báo security/privacy owner; không tự xóa log/dữ liệu liên quan.

## 6. Bảo mật, quyền riêng tư và dữ liệu

- Chỉ cấp quyền cần thiết; tài khoản luật sư do nhóm được ủy quyền cấp/thu hồi theo quy trình hiện hành.
- Tách biệt dữ liệu hội thoại theo chủ sở hữu; giới hạn quyền admin và chỉ truy cập dữ liệu cần thiết.
- Secret/API key lưu phía máy chủ trong cơ chế được phê duyệt; luân chuyển/thu hồi theo chính sách [TBD].
- Chỉ gửi tối thiểu dữ liệu cần thiết đến nhà cung cấp AI; rà soát điều khoản lưu giữ/xử lý dữ liệu trước khi dùng.
- Hội thoại người dùng thực không được dùng để cải tiến sản phẩm (SYS-QS-004). Việc dùng dữ liệu demo/test cần có mục đích, quyền truy cập và chính sách được xác nhận; giảm thiểu/ẩn danh dữ liệu khi khả thi.
- Thời hạn lưu trữ, xóa khỏi backup, quy trình yêu cầu xóa và các nghĩa vụ pháp luật cụ thể còn [TBD], phải được rà soát trước khi phục vụ thực tế.
- Không tuyên bố tuân thủ pháp luật hoặc tiêu chuẩn chưa được đánh giá.

## 7. Sao lưu, thay đổi và bảo trì

Backup, retention, restore test, lịch bảo trì, rollback version, quyền phê duyệt và mục tiêu phục hồi chưa được chốt. Trước khi triển khai phục vụ người dùng thực, cần xác định chủ sở hữu, phạm vi dữ liệu, lịch, nơi lưu, quyền truy cập, kiểm tra khôi phục và thủ tục xóa an toàn. Không thực hiện thao tác xóa/thu hồi tài nguyên chỉ dựa trên tài liệu này.

Mọi thay đổi cần có mã phiên bản, mô tả, review, kết quả test, đánh giá ảnh hưởng dữ liệu/bảo mật, kế hoạch triển khai và khôi phục. Thay đổi data pipeline cần duy trì bộ dữ liệu tốt gần nhất. Sau triển khai, chạy kiểm tra sau cài đặt theo TIL-INS-001.

## 8. Hồ sơ vận hành

Lưu run log, data update report, incident record, release/deployment record, AI evaluation report và quyết định truy cập theo chính sách quản lý tài liệu dự án. Không ghi secret; giới hạn dữ liệu người dùng trong hồ sơ. Mẫu biểu và nơi lưu chính thức [TBD].

## 9. Chỉ số và giới hạn cam kết

Theo dõi latency theo nhóm truy vấn, lỗi/timeout theo component, chi phí AI, trạng thái cập nhật dữ liệu, lỗi truy xuất/trích dẫn và kết quả đánh giá. Mục tiêu dưới 10 giây trong kiến trúc là mục tiêu thử nghiệm, không phải SLA hay cổng pass/fail cố định. Ngưỡng, thời gian phản ứng, lịch trực, RTO/RPO và availability target cần được phê duyệt trước khi vận hành production.

**Tham chiếu:** OpsCon mục 3–6; SyRS SYS-OPS-001..006, SYS-FR-017..023, SYS-FR-030..032, SYS-QS-001..009; SRS FR-DM-01..05, FR-ADMN-01..; SAD ADR-008/009.
