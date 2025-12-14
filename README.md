# Weight Tracker PWA

Daily weight tracking app with streak motivation.

## Files in this repo:
- `index.html` - Main app
- `manifest.json` - PWA configuration
- `sw.js` - Service worker for offline support
- `icon-192.png` - App icon (192x192)
- `icon-512.png` - App icon (512x512)

## Setup Instructions:

### 1. Create GitHub Repository
1. Go to github.com and log in
2. Click the "+" in top right → "New repository"
3. Name it: `weight-tracker` (or anything you want)
4. Make it **Public**
5. **DO NOT** initialize with README, .gitignore, or license
6. Click "Create repository"

### 2. Upload Files
On the new repository page, you'll see "Quick setup" section:

**Option A: Upload files via web interface (easiest)**
1. Click "uploading an existing file" link
2. Drag and drop ALL 5 files from this folder:
   - index.html
   - manifest.json
   - sw.js
   - icon-192.png
   - icon-512.png
3. Add commit message: "Initial commit"
4. Click "Commit changes"

**Option B: Using command line (if you have git installed)**
```bash
cd /path/to/this/folder
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/weight-tracker.git
git push -u origin main
```

### 3. Enable GitHub Pages
1. Go to repository Settings (top right)
2. Click "Pages" in left sidebar
3. Under "Source", select "main" branch
4. Click "Save"
5. Wait 1-2 minutes

### 4. Access Your App
Your app will be live at:
```
https://YOUR-USERNAME.github.io/weight-tracker/
```

Replace `YOUR-USERNAME` with your actual GitHub username.

### 5. Install on Android
1. Open Chrome on your Android phone
2. Go to your GitHub Pages URL
3. Chrome should show a banner "Add Weight Tracker to Home screen"
4. If you don't see it:
   - Tap the menu (⋮) → "Install app" or "Add to Home screen"
5. The app will install and appear on your home screen
6. It works offline once installed!

### Troubleshooting
- If the install prompt doesn't appear, make sure you're using **HTTPS** (GitHub Pages uses HTTPS by default)
- Clear Chrome cache and reload if having issues
- Check browser console (chrome://inspect) for errors

## Updating the App
To make changes:
1. Edit files locally
2. Upload updated files to GitHub (same as step 2 above)
3. Users will get updates automatically when they reload the app
