# Tillegal

Hệ thống tư vấn pháp lý Việt Nam: đặt câu hỏi, hệ thống truy xuất văn bản pháp luật (VBPL), kiểm chứng trích dẫn và trả lời có căn cứ.

## Giới thiệu hệ thống

Tillegal trả lời câu hỏi pháp lý theo hướng **mỗi khẳng định đều phải có căn cứ văn bản kiểm chứng được**, thay vì sinh văn bản tự do:

![Sơ đồ kiến trúc hệ thống](assets/architecture.jpg)

Sơ đồ kiến trúc tổng thể (mermaid): ba tầng service và luồng xử lý đa agent bên trong AI Service:

- **Frontend (React)** gửi câu hỏi tới **Backend (.NET)** — cửa ngõ auth, rate limit, gateway tới AI Service
- **AI Service (FastAPI + LangGraph)** điều phối pipeline đa agent: **Query** phân tích câu hỏi → **Retrieve** tìm kiếm → **Judge** đánh giá căn cứ → **Summary** soạn trả lời → **Verify** kiểm chứng từng đoạn → **Recovery** tra cứu bổ sung nếu thiếu căn cứ
- **Supabase** là kho dữ liệu pháp lý: văn bản VBPL crawl hằng ngày, chunks + embeddings (BM25 + vector), truy vấn theo mốc hiệu lực `as-of-date`

Chi tiết từng thành phần: **Query Agent** phân tích câu hỏi: tách intent, bóc tách các "sự kiện người dùng khai báo" (chỉ chấp nhận trích nguyên văn từ câu hỏi, chặn bịa sự kiện), xác định phạm vi thời gian hiệu lực. **Retrieval** tìm kiếm trên kho văn bản đã crawl từ VBPL hằng ngày (kết hợp BM25 + vector). **Judge** đánh giá từng nguồn tìm được có đủ điều kiện làm căn cứ hay không. **Summary** soạn câu trả lời gắn chặt với nguồn; **Verify** kiểm chứng từng đoạn kết luận → gắn nhãn *Khớp nguồn / Khớp một phần / Chưa kiểm chứng*. Nếu thiếu căn cứ, vòng **Recovery** tự tra cứu bổ sung rồi kiểm chứng lại thay vì trả lời thiếu căn cứ.

## Mục tiêu đạt được — qua câu hỏi demo

| # | Mục tiêu | Câu hỏi demo | Hệ thống đáp ứng thế nào |
|---|---|---|---|
| 1 | **Trả lời có căn cứ kiểm chứng** | *"Tôi đã ghi tên tác giả và nguồn sách. Như vậy có vi phạm bản quyền không?"* | Mỗi đoạn kết luận được kiểm chứng riêng và gắn nhãn: *Khớp nguồn* (có điều luật dẫn trực tiếp), *Khớp một phần*, *Chưa kiểm chứng* — người dùng biết chính xác phần nào dựa trên văn bản |
| 2 | **Chống bịa sự kiện của người dùng** | Người dùng khai "tôi đã thanh toán đủ" nhưng câu hỏi không chứa nguyên văn | Chỉ chấp nhận sự kiện trích nguyên văn từ câu hỏi; câu khai sai/không có trong câu hỏi bị loại hoặc yêu cầu làm rõ, không bịa thay |
| 3 | **Hiểu hiệu lực văn bản theo thời gian** | *"Quy định này còn hiệu lực không?"* kèm mốc thời gian | Truy vấn có `as-of-date`, ưu tiên văn bản còn hiệu lực tại thời điểm hỏi; loại văn bản đã hết hiệu lực khỏi căn cứ |
| 4 | **Không bịa nguồn khi không có dữ liệu** | Câu hỏi ngoài phạm vi kho văn bản | Từ chối minh bạch kèm giải thích thay vì trích "điều luật" không tồn tại |
| 5 | **Tự tra cứu bổ sung khi thiếu căn cứ** | Câu hỏi cần thêm căn cứ mở rộng | Chạy thêm truy vấn mới và báo rõ: *"Đã tra cứu thêm với N truy vấn mới: «...»"* rồi kiểm chứng lại, thay vì trả lời thiếu căn cứ |
| 6 | **Tư vấn nhiều lượt, giữ ngữ cảnh** | Hỏi tiếp theo trong cùng hội thoại ("còn trường hợp của công ty tôi thì sao?") | Giữ ngữ cảnh hội thoại qua checkpoint, judge bảo toàn chứng minh đã duyệt qua các lượt |

## Giao diện

Hệ thống dùng chung một giao diện hội thoại cho cả **người dùng** và **luật sư** — luồng của người dùng ngắn gọn hơn, luồng luật sư khai thác đầy đủ tính năng chuyên sâu. Dưới đây là các màn hình chính:

**Trang chủ** — điểm vào hệ thống:

![Trang chủ Tillegal](assets/ui-user-home.jpg)

Trang chủ giới thiệu nền tảng **"Trợ lý AI giải đáp Pháp luật Việt Nam có kiểm chứng nguồn"** với định vị *Tra cứu & Giải đáp Pháp luật Thông minh, Minh bạch*. Ba cam kết cốt lõi được đặt ngay từ đầu, và cũng chính là 3 nguyên tắc thiết kế của toàn hệ thống:

- **Đối chiếu văn bản luật hiện hành** — câu trả lời chỉ dựa trên văn bản còn hiệu lực tại thời điểm hỏi (crawl VBPL hằng ngày, lọc theo mốc hiệu lực)
- **Trích dẫn từng điều khoản cụ thể** — mỗi kết luận gắn với điều/khoản gốc, không trả lời chung chung
- **Độc lập & Minh bạch căn cứ** — AI không đại diện cơ quan pháp luật; từng đoạn trả lời được kiểm chứng và gắn nhãn nguồn rõ ràng

Nút **"Hỏi đáp pháp lý ngay"** đưa vào giao diện hội thoại; thanh điều hướng cho phép chuyển nhanh giữa *Trang chủ* và *Hỏi đáp pháp lý*, cùng nút chuyển chế độ sáng/tối.

**Giao diện chat — đa session, đa lượt hội thoại:**

![Giao diện chat đa session](assets/ui-user-chat.jpg)

- **Quản lý nhiều phiên hỏi đáp độc lập**: thanh *Lịch sử hỏi đáp* bên trái lưu các cuộc trò chuyện theo chủ đề và thời gian (đổi tên, xoá từng phiên) — mỗi vụ việc là một session riêng, không lẫn ngữ cảnh
- **Đa lượt trong cùng phiên**: hỏi tiếp quanh cùng vụ việc, hệ thống giữ ngữ cảnh hội thoại qua checkpoint; nút *Hội thoại mới* mở chủ đề mới bất kỳ lúc nào
- **Trả lời minh bạch từng bước**: khối *"Đã suy nghĩ trong 1 phút 1 giây"* mở rộng được cho thấy quá trình suy luận; kết quả từ *"Tư vấn phân tích đa chiều từ Hệ thống Multi-Agent Luật sư"* được ghi nhãn rõ ràng
- **Trích dẫn ngay trong câu trả lời**: marker số **[1] [2]** gắn trực tiếp vào từng khẳng định pháp lý, dẫn tới nguồn điều luật cụ thể
- **Cảnh báo tư cách pháp lý**: chân trang luôn nhắc *"Nội dung do AI cung cấp chỉ mang tính tham khảo, không thay thế ý kiến tư vấn pháp lý chính thức"* — nhất quán với định vị độc lập, minh bạch trên trang chủ

**Panel suy nghĩ — logging toàn bộ pipeline để kiểm soát:**

![Panel logging pipeline](assets/ui-thinking-pipeline.png)

Mở khối *"Đã suy nghĩ trong 25 giây"*, người dùng thấy **toàn bộ nhật ký xử lý của hệ thống Multi-Agent**, theo đúng thứ tự pipeline thật:

- **Phân tích câu hỏi** — câu hỏi được tách thành các ý truy vấn (ví dụ *"thời hạn bảo hộ quyền tài sản tác phẩm nhiếp ảnh"*)
- **Tra cứu văn bản pháp luật** — liệt kê đầy đủ các căn cứ tìm được kèm **điểm xếp hạng RRF** cho từng văn bản (Điều 27 Luật 50/2005/QH11, Nghị định 17/2023/NĐ-CP, Thông tư 08/2026/TT-BVHTTDL...), mở rộng được để xem chi tiết từng nguồn
- **Đánh giá căn cứ pháp lý** — judge kết luận *"đủ căn cứ trả lời (1 evidence dùng được)"*, gắn evidence theo từng ý của câu hỏi
- **Kiểm chứng trích dẫn** — kết quả verify theo từng đoạn: *"1/1 đoạn khớp nguồn"* với nhãn chi tiết (*Đoạn 1 — Khớp nguồn*)
- **Khôi phục sau kiểm chứng** — hệ thống tự giải thích quyết định recovery: vì nội dung đã khớp nguồn nên dừng, hoàn tất trả lời kèm lưu rõ đoạn chưa kiểm chứng thay vì tra cứu thêm vô ích

Đây chính là cơ chế **tracking/kiểm soát**: mọi quyết định của AI đều có vết — tra cứu gì, chấm điểm thế nào, đánh giá ra sao, kiểm chứng đoạn nào khớp nguồn — thay vì một câu trả lời đen hộp.

**Drawer trích dẫn nguồn — mỗi marker [n] mở ra thành căn cứ đầy đủ:**

![Drawer trích dẫn nguồn](assets/ui-citation-drawer.jpg)

Bấm vào một marker trích dẫn trong câu trả lời, hệ thống mở drawer **"Căn cứ trích dẫn"** với đầy đủ thông tin để đối chiếu:

- **Văn bản gốc, đúng điều khoản**: *Luật 50/2005/QH11 — Điều 28; Khoản 6*, kèm nhãn xác thực *"Văn bản pháp luật hiện hành"* và trạng thái hiệu lực (*Đang cập nhật*) của văn bản
- **Toàn văn trích đoạn điều luật** kèm **breadcrumb vị trí** trong cây văn bản (`Luật 50/2005/QH11 > Chương II > Mục 1 > Điều 28 > Khoản 6`) — sao chép được ngay bằng nút *Sao chép*
- **Liên kết tra cứu gốc** tới trang chính thức `vbpl.vn` — người dùng (và luật sư) đối chiếu trực tiếp nguồn chính thống không qua trung gian AI
- **Cảnh báo minh bạch**: ghi rõ *"Trích dẫn được trích xuất tự động qua mô hình AI"* và khuyến nghị kiểm tra hiệu lực sửa đổi, bổ sung mới nhất tại cơ quan có thẩm quyền

Đây là hiện thực cụ thể của mục tiêu **trả lời có căn cứ kiểm chứng** (mục tiêu 1): không chỉ gắn nhãn nguồn, mà cho xem nguyên văn điều luật và đường dẫn gốc để xác minh độc lập.

**Demo case thực tế — hợp đồng thuê sáng tạo tác phẩm, xử lý lỗi và kiểm chứng từng đoạn:**

![Demo case hợp đồng thuê sáng tạo tác phẩm](assets/ui-demo-contract-recovery.jpg)

Câu hỏi demo: *"Công ty A ký hợp đồng thuê họa sĩ B (làm việc tự do) về một bộ tranh minh họa sách..."* — một tình huống phức tạp với 2 ý pháp lý riêng biệt. Panel logging cho thấy hệ thống **tự phục hồi khi gặp lỗi** thay vì sập:

- **Đánh giá căn cứ gặp lỗi → tự phục hồi**: lần đánh giá đầu tiên gặp lỗi, hệ thống *"thử phục hồi"* rồi *"thử lại đánh giá căn cứ (lần 1)"* — run không vỡ giữa chừng
- **Đánh giá theo từng ý pháp lý**: Ý 1 (ai là chủ sở hữu quyền tài sản đối với tác phẩm mỹ học khi hợp đồng không quy định) và Ý 2 (quyền tác giả tác phẩm tạo ra theo hợp đồng thuê) — mỗi ý được ghép với evidence riêng, đủ căn cứ mới đi tiếp
- **Kiểm chứng phân biệt từng đoạn**: *"1 đoạn khớp nguồn, 1 đoạn khớp một phần"* — Đoạn 1 gắn nhãn *Khớp một phần* (nội dung chưa được hỗ trợ trọn vẹn theo quy định), Đoạn 2 *Khớp nguồn*; không gộp chung "đúng/sai" cho cả câu trả lời
- **Chính sách không suy diễn thay người dùng**: khi *"còn thông tin do bạn cung cấp chưa được kiểm chứng độc lập"*, hệ thống không tự suy diễn giúp mà **yêu cầu bổ sung tài liệu gốc** để phân đoạn đó được kiểm chứng — minh bạch về giới hạn của câu trả lời

## Cấu trúc

Repo này là **repo chính thức của dự án**, chứa tài liệu dự án và tham chiếu 3 service repositories bằng git submodules:

| Thành phần | Repo | Vai trò |
|---|---|---|
| AI Service | [tillegal-ai](./tillegal-ai) | FastAPI + LangGraph: tư vấn pháp lý, crawl VBPL, RAG trên Supabase |
| Backend | [tillegal-be](./tillegal-be) | .NET 10 (Clean Architecture + DDD): API chính, auth, gateway tới AI Service |
| Frontend | [tillegal-fe](./tillegal-fe) | React + TypeScript + Vite + Tailwind: giao diện chat |

Tài liệu dự án (BRS, SRS, kiến trúc, hướng dẫn cài đặt, acceptance) nằm trong [.docs](./.docs).

## Clone đầy đủ

```bash
git clone --recurse-submodules https://github.com/Legally-Illigal/Tillegal.git
```

Hoặc với repo đã clone:

```bash
git submodule update --init --recursive
```

## Cập nhật submodules về main mới nhất

```bash
git submodule update --remote
git add tillegal-ai tillegal-be tillegal-fe
git commit -m "chore: bump submodules"
```

Cách chạy từng thành phần xem README của repo tương ứng.

## Thành viên dự án

| [<img src="https://github.com/TugNgyn.png" width="90" style="border-radius: 50%" alt="TugNgyn">](https://github.com/TugNgyn) | [<img src="https://github.com/dinhnguyen24021585.png" width="90" style="border-radius: 50%" alt="dinhnguyen24021585">](https://github.com/dinhnguyen24021585) | [<img src="https://github.com/LinhThuyVu.png" width="90" style="border-radius: 50%" alt="LinhThuyVu">](https://github.com/LinhThuyVu) | [<img src="https://github.com/maine1506.png" width="90" style="border-radius: 50%" alt="maine1506">](https://github.com/maine1506) | [<img src="https://github.com/ThuyTrangN.png" width="90" style="border-radius: 50%" alt="ThuyTrangN">](https://github.com/ThuyTrangN) |
| :---: | :---: | :---: | :---: | :---: |
