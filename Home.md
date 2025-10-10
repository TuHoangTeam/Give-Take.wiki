Chào mừng đến với Wiki của dự án Give & Take. Đây là trung tâm tài liệu, nơi lưu trữ toàn bộ thông tin về quá trình nghiên cứu, thiết kế và phát triển ứng dụng.
# Give & Take Wiki Home
## Mục lục
1. [ Project Overview](https://github.com/TuHoangTeam/Give-Take/wiki#1-project-overview)

2. [Market Research](https://github.com/TuHoangTeam/Give-Take/wiki#2-market-research)

3. [Business Model Canvas](https://github.com/TuHoangTeam/Give-Take/wiki#3-business-model-canvas)

4. [MVP Features](https://github.com/TuHoangTeam/Give-Take/wiki#4-mvp-features-t%C3%ADnh-n%C4%83ng-cho-phi%C3%AAn-b%E1%BA%A3n-mvp)

5. [User Flows](https://github.com/TuHoangTeam/Give-Take/wiki#5-user-flows-lu%E1%BB%93ng-ng%C6%B0%E1%BB%9Di-d%C3%B9ng)


***
## 1. Project Overview
- Project Name: Give & Take

- Slogan: Đồ cũ người bỏ, đồ mới người cần - Kết nối cộng đồng, lan tỏa giá trị.

- Project Purpose and Goals:
"Give & Take" là một ứng dụng di động được xây dựng để giải quyết vấn đề xử lý đồ cũ đang gây nhiều bất cập về môi trường, xã hội và niềm tin. Dự án nhằm mục tiêu tạo ra một nền tảng kết nối cộng đồng, đặc biệt là sinh viên và các cộng đồng địa phương (khu trọ, trường học), để họ có thể dễ dàng cho đi, trao đổi hoặc bán lại những món đồ không còn sử dụng. Mục tiêu của chúng tôi là thúc đẩy lối sống bền vững, giảm thiểu rác thải, xây dựng một cộng đồng chia sẻ dựa trên sự tin tưởng và tiện lợi.


***

## 2. Market Research
### Tổng quan:
Thị trường hiện tại có nhiều nền tảng cho phép trao đổi đồ cũ, tuy nhiên chủ yếu tập trung vào mục đích mua bán và chưa giải quyết triệt để các rào cản về niềm tin, sự tiện lợi cho việc cho/tặng miễn phí trong cộng đồng nhỏ.  Chúng tôi đã nghiên cứu 5 giải pháp tương tự để xác định khoảng trống thị trường.

### Phân tích đối thủ cạnh tranh:

| Tên sản phẩm | Điểm mạnh | Điểm yếu | Khoảng trống cho Give & Take |
| :--- | :--- | :--- | :--- |
| **Chợ Tốt** | - Giao diện đơn giản, dễ đăng tin.<br>- Phổ biến tại Việt Nam, lượng người dùng lớn.<br>- Hỗ trợ lọc theo vị trí. | - Thiếu hệ thống xác thực người dùng mạnh mẽ, dễ lừa đảo.<br>- Chủ yếu là mua bán, không tập trung vào cho/tặng miễn phí. | Tập trung vào **xây dựng niềm tin** và **thúc đẩy văn hóa cho/tặng**. |
| **Facebook Marketplace** | - Tích hợp sẵn với Facebook, dễ tiếp cận.<br>- Niềm tin dựa trên profile cá nhân, bạn chung.<br>- Lọc vị trí tốt. | - Không được thiết kế chuyên cho việc cho/tặng.<br>- Nhiều tin giả, khó kiểm soát chất lượng. | Tạo một nền tảng **chuyên biệt, có kiểm duyệt** cho việc trao đổi đồ cũ. |
| **5giay.vn** | - Là một diễn đàn rao vặt lâu đời, miễn phí. | - Giao diện lỗi thời, khó sử dụng với người trẻ.<br>- Không có chat tích hợp, không có hệ thống xác thực.<br>- Không phù hợp cho thiết bị di động. | Cung cấp **trải nghiệm di động mượt mà** và các tính năng hiện đại. |
| **Shopee (Used Items)** | - Hệ thống đánh giá và đảm bảo (Shopee Guarantee) tạo niềm tin cao.<br>- Giao diện và bộ lọc quen thuộc, tốt. | - Tập trung hoàn toàn vào bán hàng, không có tính năng cho/tặng.<br>- Phí vận chuyển có thể cao.<br>- Mang tính toàn quốc, thiếu kết nối cộng đồng địa phương. | Xây dựng **tính kết nối cộng đồng địa phương**, khuyến khích gặp gỡ và trao đổi trực tiếp. |
| **Olio (App quốc tế)** | - Tập trung mạnh vào chia sẻ miễn phí (đặc biệt là đồ ăn).<br>- Xây dựng cộng đồng địa phương mạnh mẽ. | - Chưa phổ biến tại Việt Nam.<br>- Giao diện có thể hơi phức tạp cho người mới. | **Học hỏi mô hình** tập trung vào cộng đồng địa phương và áp dụng cho thị trường đồ cũ đa dạng hơn tại Việt Nam. |

### Gaps and Opportunities (Khoảng trống và Cơ hội):
Nghiên cứu cho thấy một khoảng trống rõ ràng trên thị trường: thiếu một nền tảng tập trung vào việc cho/tặng miễn phí trong các cộng đồng địa phương (như trường đại học, khu trọ). Các giải pháp hiện tại yếu về việc xây dựng niềm tin thông qua xác thực và thiếu các cơ chế tạo động lực (gamification, achievement) để khuyến khích hành vi tái sử dụng. Đây chính là cơ hội để "Give & Take" phát triển, mang đến một giải pháp chuyên biệt, tiện lợi và đáng tin cậy.

***
## 3. Business Model Canvas
Dưới đây là Mô hình Kinh doanh cho ứng dụng Give & Take.

| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Problem (Vấn đề)** | Việc xử lý đồ cũ gặp nhiều bất cập về môi trường, xã hội và niềm tin. |
| **Solution (Giải pháp)** | Ứng dụng "Give & Take" - Nền tảng kết nối cộng đồng trao đổi, tặng, bán đồ cũ. |
| **Value Proposition (Giá trị mang lại)** | - Cho phép mọi người đăng tải đồ cũ, trao đổi với nhau một cách tiện lợi, tiết kiệm và bền vững.<br>- Xây dựng cộng đồng chia sẻ, gắn kết dựa trên sự tin tưởng. |
| **Advantage (Lợi thế cạnh tranh)** | - Tiện lợi, tiết kiệm.<br>- Bền vững, có tính cộng đồng.<br>- Tập trung vào xác thực và xây dựng niềm tin. |
| **Customer/User Segents (Phân khúc khách hàng)** | - **Người cho đi:** Cá nhân, hộ gia đình có đồ cũ.<br>- **Người nhận:** Sinh viên, người thu nhập thấp, người quan tâm lối sống bền vững.<br>- **Tổ chức:** Nhóm thiện nguyện, các tổ chức môi trường. |
| **Metrics (Các chỉ số đo lường)** | Số lượng đồ cũ được đăng tải mỗi tháng. (Kỳ vọng: 20-50 món/tháng). |
| **Channels (Kênh phân phối)** | Cửa hàng ứng dụng di động (App Store, Google Play). |
| **Cost Structure (Cấu trúc chi phí)** | Phí xây dựng và duy trì app. (Hosting, bảo mật, marketing). |
| **Revenue Streams (Dòng doanh thu)** | - Quảng cáo từ các đối tác.<br>- Gói hội viên nâng cao (tính năng premium). |

### Unique Value Proposition (Điểm giá trị độc đáo):
So với các đối thủ, "Give & Take" không chỉ là một nền tảng trao đổi, mà là một công cụ xây dựng cộng đồng bền vững. Chúng tôi tập trung vào việc cho đi miễn phí, thúc đẩy tương tác trong phạm vi hẹp (trường học/khu trọ), và xây dựng niềm tin thông qua hệ thống xác thực và điểm uy tín/thành tựu (achievement)  - điều mà các nền tảng thương mại điện tử thuần túy bỏ qua.

***
## 4. MVP Features (Tính năng cho phiên bản MVP)
Để thu thập những insight giá trị từ người dùng, trước đó nhóm đã tiến hành một cuộc khảo sát. Vui lòng xem thông tin chi tiết tại đường dẫn dưới đây:

[Đánh giá kết quả khảo sát dự án Give & Take](https://docs.google.com/document/d/1GOjrQ9vtuvBOh3jHs4kgWCk4gQ-1QDruAYjFn3x62Jo/edit?usp=sharing).

Dựa trên phân tích khảo sát và để đảm bảo ra mắt sản phẩm nhanh chóng, chúng tôi sử dụng ma trận Tác động - Nỗ lực (Impact-Effort Matrix) để xác định các tính năng cốt lõi cho phiên bản MVP.

### Impact-Effort Matrix:

| | **Low Effort (Nỗ lực thấp)** | **High Effort (Nỗ lực cao)** |
| :--- | :--- | :--- |
| **High Impact (Tác động cao)** | **1. Do First (Làm ngay)**<br>- Đăng/Tìm kiếm đồ dễ dàng<br>- Chat trực tiếp hẹn trao đổi<br>- Bộ lọc tìm kiếm cơ bản (loại đồ, tình trạng)<br>- Đăng ký/Đăng nhập | **2. Plan (Lên kế hoạch)**<br>- Hệ thống điểm uy tín/đánh giá người dùng<br>- Xác thực người dùng (vd: email sinh viên) |
| **Low Impact (Tác động thấp)** | **3. Fill-ins (Làm nếu có thời gian)**<br>- Gợi ý đồ theo nhu cầu cá nhân<br>- Hệ thống thành tựu (achievement) đơn giản | **4. Postpone (Để sau)**<br>- Tích hợp bản đồ tìm kiếm vị trí địa lý gần nhất<br>- Thông báo wishlist |


### Justification for MVP Features (Lý giải lựa chọn):

Các tính năng trong nhóm "Do First" được chọn cho MVP vì chúng giải quyết trực tiếp nhu cầu lớn nhất của người dùng với nỗ lực phát triển hợp lý:
   - Đăng và tìm kiếm đồ dễ dàng: 73.3% người dùng cho rằng đây là tính năng quan trọng nhất.  Nó là chức năng cốt lõi của ứng dụng.
   - Chat trực tiếp: 60% người dùng mong muốn tính năng này để dễ dàng hẹn gặp và trao đổi. 
- Bộ lọc tìm kiếm chi tiết: 50% người dùng muốn có bộ lọc để tìm kiếm hiệu quả hơn.  MVP sẽ bao gồm các bộ lọc cơ bản nhất.
- Đăng ký/Đăng nhập: Cần thiết để quản lý người dùng và xây dựng niềm tin.
Các tính năng về uy tín và xác thực (Plan) có tác động rất cao (78.3% người dùng tin tưởng hơn nếu thông tin được xác thực ), nhưng đòi hỏi nỗ lực lớn hơn nên sẽ được phát triển ngay sau MVP.


***
## 5. User Flows (Luồng người dùng)
Dưới đây là luồng xử lý cho 2 tính năng MVP quan trọng nhất.

### User Flow 1: Đăng một món đồ cũ để cho đi
1. Bắt đầu**: Người dùng mở ứng dụng và đã đăng nhập.
2. Nhấn nút "Đăng tin":** Nhấn vào biểu tượng dấu "+" trên thanh điều hướng.
3. Thêm hình ảnh:** Chọn tải lên ảnh từ thư viện hoặc chụp ảnh mới.
4. Nhập thông tin:**
  - Tiêu đề món đồ.
  - Mô tả chi tiết (tình trạng, lý do cho đi). 
  - Chọn danh mục (quần áo, sách, đồ điện tử...).
  - Chọn hình thức (Cho tặng / Trao đổi).
5. Chọn vị trí: Chọn khu vực/trường học.
6. Xác nhận và Đăng: Xem lại thông tin và nhấn "Đăng".
7. Kết thúc: Món đồ xuất hiện trên trang chủ và trong hồ sơ cá nhân của người dùng.

### User Flow 2: Tìm và liên hệ xin một món đồ
1. Bắt đầu: Người dùng mở ứng dụng và đã đăng nhập.
2. Tìm kiếm:
   - Sử dụng thanh tìm kiếm để nhập từ khóa.
   - Hoặc, sử dụng bộ lọc để thu hẹp kết quả theo danh mục, vị trí.
3. Xem danh sách kết quả: Lướt xem các món đồ phù hợp.
4. Chọn một món đồ: Nhấn vào một món đồ để xem chi tiết (hình ảnh, mô tả, thông tin người đăng).
5. Bắt đầu trò chuyện: Nhấn nút "Chat" hoặc "Tôi muốn xin".
6. Gửi tin nhắn: Soạn và gửi tin nhắn cho người đăng để hỏi thêm thông tin hoặc hẹn thời gian/địa điểm nhận đồ.
7. Kết thúc: Cuộc trò chuyện được mở ra trong tab "Tin nhắn".

## 5. User Flows (Luồng người dùng)
Dưới đây là các luồng tính năng MVP quan trọng.

### User Flow 1: Đăng một món đồ cũ để cho đi
1. Bắt đầu**: Người dùng mở ứng dụng và đã đăng nhập.
2. Nhấn nút "Đăng tin":** Nhấn vào biểu tượng dấu "+" trên thanh điều hướng.
3. Thêm hình ảnh:** Chọn tải lên ảnh từ thư viện hoặc chụp ảnh mới.
4. Nhập thông tin:**
  - Tiêu đề món đồ.
  - Mô tả chi tiết (tình trạng, lý do cho đi). 
  - Chọn danh mục (quần áo, sách, đồ điện tử...).
  - Chọn hình thức (Cho tặng / Trao đổi).
5. Chọn vị trí: Chọn khu vực/trường học.
6. Xác nhận và Đăng: Xem lại thông tin và nhấn "Đăng".
7. Kết thúc: Món đồ xuất hiện trên trang chủ và trong hồ sơ cá nhân của người dùng.

### User Flow 2: Tìm và liên hệ xin một món đồ
1. Bắt đầu: Người dùng mở ứng dụng và đã đăng nhập.
2. Tìm kiếm:
   - Sử dụng thanh tìm kiếm để nhập từ khóa.
   - Hoặc, sử dụng bộ lọc để thu hẹp kết quả theo danh mục, vị trí.
3. Xem danh sách kết quả: Lướt xem các món đồ phù hợp.
4. Chọn một món đồ: Nhấn vào một món đồ để xem chi tiết (hình ảnh, mô tả, thông tin người đăng).
5. Bắt đầu trò chuyện: Nhấn nút "Chat" hoặc "Tôi muốn xin".
6. Gửi tin nhắn: Soạn và gửi tin nhắn cho người đăng để hỏi thêm thông tin hoặc hẹn thời gian/địa điểm nhận đồ.
7. Kết thúc: Cuộc trò chuyện được mở ra trong tab "Tin nhắn".

### User Flow 3: Đăng ký tài khoản mới
Luồng này mô tả các bước một người dùng mới thực hiện để tạo tài khoản, một bước quan trọng để xây dựng một cộng đồng đáng tin cậy.

1. Bắt đầu: Người dùng mở ứng dụng lần đầu tiên.
2. Màn hình chào mừng: Ứng dụng hiển thị màn hình chào mừng với hai lựa chọn: "Đăng nhập" và "Đăng ký".
3. Chọn "Đăng ký": Người dùng nhấn vào nút "Đăng ký".
4. Nhập thông tin: Ứng dụng hiển thị form đăng ký yêu cầu các thông tin cơ bản như:
   - Họ và tên.
   - Địa chỉ email.
   - Mật khẩu.
   - Xác nhận mật khẩu.
5. Gửi thông tin: Người dùng điền đầy đủ thông tin và nhấn nút "Đăng ký".
6. Xác thực Email:
   - Hệ thống gửi một email xác thực đến địa chỉ người dùng đã cung cấp.
   - Ứng dụng hiển thị thông báo: "Vui lòng kiểm tra email để xác thực tài khoản".
7. Kích hoạt tài khoản: Người dùng mở email và nhấn vào đường link xác thực.
8. Đăng nhập tự động: Sau khi xác thực thành công, ứng dụng tự động đăng nhập và chuyển người dùng đến màn hình chính.
9. Kết thúc: Người dùng đã sẵn sàng để sử dụng các tính năng của ứng dụng.

### User Flow 4: Quản lý món đồ đã đăng và hoàn tất giao dịch
Luồng này mô tả cách người cho (Giver) quản lý tin đăng của mình sau khi có người liên hệ, cho đến khi hoàn tất giao dịch.

1. Bắt đầu: Người cho nhận được tin nhắn từ một người muốn xin đồ (Receiver).
2. Kiểm tra tin nhắn: Người cho vào mục "Tin nhắn" để xem và trả lời người nhận.
3. Thỏa thuận trao đổi: Hai bên sử dụng tính năng chat để trao đổi thêm thông tin và thống nhất thời gian, địa điểm giao nhận.
4. Giao dịch ngoài đời thực: Hai bên gặp mặt và hoàn tất việc cho/nhận đồ.
5. Cập nhật trạng thái: Người cho quay lại ứng dụng và vào mục "Quản lý tin đăng" trong hồ sơ cá nhân.
6. Chọn món đồ đã cho: Tìm và chọn món đồ vừa giao dịch thành công.
7. Đánh dấu "Đã tặng": Nhấn vào tùy chọn, ví dụ: "Đánh dấu đã tặng" hoặc "Ẩn tin".
8. Xác nhận: Hệ thống hiển thị hộp thoại yêu cầu xác nhận. Người cho nhấn "Đồng ý".
9.Giao dịch hoàn tất:
- Hệ thống cập nhật trạng thái món đồ, ẩn nó khỏi trang tìm kiếm công khai.
- Hệ thống tự động mở ra một lời nhắc, mời người cho để lại đánh giá cho người nhận (chuyển tiếp sang User Flow 5).
10. Kết thúc: Giao dịch được ghi nhận là hoàn thành trong hệ thống.

### User Flow 5: Để lại đánh giá sau khi trao đổi
Luồng này rất quan trọng để xây dựng niềm tin trong cộng đồng, một yếu tố mà khảo sát đã nhấn mạnh là rào cản lớn.

1. Bắt đầu: Ngay sau khi một giao dịch được đánh dấu là hoàn thành (theo User Flow 4).
2. Hệ thống gợi ý đánh giá: Ứng dụng hiển thị một thông báo cho người cho: "Giao dịch thành công! Bạn vui lòng để lại đánh giá cho [Tên người nhận] để xây dựng cộng đồng uy tín nhé."
3. Mở màn hình đánh giá: Người cho nhấn vào thông báo và được chuyển đến màn hình đánh giá.
4. Thực hiện đánh giá: Trên màn hình này, người cho có thể:
   - Chấm điểm uy tín (ví dụ: từ 1 đến 5 sao).
   - Viết một vài nhận xét ngắn (không bắt buộc).
5. Gửi đánh giá: Người cho nhấn nút "Gửi đánh giá".
6. Cập nhật hồ sơ:
   - Hệ thống lưu lại đánh giá và cập nhật điểm uy tín/lịch sử nhận xét trên hồ sơ của người nhận.
   - Đồng thời, hệ thống gửi một thông báo cho người nhận, khuyến khích họ cũng để lại đánh giá cho người cho.
7. Kết thúc: Đánh giá được hoàn tất, góp phần tăng độ tin cậy cho cả hai người dùng.

