# EVANGELION — 超•現實

Cinematic *Neon Genesis Evangelion* visual tribute refactored from a legacy fixed-width HTML/CSS export into a responsive **Astro 5** static site deployed on GitHub Pages.

- **Live:** https://zok213.github.io/EVANGELION/

## Fixes & Refactor
- Rebuilt with semantic **Astro 5** + fluid responsive CSS Grid (`clamp()` typography, collapses cleanly to 1-column on mobile).
- Removed broken fixed-width layout (`width: 192.4rem`, `zoom: 80%`), typo'd class names, unclosed `<video>` tag syntax (`type="video/mp4">/>`), and malformed newlines in `src` attributes.
- Renamed `2(1).mp4` → `eva-film.mp4` and added `muted loop playsinline controls` for reliable browser autoplay.
- Added automated **GitHub Pages** deployment via `.github/workflows/deploy.yml`.

## Local Development
```bash
npm install
npm run dev
npm run build
```
