# Appendix A4: Access-Based Hardening Packages

Not every customer can grant the same level of access. Some can give you Kentico admin only. Some can let you deploy `web.config` changes but not touch IIS. Others can grant full VPS, Azure, DNS, CDN, or Cloudflare authority.

That matters because hardening scope is constrained by access, not just by budget or urgency. This appendix helps you answer two questions:

1. What can we realistically harden with the access the customer can grant today?
2. What additional permissions would unlock the next level of risk reduction?

The ranges below follow the same pricing model as [Appendix A3](A3-effort-and-cost-summary.md): they are **expected planning ranges**, with the upper end acting as a conservative buffer for coordination, approvals, testing, or legacy surprises.

---

## Access Matrix

| Access Level | What You Can Usually Do | What You Usually Cannot Do | Playbook Chapters Mostly Available | Realistic Outcome |
|--------------|--------------------------|-----------------------------|------------------------------------|-------------------|
| CMS admin only | Review version and settings, disable online marketing / EMS features, audit admin users, tighten media library permissions, reduce allowed upload extensions, review form settings and CAPTCHA options | Add IIS rewrite rules, block staging at the server, change headers/cookies, deploy `web.config`, inspect server logs, add WAF, change DNS, change Azure / IIS / VPS settings | [Ch 1](01-assess-your-risk.md), parts of [Ch 7](07-protect-file-uploads.md), parts of [Ch 8](08-harden-forms-and-inputs.md), [Ch 10](10-clean-up-unused-features.md) | Good hygiene improvements, but not a full hardening outcome |
| File access / deployment only | Deploy `web.config` rules, add upload-directory `web.config`, remove some version fingerprints, apply some code/config fixes, add basic headers if the app controls them | Review Kentico users/settings in admin, inspect IIS modules, change Windows permissions, configure WAF or DNS, manage Azure Front Door / Cloudflare, perform server forensics | [Ch 2](02-lock-down-admin-paths.md), [Ch 3](03-neutralize-the-staging-service.md), [Ch 5](05-remove-version-fingerprints.md), [Ch 6](06-enforce-https-and-security-headers.md), parts of [Ch 7](07-protect-file-uploads.md) | Strong application-layer hardening if deployment is available, but still limited operational control |
| VPS / RDP / IIS access | Configure IIS URL Rewrite, review logs, audit modules, set NTFS permissions, remove staging DLL, verify handlers, apply server-side monitoring, support WAF on IIS | Change external DNS, put the site behind Cloudflare, configure Azure-native protections unless separately granted | Most of [Ch 2](02-lock-down-admin-paths.md) through [Ch 11](11-detect-compromise-and-malware.md), plus [Ch 14](14-monitoring-backups-documentation.md) | Strong server-side hardening without edge-layer control |
| Azure App Service access without DNS / Front Door / subscription-level control | Deploy `web.config`, apply App Service-level settings, use `X-Forwarded-For`, enable App Insights if permissions allow, review app logs, apply many Chapter 13 measures | Add Azure Front Door + WAF, lock origin to Front Door, change DNS, add Cloudflare, manage full subscription-wide controls | Most of [Ch 2](02-lock-down-admin-paths.md), [Ch 3](03-neutralize-the-staging-service.md), [Ch 5](05-remove-version-fingerprints.md), [Ch 6](06-enforce-https-and-security-headers.md), parts of [Ch 11](11-detect-compromise-and-malware.md), parts of [Ch 13](13-azure-specific-hardening.md) | Good app-platform hardening, but edge protection remains incomplete |
| Full Azure + DNS / CDN / WAF access | Implement Azure Front Door + WAF, lock origin, manage DNS routing, combine App Service and edge-layer controls, enable most Azure hardening measures end-to-end | Perform non-Azure infrastructure changes if the customer also has on-prem or hybrid components outside your scope | Most of [Ch 2](02-lock-down-admin-paths.md) through [Ch 14](14-monitoring-backups-documentation.md), especially [Ch 9](09-add-a-web-application-firewall.md) and [Ch 13](13-azure-specific-hardening.md) | End-to-end application + edge hardening on Azure |
| Full infrastructure + DNS + optional Cloudflare migration authority | Choose the best edge layer (Cloudflare, Azure Front Door, or IIS/ModSecurity), change DNS, implement the full hardening stack, coordinate monitoring/backups, and plan infrastructure upgrades | Only redesign / platform migration work beyond the hardening scope | Full playbook scope, including [Ch 12](12-upgrade-your-infrastructure.md), [Ch 13](13-azure-specific-hardening.md), and [Ch 14](14-monitoring-backups-documentation.md) | Full hardening outcome with the fewest blocked controls |

---

## What Access Unlocks

| If The Customer Adds This Access | You Unlock |
|----------------------------------|------------|
| Kentico CMS admin | User audit, marketing/EMS shutdown, upload and form settings, media library permission tightening |
| Deployment or file access | `web.config`-level protections, security headers, some upload protections, some version-fingerprint fixes |
| VPS / RDP / IIS admin | Staging DLL removal, IIS log review, module audit, NTFS permission hardening, local monitoring |
| Azure App Service / resource admin | App Service restrictions, App Insights, Azure-specific hardening, App Service log review |
| DNS / CDN / WAF authority | Cloudflare or Azure Front Door protection, edge-layer admin gating, origin lockdown |
| Full infrastructure ownership | OS / SQL upgrade work, broader backup/monitoring setup, complete defense-in-depth rollout |

---

## Client-Friendly Packages

These packages are **access-bound**, not outcome-guaranteed. If the customer cannot grant the required permissions, the package drops to the next lower level and some risks remain open.

### Package 1: CMS-Only Hygiene

**Best fit:** The customer can give Kentico admin access, but not deployment, server, DNS, or cloud admin access.

**Typical scope:**
- Disable online marketing / EMS features from [Ch 10](10-clean-up-unused-features.md)
- Audit users and remove stale access from [Ch 10](10-clean-up-unused-features.md)
- Tighten media library permissions and upload extension settings from [Ch 7](07-protect-file-uploads.md)
- Review form/CAPTCHA settings from [Ch 8](08-harden-forms-and-inputs.md)
- Perform a basic risk inventory from [Ch 1](01-assess-your-risk.md)

**Indicative effort:** 3--5 hours  
**Indicative price:** $450--750

**What it does not solve:** Public admin exposure, staging exposure, IIS headers/rules, WAF, DNS-layer protection, infrastructure hardening.

### Package 2: Application Configuration Hardening

**Best fit:** The customer can grant deployment or file access, but not full server admin or DNS / edge control.

**Typical scope:**
- Admin-path and staging blocking via `web.config` from [Ch 2](02-lock-down-admin-paths.md) and [Ch 3](03-neutralize-the-staging-service.md)
- Version-fingerprint cleanup from [Ch 5](05-remove-version-fingerprints.md)
- HTTPS and header work from [Ch 6](06-enforce-https-and-security-headers.md)
- Upload-tree `web.config` protections from [Ch 7](07-protect-file-uploads.md)

**Indicative effort:** 8--13 hours  
**Indicative price:** $1,200--1,950

**What it does not solve:** IIS module audit, NTFS permission hardening, user cleanup in Kentico admin, WAF / DNS-layer protection, infrastructure upgrades.

### Package 3: Server-Side Hardening

**Best fit:** The customer can grant VPS / RDP / IIS access or equivalent Windows server administration.

**Typical scope:**
- Most Tier 1 controls from [Appendix A3](A3-effort-and-cost-summary.md)
- File upload and permissions hardening from [Ch 7](07-protect-file-uploads.md)
- CMS hygiene work from [Ch 10](10-clean-up-unused-features.md)
- Compromise checks from [Ch 11](11-detect-compromise-and-malware.md)

**Indicative effort:** 15--24 hours  
**Indicative price:** $2,250--3,600

**What it does not solve:** Cloudflare onboarding, DNS cutover, Azure Front Door / CDN setup, origin lockdown at the edge, or full monitoring/backup rollout.

### Package 4: Full Application + Edge Hardening

**Best fit:** The customer can grant application/server access **and** DNS / WAF / CDN authority, or full Azure access including Front Door.

**Typical scope:**
- Comprehensive hardening from [Appendix A3](A3-effort-and-cost-summary.md) Tiers 1 + 2
- One edge/platform path: WAF setup from [Ch 9](09-add-a-web-application-firewall.md) **or** Azure-specific hardening from [Ch 13](13-azure-specific-hardening.md), depending on hosting
- Origin lockdown and edge access controls (Cloudflare or Azure Front Door)

**Indicative effort:** 20--35 hours  
**Indicative price:** $3,000--5,250

**What it does not solve:** OS / SQL lifecycle upgrades, larger hosting redesign, platform migration.

### Package 5: Full Hardening + Infrastructure Resilience

**Best fit:** The customer can grant full infrastructure, DNS, and operational ownership, and wants the nearest thing to a complete hardening program without a platform migration.

**Typical scope:**
- Full hardening + infrastructure work aligned with [Appendix A3](A3-effort-and-cost-summary.md)
- Infrastructure upgrade work from [Ch 12](12-upgrade-your-infrastructure.md)
- Monitoring, backup, and documentation work from [Ch 14](14-monitoring-backups-documentation.md)
- Optional Azure-specific or edge-layer work depending on platform

**Indicative effort:** 40--66 hours  
**Indicative price:** $6,000--9,900

**What it does not solve:** A redesign, content restructuring, or migration to a new CMS platform.

---

## Common Blockers

| Blocker | Impact |
|---------|--------|
| No CMS admin access | You cannot clean up users, disable EMS, or change content-side security settings |
| No deployment access | You cannot add `web.config` protections, headers, or upload execution controls |
| No IIS / server access | You cannot remove staging DLLs, review modules, set NTFS permissions, or inspect local logs properly |
| No DNS / CDN / WAF authority | You cannot implement Cloudflare or Azure Front Door protections, or lock origin access at the edge |
| No Azure subscription or resource permissions | You cannot complete Azure-specific hardening even if the app itself is on App Service |
| Change-control bottlenecks | Time goes up even when technical difficulty does not; this is why upper pricing ranges exist |

---

## How To Use This In Client Scoping

1. Identify the highest level of access the client can actually grant now.
2. Select the matching package as the **current** scope.
3. Show the next access level as the **unlock** path for additional hardening.
4. Treat pricing as access-bound and dependency-bound, not as a promise that every chapter can be completed under restricted permissions.

This keeps the conversation honest: the customer sees what is achievable today, what remains exposed, and what additional access is worth in concrete risk reduction.

---

*Previous: [Appendix A3 -- Effort and Cost Summary](A3-effort-and-cost-summary.md) | Back to: [Introduction](00-introduction.md)*
