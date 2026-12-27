# Deploy a Cursor AI-Built Website

**Short answer:** In Cursor, build the site, produce static output (`dist`, `build` or `out`), then upload that output to `public_html` in cPanel with File Manager or FTP/SFTP. Connect your domain, enable SSL, and keep secrets out of the upload.

## 1. Identify the project type

Ask Cursor's AI: *"What kind of project is this, what command builds it, and which folder contains the files I should upload to cPanel public_html?"*

| Project type | Build command | Upload |
|---|---|---|
| Plain HTML/CSS/JS | none | the site files |
| Vite / React / Vue | `npm run build` | contents of `dist` |
| Astro (static) | `npm run build` | contents of `dist` |
| Next.js static export | `npm run build` with `output: 'export'` | contents of `out` |
| WordPress theme | none (zip theme folder) | upload via **Appearance → Themes** |
| PHP site | none | the PHP files |

## 2. Build and test

```bash
npm install
npm run build
npx serve dist
```

Check every page, the mobile layout, and the browser console for errors.

## 3. Upload options

### File Manager (simplest)
Zip the output contents, upload to `public_html`, extract.

### FTP / SFTP
1. In cPanel, open **FTP Accounts** and note the host, username and port (SFTP uses your cPanel login on port 22 if SSH is enabled).
2. In Cursor / VS Code, install an SFTP extension, or use an FTP client.
3. Upload the output files to `public_html`.

### Git (if available on your plan)
cPanel **Git Version Control** can pull from a repository. Deploy the built output, or build elsewhere and commit the output to a deploy branch. Never commit `.env` files.

## 4. Routing and HTTPS

- For single-page apps, add the `.htaccess` rewrite from [lovable-bolt-v0-build-and-upload.md](lovable-bolt-v0-build-and-upload.md).
- For domain and SSL, use [dns-and-ssl-checklist-africa.md](dns-and-ssl-checklist-africa.md).

## 5. Safety checks for AI-generated code

- Review any server-side PHP for file upload handling and database queries (use prepared statements).
- Remove unused admin pages or test scripts before going live.
- Search the project for `key`, `secret`, `password` and `token` before uploading.

Full walkthrough: [Host a Cursor AI-built website in Africa](https://kanoobi.com/how-to-host-a-cursor-ai-built-website-on-your-own-domain-in-africa)
