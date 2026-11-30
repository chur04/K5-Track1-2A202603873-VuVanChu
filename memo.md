# Teardown · Cursor

**Họ tên:** Vũ Văn Chủ  
**Mã học viên:** 2A202603873  
**Thời điểm phân tích:** 30/11/2026

**Vì sao chọn:** Cursor đưa AI vào công việc lập trình hằng ngày và hỗ trợ cả model của bên khác. Sản phẩm cũng đã phát triển model riêng, nên đây là trường hợp tốt để xem một công cụ viết code còn có giá trị gì ngoài năng lực của model. Tôi chọn góc nhìn của lập trình viên trong một nhóm nhỏ đang sửa và phát triển một codebase có sẵn.

**Phạm vi bằng chứng:** Bài sử dụng tài liệu công khai và review, không khẳng định đã tự dùng thử Cursor. Thông báo tính năng của công ty cho biết sản phẩm *được thiết kế* để làm gì; chúng không tự chứng minh hiệu quả trong mọi dự án. Các nhận định về động cơ, sức giữ chân và khả năng sao chép dưới đây là suy luận hoặc giả định, không phải số liệu đo được.

## §1. Timeline

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao là nước đi lớn | Nguồn |
|---|---|---|---|---|
| 23/01/2025 | Cursor 0.45 đưa quy tắc cấp repository vào `.cursor/rules`, cải thiện khả năng hiểu codebase và hỗ trợ thêm model DeepSeek. | Cursor đã có Agent và đang kết hợp nhiều model với ngữ cảnh dự án. | Quy tắc được lưu cùng dự án giúp hướng dẫn agent theo cách làm của nhóm, thay vì giải thích lại ở mỗi lần hỏi. | [Cursor 0.45](https://cursor.com/changelog/0-45-x) |
| 04/06/2025 | Cursor 1.0 mở rộng Background Agent và ra Bugbot review pull request (PR). | Background Agent trước đó mới ở giai đoạn truy cập sớm; thông báo 1.0 nói người bật Privacy Mode lúc đó chưa dùng ngay được agent này. | Công việc mở rộng từ phiên chỉnh sửa của một người sang chạy tác vụ ở nền và phản hồi ngay trong PR của nhóm. | [Cursor 1.0](https://cursor.com/changelog/1-0) |
| 29/10/2025 | Cursor 2.0 ra Composer, model lập trình đầu tiên của hãng, cùng giao diện chạy nhiều agent song song. | Ngày 29/09/2025, Anthropic đưa Claude Code vào VS Code dưới dạng extension, với thay đổi hiển thị trực tiếp trong IDE. | Cursor đầu tư cả model lẫn cách điều phối agent; cạnh tranh vì thế không chỉ nằm ở ô chat trong editor. | [Cursor 2.0](https://cursor.com/changelog/2-0), [Anthropic: Claude Code](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously) |
| 05/03/2026 | Cursor ra Automations: agent chạy theo lịch hoặc khi có sự kiện từ Slack, Linear, GitHub và các hệ thống khác. | Trước đó Cursor đã mở Cloud Agents từ nhiều nơi làm việc và cho agent tự thao tác trên máy tính. | Tác vụ có thể bắt đầu từ sự kiện trong quy trình nhóm, không cần chờ lập trình viên mở editor và nhập yêu cầu. | [Automations](https://cursor.com/blog/automations), [Cloud Agents, 24/02/2026](https://cursor.com/blog/agent-computer-use) |

## §2. JTBD và bốn lực

**Nhóm người dùng:** Lập trình viên trong nhóm nhỏ chịu trách nhiệm sửa lỗi hoặc thêm chức năng vào một repository đang được nhiều người cùng phát triển.

**JTBD:** “Khi tôi nhận một yêu cầu thay đổi trong codebase có nhiều file và chưa hiểu hết các phần liên quan, tôi muốn tìm đúng chỗ cần sửa, tạo và kiểm tra thay đổi, để hoàn thành công việc nhanh mà không phá vỡ chức năng hiện có.”

**Cách cũ:** Đọc issue và tài liệu, tìm kiếm bằng IDE hoặc `grep`, hỏi đồng đội, tự sửa từng file, chạy test rồi mở PR để đồng đội review. Có thể dùng chatbot riêng để hỏi, nhưng thường phải tự chọn và đưa ngữ cảnh vào cuộc trò chuyện. Đây là mô tả cách làm điển hình được giả định cho nhóm trên, không phải khảo sát toàn bộ lập trình viên.

| Lực | Phân tích |
|---|---|
| **Đẩy** | Tìm đúng file, hiểu quan hệ giữa các phần và lặp lại các bước sửa/test tốn thời gian; chuyển ngữ cảnh giữa editor, tài liệu và công cụ hỏi đáp cũng gây gián đoạn. Đây là giả định về khó khăn của nhóm mục tiêu. |
| **Kéo** | Cursor đặt agent trong editor, có tìm kiếm theo ngữ nghĩa trong codebase và có thể kết nối quy trình PR. Một người dùng được G2 xác thực, Antonio T., viết ngày 29/07/2026 rằng tích hợp trong editor và sửa nhiều file giúp tiết kiệm thời gian; đây là một trải nghiệm cá nhân, không đại diện cho mọi người. [Tìm kiếm theo ngữ nghĩa](https://cursor.com/blog/semsearch), [review G2](https://www.g2.com/products/cursor/reviews). |
| **Thói quen** | Người dùng đã quen IDE, phím tắt, extension, cách tự kiểm tra và quy trình review hiện tại. Chuyển công cụ có chi phí học và cấu hình; điều này là suy luận. Việc Cursor dựa trên trải nghiệm quen thuộc của VS Code có thể giảm một phần rào cản, theo review Antonio T. trên [G2](https://www.g2.com/products/cursor/reviews). |
| **Nỗi lo** | Agent có thể sửa quá rộng, bỏ sót chi tiết dự án, làm lộ mã hoặc tiêu tốn nhiều tài nguyên. Hitarth Anand R. viết ngày 30/07/2026 trên [G2](https://www.g2.com/products/cursor/reviews) rằng AI đôi khi sửa rộng hơn yêu cầu và mất ngữ cảnh ở codebase lớn; Antonio T. trên cùng trang phản ánh mức dùng RAM và giới hạn credit. Một [người dùng trên Reddit](https://www.reddit.com/r/cursor/comments/1k94oye) mô tả lo ngại mã không liên quan bị xóa. Đây là phản hồi cá nhân, không đo tỷ lệ lỗi. Về dữ liệu, [Cursor](https://cursor.com/blog/secure-codebase-indexing) mô tả việc tải file lên khi tạo chỉ mục ban đầu, do đó việc dùng ngữ cảnh codebase cũng đặt ra câu hỏi về quyền truy cập và xử lý mã. |

**Lực mạnh nhất — lực kéo**, theo đánh giá của AI cho nhóm mục tiêu: giảm việc phải tự tìm và chuyển ngữ cảnh trong lúc sửa nhiều file đem lại lợi ích ngay trong công việc mỗi ngày. Đánh giá này chưa được kiểm chứng bằng phỏng vấn hoặc số liệu chuyển đổi; với nhóm có yêu cầu bảo mật cao, nỗi lo có thể mạnh hơn.

## §3. Wrapper hay moat

**Cách đọc:** “Bù model yếu” là giá trị dễ co lại khi model nền tự xử lý tốt hơn; “bền” là giá trị vẫn hữu ích khi model mạnh lên, nhưng không đồng nghĩa với độc quyền hay không thể sao chép. Lớp model được đánh giá theo khả năng thay thế của chức năng AI, còn model riêng có thể là năng lực bổ sung, không tự động chứng minh moat.

### Bậc 1–2 · Bóc lớp và thử “model ngày mai”

| Lớp | Có không? Bằng chứng | Nếu model ngày mai tự làm được tính năng chính | Nhãn và lý do |
|---|---|---|---|
| **Model nền** | Có cả model bên ngoài lẫn model do Cursor phát triển. [Danh sách model](https://cursor.com/docs/models-and-pricing) có Claude, GPT, Gemini và Composer; [báo cáo Composer 2](https://cursor.com/resources/Composer2.pdf) nói Cursor chọn Kimi K2.5 làm model cơ sở rồi tiếp tục huấn luyện. | Model bên ngoài mạnh hơn có thể tự viết và sửa code tốt hơn; Composer vẫn có thể mang lợi ích về tốc độ/chi phí hoặc chuyên môn hóa, nhưng cần so sánh độc lập. | **Bù model yếu** đối với năng lực sinh/sửa code cơ bản: model cạnh tranh có thể làm cùng việc. Không xem điều đó là bằng chứng Composer không có giá trị riêng. |
| **Giao diện và prompt** | Có editor, bảng agent và xem thay đổi nhiều file; [Cursor 2.0](https://cursor.com/changelog/2-0) mô tả giao diện agent và code review. | Hãng model cũng có thể cung cấp chat, diff và chỉnh sửa trong IDE. | **Bù model yếu:** giao diện gọi model và prompt đơn thuần dễ bị thay thế; phần thao tác với dự án gắn với quy trình được xét riêng bên dưới. |
| **Quy trình** | Có: Bugbot bình luận trên PR và chuyển lỗi về editor để sửa; agent chạy nền; Automations nhận sự kiện. [Cursor 1.0](https://cursor.com/changelog/1-0), [Automations](https://cursor.com/blog/automations). | Dù model tự viết code tốt, nhóm vẫn cần nhận việc, chạy kiểm tra và đưa thay đổi qua PR để con người duyệt. | **Bền:** chuỗi bước và điểm bàn giao tiếp tục hữu ích; hiệu quả và mức dùng thực tế chưa có số liệu độc lập ở đây. |
| **Tích hợp vào công việc hằng ngày** | Có: [Cloud Agents](https://cursor.com/docs/cloud-agent) mô tả kết nối GitHub, Slack, Linear và các công cụ khác; `.cursor/rules` nằm trong repository. | Model mạnh vẫn cần được cấp quyền và kết nối đúng kho mã, issue và kênh làm việc. | **Bền:** kết nối giúp giảm chuyển công cụ, nhưng đối thủ cũng có thể xây các tích hợp tương tự. |
| **Dữ liệu riêng của khách** | Có quyền truy cập codebase và rules của dự án khi được cấu hình; Cursor xây chỉ mục tìm kiếm từ codebase và mô tả cơ chế dùng lại chỉ mục trong cùng nhóm. [Indexing](https://cursor.com/blog/secure-codebase-indexing), [rules](https://cursor.com/changelog/0-45-x). | Model tổng quát không tự biết mã và quy tắc riêng nếu không được khách cung cấp. | **Bền:** ngữ cảnh dự án giúp trả lời đúng việc; dữ liệu thuộc khách, không mặc nhiên là dữ liệu độc quyền của Cursor và khách có thể cấp cho đối thủ khác. |
| **Cách đánh giá chất lượng** | Có ở cấp sản phẩm: [CursorBench](https://cursor.com/blog/cursorbench) dùng tác vụ từ phiên làm việc của đội Cursor, đánh giá nhiều mặt như đúng chức năng và chất lượng code. Chưa thấy bằng chứng công khai rằng chuyên gia của từng khách hàng trực tiếp chấm mọi kết quả. | Model mạnh vẫn cần được đo trên tác vụ thực, và nhóm khách vẫn cần test/review thay đổi của mình. | **Bền:** tập đánh giá và quy trình đánh giá giúp chọn/cải thiện hệ thống; đây là benchmark do chính Cursor xây nên kết quả cần đọc cùng giới hạn và phương pháp của hãng. |
| **Kênh và lòng tin** | Có kênh qua editor, GitHub và công cụ nhóm; Cursor công bố thông tin bảo mật trên [trang security](https://cursor.com/security). | Đội vẫn cần quyền truy cập, kiểm soát và tin tưởng nhà cung cấp dù model tốt hơn. | **Bền nhưng có điều kiện:** tích hợp và cam kết bảo mật hỗ trợ việc mua/dùng; tài liệu công ty không chứng minh khách đều tin hoặc chi phí chuyển đổi cao. |
| **Phụ thuộc model** | **Có, nhưng không chỉ một nhà cung cấp:** Cursor hỗ trợ nhiều model, đồng thời có Composer của mình. [Models & Pricing](https://cursor.com/docs/models-and-pricing), [Composer 2](https://cursor.com/blog/composer-2). Quyền chọn model phụ thuộc gói và tính năng. | Có thể thay model cho một số tác vụ, nhưng chất lượng, giá, khả năng dùng công cụ và dữ liệu gửi đi có thể khác; không có bằng chứng đổi model là tương đương hoàn toàn. | **Bền có điều kiện:** lựa chọn nhiều model giảm rủi ro phụ thuộc một hãng, nhưng vẫn phụ thuộc vào model và hợp đồng/capacity của nhà cung cấp. |

**Bằng chứng về tác động của ngữ cảnh:** Trong [đánh giá công bố ngày 06/11/2025](https://cursor.com/blog/semsearch), Cursor báo cáo công cụ tìm kiếm ngữ nghĩa làm tăng độ chính xác trả lời trung bình 12,5% so với cấu hình không có công cụ này; thử nghiệm A/B dùng cùng model cũng ghi nhận tỷ lệ mã được giữ lại tăng 0,3%, và tăng 2,6% với codebase từ 1.000 file. Đây là kết quả do chính Cursor báo cáo trong điều kiện thử nghiệm của họ, không phải cam kết rằng mọi nhóm sẽ đạt mức tăng tương tự; tỷ lệ mã còn được giữ lại cũng không đồng nghĩa mã hoàn toàn đúng.

**Giới hạn bảo mật và đánh giá:** [Tài liệu `.cursorignore`](https://cursor.com/docs/reference/ignore-file) nói có thể hạn chế agent truy cập file, nhưng terminal và MCP không bị chặn theo cùng cơ chế; không nên hiểu cài đặt này là bảo vệ tuyệt đối. [CursorBench](https://cursor.com/blog/cursorbench) được xây từ các phiên của đội Cursor, còn blog tập trung vào tính đúng của lời giải; vì vậy đây là bằng chứng về cách hãng đo chất lượng, chưa phải kiểm chứng độc lập cho từng khách hàng.

**Liên hệ JTBD:** Codebase, rules, tìm kiếm và quy trình sửa–kiểm tra–PR giúp lập trình viên tìm đúng chỗ và hoàn tất thay đổi trong ngữ cảnh của nhóm. Theo suy luận, lực giữ mạnh nhất là **quy trình tích hợp với ngữ cảnh dự án**: khi các rules, kết nối và cách review đã được thiết lập, chuyển đi cần cấu hình và kiểm chứng lại. Đây không phải bằng chứng về tỷ lệ giữ chân; vì dữ liệu thuộc khách, nhóm vẫn có thể chuyển sang công cụ khác.

### Bậc 3 · Thử “chép trong 6 tháng”

Mốc sáu tháng dưới đây là đánh giá khả năng, không phải cam kết rằng đối thủ chắc chắn làm được.

| Lớp bền | Đối thủ cần gì để sao chép trong sáu tháng? | Ghép với lớp khác và giới hạn |
|---|---|---|
| Quy trình | Xây agent sửa code, chạy test, tạo PR, thêm review và vận hành môi trường an toàn; cần kỹ sư, hạ tầng và thời gian thử nghiệm. **Có thể sao chép từng bước**, chất lượng tổng thể chưa chắc tương đương. | PR, kiểm thử và quy tắc dự án tạo thành một vòng; thiếu một bước làm vòng kém hữu ích hơn. |
| Tích hợp | Làm kết nối GitHub, Slack, Linear, xử lý xác thực, quyền truy cập và bảo trì API; sáu tháng có thể đủ cho các kết nối phổ biến, tùy nguồn lực. | Tích hợp chỉ có ích khi đi cùng quyền, ngữ cảnh codebase và quy trình review. |
| Dữ liệu khách | Không thể tự lấy code riêng: phải được khách cấp quyền, lập chỉ mục và tôn trọng quyền truy cập. Có thể xây công nghệ tương tự trong sáu tháng; chuyển từng khách còn phụ thuộc khách. | Codebase ghép với rules và tìm kiếm giúp agent tìm ngữ cảnh; cả hai có thể chuyển nếu khách đồng ý, nên không phải dữ liệu độc quyền của Cursor. |
| Đánh giá chất lượng | Cần tập tác vụ thật, tiêu chí đúng/sai, môi trường chạy và người kiểm tra; có thể dựng benchmark tương tự nhưng cần thời gian tích lũy và cập nhật. | Kết quả đánh giá chỉ có ý nghĩa với model, công cụ và quy trình chạy cụ thể; một bảng điểm riêng không đủ tạo moat. |
| Kênh và lòng tin | Cần phân phối trong IDE và công cụ nhóm, quy trình bảo mật, hỗ trợ và quan hệ khách hàng; có thể thiết lập tính năng nhanh hơn xây dựng sự tin cậy. | Quyền truy cập và niềm tin tạo điều kiện để tích hợp và dùng dữ liệu; một sự cố cũng có thể làm suy yếu cả cụm. |
| Lựa chọn model | Cần hợp đồng hoặc cách triển khai nhiều model, bộ định tuyến và kiểm thử tương thích; đối thủ lớn có thể thực hiện, nhưng không bảo đảm thay model không đổi chất lượng. | Gắn với đánh giá chất lượng và quy trình agent; model tốt mà không chạy được công cụ phù hợp vẫn có thể thất bại trong tác vụ. |

**Hãng model đã bước vào:** Ngày 29/09/2025, Anthropic công bố [Claude Code extension cho VS Code](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously), có sidebar và diff trực tiếp. Trước đó, trong [hướng dẫn tháng 04/2025](https://www.anthropic.com/research/claude-code-best-practices), Anthropic đã mô tả Claude Code tương tác với GitHub để tạo PR, xử lý comment và tự động hóa từ sự kiện GitHub. Hai nguồn cho thấy hãng model đã đi vào cả giao diện lẫn quy trình lập trình, nhưng không chứng minh Claude Code sao chép đầy đủ mọi tích hợp hoặc chỉ mục của Cursor. Do đó không thể coi riêng editor, diff hay khả năng tạo PR là lợi thế phòng thủ chắc chắn.

### Bậc 4 · Kết luận

**Lớp bọc của Cursor vừa, vì quy trình agent, ngữ cảnh codebase và tích hợp công cụ tạo giá trị ngoài model nhưng từng lớp có thể bị sao chép và dữ liệu vẫn thuộc khách; kết luận này sai nếu trong thực tế các nhóm chuyển sang công cụ của hãng model với cùng kết nối, chất lượng và chi phí chuyển đổi không đáng kể, hoặc ngược lại nếu có bằng chứng các lớp kết hợp tạo chi phí chuyển đổi cao và duy trì lợi thế lâu dài.**

Đánh giá “vừa” phản ánh bằng chứng hiện có, không khẳng định Cursor không có moat. Chưa có dữ liệu công khai trong bài về tỷ lệ rời bỏ, chi phí chuyển đổi hay kết quả thử nghiệm tương đương giữa các sản phẩm.

## §4. Dự đoán

**Dự đoán cho 6–12 tháng sau 30/11/2026:** Đến **30/11/2027**, Cursor sẽ công bố một khả năng mới cho Automations: quản trị viên thiết lập quy tắc yêu cầu người được chỉ định phê duyệt ngay trong Slack **trước khi một automation được kích hoạt bởi sự kiện bắt đầu thực thi**, theo loại sự kiện hoặc repository. Đây là dự đoán, không phải kế hoạch đã được công bố.

**Mốc đã có để tránh tính nhầm:** Tính đến các tài liệu đã kiểm tra, Cursor đã có [cơ chế Auto-review cho lệnh và công cụ trong editor](https://cursor.com/changelog/auto-review), [giới hạn MCP theo môi trường và vai trò agent](https://cursor.com/docs/release-notes/cloud-agents), cùng [automation phân phối và phê duyệt PR](https://cursor.com/docs/cloud-agent/automations). Những chức năng đó không đủ xác nhận dự đoán về bước con người phê duyệt trong Slack *trước khi chạy* theo quy tắc quản trị viên; tìm kiếm nguồn công khai chưa chứng minh chắc chắn tính năng dự đoán chưa tồn tại.

**Cơ sở:** Dự đoán dựa vào lớp **quy trình và tích hợp** ở §3. Nước đi Automations ngày 05/03/2026 (§1) cho thấy Cursor đã chuyển từ việc người dùng tự gọi agent sang tác vụ theo sự kiện; càng chạy trong quy trình chung, nỗi lo về sửa sai và quyền truy cập (§2) càng có thể khiến nhóm cần kiểm soát rõ hơn. Đây là suy luận, không phải kế hoạch của Cursor.

**Cách kiểm tra:** Đến hạn, tìm một thông báo hoặc changelog chính thức có ngày từ 01/12/2026 đến 30/11/2027 mô tả đồng thời việc cấu hình quy tắc ở cấp quản trị, phê duyệt của người được chỉ định trong Slack và chặn tác vụ theo sự kiện trước khi nó chạy. Chỉ Auto-review lệnh, phê duyệt PR sau khi agent chạy, thay đổi giao diện hoặc quảng bá lại chức năng cũ không tính. Nếu không có thông báo thỏa điều kiện, coi dự đoán là sai hoặc chưa được xác nhận công khai.

## §5. AI log

| Việc | Người thực hiện | Cách kiểm tra và giới hạn |
|---|---|---|
| Viết JTBD, bốn lực, gắn nhãn từng lớp, đánh giá khả năng sao chép và dự đoán | AI Codex | AI so từng nhận định với nguồn liên kết; các phán đoán chưa có số liệu được ghi là suy luận hoặc giả định. Không khẳng định đã phỏng vấn người dùng, tự khảo sát hay soát chéo với bạn cùng bàn. |
| Rà soát và bổ sung bằng chứng theo yêu cầu sau bản thảo | AI Codex | AI mở lại nguồn gốc, bổ sung kết quả tìm kiếm ngữ nghĩa, giới hạn `.cursorignore` và ví dụ cạnh tranh; sửa dự đoán sau khi phát hiện Cursor đã có một số quyền quản trị. Kiểm tra HTTP tự động với G2 và Reddit bị chặn, nhưng nội dung review được đọc qua công cụ duyệt web; người học nên tự mở lại. |
