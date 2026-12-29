# Ehtisham Billing Software — Android wrapper (V28)

This repository packages the supplied Version 28 HTML billing application in an Android WebView. The HTML application itself is copied unchanged to `app/src/main/assets/index.html`.

## Build APK on GitHub
1. Create a new **public or private** GitHub repository.
2. Upload the contents of this folder to the repository root (not the enclosing folder).
3. Open **Actions** → **Build Ehtisham Billing V28 APK** → **Run workflow** (or push to `main`).
4. Open the completed workflow run, scroll to **Artifacts**, and download `Ehtisham-Billing-V28-APK`.
5. Extract the ZIP and install `app-debug.apk` on the Android phone. Android may ask permission to install apps from that source.

## Important data note
The app stores records in the WebView's local IndexedDB on that Android installation. It is not cloud-synced and does not automatically import records from Chrome or another device. Use the software's backup feature regularly. Test backup and restore on the phone before entering real business data.

This is a debug APK for testing, not a Play Store-signed release. The first build and real-device backup/restore/printing behaviour still need to be tested.
