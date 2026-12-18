# Star Collector — PWA starter

This is a free, installable Progressive Web App version of Star Collector.

## Project files
- `index.html` — playable game (HTML/CSS/JavaScript)
- `manifest.webmanifest` — app name, icon, portrait layout and standalone display
- `service-worker.js` — offline caching
- `icons/` — app icons

## Run / install on Android
1. Upload the complete folder to an HTTPS static host (for example, a free static hosting service).
2. Open the hosted URL in Chrome on Android.
3. Play once while online so the service worker can cache the game.
4. Use Chrome menu → Install app / Add to Home screen (wording can vary).
5. Open Star Collector from the home screen; test offline after the first successful load.

A PWA must be served over HTTPS (or localhost) for service workers and reliable installation. Opening `index.html` directly from a ZIP/file manager will not enable PWA installation/offline caching.

## Future income readiness
No ad SDK is included. Keep ads out of the current prototype. Before monetizing, add a privacy policy, consent/age handling where required, and a compliant ad integration. Ad network approval and eligibility are separate from building the game. Do not place ads where they cause accidental clicks.

## APK next step
Once the PWA is hosted at a stable HTTPS URL, it can be wrapped as an Android app using a trusted PWA packaging workflow or Capacitor. Android builds may require a cloud build service or a computer with Android tooling. Review signing keys and package ownership carefully.
