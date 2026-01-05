# Quick Deployment Guide

## Current Status
✅ vite.config.js has been fixed (removed problematic `base: './'` setting)
✅ vercel.json is correctly configured
✅ All source files are present

## Deploy to Vercel (Recommended)

### Option 1: Deploy via Vercel Dashboard
1. Go to https://vercel.com/new
2. Click "Import Git Repository"
3. Select your GitHub repository: `waterologies-presentation`
4. **Important Settings:**
   - Framework Preset: **Vite**
   - Root Directory: `./` (leave as default)
   - Build Command: `npm run build` (should auto-detect)
   - Output Directory: `dist` (should auto-detect)
5. Click "Deploy"

### Option 2: If Still Having Issues
If you're still getting errors, try these settings in Vercel:
- **Framework Preset**: Select "Other" or "Vite" manually
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install` (if needed)

## Alternative: Netlify (Easier Alternative)

1. Go to https://app.netlify.com
2. Click "Add new site" → "Import an existing project"
3. Connect to GitHub and select `waterologies-presentation`
4. **Build settings:**
   - Build command: `npm run build`
   - Publish directory: `dist`
5. Click "Deploy site"

Netlify often has better auto-detection for Vite projects.

## Common Issues & Fixes

### Issue: "Cannot resolve /src/main.jsx"
**Solution**: Make sure vite.config.js does NOT have `base: './'` (already fixed)

### Issue: Build fails
**Check**: 
- All files are committed to GitHub
- `src/main.jsx` exists
- `src/App.jsx` exists
- `src/index.css` exists

### Issue: Repository not found
**Solution**: Make sure repository is public or Vercel has access to your GitHub account

