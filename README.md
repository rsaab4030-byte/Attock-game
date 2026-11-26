# Attock City Explorer (PWA + Web Package)

## Files Included
- `index.html` — Main interactive city game with walk & car mode, joystick, and shortcut install support.
- `manifest.json` — Web App Manifest for home screen shortcut / standalone app mode when hosted over HTTPS (such as GitHub Pages).
- `icon.svg` — Custom gold-and-dark app icon for browser tab, HUD badge, and home screen shortcut.

## How to Host & Create a Home Screen Shortcut
1. Extract the ZIP file and upload all three files (`index.html`, `manifest.json`, `icon.svg`) to your GitHub repository.
2. Enable GitHub Pages (`Settings > Pages`).
3. Open the live `https://...github.io/...` URL in Chrome on Android:
   - Tap the browser menu (`⋮`) > **Add to Home screen** (or **Install app**), or tap the **ADD SHORTCUT** button if prompted.

## About APK Files
- A standard `.zip` file containing web files is a web package, **not** an Android `.apk` installer.
- To turn this hosted web app into an installable `.apk` file, you wrap your live HTTPS URL using a tool like **PWABuilder** (Trusted Web Activity / TWA) or Android Studio.
