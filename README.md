# Quản lý đa tài khoản (Multi-Agent Account Manager)

[![LINUX DO](https://img.shields.io/badge/Community-LINUX%20DO-0064e0?style=flat-square)](https://linux.do/)

Công cụ đa nền tảng (macOS / Windows / Android / iOS) xây dựng trên Tauri 2 giúp cô lập phiên và chuyển đổi nhanh nhiều tài khoản trợ lý AI; tên ứng dụng sau khi cài đặt là **Quản lý đa tài khoản**.

## Dịch vụ hỗ trợ & Tính năng cốt lõi

| Dịch vụ | Trạng thái | Mô tả |
| --- | --- | --- |
| **Muse · Meta** | Đã bật | Cô lập phiên độc lập, kênh giao thức Noise/Protobuf gốc (hỗ trợ truyền đa phương tiện), nhận diện email, đồng bộ chi tiết hạn mức & hạn mức bổ sung, xem trước Space |
| **Hark** | Đã bật | Cô lập phiên độc lập, gửi/nhận giao thức gốc & đăng nhập PKCE qua trình duyệt hệ thống không cần dán thủ công, nhận diện email, đồng bộ hạn mức kép ngày/tháng |
| **Cue (`cue.im`)** | Đã bật | Chat đơn & chat nhóm theo giao thức RPC + Socket.IO luồng trực tiếp gốc, đăng nhập Google OAuth qua trình duyệt hệ thống không cần dán, đồng bộ điểm hạn mức ngày/bổ sung |
| **API ngoài / CLI Agent** | Hỗ trợ chat đơn/nhóm | API tương thích OpenAI hỗ trợ chat đơn và chat nhóm trên mọi nền tảng; công cụ CLI cục bộ hỗ trợ chat đơn và chat nhóm hỗn hợp trên máy tính |

- **Cô lập đa tài khoản ở cấp hệ điều hành**: macOS và iOS (iOS 17+) dùng UUID `WKWebsiteDataStore` độc lập; Windows dùng `UserDataFolder` riêng cho từng WebView2; Android dùng `MULTI_PROFILE` độc lập của WebView.
- **Chat đơn nhẹ gốc & kênh giao thức trực tiếp (đa nền tảng)**:
  - **Muse**: Kết nối trực tiếp qua cổng GraphQL và WebSocket mã hóa `Noise_XX_25519_AESGCM_SHA256` + Protobuf cho hội thoại và tệp đa phương tiện, tự động chuyển về WebView khi bị giới hạn hoặc gặp lỗi.
  - **Hark**: Gửi/nhận gốc và tải tệp đính kèm qua `/api/conversations/main`, `/api/sync/poll`, `/api/messages/send`; hỗ trợ mở trình duyệt mặc định của hệ thống để hoàn tất cấp quyền OAuth Hark PKCE + Loopback và ghi thẳng Cookie tên miền phụ (`.hark.com`), không cần sao chép/dán Cookie thủ công.
  - **Cue (`cue.im`)**: Chat đơn, chat nhóm và đồng bộ hạn mức điểm gốc qua `UserService` / `SessionService` RPC + kênh luồng Socket.IO; hỗ trợ Google OAuth qua trình duyệt hệ thống / `ASWebAuthenticationSession` và kết nối nhanh bằng Token / Cookie.
  - **Thẻ chat đơn nhẹ (chuyển nhanh 1 chạm cho Hark / Muse)**: Hỗ trợ bật chế độ chat đơn nhẹ gốc tại biểu tượng ⚡ trên dòng tài khoản hoặc trong «Cài đặt tài khoản» (trò chuyện trực tiếp, tự động phê duyệt & thẻ cấp quyền tương tác, mở liên kết Markdown ngoài ứng dụng, xuất hội thoại và tìm kiếm toàn văn), giải phóng bộ nhớ WebView bên phải/chạy nền; có thể chuyển về giao diện web bằng 1 chạm khi cần thao tác phức tạp.
- **Bố cục di động phong cách WeChat / QQ (iOS / Android)**:
  - Thanh điều hướng dưới cùng gồm 3 mục **«Tin nhắn»**, **«Danh bạ»**, **«Tôi»**, hỗ trợ menu nhanh `+` ở góc trên bên phải; «Danh bạ» dùng nhóm thu gọn kiểu QQ (Nhóm chat của tôi / Muse / Hark / Cue / Thành viên API·CLI) kèm tìm kiếm tức thì; chat đơn và chat nhóm hiển thị toàn màn hình, ảnh đại diện đối xứng hai bên và mốc thời gian ở giữa theo từng 5 phút/qua ngày; đồng bộ toàn cục, cài đặt, giao diện, quản lý nhóm proxy và kiểm tra cập nhật tập trung tại trang **«Tôi»**.
- **Cộng tác chat nhóm nhiều tài khoản (đa nền tảng)**:
  - Bản máy tính hỗ trợ kết hợp thành viên web và thành viên giao thức; bản di động (iOS / Android) tham gia chat nhóm qua giao thức gốc và OpenAI API; hỗ trợ `@thành_viên(kênh)` để phân biệt tài khoản trùng tên giữa các kênh, đồng thời hiển thị và tải trực tiếp tệp đính kèm đa phương tiện từ kênh giao thức.
  - Hỗ trợ 3 chế độ cộng tác: **Thảo luận song song**, **Luồng đánh giá** và **Chuyển tiếp A2A**, hỗ trợ định tuyến bằng `@thành_viên`, `@kênh` và `@tất_cả`; khi tự động chọn tài khoản theo kênh sẽ ưu tiên tài khoản còn nhiều hạn mức và tự động tạm nghỉ/chuyển đổi khi lỗi.
  - Hỗ trợ **Ngữ cảnh & Kỹ năng dùng chung (Skills)**, **Thiết lập vai trò thành viên**, **Tổng kết kết luận lượt này**, **Tạo chủ đề mới**, **Tùy chỉnh ghi đè bộ điều hợp bộ chọn trang web**; WebView2 trên Windows hỗ trợ kéo thả tệp và tiếp quản tải xuống.
- **Đồng bộ mã hóa đầu cuối đa thiết bị (liên thông 4 nền tảng)**:
  - **Quét mã QR truyền trực tiếp qua LAN**: Tự động lọc TUN proxy / card mạng ảo để nhận diện IP LAN vật lý thực, mã hóa đầu cuối `AES-256-GCM`, tự động đóng sau 3 phút hoặc tối đa 3 lần tải; iOS / Android hỗ trợ quét QR bằng camera gốc để tải và gộp 1 chạm, không cần sao chép thủ công.
  - **Kênh trung chuyển mã hóa không biết dữ liệu Cloudflare tùy chọn (mặc định tắt)**: Khi khác mạng hoặc proxy cản trở kết nối LAN trực tiếp có thể bật thủ công (mặc định kết nối `https://sync.ldjx7.qzz.io`, hoặc tự triển khai [`relay-worker/`](relay-worker)); mỗi lần truyền tạo khóa ngẫu nhiên 256-bit dùng một lần ngay trên máy và chỉ chứa trong mã QR/chuỗi đồng bộ, không thu thập dữ liệu người dùng, máy chủ chỉ lưu tạm bản mã và không thể giải mã, tự hủy ngay sau 3 phút hoặc khi hoàn tất tải.
  - **Đồng bộ đám mây WebDAV mã hóa đầu cuối**: Hỗ trợ các dịch vụ WebDAV chuẩn như Jianguoyun, Nextcloud, AList / OpenList, NAS (bắt buộc HTTPS trên mạng công cộng, hỗ trợ HTTP trên mạng nội bộ LAN); mã hóa đầu cuối `AES-256-GCM` cục bộ trước khi tải lên, mật khẩu mã hóa không lưu và không tải lên, hỗ trợ kiểm tra kết nối và tải gộp gia tăng.
  - **Tệp sao lưu mã hóa `.maam`**: Hỗ trợ xuất và nhập cấu hình tài khoản, proxy, múi giờ, nhóm chat và Cookie đăng nhập của container cô lập; khi ghi đĩa chỉ thêm mới chứ không xóa dữ liệu sẵn có trên máy.
- **Nhập Cookie đăng nhập & nhận diện email (đa nền tảng)**:
  - Dán **mảng JSON**, **Netscape `cookies.txt`** hoặc **header HTTP `Cookie:`** trong hộp thoại «Thêm tài khoản» hoặc «Cài đặt tài khoản» để nhập vào container cô lập riêng của tài khoản đó (hỗ trợ cả macOS / Windows / Android / iOS).
  - Khi nhập lúc tạo mới, ứng dụng kiểm tra và ghi Cookie trước khi mở trang để vào thẳng trạng thái đã đăng nhập.
  - Tự động trích xuất email thật từ Cookie, dữ liệu trang và Trung tâm tài khoản Meta (`accountscenter.meta.com`); nếu Cookie nhập vào thiếu thông tin `.meta.com` và không đọc được email, tài khoản sẽ hiển thị là «Tài khoản đã đăng nhập» kèm nút nhanh **«Chưa lấy được email · Đổi tên thủ công»** bên dưới.
- **Giữ kết nối chống giới hạn tần suất dùng chung proxy & kiểm soát tần suất quét (tùy chỉnh trên máy tính)**:
  - Hỗ trợ bật **«Cùng proxy chỉ giữ hoạt động tài khoản hiện tại»** trong **Cài đặt** (mặc định bật): các tài khoản cùng nền tảng không có proxy riêng hoặc dùng chung một proxy chỉ giữ cửa sổ đang hoạt động, tự động giải phóng cửa sổ cũ khi chuyển tài khoản; tắt để khôi phục giữ kết nối nền toàn bộ.
  - Hỗ trợ tùy chỉnh **«Chu kỳ giữ kết nối nền / kiểm tra hạn mức»** (mặc định 15 phút, hỗ trợ `0–120` phút, đặt `0` để chỉ làm mới thủ công); khi làm mới thủ công nhiều tài khoản có proxy riêng sẽ tự động giãn cách 1,2 giây.
- **Tự động phê duyệt quyền công cụ (đa nền tảng)**:
  - Khi bật **«Tự động phê duyệt yêu cầu cấp quyền»** ở **Cài đặt** góc dưới bên trái (máy tính) hoặc **Tôi → Cài đặt ứng dụng** (di động), các tài khoản chạy nền web trên máy tính và kênh giao thức Muse / Hark (cả chat đơn và chat nhóm) sẽ tự động nhận diện yêu cầu cấp quyền, ưu tiên cho phép thao tác đọc/ghi an toàn và chặn nghiêm ngặt các thao tác rủi ro cao như xóa, hủy tài khoản, đăng xuất, thanh toán, đổi mật khẩu.
- **Kiểm tra trạng thái đăng nhập & khôi phục trạng thái bất thường**:
  - Chủ động và bị động kiểm tra tính hợp lệ của phiên đăng nhập, tự động dọn phiên hết hạn khi mất kết nối; nhận diện trang lỗi hoặc trang bị hạn chế, đánh dấu đỏ «Trạng thái bất thường» kèm nút **Dọn & đăng nhập lại** 1 chạm; chat nhóm và tự động chọn tài khoản sẽ tự bỏ qua tài khoản bất thường.
- **Phím tắt chuyển tài khoản, khay hệ thống, proxy & chế độ tối**:
  - Hỗ trợ phím tắt `⌘1~9` / `Ctrl+1~9` và `⌘↑`/`⌘↓`/`⌘[`/`⌘]` để chuyển tài khoản nhanh, phím tắt toàn cục hiện/ẩn cửa sổ, đóng thu nhỏ xuống khay hệ thống, tự đổi chế độ tối theo hệ thống.
  - Hỗ trợ proxy HTTP CONNECT / SOCKS5 riêng cho từng tài khoản (không xác thực hoặc có tên đăng nhập/mật khẩu) và **Nhóm proxy định tuyến đa kênh** (hỗ trợ mẫu phiên dính `{account}`, mở rộng dải cổng, đo độ trễ hàng loạt, biểu tượng trạng thái và tự động chuyển dự phòng khi lỗi), hỗ trợ macOS / Windows / iOS, hiển thị thời hạn còn lại của Cookie xác thực, sao chép Cookie tài khoản hiện tại bằng 1 chạm và tự cập nhật ghi đè trong ứng dụng kèm xác minh `SHA-256` từ GitHub Releases.

---

## Hướng dẫn sử dụng các tính năng chính

### 1. Cộng tác chat nhóm nhiều tài khoản

1. Trên máy tính nhấn **«Nhóm chat» → «+ Tạo nhóm chat»** ở thanh bên trái (trên di động vào **«Danh bạ → Nhóm chat của tôi +»** hoặc menu `+` ở trên), chọn các thành viên tham gia hoặc thêm mô hình ngoài qua **«API/CLI»**.
2. Trên thanh công cụ phía trên có thể cấu hình **Ngữ cảnh & Kỹ năng dùng chung**, chỉnh vai trò thành viên, **Tổng kết kết luận lượt này**, mở **Chủ đề mới** hoặc thiết lập **Bộ điều hợp trang web**.
3. Bên dưới ô nhập chọn chế độ **Song song / Luồng đánh giá / Chuyển tiếp A2A**, nhập tin nhắn và dùng `@thành_viên`, `@kênh` hoặc `Tất cả thành viên` để bắt đầu thảo luận.

### 2. Nhập Cookie đăng nhập (khắc phục Google OAuth không đăng nhập nhúng được)

1. **Sự khác biệt giữa 2 cách nhập Cookie (Muse · Meta)**:
   - **Chỉ nhập Cookie của `muse.ai`** (như sao chép header `Cookie:` hoặc chỉ xuất tên miền `muse.ai`): có thể **đăng nhập bình thường để dùng chat Muse, Space và đồng bộ hạn mức**; nhưng do trang `muse.ai` không trả về email và thiếu chứng thực `.meta.com` nên **không tự nhận diện được email** (mục «Tài khoản Meta» trong cài đặt Muse cũng ở trạng thái chưa đăng nhập). Lúc này tài khoản sẽ hiển thị là «Tài khoản đã đăng nhập», bạn có thể đặt biệt danh khi thêm mới hoặc nhấn **«Đổi tên thủ công»** bên dưới thẻ để tự đặt tên.
   - **Nhập đồng thời Cookie của `muse.ai` + `meta.com` (khuyến nghị)**: không chỉ dùng được Muse mà ứng dụng còn **tự động nhận diện và cập nhật email thật từ Trung tâm tài khoản Meta (`accountscenter.meta.com`)**, mở «Tài khoản Meta» cũng giữ trạng thái đã đăng nhập.
2. **Cách xuất Cookie nhiều tên miền**: Khuyến nghị dùng tiện ích Chrome **Get cookies.txt LOCALLY**, nhấn **Export All Cookies** (hoặc nhấn **Copy** ở góc trên phải trên cả hai trang `muse.ai` và `accountscenter.meta.com` rồi ghép nối tiếp nhau) để lấy Netscape `cookies.txt` hoặc mảng JSON rồi dán trực tiếp; ứng dụng tự lọc và chỉ nhập Cookie thuộc tên miền được phép của dịch vụ hiện tại (`.muse.ai`, `.meta.com`, v.v.), không lo lẫn trang web khác.
3. **Vị trí thao tác nhập**: Nhấn **«+ Thêm»** ở góc trên bên phải mục dịch vụ, dán vào ô **«Nhập Cookie (tùy chọn)»** rồi nhấn **«Tạo & mở»** để vào thẳng trạng thái đã đăng nhập; hoặc mở **«Cài đặt tài khoản (biểu tượng chỉnh sửa)»** của tài khoản có sẵn, dán và nhấn **«Nhập Cookie»** để ghi đè cập nhật.

### 3. Đồng bộ mã hóa đa thiết bị (Máy tính ↔ iOS / Android)

1. **Quét mã QR truyền trực tiếp qua LAN (mặc định)**:
   - Bên gửi vào **«Đồng bộ»** trên máy tính hoặc **«Tôi → Đồng bộ mã hóa đa thiết bị»** trên di động, nhấn **«Bật chia sẻ»**; ứng dụng sẽ bỏ qua TUN proxy/card mạng ảo và tự chọn IP LAN vật lý thực, tạo mã QR chứa mật khẩu (tự đóng sau 3 phút hoặc tối đa 3 lần tải).
   - Bên iOS / Android trong cùng mạng LAN nhấn **«Quét mã đồng bộ trực tiếp»** để nhận diện, tải về, giải mã và gộp gia tăng (sau khi đồng bộ sẽ tự kiểm tra trạng thái tài khoản Cue và giao thức nhẹ); trên máy tính cũng có thể dán trực tiếp chuỗi đồng bộ `maam-sync://...` để tải về.
2. **Kênh trung chuyển mã hóa chính thức / Cloudflare (mặc định tắt, bật khi cần)**:
   - Khi khác mạng hoặc proxy chặn kết nối LAN trực tiếp, bên gửi có thể đánh dấu **«Bật kênh trung chuyển mã hóa chính thức / Cloudflare»** (tích hợp sẵn `https://sync.ldjx7.qzz.io`, hoặc nhập địa chỉ Worker tự triển khai).
   - Mỗi lần đồng bộ tạo ngẫu nhiên khóa 256-bit dùng một lần cục bộ để mã hóa đầu cuối `AES-256-GCM`; khóa chỉ nằm trong đoạn `#` của mã QR/chuỗi đồng bộ và tuyệt đối không gửi lên máy chủ; máy chủ trung chuyển không thu thập dữ liệu, không thể giải mã và tự hủy hoàn toàn khi hết hạn (3 phút) hoặc đủ lượt tải.
   - Nếu muốn tự triển khai dịch vụ trung chuyển, chạy `npx wrangler deploy` trong thư mục `relay-worker/` để triển khai Cloudflare Workers + Durable Objects.
3. **Đồng bộ đám mây WebDAV**:
   - Chuyển sang thẻ **«Đồng bộ đám mây WebDAV»**, điền địa chỉ WebDAV (ví dụ Jianguoyun nên chỉ định thư mục con `https://dav.jianguoyun.com/dav/diehao/`), tên người dùng và mật khẩu ứng dụng; có thể nhấn **«Kiểm tra kết nối»** trước để xác minh thư mục và quyền.
   - Nhập mật khẩu mã hóa đầu cuối tối thiểu 4 ký tự (hai thiết bị phải giống nhau, không lưu cố định trên máy và không tải lên), nhấn **«Mã hóa & tải lên WebDAV»** để sao lưu bản mã, hoặc trên thiết bị đích nhấn **«Tải về & gộp từ WebDAV»** để đồng bộ gia tăng.
4. **Tệp sao lưu mã hóa `.maam`**:
   - Chuyển sang thẻ **«Tệp sao lưu mã hóa»**, đặt mật khẩu để xuất/nhập gói mã hóa `.maam`. Khi gộp sẽ ghi gia tăng theo tài khoản, nhóm chat, Agent ngoài và không xóa dữ liệu sẵn có trên thiết bị nhận.

### 4. Cài đặt giữ kết nối cùng proxy & tần suất (máy tính)

1. Nhấn **«Cài đặt»** ở góc dưới bên trái để cấu hình **«Cùng proxy chỉ giữ hoạt động tài khoản hiện tại (tránh giới hạn IP khi nhiều tài khoản)»** (mặc định bật) và **«Chu kỳ giữ kết nối nền / kiểm tra hạn mức (phút)»** (mặc định 15 phút, hỗ trợ `5 / 15 / 30 / Chỉ thủ công (0)`).
2. Khi nhiều tài khoản Muse dùng chung một proxy hoặc cùng đi qua proxy mặc định của hệ thống, giữ bật mặc định giúp tránh yêu cầu đồng thời gây giới hạn tần suất IP; nếu mỗi tài khoản đã có proxy đầu ra riêng, có thể tắt tùy chọn này để giữ kết nối nền toàn bộ.
3. Bản di động iOS / Android mỗi lần chỉ mở duy nhất phiên của tài khoản hiện tại, quay lại là đóng, không giữ kết nối nền hay quét định kỳ nên không cần cấu hình thêm.

### 5. Cấu hình proxy riêng cho từng tài khoản (Nhóm proxy / Resin / Clash Verge)

#### Cách 1: «Nhóm proxy định tuyến» tích hợp (khuyến nghị, hỗ trợ gắn nhiều-nhiều & định tuyến dính)

1. Ở đầu danh sách dịch vụ tương ứng nhấn **«Nhóm proxy» → «+ Tạo nhóm mới»**, nhập danh sách node (hỗ trợ mỗi dòng một node, mở rộng dải cổng và mẫu phiên dính `{account}`):

   ```text
   http://{account}:TOKEN@127.0.0.1:2260
   http://127.0.0.1:17891-17895
   socks5://user:pass@1.2.3.4:1080
   ```

2. Nhấn **«Đo tốc độ tất cả»** để kiểm tra độ trễ hàng loạt, chọn các tài khoản cần gắn (hỗ trợ tự động áp dụng múi giờ mặc định) rồi lưu lại.
3. Ứng dụng sẽ ưu tiên phân bổ node đầu ra cố định cho các tài khoản trong cùng nhóm (định tuyến dính) và tự động chuyển dự phòng khi node gặp sự cố; biểu tượng trên thẻ tài khoản hiển thị trực quan trạng thái proxy trực tuyến/ngoại tuyến/chưa cấu hình. Kết hợp cổng nhóm proxy [Resin](https://github.com/Resinat/Resin) với định dạng `http://{account}:TOKEN@host:port` sẽ không cần duy trì thủ công script chia cổng.

#### Cách 2: Gắn nhiều cổng Clash Verge cho từng tài khoản (Windows / macOS)

1. **Thêm script mở rộng toàn cục**: Mở **Clash Verge**, vào trang **«Subscriptions» (Đăng ký)** bên trái, tìm **«Global Extend Script» (Script mở rộng toàn cục)**, nhấn chuột phải chọn **«Edit File» (Sửa tệp)** và dán script sau:

   <p align="center">
     <img src="docs/screenshots/clash-verge-script.jpg" alt="Chỉnh sửa Global Extend Script trong Clash Verge" width="76%" />
   </p>

   ```js
   function main(config) {
     const count = 5;          // Số lượng proxy có thể tự điều chỉnh
     const startPort = 17891;  // Cổng bắt đầu có thể tự điều chỉnh
     const allNames = (config.proxies || []).map(p => p.name);

     const accGroups = [];
     const accListeners = [];
     for (let i = 1; i <= count; i++) {
       const name = `Đầu ra TK ${i}`;
       accGroups.push({ name, type: "select", proxies: [...allNames] });
       accListeners.push({
         name: `acc${i}`,
         type: "http",
         port: startPort + i - 1,
         listen: "127.0.0.1",
         proxy: name,
       });
     }

     config["proxy-groups"] = [...accGroups, ...(config["proxy-groups"] || [])];
     config.listeners = [...(config.listeners || []), ...accListeners];
     return config;
   }
   ```

2. **Chọn node cho từng nhóm đầu ra**: Sau khi lưu và bật script, trong trang **«Proxies» (Proxy)** bên trái Clash Verge sẽ xuất hiện các nhóm chiến lược `Đầu ra TK 1`, `Đầu ra TK 2`, v.v., hãy chọn node proxy khác nhau cho từng nhóm.

   <p align="center">
     <img src="docs/screenshots/clash-verge-groups.jpg" alt="Chọn node khác nhau cho từng nhóm tài khoản trong Clash Verge" width="76%" />
   </p>
3. **Gắn cổng và kiểm tra trong ứng dụng**: Mở **«Cài đặt tài khoản»** của tài khoản tương ứng, điền địa chỉ proxy cục bộ vào mục **«Proxy HTTP CONNECT»** (ví dụ `http://127.0.0.1:17891` ~ `http://127.0.0.1:17895`, mỗi cổng ứng với một node đầu ra), nhấn **«Kiểm tra kết nối»** thấy thành công là được; có thể kết hợp thêm **«Múi giờ tùy chỉnh»** bên dưới.

> **Ghi chú nền tảng**: Android do giới hạn cơ chế hệ thống nên tạm thời chưa hỗ trợ cấu hình proxy riêng từng tài khoản; trên macOS / iOS, Shadowrocket không thể phân luồng theo cổng, hãy dùng các trình khách họ Clash hỗ trợ nhiều `listeners` đầu vào với cách cấu hình tương tự.

<p align="center">
  <img src="docs/screenshots/proxy-muse1.jpg" alt="Cấu hình proxy riêng Muse1" width="240" />
  <img src="docs/screenshots/proxy-muse2.jpg" alt="Cấu hình proxy riêng Muse2" width="240" />
  <img src="docs/screenshots/proxy-muse3.jpg" alt="Cấu hình proxy riêng Muse3" width="240" />
</p>

---

## Xem trước giao diện

### Tính năng cốt lõi (Máy tính)

<p align="center">
  <img src="docs/screenshots/desktop-group-chat.png" alt="Cộng tác chat nhóm nhiều tài khoản (Chuyển tiếp A2A và Agent ngoài)" width="32%" />
  <img src="docs/screenshots/desktop-cookie-import.png" alt="Nhập Cookie trực tiếp khi thêm tài khoản" width="32%" />
  <img src="docs/screenshots/desktop-auto-approve-settings.png" alt="Cài đặt máy tính và tự động phê duyệt quyền công cụ" width="32%" />
</p>

### macOS

<p align="center">
  <img src="docs/screenshots/macos-muse.png" alt="Quản lý đa tài khoản Muse và đồng bộ hạn mức trên macOS" width="49%" />
  <img src="docs/screenshots/macos-hark.png" alt="Tài khoản Hark và hạn mức kép trên macOS" width="49%" />
</p>

### Windows

<p align="center">
  <img src="docs/screenshots/windows-muse.png" alt="Quản lý đa tài khoản Muse và đồng bộ hạn mức trên Windows" width="49%" />
  <img src="docs/screenshots/windows-hark.png" alt="Tài khoản Hark và hạn mức kép trên Windows" width="49%" />
</p>

### Android

<p align="center">
  <img src="docs/screenshots/android-muse-accounts.png" alt="Đa tài khoản Muse và hạn mức trên Android" width="210" />
  <img src="docs/screenshots/android-hark-accounts.png" alt="Tài khoản Hark và hạn mức kép trên Android" width="210" />
  <img src="docs/screenshots/android-muse-chat.png" alt="Giao diện cô lập phiên độc lập trên Android" width="210" />
  <img src="docs/screenshots/android-update-modal.png" alt="Kiểm tra cập nhật trong ứng dụng trên Android" width="210" />
</p>

---

## Tải xuống & Cài đặt

Truy cập [GitHub Releases](https://github.com/ldjx7/multi-agent-account-manager/releases) để tải gói cài đặt cho nền tảng tương ứng:

| Nền tảng | Tệp tải xuống | Kiến trúc / Yêu cầu hệ thống |
| --- | --- | --- |
| macOS | `account-manager-macos-universal.dmg` | Apple Silicon & Intel (macOS 14.0+) |
| Windows | `account-manager-windows-x64-setup.exe` | x64 (Windows 10 / 11) |
| Android | `account-manager-android-universal-release.apk` | ABI phổ thông (Android 7.0+) |
| iOS | `account-manager-ios-unsigned.ipa` | arm64 bản chưa ký (iOS 17.0+, cần tự ký) |

> `account-manager-macos-universal.app.tar.gz` chỉ dùng cho tự động cập nhật trong ứng dụng trên macOS; lần đầu cài đặt vui lòng tải tệp `.dmg`.

### Lưu ý cài đặt trên macOS

1. **Kéo vào thư mục Applications**: Sau khi mở `account-manager-macos-universal.dmg`, hãy kéo ứng dụng vào thư mục `/Applications` rồi mới khởi chạy. Không chạy trực tiếp từ ảnh đĩa DMG đang gắn vì sẽ không ghi đè được khi cập nhật tự động (ứng dụng sẽ phải mở thư mục giải nén để bạn tự thay thế).
2. **Cảnh báo «ứng dụng bị hỏng, không thể mở» hoặc «không thể xác minh nhà phát triển»**:
   - Do chưa mua chứng chỉ nhà phát triển trả phí của Apple để ký và công chứng (Notarization), macOS Gatekeeper gắn thuộc tính cách ly `com.apple.quarantine` cho tệp tải từ trình duyệt và hiển thị cảnh báo chặn.
   - **Cách 1 (khuyến nghị, gỡ thuộc tính cách ly qua Terminal)**:

     ```bash
     xattr -rd com.apple.quarantine "/Applications/Quản lý đa tài khoản.app"
     ```

     Nếu báo thiếu quyền, hãy dùng:

     ```bash
     sudo xattr -rd com.apple.quarantine "/Applications/Quản lý đa tài khoản.app"
     ```

   - **Cách 2 (cho phép trong Cài đặt hệ thống)**: Nhấn «Hủy», sau đó mở «Cài đặt hệ thống → Quyền riêng tư & Bảo mật», kéo xuống cuối tìm thông báo bị chặn và nhấn «Vẫn mở».
   - Nếu mở trực tiếp `.dmg` cũng báo lỗi, chạy trước lệnh `xattr -d com.apple.quarantine ~/Downloads/account-manager-macos-universal.dmg` trong Terminal.
3. **Bảo toàn dữ liệu**: Cấu hình tài khoản lưu tại `~/Library/Application Support/com.ldjx.accountmanager/`, trạng thái đăng nhập Web lưu trong `WKWebsiteDataStore` của hệ thống. Cài đè hoặc cập nhật trong ứng dụng đều không làm mất tài khoản đã đăng nhập.

### Lưu ý cài đặt trên Windows

1. **Cảnh báo SmartScreen («Windows protected your PC»)**:
   - Do bộ cài không ký bằng chứng chỉ EV/OV trả phí, lần đầu chạy `account-manager-windows-x64-setup.exe` Microsoft Defender SmartScreen có thể hiện cửa sổ chặn.
   - Nhấn **«More info» (Thông tin thêm)** rồi chọn **«Run anyway» (Vẫn chạy)** để cài đặt bình thường.
2. **Xác minh mã băm nếu phần mềm diệt virus báo nhầm**:
   - Kiểm tra mã băm chính thức `platforms.windows.sha256` trong `latest.json` trên trang Release và đối chiếu với tệp cục bộ:

     ```powershell
     Get-FileHash .\account-manager-windows-x64-setup.exe -Algorithm SHA256
     ```

3. **Phụ thuộc WebView2 Runtime**:
   - Ứng dụng dựa vào Microsoft Edge WebView2 Runtime tích hợp sẵn. Windows 11 đã có sẵn mặc định; một số bản Windows 10 rút gọn hoặc cũ nếu mở bị trắng trang hoặc không khởi chạy được, hãy tải «Evergreen Standalone Installer (x64)» tại [trang tải Microsoft Edge WebView2 chính thức](https://developer.microsoft.com/microsoft-edge/webview2/).
4. **Quyền cài đặt & bảo toàn dữ liệu**:
   - Cài đặt vào thư mục hệ thống cần xác nhận UAC. Cấu hình tài khoản và thư mục dữ liệu WebView2 độc lập của từng tài khoản lưu tại `%APPDATA%\com.ldjx.accountmanager\`; cài đè hoặc cập nhật trong ứng dụng đều giữ nguyên trạng thái đăng nhập.

### Lưu ý cài đặt trên Android

1. **Cho phép cài ứng dụng từ nguồn không xác định**: Khi cài `.apk` lần đầu và khi cập nhật trong ứng dụng, hệ thống sẽ yêu cầu quyền «Cho phép cài đặt ứng dụng không rõ nguồn gốc»; sau khi cấp quyền hãy quay lại để trình cài đặt hệ thống tiến hành nâng cấp đè.
2. **Yêu cầu lõi WebView**: Cô lập đa tài khoản cần tính năng `MULTI_PROFILE` của Android System WebView; nếu báo không hỗ trợ, hãy cập nhật Android System WebView (hoặc Chrome) trên cửa hàng ứng dụng.
3. **Đồng nhất chữ ký**: Mọi bản APK phát hành đều ký bằng cùng một khóa phát hành cố định, có thể cài đè nâng cấp trực tiếp mà vẫn giữ nguyên toàn bộ phiên đăng nhập.

### Lưu ý cài đặt trên iOS

1. **Cài đặt tự ký**: `account-manager-ios-unsigned.ipa` là bản chưa ký, có thể dùng **Sideloadly / SideStore / AltStore** cùng Apple ID cá nhân để tự ký cài lên iPhone (yêu cầu iOS 17.0+).
2. **Tin cậy chứng chỉ lần mở đầu**: Nếu lần đầu mở báo «Nhà phát triển không được tin cậy», vào **«Cài đặt → Cài đặt chung → VPN & Quản lý thiết bị»** để tin cậy chứng chỉ tương ứng (trên iOS 16+ nếu yêu cầu bật Chế độ nhà phát triển, vào **«Cài đặt → Quyền riêng tư & Bảo mật → Chế độ nhà phát triển»**, bật lên và khởi động lại).
3. **Gia hạn 7 ngày & bảo toàn dữ liệu**: Chứng chỉ Apple ID miễn phí có hiệu lực 7 ngày; trước khi hết hạn hãy ký đè/gia hạn lại bằng cùng công cụ và tài khoản để giữ nguyên tài khoản và phiên đăng nhập (có thể gia hạn không dây qua SideStore).
4. **Giải thích quyền truy cập**: Khi dùng tính năng quét mã QR đồng bộ trực tiếp, vui lòng cấp quyền «Camera» và «Mạng cục bộ» theo hộp thoại hệ thống.

---

## Cập nhật trong ứng dụng & Phát hành

- **Kiểm tra cập nhật trên ứng dụng**: Trên máy tính nhấn nút «Cập nhật» ở dưới cùng thanh bên trái, trên di động vào **«Tôi → Kiểm tra cập nhật»** để xem phiên bản mới nhất và tải/xác minh/cài đặt 1 chạm (iOS mở trang phát hành để tải IPA mới nhất); khi khởi động ứng dụng cũng tự kiểm tra ngầm và hiển thị chấm đỏ thông báo.
- **Phát hành phiên bản mới (dành cho người duy trì)**:
  1. Đồng bộ cập nhật số phiên bản trong `package.json`, `package-lock.json`, `src-tauri/Cargo.toml`, `src-tauri/Cargo.lock` và `src-tauri/tauri.conf.json`.
  2. Commit và push thẻ `v*` (GitHub Actions sẽ tự động biên dịch gói cài đặt cho cả 4 nền tảng macOS / Windows / Android / iOS, tạo `latest.json` và tạo Release):

     ```bash
     git tag v0.3.0
     git push origin v0.3.0
     ```

---

## Phát triển cục bộ

Yêu cầu môi trường: Node.js 22+, Rust 1.85+; build Android cần Android SDK và NDK 26+; build iOS cần Xcode trên macOS.

```bash
npm ci
npm run tauri -- dev
npm run tauri -- build
bash scripts/build-ios-ipa.sh
cd relay-worker && npx wrangler deploy
```

---

## Tham khảo & Cảm ơn

- [qybaihe/botark](https://github.com/qybaihe/botark): Tham khảo ý tưởng bàn làm việc kết nối giao thức trực tiếp gốc để hoàn thiện khả năng giao tiếp Muse (Noise + Protobuf), gửi/nhận phiên gốc Hark và truyền đa phương tiện qua giao thức.
- [Resinat/Resin](https://github.com/Resinat/Resin): Tham khảo thiết kế định tuyến dính (Sticky Session) và phân luồng phiên `{account}` của cổng nhóm proxy để xây dựng nhóm proxy định tuyến tích hợp và cơ chế tự chuyển dự phòng.
- Dự án tham gia và gửi lời cảm ơn đến cộng đồng mã nguồn mở [LINUX DO](https://linux.do/), phát hành mã nguồn mở theo giấy phép [Apache-2.0](LICENSE).
