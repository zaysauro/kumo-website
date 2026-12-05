<div align="center">

# ☁️ Kumo: Website

### The home of Kumo, a Brazilian software studio building sites, CRM, POS and restaurant management.

[![Live](https://img.shields.io/badge/▶_Visit-sistemakumo.com.br-16A34A?style=for-the-badge)](https://www.sistemakumo.com.br)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](styles.css)
[![JavaScript](https://img.shields.io/badge/Vanilla_JS-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](script.js)
[![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel)](vercel.json)
[![Neon](https://img.shields.io/badge/Neon-Serverless_Postgres-00E599?style=flat-square)](api/ranking.js)

</div>

---

## 🧰 Products showcased

| Product | What it is |
|---|---|
| **Kumo CRM** | Leads, customer service, team and sales pipeline in one place → [crm.sistemakumo.com.br](https://crm.sistemakumo.com.br) |
| **Meu Caixa** | POS, stock and cash flow for retail → [meucaixa.sistemakumo.com.br](https://meucaixa.sistemakumo.com.br) |
| **MeuPedido** | Restaurant POS and operations → [meupedido.sistemakumo.com.br](https://meupedido.sistemakumo.com.br) ([source](https://github.com/zaysauro/MeuPedido)) |
| **MeuSebo** | Catalog, stock and sales for used-book stores, with ISBN lookup *(coming soon)* |
| **Kumo Pixel Studio** | Pixel art editor and image-to-ASCII converter in the browser → [pixel.sistemakumo.com.br](https://pixel.sistemakumo.com.br) |

Plus a projects gallery, custom software services, and a page for professional websites.

## 🕹️ Bonus: a mini arcade with a real leaderboard

The site hides a collection of small browser games (`beat.html`, `echo.html`, `orbita.html`, `trinta.html`, `balanco.html`, and more) with a global top-10 ranking powered by a serverless function (`api/ranking.js`) on Neon Postgres. It includes anti-cheat basics: one-time game sessions, minimum play time and score bounds.

## 🧱 Structure

No build step, no framework, just fast static pages.

- `index.html`, `home.css`, `home.js`: homepage
- `styles.css`, `kumo.css`, `institutional-theme.css`: visual identity and responsiveness
- `script.js`: navigation, animations and client area. Product URLs are centralized in the `PRODUCT_URLS` object
- `projetos.html`, `sites.html`, `jogos.html`: projects, websites and games pages
- `api/ranking.js`: arcade leaderboard (Vercel serverless + Neon)
- `privacidade.html`, `termos.html`: privacy policy and terms

## 🚀 Run locally

```bash
npx serve .        # or: python3 -m http.server 8000
```

The leaderboard needs `ARCADE_DATABASE_URL` set (on Vercel or locally with `vercel dev`).

<div align="center">

**Need software that fits how you actually work? [Let's talk](https://www.sistemakumo.com.br/#contato).**

</div>
