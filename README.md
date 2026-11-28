# Vercel deployment bundle

This folder is a clean, standalone **Next.js 16** version of the portfolio. It contains only the files Vercel needs to install, build, and serve the site.

## What is in here

```
app/
  layout.tsx                 root layout + metadata
  page.tsx                   home page
  globals.css                all styles
  projects/[slug]/page.tsx   project detail pages (pre-rendered)
components/
  site-header.tsx
  site-footer.tsx
lib/
  projects.ts                project content and GitHub URL
public/
  portrait.jpeg
  Akhnas-Furqan-Resume.pdf
  favicon.svg
  symbols.ttf
package.json                 next / react / react-dom only
package-lock.json            locked dependency tree
next.config.ts               security headers, compression
tsconfig.json
.gitignore
```

The original package built to a **Cloudflare Worker via Vinext**, which Vercel cannot run. The site itself had no server actions, database, auth, or API routes, so this bundle uses the standard `next build` pipeline. All pages are static or statically generated at build time.

## Local check (optional)

```bash
npm ci
npm run dev        # http://localhost:3000
npm run build      # production build
npm start          # serve the production build
```

## Deploy with the Vercel dashboard (recommended)

1. Create a new GitHub repository, for example `akhnas-furqan-portfolio`.
2. Upload **the contents of this folder** to the repository root (not the folder itself, and not the original Vinext project).
3. Go to <https://vercel.com/new> and sign in with GitHub.
4. Import the repository.
5. Vercel should auto-detect **Next.js**. Confirm:
   - Framework Preset: **Next.js**
   - Root Directory: `./`
   - Build Command: `next build` (default)
   - Output Directory: `.next` (default)
   - Install Command: `npm ci` (default)
   - Node.js Version: **22.x** (Project Settings → General)
6. Leave environment variables empty. None are required.
7. Click **Deploy**. The first build takes about one minute.
8. Open the generated `*.vercel.app` URL and test:
   - `/`
   - `/projects/newsroom`
   - résumé download and portrait
9. Add your domain under **Project → Settings → Domains**.

Every push to the default branch triggers a new production deployment; other branches get preview URLs.

## Deploy with the Vercel CLI

```bash
npm i -g vercel
cd vercel-deploy
vercel login
vercel          # first run: links the project and creates a preview deployment
vercel --prod   # production deployment
```

## Notes

- Do **not** commit `node_modules` or `.next`; both are ignored.
- Do **not** upload the original `dist/` folder. It is a Cloudflare Worker build and is not used by Vercel.
- Google Fonts are loaded from `fonts.googleapis.com` at runtime; the CSS declares system fallbacks.
- The contact buttons are `mailto:` links. There is no form backend.
- To edit content, change `app/page.tsx`, `lib/projects.ts`, `app/globals.css`, or replace files in `public/`, then redeploy.
