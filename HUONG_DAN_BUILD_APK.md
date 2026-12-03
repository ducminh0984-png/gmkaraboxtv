# GM KaraBox — Bộ Source Android TV / Google TV APK (v53)

Gói này chứa toàn bộ mã nguồn ứng dụng Android gốc (Native WebView Wrapper) tích hợp sẵn giao diện **GM KaraBox v53** (bao gồm Icon ứng dụng, Banner Google TV Leanback `320x180`, giữ sáng màn hình, xử lý phím Back/D-pad remote và cấp quyền Micro chấm điểm).

## Cách 1: Xuất file .APK không cần cài Android Studio (Dùng GitHub Actions miễn phí)
1. Tạo một repository mới trên GitHub và tải toàn bộ thư mục này lên (bao gồm cả thư mục ẩn `.github/workflows/build-apk.yml`).
2. Vào tab **Actions** trên GitHub -> chọn **Build GM KaraBox Android TV APK** -> bấm **Run workflow**.
3. Sau khoảng 2 phút, tải file **`GMKaraBox-AndroidTV-APK`** về máy và giải nén để lấy file **`.apk`**.

## Cách 2: Xuất file .APK bằng Android Studio trên máy tính
1. Mở **Android Studio** -> chọn **Open** -> trỏ tới thư mục `GMKaraBox_AndroidTV_Project`.
2. Đợi Gradle đồng bộ xong -> vào menu **Build** -> **Build Bundle(s) / APK(s)** -> **Build APK(s)**.
3. Lấy file APK tại: `app/build/outputs/apk/debug/app-debug.apk`.

## Cách cài đặt file .APK lên Google TV / Android TV
1. Chép file `.apk` vào USB cắm vào TV (hoặc gửi qua ứng dụng **Send Files to TV** trên Google TV).
2. Trên Google TV, vào **Cài đặt (Settings)** -> **Ứng dụng (Apps)** -> **Bảo mật & Hạn chế (Security & Restrictions)** -> **Nguồn không xác định (Unknown sources)** -> bật cho phép trình quản lý tệp (ví dụ: *File Manager+* hoặc *X-plore*).
3. Mở file `.apk` và bấm **Cài đặt (Install)**. Biểu tượng **GM KaraBox** sẽ xuất hiện trực tiếp trên màn hình chính Google TV!
