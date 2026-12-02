# Battery Peek — Samsung Status Bar Character Overlay App

Is Android app se aap apne **Samsung Galaxy** phone ke status bar me battery icon ke upar koi bhi custom PNG image ya peeking character (Spidey, Hero, Cat) laga sakte hain, aur saath me colored battery percentage icon (`83%`, `61%`) bhi customize kar sakte hain.

## Features
- **Status Bar Overlay (Accessibility Overlay):** Samsung One UI (Android 10–15) me directly status bar ke upar draw hota hai.
- **Custom Image Picker:** Apni gallery se koi bhi transparent PNG sticker ya photo select karein.
- **Built-in Presets:** Spidey, Hero, aur Cat peeking stickers pehle se included hain.
- **Custom Battery Pill:** Red, Black, Blue, Green battery icon with live `%` aur charging indicator (ya off karke sirf character lagayein).
- **Live Sliders:** X/Y position, character size, overlap, aur battery size ko real-time adjust karein.

---

## APK Kaise Banayein (2 Aasan Tarike)

### Tarika 1: Bina PC ke (GitHub Actions se Free APK)
1. GitHub par ek naya repository banayein (e.g. `BatteryPeekApp`).
2. Is ZIP ko unzip karke saari files (including `.github/workflows/build-apk.yml`) repo me upload/push karein.
3. Repo ke **Actions** tab me jayein → **Build Android APK** workflow automatically run hoga (ya **Run workflow** dabayein).
4. 2 minute me build complete hone par **Artifacts** me se `BatteryPeekApp-debug-apk` download karein aur apne Samsung phone me install kar lein.

### Tarika 2: Android Studio (PC/Laptop par)
1. Is ZIP ko extract karein aur **Android Studio** me `BatteryPeekApp` folder open karein.
2. Gradle sync complete hone dein.
3. Apne Samsung phone ko USB se connect karein (USB Debugging ON) aur **Run ▶** click karein — ya **Build → Build Bundle(s) / APK(s) → Build APK(s)** se `app-debug.apk` banakar phone me transfer karein.

---

## Samsung Phone Par Setup (One UI Android 13 / 14 / 15)
Kyunki aap APK sideload kar rahe hain, Samsung pehli baar Accessibility permission ko **Restricted setting** dikha sakta hai:
1. App install karne ke baad **Settings → Apps → Battery Peek** kholein.
2. Top-right corner par **3 dots (⋮)** tap karein → **Allow restricted settings** par click karein (PIN/fingerprint confirm karein).
3. Ab **Battery Peek** app kholein aur **1. Enable Accessibility Service** dabayein → **Installed apps → Battery Peek → ON** karein.
4. **2. Set Battery to Unrestricted** par tap karke **Battery → Unrestricted** select karein taaki Samsung One UI overlay ko background me band na kare.
5. Sliders se character ko exact apni Samsung battery ke upar set kar lein!
