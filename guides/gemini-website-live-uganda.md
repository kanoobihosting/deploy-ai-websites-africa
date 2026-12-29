# Publish a Gemini-Built Website Live in Uganda

**Short answer:** Use the free [KANOOBI AI Connector](https://kanoobi.com/mcp) to check a domain and choose hosting, sign up, and upload your finished Gemini website to cPanel. Connect your domain and check free SSL.

Full article: [How to Publish a Gemini-Built Website Live in Uganda](https://kanoobi.com/how-to-publish-a-gemini-website-live-in-uganda)

## Option 1: KANOOBI AI Connector (recommended)

- If your Gemini app supports custom apps or custom connectors, add `https://kanoobi.com/mcp` with no authentication and enable it for the chat.
- For Gemini CLI, add the following to `~/.gemini/settings.json`, preserving existing settings, and restart:

```json
{ "mcpServers": { "kanoobi": { "httpUrl": "https://kanoobi.com/mcp" } } }
```

- If Gemini cannot connect, keep your Gemini-generated website and use the connector in another AI assistant that supports custom MCP connectors.

> Use the KANOOBI AI Connector. I built a website with Gemini for my business in Uganda. Check whether [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each registration and renewal price. Recommend the right KANOOBI hosting plan for my Gemini website, then guide me step by step through signing up and publishing it live on my new hosting plan.

1. **Domain:** check a .africa or .com domain, or use a domain you already own.
2. **Recommend hosting:** ask which KANOOBI plan suits your Gemini website.
3. **Sign up:** confirm the prices and complete checkout in ClientZone.
4. **Launch the website:** follow the upload checklist below, connect your domain and check HTTPS.

The connector provides guidance; you upload the website yourself. Never paste hosting passwords into an AI chat. If you don't understand, ask our AI at [kanoobi.com](https://kanoobi.com).

## Option 2: Manual upload to cPanel

- [ ] Choose a domain and hosting plan through [KANOOBI domains](https://kanoobi.com/domains/) and [KANOOBI pricing](https://kanoobi.com/pricing/), and sign up.
- [ ] Ask Gemini for a complete, mobile-friendly one-page website with CSS and JavaScript inside a single HTML file, without a server or database.
- [ ] Copy only the HTML, from `<!DOCTYPE html>` to `</html>`, excluding Markdown backticks.
- [ ] Save it in a plain-text editor as `index.html` using UTF-8. Make sure it is not named `index.html.txt`.
- [ ] Replace placeholder details, add compressed images, review any translations, and preview the file in a browser.
- [ ] Zip `index.html` and its public assets, then upload and extract the ZIP in cPanel **File Manager → public_html** (or the domain's document root).
- [ ] Check that `index.html` is directly in the document root. Test the site on a phone and test enquiries, using +256 in international WhatsApp links for Uganda.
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

15% South African VAT applies to South African clients only. KANOOBI is based in South Africa, hosts on servers in South Africa, and serves Uganda and businesses across Africa.
