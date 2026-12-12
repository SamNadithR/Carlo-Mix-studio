# CarolMix Studio
Static PWA — no build step. Vanilla HTML/CSS/JS (ES modules).

## Run locally (PowerShell)
    cd carolmix-studio
    npx serve .        # or: python -m http.server 8080
Open the printed URL (localhost counts as secure, so the service worker works).

## Push to GitHub (PowerShell)
    git init
    git add .
    git commit -m "CarolMix Studio"
    git branch -M main
    git remote add origin https://github.com/<you>/carolmix-studio.git
    git push -u origin main

## Deploy on Vercel
vercel.com → Add New → Project → import the repo → Framework: **Other**, no build command, output dir blank → Deploy.
(Or: `npm i -g vercel` then `vercel --prod`.)

## Install on Android
Open the Vercel URL in Chrome → ⋮ → Install app. After changing files, bump `V` in `sw.js`.

## Files
- `js/audio.js` plan, scheduling, FX, vocal removal, WAV export
- `js/store.js` IndexedDB (audio) + localStorage (project)
- `js/app.js` UI, playback, stage mode, lyrics OCR
