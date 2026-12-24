# Turkmenwersiya Portfolio

**Solutions for Turkmenistan. Built in Turkmen.**

Official portfolio website for **Turkmenwersiya** — Founded by **Abdyrahman Döwletgulyýew** (Mobile Developer, AI Engineer & Data Engineer based in Ashgabat, Turkmenistan).

Live site: [turkmenwersiya.tech](https://turkmenwersiya.tech)
Repository: [github.com/turkmenwersiya/turkmenwersiya-portfolio](https://github.com/turkmenwersiya/turkmenwersiya-portfolio)

## About the Brand

Turkmenwersiya is a technology brand built around one simple idea: real problems deserve real solutions, and everyone deserves to use them in their own language.

- **Turkmen** is who we build for.
- **Wersiya** means "version." Our mission is to create the Turkmen version of the digital world.

## Featured Projects

- **[My Reels](https://turkmenwersiya.tech/work/my-reels)** — Offline, full-screen vertical Reels-style feed for your own phone videos (Flutter / Android). [GitHub](https://github.com/Abdyrahmandeveloper/My_reels)
- **[Demiryol Habardar](https://turkmenwersiya.tech/work/demiryol)** — Railway ticket availability monitor & alarm for Turkmenistan Railways (Flutter / Android). [GitHub](https://github.com/Abdyrahmandeveloper/Habardar)
- **[Gazojak Namaz Wagty](https://turkmenwersiya.tech/work/gazojak)** — Offline prayer times for Gazojak, Lebap only, confirmed by the city's imam. Reminders, Qibla compass, Tasbih counter and 43 Turkmen Q&A (Flutter / Android). [GitHub](https://github.com/Abdyrahmanp/gazojak_namaz_wagty)
- **Talyp Býudjeti** — Budgeting app for students (in development).

## Links

- Website: [turkmenwersiya.tech](https://turkmenwersiya.tech)
- About: [turkmenwersiya.tech/about](https://turkmenwersiya.tech/about)
- GitHub: [github.com/turkmenwersiya](https://github.com/turkmenwersiya)
- LinkedIn: [linkedin.com/in/turkmenwersiya](https://www.linkedin.com/in/turkmenwersiya)
- Instagram: [@turkmenwersiya](https://www.instagram.com/turkmenwersiya/)
- Email: support@turkmenwersiya.tech

## Development

This repository ships the built static site deployed to Cloudflare Pages.

### Local preview
```sh
npx wrangler pages dev .
```
Opens the site at http://localhost:8788 with the same routing as production.

### Deploy
```sh
npx wrangler pages deploy . --project-name turkmenwersiya-portfolio
```
Cloudflare Pages also deploys on every push to `main`.

### Security headers / PWA
- `_headers` defines CSP, HSTS, caching and security headers for Cloudflare Pages.
- `manifest.json` + `sw.js` provide installability and an offline fallback.

### Roadmap (source-level)
- Move source into `src/` with Vite + React + TypeScript.
- Route-based code splitting (target < 200 KB initial JS).
- Image pipeline (webp/avif, lazy loading, dimensions).
- CI: lint, typecheck, build on pull request.
- Move `downloads/*.apk` to GitHub Releases.
