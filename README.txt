MACT + ECA Calculator — Android PWA bundle

Files:
- index.html: your calculator
- manifest.json: install name, icon, colours and launch settings
- service-worker.js: offline cache
- icon-192.png and icon-512.png: app icons

Phone-only publishing plan:
1. Extract this ZIP using your phone's Files app.
2. Create a PUBLIC GitHub repository (GitHub Free requires a public repo for Pages).
3. Upload all five files to the repository root. Make sure index.html is at the top level.
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch; select main and /(root), then Save.
6. Wait for GitHub Pages to publish the site. Open the HTTPS URL shown in Settings > Pages.
7. In Chrome, open the site menu and choose Install app (or the current install/shortcut wording).
8. Open the installed app once while online, then switch on Airplane mode and test it.

Important:
- Keep all five files together in the same folder/repository root.
- Do not rename index.html, manifest.json, service-worker.js or the icon files.
- GitHub Pages sites are public. Do not upload private or confidential case data.
- The first load and first installation need internet. After the service worker has cached the files, the calculator can open offline.
