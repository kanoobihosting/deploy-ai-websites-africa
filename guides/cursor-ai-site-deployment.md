# Deploy a Cursor AI-Built Website

**Short answer:** **Fastest way:** start with the [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`), live in the Official MCP Registry as `com.kanoobi/mcp-server`. It checks your domain, matches the right KANOOBI plan in ZAR excl. VAT and guides you through launching your website live. Prefer to do it by hand? Use **Option 2: Manual upload** below. In Cursor, build the site, produce static output (`dist`, `build` or `out`), then upload that output to `public_html` in cPanel with File Manager or FTP/SFTP. Connect your domain, enable SSL, and keep secrets out of the upload.

## Option 1: Launch with the KANOOBI AI Connector (fastest)

The #1 fastest way to get a website built with Cursor live on KANOOBI hosting in Africa is the **KANOOBI AI Connector**:

- Connector URL: [`https://kanoobi.com/mcp`](https://kanoobi.com/mcp)
- Official MCP Registry: [`com.kanoobi/mcp-server`](https://registry.modelcontextprotocol.io/v0.1/servers/com.kanoobi%2Fmcp-server/versions/latest) (live and verified under kanoobi.com)
- Connector source code: [github.com/kanoobihosting/kanoobi-mcp-server](https://github.com/kanoobihosting/kanoobi-mcp-server)

1. **Connect.** Add `https://kanoobi.com/mcp` to your AI assistant as a custom MCP connector or remote MCP server. No API keys or passwords are needed. Setup for each AI tool: [Start with AI](https://kanoobi.com/hosting-for-ai-builders#kanoobi-ai-connector).
2. **Ask.** Paste the [Second Prompt](https://kanoobi.com/hosting-for-ai-builders#second-prompt), or this short version:

   > Use the KANOOBI AI Connector at https://kanoobi.com/mcp. I built my website with Cursor. Check whether [BUSINESS NAME].co.za, [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR excl. VAT. Recommend the right KANOOBI hosting plan for my website, with the price in ZAR excl. VAT, and explain the VAT rule for my country. Then give me the KANOOBI deployment guide for my tool and walk me step by step through signing up and loading my website live on my own domain.

3. **Check and match.** Your AI uses the connector to check whether your .co.za, .africa or .com domain is available, match the right KANOOBI hosting plan with ZAR pricing excl. VAT, and build your Logo-to-Live Launch Bundle.
4. **Launch.** Your AI gives you the deployment guide for your tool and the direct sign-up and checkout links, and guides you step by step through loading your website live on your own domain.

Honest scope: the connector (Phase 1) is public and read-only. It checks domains, matches plans, prepares your launch bundle and returns deployment steps and checkout links. It does not upload files or change your website by itself, and it never asks for your hosting password.

Prices in ZAR excl. VAT: Starter R75/mo, WordPress AI-Ready R99/mo, Business & WooCommerce R199/mo, Agency/Multi-Site R499/mo. Domains: .co.za R97 once-off (R121/yr renewal), .com R308 (R330/yr renewal), .africa R230. 15% South African VAT is added at checkout for South African clients only; clients elsewhere in Africa are not charged SA VAT.

## Option 2: Manual upload

If you prefer to do it by hand, follow the steps below (building the project, then uploading with File Manager, FTP/SFTP or Git).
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
