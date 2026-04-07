# Chapter 12: Upgrade Your Infrastructure

Your website runs on a stack of software -- operating system, database server, and runtime framework. Even though the CMS itself is no longer supported, keeping the infrastructure layers current gives you security patches at every level below the application.

---

## What Is This Issue

Kentico 8--12 runs on Windows Server, IIS, .NET Framework, and SQL Server. Each of these has its own support lifecycle. If the operating system or database server stops receiving security patches, your entire server becomes vulnerable -- not just the CMS, but everything running on it.

Many legacy Kentico sites are still running on Windows Server 2012 R2 (out of support since October 2023), SQL Server 2014 (out of support since July 2024), or even older versions. These servers do not receive security patches for newly discovered OS-level and database-level vulnerabilities.

## Why It Matters to Your Business

An unpatched operating system or database server is a vulnerability that affects everything on the machine, not just Kentico. OS-level exploits can give attackers access without ever touching the CMS. Database vulnerabilities can expose all your data directly.

Upgrading the infrastructure underneath the application -- without changing the application itself -- buys you years of security patches with minimal risk to the site functionality.

## Who Is Affected

All Kentico 8--12 installations, regardless of Kentico version. This is about the infrastructure stack, not the CMS.

---

## The Dependency Chain

### Windows Server

| Version | Extended Support Ends | Security Patches Until |
|---------|----------------------|----------------------|
| Server 2012 R2 | October 2023 | **Ended** |
| Server 2016 | January 2027 | January 2027 |
| Server 2019 | January 2029 | January 2029 |
| Server 2022 | October 2031 | October 2031 |
| Server 2025 | ~November 2034 | ~November 2034 |

.NET Framework 4.8 is a Windows component. It ships pre-installed with Server 2019, 2022, and 2025. Microsoft has stated it will continue to ship with future Windows releases -- they cannot remove it because too much enterprise software depends on it. Its support lifecycle is tied to the OS.

**Recommendation:** Move to Server 2022 or Server 2025. This gives you OS-level security patches through 2031 or 2034 without changing the application.

### SQL Server

| Version | Extended Support Ends |
|---------|-----------------------|
| SQL Server 2014 | July 2024 (**Ended**) |
| SQL Server 2016 | July 2026 |
| SQL Server 2017 | October 2027 |
| SQL Server 2019 | January 2030 |
| SQL Server 2022 | January 2033 |

Kentico 8--12 databases work with SQL Server 2019 and 2022. These versions are backward-compatible -- the T-SQL queries and ADO.NET data access layer Kentico uses have not changed.

**Recommendation:** Upgrade to SQL Server 2022 for support through January 2033. Or use Azure SQL Database, which handles patching automatically (see [Chapter 13](13-azure-specific-hardening.md)).

### .NET Framework

The final version is **.NET Framework 4.8.1**. It includes the latest runtime security fixes and is backward-compatible with Kentico 8--12. Install it on your server if it is not already present.

.NET Framework 4.8.x will exist as long as Windows Server exists. ASP.NET Web Forms, which Kentico's Portal Engine uses, runs on .NET Framework on IIS. This has not changed and will not change.

### TLS

IIS on Server 2022/2025 supports TLS 1.2 and TLS 1.3. .NET Framework 4.8 uses TLS 1.2 by default for outbound connections. There is no announced timeline for dropping TLS 1.2. This is not a limiting factor.

---

## How to Upgrade

### Windows Server Upgrade

**In-place upgrade** (simpler, higher risk):

1. Back up the entire server (full disk image).
2. Run the Windows Server upgrade from the installation media.
3. Verify IIS features are enabled after upgrade: .NET Extensibility 4.x, ASP.NET 4.x, ISAPI Extensions, ISAPI Filters.
4. Test the Kentico site.

**Migration to a new server** (recommended):

1. Provision a new server with Server 2022 or 2025.
2. Install IIS and configure the required features.
3. Copy the Kentico web application files.
4. Restore the database to the new SQL Server instance.
5. Update the connection string in `web.config`.
6. Test thoroughly.
7. Update DNS to point to the new server.

The migration approach is lower risk because you keep the old server as a fallback.

**Caveats:** On Server 2022/2025, you may need to manually enable IIS role features more carefully than on older versions. This is a configuration step, not a compatibility issue. Kentico 8--12 was never officially tested against Server 2022/2025 by Kentico, but .NET Framework backward compatibility is very reliable in practice.

### SQL Server Upgrade

1. Back up the database.
2. Install SQL Server 2022 (or use Azure SQL).
3. Restore the database to the new instance.
4. Update the connection string in Kentico's `web.config`.
5. Test.

SQL Server maintains backward compatibility with older database compatibility levels. Your Kentico database can run at its original compatibility level without changes.

### .NET Framework 4.8.1

On Server 2022, .NET Framework 4.8 or 4.8.1 is pre-installed. On older servers, download and install .NET Framework 4.8.1 from Microsoft. It is a drop-in update -- no code changes required.

---

## The Realistic Timeline

For a hardened Kentico 8--12 brochure site on modern infrastructure:

| Year | What Happens |
|------|-------------|
| **2026** | Harden the site, upgrade Server + SQL, apply final hotfix, lock down admin, add WAF. Site is secure and performant. |
| **2027--2029** | Nothing changes. OS patched, SQL patched, runtime supported. Routine maintenance only. |
| **2029** | Server 2019 exits extended support. Server 2022/2025 still fully supported. |
| **2030** | SQL Server 2019 exits support. SQL Server 2022 still covered (to 2033). |
| **2031** | Server 2022 exits support. Server 2025 still covered (to 2034). |
| **2032--2034** | Running on Server 2025 + SQL Server 2022. .NET Framework 4.8 still ships with the OS. |
| **2035+** | Server 2025 exits support. You need the next Windows Server version. Finding anyone who understands Kentico 8 will be genuinely difficult. |

**Realistic production lifespan:** 8--10 years from now (~2034) for a hardened, simple brochure site. Not because the technology stops working, but because accumulated maintenance friction eventually exceeds migration cost.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Windows Server in-place upgrade | 4--8 hours | $600--1,200 |
| Windows Server migration (new server) | 8--16 hours | $1,200--2,400 |
| SQL Server upgrade | 2--4 hours | $300--600 |
| .NET Framework 4.8.1 installation | 30 min | -- |
| Testing and validation | 2--4 hours | $300--600 |
| **Total (typical)** | **8--16 hours** | **$1,200--2,400** |

Infrastructure upgrade costs vary widely depending on the hosting environment, whether you have in-house server admins, and whether other applications share the server. Cloud-hosted sites (Azure, AWS) can often be upgraded more quickly because you can provision new infrastructure alongside the old.

---

*Previous: [Chapter 11 -- Detect Compromise and Malware](11-detect-compromise-and-malware.md) | Next: [Chapter 13 -- Azure-Specific Hardening](13-azure-specific-hardening.md)*
