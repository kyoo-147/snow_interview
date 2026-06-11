# 🚀 Deployment Guide - Rive Animation Player

## 📦 Cấu Trúc Dự Án

```
page_interview/
├── index.html                      # Main page
├── package.json                    # Dependencies & scripts
├── vite.config.js                  # Vite build config
├── vercel.json                     # Vercel deployment config
├── netlify.toml                    # Netlify deployment config
├── .gitignore                      # Git ignore rules
├── README.md                       # Usage guide
├── DEPLOY.md                       # This file
└── 22111-41439-the-sound-of-coqui.riv  # Animation
```

---

## 🔧 Setup Cục Bộ (Local Development)

### 1. Install Dependencies
```bash
cd /d/work/snow/page_interview
npm install
```

### 2. Run Development Server
```bash
npm run dev
```
- Sẽ tự mở browser tại `http://localhost:5173`
- Auto-reload khi có thay đổi

### 3. Build for Production
```bash
npm run build
```
- Output sẽ ở thư mục `dist/`
- Ready to deploy!

---

## 🌐 Deploy Lên Internet

### Option 1: Vercel (Recommended ⭐)

```bash
# 1. Install Vercel CLI
npm install -g vercel

# 2. Deploy
cd /d/work/snow/page_interview
vercel
```

Hoặc:
1. Push code lên GitHub
2. Vào https://vercel.com
3. Import project từ GitHub
4. Auto-deploy trên mỗi commit!

**URL sẽ như:** https://your-project.vercel.app

### Option 2: Netlify

```bash
# 1. Install Netlify CLI
npm install -g netlify-cli

# 2. Deploy
cd /d/work/snow/page_interview
netlify deploy
```

Hoặc:
1. Push code lên GitHub
2. Vào https://app.netlify.com
3. Connect GitHub repo
4. Auto-deploy!

**URL sẽ như:** https://your-project.netlify.app

### Option 3: GitHub Pages

```bash
# 1. Create GitHub repo
# 2. Push code to GitHub
# 3. Enable GitHub Pages in Settings
# 4. Select "Deploy from a branch" or "GitHub Actions"
```

**URL sẽ như:** https://your-username.github.io/page_interview

### Option 4: Railway / Heroku / AWS / Google Cloud

Tất cả đều hỗ trợ static sites hoặc Node.js servers

---

## 📋 Production Build Checklist

```bash
# 1. Build locally and test
npm run build
npm run preview

# 2. Commit changes
git add .
git commit -m "Deploy: Rive animation player"

# 3. Push to GitHub
git push origin main

# 4. Deploy
# Vercel/Netlify sẽ auto-deploy từ GitHub!
```

---

## 📝 Environment Setup

Nếu bạn có multiple .riv files:

1. Thêm file .riv vào thư mục
2. Tạo `config.json`:
```json
{
  "animations": [
    {
      "name": "The Sound of Coqui",
      "file": "22111-41439-the-sound-of-coqui.riv"
    }
  ]
}
```

---

## 🔐 Production Tips

- ✅ Compress .riv files (use Rive's export options)
- ✅ Cache static assets
- ✅ Use CDN for Rive library
- ✅ Add analytics (Google Analytics, Vercel Analytics)
- ✅ Monitor performance

---

## 🆘 Troubleshooting

**Problem: Animation không tải**
- Kiểm tra file path đúng không
- Check CORS settings
- Xem browser console cho errors

**Problem: Slow loading**
- Optimize .riv file size
- Use gzip compression
- Cache in browser

**Problem: Buttons không respond**
- Check Rive library loaded
- Check console errors
- Verify Rive version compatibility

---

## 📚 Resources

- Rive Docs: https://help.rive.app
- Vercel Docs: https://vercel.com/docs
- Netlify Docs: https://docs.netlify.com
- Vite Docs: https://vitejs.dev

---

**Happy Deploying! 🎉**
