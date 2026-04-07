# Chapter 13: Azure-Specific Hardening

If your Kentico site runs on Microsoft Azure, some hardening steps work differently than on a traditional Windows Server. Azure also provides managed services that handle OS and database patching automatically, removing two of the biggest long-term infrastructure risks.

---

## What Is This Issue

Clients running legacy Kentico on Azure typically have one of two configurations:

- **Azure VM (IaaS):** A Windows Server VM running IIS, with SQL Server on another VM or on Azure SQL Database. This is essentially the same as on-premises -- you have full control over IIS, the file system, and Windows configuration. All the hardening steps from the other chapters apply directly.

- **Azure App Service + Azure SQL Database (PaaS):** Kentico deployed to a managed App Service (Windows plan), database on Azure SQL. Here you do not have direct access to IIS Manager, cannot install IIS modules through the GUI, and do not have full OS control.

This chapter focuses on the **PaaS setup** (App Service + Azure SQL), since the VM setup is straightforward.

## Why It Matters

Azure PaaS removes two major long-term risks: unpatched OS and unpatched SQL Server. The underlying OS is patched automatically by Microsoft. Azure SQL handles database patching, backups, and security monitoring. But you still need to harden the **application layer** -- blocking CMS paths, disabling staging, adding security headers -- and the approach differs because you cannot use IIS Manager.

---

## How to Harden on Azure App Service

### 1. IP-Restricting Admin Paths

On Azure App Service, you do not have IIS Manager. All IIS configuration goes through `web.config`. The complication: **`{REMOTE_ADDR}` may show the Azure load balancer's IP** instead of the real client IP. Use the `X-Forwarded-For` header instead.

```xml
<rule name="Block CMS Admin Paths" stopProcessing="true">
  <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/Staging/SyncServer\.asmx|CMSPages/SyncServer\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{HTTP_X_FORWARDED_FOR}" pattern="^(YOUR_ADMIN_IP_1|YOUR_ADMIN_IP_2)" negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404" statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

Use the `^` anchor without `$` because `X-Forwarded-For` may contain multiple IPs in a comma-separated chain.

### 2. Adding a WAF with Azure Front Door

For robust protection, place Azure Front Door with a WAF policy in front of the App Service:

1. **Create an Azure Front Door** resource in the Azure portal.
2. **Create a WAF policy** with custom rules that block Kentico admin paths. Add exception conditions for your admin IP addresses.
3. **Enable managed rule sets** (Microsoft Default Rule Set, Bot Manager).
4. **Lock the App Service** to accept traffic only from Azure Front Door:
   - In App Service > **Networking** > **Access Restrictions**, add a rule allowing only the **AzureFrontDoor.Backend** service tag.
   - This prevents bypass via the `*.azurewebsites.net` URL.

**Budget alternative:** Use Cloudflare (free tier) instead of Azure Front Door, and restrict the App Service to accept traffic only from Cloudflare IP ranges.

### 3. Security Headers and HTTPS

**HTTPS:** Azure App Service provides free managed SSL certificates for custom domains. In App Service > **TLS/SSL settings**, set **HTTPS Only** to **On**.

**Security headers:** All headers go through `web.config` since you cannot use IIS Manager. The configuration is identical to [Chapter 6](06-enforce-https-and-security-headers.md).

### 4. Disabling Script Execution in Upload Directories

Place `web.config` files in upload directories (e.g., `/<SiteName>/media/`, `/BizFormFiles/`) with the static-file-only handler configuration from [Chapter 7](07-protect-file-uploads.md). This works identically on Azure App Service as on IIS.

**Include these files in your deployment package.** The App Service file system at `D:\home` is persistent, but can be reset during certain operations. Having them in your deployment artifact ensures they are always present.

### 5. Database: Azure SQL

Azure SQL Database is a fully managed PaaS service. Advantages for legacy Kentico:

| Feature | Azure SQL | SQL Server on VM |
|---------|-----------|------------------|
| Patching | Automatic | Manual |
| Backups | Automatic (point-in-time restore, up to 35 days) | Manual setup |
| Threat detection | Built-in | Separate tooling |
| Geo-redundant backups | Available | Manual |
| SQL Server EOL concerns | None | You manage lifecycle |

Kentico 8--12 databases work on Azure SQL. Azure SQL supports database compatibility levels back to SQL Server 2008 (level 100). No changes to your database are required.

**Considerations:** Azure SQL has some T-SQL limitations vs. full SQL Server (no SQL Agent, no linked servers, no CLR assemblies by default). Kentico's standard functionality does not rely on these. Custom SQL Agent jobs or CLR-based stored procedures would need reworking.

### 6. Monitoring

**Application Insights:** Enable it on the App Service without changing the Kentico codebase. Azure auto-instruments .NET Framework apps at the platform level. You get request rates, response times, failure rates, exception tracking, and dependency monitoring.

Set up alert rules for:
- HTTP 500 error rate spikes
- Response time above a threshold
- Availability test failures

**Log Analytics:** Route App Service logs to a Log Analytics workspace. Query for:
- Repeated requests to `/CMSPages/SyncServer.asmx`
- POST requests to `/CMSModules/` from non-whitelisted IPs
- 403 responses from your URL Rewrite rules (confirms rules are working)

### 7. App Service Tier Selection

| Tier | Monthly Cost | Suitable? | Notes |
|------|-------------|-----------|-------|
| Free / Shared | $0--10 | No | No custom domains, no SSL, shared compute |
| Basic B1 | ~$55 | Barely | 1 core, 1.75 GB RAM. Very low traffic only |
| **Standard S1** | **~$70** | **Yes** | **Minimum recommended.** Auto-scale, deployment slots, daily backups |
| Standard S2 | ~$140 | Yes | 2 cores, 3.5 GB RAM. Moderate traffic and forms |
| Premium P1v3 | ~$120 | Yes | Better price/performance on newer hardware |

Kentico's admin is memory-hungry (Web Forms ViewState and session). If editors use the admin actively, choose S2 or P1v3. If the admin is rarely used and the public site is the main workload, S1 is sufficient.

---

## Cost Comparison

**Typical Azure PaaS setup for a legacy Kentico brochure site:**

| Component | Monthly Cost |
|-----------|-------------|
| App Service Standard S1 | ~$70 |
| Azure SQL Standard S1 (20 DTU) | ~$25 |
| Azure Front Door (basic) | ~$35 + data charges |
| Storage account (backups) | ~$5 |
| **Total** | **~$135/month** |

**Budget option (Cloudflare free tier instead of Front Door):**

| Component | Monthly Cost |
|-----------|-------------|
| App Service Standard S1 | ~$70 |
| Azure SQL Standard S1 | ~$25 |
| Cloudflare (free) | $0 |
| Storage account | ~$5 |
| **Total** | **~$100/month** |

A managed Windows Server VM with SQL Server licensing on Azure often costs $150--300/month. The PaaS option is usually cheaper and lower maintenance.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| web.config admin path rules (with X-Forwarded-For) | 1--2 hours | $150--300 |
| Azure Front Door + WAF setup | 2--3 hours | $300--450 |
| Security headers in web.config | 1 hour | $150 |
| App Service access restrictions | 30 min | $75 |
| Enable Application Insights | 30 min | $75 |
| **Total** | **5--7 hours** | **$750--1,050** |

For sites already on Azure App Service with basic configuration, the effort is on the lower end. For sites migrating from VM to App Service as part of this work, add 4--8 hours for the migration itself.

---

*Previous: [Chapter 12 -- Upgrade Your Infrastructure](12-upgrade-your-infrastructure.md) | Next: [Chapter 14 -- Monitoring, Backups, and Documentation](14-monitoring-backups-documentation.md)*
