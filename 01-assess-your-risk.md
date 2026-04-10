# Chapter 1: Assess Your Risk

Before you fix anything, you need to know what you are working with. This chapter helps you identify your Kentico version, check what is exposed to the public internet, and understand how much risk your site carries based on the features it uses.

---

## What Is This Issue

Every Kentico site has a version number and a set of features that are enabled. The version determines which known vulnerabilities apply. The enabled features determine how large your attack surface is. And the way your server is configured determines whether those attack surfaces are accessible from the public internet.

Most site owners do not know their exact Kentico version or hotfix level. Many do not know whether their admin interface is publicly accessible. This chapter gives you the tools to find out in minutes.

## Why It Matters to Your Business

If you do not know your version, you cannot know which security patches apply. If you do not know what is exposed, you cannot prioritize what to fix. Running through this assessment is the difference between guessing and knowing -- and it takes less than an hour.

---

## Step 1: Identify Your Kentico Version

### Method A: Admin Panel (if you have access)

Log into the Kentico admin panel. The version number is displayed in the **top bar** behind the **question mark icon** (titled "Open Help toolbar"). It shows the version in a format like `v8.2.50` or `v12.0.103`.

Note: the **System > System information** page exists across all versions but shows server and environment details (machine name, ASP.NET account, ASP.NET version, application pool, trust level, your IP address) -- not the Kentico version itself.

### Method B: Meta Generator Tag (from any browser)

Open your website in a browser, right-click the page, and select "View Page Source." Search for `generator`:

```html
<meta name="generator" content="Kentico CMS 8.2 (build 8.2.5816)" />
```

If this tag is present, it tells you the exact version, build number, and sometimes the license type. Not all sites have this -- it can be disabled in Kentico settings. If you find it, removing it is covered in [Chapter 5](05-remove-version-fingerprints.md).

### Method C: GetDocLink Redirect (from a browser or curl)

Navigate to:

```
https://yoursite.com/CMSPages/GetDocLink.ashx?link=test
```

If the endpoint is active, it redirects to a Kentico documentation URL that includes the version:

```
https://devnet.kentico.com/docs?version=10.0&link=test
```

The `version=10.0` parameter reveals your major version. Test with curl:

```bash
curl -s -o /dev/null -w "%{redirect_url}" "https://yoursite.com/CMSPages/GetDocLink.ashx?link=test"
```

### Method D: Response Headers and Cookies

Some Kentico versions set cookies or headers that reveal the platform:

- `CMSPreferredCulture` cookie -- indicates Kentico
- `CMSCookieLevel` cookie -- indicates Kentico with cookie level configuration
- `CMSCurrentTheme` cookie -- reveals the active theme name
- `X-Powered-By: ASP.NET` header -- confirms the technology stack

These do not give you the exact version but confirm the platform is Kentico on ASP.NET.

### Method E: Automated Scan

Run the **Kentico Site Advisor** at [kentico-site-advisor.com](https://kentico-site-advisor.com). It performs all of the above checks automatically and produces a report with your detected version, exposed endpoints, and a hardening checklist mapped to this playbook.

---

## Step 2: Quick Exposure Self-Check

Run these commands from any machine with `curl` installed. Replace `yoursite.com` with your actual domain. Each check takes seconds.

### Admin Login Page

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/logon.aspx"
```

| Result | Meaning                                                                                              |
| ------ | ---------------------------------------------------------------------------------------------------- |
| `200`  | Admin login is publicly accessible -- **fix immediately** ([Chapter 2](02-lock-down-admin-paths.md)) |
| `302`  | Redirects somewhere -- may still be reachable at the redirect target                                 |
| `403`  | Blocked -- good                                                                                      |
| `404`  | Not found -- good                                                                                    |

### Staging Service (Critical RCE Target)

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/Staging/SyncServer.asmx"
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/SyncServer.asmx"
```

| Result | Meaning                                                                                             |
| ------ | --------------------------------------------------------------------------------------------------- |
| `200`  | Staging service is exposed -- **critical risk** ([Chapter 3](03-neutralize-the-staging-service.md)) |
| `404`  | Not found -- good                                                                                   |

### Installation Wizard

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSInstall/install.aspx"
```

| Result | Meaning                                                                                               |
| ------ | ----------------------------------------------------------------------------------------------------- |
| `200`  | Installation wizard is accessible -- **critical risk** ([Chapter 10](10-clean-up-unused-features.md)) |
| `404`  | Not found -- good                                                                                     |

### Admin Dashboard and CMS Modules

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/Admin/"
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSDesk/"
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSSiteManager/"
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSModules/"
```

Any `200` or `302` response from a non-admin IP means these paths are publicly reachable and should be IP-restricted ([Chapter 2](02-lock-down-admin-paths.md)).

### Version Disclosure Endpoints

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/GetDocLink.ashx?link=test"
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/GetCMSVersion.aspx"
```

A `200` or `302` response means your version is discoverable ([Chapter 5](05-remove-version-fingerprints.md)).

---

## Reading Your Kentico Site Advisor Report

If you ran the Kentico Site Advisor (Method E above), your report contains four security health categories, a hardening posture checklist, and a migration recommendation. Here is what each finding means and exactly where to find the fix.

### Security Health: Admin Area Protection

| Report Finding                                                    | What It Means                                                                                                                                                                       | Fix                                                                                                                                                                                                |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Public CMS installer page** (CVE-2017-17736)                    | The installation wizard at `/CMSInstall/install.aspx` is reachable. On affected versions, anyone can create an admin account.                                                       | Delete or block the `/CMSInstall/` directory. [Chapter 10](10-clean-up-unused-features.md)                                                                                                         |
| **Public CMS admin modules or content uploader** (CVE-2025-32370) | `/CMSModules/` or `/CMSPages/ContentUploader.ashx` responds publicly. Attackers can reach admin module pages and potentially exploit the ZIP extension bypass to upload web shells. | IP-restrict all `/CMSModules/` paths. Disable script execution in upload dirs. Restrict allowed file extensions. [Chapter 2](02-lock-down-admin-paths.md), [Chapter 7](07-protect-file-uploads.md) |
| **Known default user can sign in with no password**               | The tool tried logging in as `administrator`, `andy`, or `admin` with an empty password and succeeded. Your admin interface has an account with no password.                        | Change the password immediately or disable the account. Audit all admin accounts. [Chapter 10](10-clean-up-unused-features.md)                                                                     |
| **Admin paths are reachable from the internet**                   | One or more of `/CMSPages/logon.aspx`, `/Admin/`, `/CMSDesk/`, `/CMSSiteManager/`, `/CMSPages/Scheduler.aspx` returned HTTP 200 from the public internet.                           | IP-restrict all admin paths using URL Rewrite, Cloudflare WAF rules, or Azure access restrictions. [Chapter 2](02-lock-down-admin-paths.md)                                                        |

### Security Health: Content Sync and Staging

| Report Finding                                                          | What It Means                                                                                                                                | Fix                                                                                                                                                        |
| ----------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Remote code execution risk -- staging sync service** (CVE-2019-10068) | `/CMSPages/Staging/SyncServer.asmx` or `/CMSPages/SyncServer.asmx` is reachable. A Metasploit module exists for this CVSS 9.8 vulnerability. | Block the endpoint, remove the staging DLL, disable staging in settings. [Chapter 3](03-neutralize-the-staging-service.md)                                 |
| **Authentication bypass -- advanced login check** (CVE-2025-2746)       | Same endpoint is reachable. The empty-digest auth bypass means no credentials are needed.                                                    | Same fix as above. [Chapter 3](03-neutralize-the-staging-service.md)                                                                                       |
| **Authentication bypass -- missing password check** (CVE-2025-2747)     | Same endpoint is reachable. A request without a password element bypasses verification entirely.                                             | Same fix as above. [Chapter 3](03-neutralize-the-staging-service.md)                                                                                       |
| **Sensitive file access after a bypass** (CVE-2025-2749)                | Staging endpoint is reachable. After bypassing auth, path traversal can write a web shell to the web root.                                   | Same fix as above, plus restrict file system write permissions. [Chapter 3](03-neutralize-the-staging-service.md), [Chapter 7](07-protect-file-uploads.md) |

All four staging CVEs are resolved by the same action: block the `SyncServer.asmx` endpoint. One fix, four critical CVEs eliminated.

### Security Health: Platform Surface Exposure

| Report Finding                                                         | What It Means                                                                                                                                                                                                                        | Fix                                                                                                                                                               |
| ---------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Public REST service exposure**                                       | `/rest/` returns HTTP 200 or 401. The REST API is reachable from the internet.                                                                                                                                                       | IP-restrict the `/rest/` path. [Chapter 2](02-lock-down-admin-paths.md)                                                                                           |
| **Public Kentico version disclosure**                                  | `/CMSPages/GetCMSVersion.aspx` or the `GetDocLink.ashx` redirect reveals your exact Kentico version.                                                                                                                                 | Block `GetDocLink.ashx` and `GetCMSVersion.aspx`. [Chapter 5](05-remove-version-fingerprints.md)                                                                  |
| **Public error log endpoint exposure**                                 | `/elmah.axd` is reachable. This exposes stack traces, database connection details, and internal paths.                                                                                                                               | Block `/elmah.axd` in the admin path rule. [Chapter 2](02-lock-down-admin-paths.md)                                                                               |
| **Potential denial-of-service via resource handler** (CVE-2022-32387)  | `/CMSPages/GetResource.ashx` is publicly reachable. Note: this handler serves CSS/JS for the public site, so blocking it will break the site. The DoS risk is low priority compared to other issues.                                 | Accept the risk (this handler must stay open for the site to work) or place a WAF in front to rate-limit it. [Chapter 9](09-add-a-web-application-firewall.md)    |
| **SEO spam or cloaking -- search vs browser mismatch** (Campaign 2022) | The tool compared your homepage title as seen by a normal browser vs. Googlebot. They differ, which suggests injected SEO spam visible only to search engines.                                                                       | Your site may be compromised. Follow the compromise detection and cleanup steps. [Chapter 11](11-detect-compromise-and-malware.md)                                |
| **Suspicious public file or script paths** (Campaign 2023)             | `/CMSInlineControls/DocumentAttachments.ashx` is reachable, or known web shell files (`WebPartZone.ashx`, `help.aspx`, `xoso.aspx`) were found. If web shell files are present, the tool marks the site as **possibly compromised**. | Block the handler path. If web shells were detected, follow the full compromise response procedure immediately. [Chapter 11](11-detect-compromise-and-malware.md) |

### Security Health: File Upload and Script Protection

| Report Finding                                                          | What It Means                                                                                                                                                                                                                            | Fix                                                                                                                                                                                                                              |
| ----------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Stored script injection risk via file handlers** (CVE-2025-2748)      | Both `/CMSPages/GetResource.ashx` and `/CMSModules/Content/CMSDesk/MultiFileUploader.ashx` are publicly reachable, enabling a stored XSS chain.                                                                                          | IP-restrict `/CMSModules/` paths (blocks the uploader). [Chapter 2](02-lock-down-admin-paths.md), [Chapter 7](07-protect-file-uploads.md)                                                                                        |
| **Admin-panel file upload script injection risk** (CVE-2019-19493)      | `/CMSModules/` is publicly reachable. The admin file upload UI can be used for XSS.                                                                                                                                                      | IP-restrict `/CMSModules/` paths. [Chapter 2](02-lock-down-admin-paths.md)                                                                                                                                                       |
| **Legacy script injection risk in CMS** (CVE-2020-24794)                | `/CMSModules/` is publicly reachable. Older CMS module pages have XSS vulnerabilities.                                                                                                                                                   | IP-restrict `/CMSModules/` paths. [Chapter 2](02-lock-down-admin-paths.md)                                                                                                                                                       |
| **Unauthorized access to media library tools** (CVE-2019-12102)         | `/CMSModules/MediaLibrary/.../Tabs_Media.aspx` is reachable without authentication. Anyone can browse, upload, and manage files in your media library.                                                                                   | IP-restrict `/CMSModules/` paths. Configure media library permissions. Disable script execution in media directories. [Chapter 7](07-protect-file-uploads.md)                                                                    |
| **Unrestricted file upload via media library handler** (CVE-2018-19453) | `/CMSModules/MediaLibrary/CMSPages/Authenticated/MultiFileUploader.ashx` is reachable. On Kentico versions below 11.0.45, file type restrictions are not enforced, allowing upload of `.aspx` web shells. Exploited in the wild in 2026. | Apply final hotfix. IP-restrict `/CMSModules/` paths. Disable script execution in upload directories. [Chapter 2](02-lock-down-admin-paths.md), [Chapter 4](04-apply-final-hotfixes.md), [Chapter 7](07-protect-file-uploads.md) |

### Infrastructure and Hardening Posture

| Report Warning                                        | What It Means                                                                                                                 | Fix                                                                                                                           |
| ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| **HTTPS is not in use**                               | Your site loads over plain HTTP. All traffic is unencrypted.                                                                  | Install an SSL certificate and force HTTPS redirect. [Chapter 6](06-enforce-https-and-security-headers.md)                    |
| **HTTP does not redirect to HTTPS**                   | Your site has HTTPS but does not redirect HTTP visitors to it. Cookies may be transmitted in plain text on the first request. | Add an HTTP-to-HTTPS redirect rule as the first URL Rewrite rule. [Chapter 6](06-enforce-https-and-security-headers.md)       |
| **HSTS header missing**                               | No `Strict-Transport-Security` header. Browsers can be tricked into connecting over HTTP.                                     | Add the HSTS header in `web.config`. [Chapter 6](06-enforce-https-and-security-headers.md)                                    |
| **Clickjacking protection missing**                   | No `X-Frame-Options` header. Your site can be embedded in an iframe on an attacker's page.                                    | Add `X-Frame-Options: SAMEORIGIN`. [Chapter 6](06-enforce-https-and-security-headers.md)                                      |
| **MIME sniffing protection missing**                  | No `X-Content-Type-Options` header. Browsers may interpret uploaded files as executable content.                              | Add `X-Content-Type-Options: nosniff`. [Chapter 6](06-enforce-https-and-security-headers.md)                                  |
| **Content Security Policy missing**                   | No CSP header. Injected scripts can run unrestricted.                                                                         | Add a Content-Security-Policy header. Start in Report-Only mode. [Chapter 6](06-enforce-https-and-security-headers.md)        |
| **Referrer-Policy header missing**                    | No control over what URL information is shared when visitors click links to other sites.                                      | Add `Referrer-Policy: strict-origin-when-cross-origin`. [Chapter 6](06-enforce-https-and-security-headers.md)                 |
| **Cookies missing Secure flag**                       | Session cookies are sent over both HTTP and HTTPS. They can be intercepted on unencrypted connections.                        | Set `requireSSL="true"` on cookies in `web.config`. [Chapter 6](06-enforce-https-and-security-headers.md)                     |
| **Cookies missing HttpOnly flag**                     | Cookies are accessible to JavaScript. An XSS vulnerability can steal session tokens.                                          | Set `httpOnlyCookies="true"` in `web.config`. [Chapter 6](06-enforce-https-and-security-headers.md)                           |
| **Cookies missing SameSite attribute**                | Cookies are sent on cross-site requests, enabling CSRF attacks.                                                               | Set `cookieSameSite="Lax"` in `web.config`. [Chapter 6](06-enforce-https-and-security-headers.md)                             |
| **Wildcard CORS policy**                              | `Access-Control-Allow-Origin: *` allows any website to make requests to yours.                                                | Remove the wildcard CORS header. [Chapter 6](06-enforce-https-and-security-headers.md)                                        |
| **Server header discloses stack details**             | The `Server` header reveals IIS version (e.g., `Microsoft-IIS/10.0`).                                                         | Add `removeServerHeader="true"` to request filtering. [Chapter 5](05-remove-version-fingerprints.md)                          |
| **X-Powered-By header discloses stack details**       | `X-Powered-By: ASP.NET` confirms the technology stack.                                                                        | Remove the header in `web.config` custom headers. [Chapter 5](05-remove-version-fingerprints.md)                              |
| **X-AspNet-Version header discloses runtime version** | `X-AspNet-Version: 4.0.30319` reveals the exact .NET Framework version.                                                       | Set `enableVersionHeader="false"` on `httpRuntime`. [Chapter 5](05-remove-version-fingerprints.md)                            |
| **Meta generator tag is present**                     | `<meta name="generator" content="Kentico CMS ...">` in the HTML source reveals version and build.                             | Remove via code in the master page or strip with an IIS outbound rewrite rule. [Chapter 5](05-remove-version-fingerprints.md) |
| **"Powered by Kentico" text is present**              | Footer text or badge identifies the CMS.                                                                                      | Edit the page template to remove the attribution text. [Chapter 5](05-remove-version-fingerprints.md)                         |
| **Error pages may expose stack traces**               | Requesting a nonexistent `.aspx` page returns an ASP.NET error page with stack trace and internal paths.                      | Configure custom error pages in `web.config`. [Chapter 6](06-enforce-https-and-security-headers.md)                           |
| **/App_Data/ appears publicly accessible**            | The `/App_Data/` directory is browsable from the web. This may expose configuration files and logs.                           | Block directory browsing. Add a URL Rewrite rule or directory-level `web.config`. [Chapter 7](07-protect-file-uploads.md)     |
| **/BizFormFiles/ appears publicly accessible**        | The `/BizFormFiles/` directory is browsable. Form file uploads may be downloadable.                                           | Block directory browsing. Disable script execution in this directory. [Chapter 7](07-protect-file-uploads.md)                 |

### Migration Recommendation

The report ends with one of three recommendations based on detected site features:

| Recommendation | What It Means                                                                                                                                    | Action                                                                                                                  |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------- |
| **HARDEN**     | Your site is a content/brochure site with no high-risk features. Hardening is the rational investment.                                           | Follow this playbook, Chapters 2--14.                                                                                   |
| **MIGRATE**    | The tool detected e-commerce, user login/membership, or marketing automation features that cannot be adequately secured on unsupported software. | Read [Chapter 15](15-the-migration-decision.md) for the decision framework and cost comparison.                         |
| **REVIEW**     | The tool could not conclusively classify your site, or it found a mix of signals.                                                                | Manually review the feature inventory in Step 3 below and use the [Chapter 15](15-the-migration-decision.md) checklist. |

---

## Step 3: Understand Your Attack Surface

Not all Kentico sites carry the same risk. A brochure site with static pages has a very different profile from an e-commerce site with user accounts and payment processing. The attack surface depends on which features are active.

### Low Risk: Render-Only Features

These features read from the database and output HTML. No user input is processed beyond the URL itself:

- Content pages (Portal Engine or MVC)
- Media libraries (public file delivery via `/getmedia/` or `/CMSPages/GetFile.ashx`)
- Navigation, menus, breadcrumbs, sitemaps
- Multilingual content
- Output caching

**Verdict:** Safe to run indefinitely. No public-facing vulnerability has ever targeted the page rendering pipeline.

### Moderate Risk: Input-Accepting Features

These features accept data from anonymous visitors:

- **BizForms** (contact forms, inquiry forms) -- the form handler processes POST data, validates fields, stores to database, may send email
- **Site search** (Smart Search or SQL search) -- processes search queries
- **Newsletter subscription** -- accepts email addresses

**Verdict:** Acceptable for a brochure site with hardening. Add CAPTCHA, restrict file uploads on forms, enable rate limiting. See [Chapter 8](08-harden-forms-and-inputs.md).

### High Risk: Migrate Away From These

These features handle sensitive data or complex transactions:

- **E-commerce** -- payment processing requires PCI-DSS compliance, which is effectively impossible on unsupported software
- **User registration and login** -- the authentication stack (password hashing, session management) is too critical for an unsupported framework
- **Online marketing / EMS** -- tracking, contact management, and personalization create GDPR liability and are functionally inferior to modern tools
- **Content staging** -- the primary target of every critical Kentico CVE

**Verdict:** If you are running any of these on Kentico 8--12, plan a migration. See [Chapter 15](15-the-migration-decision.md) for the decision framework.

---

## The "Safe to Stay" Profile

A site is a good candidate for hardening (rather than migration) if **all** of the following are true:

1. The site is content-driven: pages, articles, team, services, gallery, downloads
2. Forms are limited to contact/inquiry (BizForms) with no file uploads or only safe types (PDF, images)
3. No public user accounts or login functionality
4. No e-commerce or payment processing
5. No marketing automation, contact tracking, or personalization
6. Content staging is not used (or can be disabled)
7. The admin interface can be IP-restricted or VPN-gated
8. The hosting infrastructure can be upgraded to current Windows Server and SQL Server
9. The final hotfix for the Kentico version is applied

If your site checks all nine boxes, the rational investment is hardening -- not migration. This playbook walks you through every step.

---

## Effort Estimate

| Task                                          | Time           |
| --------------------------------------------- | -------------- |
| Version identification                        | 15 minutes     |
| Exposure self-check (curl commands)           | 30 minutes     |
| Attack surface assessment (feature inventory) | 30--60 minutes |
| **Total**                                     | **1--2 hours** |

---

_Previous: [Introduction](00-introduction.md) | Next: [Chapter 2 -- Lock Down Admin Paths](02-lock-down-admin-paths.md)_
