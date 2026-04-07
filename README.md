# Kentico 8--12 Security Hardening Playbook

A practical, chapter-by-chapter guide to securing websites running Kentico CMS versions 8 through 12 without migrating to a new platform.

This repository is for site owners, IT managers, agencies, and developers responsible for legacy Kentico sites that no longer receive vendor security updates.

## Start Here

- Read the introduction: [00-introduction.md](00-introduction.md)
- If you are in incident mode, run the five highest-priority actions first:
  1. Lock down admin paths: [02-lock-down-admin-paths.md](02-lock-down-admin-paths.md)
  2. Neutralize staging service: [03-neutralize-the-staging-service.md](03-neutralize-the-staging-service.md)
  3. Apply final hotfixes: [04-apply-final-hotfixes.md](04-apply-final-hotfixes.md)
  4. Remove version fingerprints: [05-remove-version-fingerprints.md](05-remove-version-fingerprints.md)
  5. Enforce HTTPS and security headers: [06-enforce-https-and-security-headers.md](06-enforce-https-and-security-headers.md)

## Playbook Structure

### Core Chapters

| # | Chapter | Purpose |
|---|---------|---------|
| 01 | [Assess Your Risk](01-assess-your-risk.md) | Confirm version, exposure, and likely attack surface |
| 02 | [Lock Down Admin Paths](02-lock-down-admin-paths.md) | Restrict public access to `/CMS*` endpoints |
| 03 | [Neutralize the Staging Service](03-neutralize-the-staging-service.md) | Block or disable `SyncServer.asmx` |
| 04 | [Apply Final Hotfixes](04-apply-final-hotfixes.md) | Install final available Kentico updates |
| 05 | [Remove Version Fingerprints](05-remove-version-fingerprints.md) | Reduce passive reconnaissance signals |
| 06 | [Enforce HTTPS and Security Headers](06-enforce-https-and-security-headers.md) | Add transport and browser-side protections |
| 07 | [Protect File Uploads](07-protect-file-uploads.md) | Prevent script execution in upload directories |
| 08 | [Harden Forms and Inputs](08-harden-forms-and-inputs.md) | Reduce abuse, spam, and input risk |
| 09 | [Add a Web Application Firewall](09-add-a-web-application-firewall.md) | Add perimeter filtering and virtual patching |
| 10 | [Clean Up Unused Features](10-clean-up-unused-features.md) | Remove unnecessary attack surface |
| 11 | [Detect Compromise and Malware](11-detect-compromise-and-malware.md) | Check for known campaign indicators |
| 12 | [Upgrade Your Infrastructure](12-upgrade-your-infrastructure.md) | Address OS, SQL, and framework lifecycle risk |
| 13 | [Azure-Specific Hardening](13-azure-specific-hardening.md) | Apply App Service and Azure perimeter controls |
| 14 | [Monitoring, Backups, and Documentation](14-monitoring-backups-documentation.md) | Operational resilience and recovery readiness |
| 15 | [The Migration Decision](15-the-migration-decision.md) | Decide when hardening is enough vs migration |

### Appendices

| # | Appendix |
|---|----------|
| A1 | [Web.config Reference](A1-web-config-reference.md) |
| A2 | [CVE Reference Matrix](A2-cve-reference-matrix.md) |
| A3 | [Effort and Cost Summary](A3-effort-and-cost-summary.md) |
| A4 | [Access-Based Hardening Packages](A4-access-based-hardening-packages.md) |

## Usage Notes

- Complete chapters in order unless you have urgent operational constraints.
- Treat this playbook as defensive guidance only.
- Only test systems you own or have explicit written authorization to assess.

## Contributing and Responsible Disclosure

- Contribution guide: [CONTRIBUTING.md](CONTRIBUTING.md)
- Code of conduct: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- Security reporting: [SECURITY.md](SECURITY.md)

## License

This work is licensed under [Creative Commons Attribution 4.0 International](LICENSE).

You are free to share and adapt this material, including for commercial use, as long as you provide appropriate attribution to Milan Lund.
