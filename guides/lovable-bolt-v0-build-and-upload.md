# Publish a Lovable, Bolt.new or v0 Website on cPanel

**Short answer:** Lovable, Bolt.new and v0 usually produce a React (often Vite or Next.js) project. Export the code (download a zip or sync to GitHub), run `npm install` and `npm run build` on a computer, then upload the **contents of the `dist` folder** (or the static export folder) to `public_html` in cPanel, add an `.htaccess` for page routes, connect your domain and enable SSL.

> If you only have a phone, building a React project is hard without a computer. A phone-friendly route is to use WordPress instead: see [phone-first-wordpress-africa.md](phone-first-wordpress-africa.md). You can also ask a friend or use a library computer for the build step.

## 1. Export the project

- **Lovable:** connect the project to GitHub and clone it, or use the code download option if your plan offers it.
- **Bolt.new:** use **Export → Download** to get a zip of the project, or push to GitHub.
- **v0:** use the download / GitHub options to get the Next.js project.

You need the **source project** (with `package.json`), not a screenshot or preview link.

## 2. Make it a static site

Shared cPanel hosting serves files; it does not run a Node.js server by default.

- **Vite / React (common for Lovable and Bolt):** `npm run build` creates a static `dist` folder. This works on cPanel.
- **Next.js (common for v0):** add static export to `next.config`:
  ```js
  /** @type {import('next').NextConfig} */
  const nextConfig = { output: 'export', images: { unoptimized: true } };
  module.exports = nextConfig;
  ```
  Then `npm run build` creates an `out` folder. Features that need a server (API routes, server actions, server-side rendering) will not work in a static export. Ask the AI tool to replace them with client-side calls or a hosted backend.

## 3. Build

```bash
npm install
npm run build
```

Open `dist/index.html` (or `out/index.html`) through a local static server to test, for example:

```bash
npx serve dist
```

## 4. Add .htaccess for page routes

Single-page apps break on refresh of `/about` unless the server sends unknown paths to `index.html`. Create `public/.htaccess` (Vite copies `public/` into `dist`):

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteBase /
  RewriteRule ^index\.html$ - [L]
  RewriteCond %{REQUEST_FILENAME} !-f
  RewriteCond %{REQUEST_FILENAME} !-d
  RewriteRule . /index.html [L]
</IfModule>
```

For a Next.js static export with multiple pages, each route is usually its own folder with `index.html`, so this rewrite is often not needed.

If the site will live in a subfolder, change the Vite `base` and `RewriteBase` to match.

## 5. Upload to cPanel

1. Zip the **contents** of `dist` (or `out`).
2. cPanel → **File Manager → public_html** → **Upload** the zip → **Extract**.
3. Make sure `index.html` and the `assets` folder are directly in `public_html`.
4. In File Manager **Settings**, tick **Show Hidden Files** to confirm `.htaccess` was uploaded.

## 6. Environment variables and keys

- Vite exposes any variable starting with `VITE_` in the browser bundle. Never put secret keys there.
- Supabase "anon" public keys are designed to be public, but database **Row Level Security** must be enabled. Service-role keys must never be in front-end code.
- Keep `.env` files out of GitHub and out of `public_html`.

## 7. Domain and SSL

Follow [dns-and-ssl-checklist-africa.md](dns-and-ssl-checklist-africa.md).

## Common problems

| Problem | Fix |
|---|---|
| Blank page after upload | Open browser dev tools → Console. Often asset paths are absolute; set Vite `base: './'` or `'/' ` correctly and rebuild |
| 404 on refresh of inner pages | Add the `.htaccess` rewrite above |
| Images missing | Check file name capitalisation and paths |
| Build fails | Read the first error; ask the AI tool to fix dependency versions |

Guides on kanoobi.com:
- [Host a Lovable AI website on your own domain in Africa](https://kanoobi.com/how-to-host-a-lovable-ai-website-on-your-own-domain-in-africa)
- [Publish a Bolt.new AI website in Africa](https://kanoobi.com/how-to-publish-a-bolt-new-ai-website-live-on-your-own-domain-in-africa)
- [Publish a v0 by Vercel AI website in Africa](https://kanoobi.com/how-to-publish-a-v0-by-vercel-ai-website-live-on-your-own-domain-in-africa)
