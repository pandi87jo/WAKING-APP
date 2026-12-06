# StridePulse — Walking Tracker

A responsive, installable Progressive Web App (PWA) for walking sessions.

## Features
- Live GPS route recording with Google Maps JavaScript API
- Distance, elapsed time, average pace and estimated calories
- Phone motion-sensor step estimation (where browser/device permissions allow)
- Daily step goal progress ring
- Local walk history stored in the browser
- Open recorded route in Google Maps
- Responsive desktop/mobile layout and basic offline app-shell caching

## Run locally
Serve this folder over HTTPS (or localhost during development). For example:
```bash
python -m http.server 8080
```
Open `http://localhost:8080`. Browser geolocation works on localhost; deployed use requires HTTPS.

## Enable Google Maps
1. Create/select a project in Google Cloud Console and enable billing.
2. Enable **Maps JavaScript API**.
3. Create an API key and restrict it to your deployment domain (HTTP referrer restriction).
4. Open StridePulse → gear icon → paste the key → Save Settings.

The key is stored in local browser storage. Do not commit a production API key to a public repository.

## Important accuracy notes
- GPS distance is calculated from filtered location fixes. Urban canyons, indoor use and poor GPS signal affect accuracy.
- Step count is an accelerometer-based estimate, not a medical-grade pedometer. Device/browser support varies. Keep the app open during a walk; background tracking is not guaranteed by mobile browsers.
- Calories are rough estimates based on distance and entered body weight.
- For reliable background tracking, a native Android/iOS app with Health Connect / Apple Health integration is a future upgrade.
- This starter stores history locally on the same browser/device; it does not sync between devices or provide user accounts.

## Deploy
Upload the folder to any static HTTPS host (GitHub Pages, Netlify, Vercel, Firebase Hosting). Configure the Google Maps key after deployment and restrict it to the deployed hostname.