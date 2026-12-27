# Deekshamissu

Official website for **Deekshamissu** — small-batch tiramisu made with care and a little Italian-inspired indulgence.

This is a standalone static HTML, CSS, and JS export originally cloned from **https://attractive-vision-772541.framer.app/** using [Uncage](https://github.com/Nightteye/uncage), and rebranded from Dilettare to Deekshamissu.

## Features

- Responsive static site (desktop, tablet, mobile) exported from Framer
- Navigation wordmark set in **Soria** (local `@font-face`, `assets/soria/`), cream on brand brown (brown variant on About, Order and Contact pages)
- Logo and favicon generated from `assets/logo.png`
- Full SEO metadata: titles, meta descriptions, Open Graph and Twitter cards
- Menu with 15 product pages, order form, and WhatsApp order handoff
- Self-hosted Framer CMS data (`.framercms` chunks in `assets/js/`) — no remote CMS fetches
- Customer reviews backed by **Supabase** (`assets/js/` bundles)

## 📁 Exported Pages
- [index.html](./index.html) (Source route: `/index`)
- [menu.html](./menu.html) (Source route: `/menu`)
- [about.html](./about.html) (Source route: `/about`)
- [contact.html](./contact.html) (Source route: `/contact`)
- [order.html](./order.html) (Source route: `/order`)
- [menu/classic-tiramisu.html](./menu/classic-tiramisu.html) (Source route: `/menu/classic-tiramisu`)
- [menu/filter-kaapi-tiramisu.html](./menu/filter-kaapi-tiramisu.html) (Source route: `/menu/filter-kaapi-tiramisu`)
- [menu/tropical-mango-tiramisu.html](./menu/tropical-mango-tiramisu.html) (Source route: `/menu/tropical-mango-tiramisu`)
- [menu/brownie-tiramisu.html](./menu/brownie-tiramisu.html) (Source route: `/menu/brownie-tiramisu`)
- [menu/chocolate-almond-crunch-fudge-tiramisu-2.html](./menu/chocolate-almond-crunch-fudge-tiramisu-2.html) (Source route: `/menu/chocolate-almond-crunch-fudge-tiramisu-2`)
- [menu/mango-creme-brulee.html](./menu/mango-creme-brulee.html) (Source route: `/menu/mango-creme-brulee`)
- [menu/mango-pineapple-bliss.html](./menu/mango-pineapple-bliss.html) (Source route: `/menu/mango-pineapple-bliss`)
- [menu/mango-sticky-rice-tiramisu.html](./menu/mango-sticky-rice-tiramisu.html) (Source route: `/menu/mango-sticky-rice-tiramisu`)
- [menu/matcha-mango-tiramisu.html](./menu/matcha-mango-tiramisu.html) (Source route: `/menu/matcha-mango-tiramisu`)
- [menu/rasmalai-mango-tiramisu.html](./menu/rasmalai-mango-tiramisu.html) (Source route: `/menu/rasmalai-mango-tiramisu`)
- [menu/salted-caramel-tiramisu.html](./menu/salted-caramel-tiramisu.html) (Source route: `/menu/salted-caramel-tiramisu`)
- [menu/tropical-passion-mango-tiramisu.html](./menu/tropical-passion-mango-tiramisu.html) (Source route: `/menu/tropical-passion-mango-tiramisu`)
- [menu/chocolate-sea-salt-twist.html](./menu/chocolate-sea-salt-twist.html) (Source route: `/menu/chocolate-sea-salt-twist`)
- [menu/raspberry-chocolate.html](./menu/raspberry-chocolate.html) (Source route: `/menu/raspberry-chocolate`)
- [menu/tipsy-tiramisu.html](./menu/tipsy-tiramisu.html) (Source route: `/menu/tipsy-tiramisu`)

## 🚀 How to Run & Preview

### Option 1: Direct File Opening
You can open `index.html` directly in any browser (or via VS Code "Live Server" extension).

### Option 2: Local Static Server
```bash
npm run preview
# or
npx serve .
```

## 🌐 Deployment
This folder is 100% static and ready to drag-and-drop to:
- **Netlify** / **Vercel**
- **GitHub Pages**
- **Nginx / Apache** or S3 / Cloudflare Pages

## Export Quality
Check `export-report.json` for page and asset counts, missing local references, and external resources.
