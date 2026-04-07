# Chapter 4: Apply Final Hotfixes

Kentico released security and bug-fix hotfixes throughout the supported lifetime of each version. The final hotfix for your version contains every patch ever issued. If you have not applied it, known exploits may work against your site.

---

## What Is This Issue

Software patches fix known security vulnerabilities. During the years Kentico actively supported versions 8 through 12, they released cumulative hotfixes that addressed security issues, bugs, and stability problems. Each hotfix includes all previous fixes -- so the final hotfix for your version is the most complete protection available without upgrading.

Many sites were installed years ago and never updated. The admin may have been set up at version 10.0.0 and left there. That means every security patch issued between the initial release and the end of support is missing.

## Why It Matters to Your Business

The specific hotfix level determines whether certain CVEs are exploitable on your site. For example:

- CVE-2019-10068 (staging service RCE) is patched in Kentico 12.0.15. If you are running 12.0.14 or earlier, the exploit works.
- CVE-2017-17736 (installation wizard takeover) is patched in Kentico 10.0.48. If you are running 10.0.47 or earlier, the wizard can be used to create admin accounts.

Hotfixes are free. Kentico made them available on DevNet for all licensed versions. Applying the final hotfix is one of the easiest and most impactful security steps -- typically under 2 hours including backup and testing.

## Who Is Affected

All Kentico 8--12 installations that are not on the final hotfix level.

---

## Final Hotfix Levels

| Kentico Version | Final Hotfix | Key Security Fixes Included |
|----------------|--------------|-----------------------------|
| **Kentico 8.2** | **8.2.50** | CVE-2015-7822 (XSS), CVE-2015-7823 (open redirect), general security fixes |
| **Kentico 9.0** | **9.0.51** | CVE-2017-17736 (installation wizard), CVE-2019-10068 (staging RCE) |
| **Kentico 10.0** | **10.0.52** | CVE-2017-17736, CVE-2019-10068, general security fixes |
| **Kentico 11.0** | **11.0.49** | CVE-2019-10068 (staging RCE), CVE-2019-12102 (media library) fixes |
| **Kentico 12.0** | **12.0.103** | CVE-2019-10068, multiple security improvements |

Kentico 8.0 and 8.1 have their own final hotfix levels. If you are on these versions, check the [Kentico DevNet hotfixes page](https://devnet.kentico.com/downloads/hotfixes) for the exact number.

---

## How to Check Your Current Hotfix Level

### Method A: Admin Panel

1. Log into the Kentico admin.
2. In the **top bar**, open the **question mark icon** (titled "Open Help toolbar"). The Kentico version appears there in a format like `v10.0.52` or `v12.0.103`.

**Note:** The **System > System information** page (K8--10) or **Administration > System > System information** (K11--12) exists across all versions but shows server and environment details (machine name, ASP.NET account, ASP.NET version, application pool, trust level, your IP address) -- not the Kentico product version itself. For the same admin-based check in more detail, see [Chapter 1 -- Method A](01-assess-your-risk.md#method-a-admin-panel-if-you-have-access).

### Method B: DLL File Version

On the server, check the file version of the main Kentico DLL:

```powershell
(Get-Item "C:\inetpub\wwwroot\YourSite\bin\CMS.Base.dll").VersionInfo.FileVersion
```

The version number maps to the hotfix level.

### Method C: Meta Generator Tag

If the generator meta tag is still in the page source (see [Chapter 5](05-remove-version-fingerprints.md)), it shows the exact build number:

```html
<meta name="generator" content="Kentico CMS 10.0 (build 10.0.5200)" />
```

---

## How to Apply the Final Hotfix

### Step 1: Back Up Everything

Before applying any hotfix:

1. **Back up the database.** In SQL Server Management Studio: right-click the database > Tasks > Back Up. Store the backup file off-server.
2. **Back up the web application files.** Copy the entire site folder (or create a ZIP) to a backup location.
3. **Document your current version.** Note the exact version from the admin **Help toolbar** (question mark in the top bar), or using Method B or C in [How to Check Your Current Hotfix Level](#how-to-check-your-current-hotfix-level).

### Step 2: Download the Hotfix

1. Go to the [Kentico DevNet hotfixes page](https://devnet.kentico.com/downloads/hotfixes).
2. Select your Kentico version.
3. Download the latest (final) hotfix package.

You run **`Hotfix_<version>.exe`** from DevNet; it installs the **Kentico Hotfix Utility** (`Hotfix.exe`) and supporting files (by default under `C:\Program Files\Kentico\<version>\Hotfix<version>`). For remote servers, the utility can also **generate** a deployable file set via command-line **`/deploy`** (flags differ by .NET and **web site** vs **web application** project type -- see the version-specific docs below).

### Step 3: Apply the Hotfix

Official hotfix guidance is **largely the same** from Kentico 8.2 through 12: a **complete** Kentico project (solution, `GlobalAssemblyInfo.cs`, **`CMS`** and **`Lib`** folders), the **Hotfix Utility**, file updates, and **SQL scripts** when the hotfix includes database changes. Follow the article for your major version:

- [Kentico 12 (SP)](https://docs.kentico.com/k12sp/installation/hotfix-instructions-kentico-12)
- [Kentico 11](https://docs.kentico.com/k11/installation/hotfix-instructions-kentico-11)
- [Kentico 10](https://docs.kentico.com/k10/installation/hotfix-instructions-kentico-10)
- [Kentico 9](https://docs.kentico.com/k9/installation/hotfix-instructions-kentico-9)
- [Kentico 8.2](https://docs.kentico.com/k82/installation/hotfix-instructions-kentico-8-2)

**Baseline (all versions):**

1. **Prefer a local or staging instance first.** Kentico documents applying the hotfix to a full local copy, testing, then redeploying; hotfixing production in place is generally **not** recommended (stated explicitly for Kentico 12).
2. If **virtual objects** are stored on the file system (deployment mode / source control), move them **back into the database** before the hotfix; restore that mode afterward if you still need it.
3. Run **`Hotfix.exe`**, select the project folder, and update **Kentico files** and **SQL script** (and **Setup files** in advanced mode if you maintain installers and external utilities). Resolve any **file conflicts** with customized files per the wizard (for example `.new` / `.deleted` sidecars).
4. For **web application** projects, **open the solution in Visual Studio and rebuild** after files are updated.
5. Execute scripts from the hotfix **`SQL`** folder when required: for a single database, typically **`Hotfix_separated.sql`** then **`Hotfix_default.sql`**; for separated databases, run each script on the correct database. **Skip empty scripts** if the hotfix has none for that component.
6. **Deploy** to the server (stop the app pool or use **`App_Offline.htm`** during uploads if needed). After deployment, load the **Kentico administration** first so first-request upgrade work can finish. On **MVC** setups, use the **administration** URL for that step, not only the MVC live site.
7. Have all admin users **clear the browser cache**. Check the **Event log** after the procedure (Kentico 12 notes errors with source **`HotfixProcedure`**).

**Separate MVC live site (in addition to the Kentico admin app):** After the administration application is hotfixed, update the MVC project’s NuGet packages to the **same** hotfix level, then rebuild and redeploy -- **Kentico.Libraries** (Kentico 9--11) or **Kentico.AspNet.Mvc** (Kentico 12, including dependencies such as **Kentico.AspNet.Mvc.Libraries** where applicable). Each version’s hotfix article above has an **Applying the hotfix to MVC projects** section.

**Source code installations:** Use the **Hotfix Instructions -- Source Code** page linked from the same documentation tree for your version.

**Azure App Service / SQL Azure:** Same pattern as in the docs -- hotfix locally, rebuild, redeploy; run SQL scripts against the cloud database when the utility does not apply them for you. Use Azure SQL backups or point-in-time restore before changes.

### Step 4: Verify

1. Log into the admin panel.
2. Confirm the updated version in the admin **Help toolbar** (top bar, question mark icon), or cross-check `CMS.Base.dll` / the meta generator tag as above.
3. Browse the public site and test key functionality (page loading, forms, media files).
4. Check the Kentico Event Log for errors.

---

## What If You Cannot Apply Hotfixes?

Some sites may have been customized in ways that conflict with hotfix updates (modified core DLLs, patched source code, custom builds). In that case:

- **The URL Rewrite rules and path blocking from [Chapters 2](02-lock-down-admin-paths.md) and [3](03-neutralize-the-staging-service.md) are even more critical.** They provide mitigation for the vulnerabilities that the hotfix would have patched.
- **A WAF ([Chapter 9](09-add-a-web-application-firewall.md))** provides an additional layer of protection against exploit patterns.
- **Test the hotfix in a staging environment first.** Clone the database and site to a test server, apply the hotfix there, and verify that custom functionality still works.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Check current version | 10 min | -- |
| Back up database and files | 30--60 min | $75--150 |
| Download and apply hotfix | 30--60 min | $75--150 |
| Test site functionality | 30--60 min | $75--150 |
| **Total** | **2--3 hours** | **$300--450** |

For sites with a **separate MVC application**, allow an additional 1--2 hours for NuGet alignment, rebuild, and deployment on top of the administration hotfix.

---

*Previous: [Chapter 3 -- Neutralize the Staging Service](03-neutralize-the-staging-service.md) | Next: [Chapter 5 -- Remove Version Fingerprints](05-remove-version-fingerprints.md)*
