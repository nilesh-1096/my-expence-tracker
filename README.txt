MY EXPENSE TRACKER — OFFLINE STARTER

Included:
- index.html: working responsive expense tracker
- manifest.webmanifest and sw.js: installable/offline PWA support
- Local browser storage (localStorage); no cloud account
- Income and expense entries, daily/weekly/monthly filters
- Monthly category pie chart and daily bar chart
- CSV export (opens in Excel) and Print / Save as PDF

RUN ON COMPUTER:
1. Unzip this folder.
2. Serve it from a local web server (service workers do not work from file://).
   If Python is installed, open a terminal in this folder and run:
       python -m http.server 8000
3. Visit http://localhost:8000

INSTALL ON ANDROID:
1. Host the folder on a trusted HTTPS static host, or serve it over your local network.
2. Open the HTTPS address in Chrome on Android.
3. Browser menu > Install app / Add to Home screen.
4. The app shell works offline after the first successful load.

IMPORTANT:
- The data is stored in the browser on the device. It does not sync between devices.
- Clearing browser/site data can erase entries. Export CSV regularly.
- This is a PWA starter, not a signed Android APK. A native APK requires Android build tooling
  and signing. You can wrap this web app with Capacitor later if you want a Play Store APK.
- For PDF: Reports tab > Save / Print PDF > choose Save as PDF.
