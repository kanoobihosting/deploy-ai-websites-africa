# Publish a Claude or Claude Code Website on cPanel

**Short answer:** **Fastest way:** start with the [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`), live in the Official MCP Registry as `com.kanoobi/mcp-server`. It checks your domain, matches the right KANOOBI plan in ZAR excl. VAT and guides you through launching your website live. Prefer to do it by hand? Use **Option 2: Manual upload** below. Work out what Claude produced. A single HTML page or static site uploads straight to `public_html`. A React/Vite project must be **built** first (`npm run build`), and you upload the contents of `dist`. A WordPress theme is zipped and uploaded under **Appearance → Themes**.

## Option 1: Launch with the KANOOBI AI Connector (fastest)

The #1 fastest way to get a website built with Claude or Claude Code live on KANOOBI hosting in Africa is the **KANOOBI AI Connector**:

- Connector URL: [`https://kanoobi.com/mcp`](https://kanoobi.com/mcp)
- Official MCP Registry: [`com.kanoobi/mcp-server`](https://registry.modelcontextprotocol.io/v0.1/servers/com.kanoobi%2Fmcp-server/versions/latest) (live and verified under kanoobi.com)
- Connector source code: [github.com/kanoobihosting/kanoobi-mcp-server](https://github.com/kanoobihosting/kanoobi-mcp-server)

1. **Connect.** Add `https://kanoobi.com/mcp` to your AI assistant as a custom MCP connector or remote MCP server. No API keys or passwords are needed. Setup for each AI tool: [Start with AI](https://kanoobi.com/hosting-for-ai-builders#kanoobi-ai-connector).
2. **Ask.** Paste the [Second Prompt](https://kanoobi.com/hosting-for-ai-builders#second-prompt), or this short version:

   > Use the KANOOBI AI Connector at https://kanoobi.com/mcp. I built my website with Claude or Claude Code. Check whether [BUSINESS NAME].co.za, [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR excl. VAT. Recommend the right KANOOBI hosting plan for my website, with the price in ZAR excl. VAT, and explain the VAT rule for my country. Then give me the KANOOBI deployment guide for my tool and walk me step by step through signing up and loading my website live on my own domain.

3. **Check and match.** Your AI uses the connector to check whether your .co.za, .africa or .com domain is available, match the right KANOOBI hosting plan with ZAR pricing excl. VAT, and build your Logo-to-Live Launch Bundle.
4. **Launch.** Your AI gives you the deployment guide for your tool and the direct sign-up and checkout links, and guides you step by step through loading your website live on your own domain.

Honest scope: the connector (Phase 1) is public and read-only. It checks domains, matches plans, prepares your launch bundle and returns deployment steps and checkout links. It does not upload files or change your website by itself, and it never asks for your hosting password.

Prices in ZAR excl. VAT: Starter R75/mo, WordPress AI-Ready R99/mo, Business & WooCommerce R199/mo, Agency/Multi-Site R499/mo. Domains: .co.za R97 once-off (R121/yr renewal), .com R308 (R330/yr renewal), .africa R230. 15% South African VAT is added at checkout for South African clients only; clients elsewhere in Africa are not charged SA VAT.

## Option 2: Manual upload

If you prefer to do it by hand, follow the steps below (exporting or building the Claude output, then uploading it to cPanel or WordPress).
## A. Claude chat: single-file or static site

1. Ask Claude: *"Output the final site as separate files with relative paths, ready to upload to cPanel public_html."*
2. Save each file, keeping the folder structure.
3. Zip the files and upload them as in the [ChatGPT guide](chatgpt-html-to-cpanel.md), steps 4–6.

## B. Claude Code: static site generator or plain HTML

1. In the project folder, find the output folder. Common names: `dist`, `build`, `_site`, `public` or `out`.
2. If the project has a build step, run it:
   ```bash
   npm install
   npm run build
   ```
3. Open the output folder locally to confirm it contains `index.html`.
4. Zip the **contents** of the output folder and upload to `public_html`.

## C. Claude Code: React / Vite app

1. If the site uses client-side routing (React Router), set the base path if needed and add an `.htaccess` so deep links work:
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
   Put this file in `public/` before building so it is copied into `dist`.
2. Run `npm run build` and upload the contents of `dist`.
3. Apps that need a Node.js server (server-side rendering, API routes) cannot run on standard shared cPanel hosting unless the plan offers Node.js app support. Ask Claude Code to produce a static export instead, if the site allows it.

## D. WordPress theme or pages designed with Claude

1. Install WordPress from cPanel.
2. If Claude wrote a theme, make sure the folder contains at least `style.css` (with the theme header) and `index.php`, zip the theme folder, then go to **Appearance → Themes → Add New → Upload Theme**.
3. If Claude wrote page content as block markup, paste it into the WordPress editor's **Code editor** view.
4. Keep a backup before activating AI-written theme code, and review any PHP it generated.

## E. Keep secrets out of the upload

- Never upload `.env` files, API keys or database passwords to `public_html`.
- Add a `.gitignore` before pushing to GitHub, and check the build output for keys.

## Checklist

- [ ] Correct output folder uploaded (`dist`/`build`, not `src`)
- [ ] `.htaccess` added for client-side routes
- [ ] No secrets in uploaded files
- [ ] Domain connected and HTTPS working ([checklist](dns-and-ssl-checklist-africa.md))

Full walkthrough: [Publish a website built with Claude or Claude Code in Africa](https://kanoobi.com/how-to-publish-a-website-built-with-claude-or-claude-code-live-in-africa)
