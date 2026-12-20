# ASA অ্যাপ (Abrar Study Academy) — https://asa.page.gd/

## APK বানানোর ২টি উপায়

### ১. Android Studio দিয়ে
1. Android Studio খুলে **Open** → এই ফোল্ডারটি বেছে নিন, Sync শেষ হওয়া পর্যন্ত অপেক্ষা করুন
2. **Build → Build Bundle(s)/APK(s) → Build APK(s)**
3. APK পাবেন: `app/build/outputs/apk/debug/app-debug.apk`

### ২. কম্পিউটারে কিছু ইন্সটল না করে (GitHub Actions)
1. github.com এ ফ্রি অ্যাকাউন্ট খুলে নতুন repository বানান
2. এই ফোল্ডারের সব ফাইল (লুকানো `.github` ফোল্ডার সহ) আপলোড করুন
3. **Actions** ট্যাবে "Build APK" চলবে, ৩–৫ মিনিট পর শেষ হলে নিচে **Artifacts → ASA-apk** ডাউনলোড করুন (ভেতরে zip-এ APK)

## সেটিংস বদলাতে
- সাইটের লিংক: `MainActivity.kt` এর `startUrl`
- অ্যাপের নাম: `res/values/strings.xml`
- ইন্টারনেট-নেই পেজ: `assets/offline.html`
