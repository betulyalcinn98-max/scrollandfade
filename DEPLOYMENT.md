# 🚀 GitHub Deployment Guide

## Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com)
2. Click "New Repository" (green button)
3. Repository name: `scroll-fade` (or any name you want)
4. Description: `Interactive narrative exploring social media addiction`
5. Choose "Public" (for GitHub Pages to work)
6. ✅ Check "Add a README file" (you'll replace it)
7. Click "Create repository"

## Step 2: Upload Files

### Option A: Using GitHub Web Interface (Easiest)

1. In your new repository, click "Add file" → "Upload files"
2. Drag and drop these files:
   - `index.html`
   - `README.md`
   - `.gitignore`
3. Write commit message: "Initial commit - SCROLL/FADE interactive experience"
4. Click "Commit changes"

### Option B: Using Git Command Line

```bash
# Navigate to your project folder
cd /path/to/your/folder

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit - SCROLL/FADE interactive experience"

# Add remote (replace YOUR-USERNAME and REPO-NAME)
git remote add origin https://github.com/YOUR-USERNAME/scroll-fade.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 3: Enable GitHub Pages

1. In your repository, go to **Settings**
2. Scroll down to **Pages** (in left sidebar)
3. Under "Source", select:
   - Branch: `main`
   - Folder: `/ (root)`
4. Click **Save**
5. Wait 1-2 minutes for deployment
6. Your site will be live at: `https://YOUR-USERNAME.github.io/scroll-fade`

## Step 4: Update README

1. Edit `README.md` in GitHub
2. Replace `yourusername` with your actual GitHub username in:
   - `[View Live Site](https://yourusername.github.io/scroll-fade)`
   - `git clone https://github.com/yourusername/scroll-fade.git`
3. Add your name in Credits section
4. Commit changes

## ✅ Verify Deployment

Visit: `https://YOUR-USERNAME.github.io/scroll-fade`

You should see Jane's transformation when scrolling!

## 📱 Test on Mobile

1. Open the live link on your phone
2. Jane should appear at top (sticky)
3. Scroll down to see transformation
4. Scroll up to see recovery

## 🎨 Customization Ideas

- Change colors in CSS (search for hex codes)
- Modify Jane's stages in JavaScript
- Add your own statistics
- Change the narrative text

## 🐛 Troubleshooting

**Page shows 404:**
- Wait 2-3 minutes after enabling Pages
- Check that `index.html` is in root folder
- Verify repository is Public

**Styling looks broken:**
- Clear browser cache (Ctrl+Shift+R / Cmd+Shift+R)
- Check browser console for errors (F12)

**Mobile not working:**
- Test on different devices
- Check viewport meta tag is present
- Verify media queries are active

## 📊 Track Your Stats

After deployment, you can:
- See visitor count (enable in Settings → Pages)
- Add Google Analytics
- Check GitHub Insights for views

---

**Need help?** Open an Issue in your repository!

Good luck with your deployment! 🚀
