# Hướng dẫn đưa Hán Bộ lên Web App, CH Play (Android) & iOS (App Store)

Bộ mã nguồn này đã được cấu hình sẵn dưới dạng **PWA (Progressive Web App)** và **Capacitor** để xuất bản lên cả 3 nền tảng từ cùng một mã nguồn.

---

## 1. Đưa lên Web App (GitHub Pages / Vercel / Cloudflare Pages)
1. Upload toàn bộ thư mục `www/` lên **GitHub Pages**, **Vercel**, hoặc **Netlify** (hoặc đổi tên `www/index.html` thành `index.html` ở thư mục gốc repo).
2. Khi chạy qua HTTPS, người dùng trên điện thoại có thể bấm **"Thêm vào màn hình chính" (Add to Home Screen)** trên Safari (iOS) hoặc Chrome (Android) để cài như app độc lập.

---

## 2. Đưa lên CH Play (Google Play Store — Android `.aab`)
### Cách A: Dùng Capacitor (Khuyên dùng cho App Store & CH Play)
1. Cài đặt Node.js (>= 18) và Android Studio trên máy tính.
2. Mở terminal trong thư mục gốc dự án (nơi có `package.json`) và chạy:
   ```bash
   npm install
   npx cap add android
   npx cap sync android
   npx cap open android
   ```
3. Mở file `android/app/src/main/AndroidManifest.xml`, thêm quyền Micro & Internet:
   ```xml
   <uses-permission android:name="android.permission.INTERNET" />
   <uses-permission android:name="android.permission.RECORD_AUDIO" />
   ```
4. Trong Android Studio: chọn **Build → Generate Signed Bundle / APK → Android App Bundle (.aab)** để tải lên **Google Play Console**.

### Cách B: Nhanh qua PWABuilder
- Sau khi đưa `www/` lên Web HTTPS (Bước 1), dán URL vào `https://www.pwabuilder.com/` để xuất trực tiếp gói `.aab` (Trusted Web Activity) nộp lên CH Play.

---

## 3. Đưa lên iOS (Apple App Store — `.ipa`)
1. Yêu cầu máy Mac có cài **Xcode** và tài khoản **Apple Developer**.
2. Chạy lệnh trong thư mục dự án:
   ```bash
   npm install
   npx cap add ios
   npx cap sync ios
   npx cap open ios
   ```
3. Trong Xcode, mở `ios/App/App/Info.plist` và thêm mô tả xin quyền Micro & Nhận diện giọng nói (bắt buộc để Apple duyệt app):
   - `NSMicrophoneUsageDescription`: *"Ứng dụng cần quyền Micro để thu âm luyện phát âm và dịch giọng nói sang Tiếng Việt."*
   - `NSSpeechRecognitionUsageDescription`: *"Ứng dụng sử dụng nhận diện giọng nói để chấm điểm phát âm và dịch thoại."*
4. Chọn **Product → Archive → Distribute App → App Store Connect** để gửi xét duyệt lên App Store.

---

## 4. Bật đồng bộ Cloud miễn phí với Firebase (Google / Email)
1. Truy cập [Firebase Console](https://console.firebase.google.com/) → **Create a project** (chọn gói **Spark Free 0đ**).
2. Vào **Authentication → Sign-in method** → Bật **Google** và **Email/Password**.
3. Vào **Authentication → Settings → Authorized domains** → Thêm tên miền Web App của bạn (ví dụ: `<username>.github.io`).
4. Vào **Firestore Database → Create database** (Start in test mode hoặc quy tắc chỉ cho phép user đọc/ghi `users/{uid}` của chính mình):
   ```
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```
5. Vào **Project Settings → Your apps → Web (`</>`)** để lấy `firebaseConfig`, sau đó dán vào biến `DEFAULT_FIREBASE_CONFIG` trong `www/index.html` (hoặc dán trực tiếp trong mục **Đăng nhập → Cấu hình Firebase Cloud** ngay trên giao diện app).
