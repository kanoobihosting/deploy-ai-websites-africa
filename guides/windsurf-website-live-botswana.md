# Publish a Windsurf Website Live in Botswana

**Short answer:** Use the free [KANOOBI AI Connector](https://kanoobi.com/mcp) to check a domain and choose hosting, sign up, and upload your finished Windsurf website to cPanel. Connect your domain and check free SSL.

Full article: [How to Publish a Windsurf Website Live in Botswana](https://kanoobi.com/how-to-publish-a-windsurf-website-live-in-botswana)

## Option 1: KANOOBI AI Connector (recommended)

- In Windsurf, open the **Cascade** panel, open its MCP menu and edit `mcp_config.json`.
- Add KANOOBI under `mcpServers`, preserving existing entries:

```json
{ "mcpServers": { "kanoobi": { "serverUrl": "https://kanoobi.com/mcp" } } }
```

- Save and refresh the MCP servers. No authentication is required.

> Use the KANOOBI AI Connector. I built a website with Windsurf for my business in Botswana. Check whether [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each registration and renewal price. Recommend the right KANOOBI hosting plan for my Windsurf website, then guide me step by step through signing up and publishing it live on my new hosting plan.

1. **Domain:** check a .africa or .com domain, or use a domain you already own.
2. **Recommend hosting:** ask which KANOOBI plan suits your Windsurf website.
3. **Sign up:** confirm the prices and complete checkout in ClientZone.
4. **Launch the website:** follow the upload checklist below, connect your domain and check HTTPS.

The connector provides guidance; you upload the website yourself. Never paste hosting passwords into an AI chat. If you don't understand, ask our AI at [kanoobi.com](https://kanoobi.com).

## Option 2: Manual upload to cPanel

- [ ] Choose a domain and hosting plan through [KANOOBI domains](https://kanoobi.com/domains/) and [KANOOBI pricing](https://kanoobi.com/pricing/), and sign up.
- [ ] Identify the site type. A plain HTML site can be uploaded directly; a Vite project needs a production build. Server-side applications need a separate static export for this workflow.
- [ ] For a Node.js project, run `npm install` and `npm run build` in the Windsurf terminal. Check the build output for the generated folder (usually `dist`).
- [ ] Preview the build locally. For a single-page app, add an SPA fallback `.htaccess` file to `public/` before building; do not overwrite an existing WordPress site's `.htaccess`.
- [ ] Exclude `.env`, `.git`, `node_modules`, passwords and other private files.
- [ ] Zip the **contents** of the build folder and upload and extract the ZIP in cPanel **File Manager → public_html** (or the domain's document root).
- [ ] Check that `index.html` is directly in the document root. Test inner pages and contact links, using +267 in international WhatsApp links for Botswana.
- [ ] Back up any existing site before replacing files. Remove the uploaded ZIP from the public folder after verifying the site.
- [ ] Connect the domain using the nameservers or hosting IP in your welcome email if it is registered elsewhere. See the [DNS and SSL checklist](dns-and-ssl-checklist-africa.md).
- [ ] Wait for free AutoSSL, open the HTTPS address, and submit the site to Google Search Console.

## Prices (ZAR, incl. VAT)

Checked on 29 December 2026.

| Service | Price (incl. VAT) |
|---|---|
| Starter Hosting | R85/mo |
| WordPress AI-Ready | R99/mo |
| .africa domain | R229 once-off (renewal R362/yr) |
| .com domain | R299 once-off (renewal R380/yr) |

15% South African VAT applies to South African clients only. KANOOBI is based in South Africa, hosts on servers in South Africa, and serves Botswana and businesses across Africa.
