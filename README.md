# CPU Scheduling Simulator — website

**Live site:** https://cpu-scheduling-simulator-plum.vercel.app

The download and product website for
[**CPU Scheduling Simulator**](https://github.com/alpha-virgo-18/cpu-scheduling-simulator), a
free, open-source Windows desktop app for learning CPU scheduling. Built with React
(JavaScript, no TypeScript) and Vite, deployed on Vercel.

- 11 pages: Home, Features, Download, Guide, FAQ, Changelog, Developer, Privacy, Security,
  License and a 404 page
- One-click download from the app's GitHub release, with OS detection, a SHA-256 box with a
  copy button and a "your download has started" panel
- Light and dark themes (follow the system, with a toggle), responsive from 360 px
- Accessible: semantic landmarks, skip link, keyboard-operable accordion, menu and lightbox,
  visible focus, WCAG AA contrast
- No cookies, analytics or third-party requests; strict Content-Security-Policy (`'self'` only)
- Per-page titles, descriptions, canonical URLs, Open Graph tags and JSON-LD
  (`SoftwareApplication`)

The installer is **not** part of this site: the Download button links to the release asset in
the app repository (`src/data/site.js` → `downloadUrl()`).

## Commands

| Command           | What it does                                                                                                                |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `npm install`     | install the dependencies (Node.js 22 or newer)                                                                              |
| `npm run dev`     | development server at http://localhost:5173                                                                                 |
| `npm run build`   | production build in `dist/` + per-page HTML metadata and `404.html` (`scripts/prerender-meta.mjs`)                          |
| `npm run preview` | serve `dist/` at http://127.0.0.1:4173 with the same security headers as Vercel                                             |
| `npm run lint`    | ESLint, fails on any warning                                                                                                |
| `npm run format`  | Prettier                                                                                                                    |
| `npm run test`    | Vitest unit tests (`tests/`)                                                                                                |
| `npm run e2e`     | Playwright end-to-end tests (`e2e/`) with the installed Google Chrome; also writes review screenshots to `e2e/screenshots/` |
| `npm run images`  | screenshots → WebP + PNG at 1x/2x in `public/screenshots/`, plus favicon, touch icon and `og-image.png`                     |

## Updating content

Everything factual lives in **`src/data/site.js`**: release (version, date, size, SHA-256),
repositories, requirements, features, FAQ, changelog, developer, links and page metadata.

**A new app release:**

1. In the app repository, build the installer and publish it with its `.sha256` file as a
   GitHub release `v<version>`.
2. Here, add the release at the top of `releases` and `changelog` in `site.js`, and update
   `lastmod` in `public/sitemap.xml`.
3. `npm run lint && npm test && npm run build`, then deploy.

**The site URL** is `site.url` in `site.js`. The build writes it into every page's HTML;
`public/robots.txt` and `public/sitemap.xml` must use the same URL (the build checks this).

## Screenshots and the user manual

The screenshots are real captures of the desktop app, made with a demo account
("Demo Student", demo@example.com) and the built-in sample data. The scripts expect the app
repository next to this one (`..\CPU_Scheduling_Simulator`, with its virtual environment);
set `CPU_SIM_APP_DIR` to use another folder.

```bat
..\CPU_Scheduling_Simulator\venv\Scripts\python.exe scripts\capture_app_screenshots.py
npm run images
..\CPU_Scheduling_Simulator\venv\Scripts\python.exe scripts\build_manual_copy.py
```

The last command rebuilds `public/docs/User_Manual.pdf` with the app's own manual builder and
the same demo account. Both scripts only read the app's code; they never change it.

## Structure

```
index.html  vite.config.js  vercel.json  eslint.config.js  playwright.config.js  .prettierrc
public/        favicon.svg, og-image.png, robots.txt, sitemap.xml, theme-init.js,
               docs/User_Manual.pdf, screenshots/
scripts/       optimize-images.mjs, prerender-meta.mjs, capture_app_screenshots.py,
               build_manual_copy.py
src/
  main.jsx  App.jsx  routes.jsx
  data/        site.js (single source of truth), license.js, developer-profile.js
  lib/         theme, download state, platform detection, icon registry
  assets/      brand/ (the app's logo files), logos/ (technology and social logos)
  components/  Navbar Footer DownloadButton DownloadStarted ChecksumBox CopyButton
               InstallSteps FeatureCard Screenshot ScreenshotGallery Accordion ThemeToggle
               Section PageHeader Notice Brand TechLogo Seo ScrollToTop
  pages/       Home Features Download Guide Faq Changelog Developer Privacy Security
               License NotFound
  styles/      tokens.css (design tokens), global.css; CSS Modules next to components
tests/         Vitest
e2e/           Playwright
```

## Design

- Colours from the desktop app's own palettes: accent `#257de0`, ink `#14213d`, page
  `#f4f6f9`, white cards; the dark theme uses the app's dark palette.
- System fonts only (Segoe UI on Windows); no web fonts.
- The app's real logo (`src/assets/brand/`, copied from the app's `assets/` folder).
- Technology and social logos are the official marks from the MIT-licensed
  [devicon](https://devicon.dev) set; the trademarks belong to their owners.

## Deployment (Vercel)

`vercel.json` sets the framework (Vite), clean URLs, long caching for hashed assets and the
security headers (Content-Security-Policy, `X-Frame-Options: DENY`, `nosniff`,
`Referrer-Policy`, `Permissions-Policy`, HSTS). This repository is connected to the Vercel
project: every push to `main` deploys to production, and other branches get preview URLs.
A manual deploy is still possible with `npx vercel --prod`.

## Licence

MIT, © 2026 Huzaifa Ali — see [LICENSE](LICENSE). The desktop app has its own repository and
licence: https://github.com/alpha-virgo-18/cpu-scheduling-simulator
