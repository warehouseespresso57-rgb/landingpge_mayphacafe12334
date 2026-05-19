# 🚀 Quick Start - Deploy to Cloudflare Pages

## 📋 Requirements

- Node.js v16+
- npm or yarn
- GitHub account (optional, but recommended)
- Cloudflare account

---

## ⚡ 5-Minute Setup

### **Step 1: Clone/Download Project**

```bash
# Option A: Download from outputs folder
# Copy all files to your local machine

# Option B: Initialize new Vite project
npm create vite@latest casadio-landing -- --template react
cd casadio-landing
```

---

### **Step 2: Copy Landing Page Component**

Copy `casadio-landing-updated.jsx` → rename to `src/CasadioLanding.jsx`

---

### **Step 3: Update App.jsx**

```javascript
// src/App.jsx
import CasadioLanding from './CasadioLanding'

function App() {
  return <CasadioLanding />
}

export default App
```

---

### **Step 4: Install Dependencies**

```bash
npm install
```

---

### **Step 5: Test Locally**

```bash
npm run dev
```

Open `http://localhost:3000` in browser

---

### **Step 6: Build**

```bash
npm run build
```

This creates `dist/` folder with optimized files

---

### **Step 7: Deploy to Cloudflare Pages**

#### **Option A: GitHub + Cloudflare (Recommended)**

```bash
# 1. Initialize Git repo
git init
git add .
git commit -m "Initial commit"
git branch -M main

# 2. Create repo on GitHub
# https://github.com/new

# 3. Push to GitHub
git remote add origin https://github.com/YOUR_USERNAME/casadio-landing.git
git push -u origin main

# 4. Connect to Cloudflare
# Go to https://dash.cloudflare.com → Pages
# Click "Create a project" → "Connect to Git"
# Select repository
# Build settings:
#   - Framework: Vite
#   - Build command: npm run build
#   - Build output: dist
# Deploy!
```

#### **Option B: Direct Upload (Fastest)**

```bash
# 1. Install Wrangler
npm install -g wrangler

# 2. Login
wrangler login

# 3. Deploy
wrangler pages deploy dist
```

#### **Option C: Drag & Drop**

1. Go to https://dash.cloudflare.com → Pages
2. Click "Create a project" → "Direct upload"
3. Drag & drop `dist/` folder
4. Done! 🎉

---

## 🌐 Your Live URL

After deployment, you'll get a URL like:
```
https://casadio-landing.pages.dev
```

---

## ✅ Verify Deployment

- [ ] Landing page loads
- [ ] Images display correctly
- [ ] Form works (test submission)
- [ ] Mobile responsive
- [ ] Floating contact bar visible
- [ ] Links work (scroll navigation)

---

## 🔗 Connect Custom Domain

1. In Cloudflare Pages project
2. Settings → Custom domains
3. Add your domain (e.g., `casadio.example.com`)
4. Follow DNS setup instructions

---

## 📊 Monitor Performance

1. Cloudflare Dashboard → Analytics
2. Check:
   - Page views
   - Error rates
   - Performance metrics
   - Request count

---

## 🐛 Troubleshooting

### **Build fails?**
```bash
rm -rf node_modules
npm install
npm run build
```

### **Images not showing?**
- Ensure base64 is embedded in JSX
- Check browser console for errors

### **Form not submitting?**
- Verify Formspree ID: `xzdwzjoe`
- Check network tab in DevTools

### **Styles not loading?**
```bash
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

---

## 📝 Files Structure

```
casadio-landing/
├── src/
│   ├── CasadioLanding.jsx     ← Landing page
│   ├── App.jsx                ← Main app
│   ├── main.jsx               ← Entry point
│   └── index.css              ← Tailwind
├── public/                    ← Static files
├── index.html                 ← HTML template
├── package.json               ← Dependencies
├── vite.config.js             ← Vite config
├── tailwind.config.js         ← Tailwind config
├── postcss.config.js          ← PostCSS config
├── wrangler.toml              ← Cloudflare config
├── .gitignore                 ← Git ignore
└── dist/                      ← Build output
```

---

## 🚀 Deploy Command

```bash
# Build + Deploy in one command
npm run deploy
```

---

## 💡 Tips

- Use GitHub for easy auto-deploys on push
- Wrangler for quick testing
- Enable Cloudflare caching for better performance
- Monitor Analytics dashboard

---

## 🎉 Done!

Your Casadio landing page is now live on Cloudflare Pages!

**Share your URL:** `https://casadio-landing.pages.dev`

---

**Questions?** Check `CLOUDFLARE_DEPLOYMENT.md` for detailed guide
