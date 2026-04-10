# Chapter 7: Protect File Uploads

If attackers can upload files to your server, they can upload malicious code that gives them control. Even if your site does not have a public upload form, the CMS admin interface has upload features that may be exposed.

---

## What Is This Issue

Kentico has multiple file upload mechanisms: media libraries, document attachments, BizForm file fields, and the ContentUploader component. These features allow content editors to upload images, PDFs, and other files through the admin interface. The uploaded files are stored on the server's file system and served to visitors.

Three vulnerabilities make this dangerous:

**CVE-2019-12102 (CVSS 9.1) -- Unauthenticated Media Library Access:** The media library management interface at `/CMSModules/MediaLibrary/FormControls/LiveSelectors/InsertImageOrMedia/Tabs_Media.aspx` is accessible without authentication when default permissions are in place. An attacker can browse, upload, and manage files through this interface. Kentico disputes this CVE, stating that administrators are responsible for configuring permissions -- but the default configuration leaves the endpoint wide open.

**CVE-2018-19453 (CVSS 8.8) -- Unrestricted File Upload:** The media library MultiFileUploader handler at `/CMSModules/MediaLibrary/CMSPages/Authenticated/MultiFileUploader.ashx` does not validate file extensions on upload in versions prior to Kentico 11.0.45. An attacker who can reach this endpoint can upload `.aspx` web shells directly -- no ZIP trick or other bypass needed. When combined with CVE-2019-12102 (unauthenticated access), this creates an unauthenticated remote code execution chain. This CVE was exploited in the wild in April 2026 to deploy web shells and post-exploitation binaries on a Kentico 11 site.

**CVE-2025-32370 (CVSS 9.8/7.2) -- ZIP Extension Bypass:** Kentico's ContentUploader enforces an allowlist of permitted file extensions. But when a `.zip` file is uploaded, the CMS automatically extracts its contents without checking the extensions of the files inside. An attacker can package a web shell (`.aspx`) inside a `.zip` file, upload it through an accessible upload endpoint, and Kentico will extract the web shell to a web-accessible directory.

These three CVEs each enable web shell placement through a different mechanism: CVE-2019-12102 provides unauthenticated _access_ to the upload interface, CVE-2018-19453 allows uploading _dangerous file types_ without validation, and CVE-2025-32370 provides a _ZIP bypass_ around extension checks. Even without these specific CVEs, any uploaded file with a server-executable extension (`.aspx`, `.ashx`, `.exe`) in a web-accessible directory is a potential code execution vector.

## Why It Matters to Your Business

A successful file upload attack gives the attacker the ability to run arbitrary code on your server. From there, they can read your database (customer data, form submissions), modify your website content, install persistent backdoors, or use your server to attack others. The 2022 and 2023 attack campaigns against Kentico sites used uploaded web shells as their primary persistence mechanism.

## Who Is Affected

| CVE            | Kentico 8 | Kentico 9 | Kentico 10 | Kentico 11 | Kentico 12 |
| -------------- | --------- | --------- | ---------- | ---------- | ---------- |
| CVE-2019-12102 | Likely    | Likely    | Likely     | Confirmed  | Confirmed  |
| CVE-2018-19453 | Likely    | Likely    | Likely     | < 11.0.45  | Likely     |
| CVE-2025-32370 | Uncertain | Uncertain | Uncertain  | Uncertain  | Uncertain  |

CVE-2019-12102 affects all versions where default media library permissions are in place. CVE-2018-19453 is confirmed patched at Kentico 11.0.45; the MultiFileUploader exists in all versions, so earlier majors are likely affected at unpatched hotfix levels. CVE-2025-32370 was confirmed on Kentico 13 but the ContentUploader infrastructure exists in earlier versions.

---

## How to Fix It

This is a defense-in-depth approach with four primary layers.

### Layer 1: Block Admin Upload Paths

If you have implemented the admin path lockdown from [Chapter 2](02-lock-down-admin-paths.md), the `/CMSModules/` path is already IP-restricted. This prevents CVE-2019-12102 and CVE-2018-19453 from being exploited remotely because neither the media library interface nor the MultiFileUploader handler is reachable.

Verify this is in place before relying on the other layers.

### Layer 2: Disable Script Execution in Upload Directories

Even if an attacker manages to place a `.aspx` file in an upload directory, you can prevent IIS from executing it by restricting the directory to serve static files only.

Create a `web.config` with this content in each directory where uploads are stored—for most sites, a single file at `/<SiteName>/` covers `media/`, `files/`, `BizFormFiles/`, and other content under that folder; add a separate copy only for paths outside the site folder (rare).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
  <system.webServer>
    <handlers>
      <clear />
      <add name="StaticFile" path="*" verb="*"
           modules="StaticFileModule"
           resourceType="Either" requireAccess="Read" />
    </handlers>
  </system.webServer>
</configuration>
```

Apply this to:

| Directory                   | Purpose                                                                                                                                                                                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `/<SiteName>/`              | Site uploads: media library (`media/`), document attachments (`files/`), BizForm uploads (`BizFormFiles/`), and other site-scoped storage under this folder                             |
| `/App_Data/CMSTemp/`        | MultiFileUploader temp storage -- the upload handler writes files here before moving them to the media library; in the 2026 attack, web shells placed in this path were executed by IIS |
| Any custom upload directory | Custom file storage (if outside `/<SiteName>/`)                                                                                                                                         |

This strips all script handlers from the directory. Uploaded `.aspx` or `.ashx` files will be served as static text instead of being executed by the ASP.NET pipeline.

**On Azure App Service:** The same `web.config` approach works. Include these files in your deployment package so they are always present. The Azure App Service file system at `D:\home` is persistent, but having them in your deployment artifact ensures they survive any redeployment.

### Layer 3: Restrict Allowed File Extensions

In the Kentico admin, restrict which file types can be uploaded:

1. Navigate to **Settings > Content > Media** (or **Settings > System > Files**, depending on version).
2. Review the **Allowed file extensions** list.
3. **Remove** archive formats: `.zip`, `.rar`, `.7z`, `.tar`, `.gz`
4. **Remove** executable extensions: `.aspx`, `.ashx`, `.exe`, `.bat`, `.ps1`, `.dll`, `.com`, `.cmd`, `.vbs`, `.js`, `.wsf`
5. **Keep** only safe types needed by your content editors: `.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.svg`, `.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`

Also review BizForm file upload fields:

1. Navigate to **BizForms** in the admin.
2. For each form with a file upload field, check the allowed extensions setting on that field.
3. Restrict to safe types only.

### Layer 4: Restrict File System Permissions

The IIS application pool identity should have **read-only** access to the web application root. Write access should only be granted to specific directories:

- `/App_Data/` -- Kentico stores data, logs, and search indexes here
- `/CMSSiteUtils/` -- Kentico site utilities and writable workspace used by the application
- `/<SiteName>/` -- Full site folder: media library (`media/`), document attachments (`files/`), BizForm uploads (`BizFormFiles/`) when stored under the site, and related upload paths

On Windows Server, configure this via NTFS permissions:

1. Right-click the web root folder > Properties > Security.
2. Find the IIS app pool identity (e.g., `IIS APPPOOL\YourSiteName` or `IIS_IUSRS`).
3. Set permissions to **Read & Execute** for the web root.
4. Grant **Modify** on `/<SiteName>/` for the **whole site folder** (covers `media/`, `files/`, `BizFormFiles/`, and other subfolders Kentico writes under that path), and on `/App_Data/` and `/CMSSiteUtils/` only—not on the web root generally.

This prevents attackers from writing files to the web root even if they gain application-level access through a vulnerability.

### Additional: Configure Media Library Permissions in Kentico

For defense-in-depth, configure media library permissions within Kentico itself:

1. Navigate to **Media libraries** in the admin.
2. Select each library and go to the **Security** tab.
3. Set `FileCreate`, `FileDelete`, `FileModify`, and `LibraryAccess` to **Authenticated users** or specific roles only.
4. Remove permissions from the public/everyone group.
5. In **Settings > Content > Media > Security**, turn on **Check file permissions** (if available in your version).

---

## Verification

```bash
# Check media library admin interface is blocked
curl -s -o /dev/null -w "%{http_code}" \
  "https://yoursite.com/CMSModules/MediaLibrary/FormControls/LiveSelectors/InsertImageOrMedia/Tabs_Media.aspx"
# Expected: 404 (blocked by admin path rule)

# Check upload directories are not browsable
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/<SiteName>/BizFormFiles/"
# Expected: 404 or 403

curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/App_Data/"
# Expected: 404 or 403
```

To verify script execution is disabled in media directories, you would need to place a test `.aspx` file in the directory and confirm it is served as text rather than executed. Only do this on a test/staging environment.

---

## Effort Estimate

| Task                                               | Time           | Cost at $150/hr |
| -------------------------------------------------- | -------------- | --------------- |
| Verify admin path blocking covers upload endpoints | 15 min         | --              |
| Create web.config files for upload directories     | 30 min         | $75             |
| Restrict allowed file extensions in Kentico        | 30 min         | $75             |
| Configure file system permissions                  | 30 min         | $75             |
| Configure media library permissions in Kentico     | 30 min         | $75             |
| Verification                                       | 15 min         | --              |
| **Total**                                          | **2--3 hours** | **$300--450**   |

---

_Previous: [Chapter 6 -- Enforce HTTPS and Security Headers](06-enforce-https-and-security-headers.md) | Next: [Chapter 8 -- Harden Forms and Inputs](08-harden-forms-and-inputs.md)_
