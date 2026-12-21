# QuizRoom – Hướng dẫn đưa lên web

Bộ file gồm: `index.html` (trang web), `firebase-config.js` (bạn điền), `firestore.rules` (quy tắc bảo mật).
Bạn cần làm 3 việc: tạo Firebase, đưa web lên mạng, lấy khóa API Anthropic.

## 1. Tạo Firebase (lưu phòng và điểm của mọi người)
1. Vào https://console.firebase.google.com, đăng nhập Google, bấm **Add project**, đặt tên bất kỳ (có thể tắt Google Analytics).
2. Menu **Build → Authentication → Get started → Sign-in method → Anonymous → Enable → Save**.
3. Menu **Build → Firestore Database → Create database**. Chọn vị trí gần bạn (ví dụ `asia-southeast1`), chọn **Production mode**.
4. Trong Firestore, mở tab **Rules**, xóa nội dung cũ, dán toàn bộ nội dung file `firestore.rules`, bấm **Publish**.
5. Bấm biểu tượng bánh răng **Project settings → General**, kéo xuống **Your apps**, bấm biểu tượng web `</>`, đặt tên app, bấm Register. Sao chép khối `firebaseConfig` rồi dán các giá trị vào file `firebase-config.js` (thay các chữ `DAN_VAO_DAY`).

## 2. Đưa web lên mạng bằng GitHub Pages (miễn phí)
1. Đăng nhập https://github.com, bấm dấu **+** ở góc trên phải, chọn **New repository**. Đặt tên (ví dụ `quizroom`), chọn **Public**, bấm **Create repository**.
2. Giải nén file zip. Trong repository vừa tạo, bấm **uploading an existing file**, kéo 4 file `index.html`, `firebase-config.js`, `firestore.rules`, `HUONG-DAN.md` vào (kéo file, không kéo cả thư mục), rồi bấm **Commit changes**.
3. Vào **Settings → Pages**. Ở mục **Build and deployment**, chọn **Source: Deploy from a branch**, **Branch: main**, thư mục **/ (root)**, bấm **Save**.
4. Đợi 1–2 phút rồi tải lại trang Pages. Link web của bạn có dạng `https://TEN-GITHUB.github.io/quizroom/`. Đó là link bạn gửi cho bạn bè.
5. Vào Firebase **Authentication → Settings → Authorized domains → Add domain**, thêm `TEN-GITHUB.github.io`.

Về bảo mật: repository public nên ai cũng đọc được `firebase-config.js`. Điều này bình thường, vì cấu hình Firebase không phải bí mật và dữ liệu được bảo vệ bằng `firestore.rules`. Tuyệt đối không đưa khóa API Anthropic vào repository. Khóa đó chỉ dán trực tiếp vào ô trên trang web.
Muốn sửa `firebase-config.js` sau này, mở file trên GitHub, bấm biểu tượng cây bút, sửa rồi Commit.

## 3. Khóa API Anthropic (để AI đọc ảnh/PDF)
1. Vào https://console.anthropic.com, tạo tài khoản, nạp một ít tiền, vào **API keys** để tạo khóa dạng `sk-ant-...`. Nên đặt giới hạn chi tiêu hàng tháng.
2. Mở web của bạn, tạo phòng, dán khóa vào ô **Khóa API Anthropic** và bấm **Lưu khóa**.
3. Khóa chỉ lưu trong trình duyệt của chủ phòng, không được ghi vào Firebase. Chỉ chủ phòng cần khóa; bạn bè không cần.
4. Đừng dán khóa trên máy dùng chung. Mỗi lần trích đề sẽ tốn một ít tiền theo bảng giá của Anthropic.

## Cách dùng
1. Chủ phòng nhập tên, tạo phòng, tải ảnh/PDF đề lên, kiểm tra hoặc sửa đáp án, rồi gửi **link phòng** (nút "Sao chép link") hoặc mã 5 ký tự cho bạn bè.
2. Bạn bè mở link, nhập tên, chọn avatar, vào phòng chờ.
3. Chủ phòng bấm **Bắt đầu cho mọi người** khi sẵn sàng.

## Lưu ý
- Ai có mã phòng đều vào được phòng đó. Chỉ chủ phòng mới sửa được đề.
- Danh tính người dùng là ẩn danh theo từng trình duyệt: đổi trình duyệt hoặc xóa dữ liệu trình duyệt sẽ mất quyền chủ phòng của phòng cũ và lịch sử điểm của chính bạn.
- Gói miễn phí của Firebase đủ cho nhóm nhỏ, nhưng bạn nên xem giới hạn hiện hành trong Firebase console.
