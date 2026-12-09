# portfolio

Scrapbook-style personal portfolio of Anshika Sharma: one static `index.html` (no build step), deployed on Vercel at https://ansy-portfolio.vercel.app with Vercel Web Analytics.

[![Live site](https://img.shields.io/badge/live-ansy--portfolio.vercel.app-d48aa0?style=flat)](https://ansy-portfolio.vercel.app)
![HTML](https://img.shields.io/badge/HTML%2BCSS%2BJS-one%20file-e34f26?logo=html5&logoColor=white)
![Build](https://img.shields.io/badge/build%20step-none-success)
![Frameworks](https://img.shields.io/badge/frameworks-0-success)
![Hosted on Vercel](https://img.shields.io/badge/hosted%20on-Vercel-000?logo=vercel)
[![Stars](https://img.shields.io/github/stars/anshika-sharma-ya/portfolio?style=flat)](https://github.com/anshika-sharma-ya/portfolio/stargazers)

## Preview

**Visit it live: [ansy-portfolio.vercel.app](https://ansy-portfolio.vercel.app)**

[![The desk: a pinned ID card, polaroids and sticky notes](docs/screenshots/hero.jpg)](https://ansy-portfolio.vercel.app)

| Selected work, with live previews of the real sites | Experience on ruled notebook paper |
| --- | --- |
| ![Selected work section](docs/screenshots/work.jpg) | ![Experience and school section](docs/screenshots/experience.jpg) |

<p align="center">
  <img src="docs/screenshots/mobile.jpg" alt="The desk on a phone" width="260">
  &nbsp;&nbsp;
  <img src="docs/screenshots/mobile-experience.jpg" alt="Experience section on a phone" width="260">
</p>

## At a glance

| | |
| --- | --- |
| Files | 1 page (`index.html`, about 68 KB) + 3 images + a résumé PDF |
| Dependencies | 0 npm packages, 0 frameworks, 0 build tools. Only Google Fonts and Vercel Analytics are loaded |
| Sections | About, Work, Experience, Research, Skills, Contact |
| Live previews | Whimsi and GuideHub are embedded as real, scrollable sites (lazy-loaded) |
| Interactions | Drag the papers around the desk, double-click to stick a star |
| Accessibility | `prefers-reduced-motion` respected in 3 places, ARIA labels, decorative art hidden from screen readers |

## How it is built, and why

| | Common portfolio template | This portfolio |
| --- | --- | --- |
| Stack | React / Next.js starter, build pipeline, node_modules | One hand-written HTML file. Open it in a browser and it works |
| Look | Hero + cards grid shared by thousands of sites | A desk scrapbook: ID card, polaroids, ticket stub, sticky notes, notebook paper |
| Project demos | Static thumbnails | Live, scrollable previews of the deployed apps, lazy-loaded so they don't slow the first paint |
| Motion | Always on | Off for anyone with "reduce motion" set; heavier effects only on wide screens |
| Deploy | Build, then upload output | Push to `main`; Vercel serves the file as is |

## Run it locally

```bash
git clone https://github.com/anshika-sharma-ya/portfolio
cd portfolio
python3 -m http.server 8000   # or any static server; then open http://localhost:8000
```

## Files

```
index.html          the whole site: markup, styles and scripts
img/                preview images for Whimsi, GuideHub and Divagram
Anshika_Sharma.pdf  résumé
docs/screenshots/   README images
```
