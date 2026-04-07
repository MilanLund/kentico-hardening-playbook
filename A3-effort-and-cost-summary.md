# Appendix A3: Effort and Cost Summary

A consolidated view of every hardening measure in this playbook with time estimates and approximate costs. Use this to budget a hardening project and prioritize by impact per hour invested. If customer permissions are constrained, see [Appendix A4](A4-access-based-hardening-packages.md) for access-based scoping and package ranges.

---

## Cost Assumptions

- **Developer rate:** $100--150/hr (typical range for a Kentico-experienced developer or agency)
- **Tables below use $150/hr** as the benchmark. Scale proportionally for your rate.
- **"Do It Yourself" time** assumes a technical person (sysadmin or developer) comfortable with IIS and web.config. Non-technical users should hire a developer.
- **Time ranges below are expected planning estimates.** The upper end is a conservative buffer for change-control overhead, legacy surprises, testing, or environment-specific complexity.
- **Chapter 11 detection hours exclude remediation.** If compromise is found, cleanup/rebuild work is additional.

---

## Priority-Ordered Summary

Sorted by risk reduction per hour spent. Do these in order for maximum impact.

| Priority | Chapter | Task | Hours | Cost at $150/hr | Risk Reduction |
|----------|---------|------|-------|-----------------|----------------|
| **1** | [Ch 3](03-neutralize-the-staging-service.md) | Block staging service | 0.5--1 | $75--150 | Critical -- eliminates 4 CVEs (CVSS 9.8) |
| **2** | [Ch 2](02-lock-down-admin-paths.md) | IP-restrict admin paths | 2--3 | $300--450 | Critical -- neutralizes majority of attack surface |
| **3** | [Ch 4](04-apply-final-hotfixes.md) | Apply final hotfix | 2--3 | $300--450 | High -- patches all addressed CVEs |
| **4** | [Ch 5](05-remove-version-fingerprints.md) | Remove version fingerprints | 1 | $150 | Medium -- removes automated targeting |
| **5** | [Ch 6](06-enforce-https-and-security-headers.md) | HTTPS + security headers | 3--5 | $450--750 | High -- encrypts traffic, prevents injection classes |
| **6** | [Ch 7](07-protect-file-uploads.md) | Protect file uploads | 2--3 | $300--450 | High -- prevents code execution via uploaded files |
| **7** | [Ch 10](10-clean-up-unused-features.md) | Disable marketing features + audit admin accounts | 0.5--1 | $75--150 | Medium -- reduces exposure and removes stale access |
| **8** | [Ch 11](11-detect-compromise-and-malware.md) | Check for existing compromise | 3--5 | $450--750 | Critical (if compromised) -- finds existing backdoors |
| **9** | [Ch 8](08-harden-forms-and-inputs.md) | Harden forms (CAPTCHA) | 3--4 | $450--600 | Medium -- prevents spam and bot abuse |
| **10** | [Ch 9](09-add-a-web-application-firewall.md) | Add WAF (Cloudflare free) | 1--2 | $150--300 | Medium -- catches broad attack classes |
| **11** | [Ch 14](14-monitoring-backups-documentation.md) | Monitoring + backups | 4--5 | $600--750 | Medium -- enables recovery and early detection |
| **12** | [Ch 12](12-upgrade-your-infrastructure.md) | Upgrade OS + SQL Server | 8--16 | $1,200--2,400 | High -- provides infrastructure-level patches |
| **13** | [Ch 13](13-azure-specific-hardening.md) | Azure-specific hardening | 5--7 | $750--1,050 | Medium -- Azure PaaS optimizations |
| **14** | [Ch 9](09-add-a-web-application-firewall.md) | Add WAF (ModSecurity) | 4--8 | $600--1,200 | Medium-High -- deep inspection on-premises |

---

## Tier Breakdown

### Tier 1: Essential Hardening (Must Do)

The minimum set of actions that address the most critical risks.

| Task | Hours | Cost |
|------|-------|------|
| Assess your risk (Ch 1) | 1--2 | $150--300 |
| Block staging service (Ch 3) | 0.5--1 | $75--150 |
| IP-restrict admin paths (Ch 2) | 2--3 | $300--450 |
| Apply final hotfix (Ch 4) | 2--3 | $300--450 |
| Remove version fingerprints (Ch 5) | 1 | $150 |
| HTTPS + security headers (Ch 6) | 3--5 | $450--750 |
| **Tier 1 Total** | **9.5--15 hours** | **$1,425--2,250** |

### Tier 2: Defense-in-Depth (Should Do)

Additional measures that significantly reduce remaining risk.

| Task | Hours | Cost |
|------|-------|------|
| Protect file uploads (Ch 7) | 2--3 | $300--450 |
| Disable marketing features + audit admin accounts (Ch 10) | 0.5--1 | $75--150 |
| Compromise detection (Ch 11) | 3--5 | $450--750 |
| Harden forms (Ch 8) | 3--4 | $450--600 |
| Add Cloudflare WAF (Ch 9) | 1--2 | $150--300 |
| **Tier 2 Total** | **9.5--15 hours** | **$1,425--2,250** |

### Tier 3: Long-Term Resilience (Plan For)

Infrastructure and operational measures that extend the site's secure lifespan.

| Task | Hours | Cost |
|------|-------|------|
| Upgrade OS + SQL (Ch 12) | 8--16 | $1,200--2,400 |
| Monitoring + backups + docs (Ch 14) | 4--5 | $600--750 |
| Azure-specific hardening (Ch 13) | 5--7 | $750--1,050 |
| Advanced WAF (ModSecurity or Azure FD, if not already counted elsewhere) | 4--8 | $600--1,200 |
| **Tier 3 Total** | **21--36 hours** | **$3,150--5,400** |

---

## Total Project Estimates

| Scope | Hours | Cost Range |
|-------|-------|-----------|
| **Tier 1 only** (essential hardening) | 9.5--15 | **$1,425--2,250** |
| **Tiers 1 + 2** (comprehensive hardening) | 19--30 | **$2,850--4,500** |
| **Tiers 1 + 2 + 3** (full hardening + infrastructure) | 40--66 | **$6,000--9,900** |

### Typical Brochure Site

A standard brochure site (5--50 pages, contact form, media gallery, no e-commerce, no user login) on a Windows VPS:

| | Low End | High End |
|-|---------|----------|
| **Hardening (Tiers 1 + 2)** | $2,850 | $4,500 |
| **Infrastructure upgrade** | $1,200 | $2,400 |
| **Total** | **$4,050** | **$6,900** |

### Compare to Migration

| Approach | Cost | Timeline | What You Get |
|----------|------|----------|-------------|
| **Hardening only** | $2,850--4,500 | 1--2 weeks | Same site, secured, extended by 5--8 years |
| **Hardening + front-end refresh** | $8,000--20,000 | 2--4 weeks | Secured site + modern look and feel |
| **Full platform migration** | $15,000--100,000+ | 3--6 months | New CMS, content migration, rebuilt templates |

---

## Ongoing Costs

| Item | Frequency | Time | Cost |
|------|-----------|------|------|
| Log review and monitoring | Monthly | 1 hour | $150 |
| Backup testing (restore drill) | Quarterly | 1 hour | $150 |
| File integrity check review | Monthly | 15 min | -- |
| Windows/SQL patching | Monthly | 30 min | $75 |
| Cloudflare/WAF rule review | Quarterly | 30 min | $75 |
| **Annual ongoing total** | | **~20 hours** | **~$3,000** |

Most of this ongoing maintenance is standard server administration that would apply to any website, not just a hardened Kentico site.

---

*Previous: [Appendix A2 -- CVE Reference Matrix](A2-cve-reference-matrix.md) | Next: [Appendix A4 -- Access-Based Hardening Packages](A4-access-based-hardening-packages.md)*
