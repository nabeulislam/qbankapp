# android_capacitor_app

This repository contains an Android Capacitor app (web assets in `www/`) and the native Android project under `android/`.

Quick notes:

- To build an unsigned debug APK locally (requires Android SDK & Java):
  - Open a terminal in the `android` folder and run:
    - `./gradlew assembleDebug` (Linux/macOS)
    - `gradlew.bat assembleDebug` (Windows / PowerShell)
  - The debug APK will be in `android/app/build/outputs/apk/debug/`.

- To create a release-signed APK you need to configure a keystore and signing in `android/app/build.gradle` or use Gradle signing configs.

- To publish this folder as a new GitHub repo and attach an APK to a release, see the CONTRIBUTING section below.

CONTRIBUTING / PUBLISHING

1. Initialize git (already done locally):
   - `git remote add origin <your-github-repo-url>`
   - `git push -u origin main`

2. Create a GitHub release and upload the APK
   - If you have the `gh` (GitHub CLI) installed:
     - `gh release create v1.0.0 android/app/build/outputs/apk/release/app-release.apk -t "v1.0.0" -n "Release notes here"`
   - Or create a release in the GitHub web UI and upload the APK in the release editor.

If you'd like, I can also add a GitHub Actions workflow to build the APK on CI and publish a release automatically when you push a tag.
QBank Android wrapper (Capacitor)

This folder contains a tiny Capacitor wrapper to build an Android APK using the existing frontend in `../client`.

IMPORTANT: Do NOT push this folder's contents to any remote that contains secrets or production `.env` files. Secrets must not be committed.

Prerequisites (local machine)
- Node.js (16+ recommended)
- npm
- Android Studio + Android SDK (for building APK)
- Java JDK (as required by Android Studio)

Overview
1. The flow builds the Vite frontend in `../client`, copies the `dist` output into `www/`, then uses Capacitor to create or sync the Android project.
2. You will open Android Studio to build a signed APK or create a debug APK.

Alternative (easier): load the live site directly in the app
--------------------------------------------------------
If you want the Android app to display the live website instead of bundling static files, Capacitor can point the WebView to your live URL. This is much easier because you don't need to rebuild the web assets for every app update — the app will always show the live site.

How to enable (already pre-set in this wrapper)
- Open `capacitor.config.json` and set the `server.url` to your production URL. Example:
	```json
	{
		"server": {
			"url": "https://qbank-chi.vercel.app",
			"cleartext": false
		}
	}
	```

Notes when using the live site:
- The app will load whatever is served at the URL — so ensure your backend and frontend are deployed and reachable.
- Cookies and sessions depend on server settings (Secure, SameSite). For cross-origin behavior with WebView, make sure cookies are configured to work in that context (Secure and correct SameSite policy). Using JWT tokens is simpler for mobile clients.
- You do not need to run the `build:web` or `copy:web` steps if you only want the live site, but running `npx cap sync android` will still create/update the native project.

To disable live-site mode and bundle the web app instead, remove or comment out the `server.url` entry and follow the regular build-copy-sync steps in this README.

Steps (PowerShell)

# 1. Ensure the frontend will call the correct backend
# Edit client/.env or client/.env.production (LOCAL ONLY) and set:
# VITE_API_URL=https://your-backend.example.com

# 2. From this folder, install dependencies
cd C:\exams\android_capacitor_app
npm install

# 3. Prepare Android (this builds the client, copies files, and syncs Capacitor)
npm run prepare:android

# 4. Open the Android project in Android Studio
npm run open:android
# or directly open android/ folder created under this directory

# 5. Build APK in Android Studio
# - Choose Build > Build Bundle(s) / APK(s) > Build APK(s)
# - For production, create a signing key and build a signed APK

Notes
- The `copy-web.js` script copies `../client/dist` into `www/` (Capacitor web assets).
- If you change frontend env vars, rebuild before running `npx cap sync android`.
- This wrapper installs Capacitor CLI & Android runtime locally in this folder; it does NOT modify your main repo.

If you want, I can also:
- Add a helper script to create a signed release build (but you should keep keystore files out of the repo).
- Prepare CI instructions for GitHub Actions to build APKs (recommended: store secrets in CI, not in repo).

Caveats
- This environment cannot build Android APKs here. You must run these commands locally with Android SDK installed.
- Do NOT commit your keystore or `.env.production` files. Rotate any secrets that were committed previously.
