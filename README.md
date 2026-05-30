# V-Taper Shred Plan — PWA Setup

## Deploy to GitHub Pages (recommended — free, permanent, HTTPS)

### Step 1 — Create a GitHub account
Go to github.com and sign up (free).

### Step 2 — Create a new repository
1. Click the + icon → New repository
2. Name it: shred-plan
3. Set it to Public
4. Click Create repository

### Step 3 — Upload your files
1. Click "uploading an existing file"
2. Drag ALL files from this folder into the upload area:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
   - apple-touch-icon.png
3. Scroll down, click Commit changes

### Step 4 — Enable GitHub Pages
1. Go to Settings (tab at the top of your repo)
2. Scroll to Pages in the left sidebar
3. Under Source, select: Deploy from a branch
4. Branch: main, folder: / (root)
5. Click Save

### Step 5 — Get your URL
After ~60 seconds, your app is live at:
https://YOUR_GITHUB_USERNAME.github.io/shred-plan/

### Step 6 — Install on iPhone
1. Open Safari on your iPhone
2. Go to your GitHub Pages URL above
3. Tap the Share button (box with arrow)
4. Tap Add to Home Screen
5. Tap Add

Done. It installs as a full-screen app with your icon.
Your progress saves permanently to that URL in Safari.
The app works fully offline after the first load.

---
Your data is stored locally in Safari's storage for your GitHub Pages URL.
It persists between sessions as long as you always open the app from the Home Screen icon.
