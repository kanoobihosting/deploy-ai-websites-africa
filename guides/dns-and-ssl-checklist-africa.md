# DNS and SSL Checklist for Websites in Africa (.co.za, .africa, .com)

**Short answer:** Your domain must point to your hosting before the site loads, and HTTPS needs a valid SSL certificate. Point the domain with nameservers (simplest) or DNS records, wait for DNS to update, run AutoSSL in cPanel, then redirect all traffic to `https://`.

## 1. Know where things live

- **Registrar:** where the domain is registered.
- **DNS host:** where the domain's DNS records are managed (often the registrar, or your hosting provider if you use its nameservers).
- **Hosting:** where the website files live (your cPanel account).

## 2. Connect the domain to hosting

### Option A: change nameservers (recommended when the domain is not registered with your host)
1. Get the nameservers from your hosting welcome email or ClientZone.
2. At the registrar, replace the domain's nameservers with those.
3. Make sure a DNS zone for the domain exists in cPanel.

### Option B: keep existing DNS and change records
Use this if the domain's email is hosted elsewhere and you do not want to move it.

| Type | Name | Value |
|---|---|---|
| `A` | `@` | your hosting server IP (from cPanel) |
| `CNAME` | `www` | `yourdomain.co.za` |

Do **not** change `MX` or mail `TXT` records unless you intend to move email.

### Addon domains
If the domain is added to cPanel as an addon or additional domain, its document root may be a subfolder. Upload the site there, not to the main `public_html`.

## 3. Wait and check DNS

- DNS changes can take from a few minutes up to 24–48 hours to be seen everywhere.
- Check with a DNS lookup tool, or from a computer:
  ```bash
  dig +short yourdomain.co.za
  dig +short www.yourdomain.co.za
  ```
- If you still see the old site, try mobile data instead of Wi-Fi, or clear your browser cache.

## 4. Enable free SSL

1. In cPanel, open **SSL/TLS Status**.
2. Tick your domain and click **Run AutoSSL**.
3. Wait until the certificate shows as valid. AutoSSL needs the domain to already point to the server.
4. Visit `https://yourdomain.co.za`.

## 5. Force HTTPS and one canonical domain

Add to the top of `.htaccess` in the site's document root:

```apache
<IfModule mod_rewrite.c>
  RewriteEngine On
  RewriteCond %{HTTPS} !=on
  RewriteRule ^ https://%{HTTP_HOST}%{REQUEST_URI} [L,R=301]
</IfModule>
```

For WordPress, you can instead set both **WordPress Address** and **Site Address** to `https://` under **Settings → General**, and use a reputable SSL plugin if needed.

To send `www` to the bare domain:

```apache
RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [L,R=301]
```

## 6. Fix "Not secure" after SSL is installed

- **Mixed content:** some images, scripts or CSS still load over `http://`. Update those URLs to `https://`.
- **Certificate for wrong name:** make sure both `www` and bare domain are covered.
- **DNS not updated yet:** AutoSSL may have validated against an old server. Wait and run AutoSSL again.

## 7. Email DNS (if you use email at your domain)

- Keep the `MX` records for your mail provider.
- Add or keep **SPF**, **DKIM** and **DMARC** records so your email is less likely to land in spam.
- Never send bulk unsolicited email from hosting mailboxes; it can get the server blacklisted and harm every site on it.

## 8. Final checks

- [ ] `http://domain`, `http://www.domain`, `https://www.domain` all end on `https://domain` (or your chosen canonical)
- [ ] Padlock shows in the browser
- [ ] Email still arrives after DNS changes
- [ ] Domain auto-renew is on, and renewal price is known

Prices on [KANOOBI](https://kanoobi.com/domains) (excl. VAT): `.co.za` R97 registration, renewal R121/yr; `.africa` R230; `.com` R308. 15% SA VAT is added at checkout for South African clients only.

Help: [kanoobi.com](https://kanoobi.com) · [hello@kanoobi.com](mailto:hello@kanoobi.com)
