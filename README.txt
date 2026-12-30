# Canyon Run — installable web app

## Publish it
1. Upload the contents of this folder to a static HTTPS host (GitHub Pages is one option).
2. Open the published site in Chrome on Android.
3. Wait for the game to load once while online.
4. In Chrome, open the ⋮ menu and choose **Install app** or **Add to Home screen**.
5. Launch Canyon Run from its new home-screen icon.

The game uses Three.js and Google Fonts from external CDNs. The service worker caches successful requests after the first online load, so offline availability depends on those resources having been cached successfully.

For GitHub Pages, create a repository, upload these files keeping the `icons` folder, then enable Pages from the repository's Settings → Pages.
