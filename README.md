# Progress Tracker Builder

Static app (build step nahi). Files: `index.html`, `.nojekyll`.

## GitHub Pages pe host karna
1. github.com pe naya repo banao (Public), jaise `tracker-builder`.
2. "Add file → Upload files" me `index.html` aur `.nojekyll` drag karo, Commit karo (branch: main).
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. 1-2 minute baad link: `https://<username>.github.io/tracker-builder/`

## Vercel (optional)
Repo import karo, Framework "Other", build command/output khali, Deploy.

Notes: PDF download ke liye internet chahiye (cdnjs se libraries). Data browser ke localStorage me save hota hai.
