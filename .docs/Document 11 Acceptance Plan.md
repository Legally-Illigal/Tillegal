# Tillegal — Acceptance Plan and Criteria

| Thuộc tính | Giá trị |
| --- | --- |
| Mã tài liệu | TIL-ACP-001 |
| Phiên bản | 0.1 |
| Trạng thái | Draft — chưa phải biên bản nghiệm thu |
| Ngày | 12/10/2026 |
| Cơ sở tham chiếu | ISO/IEC/IEEE 15288; ISO/IEC/IEEE 12207; BRS; OpsCon; StRS; SyRS; SRS; TIL-SAD-001 |
| Phạm vi | Nghiệm thu MVP/demo theo baseline được phê duyệt |

## 1. Mục đích

Xác định cách xác minh Tillegal đáp ứng phạm vi MVP đã thống nhất và ghi nhận quyết định chấp nhận. Tài liệu hỗ trợ các hoạt động verification, validation, transition và quality assurance theo định hướng ISO/IEC/IEEE 15288/12207. Việc tham chiếu tiêu chuẩn không đồng nghĩa dự án được chứng nhận tuân thủ.

Đây là kế hoạch dự thảo, không tự nó chấp nhận sản phẩm. BRS, SyRS, SRS và SAD hiện ở trạng thái dự thảo; người có thẩm quyền cần baseline hóa yêu cầu, bộ dữ liệu, phiên bản phần mềm và ngưỡng đánh giá trước khi chạy nghiệm thu chính thức.

## 2. Phạm vi nghiệm thu

Bao gồm:

- Luồng web: hỏi đáp, trao đổi nhiều lượt, giải thích tình huống và kiểm chứng trích dẫn.
- Tính chính xác/khả năng kiểm chứng căn cứ, xử lý thiếu dữ kiện và thông tin hiệu lực trong phạm vi dữ liệu.
- Quản lý hội thoại, tài khoản/role và cô lập dữ liệu ở mức tính năng đã triển khai.
- Tích hợp Backend–AI, nguồn dữ liệu pháp luật, lỗi/timeout và thông báo cho người dùng.
- Data pipeline: cập nhật, ghi nhận trạng thái, kiểm tra và bảo toàn dữ liệu tốt gần nhất khi thất bại.
- Bảo vệ thông tin xác thực, giới hạn dữ liệu gửi ra ngoài và nội dung log.
- Cài đặt, smoke test và hồ sơ triển khai theo bản phát hành được xác định.

Không mặc định nghiệm thu: bao phủ toàn bộ pháp luật Việt Nam; tư vấn thay luật sư; SLA/production readiness; RTO/RPO; số người dùng đồng thời; fallback AI nếu chưa triển khai; upload tài liệu; mọi tính năng quản trị chưa được triển khai; tuân thủ pháp lý hoặc chứng nhận tiêu chuẩn chưa được đánh giá.

## 3. Cơ sở và điều kiện bắt đầu

Trước khi chạy, release owner và stakeholder approver xác nhận:

- Phạm vi chức năng Must-have và danh sách chức năng ngoài phạm vi.
- Build/tag, môi trường, cấu hình và phiên bản dữ liệu/model/retrieval/prompt.
- Bộ dữ liệu kiểm thử pháp lý có đáp án/căn cứ tham chiếu, phiên bản và quyền sử dụng.
- Rubric, người đánh giá chuyên môn và ngưỡng pass/fail cho chất lượng AI; các ngưỡng định lượng không được nêu trong BRS/SyRS hiện tại cần được phê duyệt từ tài liệu đánh giá riêng.
- Các thiết bị/trình duyệt và cách chạy kiểm thử chức năng, bảo mật, hiệu năng cần thiết.
- Vai trò người thực hiện, người đánh giá và người có quyền chấp nhận.

Mục tiêu dưới 10 giây trong SAD/SyRS là mục tiêu thử nghiệm, không phải ngưỡng nghiệm thu cứng. Chỉ dùng làm cổng nếu được phê duyệt trước và kèm môi trường, tập test, cách đo và percentile cụ thể.

## 4. Quy tắc kết quả

Mỗi test case có một kết quả: **Pass**, **Fail**, **Blocked** hoặc **Not Run**. Ghi expected result, actual result, bằng chứng, build/data version, người chạy, thời điểm và defect ID. “Blocked/Not Run” không được tính là Pass.

- **Pass:** đáp ứng toàn bộ tiêu chí đã baseline hóa và có bằng chứng.
- **Fail:** không đáp ứng, tạo câu trả lời pháp lý không được hỗ trợ, vi phạm quyền truy cập/bảo vệ dữ liệu, mất dữ liệu đang hoạt động hoặc báo trạng thái sai.
- **Blocked:** phụ thuộc môi trường/dịch vụ chưa sẵn sàng; cần ghi rõ chủ sở hữu và kế hoạch xử lý.
- **Not Run:** chưa thực hiện.

## 5. Bộ kiểm thử chấp nhận

Các tiêu chí dưới đây là hành vi kiểm thử; ngưỡng chất lượng tổng hợp cần lấy từ bộ đánh giá được nhóm phê duyệt, không suy diễn từ ví dụ đơn lẻ.

| ID | Kiểm thử / điều kiện | Tiêu chí chấp nhận | Truy vết |
| --- | --- | --- | --- |
| AT-01 | Câu hỏi pháp lý có căn cứ trong tập baseline | Trả lời tiếng Việt; căn cứ/nguồn nhận diện được; các nhận định trọng yếu được hỗ trợ theo rubric; không vượt quá bằng chứng. | BRS BO-01/03; SYS-FR-001/004/005; FR-QA-01..06 |
| AT-02 | Tình huống cần giải thích/ap dụng quy định | Phân tích gắn dữ kiện với quy định; không biến giả định thành sự thật; nêu giới hạn/điều kiện khi cần. | STR-FUN-02; SYS-FR-006..009; FR-AD-01/02/04 |
| AT-03 | Hội thoại tiếp nối | Câu hỏi tiếp theo sử dụng đúng ngữ cảnh trong cùng cuộc hội thoại; không lẫn dữ liệu từ hội thoại/tài khoản khác. | STR-OPS-04; SYS-FR-002; FR-QA-07; FR-CH-02 |
| AT-04 | Thiếu dữ kiện hoặc bằng chứng | Hệ thống yêu cầu làm rõ, giới hạn nội dung hoặc từ chối kết luận; không tự tạo căn cứ hay trình bày suy đoán là đã xác minh. | STR-OPS-05; SYS-FR-009; SYS-QS-008; FR-QA-05; FR-AD-04 |
| AT-05 | Kiểm chứng trích dẫn đúng và hỗ trợ nhận định | Xác định được nguồn/điều khoản khi dữ liệu có; đánh giá mức hỗ trợ của nguồn, không chỉ liên quan chủ đề; hiển thị giải thích. | SYS-FR-010..016; FR-CV-01..05; UIR-03 |
| AT-06 | Trích dẫn không chính xác/không hỗ trợ | Phát hiện hoặc báo chưa xác minh; không khẳng định nguồn hỗ trợ khi không có bằng chứng; kết quả không tìm thấy không bị diễn giải tự động là nhận định sai. | BRS evaluation principles; SYS-FR-015/016; FR-CV-03/05 |
| AT-07 | Hiệu lực và thời điểm pháp lý | Với thời điểm được cung cấp, dùng metadata có nguồn; nếu không xác định được trạng thái, nêu rõ chưa xác định thay vì khẳng định hiệu lực. | STR-FUN-05; SYS-FR-013/020; FR-CV-04; FR-DM-05 |
| AT-08 | Nguồn/LLM không khả dụng hoặc timeout | Lỗi được ghi nhận; giao diện báo chưa thể xử lý; không trả nội dung lỗi như kết quả đã xác minh. Fallback chỉ kiểm thử nếu đã được cấu hình. | SYS-OPS-004/006; SYS-FR-030; SYS-IF-004..007 |
| AT-09 | Data update thành công | Ghi nhận nguồn, thời điểm, trạng thái và phiên bản; kiểm tra dữ liệu/index trước khi kích hoạt; dữ liệu mới có thể được truy vấn sau khi kích hoạt. | SYS-FR-017..021/023; FR-DM-01..03; FR-ADMN-01 |
| AT-10 | Data update thất bại giữa chừng | Cập nhật được báo thất bại; phiên bản tốt gần nhất vẫn phục vụ được; lỗi có thể nhận biết/điều tra; không báo thành công giả. | SYS-OPS-005; SYS-FR-022/023; SYS-IF-002; FR-DM-04 |
| AT-11 | Vai trò và cách ly dữ liệu | Người dùng chỉ đọc/thay đổi hội thoại trong quyền được cấp; luật sư/admin cần đúng quyền; truy cập trái phép bị từ chối. | SYS-FR-025..028; SYS-QS-005/006; FR-AU-01..04; FR-CH-03 |
| AT-12 | Secret, dữ liệu ngoài và log | Secret không xuất hiện trong frontend bundle/log; chỉ dữ liệu cần thiết gửi đến AI ngoài; log giới hạn và được bảo vệ theo cấu hình. | SYS-QS-001..004; SYS-IF-005; SRS SIR-01/CIR-02 |
| AT-13 | Tạo/tiếp tục/xóa hội thoại | Các thao tác được triển khai hoạt động theo quyền; xóa hội thoại không được mô tả sai thành xóa tức thời khỏi mọi backup. | FR-CH-01..03; UIR-06 |
| AT-14 | Cài đặt và smoke test | Bản phát hành đúng tag/cấu hình; thành phần khởi động, kết nối và smoke test thành công; hồ sơ triển khai đầy đủ; rollback plan được ghi nhận. | TIL-INS-001; SYS-OPS-001..005; SRS CIR-01/02 |
| AT-15 | Hiệu năng thử nghiệm | Đo latency theo nhóm câu hỏi trên môi trường/test set đã thống nhất; báo cáo phân phối và môi trường. Pass/fail chỉ theo ngưỡng được phê duyệt trước. | SAD ARC-06; SYS-QP-001/005 |
| AT-16 | Chất lượng AI toàn bộ bộ test | Báo cáo theo rubric/tập test baseline, phân loại lỗi căn cứ, trích dẫn, hiệu lực, thiếu dữ kiện và tính rõ ràng; đạt ngưỡng đã duyệt. | BRS BO-01..04; SYS-VV-004/005; bộ đánh giá dự án |

## 6. Điều kiện nghiệm thu tổng thể

MVP chỉ được đề xuất chấp nhận khi:

1. Tất cả yêu cầu Must-have trong phạm vi đã baseline hóa có test và bằng chứng; mọi test bắt buộc Pass.
2. Không còn lỗi nghiêm trọng liên quan đến căn cứ pháp lý sai/gây hiểu nhầm, truy cập trái phép, lộ secret/dữ liệu, mất bộ dữ liệu đang hoạt động hoặc lỗi không thông báo.
3. Các ngưỡng đánh giá chất lượng AI và hiệu năng được phê duyệt trước khi test và kết quả đạt ngưỡng đó.
4. Các test Blocked/Not Run, rủi ro còn lại, known limitations và chức năng Planned được công khai; stakeholder có thẩm quyền chấp thuận ngoại lệ bằng văn bản.
5. Tài liệu triển khai/vận hành, phiên bản phát hành, dữ liệu, quyết định rollback và hồ sơ kết quả được lưu theo quy trình quản lý cấu hình dự án.
6. Nghiệm thu MVP/demo không được diễn giải thành chứng nhận tuân thủ tiêu chuẩn, bảo đảm pháp lý, hoặc chấp thuận sẵn sàng production.

## 7. Quy trình và hồ sơ nghiệm thu

1. Baseline yêu cầu, test set, rubric, ngưỡng và release candidate.
2. Chuẩn bị môi trường đại diện; kiểm tra không dùng dữ liệu nhạy cảm ngoài phạm vi được duyệt.
3. Chạy test chức năng, tích hợp, lỗi, quyền riêng tư/bảo mật, cập nhật dữ liệu, usability và AI evaluation.
4. Ghi kết quả và defect; sửa lỗi trong phạm vi release, sau đó chạy lại test liên quan và hồi quy.
5. Tổng hợp traceability matrix, test report, danh sách known limitations, rủi ro và đề xuất chấp nhận.
6. Người có thẩm quyền quyết định Accept / Accept with actions / Reject; mọi điều kiện ngoại lệ có chủ sở hữu và thời hạn.

Hồ sơ tối thiểu: bản tài liệu được baseline, release manifest, test case/result, nguồn và phiên bản dữ liệu, AI/model/config version, log đã lọc dữ liệu nhạy cảm, defect list, báo cáo đánh giá, biên bản quyết định và chữ ký.

## 8. Mẫu biên bản quyết định

| Trường | Giá trị |
| --- | --- |
| Release/build | [TBD] |
| Môi trường/ngày chạy | [TBD] |
| Phiên bản dữ liệu/model/test set | [TBD] |
| Tổng test Pass/Fail/Blocked/Not Run | [TBD] |
| Ngưỡng được duyệt và kết quả | [TBD] |
| Known limitations/risks | [TBD] |
| Quyết định | Accept / Accept with actions / Reject |
| Điều kiện và người chịu trách nhiệm | [TBD] |
| Người đánh giá / stakeholder phê duyệt | [TBD] |
| Ngày xác nhận | [TBD] |

## 9. Các quyết định cần hoàn thành trước nghiệm thu

- [TBD] Baseline version và danh sách yêu cầu Must-have.
- [TBD] Bộ test pháp lý, đáp án tham chiếu, rubric và người đánh giá chuyên môn.
- [TBD] Ngưỡng pass/fail cho AI quality và latency; cách xử lý sai số/đánh giá bất đồng.
- [TBD] Môi trường, trình duyệt, cấu hình tải và phương pháp kiểm thử.
- [TBD] Mức độ nghiêm trọng lỗi, quy trình chấp nhận ngoại lệ và người ký nghiệm thu.
- [TBD] Các chức năng dự kiến đã thực sự triển khai trong release candidate.
