TikTok Roulette - personal iPhone prototype

Files:
- index.html: app UI and local storage logic
- manifest.webmanifest: PWA metadata
- sw.js: offline cache service worker

How to use on iPhone:
1. Host these files on an HTTPS static hosting service (for example, a private GitHub Pages repository/site or another HTTPS host).
2. Open the hosted URL in Safari.
3. Tap Share -> Add to Home Screen.
4. Open the installed home-screen app.

Important limitations:
- This prototype does not sign in to TikTok and does not automatically sync Likes.
- Add TikTok video URLs manually, or choose a TikTok JSON/TXT data-export file containing Like List links.
- TikTok/iOS does not provide this web app with a reliable event for detecting the end of a video or forcing TikTok to close and return. After watching, switch back and tap “動画を見終わった → 次へ”.
- Data is stored in this browser's localStorage. Clearing Safari website data can erase it. Keep a backup of your source URL list.
