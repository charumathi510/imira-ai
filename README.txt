IMIRA AI PWA files

Upload these files/folders into the SAME GitHub Pages repository location as your existing index.html:
- index.html
- manifest.json
- service-worker.js
- icons/ (folder containing icon-192.png and icon-512.png)

The index.html keeps your existing Botpress script connection and adds PWA manifest + service worker registration.

After uploading/committing, wait for GitHub Pages to publish. Open your HTTPS GitHub Pages URL in Chrome on Android, then use Chrome menu (⋮) > Install app or Add to Home screen.

Note: the service worker caches the app shell and same-origin files. The live Botpress chat still needs an internet connection.
