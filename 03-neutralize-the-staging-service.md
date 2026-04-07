# Chapter 3: Neutralize the Staging Service

The Kentico staging service is the single most dangerous component in the entire application. It has been the target of multiple critical CVEs, active exploit campaigns, and is listed in CISA's Known Exploited Vulnerabilities catalog. If you do not use content staging -- and most sites do not -- this chapter shows you how to eliminate the risk entirely.

---

## What Is This Issue

Kentico has a feature called "content staging" that synchronizes content between environments -- for example, pushing content from a staging server to a production server. This feature uses a SOAP web service located at `/CMSPages/Staging/SyncServer.asmx` (or `/CMSPages/SyncServer.asmx` in older versions).

The problem is that this endpoint has been found to contain multiple critical vulnerabilities:

- **CVE-2019-10068 (CVSS 9.8):** An attacker can send a specially crafted request to the staging service that causes the server to execute arbitrary code. No authentication is required. The attacker's code runs with the permissions of the IIS application pool -- often enough to take over the entire server.

- **CVE-2025-2746 (CVSS 9.8):** When an attacker provides a non-existent username, the system returns an empty password hash instead of rejecting the request. The attacker can then craft credentials that match this empty hash and bypass authentication entirely.

- **CVE-2025-2747 (CVSS 9.8):** By sending a request with a valid username but no password element at all, the attacker triggers a code path that skips password verification entirely.

- **CVE-2025-2749 (CVSS 7.2):** After authenticating (or bypassing authentication using the above), an attacker can upload a file with a path traversal payload that places a web shell in the web root.

These vulnerabilities can be chained: bypass authentication (CVE-2025-2746) then upload a web shell via path traversal (CVE-2025-2749) for a complete unauthenticated remote code execution chain from the public internet.

## Why It Matters to Your Business

This is not theoretical. These vulnerabilities have been actively exploited:

- **CVE-2019-10068** is listed in CISA's Known Exploited Vulnerabilities (KEV) catalog, meaning U.S. federal agencies were required to patch it. A ready-to-use Metasploit module exists.
- In **2022**, a coordinated campaign used CVE-2019-10068 to compromise multiple Kentico sites, deploy web shells, and inject SEO spam that poisoned Google search results and got sites flagged by Google Safe Browsing.
- In **2023**, attackers used exposed Kentico endpoints to deploy persistent backdoors (malicious IIS modules) that survived server restarts.

If the staging service is reachable from the public internet, an attacker can take full control of your server -- read your database, modify your content, install persistent malware, pivot to your internal network, or use your server to attack others. The window from "found your site" to "full compromise" can be minutes.

## Who Is Affected

| CVE | Kentico 8 | Kentico 9 | Kentico 10 | Kentico 11 | Kentico 12 |
|-----|-----------|-----------|------------|------------|------------|
| CVE-2019-10068 | Not listed | All versions | < 10.0.52 | < 11.0.48 | < 12.0.15 |
| CVE-2025-2746 | Likely (shared architecture) | Likely | Likely | Likely | Likely |
| CVE-2025-2747 | Likely (shared architecture) | Likely | Likely | Likely | Likely |
| CVE-2025-2749 | Likely (shared architecture) | Likely | Likely | Likely | Likely |

CVE-2025-2746/2747/2749 were officially confirmed on Kentico Xperience 13 but the staging service code in versions 9--12 shares the same authentication architecture. Kentico 8 uses an older staging implementation but blocking the endpoint is the safe approach regardless.

---

## How to Fix It

You have two options, and they should be combined for defense-in-depth. If you do not use content staging (most sites do not), apply both.

> **Why not just disable staging in Kentico settings?** Kentico has a staging toggle at **Settings > Versioning & Synchronization > Staging** (consistent across K8--K12). Unchecking "Enable staging service" stops the application from *processing* staging tasks, but it does **not** unregister the `SyncServer.asmx` handler from IIS. The endpoint continues to respond to HTTP requests -- GET and POST -- even with staging "disabled." Since attackers only need the URL to be reachable, the settings toggle provides no security benefit and is not included as a hardening measure in this playbook.

### Option 1: Block the Endpoint at IIS Level

This is the fastest and most effective fix. Add a URL Rewrite rule to return 404 for any request to the staging service.

In your site's `web.config` inside `<system.webServer><rewrite><rules>`:

```xml
<rule name="Block SyncServer" stopProcessing="true">
  <match url="^CMSPages/(Staging/)?SyncServer\.asmx" />
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

This blocks both `/CMSPages/Staging/SyncServer.asmx` and `/CMSPages/SyncServer.asmx` for all visitors, with no IP exception. If you do not use staging, there is no reason to allow anyone to reach this endpoint.

**On Azure App Service:** The same `web.config` rule works identically.

**On Cloudflare:** Add a WAF custom rule blocking requests where `http.request.uri.path contains "SyncServer.asmx"` with action "Block."

### Option 2: Remove the Staging DLL

The staging service requires `Microsoft.Web.Services3.dll` in the `/bin` folder. Removing or renaming this file prevents the service from functioning -- and from being exploited.

1. Connect to your server (RDP, FTP, or Kudu on Azure App Service).
2. Navigate to the `/bin` folder of your Kentico site.
3. Rename `Microsoft.Web.Services3.dll` to `Microsoft.Web.Services3.dll.disabled`.
4. Restart the application pool or the App Service.

This is a belt-and-suspenders measure on top of the URL Rewrite rule. Even if the rewrite rule is accidentally removed, the DLL rename prevents the service from loading.

### If You Must Keep Staging Enabled

If you genuinely use content staging between environments:

1. **IP-restrict the endpoint** to only the IP addresses of your other Kentico environments:

```xml
<rule name="IP-Restrict SyncServer" stopProcessing="true">
  <match url="^CMSPages/(Staging/)?SyncServer\.asmx" />
  <conditions>
    <add input="{REMOTE_ADDR}" pattern="^(STAGING_SERVER_IP)$" negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

2. **Switch from username/password to X.509 certificate-based authentication.** The certificate auth path is not affected by CVE-2025-2746 or CVE-2025-2747.

3. **Remove write permissions** from the web root for the app pool identity. Grant write access only to specific directories (`/App_Data/`, media libraries). This limits the impact of CVE-2025-2749's path traversal -- the file write will fail if the destination is not writable.

---

## Verification

After applying your fix, verify the endpoint is no longer reachable:

```bash
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/Staging/SyncServer.asmx"
# Expected: 404

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/CMSPages/SyncServer.asmx"
# Expected: 404
```

If you removed the DLL, also verify:

```bash
curl -s "https://yoursite.com/CMSPages/Staging/SyncServer.asmx"
# Expected: 404 or a generic error, NOT a SOAP service description page
```

A SOAP service description page (mentioning "SyncWebService" or "ProcessSynchronizationTaskData") means the service is still active.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Add URL Rewrite rule | 15 min | -- |
| Rename staging DLL | 15 min | -- |
| Verify from external IP | 15 min | -- |
| **Total** | **45--60 min** | **$75--150** |

This is one of the highest-value security fixes you can make: under an hour of work eliminates four critical CVEs and two documented attack campaigns.

---

*Previous: [Chapter 2 -- Lock Down Admin Paths](02-lock-down-admin-paths.md) | Next: [Chapter 4 -- Apply Final Hotfixes](04-apply-final-hotfixes.md)*
