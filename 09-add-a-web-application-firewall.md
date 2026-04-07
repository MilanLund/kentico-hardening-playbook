# Chapter 9: Add a Web Application Firewall

A WAF inspects every HTTP request to your website and blocks anything that matches known attack patterns -- SQL injection, cross-site scripting, remote code execution attempts, path traversal, and more. It is an additional layer of defense that catches attacks the application itself may not handle.

---

## What Is This Issue

Even with admin paths blocked, hotfixes applied, and security headers in place, your site still accepts HTTP requests from the public internet. Some of those requests will be malicious -- automated scanners, bot networks, and targeted attackers probing for vulnerabilities.

A WAF sits between the internet and your web server, examining each request against a library of attack signatures. Requests that match known attack patterns are blocked before they ever reach your application. For a legacy CMS that no longer receives security patches, a WAF provides protection against vulnerability classes that may not yet have been discovered.

## Why It Matters to Your Business

A WAF catches broad categories of attacks, not just the specific CVEs documented in this playbook. It provides protection against:

- SQL injection attempts against form fields and URL parameters
- Cross-site scripting (XSS) payloads in request data
- Remote code execution patterns (the serialization patterns used in CVE-2019-10068)
- Path traversal attempts (the `../` sequences used in CVE-2025-2749)
- Known scanner and bot fingerprints
- Protocol violations and malformed requests

For a site running unsupported software, this is your safety net for the vulnerabilities that have not been discovered yet.

## Who Is Affected

All Kentico 8--12 installations benefit from a WAF. This is an infrastructure measure, not a version-specific fix.

---

## How to Fix It

You have three main options, each with different trade-offs.

### Option A: Cloudflare (Easiest, Free Tier Available)

**Best for:** Sites that want the simplest setup with no server changes.

Cloudflare sits in front of your website as a reverse proxy. All traffic flows through Cloudflare before reaching your server. On the free tier, you get:

- Free managed WAF ruleset (covers common CMS exploits, Shellshock, Log4J)
- DDoS protection
- CDN for static assets (CSS, JS, images)
- Free SSL certificate
- Up to 5 custom firewall rules
- 1 rate limiting rule

**Setup steps:**

1. Create a Cloudflare account at [cloudflare.com](https://www.cloudflare.com/).
2. Add your domain and follow the DNS setup wizard.
3. Change your domain's nameservers to Cloudflare's (instructions provided in the wizard).
4. Wait for DNS propagation (1--24 hours).
5. In the Cloudflare dashboard:
   - **SSL/TLS:** Set to "Full (strict)" if your origin server has a valid SSL certificate, or "Full" if it has a self-signed certificate.
   - **Security > WAF:** Confirm the Free Managed Ruleset is enabled (it is by default on new zones).
   - **Security > Settings:** Set Security Level to "Medium."
6. Create custom WAF rules to block Kentico admin paths (see [Chapter 2](02-lock-down-admin-paths.md), Option C).

**Critical: Lock down the origin server.** After setting up Cloudflare, restrict your origin server to accept traffic only from [Cloudflare's IP ranges](https://www.cloudflare.com/ips/). Otherwise, an attacker who discovers your origin IP can bypass Cloudflare entirely:

- On IIS: Add IP restriction rules allowing only Cloudflare IPs.
- On your hosting provider's firewall: Allow inbound HTTP/HTTPS only from Cloudflare IP ranges.

**Limitations of the free tier:** The managed ruleset on the free tier is limited. Cloudflare Pro ($20/month) adds the full OWASP-based managed rules and more custom rule slots. For a legacy Kentico site, the Pro tier is a worthwhile investment.

**Effort:** 1--2 hours for basic setup, including DNS change and origin lockdown.

### Option B: ModSecurity on IIS (Most Control, No DNS Change)

**Best for:** Sites where you have full server access and want on-premises WAF protection without changing DNS or adding an external service.

ModSecurity is an open-source WAF engine that runs as a native IIS module. Combined with the OWASP Core Rule Set (CRS), it provides the same class of protection as commercial WAFs.

**What it protects against:**

- SQL injection (protects BizForm inputs)
- Cross-site scripting (XSS)
- Remote code execution patterns (catches deserialization attacks like CVE-2019-10068)
- Path traversal (catches CVE-2025-2749-style attacks)
- File upload abuse
- Scanner and bot detection
- Protocol violations

**High-level setup:**

1. Download ModSecurity v2.9.7 MSI for IIS from [GitHub releases](https://github.com/owasp-modsecurity/ModSecurity/releases/tag/v2.9.7).
2. Install the MSI on the server.
3. Download the OWASP Core Rule Set (CRS) from [GitHub](https://github.com/coreruleset/coreruleset/releases).
4. Configure `modsecurity.conf` and `modsecurity_iis.conf` to load the rules.
5. Run in **DetectionOnly** mode for 3--7 days to observe what would be blocked.
6. Analyze the audit log, turn off response-body scanning (high false-positive rate on CMS HTML), add exclusions for legitimate false positives.
7. Switch to **blocking mode** (`SecRuleEngine On`).

This is a more involved setup than Cloudflare but gives you full control over every rule and does not require any DNS changes or external service dependencies. A detailed step-by-step guide with all configuration files, PowerShell analysis commands, and Kentico-specific tuning advice is available in the companion document [modsecurity-iis-install-guide.md](../modsecurity-iis-install-guide.md).

**Effort:** 4--8 hours for initial setup, tuning, and switch to blocking mode.

### Option C: Azure Front Door + WAF (Azure-Native)

**Best for:** Sites already hosted on Azure App Service.

Azure Front Door is a global load balancer and CDN with an integrated WAF. It is the Azure-native equivalent of Cloudflare.

**Setup steps:**

1. Create an Azure Front Door resource in the Azure portal.
2. Add your App Service as a backend/origin.
3. Create a **WAF policy** and associate it with Front Door.
4. Add **custom rules** to block Kentico admin paths:
   - Match condition: `RequestUri` begins with `/CMSModules/`, `/CMSPages/logon.aspx`, etc.
   - Action: Block
   - Exception: your admin IP addresses
5. Enable the **managed rule sets** (Microsoft Default Rule Set, Bot Manager).
6. **Lock the App Service** to accept traffic only from Azure Front Door:
   - In App Service > **Networking** > **Access Restrictions**, add a rule allowing only the **AzureFrontDoor.Backend** service tag.
   - This prevents anyone from bypassing the WAF by hitting `yourapp.azurewebsites.net` directly.

**Cost:** Azure Front Door basic tier is approximately $35/month plus per-GB data charges. The WAF policy is included.

**Effort:** 3--5 hours for initial setup and rule configuration.

---

## Comparison

| Feature | Cloudflare Free | Cloudflare Pro | ModSecurity on IIS | Azure Front Door |
|---------|-----------------|----------------|-------------------|-----------------|
| Monthly cost | $0 | $20 | $0 (self-managed) | ~$35+ |
| DNS change required | Yes | Yes | No | Yes (for custom domain) |
| Server access required | No | No | Yes (admin) | No |
| Managed WAF rules | Basic | Full OWASP | Full OWASP CRS | Microsoft Default |
| Custom rules | 5 | 20 | Unlimited | Varies by tier |
| DDoS protection | Yes | Yes | No | Yes |
| CDN | Yes | Yes | No | Yes |
| Setup effort | 1--2 hours | 1--2 hours | 4--8 hours | 3--5 hours |
| Ongoing maintenance | Minimal | Minimal | Log review, rule updates | Minimal |

**Recommendation:** For most sites, start with Cloudflare (free or Pro). If you need on-premises control or cannot change DNS, add ModSecurity. If you are on Azure, use Azure Front Door. The options are not mutually exclusive -- you can run Cloudflare in front and ModSecurity on the server for defense-in-depth.

---

## Effort Estimate

| Option | Time | Cost at $150/hr |
|--------|------|-----------------|
| Cloudflare free tier setup | 1--2 hours | $150--300 |
| ModSecurity on IIS (full setup + tuning) | 4--8 hours | $600--1,200 |
| Azure Front Door + WAF | 3--5 hours | $450--750 |

---

*Previous: [Chapter 8 -- Harden Forms and Inputs](08-harden-forms-and-inputs.md) | Next: [Chapter 10 -- Clean Up Unused Features](10-clean-up-unused-features.md)*
