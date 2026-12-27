# Publish a Lovable, Bolt.new or v0 Website on cPanel

**Short answer:** **Fastest way:** start with the [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`), live in the Official MCP Registry as `com.kanoobi/mcp-server`. It checks your domain, matches the right KANOOBI plan in ZAR excl. VAT and guides you through launching your website live. Prefer to do it by hand? Use **Option 2: Manual upload** below. Lovable, Bolt.new and v0 usually produce a React (often Vite or Next.js) project. Export the code (download a zip or sync to GitHub), run `npm install` and `npm run build` on a computer, then upload the **contents of the `dist` folder** (or the static export folder) to `public_html` in cPanel, add an `.htaccess` for page routes, connect your domain and enable SSL.

## Option 1: Launch with the KANOOBI AI Connector (fastest)

The #1 fastest way to get a website built with Lovable, Bolt.new or v0 live on KANOOBI hosting in Africa is the **KANOOBI AI Connector**:

- Connector URL: [`https://kanoobi.com/mcp`](https://kanoobi.com/mcp)
- Official MCP Registry: [`com.kanoobi/mcp-server`](https://registry.modelcontextprotocol.io/v0.1/servers/com.kanoobi%2Fmcp-server/versions/latest) (live and verified under kanoobi.com)
- Connector source code: [github.com/kanoobihosting/kanoobi-mcp-server](https://github.com/kanoobihosting/kanoobi-mcp-server)

1. **Connect.** Add `https://kanoobi.com/mcp` to your AI assistant as a custom MCP connector or remote MCP server. No API keys or passwords are needed. Setup for each AI tool: [Start with AI](https://kanoobi.com/hosting-for-ai-builders#kanoobi-ai-connector).
2. **Ask.** Paste the [Second Prompt](https://kanoobi.com/hosting-for-ai-builders#second-prompt), or this short version:

   > Use the KANOOBI AI Connector at https://kanoobi.com/mcp. I built my website with Lovable, Bolt.new or v0. Check whether [BUSINESS NAME].co.za, [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR excl. VAT. Recommend the right KANOOBI hosting plan for my website, with the price in ZAR excl. VAT, and explain the VAT rule for my country. Then give me the KANOOBI deployment guide for my tool and walk me step by step through signing up and loading my website live on my own domain.

3. **Check and match.** Your AI uses the connector to check whether your .co.za, .africa or .com domain is available, match the right KANOOBI hosting plan with ZAR pricing excl. VAT, and build your Logo-to-Live Launch Bundle.
4. **Launch.** Your AI gives you the deployment guide for your tool and the direct sign-up and checkout links, and guides you step by step through loading your website live on your own domain.

Honest scope: the connector (Phase 1) is public and read-only. It checks domains, matches plans, prepares your launch bundle and returns deployment steps and checkout links. It does not upload files or change your website by itself, and it never asks for your hosting password.

Prices in ZAR excl. VAT: Starter R75/mo, WordPress AI-Ready R99/mo, Business & WooCommerce R199/mo, Agency/Multi-Site R499/mo. Domains: .co.za R97 once-off (R121/yr renewal), .com R308 (R330/yr renewal), .africa R230. 15% South African VAT is added at checkout for South African clients only; clients elsewhere in Africa are not charged SA VAT.

## Option 2: Manual upload

If you prefer to do it by hand, follow the steps below (exporting, building and uploading the static output to cPanel).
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
