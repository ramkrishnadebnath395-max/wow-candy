# Candy Match: মোবাইল অ্যাপ প্রজেক্ট

এই ফোল্ডারে গেম (www/index.html), লোগো (assets/) আর APK বানানোর সব সেটিং আছে।

## সবচেয়ে সহজ উপায়: GitHub দিয়ে APK বানানো (কম্পিউটারে কিছু ইনস্টল লাগবে না)
1. github.com-এ বিনামূল্যে অ্যাকাউন্ট খুলুন, তারপর একটা নতুন repository বানান।
2. এই ZIP-এর সব ফাইল (লুকানো .github ফোল্ডারসহ) ওই repository-তে আপলোড করুন।
3. repository-র Actions ট্যাব খুলে "Build APK" চালান (Run workflow)।
4. ৫-১০ মিনিট পরে কাজ শেষ হলে নিচে Artifacts-এ candy-match-apk ডাউনলোড করুন।
5. ভেতরের app-debug.apk ফোনে পাঠিয়ে ইনস্টল করুন (ফোনে "unknown sources" থেকে ইনস্টল চালু করতে হতে পারে)।

## নিজের কম্পিউটারে বানাতে চাইলে
Node.js 20, Java 17 আর Android Studio ইনস্টল করে:
    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    npx cap open android
Android Studio-তে Build > Build APK চাপুন।

## Play Store-এ দিতে চাইলে
- Google Play Developer অ্যাকাউন্ট লাগবে (একবার $২৫)।
- debug APK চলবে না। Android Studio-তে signed AAB (Build > Generate Signed Bundle) বানাতে হবে।
- capacitor.config.json-এ appId (com.candymatch.game) নিজের নামে বদলে নিন। একবার দেওয়ার পর আর বদলানো যায় না।
- iPhone অ্যাপের জন্য Mac আর Apple Developer অ্যাকাউন্ট ($৯৯ বছরে) লাগবে।
