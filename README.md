# Sai Geethika – Portfolio

Personal portfolio website for **Sai Geethika A**, Data Engineer / Data Scientist.

Live at: **[geethikaportfolio.com](https://geethikaportfolio.com)**

---

## 🚀 Deploying to GitHub Pages + Custom Domain

### Step 1 – Create the GitHub Repository

1. Go to [github.com](https://github.com) → **New repository**
2. Name it exactly: `portfolio` (or any name you prefer)
3. Set it to **Public**
4. Click **Create repository**

### Step 2 – Upload the Files

Upload these 3 files to the root of your repository:
- `index.html`
- `style.css`
- `script.js`

You can drag-and-drop them in the GitHub web UI, or use Git:

```bash
git init
git add .
git commit -m "Initial portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

### Step 3 – Enable GitHub Pages

1. In your repo, go to **Settings → Pages**
2. Under **Source**, select `Deploy from a branch`
3. Branch: `main` / folder: `/ (root)` → click **Save**
4. GitHub will give you a URL like: `https://yourusername.github.io/portfolio`

### Step 4 – Connect Your Custom Domain (geethikaportfolio.com)

#### In GitHub:
1. Still in **Settings → Pages**, under **Custom domain**
2. Type: `geethikaportfolio.com` → click **Save**
3. This creates a `CNAME` file in your repo automatically

#### In Your Domain Registrar (GoDaddy / Namecheap / Google Domains etc.):
Add these **A Records** pointing to GitHub's servers:

| Type | Host | Value |
|------|------|-------|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | yourusername.github.io |

> DNS changes can take up to 24–48 hours to propagate.

#### Enable HTTPS:
Once the domain is verified in GitHub Pages, check **Enforce HTTPS** for a secure connection.

---

## 📁 File Structure

```
portfolio/
├── index.html     # Main HTML (all sections)
├── style.css      # All styles (dark theme, animations)
├── script.js      # Scroll animations, navbar, mobile menu
└── README.md      # This file
```

---

## ✏️ Customizing

| What to change | Where |
|---|---|
| LinkedIn URL | `index.html` → contact section `href` |
| Profile photo (optional) | Add `<img>` tag in hero or about section |
| Add more projects | Duplicate `.project-feature` block in `index.html` |
| Colors | `style.css` → `:root` variables |
| Font | `style.css` → `--font-head`, `--font-body`, `--font-mono` |

---

## 🎨 Design

- **Theme**: Dark / tech — deep charcoal backgrounds with electric green accents
- **Fonts**: Syne (headings) · Instrument Sans (body) · JetBrains Mono (labels/code)
- **Animations**: Scroll-triggered reveal, staggered skill cards, pulsing availability badge
- **Fully responsive**: Mobile menu with hamburger toggle
