# 🚀 SEO in 90 Days — The Guide

Interactive 90-day SEO mission guide by Clear Marketing Lab.

## 📁 Structure

```
/
├── index.html    ← The entire guide (HTML + CSS + JS)
├── vercel.json   ← Routing + security headers
├── .gitignore
└── README.md
```

## 🛠 Deploy: GitHub → Vercel

### Step 1 — Push to GitHub

```bash
git init
git add .
git commit -m "🚀 launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/seo-90-days-guide.git
git push -u origin main
```

### Step 2 — Deploy on Vercel

1. [vercel.com](https://vercel.com) → **Add New Project**
2. Import the repo
3. **Framework Preset**: Other
4. **Root Directory**: `.` (default)
5. **Deploy** — live in ~30 seconds

## 🔄 Updates

```bash
git add . && git commit -m "update" && git push
# Vercel auto-redeploys in ~20 seconds
```
