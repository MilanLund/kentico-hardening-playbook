# Chapter 2: Lock Down Admin Paths

This is the single most impactful hardening measure you can take. Almost every known Kentico vulnerability targets a path that starts with `/CMS`, `/Admin`, or another internal endpoint. Blocking public access to these paths neutralizes the majority of the attack surface in one move.

---

## What Is This Issue

Kentico CMS has a web-based administration interface that content editors and administrators use to manage the site. This interface lives at predictable URL paths like `/CMSPages/logon.aspx`, `/Admin/`, `/CMSDesk/`, `/CMSModules/`, and `/CMSSiteManager/`. By default, these paths are accessible to anyone on the internet.

Public visitors to your website never need to reach these paths. They exist solely for your internal team. When they are publicly accessible, attackers can probe for vulnerabilities, attempt brute-force login, or directly exploit known CVEs that target these endpoints.

## Why It Matters to Your Business

Every critical Kentico CVE -- the staging service RCE (CVSS 9.8), the installation wizard takeover (CVSS 9.8), the media library exposure (CVSS 9.1), the authentication bypasses -- targets an admin or internal CMS path. If these paths are not reachable from the public internet, the majority of Kentico attack paths disappear immediately.

In the 2022 and 2023 real-world attack campaigns against Kentico sites, the initial access vector was always an exposed internal endpoint. Sites where admin paths were IP-restricted were not compromised.

Think of it this way: your website has a front door (the public pages visitors see) and a back door (the admin interface). Right now, both doors are wide open to the street. This chapter closes the back door to everyone except your team.

## Who Is Affected

All Kentico versions 8 through 12. This is not a version-specific vulnerability -- it is a configuration issue that applies universally.

---

## What to Block vs. What to Keep

Not all `/CMS*` paths can be blocked. Some are required for the public-facing website to function.

### Paths to BLOCK or IP-Restrict

| Path | Purpose | Why Block It |
|------|---------|-------------|
| `/CMSPages/logon.aspx` | Admin login page | Prevents brute-force attacks and credential stuffing |
| `/CMSPages/Staging/SyncServer.asmx` | Staging service | Primary RCE target; block for everyone per [Chapter 3](03-neutralize-the-staging-service.md), not just admins |
| `/CMSPages/SyncServer.asmx` | Staging service (alternate path) | Same as above |
| `/CMSPages/Scheduler.aspx` | Scheduled task execution | Internal function, no public purpose |
| `/CMSPages/GetDocLink.ashx` | Documentation redirect | Leaks version information |
| `/CMSPages/GetCMSVersion.aspx` | Version endpoint | Returns Kentico version / build information |
| `/CMSPages/WebAnalyticsService.asmx` | Analytics web service | Internal tracking service |
| `/CMSModules/*` | Admin modules | XSS vectors, media library exposure |
| `/CMSAdminControls/*` | Admin controls | Internal admin UI |
| `/CMSInlineControls/*` | Inline admin controls | 2023 web shell attack vector |
| `/CMSInstall/*` | Installation wizard | Admin account creation (CVE-2017-17736) |
| `/CMSDesk/*` | Content editing interface | Full CMS editing access |
| `/CMSSiteManager/*` | Site manager interface | Full CMS configuration access |
| `/Admin/*` | Admin dashboard | Main admin entry point |
| `/rest/*` | REST API | API exposure |
| `/elmah.axd` | Error log viewer | Exposes stack traces and system info |

### Paths to KEEP Accessible

These paths serve content to public visitors and must remain open:

| Path | Purpose |
|------|---------|
| `/CMSPages/GetResource.ashx` | Serves CSS and JavaScript files |
| `/CMSPages/GetFile.ashx` | Serves document attachments |
| `/CMSPages/PortalTemplate.aspx` | Portal Engine page rendering |
| `/getattachment/*` | Document attachment delivery |
| `/getmedia/*` | Media library file delivery |
| `/<SiteName>/media/*` | Media library direct file access |

---

## How to Fix It

### Option A: Windows Server / IIS (VPS, On-Premises)

Add an IIS URL Rewrite rule in your site's `web.config`. This rule blocks admin paths for any IP address not in your whitelist.

**Important:** Do **not** rely on this admin rule to protect `SyncServer.asmx`. If you do not use staging, block `SyncServer.asmx` for **everyone** using the standalone rule from [Chapter 3](03-neutralize-the-staging-service.md), placed **before** the admin rule.

Place this inside `<system.webServer><rewrite><rules>`:

```xml
<rule name="Block CMS Admin Paths" stopProcessing="true">
  <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/GetCMSVersion\.aspx|CMSPages/WebAnalyticsService\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/|elmah\.axd)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{REMOTE_ADDR}" pattern="^(YOUR_ADMIN_IP_1|YOUR_ADMIN_IP_2)$" negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

**Replace** `YOUR_ADMIN_IP_1` and `YOUR_ADMIN_IP_2` with your actual admin IP addresses. Escape dots in IPs with backslashes in the regex (e.g., `203\.0\.113\.10`). Separate multiple IPs with `|`.

**Important:** If you are also blocking `SyncServer.asmx` as in [Chapter 3](03-neutralize-the-staging-service.md), place the staging block rule **first**, then this admin rule, then any broader rewrite rules.

The rule returns a `404 Not Found` rather than `403 Forbidden` -- this avoids confirming to attackers that the path exists.

### Option B: Azure App Service (PaaS)

On Azure App Service, the `{REMOTE_ADDR}` variable may show the Azure load balancer's IP instead of the real client IP. Use the `X-Forwarded-For` header instead:

As on IIS, keep `SyncServer.asmx` in its own unconditional block rule from [Chapter 3](03-neutralize-the-staging-service.md). Do not fold staging into the IP-allowlisted admin rule.

```xml
<rule name="Block CMS Admin Paths" stopProcessing="true">
  <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/GetCMSVersion\.aspx|CMSPages/WebAnalyticsService\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/|elmah\.axd)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{HTTP_X_FORWARDED_FOR}" pattern="^(YOUR_ADMIN_IP_1|YOUR_ADMIN_IP_2)" negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

Note the `^` anchor without `$` -- the `X-Forwarded-For` header may contain multiple IPs in a comma-separated chain, so you match at the start only.

For a more robust setup, place **Azure Front Door** with a WAF policy in front of the App Service and lock the App Service to accept traffic only from Azure Front Door (see [Chapter 13](13-azure-specific-hardening.md)).

### Option C: Behind Cloudflare

If your site is behind Cloudflare, you can use WAF custom rules (up to 5 on the free tier) to block admin paths:

1. Go to **Security > WAF > Custom rules** in the Cloudflare dashboard.
2. Create a new rule:
   - **Name:** Block Kentico admin paths
   - **Expression:** `(http.request.uri.path contains "/CMSPages/logon" or http.request.uri.path contains "/CMSPages/GetCMSVersion" or http.request.uri.path contains "/CMSModules/" or http.request.uri.path contains "/CMSDesk/" or http.request.uri.path contains "/CMSSiteManager/" or http.request.uri.path contains "/Admin/" or http.request.uri.path contains "/CMSInstall/" or http.request.uri.path contains "/CMSInlineControls/")`
   - **Action:** Block
3. To allow your admin IP, add an exception condition: `and not ip.src in {YOUR_ADMIN_IP}`

Cloudflare's free tier limits you to 5 custom rules. You can combine multiple path conditions into a single rule as shown above. For more granular control, Cloudflare Pro ($20/month) provides additional rules and the full managed WAF ruleset.

Block `SyncServer.asmx` in a **separate** Cloudflare rule with no IP exception, following [Chapter 3](03-neutralize-the-staging-service.md).

**Important:** Even with Cloudflare in front, keep the `web.config` URL Rewrite rules as a backup. If someone discovers your origin server IP and bypasses Cloudflare, the IIS-level rules still protect you.

### Option D: VPN or Mesh VPN (No Public IP Needed)

Options A--C all require you to know your admin's public IP address. That breaks down when editors work from home on dynamic ISPs, when your team is distributed, or when an agency manages the site from rotating IPs. A VPN sidesteps the problem entirely: the admin interface is only reachable through a private tunnel, never from the public internet.

**Tailscale (easiest, free for up to 3 users):**

[Tailscale](https://tailscale.com/) is a mesh VPN built on WireGuard that requires zero network configuration. Each device gets a stable private IP in the `100.x.y.z` range.

1. Install Tailscale on the Windows Server hosting your Kentico site.
2. Install Tailscale on each admin's device (Windows, Mac, iOS, Android).
3. All devices join the same Tailscale network ("tailnet"). The server gets a stable IP like `100.64.0.1`.
4. Update the IIS URL Rewrite rule to whitelist the Tailscale CGNAT range:

```xml
<rule name="Block CMS Admin Paths" stopProcessing="true">
  <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/GetCMSVersion\.aspx|CMSPages/WebAnalyticsService\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/|elmah\.axd)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{REMOTE_ADDR}" pattern="^100\.(6[4-9]|[7-9][0-9]|1[0-2][0-7])\." negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

5. Admins connect to Tailscale, then access the site using the server's Tailscale IP (e.g., `https://100.64.0.1/Admin/`) or a [MagicDNS](https://tailscale.com/kb/1081/magicdns/) hostname.

**WireGuard (self-hosted, free, no third-party dependency):**

If you prefer not to use a hosted service, set up a WireGuard tunnel directly on the server:

1. Install WireGuard on the server and generate a keypair.
2. Assign the server a tunnel IP (e.g., `10.0.0.1/24`).
3. Generate a config file for each admin with a unique tunnel IP (e.g., `10.0.0.2`, `10.0.0.3`).
4. Update the URL Rewrite rule to whitelist your tunnel subnet:

```xml
<add input="{REMOTE_ADDR}" pattern="^10\.0\.0\." negate="true" />
```

5. Admins import the WireGuard config into the WireGuard app, connect, and access the admin via the tunnel IP.

**Traditional VPN (Windows Server RRAS, OpenVPN, corporate VPN):**

If you already have a VPN into your office or data center network, the simplest approach is to whitelist the VPN subnet in the URL Rewrite rule. Admins connect to the existing VPN, then access the site through the internal network. No additional software needed beyond the VPN client they already use.

**Key benefit:** The admin interface is completely invisible from the public internet. No IP whitelist to maintain, no dependency on a static ISP-assigned IP. Works for remote editors, distributed teams, and any network.

**Trade-off:** Every admin must install and connect to the VPN/mesh before editing content. This adds a step to the workflow -- but it is the same step that most corporate environments already require for accessing internal tools.

### Option E: Cloudflare Zero Trust Access (No VPN, No Static IP)

If your site is already on Cloudflare (or you are adding it for WAF/CDN per [Chapter 9](09-add-a-web-application-firewall.md)), Cloudflare Zero Trust Access provides identity-based protection for admin paths without requiring a VPN or a static IP.

Instead of checking the visitor's IP address, Cloudflare inserts an authentication gate in front of the admin paths. Before any request reaches your server, the visitor must verify their identity -- typically via a one-time code sent to their email. Only verified users on your allow list can proceed.

**Setup:**

1. Ensure your site is proxied through Cloudflare (orange cloud icon on the DNS record).
2. Go to the [Cloudflare Zero Trust dashboard](https://one.dash.cloudflare.com/) and create a free account if you have not already.
3. Navigate to **Access > Applications** and click **Add an application**.
4. Choose **Self-hosted**.
5. Configure the application:
   - **Application name:** Kentico Admin
   - **Session Duration:** 24 hours (or your preference)
   - **Application domain:** `yoursite.com`
   - Add multiple path rules to cover admin paths:
     - `/Admin/*`
     - `/CMSPages/logon.aspx`
     - `/CMSPages/GetCMSVersion.aspx`
     - `/CMSDesk/*`
     - `/CMSSiteManager/*`
     - `/CMSModules/*`
     - `/CMSInstall/*`
     - `/CMSInlineControls/*`
     - `/CMSPages/Scheduler.aspx`
     - `/rest/*`
6. Create an **Access Policy**:
   - **Policy name:** Allow team
   - **Action:** Allow
   - **Include rule:** Emails ending in `@yourcompany.com` (or list specific email addresses)
7. **Authentication method:** One-time PIN (the default -- Cloudflare sends a code to the user's email, no additional identity provider needed). You can also configure Google, Microsoft, or GitHub login if preferred.
8. Save and deploy.

When someone now visits `/Admin/` or `/CMSPages/logon.aspx`, Cloudflare shows a login screen. They enter their email, receive a one-time code, enter it, and only then does the request pass through to your server and the Kentico login page.

**Key benefit:** No VPN software to install. No static IP needed. Works from any device, any network, any location. The Cloudflare Zero Trust free plan supports up to 50 users. Admin paths are invisible to bots and scanners -- they see the Cloudflare authentication gate, never your actual login page.

**Trade-off:** Requires the site to be on Cloudflare DNS. Adds a second authentication step (Cloudflare login before Kentico login) -- but this is a security benefit, not a drawback. Path matching needs to cover all the Kentico admin paths listed above.

**Keep the `web.config` URL Rewrite rules as a fallback.** If someone bypasses Cloudflare by hitting the origin IP directly, the IIS-level rules still block access.

### Option F: IIS Client Certificate Authentication (Advanced)

For maximum security with a small number of technical admins, IIS can require a client SSL certificate to access admin paths. Without the correct certificate installed in the browser, the TLS handshake fails and the request never reaches the application. IP address is irrelevant.

**How it works:**

1. **Create a private Certificate Authority (CA):** Use OpenSSL or PowerShell to generate a self-signed root CA certificate.

```powershell
$rootCA = New-SelfSignedCertificate -Subject "CN=Kentico Admin CA" `
  -CertStoreLocation "Cert:\LocalMachine\My" `
  -KeyUsage CertSign,CRLSign -KeyLength 4096 `
  -NotAfter (Get-Date).AddYears(10) -FriendlyName "Kentico Admin CA"
```

2. **Issue client certificates** for each admin, signed by your CA:

```powershell
$clientCert = New-SelfSignedCertificate -Subject "CN=AdminName" `
  -Signer $rootCA -CertStoreLocation "Cert:\CurrentUser\My" `
  -KeyUsage DigitalSignature -NotAfter (Get-Date).AddYears(2) `
  -FriendlyName "AdminName - Kentico Admin"
```

3. Export each client certificate as `.pfx` and distribute to the corresponding admin for import into their browser.

4. **Install the root CA certificate** into the server's Trusted Root Certification Authorities store so IIS recognizes certificates signed by your CA.

5. **Configure IIS** to require client certificates on admin paths. In `applicationHost.config` (at `C:\Windows\System32\inetsrv\config\`), ensure the access section allows overrides:

```xml
<section name="access" overrideModeDefault="Allow" />
```

Then in your site's `web.config`, add `<location>` blocks for the admin paths:

```xml
<location path="Admin">
  <system.webServer>
    <security>
      <access sslFlags="Ssl,SslRequireCert" />
    </security>
  </system.webServer>
</location>

<location path="CMSDesk">
  <system.webServer>
    <security>
      <access sslFlags="Ssl,SslRequireCert" />
    </security>
  </system.webServer>
</location>
```

Repeat for `CMSSiteManager`, `CMSModules`, `CMSInstall`, `CMSPages/logon.aspx`, `CMSPages/GetCMSVersion.aspx`, etc.

Keep staging out of the client-certificate allowlist flow unless you intentionally use content staging. For most sites, `SyncServer.asmx` should still be blocked outright as in [Chapter 3](03-neutralize-the-staging-service.md).

Browsers without a valid client certificate will fail the TLS negotiation and receive a connection error -- the request never reaches the Kentico application.

**Key benefit:** Strongest possible authentication. Cryptographic proof of identity at the TLS layer. Works from any IP, any network.

**Trade-off:** Certificate management is complex: you must issue, distribute, install, and eventually revoke and renew certificates. Not practical for non-technical content editors. Requires `applicationHost.config` changes, which means this option is only available on servers you control (not Azure App Service). Best suited for a small number of technical admins or a server-to-server scenario.

### Which Option Fits Your Situation?

| Situation | Best Option |
|-----------|------------|
| Small team with a fixed office IP | Option A (IP whitelist) -- simplest, fastest |
| Remote editors with dynamic IPs, willing to install an app | Option D (Tailscale or WireGuard VPN) |
| Distributed team, no VPN, site already on Cloudflare | Option E (Cloudflare Zero Trust Access) |
| Adding Cloudflare anyway for WAF/CDN | Option E (combine with [Chapter 9](09-add-a-web-application-firewall.md)) |
| Azure App Service, no Cloudflare | Option B (`X-Forwarded-For`) + Azure Front Door access restrictions |
| Maximum security, few technical admins | Option F (client certificates) |
| Defense-in-depth (recommended) | Combine: VPN or Zero Trust as the primary gate + IP whitelist in `web.config` as the backup layer |

Options are not mutually exclusive. The strongest setup combines an access gate (VPN, Zero Trust, or client certificates) with the `web.config` URL Rewrite rule as a second layer. If the outer gate is ever bypassed, the IIS-level rule still blocks access.

---

## Verification

After applying the rules, verify from a non-admin IP address (or use a mobile phone on cellular data):

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/logon.aspx"
# Expected: 404

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/Admin/"
# Expected: 404

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSModules/"
# Expected: 404

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/Staging/SyncServer.asmx"
# Expected: 404

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/GetCMSVersion.aspx"
# Expected: 404
```

Then verify from your admin IP that the admin interface still works:

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/logon.aspx"
# Expected: 200 (login page loads)

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/GetCMSVersion.aspx"
# Expected: 200 (whitelisted IPs are not blocked by this rule)

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/Staging/SyncServer.asmx"
# Expected: 404 (staging remains blocked even for admins unless you explicitly use it)
```

Also confirm that the public-facing site still works -- pages load, images display, CSS/JS resources load. If the site breaks, check whether you accidentally blocked `/CMSPages/GetResource.ashx` or another path needed for public delivery.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| **Option A/B: IP whitelist (URL Rewrite)** | | |
| Identify admin IPs, write and test rule | 1--2 hours | $150--300 |
| Verify from non-admin IP | 30 min | -- |
| **Option C: Cloudflare WAF rules** | | |
| Create custom rules, test | 1 hour | $150 |
| **Option D: VPN / Mesh VPN** | | |
| Install Tailscale on server + admin devices | 1--2 hours | $150--300 |
| Update URL Rewrite rule for VPN subnet | 30 min | -- |
| WireGuard self-hosted setup (if not Tailscale) | 2--4 hours | $300--600 |
| **Option E: Cloudflare Zero Trust Access** | | |
| Configure Zero Trust application and policies | 1--2 hours | $150--300 |
| **Option F: Client certificate authentication** | | |
| Generate CA, issue certificates, configure IIS | 3--5 hours | $450--750 |

If you are also setting up Cloudflare or Azure Front Door as part of this step, add the WAF setup time from [Chapter 9](09-add-a-web-application-firewall.md).

---

*Previous: [Chapter 1 -- Assess Your Risk](01-assess-your-risk.md) | Next: [Chapter 3 -- Neutralize the Staging Service](03-neutralize-the-staging-service.md)*
