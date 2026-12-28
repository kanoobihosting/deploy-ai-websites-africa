# Publish a Bolt.new Site to cPanel in Ghana

**Short answer:** To publish a Bolt.new site to cPanel in Ghana, set up the free [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`) in Bolt.new, use it to check a .africa or .com domain and choose a hosting plan, and sign up for KANOOBI cPanel hosting. Then download the Bolt.new project, run the production build, and upload the built files to `public_html` in cPanel with your domain and free SSL.

Full article: [How to Publish a Bolt.new Site to cPanel in Ghana](https://kanoobi.com/how-to-publish-a-bolt-new-site-to-cpanel-in-ghana)

## Option 1: KANOOBI AI Connector (recommended)

Set up the connector once in Bolt.new. Pasting `https://kanoobi.com/mcp` into a normal Bolt.new chat does not connect it.

1. From the Bolt homepage, click the **plus icon** in the chatbox, then **Connectors** > **Manage connectors**.
2. Click **Custom MCP server**.
3. Enter the name **KANOOBI** and the URL `https://kanoobi.com/mcp` (transport **HTTP**).
4. Authentication: select **None (No authentication)**.
5. Click **Connect**, return to your project, and use this prompt:

   > Use the KANOOBI AI Connector. I built a website with Bolt.new for my business in Ghana. Check whether [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR incl. VAT. Recommend the right KANOOBI hosting plan for my Bolt.new site, then guide me step by step through signing up, downloading and building my Bolt.new project, and publishing it to cPanel on my new hosting plan.

Then follow the 4 steps: **1. Domain**, **2. Recommend hosting**, **3. Sign up**, **4. Launch the website**. If you don't understand, ask our AI at [kanoobi.com](https://kanoobi.com).

## Option 2: Manual upload to cPanel

- [ ] In Bolt.new, choose **Export** > **Download** to get a ZIP of the project (or push to GitHub). You need `package.json`.
- [ ] On a computer: `npm install` then `npm run build`. This creates `dist` for Vite/React projects.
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

KANOOBI is based in South Africa, hosts on servers in South Africa, and serves Ghana and all 54 African countries.
