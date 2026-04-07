# Chapter 10: Clean Up Unused Features

Every feature of your CMS that is running is a potential entry point for attackers. This chapter covers safe, low-risk actions that are not duplicated elsewhere: turning off marketing tracking via Settings and auditing admin accounts. Blocking `/CMSInstall/` and neutralizing content staging are covered in [Chapter 2](02-lock-down-admin-paths.md) and [Chapter 3](03-neutralize-the-staging-service.md). Reducing exposure from installed modules is handled by the admin path lockdown in [Chapter 2](02-lock-down-admin-paths.md)—do not disable or remove modules via the admin UI or the Kentico Installer on unsupported sites; that path breaks easily and is hard to recover from.

---

## What Is This Issue

Kentico CMS ships with dozens of modules and features: Forums, Blogs, Chat, Polls, Newsletters, E-commerce, Online Marketing, Content Staging, and many more. A typical brochure site uses only a handful of these. Each enabled module adds code paths, endpoints, and database tables that increase the application's attack surface.

Additionally, many Kentico installations have admin accounts that were created during setup or for former team members and never removed. Default accounts with weak or empty passwords are a common finding.

Finally, the installation wizard (`/CMSInstall/install.aspx`) may still be accessible on your server. On affected versions (CVE-2017-17736), this allows anyone to create a new Global Administrator account -- no credentials needed. Remediation is in [Chapter 2](02-lock-down-admin-paths.md).

## Why It Matters to Your Business

- Every enabled module is code that runs on your server, potentially containing vulnerabilities that will never be patched (since the software is unsupported).
- Stale admin accounts with weak passwords are easy targets for brute-force attacks, especially if the admin login is publicly accessible.
- The installation wizard is a one-click takeover for an attacker who finds it (block it as in [Chapter 2](02-lock-down-admin-paths.md)).

The actions in this chapter are safe, reversible, and should not affect normal site functionality when done carefully.

## Who Is Affected

All Kentico 8--12 installations. CVE-2017-17736 (installation wizard) specifically affects Kentico 9 < 9.0.51 and Kentico 10 < 10.0.48, but blocking the path is recommended for all versions ([Chapter 2](02-lock-down-admin-paths.md)). Content staging exposure is addressed in [Chapter 3](03-neutralize-the-staging-service.md).

---

## How to Fix It

### 1. Disable Online Marketing / EMS Features

The online marketing module tracks visitor behavior, builds contact profiles, and stores personal data (IP addresses, email addresses, browsing history). It creates GDPR liability and is functionally inferior to modern tools like Google Analytics, HubSpot, or Mailchimp.

1. In the Kentico admin, navigate to **Settings > On-line marketing**.
2. Disable **tracking**.
3. Disable **contact management**.
4. Disable **activity logging**.
5. Disable **scoring** if present.
6. Disable **marketing automation** if present.

This stops tracking cookies, database writes, and associated processing. It also improves site performance -- the marketing module generates significant database activity on every page view.

If you need marketing analytics, use a dedicated tool (Google Analytics, Matomo) that works via JavaScript snippets independent of the CMS.

### 2. Audit Admin User Accounts

1. In the Kentico admin, navigate to **Users** (or **Administration > Users**).
2. Review every account:
   - **Remove or disable** accounts for people who no longer need access.
   - **Enforce strong passwords** on all remaining accounts. Kentico 8--12 does not enforce password complexity by default.
   - **Check for default accounts.** Some installations have accounts like `administrator` or `admin` with default or empty passwords.
3. Check the **Event Log** for failed login attempts -- these indicate someone is probing your admin login.

**Default empty-password accounts:** Some Kentico installations ship with default accounts (e.g., `administrator`, `admin`, `andy`) that may have empty or default passwords. Test logging in with common usernames and empty passwords. If it works, change the password immediately or disable the account.

---

## Verification

Use the verification steps in [Chapter 2](02-lock-down-admin-paths.md) for `/CMSInstall/` and in [Chapter 3](03-neutralize-the-staging-service.md) for staging endpoints.

For this chapter: confirm in the Kentico admin that **Settings > On-line marketing** shows tracking and related features off, and that the user list contains only active, authorized accounts with strong passwords.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Disable online marketing features | 15 min | -- |
| Audit admin accounts and enforce passwords | 30 min | $75 |
| **Total** | **30--60 min** | **$75--150** |

---

*Previous: [Chapter 9 -- Add a Web Application Firewall](09-add-a-web-application-firewall.md) | Next: [Chapter 11 -- Detect Compromise and Malware](11-detect-compromise-and-malware.md)*
