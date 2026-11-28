# Mira Messenger PWA demo

A small installable-web-app starter. It is not a native iOS app and does not connect to MAX.

## To install on iPhone
1. Upload all files in this folder to an HTTPS website (for example, a static hosting service).
2. Open the published HTTPS address in Safari on iPhone.
3. Tap Share → Add to Home Screen → Add.

The app needs HTTPS for service-worker/offline support and proper PWA installation. A local ZIP or `file://` page cannot be installed as a full PWA from Safari.

## Current demo
- Dark chat-style interface
- Demo chat list and local in-page message sending
- Sample channels and contacts
- Home-screen icon/manifest/service worker

Not included yet: accounts, backend, persistent message sync, real audio recording, calls, push notifications, production security, or MAX integration.
