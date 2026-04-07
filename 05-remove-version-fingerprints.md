# Chapter 5: Remove Version Fingerprints

Your website may be broadcasting its exact software version, build number, and technology stack to anyone who looks. This information helps attackers choose the right exploit for your site.

---

## What Is This Issue

By default, Kentico and IIS include several pieces of identifying information in every page response: a meta tag in the HTML, HTTP response headers, cookie names, and even a documentation redirect handler that reveals the version number. Automated scanners routinely harvest this information to build lists of targets for known exploits.

When an attacker knows you are running "Kentico CMS 10.0 (build 10.0.4800)," they know exactly which CVEs apply, which hotfixes you are missing, and which Metasploit module to use. Removing these fingerprints does not fix the underlying vulnerabilities, but it makes your site much harder to target automatically.

## Why It Matters to Your Business

Security through obscurity is not a defense on its own -- but it significantly raises the bar for automated attacks. Botnet operators and mass-exploitation campaigns scan the internet for specific version strings. If your site does not match their signature, they move on to easier targets.

Removing fingerprints is fast, free, and has no functional impact on your site.

## Who Is Affected

All Kentico 8--12 installations. IIS and ASP.NET information headers apply to all ASP.NET applications.

---

## How to Fix It

### 1. Remove the Meta Generator Tag

Kentico can include a tag like this in every page:

```html
<meta name="generator" content="Kentico CMS 8.2 (build 8.2.5816) FREE LICENSE" />
```

There is no admin UI setting to disable the generator meta tag in Kentico 8--12. The **Settings > System > Output filter** page only contains XHTML and HTML formatting options. You need to remove the tag through code or an IIS rewrite rule.

**Method A: Code (recommended)**

Add this to your master page or page layout code-behind (`PortalTemplate.aspx.cs` or your custom master page):

```csharp
protected override void OnPreRender(EventArgs e)
{
    base.OnPreRender(e);
    var generator = Page.Header.Controls.OfType<HtmlMeta>()
        .FirstOrDefault(m => m.Name == "generator");
    if (generator != null)
        Page.Header.Controls.Remove(generator);
}
```

This removes the tag server-side before the page is sent to the browser.

**Method B: IIS outbound rewrite rule**

If you cannot modify the application code, strip the tag at the IIS level. This approach requires no code changes. In `web.config` inside `<system.webServer><rewrite>`, add an outbound rule:

```xml
<outboundRules>
  <rule name="Remove generator meta tag">
    <match filterByTags="None" pattern="&lt;meta name=&quot;generator&quot;[^&gt;]*&gt;" />
    <action type="Rewrite" value="" />
  </rule>
</outboundRules>
```

### 2. Remove the Server Header

IIS sends `Server: Microsoft-IIS/10.0` with every response.

In `web.config` inside `<system.webServer><security>`:

```xml
<security>
  <requestFiltering removeServerHeader="true" />
</security>
```

### 3. Remove the X-Powered-By Header

ASP.NET sends `X-Powered-By: ASP.NET` by default.

In `web.config` inside `<system.webServer><httpProtocol><customHeaders>`:

```xml
<httpProtocol>
  <customHeaders>
    <remove name="X-Powered-By" />
  </customHeaders>
</httpProtocol>
```

### 4. Remove the X-AspNet-Version Header

ASP.NET sends `X-AspNet-Version: 4.0.30319` revealing the .NET Framework version.

In `web.config` inside `<system.web>`:

```xml
<system.web>
  <httpRuntime enableVersionHeader="false" />
</system.web>
```

### 5. Block GetDocLink.ashx

This handler redirects to Kentico's documentation site with the version number in the URL:

```
/CMSPages/GetDocLink.ashx?link=test → https://devnet.kentico.com/docs?version=10.0&link=test
```

This endpoint has no public-facing purpose. Block it via URL Rewrite (already covered by the admin path blocking rule in [Chapter 2](02-lock-down-admin-paths.md)) or delete the file from the server.

### 6. Remove "Powered by Kentico" Footer Text

Many Kentico templates include footer text like "Powered by Kentico CMS for ASP.NET" with a link to kentico.com. This is in the page template, not a system setting.

1. In the Kentico admin, edit your page template(s).
2. Find the footer web part or layout section.
3. Remove or replace the Kentico attribution text.

### 7. Review Kentico-Specific Cookies (Low Priority)

Kentico sets cookies like `CMSCookieLevel` and `CMSCurrentTheme` that reveal the platform. These are low-risk fingerprints (they only confirm "this is Kentico" without revealing the version), but if you want to be thorough:

- `CMSCookieLevel` -- controlled by Kentico's cookie consent settings. If you do not use Kentico's built-in cookie level system, you may be able to suppress it.
- `CMSCurrentTheme` -- reveals the theme name. Renaming the theme or suppressing this cookie requires custom code.

These are not worth significant effort unless you have already addressed all higher-priority items.

---

## Verification

After applying all changes, check from a browser or with curl:

```bash
# Check for generator meta tag
curl -s "https://yoursite.com/" | grep -i "generator"
# Expected: no output

# Check response headers
curl -sI "https://yoursite.com/" | grep -iE "^(Server|X-Powered-By|X-AspNet-Version):"
# Expected: no output

# Check GetDocLink
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/GetDocLink.ashx?link=test"
# Expected: 404
```

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Disable generator meta tag | 10 min | -- |
| Add web.config header removals | 15 min | -- |
| Block GetDocLink.ashx | 5 min | -- |
| Remove footer text | 15 min | -- |
| Verify all changes | 15 min | -- |
| **Total** | **1 hour** | **$150** |

---

*Previous: [Chapter 4 -- Apply Final Hotfixes](04-apply-final-hotfixes.md) | Next: [Chapter 6 -- Enforce HTTPS and Security Headers](06-enforce-https-and-security-headers.md)*
