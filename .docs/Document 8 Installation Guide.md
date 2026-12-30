# Tillegal — Installation and Deployment Guide

| Thuộc tính | Giá trị |
| --- | --- |
| Mã tài liệu | TIL-INS-001 |
| Phiên bản | 0.1 |
| Trạng thái | Draft — cần rà soát và xác nhận |
| Ngày | 12/10/2026 |
| Cơ sở tham chiếu | ISO/IEC/IEEE 15288; ISO/IEC/IEEE 12207; TIL-SAD-001; SyRS; SRS; OpsCon |
| Đối tượng | Nhóm phát triển, triển khai và quản trị hệ thống |

## 1. Mục đích và phạm vi

Tài liệu hướng dẫn chuẩn bị, cài đặt, cấu hình, xác minh và khôi phục bản MVP Tillegal. Nội dung được xây dựng theo định hướng các quy trình triển khai, chuyển giao và quản lý cấu hình trong ISO/IEC/IEEE 15288 và ISO/IEC/IEEE 12207. Việc tham chiếu các tiêu chuẩn không phải tuyên bố tuân thủ hoặc chứng nhận.

Kiến trúc xác định bốn đơn vị triển khai logic: Web Frontend (React), Backend Web Service (.NET), Python AI Service và Legal Data Pipeline. Các Agent là module logic trong AI Service, không nhất thiết là dịch vụ riêng. Máy chủ, cloud, cơ sở dữ liệu, search/vector store, framework, phiên bản runtime và quy trình CI/CD chưa được baseline hóa. Vì vậy, các giá trị được đánh dấu **[TBD]** phải được xác nhận trong release manifest/deployment record trước khi cài đặt; không dùng hướng dẫn này để suy đoán cấu hình sản xuất.

## 2. Vai trò và đầu vào bắt buộc

| Vai trò | Trách nhiệm |
| --- | --- |
| Release owner | Xác nhận phiên bản, phạm vi triển khai, phê duyệt go/no-go và lưu hồ sơ triển khai. |
| Installer/Operator | Thực hiện các bước triển khai, kiểm tra sức khỏe, ghi nhận kết quả và báo lỗi. |
| Data owner | Xác nhận nguồn dữ liệu, quyền sử dụng, phiên bản dữ liệu và kết quả kiểm tra cập nhật. |
| Security/privacy reviewer | Rà soát secrets, phân quyền, HTTPS và dữ liệu truyền đến dịch vụ ngoài. |

Trước khi bắt đầu, phải có: mã/tag phát hành bất biến; hướng dẫn build tương ứng; danh sách biến cấu hình; nguồn và quyền sử dụng dữ liệu pháp luật; thông tin dịch vụ AI đã được phê duyệt; cấu hình lưu trữ; danh sách người có quyền triển khai; kế hoạch kiểm tra và khôi phục. Những mục chưa có được ghi [TBD], chỉ triển khai trong môi trường được phê duyệt sau khi chủ sở hữu xác nhận.

## 3. Môi trường và cấu hình

| Hạng mục | Yêu cầu/giá trị |
| --- | --- |
| Mục đích môi trường | [TBD: development / test / demo / production] |
| Hạ tầng và vùng triển khai | [TBD] |
| Runtime/build tools cho React, .NET và Python | [TBD theo lockfile/project manifest] |
| Database, document storage, search/vector index | [TBD theo ADR đã phê duyệt] |
| URL Frontend, Backend, AI Service | [TBD] |
| Nguồn dữ liệu pháp luật, lịch cập nhật | Nguồn đã phê duyệt [TBD]; định hướng cập nhật hằng ngày, phụ thuộc nguồn và năng lực triển khai. |
| Nhà cung cấp/model AI và phương án dự phòng | [TBD]; không coi fallback là khả dụng nếu chưa cấu hình và kiểm thử. |
| TLS/HTTPS | Bắt buộc khi truy cập qua mạng công cộng (SRS CIR-01). |
| Tài khoản triển khai và quyền | Nguyên tắc quyền tối thiểu; người dùng cuối không cung cấp API key LLM. |

Secrets phải được cấp qua secret store hoặc cơ chế bảo vệ tương đương được phê duyệt, không commit vào mã nguồn, image, frontend bundle, tài liệu hay log. Chỉ truyền đến LLM dữ liệu tối thiểu cần cho yêu cầu. Dữ liệu hội thoại thực không được sử dụng để cải tiến sản phẩm (SyRS SYS-QS-004); cách xử lý dữ liệu demo/test cần được xác nhận theo chính sách dự án.

## 4. Quy trình cài đặt

### 4.1 Cổng trước triển khai

1. Xác nhận yêu cầu phát hành, người phê duyệt, môi trường đích và cửa sổ triển khai.
2. Xác nhận mã nguồn/tag, dependency lockfiles, kết quả build/test, ghi chú phát hành và các migration cần thiết.
3. Xác nhận cấu hình và quyền truy cập của từng thành phần; rà soát secret không xuất hiện trong artifact phía trình duyệt hoặc log.
4. Xác nhận nguồn dữ liệu pháp luật, quyền sử dụng, trạng thái dữ liệu gần nhất đã xác minh và kế hoạch giữ phiên bản hợp lệ trước đó.
5. Xác nhận kế hoạch backup/khôi phục phù hợp với storage thực tế. RTO/RPO chưa được xác định; không được hiểu là có cam kết khôi phục.
6. Nếu thiếu quyết định ảnh hưởng đến bảo mật, dữ liệu, tương thích hoặc khả năng khôi phục, dừng triển khai và chuyển vấn đề cho release owner.

### 4.2 Cài đặt và cấu hình

1. Chuẩn bị hạ tầng theo deployment manifest đã phê duyệt; giới hạn truy cập mạng theo thiết kế.
2. Cài đặt/cấu hình database, document storage và search index theo ADR hiện hành. Chưa có công nghệ được xác nhận thì chưa áp dụng lệnh hoặc migration giả định.
3. Cấu hình và triển khai Python AI Service; kiểm tra kết nối nội bộ từ Backend, timeout, mã lỗi và cấu hình nhà cung cấp AI.
4. Cấu hình và triển khai Backend Web Service; thiết lập xác thực, phân quyền, kết nối storage và endpoint AI Service.
5. Build và triển khai React Frontend; cấu hình đúng endpoint Backend, không nhúng secrets phía máy chủ vào bundle.
6. Chạy Legal Data Pipeline trên dữ liệu staging/phiên bản mới. Kiểm tra cấu trúc, nguồn, metadata pháp lý, trạng thái cập nhật và chỉ mục trước khi kích hoạt.
7. Chỉ chuyển sang bộ dữ liệu mới sau khi kiểm tra đạt; nếu pipeline lỗi, giữ nguyên phiên bản cập nhật thành công gần nhất (ADR-008; SYS-FR-022).
8. Bật HTTPS, xác nhận cấu hình truy cập, tạo/kiểm tra tài khoản quản trị và luật sư theo quy trình được phê duyệt.

### 4.3 Kiểm tra sau cài đặt

- Frontend tải được và gọi đúng Backend qua HTTPS khi môi trường yêu cầu.
- Backend có thể gọi AI Service; lỗi/timeout được phản hồi có kiểm soát, không giả lập câu trả lời thành công.
- Người dùng được phép gửi yêu cầu thử nghiệm và nhận câu trả lời tiếng Việt có căn cứ/nguồn khi dữ liệu có sẵn.
- Trường hợp thiếu căn cứ được giới hạn hoặc từ chối kết luận phù hợp.
- Xác minh phân quyền và cách ly hội thoại giữa tài khoản; tài khoản không có quyền không truy cập được dữ liệu quản trị/người khác.
- Kiểm tra cập nhật dữ liệu thành công và mô phỏng cập nhật thất bại; bản dữ liệu tốt gần nhất vẫn truy vấn được.
- Xác nhận trạng thái dịch vụ, lỗi cập nhật và lỗi tích hợp có thể được nhóm vận hành nhận biết; log không lộ secret hoặc dữ liệu nhạy cảm không cần thiết.
- Chạy smoke test, bộ kiểm thử hồi quy và đánh giá AI theo phiên bản dữ liệu/model đã ghi nhận.

Ghi lại bằng chứng, thời điểm, môi trường, phiên bản ứng dụng, phiên bản dữ liệu, người thực hiện, lỗi và quyết định go/no-go trong deployment record.

## 5. Khôi phục và gỡ cài đặt

Nếu kiểm tra sau triển khai không đạt hoặc phát sinh lỗi ảnh hưởng đến người dùng: ngừng phát hành mới; đưa hệ thống về phiên bản ứng dụng và bộ dữ liệu hợp lệ gần nhất theo runbook đã duyệt; xác minh lại truy vấn, quyền truy cập và trạng thái dịch vụ; thông báo trạng thái nếu chức năng thiết yếu chưa khả dụng; lưu log/bằng chứng điều tra. Không xóa dữ liệu, tài khoản, storage hoặc backup theo hướng dẫn này. Gỡ cài đặt, xóa dữ liệu hay thu hồi tài nguyên cần một kế hoạch riêng, xác nhận chủ sở hữu dữ liệu và phê duyệt trước.

## 6. Hồ sơ và truy vết

Mỗi lần cài đặt cần lưu release manifest, cấu hình không chứa secret, kết quả build/test, deployment record, kết quả smoke test, phiên bản dữ liệu, danh sách migration, quyết định rollback và người phê duyệt. Yêu cầu liên quan: SYS-OPS-002/005; SYS-FR-022/023; SYS-QS-001/002/003; SRS CIR-01/02; ADR-001/002/008.

## 7. Các quyết định còn mở

- [TBD] Hạ tầng, miền/URL, topology mạng và quy trình phát hành.
- [TBD] Runtime versions, build/deploy commands, container/orchestration và CI/CD.
- [TBD] Database, object/document storage, search/vector index và migration strategy.
- [TBD] Secret manager, authentication implementation, backup retention và phương án khôi phục.
- [TBD] Nhà cung cấp LLM, chính sách dữ liệu, fallback và ngưỡng timeout/retry.
- [TBD] Bộ tiêu chí release/AI acceptance được phê duyệt.

---

**Phê duyệt:** Release owner [TBD] · Technical reviewer [TBD] · Security/privacy reviewer [TBD]
