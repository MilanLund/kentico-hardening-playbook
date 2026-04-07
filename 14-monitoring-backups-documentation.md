# Chapter 14: Monitoring, Backups, and Documentation

Hardening is a one-time effort. Monitoring is ongoing. You need to know when something goes wrong, have the ability to recover, and ensure that whoever manages this system next can understand it.

---

## What Is This Issue

A hardened site is not a forgotten site. Servers need patching, backups need testing, logs need reviewing, and the knowledge of how the system works needs to survive staff changes. Legacy systems most often fail not from technology breakdown but from knowledge loss -- the person who set it up leaves, and nobody knows how it works or what to do when something breaks.

## Why It Matters to Your Business

- Without backups, a server failure or successful attack means permanent data loss.
- Without monitoring, a compromise or outage can go undetected for weeks.
- Without documentation, a simple configuration change becomes a research project.

---

## How to Fix It

### 1. Automated Database Backups

Your Kentico database contains all your content, form submissions, user accounts, and configuration. Losing it means losing everything.

**On SQL Server (VM / on-premises):**

Set up a SQL Server Maintenance Plan or a scheduled SQL Agent job:

```sql
BACKUP DATABASE [YourKenticoDB]
TO DISK = N'D:\Backups\YourKenticoDB_Full.bak'
WITH FORMAT, COMPRESSION, CHECKSUM;
```

Schedule this daily. Use a separate maintenance plan for weekly full and daily differential backups if the database is large.

**Critical:** Store backups off-server. If the server is compromised or fails, local backups are lost too. Copy to:
- A separate file share / NAS
- Azure Blob Storage
- AWS S3
- Any off-site location

**Retention:** Keep at least 30 days of daily backups. For compliance requirements, keep longer.

**Test restores quarterly.** A backup you have never tested restoring is not a backup. Restore to a test environment and verify the database works.

**On Azure SQL Database:**

Azure SQL provides automatic backups with point-in-time restore (up to 35 days retention). This is already better than many on-premises setups. For longer retention, configure Long-Term Retention (LTR) policies in the Azure portal.

### 2. Application File Backups

Kentico's application files (templates, binaries, configuration, media on disk) also need backup:

- On a VM: Include the web application folder in your server backup strategy.
- On Azure App Service: Use **App Service Backup** (requires Standard tier or above) or keep your deployment package in source control / build artifacts.

**Best practice:** Keep your deployment package in source control. If the App Service is ever destroyed, you can redeploy from the repository.

### 3. Uptime Monitoring

External monitoring catches outages before your visitors (or your boss) tell you about them.

**Free options:**
- [UptimeRobot](https://uptimerobot.com/) -- 50 monitors free, 5-minute check intervals
- [Freshping](https://www.freshworks.com/website-monitoring/) -- free tier available

**Paid options:**
- Pingdom, Datadog, or your hosting provider's monitoring

Configure monitors for:
- **HTTPS availability** -- alerts when the site is down
- **SSL certificate expiry** -- alerts before the certificate expires
- **Response time** -- alerts when page load exceeds a threshold (e.g., 5 seconds)

### 4. IIS Log Review

IIS logs record every HTTP request. Reviewing them periodically catches suspicious activity. First identify the correct site log folder instead of assuming `W3SVC1`:

**What to look for:**

```powershell
# Discover the site ID first
C:\Windows\System32\inetsrv\appcmd.exe list site

# Requests to staging service (should be zero from external IPs)
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC<YourSiteId>\*.log" -Pattern "SyncServer.asmx"

# POST requests to admin paths
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC<YourSiteId>\*.log" -Pattern "POST.*/CMSModules/"

# 404 responses from your blocking rules (confirms rules are working)
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC<YourSiteId>\*.log" -Pattern " 404 "

# Repeated 500 errors (may indicate exploitation attempts)
Select-String -Path "C:\inetpub\logs\LogFiles\W3SVC<YourSiteId>\*.log" -Pattern " 500 " |
  Group-Object { $_ -replace '.*(\d{4}-\d{2}-\d{2}).*','$1' } |
  Sort-Object Count -Descending
```

On Azure App Service, use `D:\home\LogFiles`, the live log stream, or your Application Insights / Log Analytics sink instead of `C:\inetpub\logs\LogFiles\...`.

Schedule a weekly review, or set up automated alerting on these patterns using Windows Event Log forwarding or a log aggregation tool.

### 5. File Integrity Monitoring

Set up the monitoring script from [Chapter 11](11-detect-compromise-and-malware.md) as a Windows Scheduled Task that runs daily. Configure it to send an email alert if any `.aspx`, `.ashx`, or `.dll` files have changed unexpectedly.

### 6. Windows and SQL Server Updates

Even though Kentico itself is unsupported, the underlying OS and database continue to receive patches. Keep them current:

- **Windows Update:** Enable automatic updates for security patches, or schedule a monthly maintenance window for manual patching.
- **SQL Server:** Apply cumulative updates quarterly.
- **.NET Framework:** Updates are delivered through Windows Update.

On Azure App Service and Azure SQL, this is handled automatically.

### 7. Documentation

Create a written document covering:

| Section | What to Record |
|---------|---------------|
| **Server** | OS version, IP address, RDP/SSH access, hosting provider, admin credentials location |
| **IIS** | Site name, binding (hostname, port, certificate), app pool identity, physical path |
| **Kentico** | Exact version and hotfix level, license type and key location, database name and connection string |
| **Database** | SQL Server version, database name, backup schedule and storage location, service account |
| **Admin accounts** | List of Kentico admin accounts and who owns them (not passwords -- store those in a password manager) |
| **Custom code** | Location of custom web parts, templates, and any non-standard modifications |
| **Hardening** | What was done (reference this playbook), what IP addresses are whitelisted, what modules are disabled |
| **Deployment** | How to deploy changes, where the source/artifacts live, build steps |
| **Contacts** | Who to call for server issues, DNS changes, hosting problems |

Store this document in a shared location (SharePoint, Google Drive, internal wiki) accessible to the team. Update it when anything changes.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Set up database backup schedule | 1 hour | $150 |
| Set up off-site backup storage | 30 min | $75 |
| Configure uptime monitoring | 30 min | $75 |
| Set up file integrity monitoring | 1 hour | $150 |
| Write system documentation | 1--2 hours | $150--300 |
| **Total (initial setup)** | **4--5 hours** | **$600--750** |
| **Ongoing: log review, monitoring** | **1 hour/month** | **$150/month** |

---

*Previous: [Chapter 13 -- Azure-Specific Hardening](13-azure-specific-hardening.md) | Next: [Chapter 15 -- The Migration Decision](15-the-migration-decision.md)*
