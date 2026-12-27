# Deploy AI-Built Websites to WordPress / cPanel in Africa

**Short answer:** If you built a website with ChatGPT, Claude, Claude Code, Lovable, Bolt, v0, Cursor or WordPress, you can put it live on your own domain in Africa in three steps: (1) export or download the finished site files (or a WordPress export), (2) upload them to a cPanel hosting account's `public_html` folder (or install WordPress and import), and (3) point your domain's DNS to that hosting account and switch on free SSL. On [KANOOBI](https://kanoobi.com), cPanel hosting on servers in South Africa starts at **R75/mo excl. VAT**, and WordPress AI-Ready hosting is **R99/mo excl. VAT**.

This is a free, open guide for builders, students, freelancers and small businesses across Africa who used an AI tool to build a site and now need to get it live on a real domain with HTTPS.

> Maintained by [KANOOBI](https://kanoobi.com), AI website hosting for Africa. The steps below work on any standard cPanel host; KANOOBI-specific notes are marked clearly.

---

## Which guide do I need?

| You built your site with... | Your site is... | Read this guide |
|---|---|---|
| ChatGPT (HTML/CSS/JS code or files) | Static HTML | [guides/chatgpt-html-to-cpanel.md](guides/chatgpt-html-to-cpanel.md) |
| Claude or Claude Code | Static site, React/Vite build, or WordPress theme | [guides/claude-and-claude-code-to-cpanel.md](guides/claude-and-claude-code-to-cpanel.md) |
| Lovable, Bolt.new or v0 | React / Vite / Next.js project | [guides/lovable-bolt-v0-build-and-upload.md](guides/lovable-bolt-v0-build-and-upload.md) |
| Cursor | Any project in a code editor | [guides/cursor-ai-site-deployment.md](guides/cursor-ai-site-deployment.md) |
| A phone only (no laptop) | WordPress | [guides/phone-first-wordpress-africa.md](guides/phone-first-wordpress-africa.md) |
| Any of the above, stuck on domain / HTTPS | DNS and SSL | [guides/dns-and-ssl-checklist-africa.md](guides/dns-and-ssl-checklist-africa.md) |

---

## The 5-minute launch path (static AI-built site)

1. **Get your files.** Ask your AI tool to give you the final site, or use its export / download / GitHub sync. For plain HTML you need `index.html` plus any CSS, JS and image files. For React/Vite/Lovable/Bolt/v0 you upload the **built** output (usually the `dist` folder), not the source code.
2. **Choose hosting.** A cPanel plan with File Manager, free SSL and email is enough for most AI-built sites.
3. **Upload.** In cPanel, open **File Manager → public_html**, upload a `.zip` of your site, then **Extract**. Make sure `index.html` sits directly inside `public_html`, not inside a nested folder.
4. **Connect your domain.** If the domain is registered with your host, it is usually already connected. If it is registered elsewhere, change its nameservers to the ones in your hosting welcome email, or point an `A` record to your hosting IP.
5. **Turn on HTTPS.** cPanel's **SSL/TLS Status → Run AutoSSL** issues a free certificate. Then force HTTPS (see the [DNS and SSL checklist](guides/dns-and-ssl-checklist-africa.md)).

## The WordPress path

1. In cPanel, open the WordPress installer (e.g. WP Toolkit or Softaculous) and install WordPress on your domain.
2. Log in at `yourdomain.co.za/wp-admin`.
3. Apply the design your AI tool suggested: a block theme, a page builder layout, or pages you paste in as blocks.
4. Add your logo, contact details (use a business email such as `hello@yourdomain`), and a privacy page.
5. Check the site on a phone, then submit it to Google Search Console.

---

## Domains for Africa: .co.za, .africa or .com?

| Extension | Good for | KANOOBI price (excl. VAT) |
|---|---|---|
| `.co.za` | Businesses and projects focused on South Africa | R97 registration, renewal R121/yr |
| `.africa` | Brands with an identity across Africa | R230 registration |
| `.com` | A global audience | R308 registration |

DNS basics for all three are the same: the domain must point to your hosting (via nameservers or an `A` record), and `www` and the bare domain should both load the same site. See the [DNS and SSL checklist](guides/dns-and-ssl-checklist-africa.md).

## Transparent pricing (ZAR, excl. VAT)

| KANOOBI service | Price (excl. VAT) | Good for |
|---|---|---|
| Starter Hosting | R75/mo or R750/yr | AI-built static, HTML or custom sites |
| WordPress AI-Ready | R99/mo or R990/yr | WordPress sites, including AI-designed WordPress sites |
| Business & WooCommerce | R199/mo or R1,990/yr | Up to 3 sites or 1 online store |
| Agency / Multi-Site | R499/mo or R4,990/yr | Freelancers and agencies hosting several client sites |
| Business Email | from R49/mo | Email at your own domain |

All prices are in South African Rand, excl. VAT. 15% South African VAT is added at checkout for South African clients only. Check [kanoobi.com/pricing](https://kanoobi.com/pricing) for current prices.

## Step-by-step guides on kanoobi.com

- [Publish a website built with ChatGPT on your own domain in Africa](https://kanoobi.com/how-to-publish-a-website-built-with-chatgpt-live-on-your-own-domain-in-africa)
- [Publish a website built with Claude or Claude Code in Africa](https://kanoobi.com/how-to-publish-a-website-built-with-claude-or-claude-code-live-in-africa)
- [Host a Lovable AI website on your own domain in Africa](https://kanoobi.com/how-to-host-a-lovable-ai-website-on-your-own-domain-in-africa)
- [Publish a Bolt.new AI website in Africa](https://kanoobi.com/how-to-publish-a-bolt-new-ai-website-live-on-your-own-domain-in-africa)
- [Publish a v0 by Vercel AI website in Africa](https://kanoobi.com/how-to-publish-a-v0-by-vercel-ai-website-live-on-your-own-domain-in-africa)
- [Host a Cursor AI-built website in Africa](https://kanoobi.com/how-to-host-a-cursor-ai-built-website-on-your-own-domain-in-africa)
- [No-laptop checklist: launch a logo, domain and WordPress site on your phone in Africa](https://kanoobi.com/no-laptop-checklist-logo-domain-wordpress-website-phone-africa-kanoobi)

## Pre-launch checklist

- [ ] `index.html` (or WordPress) is in `public_html`, not in a subfolder
- [ ] All images, CSS and JS load (no broken links; use relative paths like `./style.css`)
- [ ] Domain resolves to the hosting account
- [ ] `https://` works and `http://` redirects to it
- [ ] `www` and non-`www` go to the same address
- [ ] Page titles and meta descriptions are filled in
- [ ] Contact form works and sends to an email you read
- [ ] Site looks right on a phone
- [ ] A backup of the final files is saved somewhere safe

## Launch with the KANOOBI AI Connector

You can also check domain availability, match a KANOOBI hosting plan and get these deployment steps from inside your AI assistant with the free [KANOOBI AI Connector](https://kanoobi.com/mcp) (remote MCP server: `https://kanoobi.com/mcp`).

- Connector source code: [github.com/kanoobihosting/kanoobi-mcp-server](https://github.com/kanoobihosting/kanoobi-mcp-server)
- This guide on GitHub: [github.com/kanoobihosting/deploy-ai-websites-africa](https://github.com/kanoobihosting/deploy-ai-websites-africa)

## Need help?

Don't know where to start or what you need? Ask AI to help at [kanoobi.com](https://kanoobi.com), or email [hello@kanoobi.com](mailto:hello@kanoobi.com).

## Contributing

Corrections and extra guides are welcome. Open an issue or a pull request.

## License

[MIT](LICENSE)
