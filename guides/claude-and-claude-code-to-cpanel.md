# Publish a Claude or Claude Code Website on cPanel

**Short answer:** Work out what Claude produced. A single HTML page or static site uploads straight to `public_html`. A React/Vite project must be **built** first (`npm run build`), and you upload the contents of `dist`. A WordPress theme is zipped and uploaded under **Appearance → Themes**.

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
