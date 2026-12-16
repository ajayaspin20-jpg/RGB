UNIVERSAL RGB STUDIO — ANDROID APP & PWA PACKAGE
================================================

Included in this ZIP bundle:
1. manifest.json  - Android Web App Manifest (standalone full-screen mode)
2. sw.js          - Offline Service Worker (caches UI offline while letting local WLED IP calls pass through)
3. icon-512.png   - 512x512 Android Launcher Icon
4. icon-192.png   - 192x192 Android Adaptive Icon
5. README.txt     - Step-by-step instructions for all 3 installation methods

HOW TO PACKAGE & INSTALL ON YOUR GOOGLE PIXEL 9a:

STEP 0: Prepare Your Folder
1. Download the 'universal_rgb_studio.html' file from the chat canvas.
2. Rename 'universal_rgb_studio.html' to 'index.html'.
3. Put 'index.html' into the same folder as 'manifest.json', 'sw.js', 'icon-192.png', and 'icon-512.png'.

---
OPTION 1: Instant Chrome Home Screen App (60 Seconds, No APK Needed)
1. Upload the folder (containing index.html, manifest.json, sw.js, icon-192.png, icon-512.png) to app.netlify.com/drop (or GitHub Pages).
2. Open the generated URL in Chrome on your Google Pixel 9a.
3. Tap the three-dot menu (top-right) -> 'Add to Home screen' -> 'Install'.
4. Note: Because Chrome blocks HTTPS sites from sending requests to local HTTP WLED IPs (http://192.168.x.x), use Option 2 (APK) or Option 3 (Local HTTP Server) when controlling your physical sculpture over Wi-Fi.

---
OPTION 2: Build a Real Downloadable Android .APK (Recommended for WLED Control)
1. Upload the folder to Netlify Drop or GitHub Pages to get a temporary HTTPS link.
2. Open https://www.pwabuilder.com on your PC or Pixel 9a and paste that URL.
3. Click 'Start' -> 'Package for stores' -> under Android, click 'Generate Package'.
4. Download the generated ZIP file and extract the '.apk' file.
5. Open the '.apk' file on your Pixel 9a via 'Files by Google' and tap 'Install'.
6. Because it runs as an Android WebView package, it can communicate directly with your GLEDOPTO ESP32 controller over local Wi-Fi without browser mixed-content blocks.

---
OPTION 3: 100% Offline Local Hosting on Your Pixel 9a (Zero Internet Needed)
1. Copy the folder onto your Pixel 9a's internal storage (e.g., Downloads/RGBStudio).
2. Install 'Simple HTTP Server' (or 'AWebServer') from the Google Play Store.
3. Point the server to your 'RGBStudio' folder and start it (e.g., http://localhost:8080).
4. Open http://localhost:8080 in Chrome on your Pixel 9a and tap 'Add to Home screen'.
5. Because localhost runs over HTTP, Chrome allows direct local HTTP communication with your WLED controller!
