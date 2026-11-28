# Gunbound Mini HD Online v1.0

Bản tích hợp thử nghiệm: giữ HTML gốc, thêm online.js. Không cần npm, Gradle hoặc GitHub Actions.

## 1. Firebase
1. Mở https://console.firebase.google.com/ → Add project. Chọn Spark (không bật thanh toán).
2. Project overview → Add app → Web (</>) → Register app. Sao chép các giá trị firebaseConfig vào firebase-config.js (giữ `window.GUNBOUND_FIREBASE = {...};`). Không dùng service account hoặc khóa riêng.
3. Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save.
4. Build → Realtime Database → Create database → chọn vùng gần người chơi → Locked mode. Sao chép URL database chính xác vào databaseURL trong firebase-config.js.
5. Realtime Database → Rules → thay toàn bộ bằng nội dung database.rules.json → Publish. Không dùng Test mode. Rules cho phép người đã đăng nhập ẩn danh đọc phòng nếu biết mã; chủ phòng ghi trạng thái, khách ghi lệnh của mình. Đây không phải cơ chế bảo mật cho giải đấu hoặc dữ liệu bí mật.
6. Authentication → Settings → Authorized domains: thêm tên miền `TEN-GITHUB.github.io` nếu cần.

## 2. GitHub Pages
1. Tạo repository public mới tại https://github.com/new, ví dụ gunbound-online.
2. Giải nén ZIP, upload các file ở thư mục gốc (index.html, online.js, firebase-config.js đã sửa, database.rules.json, README.md, .nojekyll) bằng Add file → Upload files → Commit changes.
3. Settings → Pages → Build and deployment → Source: Deploy from a branch → main → /(root) → Save.
4. Chờ Pages triển khai, mở URL https://TEN-GITHUB.github.io/gunbound-online/ trên các máy. Không cần tự tạo workflow.
5. HTML gốc chứa ảnh nhân vật gia đình nhúng trực tiếp. Repository public và Pages sẽ công khai các ảnh này; chỉ triển khai khi đồng ý. Có thể dùng ảnh thay thế trước khi upload.

## 3. Chơi
- Offline: không tạo/vào phòng, dùng nút bắt đầu gốc.
- Online: chủ phòng chọn 1vs1 hoặc 2vs2, mức AI, tạo phòng. Gửi mã 6 số cho bạn bè. Khách nhập mã và vào phòng. Chủ phòng chọn nhân vật, xe, bản đồ bằng giao diện gốc rồi bấm Bắt đầu Online. Ô trống là AI. 1vs1 dùng ô 1 và 3; 2vs2 dùng thứ tự tham gia 1,3,2,4.
- Chỉ người sở hữu ô đang tới lượt điều khiển. Chủ phòng chạy vật lý; khách gửi lệnh và nhận ảnh chụp trạng thái khoảng 5 lần/giây. Chủ phòng cần giữ trang mở ở foreground.
- Mất mạng: SDK tự nối lại; khi tải lại trang trên cùng trình duyệt, nhập mã cũ (được điền sẵn) và bấm Vào phòng. Không xóa dữ liệu trình duyệt. Nếu chủ phòng mất mạng, trận dừng; không tự chuyển host. Nếu tải lại host, phục hồi từ snapshot gần nhất, có thể mất một phần diễn biến. Người chơi rời phòng vẫn giữ ô để có thể quay lại. Đấu lại bằng phòng mới.

## 4. Kiểm thử thủ công (chưa chạy trên Firebase thật)
- Mở hai trình duyệt khác nhau hoặc cửa sổ ẩn danh để có hai UID khác nhau. Hai tab cùng profile không phải hai người chơi độc lập.
- Offline: thử 1vs1, 2vs2, AI, bắn, vật phẩm, zoom.
- Online 1vs1: tạo phòng, vào phòng, bắt đầu; kiểm tra di chuyển, góc, giữ/thả bắn, HP, gió, địa hình, đổi lượt, vật phẩm và thắng thua trên cả hai máy.
- Online 2vs2: dùng bốn profile/thiết bị; thử thêm trận chỉ có hai người và hai AI. Kiểm tra người ngoài lượt không điều khiển được.
- Tắt Wi-Fi khách trong lượt, bật lại; kiểm tra trạng thái. Tải lại trang, vào mã cũ. Thử tương tự với host. Không mở hai tab host cùng lúc.
- Nếu lỗi: F12 → Console, Network; kiểm tra databaseURL, Anonymous, Rules đã Publish, file cấu hình và đường dẫn Pages. PERMISSION_DENIED có thể là phòng đầy hoặc rules chưa đúng.

## 5. Giới hạn
Bản v1.0 thử nghiệm chưa được kiểm thử end-to-end trên Firebase thật. Đồng bộ snapshot không phải video; khách có thể thấy chuyển động giật và không có đầy đủ âm thanh sự kiện. Không chống gian lận từ host, không có chuyển host, không có dọn phòng tự động. Xóa phòng cũ trong Firebase Console sau khi chơi. Theo dõi Usage vì snapshot liên tục có thể tiêu tốn hạn mức tải xuống Spark; không đảm bảo miễn phí với mọi mức sử dụng. Không bật Blaze nếu muốn tránh phí. SDK, Tailwind và tài nguyên CDN gốc cần Internet khi tải trang.
