# My Daily — iPhone personal tracker

A free, account-free Progressive Web App. It stores data in IndexedDB in the browser on this device. It does not include analytics, advertising, or a backend.

## Files
- `index.html` — app
- `manifest.json` — home-screen app metadata
- `sw.js` — offline app shell
- `icon-192.png`, `icon-512.png` — app icons

## Publish for free from iPhone
The app needs an HTTPS URL for service-worker/offline support and Add to Home Screen.

One iPhone-friendly route:
1. In Safari, create a free GitHub account if you don't already have one.
2. Create a public repository named `my-daily`.
3. Use the repository's **Add file → Upload files** action and upload the contents of this folder (not the ZIP itself).
4. In repository Settings → Pages, choose deploy from branch `main`, folder `/ (root)`, and save.
5. Wait for GitHub Pages to publish. The URL will be `https://YOUR-USERNAME.github.io/my-daily/`.
6. Open that URL in Safari, tap Share → Add to Home Screen. Enable “Open as Web App” if offered.

You can also deploy the folder to another free static HTTPS host.

## Data and backup
- Data is stored in IndexedDB on this device/browser.
- Use Backup → Download full backup (JSON) regularly. Save it to Files/iCloud Drive.
- To move to another phone/browser, open the app and use Backup → Restore backup.
- CSV export is available for spreadsheet use.
- Clearing Safari website data can erase the local database. Do not rely on browser storage as the only copy.

## Privacy and limitations
No account is required. No cloud sync is implemented. A normal iCloud device backup is not guaranteed to include website IndexedDB data, so use the app's JSON export for reliable backups. This app is not encrypted with a separate password or Face ID. Avoid storing highly sensitive information unless you understand the local-device risks.
