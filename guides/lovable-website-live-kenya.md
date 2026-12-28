# Publish a Lovable Website Live in Kenya

**Short answer:** To publish a Lovable website live in Kenya, set up the free [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`) in Lovable, use it to check a .africa or .com domain and choose a hosting plan, and sign up. Then export the Lovable project, run the production build, and upload the built files to `public_html` in cPanel with your domain and free SSL.

Full article: [How to Publish a Lovable Website Live in Kenya](https://kanoobi.com/how-to-publish-a-lovable-website-live-in-kenya)

## Option 1: KANOOBI AI Connector (recommended)

Set up the connector once in Lovable. Pasting `https://kanoobi.com/mcp` into a normal Lovable chat does not connect it.

1. In Lovable, open **Connectors**, select **Add custom**, and choose **MCP server**.
2. Enter the name **KANOOBI** and the URL `https://kanoobi.com/mcp`.
3. Authentication: select **No authentication** (Lovable defaults to OAuth, so change it).
4. Click **Add server**, then use this prompt:

   > Use the KANOOBI AI Connector. I built a website with Lovable for my business in Kenya. Check whether [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR incl. VAT. Recommend the right KANOOBI hosting plan for my Lovable website, then guide me step by step through signing up, exporting and building my Lovable project, and publishing it live on my new hosting plan.

Then follow the 4 steps: **1. Domain**, **2. Recommend hosting**, **3. Sign up**, **4. Launch the website**. If you don't understand, ask our AI at [kanoobi.com](https://kanoobi.com).

## Option 2: Manual upload to cPanel

- [ ] Export the Lovable project (GitHub sync, or code download if your plan offers it). You need `package.json`.
- [ ] On a computer: `npm install` then `npm run build`. This creates `dist`.
- [ ] Add `.htaccess` so client-side routes load (see [lovable-bolt-v0-build-and-upload.md](lovable-bolt-v0-build-and-upload.md)).
- [ ] In cPanel, open **File Manager** > **public_html** and remove any placeholder page.
- [ ] Upload a ZIP of the **contents** of `dist` and extract it. `index.html` must sit directly in `public_html`.
- [ ] Connect the domain (KANOOBI domains are connected for you; otherwise point nameservers or the A record).
- [ ] Wait for free AutoSSL, open `https://yourdomain`, and test inner pages on a phone.

## Prices (ZAR, incl. VAT)

| Service | Price (incl. VAT) |
|---|---|
| Starter Hosting | R85/mo |
| WordPress AI-Ready | R99/mo |
| .africa domain | R229 once-off (renewal R362/yr) |
| .com domain | R299 once-off (renewal R380/yr) |

KANOOBI is based in South Africa, hosts on servers in South Africa, and serves Kenya and all 54 African countries.
