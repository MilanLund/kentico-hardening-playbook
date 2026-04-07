# Kentico 8--12 Security Hardening Playbook

A practical, chapter-by-chapter guide to securing websites running Kentico CMS versions 8 through 12 -- without migrating to a new platform.

---

## Who This Playbook Is For

- **Site owners and IT managers** who know their website runs on Kentico but are unsure what "unsupported software" means for their business.
- **Web agencies and developers** responsible for maintaining legacy Kentico sites and advising clients on security.
- **Kentico partners** looking for a repeatable hardening process they can offer as a service.

You do not need deep Kentico expertise to follow this guide. Each chapter starts with a plain-language explanation of the issue and its business impact, then provides step-by-step technical instructions for the fix.

---

## Why This Playbook Exists

Kentico CMS versions 8 through 12 powered thousands of websites during the platform's most accessible era -- real estate agencies, tourism boards, golf clubs, veterinary clinics, manufacturers, nonprofits, and government agencies. These versions are no longer supported by Kentico. That means no more security patches, no more hotfixes, and no more official guidance when a new vulnerability is discovered.

An analysis of over 10,000 URLs confirmed roughly 4,500 live Kentico websites. Of those, **3,265 -- nearly 73% -- are running versions 8 through 12**. Many of these sites expose their admin interfaces to the public internet, run without basic security headers, and have never applied the final hotfix Kentico released before ending support.

At the same time, multiple critical vulnerabilities have been disclosed against the Kentico staging service, including CVE-2019-10068 (remote code execution, CVSS 9.8, listed in CISA's Known Exploited Vulnerabilities catalog) and the 2025 authentication bypass chain discovered by watchTowr Labs. Real-world attack campaigns in 2022 and 2023 exploited these exact weaknesses to deploy web shells, inject SEO spam, and install persistent backdoors on production servers.

The good news: **most of these risks can be neutralized without a platform migration.** A set of targeted hardening measures -- blocking admin paths, disabling unused services, applying final hotfixes, adding a WAF -- closes the vast majority of the attack surface. For a typical brochure or content site, hardening costs a fraction of what migration would.

This playbook documents every known issue, explains why it matters, and provides copy-paste-ready instructions to fix it.

---

## The Core Principle

Almost every known Kentico vulnerability targets a path that starts with `/CMS` -- the admin interface, the staging service, the installation wizard, internal module handlers. Public visitors to your website never need to access these paths.

**Blocking or IP-restricting all `/CMS*` paths is the single most impactful hardening measure you can take.** It neutralizes the majority of the attack surface documented in this playbook in one move. If you do nothing else, do that.

---

## How to Use This Playbook

### Quick-Start Priority List

If you need to act fast, do these five things first. They address the most critical risks and take a few hours total:

| Priority | Action | Chapter |
|----------|--------|---------|
| 1 | Block or IP-restrict all admin and CMS paths | [Chapter 2](02-lock-down-admin-paths.md) |
| 2 | Block or disable the staging service (`SyncServer.asmx`) | [Chapter 3](03-neutralize-the-staging-service.md) |
| 3 | Apply the final hotfix for your Kentico version | [Chapter 4](04-apply-final-hotfixes.md) |
| 4 | Remove version fingerprints (meta generator tag, headers) | [Chapter 5](05-remove-version-fingerprints.md) |
| 5 | Force HTTPS and add security headers | [Chapter 6](06-enforce-https-and-security-headers.md) |

### Reading Order

The chapters are ordered by priority. Chapters 2 through 6 address the most critical issues and should be completed first. Chapters 7 through 14 provide defense-in-depth and ongoing operational security. Chapter 15 helps you decide whether and when to migrate.

Each chapter is self-contained. You can read any chapter independently -- cross-references point to other chapters when relevant but do not require you to read them first.

### Automated Assessment

The **Kentico Site Advisor** ([kentico-site-advisor.com](https://kentico-site-advisor.com)) is a free passive scanner that checks your site for the issues covered in this playbook. Run it against your site to get a report that maps directly to playbook chapters. Each finding in the report tells you which chapter explains the fix.

---

## Playbook Contents

| # | Chapter | What It Covers |
|---|---------|---------------|
| 01 | [Assess Your Risk](01-assess-your-risk.md) | Identify your version, check your exposure, understand your attack surface |
| 02 | [Lock Down Admin Paths](02-lock-down-admin-paths.md) | IP-restrict CMS admin endpoints on IIS, Azure, and Cloudflare |
| 03 | [Neutralize the Staging Service](03-neutralize-the-staging-service.md) | Block the #1 RCE target: `SyncServer.asmx` |
| 04 | [Apply Final Hotfixes](04-apply-final-hotfixes.md) | Install the last security patches Kentico released |
| 05 | [Remove Version Fingerprints](05-remove-version-fingerprints.md) | Stop broadcasting your exact software version |
| 06 | [Enforce HTTPS and Security Headers](06-enforce-https-and-security-headers.md) | HTTPS, HSTS, CSP, cookie flags, information headers |
| 07 | [Protect File Uploads](07-protect-file-uploads.md) | Lock down media libraries, prevent script execution in upload dirs |
| 08 | [Harden Forms and Inputs](08-harden-forms-and-inputs.md) | Add CAPTCHA, rate limiting, and input validation to BizForms |
| 09 | [Add a Web Application Firewall](09-add-a-web-application-firewall.md) | Cloudflare, ModSecurity on IIS, or Azure Front Door |
| 10 | [Clean Up Unused Features](10-clean-up-unused-features.md) | Disable marketing tracking, audit admin accounts, and reduce leftover exposure safely |
| 11 | [Detect Compromise and Malware](11-detect-compromise-and-malware.md) | Check for signs of the 2022 and 2023 attack campaigns |
| 12 | [Upgrade Your Infrastructure](12-upgrade-your-infrastructure.md) | Windows Server, SQL Server, and .NET Framework lifecycle |
| 13 | [Azure-Specific Hardening](13-azure-specific-hardening.md) | App Service, Azure SQL, and Front Door configuration |
| 14 | [Monitoring, Backups, and Documentation](14-monitoring-backups-documentation.md) | Ongoing operational security and disaster recovery |
| 15 | [The Migration Decision](15-the-migration-decision.md) | When to stay and harden vs. when to migrate |
| A1 | [Web.config Reference](A1-web-config-reference.md) | Copy-paste-ready IIS configuration snippets |
| A2 | [CVE Reference Matrix](A2-cve-reference-matrix.md) | Full vulnerability table with version and mitigation status |
| A3 | [Effort and Cost Summary](A3-effort-and-cost-summary.md) | Time and budget estimates for every hardening measure |
| A4 | [Access-Based Hardening Packages](A4-access-based-hardening-packages.md) | What can be hardened with limited access, plus access-based package pricing |

---

## Scope and Disclaimer

This playbook covers **defensive hardening** of Kentico CMS versions 8 through 12. It is intended for site owners and their authorized technical teams.

- All vulnerability information is sourced from public CVE databases, vendor advisories, and published security research.
- Reproduction steps and exploit details are included only where they are already publicly available and where understanding the attack helps implement the defense.
- **Only test against systems you own or have explicit written authorization to test.** Unauthorized access to computer systems is illegal.
- This playbook is provided as-is. The authors are not responsible for any damage resulting from applying or failing to apply these recommendations.

---

## Version History

| Date | Change |
|------|--------|
| April 2026 | Initial release |

---

*Next: [Chapter 1 -- Assess Your Risk](01-assess-your-risk.md)*
