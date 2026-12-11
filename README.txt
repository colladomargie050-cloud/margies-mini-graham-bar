MARGIE'S MINI GRAHAM BAR - INSTALLABLE CHROME WEB APP

This folder contains a Progressive Web App (PWA). It can be installed from Google Chrome on Android after it is published on an HTTPS website (for example, GitHub Pages).

PUBLISH USING GITHUB ON YOUR ANDROID PHONE
1. Extract this ZIP on your phone or upload the files directly to a GitHub repository.
2. In your repository, put index.html, manifest.webmanifest, service-worker.js, and the icons folder at the repository's top level.
3. Open the repository on GitHub.com in Chrome.
4. Tap Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch.
6. Select branch main and folder /(root), then Save.
7. Wait for GitHub Pages to publish. Open the Pages URL shown by GitHub. It will look like https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/.

INSTALL ON ANDROID
1. Open the published HTTPS URL in Google Chrome.
2. Tap the three-dot menu (⋮).
3. Tap Install app or Add to Home screen (wording varies by Chrome version).
4. Confirm Install / Add.
5. Find “Margie's Mini Graham Bar” on your home screen or app list and open it.

NOTES
- The app can work offline after it has loaded once while online and its service worker has installed.
- Sales and inventory are stored in Chrome's local storage on that device and browser profile. They do not automatically sync to another phone.
- Do not clear Chrome site data if you want to keep the sales records. Export CSV regularly as a backup.
- Opening the HTML file directly from Downloads is not enough to install a PWA. It must be hosted on HTTPS.
