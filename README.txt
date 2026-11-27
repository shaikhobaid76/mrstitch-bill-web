MR. STITCH BILLING — PWA FILES

Files:
- index.html
- manifest.webmanifest
- sw.js

Create an images/ folder beside these files and add:
- logo.png                 (main bill logo and watermark)
- icon-192.png             (square 192x192 app icon)
- icon-512.png             (square 512x512 app icon)
- apple-touch-icon.png     (square 180x180 or larger Apple home-screen icon)

Deploy all files together to the same website root. PWA installation and service workers
require HTTPS (localhost is also supported for local testing). Open the deployed site
in Chrome/Edge and use Install App. On iPhone, open in Safari > Share > Add to Home Screen.

Note: The first visit needs internet for external fonts and the PDF/image libraries.
After the app shell and those libraries have been cached during an online visit, the
service worker can serve the app offline. Some browser features may still require internet.
