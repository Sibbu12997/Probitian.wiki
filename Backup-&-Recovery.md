````markdown
# Backup & Recovery

This page defines the backup, data protection, recovery, and restoration procedures for the ProBitian production application.

The production system uses **Supabase PostgreSQL as the authoritative source of truth** for application data.

---

# 1. Production Data Architecture

ProBitian production data is primarily persisted in Supabase PostgreSQL.

```text
ProBitian Production
        │
        ▼
Supabase PostgreSQL
        │
        ├── Application Data
        ├── B2B Leads
        ├── Lead Campaigns
        ├── Campaign Recipients
        ├── Email Sequences
        ├── Newsletter Data
        ├── Contact Messages
        └── Application Settings
````

Media files are stored separately in Supabase Storage.

```text
Supabase Storage
        │
        └── probitian-media
```

---

# 2. Single Source of Truth

Production CRM data must remain in Supabase.

The production application must not depend on:

```text
local JSON
local filesystem
localStorage
sessionStorage
React state
browser cache
```

for permanent production data.

The recovery model therefore focuses on:

```text
Supabase PostgreSQL
        +
Supabase Storage
        +
Application Source Code
        +
Environment Configuration
```

---

# 3. Critical Production Data

The following data should be treated as production-critical.

## CRM

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

## Other Application Data

Production database data includes application-managed records such as:

```text
Projects
Blogs
Courses
Videos
Categories
Pages
Settings
Messages
Newsletter Subscribers
Media Metadata
```

## Email Operations

Email-related persistence includes:

```text
Lead Campaigns
Campaign Recipients
Email Delivery Status
Email Sequence Data
Sequence Progress
```

---

# 4. Supabase Database Protection

Supabase PostgreSQL is the primary production database.

Database protection should include:

* [ ] Supabase automated backups enabled.
* [ ] Production database access restricted.
* [ ] Database credentials stored securely.
* [ ] RLS policies verified.
* [ ] Production migrations tracked in Git.
* [ ] Destructive SQL operations reviewed before execution.
* [ ] Database changes tested before production deployment.

---

# 5. Database Migration Recovery

Database schema changes are maintained in:

```text
supabase/migrations/
```

The migration files are part of the application's source-controlled infrastructure.

Before applying a production migration:

```text
Application Change
        ↓
Migration Review
        ↓
Production Database Backup
        ↓
Apply Migration
        ↓
Verify Schema
        ↓
Verify Application
```

Do not manually modify production schema without recording the corresponding migration in the repository.

---

# 6. CRM Recovery

CRM records must be recoverable from the production Supabase database.

Important tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Before performing any destructive CRM operation:

* [ ] Confirm the affected records.
* [ ] Confirm the intended operation.
* [ ] Verify a recoverable database state exists.
* [ ] Avoid bulk deletion unless explicitly required.
* [ ] Verify foreign-key relationships.

---

# 7. CRM Relationship Integrity

Campaign recipients depend on campaigns and leads.

The relationship is:

```text
lead_campaigns
       │
       │ campaign_id
       ▼
campaign_leads
       │
       │ lead_id
       ▼
leads
```

Recovery must preserve these relationships.

Verify orphaned campaign relationships:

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

Verify orphaned lead relationships:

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

---

# 8. Supabase Storage Recovery

Production media is stored in:

```text
probitian-media
```

Storage recovery must account for both:

```text
Database Media Metadata
        +
Supabase Storage Files
```

A database restore alone does not guarantee that uploaded media files are available.

Similarly, restoring storage files without their corresponding metadata may leave broken application references.

---

# 9. Media Backup Verification

Before a major production change:

* [ ] Important production media exists in Supabase Storage.
* [ ] Media URLs are accessible.
* [ ] Media metadata exists in the database.
* [ ] Important branding assets are available.
* [ ] Critical email assets are available.
* [ ] Important website images are available.

---

# 10. Application Source Recovery

The ProBitian application source code is maintained in GitHub.

Repository:

```text
https://github.com/Sibbu12997/Probitian
```

The repository provides recovery of:

```text
Application Source
Configuration Structure
Database Migrations
Documentation
Frontend Code
Backend Code
Email Templates
CRM Implementation
Sequence Implementation
Build Configuration
```

A database backup alone is not sufficient to restore the complete application.

---

# 11. Environment Configuration Recovery

Production environment variables must be securely retained outside Git.

Required production configuration includes values such as:

```text
SUPABASE_SECRET_KEY
GMAIL_USER
GMAIL_APP_PASSWORD
ADMIN_PASSKEY
GEMINI_API_KEY
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
VITE_GA4_MEASUREMENT_ID
```

Do not commit actual production secret values to the repository.

During recovery, recreate the required environment configuration in the deployment environment.

---

# 12. Recovery Scenarios

## Scenario A — Application Deployment Failure

If a new application deployment fails:

```text
Failed Deployment
        ↓
Inspect Build / Runtime Logs
        ↓
Identify Application Issue
        ↓
Rollback Application Version
        ↓
Verify Production
```

Database data should remain unaffected.

---

# 13. Scenario B — Database Migration Failure

If a production migration causes an issue:

```text
Migration Failure
        ↓
Stop Further Database Changes
        ↓
Inspect Migration
        ↓
Check Database State
        ↓
Restore / Correct Database
        ↓
Verify Application
```

Do not immediately delete or recreate production tables.

---

# 14. Scenario C — Accidental CRM Deletion

If CRM records are accidentally deleted:

```text
Accidental Delete
        ↓
Stop Further Destructive Operations
        ↓
Identify Deleted Records
        ↓
Use Available Supabase Backup / Recovery
        ↓
Restore Data
        ↓
Verify Relationships
        ↓
Verify CRM
```

After restoration verify:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

---

# 15. Scenario D — Storage File Loss

If production media is missing:

```text
Missing Media
        ↓
Identify Missing Storage Objects
        ↓
Check Supabase Storage Recovery
        ↓
Restore Objects
        ↓
Verify Database References
        ↓
Verify Website Rendering
```

Pay particular attention to:

* Website logo
* Admin Portal logo
* Email logo
* Project images
* Blog images
* Course/video media
* Other production assets

---

# 16. Scenario E — Complete Application Recovery

For a complete application recovery:

```text
GitHub Repository
        +
Supabase PostgreSQL
        +
Supabase Storage
        +
Production Environment Variables
        ↓
Application Build
        ↓
Production Deployment
        ↓
Database Verification
        ↓
Storage Verification
        ↓
Admin Verification
        ↓
Production Verification
```

---

# 17. Complete Recovery Procedure

## Step 1 — Recover Source Code

Clone the production repository:

```bash
git clone https://github.com/Sibbu12997/Probitian.git
```

Checkout the required production commit or release.

---

## Step 2 — Install Dependencies

```bash
npm install
```

---

## Step 3 — Restore Environment Configuration

Configure the required production environment variables.

Do not place production secrets inside the repository.

---

## Step 4 — Verify Supabase

Confirm:

```text
VITE_SUPABASE_URL
VITE_SUPABASE_ANON_KEY
SUPABASE_SECRET_KEY
```

point to the correct production Supabase project.

---

## Step 5 — Verify Database

Confirm that the required production tables and migrations are available.

For CRM:

```sql
SELECT
    (SELECT COUNT(*) FROM public.leads) AS leads_count,
    (SELECT COUNT(*) FROM public.lead_campaigns) AS campaigns_count,
    (SELECT COUNT(*) FROM public.campaign_leads) AS campaign_leads_count;
```

---

## Step 6 — Verify Storage

Confirm the:

```text
probitian-media
```

bucket and required production media.

---

## Step 7 — Build

```bash
npm run lint
```

Then:

```bash
npm run build
```

Both checks must pass before production deployment.

---

## Step 8 — Deploy

Deploy the validated application version to the production hosting environment.

---

## Step 9 — Verify Production

Open:

```text
https://probitian.ai.studio/
```

Verify:

* [ ] Website loads.
* [ ] Admin Portal loads.
* [ ] Database connection works.
* [ ] CRM data is available.
* [ ] Campaign data is available.
* [ ] Email functionality works.
* [ ] Media loads.
* [ ] Contact page works.
* [ ] Analytics works.

---

# 18. Post-Recovery CRM Verification

After recovery, verify an existing lead.

Example:

```sql
SELECT *
FROM public.leads
WHERE email = 'sshivambaghel123@gmail.com';
```

The expected record should remain available if it existed before the incident.

---

# 19. Post-Recovery Campaign Verification

Verify campaign records:

```sql
SELECT *
FROM public.lead_campaigns
ORDER BY created_at DESC;
```

Then verify recipient records:

```sql
SELECT *
FROM public.campaign_leads
ORDER BY created_at DESC;
```

Confirm:

```text
campaign_id → lead_campaigns.id
lead_id     → leads.id
```

---

# 20. Post-Recovery Sequence Verification

Verify that active sequences were not incorrectly lost or restarted.

Check:

* [ ] Sequence definitions.
* [ ] Enrolled leads.
* [ ] Current step.
* [ ] Next scheduled step.
* [ ] Delivery history.
* [ ] Stopped sequences.
* [ ] Terminal lead statuses.

Do not automatically restart previously completed or stopped sequences after recovery.

---

# 21. Email Recovery Verification

After restoring the application:

1. Verify Gmail SMTP credentials.
2. Verify sender account.
3. Send a single controlled test email.
4. Confirm delivery.
5. Verify campaign/sequence logging.
6. Do not start a production bulk campaign until verification is complete.

---

# 22. Backup Verification Checklist

Perform periodic checks to ensure recovery is actually possible.

* [ ] Supabase backups are available.
* [ ] Latest backup timestamp is known.
* [ ] Database restore process is documented.
* [ ] Storage recovery process is known.
* [ ] GitHub production commit is identifiable.
* [ ] Production environment variables are securely available.
* [ ] Database migrations are available in Git.
* [ ] CRM relationships can be validated.
* [ ] Application can be rebuilt from source.

---

# 23. Recovery Validation Checklist

After any recovery operation:

## Database

* [ ] Database connection works.
* [ ] Required tables exist.
* [ ] Record counts are reasonable.
* [ ] Foreign-key relationships are valid.
* [ ] No unexpected data loss is detected.

## Application

* [ ] Production build succeeds.
* [ ] Website loads.
* [ ] Admin login works.
* [ ] APIs work.
* [ ] CRM works.
* [ ] Campaigns work.
* [ ] Sequences work.

## Storage

* [ ] `probitian-media` is available.
* [ ] Critical media is accessible.
* [ ] Website images render.
* [ ] Branding assets render.

## Email

* [ ] SMTP works.
* [ ] Test email delivered.
* [ ] Email templates render correctly.
* [ ] Campaign/sequence logging works.

---

# 24. Recovery Completion Criteria

A recovery is considered successful only when all critical systems have been verified.

```text
Source Code
    ✓
Environment
    ✓
Supabase Database
    ✓
Supabase Storage
    ✓
Application Build
    ✓
Production Deployment
    ✓
Admin Portal
    ✓
CRM
    ✓
Campaigns
    ✓
Email Sequences
    ✓
Email Infrastructure
    ✓
Media
    ✓
Production Data
    ✓
```

---

# 25. Important Recovery Rules

### Never

* Delete production tables to fix an application issue.
* Recreate production CRM tables without investigation.
* Store production CRM data in local browser storage.
* Commit production credentials to Git.
* Test bulk email against the entire production lead database.
* Assume a successful application build means the database is healthy.
* Assume a database restore also restores Supabase Storage.

### Always

* Verify the production Supabase project.
* Protect production credentials.
* Preserve database migrations.
* Verify CRM relationships after recovery.
* Verify critical media after recovery.
* Perform a controlled email test.
* Verify production persistence after recovery.
* Record the recovered application version/commit.

---

# 26. Final Recovery Sign-Off

**Recovery Date:**

```text
YYYY-MM-DD
```

**Incident / Reason:**

```text
________________________________
```

**Application Version / Commit:**

```text
________________________________
```

**Database Recovery Required:**

```text
☐ YES
☐ NO
```

**Storage Recovery Required:**

```text
☐ YES
☐ NO
```

**CRM Verified:**

```text
☐ PASS
☐ FAIL
```

**Email Verified:**

```text
☐ PASS
☐ FAIL
```

**Application Verified:**

```text
☐ PASS
☐ FAIL
```

**Overall Recovery:**

```text
☐ RECOVERY SUCCESSFUL
☐ RECOVERY FAILED
```

```
```
