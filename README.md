# INDORI RELAX AI — Native Android Setup & APK Guide

**INDORI RELAX AI** is a native Kotlin + Gradle Android WhatsApp Auto-Responder built for **INDORI RELAX SPA HOME SERVICES** (Indore & Bhopal).

## 1. Build the APK Without a PC (GitHub Actions)
1. Upload the `android-app` folder contents to a new GitHub repository (or push this full repo to GitHub).
2. Open the **Actions** tab in your GitHub repository.
3. Run **Build INDORI RELAX AI Android APK** (or push to `main`).
4. Once complete, download the **INDORI-RELAX-AI-debug-apk** artifact and extract `app-debug.apk`.

## 2. Install the APK on Android
1. Transfer `app-debug.apk` to your Android phone and tap it to install.
2. If prompted, allow **Install unknown apps** for your browser or file manager.

## 3. Enable Notification Access (Android 13 / 14 / 15 Restricted Settings)
Because this APK is sideloaded outside Google Play, Android 13+ locks Notification Access under **Restricted settings** by default:
1. Open **INDORI RELAX AI** → Home tab → tap **Open App Info for Restricted Settings** (or go to Phone Settings → Apps → INDORI RELAX AI).
2. Tap the **three-dot menu (⋮)** in the top-right corner of the App Info screen.
3. Tap **Allow restricted settings** and confirm with your PIN or fingerprint.
4. Return to **INDORI RELAX AI** → Home tab → tap **Allow** next to **Notification Access** and toggle **INDORI RELAX AI WhatsApp Responder** ON.

## 4. Enable 24/7 Background Reliability
1. On the Home tab, tap **Disable** next to **Battery Unrestricted (24/7)** and choose **Allow**.
2. On Xiaomi/MIUI, Oppo/Realme, Vivo, or Samsung phones, also enable **Autostart** and lock the app in Recent Apps if desired.

## 5. Add Your Google AI Studio (Gemini) API Key
1. Visit Google AI Studio (`aistudio.google.com`) and create a free API key.
2. Open **INDORI RELAX AI** → **API & Setup** tab.
3. Keep **Google AI Studio (Gemini)** selected (`gemini-2.5-flash`).
4. Paste your API key, tap **Save AI Settings**, then tap **Test AI Key** to verify the live spa reply.
5. Return to the **Home** tab and switch **AI WhatsApp Auto-Reply** ON.
