# Portfolio Site Deployment Instructions

Your portfolio website is ready! Here's how to get it live on GitHub Pages in 5 minutes.

---

## Step 1: Create a GitHub Repository

1. Go to https://github.com/new
2. Create a repository named: **aqsa-aftab.github.io**
3. Make it **Public** (GitHub Pages only works with public repos)
4. Click "Create repository"

---

## Step 2: Upload Your Files

Option A: Using Git (Recommended)
```bash
# Navigate to the portfolio folder
cd /path/to/aqsa-aftab-portfolio

# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "Initial portfolio site"

# Add remote (replace YOUR-USERNAME with your GitHub username)
git remote add origin https://github.com/aqsa-aftab/aqsa-aftab.github.io.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Option B: Upload files directly in GitHub
1. Go to your new repo (aqsa-aftab.github.io)
2. Click "Add file" → "Upload files"
3. Drag and drop all files (index.html, style.css, script.js, _config.yml)
4. Click "Commit changes"

---

## Step 3: Enable GitHub Pages

1. Go to your repo Settings
2. Scroll to "Pages" section
3. Under "Source", select "Deploy from a branch"
4. Select "main" branch
5. Click "Save"

---

## Step 4: Wait & Access Your Site

GitHub will build your site in 1-2 minutes. Your portfolio will be live at:

**https://aqsa-aftab.github.io**

---

## What's Included

✅ **Home section** — Hero with your headline and CTA
✅ **About section** — Your experience, skills, tech stack
✅ **Projects section** — PleurX and IV Tracker with full details
✅ **Contact section** — Email, phone, LinkedIn, GitHub links
✅ **Responsive design** — Works on mobile, tablet, desktop
✅ **Professional styling** — Navy blue theme matching your resume

---

## After Deployment

1. **Test the site** — Visit https://aqsa-aftab.github.io and check all links work
2. **Share it** — Add the link to your LinkedIn profile, email signature, job applications
3. **Update as needed** — Any changes to files automatically update the live site in 1-2 minutes

---

## Optional Customizations (Later)

If you want to customize later:
- Edit `index.html` to change text
- Edit `style.css` to change colors/fonts
- Commit and push changes (`git add . && git commit -m "Update" && git push`)

---

## Quick Troubleshooting

**Site not showing up after 5 min?**
- Check Settings > Pages to confirm it's enabled
- Make sure repository is named `aqsa-aftab.github.io` exactly
- Check that files are in the main branch, not a different branch

**Links not working?**
- Make sure you uploaded ALL files (index.html, style.css, script.js, _config.yml)
- Clear your browser cache and reload

---

That's it! Your professional portfolio is now live and ready to share with hiring teams and clients.
