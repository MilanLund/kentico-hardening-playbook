# Chapter 15: The Migration Decision

Not every site needs to migrate to a new platform. But some do. This chapter helps you decide whether hardening is sufficient for your situation or whether migration is the right investment.

---

## What Is This Issue

"Your CMS is unsupported -- you need to migrate" is advice that gets repeated without nuance. Migration is expensive, disruptive, and often solves a problem the client does not actually have. For a brochure site that serves pages and has a contact form, migration replaces the CMS but does not change what visitors see or what the business gets.

On the other hand, some sites genuinely cannot be adequately secured on legacy Kentico. Sites processing payments, managing user accounts, or handling regulated data have risks that hardening alone does not address.

The right answer depends on what your site does, not just what version it runs.

## Why It Matters to Your Business

Getting this decision wrong in either direction costs real money:

- **Unnecessary migration** of a brochure site: $15,000--100,000+ in platform change, content migration, and redesign -- for a result the visitor cannot distinguish from a front-end refresh at 1/10th the cost.
- **Failing to migrate** a site that needs it: regulatory penalties (PCI-DSS for e-commerce, GDPR for user data), breach liability, and remediation costs that dwarf migration cost.

---

## The Feature Risk Matrix

Each Kentico feature falls into one of three categories based on how much attack surface it adds.

### Safe to Keep Running (with hardening)

| Feature | Risk Level | Hardening Required |
|---------|------------|-------------------|
| Content pages (Portal Engine or MVC) | Low | None -- this is what the CMS does safely |
| Media libraries (public file delivery) | Low | Restrict admin upload paths ([Ch 7](07-protect-file-uploads.md)) |
| Navigation, menus, sitemaps | Low | None |
| Multilingual content | Low | None |
| Output caching | Low | None (actually reduces attack surface) |
| Document attachments (public serving) | Low | Verify files are current, scan for malware |

### Acceptable with Hardening

| Feature | Risk Level | Hardening Required |
|---------|------------|-------------------|
| BizForms (contact/inquiry forms) | Moderate | CAPTCHA, rate limiting, restrict file uploads ([Ch 8](08-harden-forms-and-inputs.md)) |
| Site search | Moderate | Limit query length, consider client-side alternative |
| Newsletter subscription (sign-up only) | Moderate | Double opt-in, CAPTCHA, rate limit |

### Migrate Away From These

| Feature | Risk Level | Why |
|---------|------------|-----|
| **E-commerce** | High | PCI-DSS compliance is impossible on unsupported software. Payment data breach liability far exceeds migration cost. |
| **User registration / login / membership** | High | Password hashing may use outdated algorithms. Session management has known concerns in older ASP.NET. Authentication surface is a high-value target. |
| **Online marketing / EMS / contact tracking** | High | Creates GDPR liability (IP addresses, email addresses, browsing history stored in database). Functionally inferior to modern tools. Disable entirely and use external marketing tools instead. |
| **Content staging** | High | Primary target of every critical CVE. Disable entirely ([Ch 3](03-neutralize-the-staging-service.md)). |

---

## The "Safe to Stay" Checklist

A site is a good candidate for hardening if **all** of the following are true:

- [ ] The site is content-driven: pages, articles, team, services, gallery, downloads
- [ ] Forms are limited to contact/inquiry (BizForms) with no file uploads or safe types only
- [ ] No public user accounts or login functionality
- [ ] No e-commerce or payment processing
- [ ] No marketing automation, contact tracking, or personalization
- [ ] Content staging is not used (or can be disabled)
- [ ] The admin interface can be IP-restricted or VPN-gated
- [ ] The hosting infrastructure can be upgraded to current Windows Server + SQL Server
- [ ] The final hotfix for the Kentico version is applied

If all nine boxes are checked, the rational investment is hardening -- not migration.

---

## Migration Triggers

Define concrete conditions that would trigger a migration decision:

- "If we need to add e-commerce or user accounts, we migrate."
- "If a new critical CVE is discovered targeting our version with no available mitigation, we migrate."
- "If we cannot find a developer to make a needed change within 2 weeks, we migrate."
- "When the next full redesign is needed (typically 4--5 years), we evaluate migration as part of that project."

That last point is the most natural migration moment. A full redesign already involves rebuilding templates and restructuring content. The incremental cost of also switching the CMS during a redesign is much smaller than doing a standalone migration.

---

## Cost Comparison

### Hardening (this playbook)

| Scope | Effort | Cost at $150/hr |
|-------|--------|-----------------|
| Essential hardening (Tier 1) | 9.5--15 hours | $1,425--2,250 |
| Comprehensive hardening (Tiers 1 + 2) | 19--30 hours | $2,850--4,500 |
| Full hardening + infrastructure (Tiers 1 + 2 + 3) | 40--66 hours | $6,000--9,900 |

These are expected planning ranges. The upper end assumes more testing, approvals, environment-specific cleanup, or legacy surprises.

Most brochure sites fall in the $2,850--4,500 range for the essential and defense-in-depth hardening steps, before any infrastructure upgrade.

### Migration to a New Platform

| Platform | Typical Cost Range | Timeline |
|----------|-------------------|----------|
| WordPress | $10,000--30,000 | 2--4 months |
| Umbraco | $15,000--50,000 | 3--5 months |
| Xperience by Kentico | $25,000--100,000+ | 3--6 months |
| Headless CMS + custom front-end | $20,000--80,000 | 3--6 months |

These ranges include content migration, template development, testing, and deployment. They do not include redesign, which adds another $5,000--30,000 depending on scope.

Kentico's own migration assessment service is priced at $8,600. Partner agencies typically charge $15,000--50,000 for a standard migration, with complex sites reaching $100,000+.

### The Math

For a typical brochure site:

- **Hardening:** $2,850--4,500 one-time, extends useful life by 5--8 years
- **Front-end refresh** (on existing Kentico): $5,000--15,000, addresses the visible issues clients care about (design, performance, brand)
- **Migration:** $15,000--50,000+ for a similar visible result

For brochure sites, hardening + a front-end refresh is often materially cheaper than a full migration while addressing both security (hardening) and the user-facing issues clients actually notice (refresh). Save the migration budget for when the business genuinely needs capabilities the legacy platform cannot provide.

---

## When You Should Migrate Now

Despite everything above, some situations warrant immediate migration:

1. **You process payments.** PCI-DSS compliance on unsupported software is a non-starter without extreme compensating controls.
2. **You store personal data under regulatory scrutiny.** GDPR data processing (not just cookies) with user accounts and profiles on an unsupported platform is a liability.
3. **The site has known, unresolved security exposure.** If you cannot implement the hardening measures in this playbook (e.g., you cannot IP-restrict admin because editors work from everywhere with no VPN), migration may be the only path.
4. **The hosting environment is end-of-life and cannot be upgraded.** If you are on Windows Server 2012 R2 with no ability to upgrade, the entire stack is vulnerable.
5. **You need features that require platform changes.** Headless delivery, mobile apps, modern personalization, API-first architecture.

---

## The Pragmatic Play

**Harden now. Refresh the front-end now. Plan to evaluate migration when the next redesign cycle comes around in 4--5 years.**

By then:
- Migration tools and paths will be more mature.
- The client will have gotten 4--5 more years of value from their existing investment.
- The business case for migration (or continued hardening) will be clearer.
- If the site is still a brochure site doing what it does well, another hardening cycle may be all that is needed.

Pushing clients into unnecessary migrations erodes trust. It is better to say: *"Your CMS is old but stable for what you need. Let's spend your budget where it matters -- making the site look and perform like 2026, and securing it properly."*

---

*Previous: [Chapter 14 -- Monitoring, Backups, and Documentation](14-monitoring-backups-documentation.md) | Next: [Appendix A1 -- Web.config Reference](A1-web-config-reference.md)*
