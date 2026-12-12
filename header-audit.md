# Web Security Audit: alexlopez-tech.com

**Date:** 2026-12-11 | **Method:** Read-only review of the response headers the site sends to every visitor (no scanning, no changes made) | **Evidence:** before-headers.txt

**Summary:** The site uses HTTPS correctly and is protected by HSTS, but it is missing 5 of 6 recommended security headers. Because it is a static portfolio with no logins, forms, or uploads, most of those gaps are low risk. The one medium risk is an outside script (Bootstrap) loaded without a tamper check. Top fixes: (1) add an integrity fingerprint to the Bootstrap script tag, (2) add a Content-Security-Policy in the page's HTML. Both are free and take minutes.

## Web Security Response Headers
| Header | Present or Missing | Value | What Attacks Does It Stop? |
|---|---|---|---|
| Strict-Transport-Security (HSTS) | Present | max-age=31556952 (1 year) | Forces the visitor's browser to only connect to a website using a locked, encrypted connection (HTTPS), so hackers on public Wi-Fi can't spy on the visitor |
| Content-Security-Policy (CSP) | Missing | None | Acts like a strict guest list for a webpage, blocking any outside scripts or images that the website owner didn't explicitly approve |
| X-Frame-Options | Missing | None | Stops sneaky websites from putting a legitimate website inside a hidden window to trick a visitor into clicking things they didn't mean to click |
| X-Content-Type-Options | Missing | None | Forces the visitor's browser to trust what a file claims to be (like a plain photo) instead of guessing and accidentally running hidden code inside it |
| Referrer-Policy | Missing | None | Controls how much a page's web address (URL) gets passed along when a visitor clicks a link to another site |
| Permissions-Policy | Missing | None | Lets the site owner completely disable browser features, such as the camera, microphone, or GPS for their own site and any embedded content, so the browser automatically blocks them instead of ever asking the visitor for permission |

## Risk for this site
- **Content-Security-Policy (CSP):** **Medium** - My portfolio can be altered in two ways: someone taking over my GitHub account (two-factor authentication is enabled), or the outside company hosting my Bootstrap script getting hacked and sending visitors a poisoned copy. That script loads from a third-party server with no fingerprint check, so visitors' browsers would run a tampered copy without noticing. Because CSP is also missing, browsers have no list of approved places scripts may come from. Recommended fixes: add an integrity fingerprint to the Bootstrap script tag, so browsers refuse a changed file, and add a CSP in the page's HTML that only allows scripts from my own site and that exact CDN.
- **X-Frame-Options:** **Low** - Anyone can embed my portfolio in an iframe on another site, which could be used to clone my site's appearance inside a wrapper or redirect clicks on my outbound links, though there are no sensitive account actions to hijack.
- **X-Content-Type-Options:** **Low** - GitHub's server already sends accurate 'content-type' labels for static HTML, CSS, and image files, and I don't allow visitors to upload files to my site, making MIME-sniffing exploits nearly impossible.
- **Permissions-Policy:** **Low** - Unless I embed untrusted third-party widgets or ads that try to trigger camera or mic prompts, this has almost zero day-to-day impact on a static portfolio.
- **Referrer-Policy:** **Low** - All modern browsers already apply 'strict-origin-when-cross-origin' by default when this header is missing, and my portfolio URLs don't contain secret tokens or private user data.

## Infrastructure, HTTPS & Access Checks
- **HTTPS Check:** **Pass** - [REDIRECT RESULT, e.g. 'Typing http://alexlopez-tech.com automatically switches to https://.'] The certificate is valid until [EXPIRY DATE]. The site also sends a 'Strict-Transport-Security' header for 1 full year (31556952 seconds), so returning visitors' browsers refuse plain HTTP entirely. The only minor gap is that it does not include 'includeSubDomains' or 'preload', which would extend that protection to subdomains and to first-time visitors.
- **Firewall / WAF Finding:** **No Dedicated WAF** - Response headers ('Server: GitHub.com', 'Via: 1.1 varnish', 'X-Fastly-Request-ID') show the site runs on GitHub Pages' shared Fastly CDN. While this handles basic caching and large traffic spikes, there is no Web Application Firewall (WAF) inspecting traffic for attacks or letting me customize response headers.
- **GitHub Two-Factor Authentication (2FA):** **Enabled** - Because GitHub Pages deploys directly from my code repository, locking down the GitHub account with 2FA is the single most important control preventing unauthorized changes to the site's files.

## Can It Be Fixed?
- **Yes, at zero cost.** GitHub Pages hosts static files and does not let site owners add custom HTTP response headers directly, but the gaps can be closed in two steps:
    1. **Immediate HTML Fixes:** Add an 'integrity' fingerprint ('SRI') to the external Bootstrap script tag so browsers block changed files, and add a 'meta http-equiv="Content-Security-Policy"...' tag inside the HTML 'head' to restrict where scripts can load from. Limitation: a CSP set this way cannot block framing ('frame-ancestors' is ignored in meta tags), so the X-Frame-Options gap remains until step 2.
    2. **Full Header & Firewall Upgrade (Optional):** Put a free **Cloudflare** proxy in front of 'alexlopez-tech.com'. This adds managed Web Application Firewall (WAF) rules and lets me inject all five missing security headers ('CSP', 'X-Frame-Options', 'X-Content-Type-Options', 'Referrer-Policy', and 'Permissions-Policy') without changing where the site is hosted. Warning: this requires moving the domain's nameservers from GoDaddy to Cloudflare, so every existing DNS record, including the SPF, null MX, and DMARC email-protection records, must be copied over and verified afterward, or email protection is silently lost.