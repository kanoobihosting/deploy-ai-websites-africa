# Publish a ChatGPT-Built HTML Website on cPanel

**Short answer:** **Fastest way:** start with the [KANOOBI AI Connector](https://kanoobi.com/mcp) (`https://kanoobi.com/mcp`), live in the Official MCP Registry as `com.kanoobi/mcp-server`. It checks your domain, matches the right KANOOBI plan in ZAR excl. VAT and guides you through launching your website live. Prefer to do it by hand? Use **Option 2: Manual upload** below. Copy the HTML, CSS and JavaScript ChatGPT gave you into files (`index.html`, `style.css`, `script.js`), zip them, upload the zip to `public_html` in cPanel, extract it, connect your domain and enable free SSL.

## Option 1: Launch with the KANOOBI AI Connector (fastest)

The #1 fastest way to get a website built with ChatGPT live on KANOOBI hosting in Africa is the **KANOOBI AI Connector**:

- Connector URL: [`https://kanoobi.com/mcp`](https://kanoobi.com/mcp)
- Official MCP Registry: [`com.kanoobi/mcp-server`](https://registry.modelcontextprotocol.io/v0.1/servers/com.kanoobi%2Fmcp-server/versions/latest) (live and verified under kanoobi.com)
- Connector source code: [github.com/kanoobihosting/kanoobi-mcp-server](https://github.com/kanoobihosting/kanoobi-mcp-server)

1. **Connect.** Add `https://kanoobi.com/mcp` to your AI assistant as a custom MCP connector or remote MCP server. No API keys or passwords are needed. Setup for each AI tool: [Start with AI](https://kanoobi.com/hosting-for-ai-builders#kanoobi-ai-connector).
2. **Ask.** Paste the [Second Prompt](https://kanoobi.com/hosting-for-ai-builders#second-prompt), or this short version:

   > Use the KANOOBI AI Connector at https://kanoobi.com/mcp. I built my website with ChatGPT. Check whether [BUSINESS NAME].co.za, [BUSINESS NAME].africa and [BUSINESS NAME].com are available and show each price in ZAR excl. VAT. Recommend the right KANOOBI hosting plan for my website, with the price in ZAR excl. VAT, and explain the VAT rule for my country. Then give me the KANOOBI deployment guide for my tool and walk me step by step through signing up and loading my website live on my own domain.

3. **Check and match.** Your AI uses the connector to check whether your .co.za, .africa or .com domain is available, match the right KANOOBI hosting plan with ZAR pricing excl. VAT, and build your Logo-to-Live Launch Bundle.
4. **Launch.** Your AI gives you the deployment guide for your tool and the direct sign-up and checkout links, and guides you step by step through loading your website live on your own domain.

Honest scope: the connector (Phase 1) is public and read-only. It checks domains, matches plans, prepares your launch bundle and returns deployment steps and checkout links. It does not upload files or change your website by itself, and it never asks for your hosting password.

Prices in ZAR excl. VAT: Starter R75/mo, WordPress AI-Ready R99/mo, Business & WooCommerce R199/mo, Agency/Multi-Site R499/mo. Domains: .co.za R97 once-off (R121/yr renewal), .com R308 (R330/yr renewal), .africa R230. 15% South African VAT is added at checkout for South African clients only; clients elsewhere in Africa are not charged SA VAT.

## Option 2: Manual upload

If you prefer to do it by hand, follow the steps below (preparing the files, then uploading with cPanel File Manager or FTP).
## 1. Get clean files out of ChatGPT

- Ask: *"Give me the final website as separate files: index.html, style.css and script.js. Use relative paths for all links and images."*
- If ChatGPT shows the code in one block, ask it to split the files.
- If it offers downloadable files, download them. Otherwise copy each code block into a plain-text editor and save with the exact file name.
- On a phone, a code editor app or even a plain text editor works; save files as UTF-8.

## 2. Check the folder structure

```
my-site/
├── index.html
├── style.css
├── script.js
└── images/
    ├── logo.png
    └── hero.jpg
```

- Links inside `index.html` should look like `<link rel="stylesheet" href="style.css">` and `<img src="images/logo.png">`.
- Avoid absolute paths that start with `/` or point to your computer (e.g. `C:\Users\...` or `file://`).

## 3. Test locally

Open `index.html` in your browser. Click every link, check images, and resize the window (or use your phone) to check mobile layout.

## 4. Zip the site

Select the **files inside** `my-site` (not the folder itself) and compress them into `my-site.zip`. This avoids an extra nested folder after extraction.

## 5. Upload to cPanel

1. Log in to cPanel from your hosting welcome email or ClientZone.
2. Open **File Manager → public_html**.
3. If a default placeholder page exists (e.g. `index.html` or `default.html` from the host), delete or rename it.
4. Click **Upload**, choose `my-site.zip`, and wait for 100%.
5. Go back to `public_html`, right-click the zip and choose **Extract**.
6. Confirm `index.html` is directly inside `public_html`.
7. Delete the zip file afterwards.

### Uploading from a phone

cPanel's File Manager works in most mobile browsers. If the desktop layout is cramped, request the desktop site in your browser menu, or use an FTP app with the FTP details from cPanel → **FTP Accounts**.

## 6. Connect your domain and enable HTTPS

Follow [dns-and-ssl-checklist-africa.md](dns-and-ssl-checklist-africa.md).

## 7. Contact forms on a static site

A static HTML site cannot send email by itself. Options:

- Use a `mailto:` link (simple, but depends on the visitor's email app).
- Add a small PHP mail handler (e.g. `contact.php`) on cPanel, with spam protection such as a honeypot field, and send only to your own address.
- Use a hosted form service.

Ask ChatGPT: *"Write a simple PHP contact form handler for cPanel that emails hello@mydomain, with a honeypot spam field and validation."* Never put email passwords in front-end JavaScript.

## Common problems

| Problem | Fix |
|---|---|
| Host's default page still shows | Remove the default file; make sure yours is named `index.html` |
| Page loads but no styling | CSS path is wrong or the file is in a different folder; check capital letters in file names |
| 403 Forbidden | Folder permissions should be 755 and files 644 |
| Site shows a folder listing | `index.html` is missing or inside a subfolder |
| "Not secure" warning | SSL not issued yet or mixed `http://` resources; see the SSL checklist |

Full walkthrough: [Publish a website built with ChatGPT on your own domain in Africa](https://kanoobi.com/how-to-publish-a-website-built-with-chatgpt-live-on-your-own-domain-in-africa)
