````markdown
# Production Release Checklist

Official pre-release audit and verification checklist for the ProBitian production application.

**Production Website:**  
https://probitian.ai.studio/

**Contact:**  
https://probitian.ai.studio/#/contact

**Projects:**  
https://probitian.ai.studio/#/projects

**Official Communication Email:**  
probitianofficial@gmail.com

**GitHub Repository:**  
https://github.com/Sibbu12997/Probitian

---

## 1. Database & Infrastructure

### Supabase

- [ ] Production Supabase project is online.
- [ ] Production Supabase URL is configured correctly.
- [ ] `SUPABASE_SECRET_KEY` is configured in the server environment.
- [ ] `VITE_SUPABASE_URL` is configured in the client environment.
- [ ] `VITE_SUPABASE_ANON_KEY` is configured in the client environment.
- [ ] Required database migrations have been applied.
- [ ] Required production tables exist.
- [ ] Database permissions have been verified.
- [ ] Row Level Security has been verified.
- [ ] Backend service-role permissions have been verified.
- [ ] No production dependency on Firebase exists.
- [ ] No production dependency on Cloud SQL exists.

### Production Database

Verify that the required application tables are available in Supabase PostgreSQL.

For CRM functionality, verify:

```text
public.leads
public.lead_campaigns
public.campaign_leads
````

---

# 2. Application Build

Before deployment, verify that the application builds successfully.

## TypeScript / Lint

```bash
npm run lint
```

Expected result:

```text
0 errors
```

## Production Build

```bash
npm run build
```

Expected result:

```text
Build completed successfully
```

Do not deploy if the production build fails.

---

# 3. Production Environment Variables

Verify all required environment variables before deployment.

## Server

```text
SUPABASE_SECRET_KEY
GMAIL_USER
GMAIL_APP_PASSWORD
ADMIN_PASSKEY
GEMINI_API_KEY
```

## Client

```text
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
VITE_GA4_MEASUREMENT_ID
```

### Security Check

Verify that server-only secrets are not exposed to the frontend.

Never expose:

```text
SUPABASE_SECRET_KEY
GMAIL_APP_PASSWORD
ADMIN_PASSKEY
GEMINI_API_KEY
```

through client-side code.

---

# 4. Website Verification

After deployment, open:

```text
https://probitian.ai.studio/
```

Verify:

* [ ] Website loads successfully.
* [ ] No critical console errors.
* [ ] Navigation works.
* [ ] Images load correctly.
* [ ] Logo and branding are correct.
* [ ] Light mode works.
* [ ] Dark mode works.
* [ ] Responsive layout works.
* [ ] Contact page works.
* [ ] Projects page works.

---

# 5. Production URLs

Verify the following links:

## Main Website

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

All URLs used in website content and email templates must point to the current production website.

---

# 6. Admin Control Center

Verify Admin Control Center access.

* [ ] Admin login works.
* [ ] Authentication works after refresh.
* [ ] Admin navigation loads.
* [ ] Dashboard loads.
* [ ] Existing administrative modules load.
* [ ] Admin logout works.
* [ ] Login works again after logout.
* [ ] Unauthorized API requests are rejected.

Verify the main Admin modules used by the production application.

---

# 7. API Verification

Verify important production API routes through the browser Network panel.

## Newsletter

```text
POST /api/newsletter
```

## Lead CRM

```text
GET    /api/admin/leads
POST   /api/admin/leads
PATCH  /api/admin/leads/:id/status
DELETE /api/admin/leads/:id
POST   /api/admin/leads/import
```

## Lead Campaigns

```text
GET  /api/admin/lead-campaigns
POST /api/admin/lead-campaigns
POST /api/admin/lead-campaigns/:id/send
```

Verify:

* [ ] Authentication is enforced.
* [ ] Successful requests return the expected response.
* [ ] Failed requests return useful JSON errors.
* [ ] API requests do not incorrectly return the SPA HTML page.

---

# 8. API 404 Verification

Verify that unknown API routes return JSON errors instead of the website HTML.

Test:

```text
/api/invalid-test-route
```

Expected behavior:

```json
{
  "error": "Not Found"
}
```

The API catch-all must execute before the frontend SPA fallback.

---

# 9. Newsletter Verification

Test the production newsletter flow.

* [ ] Newsletter subscription succeeds.
* [ ] Subscriber is stored in Supabase.
* [ ] Duplicate subscription is handled correctly.
* [ ] Welcome email is triggered after successful database persistence.
* [ ] SMTP delivery works.
* [ ] Invalid requests return proper errors.

Verify the subscriber exists in the production database.

---

# 10. Contact Form Verification

Test the production Contact page:

```text
https://probitian.ai.studio/#/contact
```

Verify:

* [ ] Contact form loads.
* [ ] Form validation works.
* [ ] Submission succeeds.
* [ ] Message is stored in Supabase.
* [ ] Admin receives the expected notification.
* [ ] No sensitive information is exposed in the frontend.

---

# 11. Email Infrastructure

Verify Gmail SMTP before sending production emails.

Sender:

```text
probitianofficial@gmail.com
```

Verify:

* [ ] Gmail authentication works.
* [ ] App Password is valid.
* [ ] Test email is delivered.
* [ ] Sender address is correct.
* [ ] Email HTML renders correctly.
* [ ] Website links work.
* [ ] Contact link works.
* [ ] Personalization works.

Do not use a production lead list as the first SMTP test.

---

# 12. Email Campaign Verification

Verify the Lead Outreach Campaign system.

* [ ] Campaign can be created.
* [ ] Campaign is saved to Supabase.
* [ ] Campaign can be edited.
* [ ] Recipient selection works.
* [ ] Recipient count is correct.
* [ ] Test email works.
* [ ] Campaign send works.
* [ ] Delivery status is recorded.
* [ ] Failed deliveries are recorded.
* [ ] Previously sent recipients are not accidentally resent.

Campaign persistence must be verified in:

```text
public.lead_campaigns
```

Recipient persistence must be verified in:

```text
public.campaign_leads
```

---

# 13. B2B Lead CRM Verification

Verify the complete Lead CRM workflow.

## Manual Lead

* [ ] Create lead.
* [ ] Edit lead.
* [ ] Change lead status.
* [ ] Search lead.
* [ ] Filter lead.
* [ ] Delete lead.

Verify the production record exists in:

```text
public.leads
```

---

# 14. CRM Single Source of Truth

Production CRM data must use Supabase as the authoritative source.

The production system must not use:

```text
local JSON
filesystem storage
localStorage
sessionStorage
React state
```

as permanent CRM storage.

Correct architecture:

```text
Admin Portal
     ↓
Express API
     ↓
Supabase PostgreSQL
     ↓
Production CRM Data
```

---

# 15. CSV Lead Import

Verify CSV import through the actual Admin Portal UI.

Expected flow:

```text
CSV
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

Verify:

* [ ] CSV upload works.
* [ ] Header aliases work.
* [ ] RFC-4180 quoted fields work.
* [ ] Email validation works.
* [ ] Required fields are validated.
* [ ] Duplicate handling works.
* [ ] Skip duplicate mode works.
* [ ] Update duplicate mode works.
* [ ] Imported records are stored in Supabase.
* [ ] Lead list is re-fetched from the server after import.

---

# 16. CSV Persistence Test

Use a small controlled CSV test.

Example:

```csv
company_name,contact_person,email,phone,industry,location,powerbi_use_case,lead_priority,status
Test Company 1,Test Person,testcrm1@example.com,9999999991,Manufacturing,Indore,Sales Dashboard,High,Not Contacted
Test Company 2,Test Person,testcrm2@example.com,9999999992,Packaging,Pithampur,Inventory Dashboard,Medium,Not Contacted
Test Company 3,Test Person,testcrm3@example.com,9999999993,Automotive,Indore,OEE Dashboard,High,Not Contacted
```

After importing:

* [ ] Records appear in Lead CRM.
* [ ] Records exist in `public.leads`.
* [ ] Browser refresh does not remove records.
* [ ] Logout/login does not remove records.
* [ ] Records remain after a fresh deployment.

---

# 17. Automated Email Sequences

Verify the Email Sequence system.

* [ ] Sequence creation works.
* [ ] Sequence editing works.
* [ ] Multiple steps can be configured.
* [ ] Step delays work.
* [ ] Email subjects save correctly.
* [ ] Email templates save correctly.
* [ ] Dynamic variables work.
* [ ] Test email works.
* [ ] Selected-lead enrollment works.
* [ ] Duplicate enrollment protection works.
* [ ] Sequence progress is displayed.
* [ ] Next scheduled send time is displayed.
* [ ] Manual sequence stop works.

---

# 18. Selective Lead Enrollment

Verify that only selected leads are enrolled.

Expected workflow:

```text
Select Lead Checkboxes
        ↓
Start Email Sequence
        ↓
Review Selected Leads
        ↓
Confirm Enrollment
        ↓
Sequence Enrollment
```

Verify that:

* [ ] Only selected leads are enrolled.
* [ ] Unselected leads remain untouched.
* [ ] Existing active enrollments are handled safely.
* [ ] Lead details show the active sequence.

---

# 19. Sequence Worker

Verify the automated sequence worker.

The worker evaluates due sequence steps automatically.

Also verify the manual:

```text
Process Due Steps Now
```

action.

Verify:

* [ ] Due steps are detected.
* [ ] Correct email is selected.
* [ ] Correct lead is selected.
* [ ] Personalization is applied.
* [ ] Email is dispatched.
* [ ] Delivery state is persisted.
* [ ] Next step is scheduled correctly.

---

# 20. Sequence Safety Stops

Verify that automated sequences stop when a lead reaches a terminal status.

Terminal statuses include:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

Test:

```text
Active Sequence
      ↓
Lead Status Changed
      ↓
Terminal Status
      ↓
Sequence Stops
```

No subsequent automated email should be sent to the stopped lead.

---

# 21. Lead Outreach Safety

Before any production campaign:

* [ ] Recipient list reviewed.
* [ ] Recipient count reviewed.
* [ ] Test email completed.
* [ ] Sender verified.
* [ ] Website URL verified.
* [ ] Contact URL verified.
* [ ] Personalization verified.
* [ ] Do Not Contact leads excluded.
* [ ] Bounced leads excluded.

Never send a bulk campaign during a test.

---

# 22. Media Library

Verify Supabase Storage.

Production media bucket:

```text
probitian-media
```

Verify:

* [ ] Upload works.
* [ ] Uploaded file appears in Media Library.
* [ ] File URL works.
* [ ] Website renders the media.
* [ ] Media metadata is stored.
* [ ] Media deletion works.
* [ ] Deleted files are removed from Storage.
* [ ] Deleted metadata is removed from the database.

---

# 23. SVG Security

Test SVG uploads carefully.

Verify that uploaded SVG content is sanitized before being rendered.

Test with a controlled SVG containing an unsafe script element.

Expected result:

```text
Unsafe script
     ↓
Sanitization
     ↓
Script removed
     ↓
Safe SVG rendered
```

---

# 24. Branding Verification

Verify branding after deployment:

* [ ] Website logo is correct.
* [ ] Admin Portal logo is correct.
* [ ] Email logo is correct.
* [ ] Media Library branding assets work.
* [ ] Favicon/website branding is correct.
* [ ] Email templates use the current production branding.

---

# 25. Google Analytics 4

Verify:

```text
VITE_GA4_MEASUREMENT_ID
```

is configured.

After deployment:

* [ ] GA4 script loads.
* [ ] Analytics requests are generated.
* [ ] Page/activity events are firing.
* [ ] GA4 receives production traffic.

Analytics failures must not break the website.

---

# 26. Security Verification

Before release:

* [ ] No Supabase secret is exposed to the client.
* [ ] No Gmail App Password is exposed.
* [ ] No Admin Passkey is exposed.
* [ ] No Gemini API key is exposed.
* [ ] Secrets are not committed to Git.
* [ ] Admin APIs require authentication.
* [ ] Supabase RLS is enabled where required.
* [ ] Production database permissions are verified.
* [ ] API errors do not expose unnecessary secrets.

---

# 27. Production Persistence Test

Perform a complete persistence test.

```text
Create Data
    ↓
Verify in UI
    ↓
Verify in Supabase
    ↓
Browser Refresh
    ↓
Verify Again
    ↓
Logout
    ↓
Login
    ↓
Verify Again
    ↓
Redeploy
    ↓
Verify Again
```

CRM data must remain available throughout the complete test.

---

# 28. Deployment Verification

After publishing a new version:

### Step 1 — Website

```text
https://probitian.ai.studio/
```

Verify the website loads.

### Step 2 — Admin

Login to Admin Control Center.

### Step 3 — Database

Verify existing production records.

### Step 4 — CRM

Open B2B Lead CRM.

### Step 5 — Campaigns

Open Lead Outreach Campaigns.

### Step 6 — Sequences

Open Email Sequences.

### Step 7 — Media

Open Media Library.

### Step 8 — Email

Send one controlled test email.

### Step 9 — Analytics

Verify GA4.

### Step 10 — Persistence

Refresh, logout/login, and verify production data again.

---

# 29. Rollback Verification

If a deployment introduces a critical issue:

1. Identify the affected component.
2. Check application logs.
3. Check API responses.
4. Check Supabase database state.
5. Determine whether the issue is frontend, backend, database, or infrastructure related.
6. Restore the previous application version if required.
7. Verify existing production data.
8. Re-test the affected functionality.

Do not perform destructive database operations during troubleshooting unless the impact is understood.

Database migrations should be treated separately from application rollback.

---

# 30. Final Release Approval

A production deployment can be marked **PASS** only when all critical areas have been verified.

| Area                   | Status          |
| ---------------------- | --------------- |
| Supabase               | ☐ PASS / ☐ FAIL |
| Database migrations    | ☐ PASS / ☐ FAIL |
| Environment variables  | ☐ PASS / ☐ FAIL |
| Production build       | ☐ PASS / ☐ FAIL |
| Website                | ☐ PASS / ☐ FAIL |
| Admin authentication   | ☐ PASS / ☐ FAIL |
| API routes             | ☐ PASS / ☐ FAIL |
| Newsletter             | ☐ PASS / ☐ FAIL |
| Contact form           | ☐ PASS / ☐ FAIL |
| Email SMTP             | ☐ PASS / ☐ FAIL |
| B2B Lead CRM           | ☐ PASS / ☐ FAIL |
| CSV import             | ☐ PASS / ☐ FAIL |
| Lead campaigns         | ☐ PASS / ☐ FAIL |
| Email sequences        | ☐ PASS / ☐ FAIL |
| Sequence worker        | ☐ PASS / ☐ FAIL |
| Media Library          | ☐ PASS / ☐ FAIL |
| GA4                    | ☐ PASS / ☐ FAIL |
| Security               | ☐ PASS / ☐ FAIL |
| Production persistence | ☐ PASS / ☐ FAIL |

---

# 31. Release Sign-Off

**Production URL:**

```text
https://probitian.ai.studio/
```

**Release Date:**

```text
YYYY-MM-DD
```

**Release Version / Commit:**

```text
____________________________
```

**Verified By:**

```text
____________________________
```

**Overall Result:**

```text
☐ PRODUCTION RELEASE APPROVED
☐ PRODUCTION RELEASE BLOCKED
```

---

## Important

Do not mark a release as production-ready based only on a successful build.

The production release must also verify:

```text
Build
 ↓
Deployment
 ↓
Application
 ↓
API
 ↓
Supabase
 ↓
CRM
 ↓
Email
 ↓
Sequences
 ↓
Storage
 ↓
Analytics
 ↓
Security
 ↓
Data Persistence
```

Only after these checks pass should the deployment be considered successfully released.

```
```
