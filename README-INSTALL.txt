SMC Learning Desk — installable PWA package

WHAT THIS IS
This package turns the educational chart-learning prototype into an installable Progressive Web App (PWA). It includes an app icon, manifest and service worker.

IMPORTANT LIMITATION
The current app remains an educational prototype with generated example candles. It does NOT contain a live market feed, verified SMC signals, broker connection, or order placement.

HOW TO INSTALL ON ANDROID
1. Upload the contents of this folder to a static HTTPS host. The host must serve index.html at the site root.
2. Open the HTTPS website in Chrome on your Android phone.
3. Open Chrome's three-dot menu.
4. Choose "Install app" or "Add to Home screen".
5. Confirm. SMC Learning Desk should appear in your app drawer/home screen.

FREE HOSTING OPTION
A static hosting service such as GitHub Pages or Cloudflare Pages can host these files without a paid server. Hosting provider account setup may be required. Do not publish private API keys or passwords in this folder.

LOCAL ZIP NOTE
Opening index.html directly from the ZIP/file manager is not enough for PWA installation. PWA installation and service-worker caching require HTTPS (or localhost). Extract the ZIP before uploading.
