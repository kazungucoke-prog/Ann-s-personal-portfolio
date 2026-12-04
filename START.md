# 🚀 Quick Start Guide - 3 Simple Steps

Get your portfolio live in minutes!

## ⚡ Step 1: Customize Your Content (5 mins)

Open `js/data.js` and update:

```javascript
const portfolioData = {
    contact: {
        email: "YOUR@EMAIL.COM",        // ← Change this
        linkedIn: "https://linkedin.com/in/YOUR_PROFILE",   // ← Change
        gitHub: "https://github.com/YOUR_USERNAME",         // ← Change
        instagram: "https://instagram.com/YOUR_PROFILE",    // ← Change
        phone: "+1 (555) YOUR-PHONE"                         // ← Change
    },
    
    skills: [
        { icon: "fas fa-code", title: "Frontend Development", description: "React, Vue, HTML/CSS, JavaScript" },
        { icon: "fas fa-database", title: "Backend Development", description: "Node.js, Python, MongoDB, PostgreSQL" },
        // Add your 6-8 skills here
    ],
    
    projects: [
        {
            id: 1,
            title: "Your First Project",
            description: "What your project does and why it's cool",
            category: "Web Development",
            technologies: ["React", "Node.js", "MongoDB"],
            icon: "fas fa-star",
            liveUrl: "https://your-project-url.com",
            githubUrl: "https://github.com/yourname/project"
        },
        // Add your 3-6 projects here
    ],
    
    projectCategories: ["All", "Web Development", "Applications", "Digital Solutions"],
    
    experience: [
        {
            id: 1,
            position: "Your Current Job Title",
            company: "Company Name",
            duration: "Month Year - Present",
            description: "What you did, achievements, impact"
        },
        // Add your 2-3 experience entries
    ],
    
    education: [
        {
            id: 1,
            degree: "Bachelor of Science",
            institution: "University Name",
            course: "Your Course/Major",
            year: "2020"
        },
        // Add your 1-2 education entries
    ],
    
    certifications: [
        {
            id: 1,
            name: "Your Certification Name",
            issuer: "Issuing Organization"
        },
        // Add your certifications
    ]
}
```

**Icon List:** https://fontawesome.com/icons (use icon names like `fas fa-code`)

---

## 📸 Step 2: Add Your Professional Photo (2 mins)

1. **Get a photo:**
   - Save a professional portrait as `your-portrait.jpg`
   - Recommended size: 500 x 667 pixels
   - Save to: `assets/your-portrait.jpg`

2. **Update image paths:**
   
   In `index-standalone.html` (around line 65):
   ```html
   <img src="./assets/your-portrait.jpg" alt="Your Name">
   ```

   In `index.html` (around line 65):
   ```html
   <img src="./assets/your-portrait.jpg" alt="Your Name">
   ```

3. **Repeat in About section** (same two files, around line 150-160)

---

## 🌐 Step 3: Deploy to GitHub (5 mins)

### Option A: GitHub Pages (Recommended)

```bash
# 1. Create new repository on GitHub
# 2. Clone it
git clone https://github.com/YOUR_USERNAME/ann-portfolio.git
cd ann-portfolio

# 3. Copy your files here
# 4. Push to GitHub
git add .
git commit -m "Initial portfolio setup"
git push -u origin main

# 5. Enable GitHub Pages in repository Settings
# Settings → Pages → Source: main branch → Save

# Your site is now live at:
# https://YOUR_USERNAME.github.io/ann-portfolio
```

### Option B: Netlify (Easiest)

1. Go to [netlify.com](https://netlify.com)
2. Click "Deploy from Git"
3. Choose GitHub
4. Select your `ann-portfolio` repository
5. Click Deploy
6. Done! Your site is live.

### Option C: Local Testing First

Before deploying, test locally:

```bash
# Option 1: Double-click (Easiest)
# Open index-standalone.html directly in your browser

# Option 2: Python
python -m http.server 8000
# Then open: http://localhost:8000

# Option 3: Node.js
npx http-server
# Then open: http://localhost:8080
```

---

## 🎨 Customize Look & Feel

### Change Colors

Edit `styles/main.css` lines 7-13:

```css
:root {
    --color-neon-red: #FF334F;      /* Main accent - change this */
    --color-navy: #090A20;          /* Dark background */
    --color-dark-purple: #17102E;   /* Secondary background */
    --color-royal-purple: #673AB7;  /* Accent purple */
    --color-white: #FFFFFF;
    --color-muted-grey: #A6A6B8;
}
```

**Find your color:** Use [Coolors.co](https://coolors.co) to get hex codes

### Change Fonts

The portfolio uses these fonts. To change:
- Replace `'Poppins'` with another font in `styles/main.css`
- Update the `@import` at the top of `styles/main.css`

---

## 📋 Checklist

Before deploying, make sure:

- [ ] Updated `js/data.js` with your info
- [ ] Added your professional photo to `assets/`
- [ ] Updated image paths in both HTML files
- [ ] Tested locally with `index-standalone.html`
- [ ] All social media links are correct
- [ ] Project descriptions are updated
- [ ] Experience and education filled in
- [ ] Contact form looks good

---

## ✨ What You Get

✅ 8 portfolio sections (Hero, About, Skills, Projects, Experience, Education, Certifications, Contact)
✅ Animated particle background
✅ Fully responsive (mobile, tablet, desktop)
✅ 60fps smooth animations
✅ Contact form with validation
✅ Project filtering
✅ Timeline layout
✅ Zero JavaScript bugs
✅ Professional design
✅ SEO optimized

---

## 🚀 That's It!

Your portfolio is ready to go. Now:

1. **Customize** your content in `js/data.js`
2. **Add** your professional photo
3. **Deploy** to GitHub/Netlify
4. **Share** your portfolio link!

---

## 📞 Quick Reference

| Task | File | What to Edit |
|------|------|--------------|
| Change content | `js/data.js` | Skills, projects, experience, etc. |
| Change colors | `styles/main.css` | CSS variables at top |
| Add photo | `assets/` | Put your image here |
| Update image path | `index.html` or `index-standalone.html` | Line ~65 and ~150 |
| Deploy | GitHub/Netlify | Push repo or connect |

---

## 🎯 Pro Tips

- Keep photos between 100-500KB for fast loading
- Use clear, professional language
- Update your portfolio every 3-6 months
- Test on mobile before sharing
- Use `index-standalone.html` to share via email
- Customize the neon red color to match your brand

---

## 🆘 Troubleshooting

**"Portfolio won't open"**
- Use `index-standalone.html` instead (no server needed)

**"Images not showing"**
- Check file path: `./assets/your-portrait.jpg`
- Make sure file extension matches

**"Need help with icons?"**
- Visit: https://fontawesome.com/icons
- Copy the icon name and use in data.js

**"Want to add contact form functionality?"**
- Use Formspree: https://formspree.io
- Get form ID and add to `js/main.js`

---

**You're all set! Your portfolio is ready to impress. 🎉**

Questions? Check the main README.md for more details.
