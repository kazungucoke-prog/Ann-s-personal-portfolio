# 📦 GitHub Upload & Deployment Guide

Your portfolio is ready for GitHub! Follow these steps to upload and deploy.

---

## 🚀 Step 1: Create GitHub Repository

1. Go to [github.com](https://github.com)
2. Click **New Repository** (top right)
3. Name it: `ann-portfolio`
4. Description: `Professional Personal Portfolio Website`
5. Choose **Public**
6. **Don't** check "Initialize with README" (we have one)
7. Click **Create repository**

---

## 🔧 Step 2: Upload Your Files

### Using Git Command Line (Recommended)

```bash
# Navigate to your project folder
cd c:\Users\St. Kizito\Desktop\github portfolio

# Initialize git (if not already done)
git init

# Add remote repository
git remote add origin https://github.com/YOUR_USERNAME/ann-portfolio.git

# Add all files
git add .

# Create first commit
git commit -m "Initial portfolio upload - pure HTML, CSS, JavaScript"

# Push to GitHub
git branch -M main
git push -u origin main
```

### Using GitHub Desktop

1. Download [GitHub Desktop](https://desktop.github.com)
2. Sign in with your GitHub account
3. Click **File → Clone Repository**
4. Select `YOUR_USERNAME/ann-portfolio`
5. Click **Clone**
6. Copy your portfolio files into this folder
7. Click **Publish Repository**

### Using Web Upload

1. Go to your repository on GitHub
2. Click **Upload files** button
3. Drag & drop all your portfolio files
4. Click **Commit changes**

---

## 🌐 Step 3: Enable GitHub Pages

1. Go to your repository: `github.com/YOUR_USERNAME/ann-portfolio`
2. Click **Settings** (top menu)
3. Click **Pages** (left sidebar)
4. Under "Source":
   - Branch: `main`
   - Folder: `/ (root)`
5. Click **Save**

**Wait 1-2 minutes** for GitHub to build your site.

Your portfolio is now live at: **`https://YOUR_USERNAME.github.io/ann-portfolio`**

---

## 📋 Files to Upload

Your project should contain:

```
ann-portfolio/
├── .github/
│   └── workflows/
│       └── deploy.yml          (optional - auto deployment)
├── .gitignore                  (GitHub ignore file)
├── assets/
│   └── portrait-placeholder.svg (or your photo)
├── js/
│   ├── data.js                 ✏️ EDIT THIS
│   ├── main.js
│   └── background.js
├── styles/
│   └── main.css
├── index.html                  (main version)
├── index-standalone.html       (no-server version)
├── README.md                   (documentation)
└── START.md                    (quick start)
```

**Before uploading:**
- ✅ Update `js/data.js` with your info
- ✅ Add your photo to `assets/`
- ✅ Test locally with `index-standalone.html`

---

## ✨ What Gets Deployed

GitHub Pages will deploy:
- ✅ All HTML files
- ✅ All CSS files
- ✅ All JavaScript files
- ✅ All assets (images, etc.)
- ✅ Your README.md

**Automatically excluded** (by .gitignore):
- ❌ node_modules/
- ❌ .env files
- ❌ Build artifacts

---

## 🔗 Share Your Portfolio

Once deployed, you can share:

**Direct Link:**
```
https://YOUR_USERNAME.github.io/ann-portfolio
```

**In Email:**
"Check out my portfolio: https://YOUR_USERNAME.github.io/ann-portfolio"

**On LinkedIn:**
Add your portfolio URL in your profile

**On Resume:**
Portfolio: https://YOUR_USERNAME.github.io/ann-portfolio

---

## 🎯 Custom Domain (Optional)

Want to use your own domain? (e.g., ann-portfolio.com)

1. Buy a domain from: [Namecheap](https://namecheap.com), [GoDaddy](https://godaddy.com), etc.
2. In your GitHub repo Settings → Pages:
   - Add your domain under "Custom domain"
   - Add `CNAME` file to repo with domain name
3. Update DNS settings with your domain registrar
4. Wait 24 hours for DNS to propagate

---

## 🔄 Update Your Portfolio

To make changes:

```bash
# Edit files locally
# (e.g., update js/data.js, add photos, etc.)

# Push changes
git add .
git commit -m "Update portfolio with new project"
git push
```

Changes appear online within 1-2 minutes!

---

## 🐛 Troubleshooting

**"Site not showing"**
- Wait 1-2 minutes after enabling Pages
- Check Settings → Pages shows green checkmark
- Try clearing browser cache (Ctrl+Shift+Delete)

**"Images not showing"**
- Check file paths use `./assets/filename`
- Ensure image file is in `assets/` folder
- File extension must match (jpg, png, etc.)

**"Custom domain not working"**
- Wait 24 hours for DNS to propagate
- Check CNAME file exists in repo
- Verify DNS records are correct

**"Want to use multiple branches"**
- Main branch is deployed to GitHub Pages
- Create feature branches for development
- Merge to main when ready

---

## 📊 Monitor Your Site

After deployment, you can:

1. **Check site health:**
   - Visit your portfolio URL
   - Test on mobile, tablet, desktop
   - Check all links work

2. **View traffic:**
   - GitHub repo → Insights → Traffic
   - See visitors and page views

3. **Enable discussions:**
   - GitHub repo → Settings → Discussions
   - Allow visitors to leave feedback

---

## 🎉 You're Live!

Your professional portfolio is now:
- ✅ Deployed on GitHub Pages
- ✅ Accessible from anywhere
- ✅ Always up-to-date
- ✅ Free hosting
- ✅ No downtime
- ✅ Automatic backups

**Next steps:**
1. Share your portfolio URL everywhere
2. Add it to your LinkedIn profile
3. Include it on your resume
4. Keep content updated

---

## 📞 Quick Reference

| Action | Command |
|--------|---------|
| Upload to GitHub | `git add . && git commit -m "message" && git push` |
| Check status | `git status` |
| View changes | `git log` |
| Update portfolio | Edit files, then git push |
| Fix typo in commit | `git commit --amend` |

---

**Your portfolio is ready to showcase your amazing work! 🚀**
