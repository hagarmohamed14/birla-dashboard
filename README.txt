Birla Carbon Egypt Digital Twin - static site
Deploy: upload the whole folder (index.html + img/) to any static host
(Netlify, Vercel, GitHub Pages, S3, nginx). No build step.
Needs internet for three.js (cdnjs / jsdelivr) and Google Fonts.
All plant data is SIMULATED. Camera feeds are DEMO feeds.
Test locally: python3 -m http.server 8080 in this folder.

Vercel:
 1) Install: npm i -g vercel
 2) In this folder run: vercel --prod   (Framework preset: Other, no build command, output directory: ./)
 Or drag this folder into https://vercel.com/new (Import from a folder / Git repo).
