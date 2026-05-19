# 🚀 Casadio Landing Page - Cloudflare Pages Deployment

## 📋 Deployment Guide

### **Option 1: Deploy React App (Recommended)**

---

## Step 1: Chuẩn Bị Project

```bash
# 1. Tạo Vite project
npm create vite@latest casadio-landing -- --template react

# 2. Vào project
cd casadio-landing

# 3. Cài dependencies
npm install

# 4. Cài Lucide icons
npm install lucide-react
```

---

## Step 2: Copy Component

Tạo file `src/CasadioLanding.jsx` và copy toàn bộ code từ:
```
/mnt/user-data/outputs/casadio-landing-updated.jsx
```

---

## Step 3: Update `src/App.jsx`

```javascript
import CasadioLanding from './CasadioLanding'

function App() {
  return <CasadioLanding />
}

export default App
```

---

## Step 4: Build cho Cloudflare

```bash
npm run build
```

Output sẽ trong folder `dist/`

---

## Step 5: Deploy lên Cloudflare Pages

### **Method A: GitHub Integration (Recommended)**

1. Push project lên GitHub:
```bash
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/casadio-landing.git
git push -u origin main
```

2. Vào https://dash.cloudflare.com
3. Chọn **Pages**
4. Click **Create a project** → **Connect to Git**
5. Select GitHub repository
6. Build settings:
   - **Framework preset:** Vite
   - **Build command:** `npm run build`
   - **Build output directory:** `dist`
   - **Root directory:** `/` (nếu project ở root)
7. Click **Save and Deploy**

### **Method B: Direct Upload (Wrangler CLI)**

```bash
# 1. Install Wrangler
npm install -g wrangler

# 2. Login to Cloudflare
wrangler login

# 3. Deploy
wrangler pages deploy dist
```

### **Method C: Drag & Drop**

1. Build locally: `npm run build`
2. Vào https://dash.cloudflare.com → Pages
3. **Create a project** → **Direct upload**
4. Drag & drop folder `dist/`
5. Click **Deploy**

---

## 📁 Project Structure

```
casadio-landing/
├── src/
│   ├── CasadioLanding.jsx    (Landing page component)
│   ├── App.jsx               (Main app)
│   ├── main.jsx              (Entry point)
│   └── index.css             (Global styles)
├── public/                   (Static assets)
├── package.json              (Dependencies)
├── vite.config.js            (Vite config)
├── index.html                (HTML template)
└── dist/                     (Built files - generated)
```

---

## 📄 File Cần Chuẩn Bị

### **1. `package.json`**

```json
{
  "name": "casadio-landing",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "lucide-react": "^0.263.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.0.0",
    "vite": "^4.3.0"
  }
}
```

### **2. `vite.config.js`**

```javascript
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    sourcemap: false,
    minify: 'terser'
  }
})
```

### **3. `index.html`**

```html
<!doctype html>
<html lang="vi">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Casadio - Máy Pha Espresso Chuyên Nghiệp</title>
    <meta name="description" content="Máy pha espresso Casadio với công nghệ Italy tiên tiến. Nettuno & Undici - lựa chọn tin cậy của các chuyên gia.">
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

### **4. `src/main.jsx`**

```javascript
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './index.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)
```

### **5. `src/index.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', 'Roboto', 'Oxygen',
    'Ubuntu', 'Cantarell', 'Fira Sans', 'Droid Sans',
    'Helvetica Neue',
    sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

html {
  scroll-behavior: smooth;
}
```

---

## 🌐 Cloudflare Pages Domain

Sau deploy, bạn sẽ có URL:
```
https://casadio-landing.pages.dev
```

Hoặc liên kết custom domain:
1. Vào **Cloudflare Pages**
2. Project > **Custom domains**
3. Add custom domain (e.g., `casadio.example.com`)

---

## ⚙️ Cấu Hình Thêm (Optional)

### **`wrangler.toml`** (nếu dùng Wrangler)

```toml
name = "casadio-landing"
main = "src/main.jsx"
compatibility_date = "2024-01-01"

[env.production]
name = "casadio-landing-prod"

[build]
command = "npm run build"
cwd = "./"
watch_paths = ["src/**/*.jsx"]

[env.production.build]
command = "npm run build"
cwd = "./"
```

### **`_routes.json`** (nếu có routing)

```json
{
  "version": 1,
  "include": ["/"],
  "exclude": [
    "/api/*",
    "/*.json",
    "/*.txt"
  ]
}
```

---

## 🔍 Kiểm Tra Sau Deploy

1. ✅ Landing page load đầy đủ
2. ✅ Hình ảnh hiển thị sạch
3. ✅ Responsive trên mobile
4. ✅ Form liên hệ hoạt động
5. ✅ Floating contact bar visible
6. ✅ Scroll smooth
7. ✅ Menu navigation work
8. ✅ Formspree submissions arrive

---

## 🚨 Troubleshooting

### **Issue: Build fails**
```bash
# Clear node_modules and reinstall
rm -rf node_modules
npm install
npm run build
```

### **Issue: Images not showing**
- Đảm bảo base64 images được embed vào JSX
- Check browser DevTools > Network tab

### **Issue: Form not submitting**
- Kiểm tra Formspree ID: `xzdwzjoe`
- Check browser console cho errors
- Ensure CORS headers are correct

### **Issue: Tailwind not working**
- Make sure Tailwind CSS được cài: `npm install -D tailwindcss postcss autoprefixer`
- Run `npx tailwindcss init`

---

## 📦 Environment Variables (nếu cần)

Tạo `.env` file:
```
VITE_FORMSPREE_ID=xzdwzjoe
VITE_API_URL=https://formspree.io/f/xzdwzjoe
```

Dùng trong component:
```javascript
const formspreeUrl = import.meta.env.VITE_API_URL
```

---

## 📊 Performance Optimization

### **Build Output Size**
- Component với images: ~657KB (acceptable)
- Gzipped: ~200KB (excellent)

### **Cloudflare caching**
- Static assets: Cache 30 days
- HTML: Cache 10 minutes (to get fresh content)

---

## 🔐 Security

✅ Form data encrypted by Formspree
✅ No sensitive data in code
✅ Images embedded (no external requests)
✅ HTTPS by default on Cloudflare

---

## 🎉 Deployment Complete!

After deployment:
1. Test tất cả features
2. Submit form test → Check Formspree dashboard
3. Monitor Cloudflare Analytics
4. Share URL: `https://casadio-landing.pages.dev`

---

## 📱 Responsive Testing

Test trên các devices:
- ✅ Mobile (375px)
- ✅ Tablet (768px)
- ✅ Desktop (1024px+)

Dùng Chrome DevTools: `F12` → Toggle device toolbar

---

**Ready to deploy!** 🚀
