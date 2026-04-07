# Appendix A1: Web.config Reference

Copy-paste-ready `web.config` snippets for all hardening measures in this playbook. Replace placeholder values (marked with `YOUR_*`) with your actual values.

---

## Complete Security Configuration

This is a consolidated `web.config` section covering admin path blocking, HTTPS redirect, security headers, cookie security, and information disclosure removal. Merge these into your existing `web.config` -- do not replace the entire file.

```xml
<configuration>

  <system.web>
    <!-- Cookie security -->
    <httpCookies requireSSL="true" httpOnlyCookies="true" />

    <!-- Remove ASP.NET version header -->
    <httpRuntime enableVersionHeader="false" />

    <!-- Session security -->
    <sessionState cookieSameSite="Lax" />

    <!-- Forms authentication security -->
    <authentication mode="Forms">
      <forms requireSSL="true" cookieSameSite="Lax" />
    </authentication>
  </system.web>

  <system.webServer>

    <!-- URL Rewrite rules (requires IIS URL Rewrite module) -->
    <rewrite>
      <rules>

        <!-- 1. Force HTTPS (must be FIRST rule) -->
        <rule name="HTTP to HTTPS" stopProcessing="true">
          <match url="(.*)" />
          <conditions>
            <add input="{HTTPS}" pattern="off" ignoreCase="true" />
          </conditions>
          <action type="Redirect" url="https://{HTTP_HOST}/{R:1}" redirectType="Permanent" />
        </rule>

        <!-- 2. Block staging service (no IP exception -- block for everyone) -->
        <rule name="Block SyncServer" stopProcessing="true">
          <match url="^CMSPages/(Staging/)?SyncServer\.asmx" />
          <action type="CustomResponse" statusCode="404"
                  statusReason="Not Found" statusDescription="Not Found" />
        </rule>

        <!-- 3. Block CMS admin paths (IP-restricted) -->
        <!--
          Replace YOUR_ADMIN_IP_1 and YOUR_ADMIN_IP_2 with your actual IPs.
          Escape dots: 203\.0\.113\.10
          Separate multiple IPs with |
        -->
        <rule name="Block CMS Admin Paths" stopProcessing="true">
          <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/GetCMSVersion\.aspx|CMSPages/WebAnalyticsService\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/|elmah\.axd)" />
          <conditions logicalGrouping="MatchAll">
            <add input="{REMOTE_ADDR}"
                 pattern="^(YOUR_ADMIN_IP_1|YOUR_ADMIN_IP_2)$"
                 negate="true" />
          </conditions>
          <action type="CustomResponse" statusCode="404"
                  statusReason="Not Found" statusDescription="Not Found" />
        </rule>

      </rules>
    </rewrite>

    <!-- Security headers -->
    <httpProtocol>
      <customHeaders>
        <remove name="X-Powered-By" />
        <add name="Strict-Transport-Security"
             value="max-age=31536000; includeSubDomains" />
        <add name="X-Frame-Options" value="SAMEORIGIN" />
        <add name="X-Content-Type-Options" value="nosniff" />
        <add name="Referrer-Policy" value="strict-origin-when-cross-origin" />
        <add name="Permissions-Policy"
             value="camera=(), microphone=(), geolocation=()" />
        <!--
          Content-Security-Policy: adjust for your third-party scripts.
          Start with Report-Only, then switch to enforcing.
          See Chapter 6 for tuning guidance.
        -->
        <add name="Content-Security-Policy"
             value="default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval'; style-src 'self' 'unsafe-inline'; img-src 'self' data: https:; font-src 'self' https:; frame-ancestors 'self';" />
      </customHeaders>
    </httpProtocol>

    <!-- Remove Server header -->
    <security>
      <requestFiltering removeServerHeader="true" />

      <!-- Rate limiting (requires IIS IP and Domain Restrictions feature) -->
      <dynamicIpSecurity>
        <denyByConcurrentRequests enabled="true" maxConcurrentRequests="20" />
        <denyByRequestRate enabled="true"
                           maxRequests="50"
                           requestIntervalInMilliseconds="3000" />
      </dynamicIpSecurity>
    </security>

  </system.webServer>

</configuration>
```

---

## Azure App Service Variant

For Azure App Service, keep the standalone `Block SyncServer` rule above unchanged, and replace the admin rule's `{REMOTE_ADDR}` condition with `{HTTP_X_FORWARDED_FOR}`:

```xml
<rule name="Block SyncServer" stopProcessing="true">
  <match url="^CMSPages/(Staging/)?SyncServer\.asmx" />
  <action type="CustomResponse" statusCode="404"
          statusReason="Not Found" statusDescription="Not Found" />
</rule>

<rule name="Block CMS Admin Paths" stopProcessing="true">
  <match url="^(CMSPages/logon\.aspx|CMSPages/Scheduler\.aspx|CMSPages/GetDocLink\.ashx|CMSPages/GetCMSVersion\.aspx|CMSPages/WebAnalyticsService\.asmx|CMSModules/|CMSAdminControls/|CMSInlineControls/|CMSInstall/|CMSDesk/|CMSSiteManager/|Admin/|rest/|elmah\.axd)" />
  <conditions logicalGrouping="MatchAll">
    <add input="{HTTP_X_FORWARDED_FOR}"
         pattern="^(YOUR_ADMIN_IP_1|YOUR_ADMIN_IP_2)"
         negate="true" />
  </conditions>
  <action type="CustomResponse" statusCode="404"
          statusReason="Not Found" statusDescription="Not Found" />
</rule>
```

Use `^` without `$` because `X-Forwarded-For` may contain a comma-separated IP chain.

---

## Upload Directory web.config

Place this file in the upload tree to prevent script execution:

**File:** `/<SiteName>/web.config`

This is the default placement used in [Chapter 7](07-protect-file-uploads.md): one file at `/<SiteName>/` covers `media/`, `files/`, `BizFormFiles/`, and other writable subfolders under that site tree. Add separate copies only for upload locations that sit outside `/<SiteName>/`.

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

---

## CSP with Common Third-Party Services

A more permissive Content-Security-Policy that allows common services used on Kentico sites:

```xml
<add name="Content-Security-Policy"
     value="default-src 'self'; frame-ancestors 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://www.googletagmanager.com https://www.google-analytics.com https://www.google.com https://www.gstatic.com https://maps.googleapis.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; connect-src 'self' https://www.google-analytics.com https://region1.google-analytics.com https://maps.googleapis.com; frame-src 'self' https://www.google.com https://maps.google.com https://www.youtube.com https://www.youtube-nocookie.com; img-src 'self' data: https:; font-src 'self' https://fonts.gstatic.com https:;" />
```

Adjust by removing services you do not use and adding any that are missing.

---

## Outbound Rewrite: Strip Generator Meta Tag

Kentico 8--12 has no admin UI setting to disable the generator meta tag. If you cannot remove it via code in the master page, use this IIS outbound rewrite rule:

```xml
<rewrite>
  <outboundRules>
    <rule name="Remove generator meta tag">
      <match filterByTags="None"
             pattern="&lt;meta name=&quot;generator&quot;[^&gt;]*&gt;" />
      <action type="Rewrite" value="" />
    </rule>
  </outboundRules>
</rewrite>
```

---

*Previous: [Chapter 15 -- The Migration Decision](15-the-migration-decision.md) | Next: [Appendix A2 -- CVE Reference Matrix](A2-cve-reference-matrix.md)*
