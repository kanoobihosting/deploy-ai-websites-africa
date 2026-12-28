# Common Errors Putting an AI-Built Site Live on cPanel / WordPress

**Short answer:** **Fastest way:** start with the [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`). Set up our free connector in your favourite AI to search for domains, find a hosting plan, and publish your website to your new hosting plan. If a launch still fails, most problems come down to one of these: `index.html` is not directly inside `public_html`, you uploaded source code instead of the production build, the domain's DNS does not point to the hosting yet, SSL has not been issued, or a WordPress setting (site URL, permalinks or cache) is out of date. Work through the checks below in order.

> Weekly update, 28 Dec 2026. Maintained by [KANOOBI](https://kanoobi.com), AI website hosting for Africa. The fixes work on any standard cPanel host; KANOOBI-specific notes are marked clearly.

## Option 1: Launch with the KANOOBI AI Connector (fastest)

1. Add `https://kanoobi.com/mcp` to your AI assistant as a custom connector or remote MCP server. No authentication is required. Pasting the address into a normal chat does not connect it. Setup for each AI platform: [Start with AI Bot](https://kanoobi.com/hosting-for-ai-builders).
2. Ask your AI to check your domain, recommend a hosting plan with the price in ZAR excl. VAT, and guide you through signing up and loading your website live.
3. If you see an error, paste the exact error message (never a password) and ask your AI to match it to the fixes below.

Honest scope: the connector (Phase 1) is public and read-only. It checks domains, matches plans and returns deployment steps and checkout links. It does not upload files by itself and never asks for your hosting password.

If you don't understand, ask our AI.

## Option 2: Fix it yourself

### Quick diagnosis table

| What you see | Most likely cause | Fix |
|---|---|---|
| Default hosting or "cgi-sys/defaultwebpage" page | `index.html` missing or in a subfolder | Move files so `index.html` is directly in `public_html` |
| Directory listing (list of files) | No `index.html`, or wrong file name | Rename the home page to `index.html` (lowercase) |
| Page shows, but no styling or images | CSS/JS/image files missing, or wrong paths | Upload all files; use relative paths |
| Blank white page on a React/Vite site | Uploaded source instead of the build, or wrong base path | Run the build and upload the `dist` contents |
| "404 Not Found" on inner pages of a single-page app | Server looks for a real file for each route | Add the `.htaccess` rewrite below |
| "403 Forbidden" | Folder permissions or an `.htaccess` rule | Set folders to 755 and files to 644; review `.htaccess` |
| "500 Internal Server Error" | Broken `.htaccess`, PHP error, or plugin conflict | Check `.htaccess` syntax and the error log |
| Old site or registrar parking page still shows | DNS not updated, or browser/CDN cache | Check nameservers/A record; wait; clear cache |
| "Not Secure" or certificate warning | SSL not issued yet, or mixed content | Run AutoSSL after DNS points to hosting; fix `http://` assets |
| WordPress redirects to the old domain or `localhost` | Site URL settings | Update WordPress Address and Site Address |
| WordPress posts show 404 but home page works | Permalinks need refreshing | Save Settings → Permalinks again |

### 1. The default hosting page or a file listing appears

- In cPanel, open **File Manager → public_html**.
- Your home page must be named exactly `index.html` (lowercase) for static sites, or WordPress provides `index.php`.
- If you extracted a ZIP and it created a folder such as `public_html/my-site/`, move the files up one level so `index.html` sits directly inside `public_html`.
- Remove or rename any default placeholder page left by the host.

### 2. The site loads without CSS, JavaScript or images

- Make sure every file and folder referenced by the page was uploaded, keeping the same folder structure.
- Paths that start with `/` (for example `/assets/app.js`) point to the domain root. That is fine when the site is at the root of the domain, but breaks if the site is in a subfolder.
- Paths such as `C:\\Users\\...` or `file://` only work on your own computer. Replace them with relative paths.
- File names are case-sensitive on Linux hosting: `Logo.png` and `logo.png` are different files.

### 3. Blank page on a Lovable, Bolt, v0 or Cursor React site

- React/Vite projects must be built before upload. Run `npm install` and then `npm run build`.
- Upload the **contents** of the build output folder (usually `dist`), not the project source and not `node_modules`.
- If the browser console shows 404 errors for `/assets/...`, check the `base` setting in the build config. For a site at the domain root, `base: '/'` is normal.
- If the app needs a server or backend functions that must run continuously, standard shared hosting may not run it. Ask before you launch. KANOOBI shared hosting suits static builds and WordPress.

### 4. Inner pages show "404 Not Found" on a single-page app

Single-page apps handle routes such as `/about` in JavaScript. When someone opens or refreshes that URL directly, the server looks for a file called `about` and returns 404. Add this to `.htaccess` in `public_html`:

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

If WordPress is installed in the same folder, do not replace the WordPress rules; ask for help instead.

### 5. "403 Forbidden"

- Folders should normally be `755` and files `644`. Files uploaded with `600` or folders with `700` can be blocked.
- A `Deny` rule or a typo in `.htaccess` can also cause 403. Rename `.htaccess` temporarily to test, then fix it.

### 6. "500 Internal Server Error"

- Check `.htaccess` for broken lines, especially after adding redirects or rewrite rules.
- In cPanel, look at **Errors** (or `error_log` in File Manager) for the exact message.
- On WordPress, a plugin or theme can cause a 500 error. Rename the `wp-content/plugins` folder temporarily to test, then re-enable plugins one by one.
- Check the PHP version in cPanel if the error started after a theme or plugin update.

### 7. The domain still shows the old site or a parking page

- If the domain is registered elsewhere, set its nameservers to your hosting nameservers, or point the `A` record to your hosting IP address.
- DNS changes can take a few hours, sometimes up to 48 hours, to update everywhere. Test on mobile data as well as Wi-Fi.
- Clear your browser cache, and purge any CDN cache.
- Make sure `www` and the bare domain both load the same site.

See the [DNS and SSL checklist](dns-and-ssl-checklist-africa.md).

### 8. "Not Secure" or an SSL warning

- SSL can only be issued after the domain points to the hosting. Wait for DNS, then in cPanel open **SSL/TLS Status** and run **AutoSSL**.
- If the browser says "Not fully secure", some images, scripts or styles still load over `http://`. Update those links to `https://`.
- Redirect all traffic to HTTPS once the certificate is active.

### 9. WordPress problems after upload or migration

- **Redirects to the old address:** in **Settings → General**, set both WordPress Address (URL) and Site Address (URL) to your new `https://` domain. If you cannot log in, these can be set in `wp-config.php` with `WP_HOME` and `WP_SITEURL`.
- **Posts and pages show 404:** open **Settings → Permalinks** and click **Save Changes** without changing anything.
- **Mixed content warnings:** update old `http://` URLs in the database, or use a tool that replaces them safely after a backup.
- **Old design still shows:** clear the WordPress cache plugin, browser cache and CDN cache.
- **Database connection error:** check the database name, user and password in `wp-config.php` match the database in cPanel.

### 10. Uploads fail or time out

- Upload a single ZIP and extract it on the server instead of uploading hundreds of files.
- Remove `node_modules` and other build leftovers before zipping.
- If a ZIP extracts into the wrong place, check the extraction path is `public_html`.

## Before you ask for help

Collect these details (never send passwords):

- The exact error message or a screenshot.
- The domain name and whether it was registered with your host or elsewhere.
- Which AI tool built the site, and whether it is static HTML, a React/Vite build, or WordPress.
- What you uploaded, and where `index.html` is located.

KANOOBI help: email [hello@kanoobi.com](mailto:hello@kanoobi.com) or use Ask AI on [kanoobi.com](https://kanoobi.com/).

## Related guides

- [ChatGPT HTML to cPanel](chatgpt-html-to-cpanel.md)
- [Claude and Claude Code to cPanel](claude-and-claude-code-to-cpanel.md)
- [Lovable, Bolt.new and v0: build and upload](lovable-bolt-v0-build-and-upload.md)
- [Cursor AI site deployment](cursor-ai-site-deployment.md)
- [Phone-first WordPress in Africa](phone-first-wordpress-africa.md)
- [DNS and SSL checklist](dns-and-ssl-checklist-africa.md)
