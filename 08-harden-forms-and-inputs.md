# Chapter 8: Harden Forms and Inputs

Contact forms and other input fields are the main way visitors interact with your site. Without protection, bots and attackers can abuse them to flood your inbox, fill your database with spam, or probe for injection vulnerabilities.

---

## What Is This Issue

Kentico's BizForm (online form) feature lets you create contact forms, inquiry forms, feedback forms, and other data-collection forms. These forms accept POST data from anonymous visitors, validate the fields, store the submission in the Kentico database, and optionally send a notification email.

Without protection, these forms are targets for:

- **Spam bots** that submit thousands of junk entries, flooding your notification inbox and database.
- **Email bombing** -- if notification emails are triggered per submission, an attacker can cause your mail server to send thousands of emails, potentially getting your sending IP blacklisted.
- **Injection probes** -- automated tools submit SQL injection and XSS payloads into every form field, testing for vulnerabilities. Kentico uses parameterized queries internally (low SQL injection risk), but BizForm notification emails that interpolate user values into headers could be vulnerable to email header injection.
- **Credential stuffing and brute force** -- if you have a login form (see [Chapter 15](15-the-migration-decision.md) for why you should consider migrating away from public login), attackers try lists of stolen credentials.

## Why It Matters to Your Business

A spammed contact form means real inquiries get buried in junk. If your mail server sends thousands of notification emails, your domain may get flagged as a spam source -- affecting all your business email. Database tables filled with bot submissions slow down the CMS and complicate data management.

## Who Is Affected

All Kentico 8--12 sites with public-facing BizForms or any other form that accepts input from anonymous visitors.

---

## How to Fix It

### 1. Add CAPTCHA to Every Public Form

CAPTCHA is the most effective defense against automated form submission. You have several options:

**Option A: Google reCAPTCHA v3 (recommended)**

reCAPTCHA v3 runs in the background without requiring user interaction (no "click all the traffic lights" puzzles). It assigns a score to each visitor based on behavior and lets you decide the threshold.

1. Register your site at [google.com/recaptcha](https://www.google.com/recaptcha/).
2. Choose reCAPTCHA v3 and add your domain.
3. Note the **site key** and **secret key**.

**Kentico 8--10 (Portal Engine):**

Add the reCAPTCHA JavaScript to your master page template or layout:

```html
<script src="https://www.google.com/recaptcha/api.js?render=YOUR_SITE_KEY"></script>
```

Add a hidden field to the BizForm and server-side validation that calls the reCAPTCHA verify API. This requires custom code in a BizForm event handler or a custom web part.

**Kentico 11--12 (MVC or Portal Engine):**

The approach is similar. For MVC projects, add reCAPTCHA validation in the form controller. For Portal Engine, use a custom web part or BizForm event handler.

**Option B: Kentico Built-in CAPTCHA**

Kentico includes a CAPTCHA web part that can be placed on forms. In the Portal Engine:

1. Edit the page template containing the BizForm.
2. Add the **CAPTCHA** web part (or **CAPTCHA for BizForm**) adjacent to the form.
3. Configure the web part to validate alongside the form submission.

This is simpler than reCAPTCHA but less effective against sophisticated bots.

**Option C: Honeypot Field (minimum viable protection)**

Add a hidden form field that humans cannot see but bots will fill in:

1. Add a text field to the BizForm named something like `website` or `company2`.
2. Hide it with CSS: `style="position: absolute; left: -9999px;"` or `style="display: none;"`.
3. Add server-side validation that rejects the submission if this field contains any value.

This catches naive bots but not sophisticated ones. Use it as a supplement to reCAPTCHA, not a replacement.

### 2. Add Rate Limiting

Rate limiting prevents any single IP from flooding your forms with requests.

**IIS Dynamic IP Restrictions:**

1. Ensure the IIS feature is installed: Server Manager > Add Roles and Features > Web Server (IIS) > Security > **IP and Domain Restrictions**.
2. In `web.config` inside `<system.webServer><security>`:

```xml
<dynamicIpSecurity>
  <denyByConcurrentRequests enabled="true" maxConcurrentRequests="20" />
  <denyByRequestRate enabled="true" maxRequests="50" requestIntervalInMilliseconds="3000" />
</dynamicIpSecurity>
```

This blocks IPs that send more than 50 requests in 3 seconds or maintain more than 20 concurrent connections. Adjust the thresholds based on your traffic.

**Behind Cloudflare:**

Cloudflare's free tier includes 1 rate limiting rule. Create a rule that limits POST requests to your form pages:

- Match: `http.request.method eq "POST" and http.request.uri.path contains "/your-form-page"`
- Rate: 10 requests per minute per IP
- Action: Block for 60 seconds

**On Azure App Service:**

Use Azure Front Door's rate limiting rules, or configure the same Dynamic IP Restrictions in `web.config` (the IIS module is available on App Service).

### 3. Review BizForm Notification Email Configuration

A subtle but important check: verify that BizForm notification emails do not interpolate user-submitted values into email headers.

1. In the Kentico admin, navigate to **BizForms** (or **Forms**).
2. For each form, check the **Notification email** settings.
3. The **From** address should be a fixed address owned by your domain (e.g., `noreply@yoursite.com`), not a macro that inserts the user's email.
4. The **To** address should be a fixed internal address.
5. User-submitted values should only appear in the **email body**, not in From, To, Reply-To, or Subject headers.

If user input is placed in email headers, attackers can inject additional headers (BCC lists, custom content) to abuse your mail server as a spam relay.

### 4. Review BizForm File Upload Fields

If any BizForm has a file upload field:

1. Check the allowed file extensions on that field. Restrict to safe types only (`.pdf`, `.jpg`, `.png`, `.doc`, `.docx`).
2. Remove the file upload field entirely if it is not needed.
3. Verify that uploaded files are stored in a directory with script execution disabled (see [Chapter 7](07-protect-file-uploads.md)).
4. Verify that `BizFormFiles/` directory is not browsable from the web.

---

## Verification

```bash
# Test form submission rate limiting (from a single IP, rapidly)
for i in {1..60}; do
  curl -s -o /dev/null -w "%{http_code} " -X POST "https://yoursite.com/your-form-page"
done
# Expected: after threshold, responses change from 200 to 403

# Verify BizFormFiles is not browsable
curl -s -o /dev/null -w "%{http_code}" "https://yoursite.com/BizFormFiles/"
# Expected: 404 or 403
```

For CAPTCHA verification, submit the form manually without completing the CAPTCHA challenge and confirm the submission is rejected.

---

## Effort Estimate

| Task | Time | Cost at $150/hr |
|------|------|-----------------|
| Add reCAPTCHA to one form (with custom code) | 1--2 hours | $150--300 |
| Add reCAPTCHA to each additional form | 30 min each | $75 each |
| Configure IIS rate limiting | 30 min | $75 |
| Review notification email configuration | 30 min | $75 |
| Review file upload fields | 15 min | -- |
| **Total (site with 2--3 forms)** | **3--4 hours** | **$450--600** |

For sites using the Kentico built-in CAPTCHA web part instead of custom reCAPTCHA, the per-form effort drops to about 15 minutes.

---

*Previous: [Chapter 7 -- Protect File Uploads](07-protect-file-uploads.md) | Next: [Chapter 9 -- Add a Web Application Firewall](09-add-a-web-application-firewall.md)*
