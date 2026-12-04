NSPC ANDROID PROJECT — CATALOGUE BUILD

Included:
- NSPC branding and three customer sections: Attars, Perfumes (Coming Soon), Contact Us.
- Eight starter attars: N.5, X-212, 1881, Dunhill, Ramba, Choco-X, One Million, Open.
- Retail Rs.170 and wholesale Rs.125 starter prices.
- WhatsApp +92 306 2752625 and call links for 0306 2752625 / 0307 5077093.
- First-run private 6-digit Admin PIN setup.
- Admin product editor: add, edit names/categories/prices, upload JPG/PNG images, delete products, change PIN, export catalogue backup.
- Android WebView wrapper and GitHub Actions APK build workflow.

IMPORTANT — WHAT IS NOT YET COMPLETE:
This build stores products and PIN locally on one device. It does NOT yet have a cloud database, cross-device live updates, server-side owner authentication, or hosted image storage. Those require creating/configuring a backend project and its credentials. A free tier may have usage limits; no provider can be promised lifetime unlimited free.
The Admin PIN is an app-level local gate, not a substitute for server authorization. Do not use the previously shared PIN 030627; choose a new private PIN after installing/testing.

BUILD APK:
Option A — Android Studio:
1. Install Android Studio on a computer.
2. Open this folder as a project.
3. Let Gradle sync and install Android SDK 35 if prompted.
4. Choose Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK output: app/build/outputs/apk/debug/app-debug.apk

Option B — GitHub Actions:
1. Create a GitHub repository and upload the contents of this folder.
2. Open Actions and run the workflow named Build NSPC APK (or push to main).
3. Download the NSPC-debug-apk artifact from the completed run.

A GitHub free account and Android build environment are external requirements. This archive is source code, not a compiled APK.
