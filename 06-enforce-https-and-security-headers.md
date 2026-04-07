# Chapter 6: Enforce HTTPS and Security Headers

HTTPS encrypts the connection between your visitors and your website. Security headers instruct browsers to enforce additional protections against common attacks. Together, they form the baseline for any modern website -- yet many legacy Kentico sites are missing one or both.

---

## What Is This Issue

Without HTTPS, everything between your visitor's browser and your server travels in plain text -- passwords, form submissions, session cookies. Anyone on the same network (public WiFi, shared hosting) can intercept it. Without security headers, browsers use permissive defaults that leave your visitors vulnerable to clickjacking, cross-site scripting, and other attacks that modern headers prevent.

Many legacy Kentico sites have partial HTTPS (the certificate exists, but HTTP traffic is not redirected properly) or no security headers at all.

## Why It Matters to Your Business

- **Google Chrome marks HTTP sites as "Not Secure"** in the address bar, eroding visitor trust.
- **HTTPS is a Google ranking signal.** Sites without it may rank lower.
- **Session cookies sent over HTTP can be intercepted** on public networks, allowing session hijacking.
- **Clickjacking** allows an attacker to overlay your site inside a hidden frame on their site, tricking users into clicking on things they did not intend to.
- **Missing Content Security Policy** allows injected scripts (from XSS or compromised third-party resources) to run unrestricted.

## Who Is Affected

All Kentico 8--12 installations. These are web server and configuration issues, not version-specific.

---

## How to Fix It

### 1. Force HTTPS Everywhere

Add a URL Rewrite rule that redirects all HTTP requests to HTTPS. This rule must be placed **before** any other redirect rules in `web.config`.

Inside `<system.webServer><rewrite><rules>`:

```xml
<rule name="HTTP to HTTPS" stopProcessing="true">
  <match url="(.*)" />
  <conditions>
    <add input="{HTTPS}" pattern="off" ignoreCase="true" />
  </conditions>
  <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
</rule>
```

**Common mistake:** Some sites redirect HTTP to HTTPS only after other routing rules have fired, meaning the first hop stays on HTTP and cookies are transmitted in plain text. Always make the HTTPS redirect the very first rule.

**On Azure App Service:** In addition to the rewrite rule, go to App Service > **TLS/SSL settings** and set **HTTPS Only** to **On**.

**Behind Cloudflare:** Enable **Always Use HTTPS** in the SSL/TLS settings. Cloudflare handles the redirect at the edge.

### 2. Add HSTS (Strict-Transport-Security)

HSTS tells browsers to always use HTTPS for your domain, even if the user types `http://`. This prevents SSL-stripping attacks.

In `web.config` inside `<system.webServer><httpProtocol><customHeaders>`:

```xml
<add name="Strict-Transport-Security" value="max-age=31536000; includeSubDomains" />
```

`max-age=31536000` means 1 year. After the browser sees this header once over HTTPS, it will refuse to connect over HTTP for the next year.

Only add this after confirming HTTPS works correctly for all pages and subdomains. Once HSTS is active, removing HTTPS becomes difficult because browsers remember the policy.

### 3. Add Content-Security-Policy (CSP)

CSP restricts which resources (scripts, styles, images, frames) can load on your pages. It is the most effective defense against cross-site scripting (XSS) because even if an attacker injects a script tag, the browser will refuse to execute it if it is not allowed by the policy.

**Start with Report-Only mode** to identify what your site loads before enforcing:

```xml
<add name="Content-Security-Policy-Report-Only" value="default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https:; frame-ancestors 'self';" />
```

Open your site in a browser and check the developer console (F12 > Console). Each violation message tells you what was blocked and why. Add the necessary origins to the policy.

**Common additions for Kentico sites:**

| Third-Party Service | Directives to Add |
|--------------------|--------------------|
| Google reCAPTCHA | `script-src https://www.google.com https://www.gstatic.com; frame-src https://www.google.com;` |
| Google Analytics | `script-src https://www.googletagmanager.com https://www.google-analytics.com; connect-src https://www.google-analytics.com https://region1.google-analytics.com;` |
| Google Fonts | `style-src https://fonts.googleapis.com; font-src https://fonts.gstatic.com;` |
| YouTube embeds | `frame-src https://www.youtube.com https://www.youtube-nocookie.com;` |
| Google Maps | `script-src https://maps.googleapis.com; frame-src https://maps.google.com; connect-src https://maps.googleapis.com;` |

**Why `'unsafe-inline'` and `'unsafe-eval'` are needed:** Kentico's Portal Engine generates inline scripts and styles. Removing these requires refactoring the templates, which is typically not worth the effort on a legacy site. Keeping them is an acceptable trade-off -- the CSP still provides protection via `frame-ancestors` (anti-clickjacking) and `default-src 'self'` (restricts resource origins).

Once the browser console is clean (no more CSP violations), **switch to enforcing mode** by changing the header name from `Content-Security-Policy-Report-Only` to `Content-Security-Policy`.

### 4. Add X-Frame-Options

Prevents your site from being embedded in frames on other sites (clickjacking protection):

```xml
<add name="X-Frame-Options" value="SAMEORIGIN" />
```

### 5. Add X-Content-Type-Options

Prevents browsers from MIME-sniffing a response away from the declared content type:

```xml
<add name="X-Content-Type-Options" value="nosniff" />
```

### 6. Add Referrer-Policy

Controls how much referrer information is shared when users navigate away from your site:

```xml
<add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
```

### 7. Add Permissions-Policy

Restricts access to browser features your site does not use:

```xml
<add name="Permissions-Policy" value="camera=(), microphone=(), geolocation=()" />
```

### 8. Secure Cookie Flags

Ensure all cookies are sent only over HTTPS and are not accessible to JavaScript:

In `web.config` inside `<system.web>`:

```xml
<httpCookies requireSSL="true" httpOnlyCookies="true" />
```

For the ASP.NET session cookie specifically:

```xml
<sessionState cookieSameSite="Lax" />
```

And in Kentico's authentication settings, ensure forms authentication cookies are secure:

```xml
<authentication mode="Forms">
  <forms requireSSL="true" cookieSameSite="Lax" />
</authentication>
```

### 9. Remove Wildcard CORS (If Present)

Check whether your site sends `Access-Control-Allow-Origin: *` on responses. This allows any website to make cross-origin requests to yours. A brochure site has no legitimate need for this.

Look in `web.config` for:

```xml
<add name="Access-Control-Allow-Origin" value="*" />
```

Remove it if found. Also check IIS response headers and any custom HTTP modules.

---

## Complete web.config Section

Here is the complete `<httpProtocol>` section with all security headers. See [Appendix A1](A1-web-config-reference.md) for the full consolidated web.config reference.

```xml
<httpProtocol>
  <customHeaders>
    <remove name="X-Powered-By" />
    <add name="Strict-Transport-Security" value="max-age=31536000; includeSubDomains" />
    <add name="X-Frame-Options" value="SAMEORIGIN" />
    <add name="X-Content-Type-Options" value="nosniff" />
    <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
    <add name="Permissions-Policy" value="camera=(), microphone=(), geolocation=()" />
    <add name="Content-Security-Policy" value="default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https:; frame-ancestors 'self';" />
  </customHeaders>
</httpProtocol>
```

---

## Verification

```bash
# Check HTTPS redirect
curl -sI "http://yoursite.com/" | grep -i "location"
# Expected: Location: https://yoursite.com/...

# Check security headers
curl -sI "https://yoursite.com/" | grep -iE "^(Strict-Transport|X-Frame|X-Content-Type|Content-Security|Referrer-Policy|Permissions-Policy):"
# Expected: all headers present

# Check cookie flags
curl -sI "https://yoursite.com/" | grep -i "set-cookie"
# Expected: Secure; HttpOnly; SameSite=Lax on all cookies
```

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| HTTPS redirect rule | 15 min | -- |
| Security headers (non-CSP) | 30 min | -- |
| Cookie flag configuration | 15 min | -- |
| CSP: initial Report-Only deployment | 30 min | $75 |
| CSP: tuning based on console violations | 1--2 hours | $150--300 |
| CSP: switch to enforcing mode | 15 min | -- |
| Verification | 30 min | -- |
| **Total** | **3--5 hours** | **$450--750** |

The CSP tuning is the bulk of the effort. Sites with many third-party scripts (analytics, maps, fonts, embeds) require more tuning. Simple brochure sites with minimal third-party resources can complete CSP tuning in under an hour.

---

*Previous: [Chapter 5 -- Remove Version Fingerprints](05-remove-version-fingerprints.md) | Next: [Chapter 7 -- Protect File Uploads](07-protect-file-uploads.md)*
