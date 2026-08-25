````markdown
# Supabase Configuration

ProBitian uses **Supabase** as the production backend for database persistence and selected application services.

The production CRM architecture uses Supabase PostgreSQL as the **Single Source of Truth** for:

- B2B Leads
- Lead Outreach Campaigns
- Campaign Recipients
- Email Sequence data
- CRM delivery and engagement records

---

# Supabase Architecture

The application follows this architecture:

```text
ProBitian Admin Portal
        ↓
Backend API
        ↓
Supabase
        ↓
PostgreSQL Database
        ↓
Persistent Production Data
````

CRM data must not depend on:

* Browser localStorage
* Browser sessionStorage
* Local JSON files
* Container filesystem
* React state as permanent storage

---

# Production Supabase Project

The production application is connected to the ProBitian Supabase project.

Production Supabase project reference:

```text
dlaehchzzkjsrarktfsf
```

Supabase project URL:

```text
https://dlaehchzzkjsrarktfsf.supabase.co
```

The project contains the production PostgreSQL database used by the ProBitian application.

---

# Core CRM Tables

The B2B CRM uses dedicated PostgreSQL tables.

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

These tables are the primary source of truth for CRM data.

---

# `public.leads`

Stores B2B prospect information.

```text
id
company_name
industry
location
contact_person
email
phone
linkedin
powerbi_use_case
lead_priority
status
follow_up_date
notes
created_at
updated_at
```

---

# `public.lead_campaigns`

Stores outreach campaign information.

```text
id
name
campaign_type
subject
preheader
html_content
status
total_recipients
successful_count
failed_count
sent_at
created_at
updated_at
```

---

# `public.campaign_leads`

Stores the relationship between campaigns and leads and records delivery information.

```text
id
campaign_id
lead_id
lead_email
lead_company
status
provider_message_id
error_message
sent_at
created_at
```

---

# Lead Relationship

Campaign recipients are connected to both campaigns and leads.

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

This allows the application to maintain campaign history for each lead.

---

# Supabase Authentication

Administrative API operations are protected by the application's admin authentication layer.

CRM API endpoints require an authenticated administrator session.

Examples:

```text
/api/admin/leads
/api/admin/leads/import
/api/admin/lead-campaigns
/api/admin/lead-campaigns/:id/send
```

The backend validates the administrator before performing CRM operations.

---

# Supabase Service Role

Server-side operations that require privileged database access use the Supabase service role configuration.

The service role key must remain **server-side only**.

It must never be:

* Added to frontend code
* Exposed in browser JavaScript
* Committed to GitHub
* Included in public documentation
* Added to client-side environment variables

---

# Environment Variables

Supabase configuration should be provided through environment variables.

Typical configuration:

```text
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
```

The actual production secret values must never be committed to the repository.

---

# Environment Separation

Production and development environments should use separate configuration values where appropriate.

Example:

```text
Development
    ↓
Development Supabase / controlled environment

Production
    ↓
Production Supabase
```

Never accidentally point a development test environment at production when running destructive database operations.

---

# Secret Management

Sensitive credentials should be stored using the deployment platform's secret/environment-variable management system.

Sensitive values include:

```text
SUPABASE_SERVICE_ROLE_KEY
GMAIL_APP_PASSWORD
```

Secrets should not be stored inside:

```text
src/
public/
docs/
README.md
GitHub Wiki
frontend JavaScript
```

---

# Supabase Database Migrations

Database structure changes are maintained through migration files.

Location:

```text
supabase/migrations/
```

Important CRM migrations include:

```text
0009_add_lead_outreach_tables.sql
0010_grant_crm_table_permissions.sql
```

Migrations are responsible for creating and configuring production database structures.

---

# Row Level Security

CRM tables use PostgreSQL Row Level Security.

RLS is enabled for:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

RLS provides an additional database-level security layer.

Application authentication and database authorization should work together.

---

# Database Permissions

CRM permissions are configured through the database migration system.

The permission migration:

```text
0010_grant_crm_table_permissions.sql
```

ensures that the required application roles can access the CRM tables according to the configured security model.

---

# CRM API Data Flow

## Create Lead

```text
Admin Portal
      ↓
POST /api/admin/leads
      ↓
Backend Authentication
      ↓
Supabase PostgreSQL
      ↓
public.leads
```

---

## Update Lead

```text
Admin Portal
      ↓
PATCH /api/admin/leads/:id/status
      ↓
Backend
      ↓
public.leads
```

---

## Delete Lead

```text
Admin Portal
      ↓
DELETE /api/admin/leads/:id
      ↓
Backend
      ↓
public.leads
```

---

# CSV Import

CSV imports are persisted directly into Supabase.

```text
CSV File
    ↓
Admin Portal
    ↓
CSV Parser
    ↓
POST /api/admin/leads/import
    ↓
Validation
    ↓
Duplicate Handling
    ↓
public.leads
```

After successful import, the frontend retrieves the authoritative data again from the server.

```text
Import
  ↓
Supabase
  ↓
GET /api/admin/leads
  ↓
Lead CRM
```

The application should not treat the frontend state as the permanent copy of imported records.

---

# Campaign Persistence

Campaign creation follows:

```text
Admin Portal
      ↓
Create Campaign
      ↓
POST /api/admin/lead-campaigns
      ↓
Supabase
      ↓
public.lead_campaigns
```

Campaign recipients are stored separately:

```text
Selected Leads
      ↓
Campaign
      ↓
public.campaign_leads
```

---

# Email Delivery Logging

When an outreach email is sent, the delivery result is recorded in Supabase.

Typical information includes:

```text
campaign_id
lead_id
lead_email
status
provider_message_id
error_message
sent_at
```

This allows the CRM to maintain a persistent outreach history.

---

# Email Sequence Persistence

The automated email sequence system also uses Supabase persistence for sequence-related data.

Sequence functionality includes:

* Sequence definitions
* Sequence steps
* Lead enrollment
* Step progress
* Scheduled execution
* Sequence status
* Delivery history

The exact sequence tables and columns should be verified against the current migration files in:

```text
supabase/migrations/
```

---

# Background Sequence Worker

The email sequence worker periodically checks Supabase for due sequence steps.

```text
Background Worker
       ↓
Supabase
       ↓
Find Due Enrollments
       ↓
Check Lead Status
       ↓
Calculate Due Step
       ↓
Send Email
       ↓
Update Supabase
```

The worker must not rely on local files to determine permanent sequence state.

---

# Production Persistence Rule

Supabase is the authoritative production database.

The following must **not** be used as permanent CRM storage:

```text
localStorage
sessionStorage
React state
local JSON files
temporary container files
browser cache
```

Correct:

```text
Admin Portal
      ↓
Backend
      ↓
Supabase
      ↓
Persistent Data
```

Incorrect:

```text
Admin Portal
      ↓
localStorage
      ↓
Temporary CRM Data
```

---

# Production Error Handling

If Supabase is unavailable during a production CRM operation:

```text
Supabase Request
      ↓
Failure
      ↓
Return Clear Error
      ↓
Do NOT Save Locally
```

The application must not silently switch to local storage or filesystem persistence.

This prevents data divergence between application instances.

---

# Data Persistence Verification

After configuring Supabase, verify CRM counts using:

```sql
SELECT
    (SELECT COUNT(*) FROM public.leads) AS leads_count,
    (SELECT COUNT(*) FROM public.lead_campaigns) AS campaigns_count,
    (SELECT COUNT(*) FROM public.campaign_leads) AS campaign_leads_count;
```

---

# Verify Lead Persistence

```sql
SELECT *
FROM public.leads
ORDER BY created_at DESC;
```

Create or import a lead through the Admin Portal and verify that it appears in this table.

---

# Verify Campaign Persistence

```sql
SELECT *
FROM public.lead_campaigns
ORDER BY created_at DESC;
```

Create a campaign from the Admin Portal and verify that the campaign exists in Supabase.

---

# Verify Campaign Recipient Persistence

```sql
SELECT *
FROM public.campaign_leads
ORDER BY created_at DESC;
```

Verify that campaign recipients are stored after enrollment or campaign creation.

---

# Foreign Key Verification

Check for campaign recipients referencing missing campaigns:

```sql
SELECT COUNT(*)
FROM public.campaign_leads cl
LEFT JOIN public.lead_campaigns c
ON cl.campaign_id = c.id
WHERE c.id IS NULL;
```

Expected result:

```text
0
```

Check for recipients referencing missing leads:

```sql
SELECT COUNT(*)
FROM public.campaign_leads cl
LEFT JOIN public.leads l
ON cl.lead_id = l.id
WHERE cl.lead_id IS NOT NULL
AND l.id IS NULL;
```

Expected result:

```text
0
```

---

# Browser Refresh Test

After creating a CRM lead:

1. Create the lead.
2. Confirm it appears in the CRM.
3. Refresh the browser.
4. Confirm the lead remains available.
5. Verify the record exists in Supabase.

Expected:

```text
PASS — Data remains available after refresh.
```

---

# Logout/Login Test

After creating CRM records:

1. Create or import the records.
2. Log out from Admin Portal.
3. Log back in.
4. Open Lead CRM.
5. Verify the records are still present.

Expected:

```text
PASS — Data remains available after authentication refresh.
```

---

# Deployment Verification

After deploying a new production version, verify:

```text
[ ] Supabase URL configured
[ ] Supabase service role configured
[ ] Database migrations applied
[ ] CRM tables accessible
[ ] RLS policies active
[ ] Database permissions valid
[ ] Lead creation works
[ ] CSV import works
[ ] Campaign creation works
[ ] Campaign recipient creation works
[ ] Email delivery logging works
[ ] Sequence persistence works
[ ] No local CRM persistence is used
```

---

# Security Checklist

Never commit:

```text
SUPABASE_SERVICE_ROLE_KEY
GMAIL_APP_PASSWORD
SMTP passwords
Database passwords
Authentication secrets
```

Before pushing code to GitHub:

```text
[ ] No Supabase service key in source code
[ ] No SMTP password in source code
[ ] No production credentials in documentation
[ ] No `.env` secrets committed
[ ] Frontend does not expose privileged credentials
```

---

# Recommended Repository Configuration

Use environment files locally but keep secrets out of Git.

Example:

```text
.env
.env.local
.env.production
```

These files should be included in `.gitignore` where they contain secrets.

A safe example configuration can be documented as:

```text
SUPABASE_URL=<your-supabase-url>
SUPABASE_SERVICE_ROLE_KEY=<server-side-secret>
```

Never place actual production secret values in the documentation.

---

# Supabase Dashboard Operations

The Supabase Dashboard can be used by authorized administrators to:

* Inspect database tables
* Run SQL queries
* Review migrations
* Check database logs
* Review authentication configuration
* Inspect storage
* Verify database policies

Production database changes should preferably be represented by versioned migration files so the repository remains synchronized with the production architecture.

---

# Backup and Recovery

Production CRM data is stored in Supabase PostgreSQL.

Before major schema changes or destructive database operations:

```text
Backup / Recovery Plan
        ↓
Migration
        ↓
Verification
        ↓
Application Testing
```

Do not perform destructive production SQL without understanding its impact on existing CRM records.

---

# Troubleshooting

## CRM Records Are Missing

Check:

```text
1. Supabase connection
2. public.leads
3. API response
4. RLS policies
5. Database permissions
6. Backend logs
```

---

## CSV Import Succeeds but Records Do Not Appear

Verify:

```sql
SELECT *
FROM public.leads
ORDER BY created_at DESC;
```

Then verify that the frontend performs a fresh server fetch after import.

---

## Campaign Is Missing

Check:

```sql
SELECT *
FROM public.lead_campaigns
ORDER BY created_at DESC;
```

Also verify the backend is writing to the dedicated production table.

---

## Campaign Recipient Is Missing

Check:

```sql
SELECT *
FROM public.campaign_leads
ORDER BY created_at DESC;
```

Then verify:

```text
campaign_id → lead_campaigns.id
lead_id → leads.id
```

---

## Permission Error

Check:

* RLS status
* RLS policies
* Database grants
* Backend authentication
* Supabase service role configuration

Do not disable security controls as a quick production workaround.

---

# Supabase Configuration Checklist

```text
[ ] Production Supabase project configured
[ ] SUPABASE_URL configured
[ ] SUPABASE_SERVICE_ROLE_KEY configured server-side
[ ] CRM migrations applied
[ ] public.leads exists
[ ] public.lead_campaigns exists
[ ] public.campaign_leads exists
[ ] CRM indexes configured
[ ] RLS enabled
[ ] CRM policies configured
[ ] CRM permissions configured
[ ] Lead persistence verified
[ ] CSV persistence verified
[ ] Campaign persistence verified
[ ] Recipient persistence verified
[ ] Email delivery logging verified
[ ] Sequence persistence verified
[ ] Browser refresh tested
[ ] Logout/login tested
[ ] No local CRM storage dependency
[ ] Production secrets protected
```

---

# Final Architecture

The production ProBitian CRM architecture is:

```text
                         PROBITIAN
                             │
                             ▼
                     Admin Control Center
                             │
                             ▼
                       Backend APIs
                             │
             ┌───────────────┴───────────────┐
             │                               │
             ▼                               ▼
      Lead CRM APIs                    Outreach APIs
             │                               │
             └───────────────┬───────────────┘
                             ▼
                    Supabase PostgreSQL
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
          ▼                  ▼                  ▼
     public.leads    lead_campaigns     campaign_leads
          │                  │                  │
          └──────────────────┴──────────────────┘
                             │
                             ▼
                    Persistent CRM Data
```

Supabase therefore acts as the **authoritative production data layer** for the ProBitian B2B Lead CRM and outreach infrastructure.

```
```
