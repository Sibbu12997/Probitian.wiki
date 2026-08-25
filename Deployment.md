````markdown
# Deployment

This page documents the production deployment process for **ProBitian**, including the production environment, Supabase configuration, build verification, email infrastructure, CRM persistence, automated sequences, storage, analytics, and post-deployment verification.

The production application is deployed at:

**https://probitian.ai.studio/**

Official communication email:

**probitianofficial@gmail.com**

---

## 1. Production Architecture

ProBitian uses a frontend + Express backend architecture with Supabase as the production data layer.

```text
User
 │
 ▼
ProBitian Website
 │
 ├── Public Website
 │
 └── Admin Control Center
          │
          ▼
     Express API
          │
          ├── Supabase PostgreSQL
          │
          ├── Supabase Storage
          │
          └── Gmail SMTP
````

The production application does not use Firebase or Cloud SQL.

The production database is hosted in the ProBitian Supabase project:

```text
dlaehchzzkjsrarktfsf.supabase.co
```

---

# 2. Production URLs

## Website

```text
https://probitian.ai.studio/
```

## Contact

```text
https://probitian.ai.studio/#/contact
```

## Projects

```text
https://probitian.ai.studio/#/projects
```

## GitHub Repository

```text
https://github.com/Sibbu12997/Probitian
```

---

# 3. Production Environment

The application requires separate server-side and client-side environment configuration.

## Server-Side Variables

The backend uses:

```text
SUPABASE_SECRET_KEY
GMAIL_USER
GMAIL_APP_PASSWORD
ADMIN_PASSKEY
GEMINI_API_KEY
```

These values must remain server-side.

They must never be exposed through frontend code or client-side environment variables.

---

# 4. Client-Side Supabase Configuration

The frontend uses:

```text
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
```

These variables are used for the client-side Supabase configuration.

The server-only Supabase secret must not be placed in a `VITE_` variable.

---

# 5. Supabase Production Database

Supabase PostgreSQL is the production persistence layer.

The production application uses Supabase for:

* Projects
* Blogs
* Courses
* Videos
* Categories
* Pages
* Settings
* Messages
* Newsletter subscribers
* Media metadata
* Email campaigns
* Email campaign recipients
* B2B leads
* Lead outreach campaigns
* Campaign lead recipients
* Automated email sequence data

---

# 6. Database Migrations

Database changes are maintained under:

```text
supabase/migrations/
```

Before deploying application code that depends on a new database table or column:

```text
Migration
    ↓
Production Supabase Database
    ↓
Backend Code
    ↓
Frontend
```

The migration must be applied to the production Supabase project before the corresponding production feature is used.

---

# 7. Production Database Verification

After applying migrations, verify the expected tables from Supabase SQL Editor.

Example:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;
```

For CRM tables:

```sql
SELECT
    (SELECT COUNT(*) FROM public.leads) AS leads_count,
    (SELECT COUNT(*) FROM public.lead_campaigns) AS campaigns_count,
    (SELECT COUNT(*) FROM public.campaign_leads) AS campaign_leads_count;
```

---

# 8. Row Level Security

Production Supabase tables use Row Level Security where configured by the application migrations.

Direct unauthorized PostgREST access should not expose protected production data.

The backend Express API uses the appropriate server-side Supabase credentials for privileged database operations.

---

# 9. CRM Production Persistence

The B2B Lead CRM uses dedicated Supabase tables as its production source of truth:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

CRM data must not depend on:

```text
local JSON
filesystem storage
localStorage
sessionStorage
React state
```

The correct architecture is:

```text
Admin Control Center
        ↓
Express API
        ↓
Supabase PostgreSQL
        ↓
Production Data
```

This ensures CRM records survive:

* Browser refresh
* Logout/login
* Server restart
* Container restart
* Application redeployment

---

# 10. CRM Deployment Verification

After deployment, verify:

### Manual Lead

Create a test lead from the Admin Control Center.

Verify that it exists in:

```text
public.leads
```

### CSV Import

Import a test CSV and verify that the records are persisted in:

```text
public.leads
```

Refresh the browser and verify that the records remain available.

### Campaign

Create a test lead campaign and verify:

```text
public.lead_campaigns
```

### Campaign Recipient

Verify:

```text
public.campaign_leads
```

contains the correct:

```text
campaign_id
lead_id
lead_email
status
```

---

# 11. Email Infrastructure

ProBitian uses Gmail SMTP through the configured server-side email infrastructure.

Official sending account:

```text
probitianofficial@gmail.com
```

SMTP credentials must be configured through environment variables.

The normal Gmail password must not be used as the SMTP password.

A Google App Password should be used.

---

# 12. Email Deployment Verification

Before production outreach:

1. Verify SMTP configuration.
2. Send a test email.
3. Confirm delivery.
4. Verify sender identity.
5. Verify personalization.
6. Verify website links.
7. Verify contact links.
8. Only then send production campaigns.

Production campaigns should never be used as the first SMTP test.

---

# 13. Lead Outreach Campaign Deployment

The campaign system stores campaigns in:

```text
public.lead_campaigns
```

Recipients are tracked in:

```text
public.campaign_leads
```

Before a campaign is sent, verify:

```text
Campaign
    ↓
Recipient Selection
    ↓
Safety Filters
    ↓
Test Email
    ↓
Production Send
```

The campaign system should exclude leads marked:

```text
Do Not Contact
Bounced
```

---

# 14. Automated Email Sequences

The Email Sequence system supports:

* Multi-step sequences
* Step delays
* Dynamic personalization
* Selective lead enrollment
* Sequence progress tracking
* Manual sequence stopping
* Automatic safety stopping
* Background processing

Sequence processing evaluates due steps automatically.

The Admin Control Center also provides:

```text
Process Due Steps Now
```

for manually triggering due-step processing.

---

# 15. Sequence Production Verification

Before enrolling real prospects:

1. Create a test sequence.
2. Add multiple steps.
3. Configure step delays.
4. Add personalization variables.
5. Send a test email.
6. Verify rendering.
7. Enroll only selected test leads.
8. Process due steps.
9. Verify delivery logs.
10. Verify sequence progress.
11. Verify stop functionality.

Terminal lead statuses must stop automated outreach.

Examples include:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

---

# 16. Selective Lead Enrollment

Production sequences must support targeted enrollment.

The expected workflow is:

```text
B2B Leads
     ↓
Select Checkboxes
     ↓
Start Email Sequence
     ↓
Review Selected Leads
     ↓
Confirm
     ↓
Create Enrollment
     ↓
Sequence Worker
     ↓
Email Delivery
```

The administrator should never need to enroll the complete CRM when only selected leads should receive a sequence.

---

# 17. Supabase Storage

ProBitian uses the Supabase Storage bucket:

```text
probitian-media
```

Media files are stored in Supabase Storage while media metadata is stored in the database.

The production system supports media operations including:

* Upload
* Media selection
* Media rendering
* Media deletion
* Global branding assets

---

# 18. Media Deployment Verification

After deployment:

1. Open Media Library.
2. Upload a test image.
3. Verify upload succeeds.
4. Verify the image appears in the library.
5. Verify the generated URL.
6. Use the image in the appropriate application area.
7. Verify it renders on the production website.

For SVG uploads, the application also applies sanitization to prevent dangerous SVG content from being rendered.

---

# 19. Branding Verification

After deployment, verify the production branding:

* Website logo
* Admin Portal logo
* Email logo
* Media Library assets
* Website metadata/favicon where configured

The production website should consistently use the current ProBitian branding.

---

# 20. API Deployment Verification

After deployment, verify important API routes from the browser Network panel.

Examples include:

```text
/api/newsletter
/api/admin/leads
/api/admin/leads/import
/api/admin/lead-campaigns
/api/admin/lead-campaigns/:id/send
```

Successful API responses should return the expected JSON response rather than the frontend HTML document.

---

# 21. API 404 Handling

Unknown API requests must return a JSON error rather than being incorrectly handled by the SPA fallback.

Expected behavior:

```text
/api/unknown
      ↓
JSON 404 response
```

rather than:

```text
/api/unknown
      ↓
index.html
```

This distinction is important because an HTML response from an API endpoint can cause frontend JSON parsing errors.

---

# 22. Production Build

Before deployment, run the project's production validation commands.

### TypeScript

```bash
npm run lint
```

The project documentation treats this as the TypeScript/no-error verification step.

### Production Build

```bash
npm run build
```

The production build must complete successfully before deployment.

---

# 23. Fresh Deployment Verification

After a new deployment:

### Website

```text
https://probitian.ai.studio/
```

Verify:

* Website loads
* Navigation works
* Images load
* Contact page works
* Projects page works
* Theme switching works

### Admin Portal

Verify:

* Admin login
* Dashboard
* Navigation
* CRM
* Campaigns
* Email Sequences
* Media Library
* Settings
* Other existing modules

---

# 24. Data Persistence Test

A fresh deployment must not destroy existing production data.

Verify:

```text
Create/Test Data
      ↓
Refresh Browser
      ↓
Logout
      ↓
Login
      ↓
Verify Data
      ↓
Redeploy
      ↓
Verify Data Again
```

For CRM records, verify directly against Supabase when required.

---

# 25. Email Safety Before Production Deployment

Never use a production lead list to test a new email template.

Recommended process:

```text
Template
   ↓
Test Address
   ↓
SMTP Verification
   ↓
Personalization Verification
   ↓
Link Verification
   ↓
Campaign Review
   ↓
Production Send
```

Before sending, verify:

* Recipient count
* Recipient addresses
* Subject
* Preheader
* Personalization
* Website URL
* Contact URL
* Unsubscribe/compliance requirements where applicable

---

# 26. Production URL Verification

The current ProBitian production URLs are:

### Main Website

```text
https://probitian.ai.studio/
```

### Contact

```text
https://probitian.ai.studio/#/contact
```

### Projects

```text
https://probitian.ai.studio/#/projects
```

These URLs should be verified after deployment and before using them in outreach emails.

---

# 27. GA4 Verification

The production application uses Google Analytics 4.

Verify:

```text
VITE_GA4_MEASUREMENT_ID
```

is configured correctly.

After deployment:

1. Open the production website.
2. Open browser DevTools.
3. Check analytics requests.
4. Verify GA4 receives events.

Analytics problems should not prevent the main website from functioning.

---

# 28. Security Verification

Before production deployment verify:

* Supabase secret is server-side only.
* Gmail App Password is server-side only.
* Admin authentication secrets are server-side only.
* Gemini API credentials are server-side only.
* No secrets are committed to Git.
* No secrets are exposed through frontend bundles.

Search the built frontend if necessary to ensure server-only secrets have not leaked.

---

# 29. Production Release Checklist

Before marking a deployment complete:

## Database

* [ ] Supabase project available
* [ ] Required environment variables configured
* [ ] Required migrations applied
* [ ] Required tables exist
* [ ] RLS verified
* [ ] Backend database permissions verified

## Website

* [ ] Production website loads
* [ ] Navigation works
* [ ] Contact page works
* [ ] Projects page works
* [ ] Branding works
* [ ] Light mode works
* [ ] Dark mode works

## Admin Portal

* [ ] Admin authentication works
* [ ] Dashboard works
* [ ] Existing modules work
* [ ] CRM works
* [ ] Campaigns work
* [ ] Email Sequences work
* [ ] Media Library works

## CRM

* [ ] Manual lead creation tested
* [ ] Lead editing tested
* [ ] Lead filtering tested
* [ ] CSV import tested
* [ ] Duplicate handling tested
* [ ] Supabase persistence verified
* [ ] Browser refresh persistence verified
* [ ] Logout/login persistence verified

## Campaigns

* [ ] Campaign creation tested
* [ ] Campaign persistence tested
* [ ] Recipient selection tested
* [ ] Test email tested
* [ ] Delivery tracking tested
* [ ] Duplicate-send protection tested
* [ ] Safety exclusions tested

## Sequences

* [ ] Sequence creation tested
* [ ] Selective enrollment tested
* [ ] Personalization tested
* [ ] Test email tested
* [ ] Worker tested
* [ ] Process Due Steps Now tested
* [ ] Terminal status stopping tested
* [ ] Manual stop tested

## Email

* [ ] Gmail SMTP authentication tested
* [ ] Test email received
* [ ] Sender address verified
* [ ] Website links verified
* [ ] Contact link verified
* [ ] Personalization verified

## Storage

* [ ] Supabase Storage available
* [ ] Media upload tested
* [ ] Media rendering tested
* [ ] Media deletion tested
* [ ] SVG sanitization verified

## Build

* [ ] TypeScript check passed
* [ ] Production build passed
* [ ] Fresh deployment verified
* [ ] Production data persistence verified

---

# 30. Rollback Considerations

If a new deployment introduces a critical application problem:

1. Identify whether the issue is frontend, backend, database, or infrastructure related.
2. Check the production logs.
3. Check the affected API endpoint.
4. Verify Supabase data has not been modified unexpectedly.
5. Avoid destructive database changes during incident investigation.
6. Restore the previous application version if necessary.
7. Re-test the affected feature after rollback.

Database migrations must be handled separately from application rollback because rolling back application code does not automatically roll back database schema changes.

---

# 31. Final Production Verification

A deployment should only be considered successfully verified when:

```text
Build
  ↓
Deployment
  ↓
Website Verification
  ↓
Admin Verification
  ↓
Database Verification
  ↓
CRM Verification
  ↓
Email Verification
  ↓
Sequence Verification
  ↓
Storage Verification
  ↓
Analytics Verification
  ↓
Production Persistence Verification
```

The ProBitian production release checklist explicitly covers Supabase infrastructure, email/lead outreach/sequences, media storage, analytics, routing/security, build validation, fresh deployment, and data persistence.
