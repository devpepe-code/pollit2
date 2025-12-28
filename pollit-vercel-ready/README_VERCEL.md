# PolliT - Ready for Vercel Deployment 🚀

This folder is **ready to deploy** to Vercel. Everything is configured correctly!

## Quick Deploy Steps

### 1. Upload to GitHub

**Option A: Using GitHub Desktop (Easiest)**
1. Download: https://desktop.github.com/
2. File → Add Local Repository
3. Select this folder: `/Users/enriqueguasp/Desktop/pollit-vercel-ready`
4. Click "Publish repository"
5. Choose your GitHub account and name it `pollit` (or any name)

**Option B: Using Terminal**
```bash
cd /Users/enriqueguasp/Desktop/pollit-vercel-ready
git init
git add .
git commit -m "Initial commit - PolliT ready for Vercel"
git branch -M main

# Create repo on GitHub first at https://github.com/new
# Then:
git remote add origin https://github.com/YOUR_USERNAME/pollit.git
git push -u origin main
```

### 2. Deploy to Vercel

1. Go to **https://vercel.com/new**
2. Sign in with GitHub
3. Click **"Import Project"**
4. Select your `pollit` repository
5. **IMPORTANT Settings:**
   - **Framework Preset**: Other
   - **Root Directory**: (leave EMPTY - don't set it!)
   - **Build Command**: (leave empty)
   - **Output Directory**: (leave empty)
   - **Install Command**: (leave empty)
6. Click **"Deploy"**

That's it! Your app will be live in ~2 minutes.

## What's Included

✅ `preview.html` - Main app file (at root level)  
✅ `config.js` - Backend URL configuration  
✅ `vercel.json` - Vercel routing configuration  
✅ `favicon.svg` - App icon  
✅ `terms-of-use.html` - Terms page  
✅ All backend and contracts code (for reference)

## After Deployment

1. **Update Backend URL**: Edit `config.js` and change the backend URL to your deployed backend
2. **Redeploy**: Push changes or redeploy in Vercel

## File Structure

```
pollit-vercel-ready/
├── preview.html          ← Main app (Vercel serves this)
├── config.js            ← Backend URL config
├── vercel.json          ← Vercel routing config
├── favicon.svg          ← App icon
├── terms-of-use.html    ← Terms page
├── backend/             ← Backend code (for reference)
├── contracts/           ← Smart contracts (for reference)
└── frontend/            ← Original frontend folder (kept for reference)
```

## Troubleshooting

**404 Error?**
- Make sure Root Directory is **EMPTY** in Vercel settings
- Check that `vercel.json` is at the root

**Backend not connecting?**
- Update `config.js` with your deployed backend URL
- Redeploy

## Your App Will Be Live At:
- `https://your-project.vercel.app`
- `https://your-project.vercel.app/preview.html`

Both URLs will work!

