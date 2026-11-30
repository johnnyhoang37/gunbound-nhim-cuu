# Gunbound Mini HD Online v1.6

Nâng cấp từ v1.5: tự do đổi phe trong phòng chờ, kiểm tra cân bằng số người thật + AI khi bắt đầu, danh sách phòng chờ Online. Giữ nguyên hệ thống lượt bắn v1.5.

## Cập nhật
1. Sao lưu v1.5. Firebase Realtime Database > Rules: thay toàn bộ bằng database.rules.json trong ZIP, Publish. Rules cũ được giữ nguyên; v1.6 dùng roomsV16, roomSecretsV16, admissionsV16 và waitingRoomsV16.
2. Upload index.html và online.js vào root branch main trên GitHub. Không đổi firebase-config.js.
3. Sau khi Pages deploy thành công, mở https://johnnyhoang37.github.io/gunbound-nhim-cuu/?v=1.6, tải lại trang. Mọi người dùng v1.6, tạo phòng mới.

## Cách dùng
- Offline: mỗi thẻ nhân vật có chọn Phe A/B và loại điều khiển; có thể xếp lệch tùy ý. Chỉ bắt đầu khi hai đội có số nhân vật hoạt động bằng nhau và mỗi đội ít nhất một người/AI. Ô Tắt không tính.
- Online: mỗi người chọn phe của mình, không hạn chế số người từng phe khi đang chờ. Chủ phòng có thể đổi phe hoặc bật/tắt các AI. 1vs1 có tối đa 2 vị trí, 2vs2 tối đa 4; không tăng tổng số vị trí. Nút bắt đầu sẽ báo Số người chơi 2 đội chưa cân bằng nếu lệch. Kiểm tra lại roster trong transaction.
- Danh sách phòng chờ: chỉ gồm phòng v1.6 đang chờ và có chủ phòng kết nối gần đây. Bấm phòng không khóa để vào; phòng khóa điền mã tự động, yêu cầu nhập mật khẩu rồi nhấn Vào phòng. Phòng đầy vẫn hiển thị; kiểm tra lại khi vào. Không đưa mật khẩu/hash vào danh sách. Chủ phòng cập nhật danh sách mỗi 20 giây; phòng mất kết nối đột ngột có thể còn hiển thị khoảng 90 giây (cộng chu kỳ làm mới giao diện). Phòng bắt đầu đấu được xóa khỏi danh sách. Thành viên mất kết nối vẫn giữ vị trí để có thể vào lại như phiên bản trước.

## Kiểm thử
Đã kiểm tra cú pháp Node, 20 tổ hợp phe 1vs1/2vs2, đổi phe sang phe đông, AI bật/tắt và cân bằng, chặn đổi phe trong trận, cấu trúc JSON và ZIP. Chưa kiểm thử Firebase Rules trên máy chủ thật hoặc giao diện/trận đấu nhiều thiết bị. Danh sách phòng là metadata do chủ phòng cập nhật, không phải cơ chế bảo mật tuyệt đối; phòng khóa vẫn dùng xác thực mật khẩu phía Firebase như bản trước.
