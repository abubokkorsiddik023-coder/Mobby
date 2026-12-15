# Mobby – BNPL demo app (Kuwait)

Investor demo of the Mobby customer app (English + Arabic RTL). Web app in `www/`, wrapped as an Android app with Capacitor.

## Try it in a browser (no install)
Open `www/index.html` in Chrome. Use the phone-sized view (F12 → device toolbar).
Direct links: `?s=home`, `?s=shops`, `?lang=ar`.

## Get the APK – option A: GitHub (no Android Studio needed)
1. Create a new GitHub repository and upload this whole folder.
2. Open the **Actions** tab → **Build Mobby APK** → **Run workflow**.
3. After ~5 minutes download `mobby-debug-apk` from the run page, unzip it and send `app-debug.apk` to your phone.
4. On the phone allow "Install unknown apps" for the app you opened the file with, then install.

## Get the APK – option B: Android Studio
1. Install Android Studio (it brings JDK 21 and the Android SDK).
2. `npm install` then `npx cap sync android`
3. `npx cap open android` → Build → Build APK(s). The file is in `android/app/build/outputs/apk/debug/`.
   Or on the command line: `cd android && ./gradlew assembleDebug`.

## Release build for Play Store
Build → Generate Signed Bundle / APK, create your own keystore, and keep it safe. Never commit the keystore.

## Demo flow
Splash → country → welcome → phone → OTP (tap Auto-fill) → PIN → trust device → privacy → KYC (Civil ID, selfie, salary) → limit KD 750 → shops → product → plan → KNET/Visa/Apple Pay → pickup code → Payments. Language toggle: Profile → Language.
All shops, prices and people are invented for the demo.
