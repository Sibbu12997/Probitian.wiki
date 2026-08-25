````markdown
# Troubleshooting

This page provides troubleshooting guidance for the ProBitian website and Admin Control Center.

It covers common issues involving:

- Admin Control Center
- Express API routes
- Supabase PostgreSQL
- Supabase Storage
- Newsletter subscriptions
- Email campaigns
- Gmail SMTP
- B2B Lead CRM
- CSV lead import
- Automated Email Sequences
- Database migrations
- Production deployments
- GA4 analytics
- Light/Dark mode

---

## 1. API Returns HTML Instead of JSON

### Problem

An API request such as:

```text
/api/...
````

returns an HTML document instead of a JSON response.

Example:

```html
<!DOCTYPE html>
<html>
...
```

### Cause

The Express API route was not matched before the SPA fallback handler.

ProBitian uses an Express backend together with the frontend application. If an API route is not registered correctly, the request can fall through to the frontend SPA handler.

### How to Verify

Open browser DevTools:

1. Open **Network**
2. Select the failing API request
3. Check **Response Headers**
4. Check `Content-Type`

If you see:

```text
text/html
```

instead of:

```text
application/json
```

the API route is likely unmatched.

### Solution

Check the route registration in `server.ts`.

API routes must be registered before the frontend/static SPA fallback.

Also verify that the frontend is calling the exact API path implemented by the backend.

### Prevention

When adding a new API endpoint:

* Register the API route in the Express server.
* Verify the route before the SPA fallback.
* Test the endpoint directly from the browser Network panel.

---

# 2. Supabase Permission Denied

## Problem

A Supabase request returns:

```text
HTTP 403
```

or:

```text
permission denied for table ...
```

### Cause

Row Level Security or PostgreSQL permissions may prevent the backend from accessing the required table.

### How to Verify

Check the server response and Supabase logs.

Also test the affected table directly from the Supabase SQL Editor.

### Solution

Verify that the backend service role has the required permissions.

For example:

```sql
GRANT ALL ON ALL TABLES IN SCHEMA public TO service_role;
GRANT ALL ON ALL SEQUENCES IN SCHEMA public TO service_role;
```

Only apply database permissions appropriate to your deployment architecture.

### Prevention

When creating new production tables:

1. Create the table.
2. Enable RLS where required.
3. Configure policies.
4. Configure backend/service-role permissions.
5. Test the table through the actual application API.

---

# 3. Newsletter Subscription Fails

## Problem

The newsletter subscription form fails or returns an HTTP `503`.

### Cause

Possible causes include:

* Supabase unavailable
* Required newsletter table missing
* Database connection failure
* Backend environment configuration issue

### How to Verify

Open:

**Browser DevTools → Network**

Check:

```text
POST /api/newsletter
```

Inspect the response.

Also check server logs for database errors.

### Solution

Verify:

* Supabase connection
* Newsletter database schema
* `SUPABASE_SECRET_KEY`
* Backend availability

### Prevention

Test the newsletter subscription API after production deployments.

---

# 4. Welcome Email Not Received

## Problem

A newsletter subscriber is successfully stored in the database, but the welcome email does not arrive.

### Possible Causes

* Gmail SMTP authentication failure
* Invalid Gmail App Password
* Network timeout
* Gmail rate limiting
* SMTP configuration issue

### How to Verify

Check server logs for Nodemailer errors such as:

```text
Invalid login
ETIMEDOUT
454 4.7.0
```

### Solution

Verify the configured Gmail SMTP credentials.

The application uses Gmail SMTP through Nodemailer.

Check:

```text
GMAIL_USER
GMAIL_APP_PASSWORD
```

### Prevention

Always test SMTP delivery before sending production campaigns.

---

# 5. Gmail SMTP Authentication Failure

## Problem

The server reports:

```text
535-5.7.8 Username and Password not accepted
```

or Nodemailer reports:

```text
EAUTH
```

### Cause

Common causes:

* Incorrect Gmail username
* Incorrect App Password
* Revoked App Password
* Normal Gmail password being used instead of an App Password
* Google account security configuration

### Solution

Verify the Gmail account configuration.

The ProBitian email infrastructure uses:

```text
probitianofficial@gmail.com
```

Enable Google 2-Step Verification and create a dedicated Google App Password.

Then update the server environment:

```text
GMAIL_USER
GMAIL_APP_PASSWORD
```

Restart the application after changing environment variables.

### Prevention

Never use the normal Gmail account password for SMTP.

Use a dedicated Google App Password.

---

# 6. Email Campaign Does Not Save

## Problem

Clicking **Save Campaign** in the Admin Campaign Manager fails.

### Possible Causes

* Missing campaign database table
* Database permissions
* Invalid request payload
* Supabase connection problem

### How to Verify

Check:

```text
POST /api/admin/email-campaigns
```

in browser DevTools.

### Solution

Verify that the required campaign migration has been applied.

For the newsletter campaign system, verify the campaign tables created by:

```text
0003_add_campaign_tables.sql
```

Also verify backend database permissions.

---

# 7. Email Campaign Does Not Send

## Problem

A campaign changes to:

```text
failed
```

or emails are not delivered.

### Possible Causes

* No active subscribers
* Gmail SMTP failure
* SMTP connection interruption
* Invalid email recipients

### How to Verify

Check the campaign and recipient records in Supabase.

Verify that active newsletter subscribers exist.

### Solution

Verify:

1. Subscriber status
2. Gmail SMTP configuration
3. Campaign recipient records
4. Server logs

### Recommended Test

Send a test email before sending a production campaign.

---

# 8. Media Upload Failure

## Problem

Uploading an image or PDF from the Media Library fails.

### Possible Causes

* File exceeds the supported size
* Unsupported MIME type
* Supabase Storage bucket is missing
* Storage permissions are incorrect

### Current Application Limit

The documented Media Library upload limit is:

```text
10 MB
```

### How to Verify

Check:

```text
POST /api/cms/media/upload
```

in browser DevTools.

Also inspect the Supabase Storage dashboard.

### Solution

Verify that the:

```text
probitian-media
```

bucket exists.

Check the file size and MIME type.

---

# 9. Supabase Storage Images Are Broken

## Problem

Uploaded media exists but the image displays as broken.

### Cause

The Supabase Storage bucket may be private or the generated URL may be incorrect.

### How to Verify

Open the generated media URL directly in a browser.

If it returns:

```text
403
```

or:

```text
Bucket not found
```

check the Storage configuration.

### Solution

Verify the:

```text
probitian-media
```

bucket configuration in Supabase Storage.

For media intended to be publicly displayed by the website, ensure the bucket/read configuration supports public access.

---

# 10. Admin Control Center Data Is Missing

## Problem

An Admin Control Center module loads but displays empty data or does not load correctly.

### Possible Causes

* Expired admin session
* Missing admin authentication token
* Database query failure
* API request failure

### How to Verify

Open:

**DevTools → Network**

Check the relevant API request.

An authentication failure may return:

```text
401 Unauthorized
```

### Solution

Log out of the Admin Control Center and authenticate again.

Verify the configured admin authentication mechanism.

### Prevention

If multiple Admin modules fail simultaneously, check authentication first before investigating individual modules.

---

# 11. Light/Dark Mode Display Issue

## Problem

Text or UI elements become difficult to see after switching between light and dark mode.

### Cause

A component may contain hardcoded colors without a corresponding theme variant.

For example:

```text
text-black
```

may become difficult to read in dark mode.

### How to Verify

1. Switch the Admin Portal between light and dark mode.
2. Identify the affected component.
3. Inspect its Tailwind classes.

### Solution

Use theme-aware classes.

Example:

```text
text-slate-900 dark:text-slate-100
```

and:

```text
bg-white dark:bg-slate-900
```

### Prevention

Every new Admin component should be tested in:

* Light mode
* Dark mode

---

# 12. GA4 Analytics Shows No Data

## Problem

The GA4 Command Center shows zero visitors or empty charts.

### Possible Causes

* Missing GA4 Measurement ID
* Google Analytics script not initialized
* Browser ad blocker
* Analytics request blocked

### How to Verify

Check:

```text
VITE_GA4_MEASUREMENT_ID
```

in the environment configuration.

Then inspect browser console/network requests for Google Analytics.

### Solution

Verify the configured Measurement ID.

During testing, temporarily disable browser extensions that block analytics requests.

### Prevention

Keep analytics failures isolated from the main website functionality.

---

# 13. Database Migration Not Applied

## Problem

A newly deployed feature reports:

```text
relation does not exist
```

or:

```text
column does not exist
```

### Cause

The application code has been deployed, but the corresponding Supabase migration has not been executed against the production database.

### How to Verify

Use Supabase SQL Editor.

Check:

```sql
SELECT *
FROM information_schema.tables
WHERE table_schema = 'public';
```

For columns:

```sql
SELECT *
FROM information_schema.columns
WHERE table_schema = 'public'
AND table_name = 'your_table';
```

### Solution

Locate the corresponding migration under:

```text
supabase/migrations/
```

Run the required migration against the production Supabase database.

### Prevention

For every database-backed feature:

```text
Migration
   ↓
Production database
   ↓
Backend deployment
   ↓
Application verification
```

Never deploy database-dependent application code without verifying the production schema.

---

# 14. Production Data Missing After Republish

## Problem

Data was visible before deployment but appears missing after republishing/redeploying the application.

### Cause

Production application state must not depend on:

* Local JSON files
* Container filesystem
* Temporary server memory
* Browser localStorage
* Browser sessionStorage

These are not authoritative production persistence mechanisms.

### How to Verify

Check the Supabase database directly.

If the records exist in Supabase but do not appear in the application, inspect the application's API/data retrieval path.

### Solution

Ensure production APIs read the authoritative records from Supabase PostgreSQL.

For the B2B Lead CRM, the production source of truth is:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

### Prevention

Production CRM data must remain cloud-persisted and survive:

* Browser refresh
* Logout/login
* Server restart
* Container restart
* Application redeployment

---

# 15. CSV Lead Import Fails or Shows No Leads

## Problem

Uploading a CSV in the B2B Lead CRM results in:

```text
No valid leads found
```

or the imported leads do not appear.

### Common Causes

* Missing header row
* Unsupported header names
* Invalid email addresses
* Incorrect CSV formatting
* Duplicate email addresses

### Required Minimum Fields

The CRM requires valid lead information, including:

```text
company_name
email
```

### Recommended CSV Header

```csv
company_name,contact_person,email,phone,industry,location,powerbi_use_case,lead_priority,status
```

### Example

```csv
company_name,contact_person,email,phone,industry,location,powerbi_use_case,lead_priority,status
Example Company,John Doe,john@example.com,9999999999,Manufacturing,Indore,Sales Dashboard,High,Not Contacted
```

### Supported Header Variations

The CRM supports aliases such as:

```text
company
organization
contact
name
email
phone
mobile
linkedin
powerbi
usecase
priority
status
follow_up
notes
```

### Duplicate Handling

The CRM supports duplicate handling modes:

```text
Skip Duplicates
```

or:

```text
Update Duplicates
```

### Prevention

Use the standard CSV template and verify:

* Header names
* Email format
* Required fields
* Duplicate records

---

# 16. CSV Import Succeeds but Records Do Not Persist

## Problem

The CSV import reports success, but the leads disappear after refreshing the page.

### Cause

The application may have successfully updated the frontend state without successfully persisting the records to the production database.

### Correct Production Flow

```text
CSV File
   ↓
Frontend CSV Parser
   ↓
POST /api/admin/leads/import
   ↓
public.leads
   ↓
GET /api/admin/leads
   ↓
Lead CRM
```

### How to Verify

After importing:

1. Refresh the Lead CRM.
2. Search for an imported email.
3. Verify the record in Supabase `public.leads`.
4. Log out and log back in.
5. Verify the lead remains available.

### Prevention

Imported records must always be persisted to Supabase.

React state should only represent the current UI state.

---

# 17. Automated Email Sequence Step Does Not Send

## Problem

A lead is enrolled in an active sequence but the expected email is not sent.

### Possible Causes

The sequence may not be due yet.

The lead may also have reached a terminal status.

Other possibilities include:

* Sequence inactive
* `next_send_at` is in the future
* SMTP failure
* Worker has not processed the due step

### How to Verify

Open the lead's details drawer.

Inspect:

```text
Sequence
Step
Status
Next Send At
```

### Solution

Verify the sequence is active.

Then use:

```text
Process Due Steps Now
```

from the Email Sequences module.

### Background Worker

The sequence system also evaluates due steps automatically on its configured background interval.

---

# 18. Sequence Continues After Prospect Responds

## Problem

A prospect has replied, but automated follow-up emails continue.

### Cause

The CRM lead status has not been updated to a terminal status.

### Terminal Statuses

The sequence system stops automated sending when the lead reaches statuses such as:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

### Solution

Update the lead's status in B2B Leads CRM.

For example:

```text
Contacted
   ↓
Replied
```

The active sequence should then stop.

You can also manually stop the sequence from the lead details drawer.

### Prevention

Update lead statuses whenever a prospect replies or changes engagement state.

---

# 19. Personalization Variables Appear in the Email

## Problem

The delivered email contains text such as:

```text
{{company_name}}
```

instead of the actual company name.

### Cause

Possible causes:

* Incorrect variable syntax
* Unsupported variable
* Typographical error
* Missing lead data

### Supported Variables

Use:

```text
{{company_name}}
{{contact_person}}
{{first_name}}
{{industry}}
{{location}}
{{powerbi_use_case}}
{{phone}}
{{linkedin}}
{{lead_priority}}
```

### Example

```text
Hello {{contact_person}},

We noticed that {{company_name}} is working in the {{industry}} sector.

We can help build Power BI reporting around
{{powerbi_use_case}}.
```

### Solution

Check the sequence template and lead data.

Use the Email Sequence test-email functionality before activating a production sequence.

### Prevention

Always send a test email before enrolling real prospects.

---

# 20. Duplicate Sequence Enrollment

## Problem

An administrator attempts to enroll the same lead into the same sequence multiple times.

### Cause

The lead may already have an active enrollment.

### Expected Behavior

The system checks existing sequence enrollment before creating another active enrollment.

### How to Verify

Use the Lead Details Drawer and inspect active sequence enrollment.

### Solution

Do not create another enrollment if the same lead is already active in that sequence.

The enrollment workflow should prevent active duplicate enrollments.

### Prevention

Review the enrollment confirmation modal before confirming a batch sequence launch.

---

# 21. Selected Leads Are Not Enrolled

## Problem

The administrator selected specific leads but the wrong leads were enrolled.

### Cause

Possible causes include:

* Incorrect checkbox selection
* Selection state not synchronized with the CRM table
* Enrollment request failure
* UI state not refreshed after enrollment

### Correct Workflow

```text
Select Leads
      ↓
Start Email Sequence
      ↓
Review Selected Leads
      ↓
Confirm Enrollment
      ↓
Server Enrollment
      ↓
Supabase Persistence
```

### Verification

Before confirming, verify:

* Company
* Contact Person
* Email
* Sequence

After enrollment, open the lead details drawer and verify the sequence.

---

# 22. Test Email Safety

## Problem

A test email is accidentally sent to a production lead.

### Prevention

Always verify the recipient address before using test email functionality.

The test-email workflow should only be used with authorized test addresses.

### Recommended Process

```text
Create/Edit Template
        ↓
Send Test Email
        ↓
Verify Rendering
        ↓
Verify Links
        ↓
Verify Personalization
        ↓
Only Then Enroll Production Leads
```

Never use a production recipient list for template testing.

---

# 23. Lead Outreach Campaign Sends to Unexpected Recipients

## Problem

A campaign appears to contain recipients that were not intentionally selected.

### Verify

Check:

```text
Campaign
   ↓
Recipient Selection
   ↓
campaign_leads
```

Confirm that the intended recipients are the only leads associated with the campaign.

### Safety Rules

Leads with these statuses should not be included in normal outreach:

```text
Do Not Contact
Bounced
```

### Prevention

Before sending:

1. Review recipient count.
2. Review recipient emails.
3. Verify status filters.
4. Send a test email.
5. Only then send the campaign.

---

# 24. Campaign Sends the Same Lead Twice

## Problem

The same campaign appears to send multiple times to the same lead.

### Cause

A campaign may be retriggered without checking previous delivery state.

### Expected Behavior

The campaign recipient tracking system uses:

```text
campaign_leads
```

to track recipient delivery state.

A lead already marked as sent for the same campaign should not be sent again.

### Verification

Check:

```text
campaign_id
lead_id
lead_email
status
sent_at
```

in:

```text
public.campaign_leads
```

### Prevention

Use the campaign's existing idempotency protection before retrying a send.

---

# 25. Lead Campaign Data Missing After Deployment

## Problem

Lead campaigns were visible before deployment but disappear afterward.

### Cause

The application may be reading from an old storage mechanism instead of the production Supabase tables.

### Production CRM Tables

The B2B Lead CRM uses:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

### Verification

Run:

```sql
SELECT COUNT(*) FROM public.leads;

SELECT COUNT(*) FROM public.lead_campaigns;

SELECT COUNT(*) FROM public.campaign_leads;
```

### Solution

Verify the backend API reads these tables directly.

Do not use local JSON or browser storage as the production source of truth.

---

# 26. Campaign Recipient Relationship Is Broken

## Problem

A campaign recipient exists but its campaign or lead cannot be found.

### Verification

Run:

```sql
SELECT COUNT(*)
FROM public.campaign_leads cl
LEFT JOIN public.lead_campaigns c
ON cl.campaign_id = c.id
WHERE c.id IS NULL;
```

Expected:

```text
0
```

Then verify lead relationships:

```sql
SELECT COUNT(*)
FROM public.campaign_leads cl
LEFT JOIN public.leads l
ON cl.lead_id = l.id
WHERE cl.lead_id IS NOT NULL
AND l.id IS NULL;
```

Expected:

```text
0
```

### If the Result Is Not Zero

Investigate:

* Deleted campaign
* Deleted lead
* Incorrect UUID
* Failed migration
* Broken recipient insertion

---

# 27. CRM Data Does Not Survive Logout/Login

## Problem

Leads exist before logout but disappear after logging in again.

### Cause

The frontend may be displaying temporary UI state instead of server-persisted data.

### Correct Behavior

CRM data must be retrieved from Supabase through the backend after authentication.

### Test

1. Create a lead.
2. Confirm it appears.
3. Refresh browser.
4. Log out.
5. Log back in.
6. Open B2B Leads CRM.
7. Search for the lead.

The lead should still exist.

---

# 28. CRM Data Does Not Survive Redeployment

## Problem

CRM records disappear after the application is republished.

### Cause

Production data was stored in temporary application storage.

### Correct Architecture

```text
Admin Portal
     ↓
Express API
     ↓
Supabase PostgreSQL
     ↓
Permanent Production Data
```

### CRM Source of Truth

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The production container filesystem must never be treated as permanent CRM storage.

---

# 29. Admin Authentication Fails

## Problem

Admin APIs return:

```text
401 Unauthorized
```

### How to Verify

Open:

```text
Browser DevTools
→ Network
→ Failed API Request
```

Inspect the request and response.

### Solution

Re-authenticate with the Admin Control Center.

If the problem persists, verify the server-side admin authentication configuration and session handling.

---

# 30. Production Deployment Checklist

Before considering a ProBitian deployment complete, verify:

### Application

* [ ] Website loads
* [ ] Admin Portal loads
* [ ] Admin authentication works
* [ ] Navigation works
* [ ] Light mode works
* [ ] Dark mode works

### Database

* [ ] Supabase connection works
* [ ] Required migrations are applied
* [ ] Required tables exist
* [ ] Required permissions exist
* [ ] RLS policies are configured

### B2B Lead CRM

* [ ] Manual lead creation works
* [ ] Lead editing works
* [ ] Lead deletion works
* [ ] Lead search works
* [ ] Lead filtering works
* [ ] CSV import works
* [ ] Duplicate handling works
* [ ] Data survives browser refresh
* [ ] Data survives logout/login
* [ ] Data persists in Supabase

### Lead Outreach

* [ ] Campaign creation works
* [ ] Campaign persistence works
* [ ] Recipient selection works
* [ ] Do Not Contact leads are excluded
* [ ] Bounced leads are excluded
* [ ] Test email works
* [ ] Campaign delivery is recorded
* [ ] Duplicate sending is prevented

### Email Sequences

* [ ] Sequence creation works
* [ ] Sequence editing works
* [ ] Lead selection works
* [ ] Enrollment works
* [ ] Duplicate enrollment is prevented
* [ ] Variable interpolation works
* [ ] Test email works
* [ ] Due-step worker works
* [ ] Manual Process Due Steps Now works
* [ ] Terminal lead statuses stop sequences
* [ ] Manual sequence stop works

### Email Infrastructure

* [ ] Gmail SMTP authentication works
* [ ] Test email is received
* [ ] Email links are correct
* [ ] Personalization renders correctly
* [ ] No raw `{{variables}}` appear in delivered emails

### Storage

* [ ] `probitian-media` bucket exists
* [ ] Media upload works
* [ ] Public media URLs work
* [ ] Website images load correctly

### Analytics

* [ ] GA4 Measurement ID is configured
* [ ] Analytics requests are generated
* [ ] Analytics dashboard receives data

---

# Production Data Verification

For the B2B Lead CRM, verify the production database directly when investigating persistence issues.

### Lead Count

```sql
SELECT COUNT(*)
FROM public.leads;
```

### Campaign Count

```sql
SELECT COUNT(*)
FROM public.lead_campaigns;
```

### Campaign Recipient Count

```sql
SELECT COUNT(*)
FROM public.campaign_leads;
```

### Verify Specific Lead

```sql
SELECT *
FROM public.leads
WHERE email = 'example@example.com';
```

### Verify Campaign Relationships

```sql
SELECT
    cl.id,
    cl.campaign_id,
    c.name AS campaign_name,
    cl.lead_id,
    l.company_name,
    cl.lead_email,
    cl.status,
    cl.sent_at
FROM public.campaign_leads cl
LEFT JOIN public.lead_campaigns c
    ON cl.campaign_id = c.id
LEFT JOIN public.leads l
    ON cl.lead_id = l.id
ORDER BY cl.created_at DESC;
```

---

# Quick Diagnostic Flow

When something fails, follow this order:

```text
1. Check Browser Console
        ↓
2. Check Network Request
        ↓
3. Check HTTP Status
        ↓
4. Check Express Server Logs
        ↓
5. Check Supabase
        ↓
6. Check Database Schema
        ↓
7. Check Database Permissions / RLS
        ↓
8. Check Environment Variables
        ↓
9. Retest the Actual Admin UI
```

Do not assume that a successful UI action means the production database write succeeded.

For production CRM features, always verify the authoritative Supabase record when investigating persistence issues.

---

# Official ProBitian Links

Website:

[https://probitian.ai.studio/](https://probitian.ai.studio/)

Contact:

[https://probitian.ai.studio/#/contact](https://probitian.ai.studio/#/contact)

Projects:

[https://probitian.ai.studio/#/projects](https://probitian.ai.studio/#/projects)

GitHub Repository:

[https://github.com/Sibbu12997/Probitian](https://github.com/Sibbu12997/Probitian)

---

## Documentation Maintenance

This troubleshooting guide should be updated whenever a production issue results in:

* A new API failure mode
* A database migration issue
* A Supabase configuration issue
* An SMTP issue
* A CRM persistence issue
* A CSV import issue
* A campaign delivery issue
* An Email Sequence worker issue
* A security/authentication issue
* A deployment-related issue

Each new troubleshooting entry should document:

1. Problem
2. Cause
3. How to verify
4. Solution
5. Prevention

