MY PDF READER - PWA PACKAGE
===========================

Included:
- index.html: current Touch Plus app converted into the PWA entry page
- manifest.webmanifest: install metadata and app icons
- sw.js: service worker for app-shell and CDN caching after first load
- icons/: 192px, 512px and maskable app icons
- privacy-policy.html: starter policy; publisher must review and replace support email

IMPORTANT BEFORE PUBLIC RELEASE
1. This is a PWA-ready web package, NOT an APK or AAB yet.
2. Upload the contents of this folder to an HTTPS static host. Keep the folder structure.
3. Open the hosted URL on Android Chrome and test import, storage, pinch zoom, editing, export, share and offline relaunch.
4. Submit the hosted HTTPS URL to PWABuilder (https://www.pwabuilder.com/) and generate the Android Google Play package. Choose a unique package ID; `com.mypdfreader.app` is only a suggestion and must be checked for availability.
5. For Google Play, use the generated AAB for store upload and keep the signing key/credentials safe. APK is for direct installation/testing.
6. Follow PWABuilder's instructions to publish assetlinks.json at `/.well-known/assetlinks.json`, including the final Play App Signing SHA-256 fingerprint.
7. Host privacy-policy.html at a public HTTPS URL, add a real support email, complete Data safety and target-audience declarations truthfully, and provide required store screenshots/listing details.
8. Review third-party CDN use and test all features. The first launch requires internet to fetch PDF libraries and fonts; offline support is limited to resources cached after a successful first fetch.

PLAY CONSOLE ACCOUNT
Google requires the developer account owner to be at least 18. If the app creator is under 18, a parent/guardian or another eligible adult must own and manage the developer account and complete identity/payment verification themselves. Do not enter false age or identity information.

APP DATA
The source stores imported files/settings in browser IndexedDB/localStorage. Clearing browser/app data can delete local documents. The privacy policy is a draft, not legal advice; update it if the app's data practices change.
