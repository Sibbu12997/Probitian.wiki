````markdown
# Database Migrations

ProBitian uses database migrations to manage PostgreSQL schema changes in a controlled and repeatable manner.

All production database changes should be applied through versioned migration files rather than manually modifying application tables.

---

## Migration Overview

The database migration system is used for:

- Creating new database tables
- Adding or modifying columns
- Creating indexes
- Configuring Row Level Security (RLS)
- Granting database permissions
- Updating database structures required by new application features
- Safely migrating existing data

The migration files are maintained inside:

```text
supabase/migrations/
````

---

# Migration Directory

The migration directory follows a sequential naming convention:

```text
supabase/
└── migrations/
    ├── 0001_*.sql
    ├── 0002_*.sql
    ├── ...
    ├── 0009_add_lead_outreach_tables.sql
    └── 0010_grant_crm_table_permissions.sql
```

Migration numbers provide an ordered history of database changes.

---

# Current CRM Migrations

The B2B Lead CRM introduced dedicated database migrations for production persistence.

## Migration 0009

```text
0009_add_lead_outreach_tables.sql
```

This migration introduces the core B2B outreach database structure.

Main tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

---

# `public.leads`

The `leads` table stores B2B prospect information.

The migration creates fields for:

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

The table uses UUID-based identifiers.

---

# `public.lead_campaigns`

The `lead_campaigns` table stores B2B outreach campaigns.

Main fields include:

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

Campaign status values include:

```text
draft
sending
sent
partially_sent
failed
```

---

# `public.campaign_leads`

The `campaign_leads` table stores campaign recipient relationships and delivery information.

Main fields include:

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

This table connects leads with campaigns.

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

---

# Foreign Keys

The migration establishes database relationships between campaigns, recipients, and leads.

### Campaign Relationship

```text
campaign_leads.campaign_id
        ↓
lead_campaigns.id
```

### Lead Relationship

```text
campaign_leads.lead_id
        ↓
leads.id
```

These relationships help maintain referential integrity.

---

# Indexes

The CRM migration creates indexes for commonly queried fields.

Examples include:

```text
idx_leads_email
idx_leads_status
idx_lead_campaigns_status
idx_campaign_leads_campaign_id
idx_campaign_leads_lead_id
```

These indexes improve common CRM operations such as:

* Lead searching
* Status filtering
* Campaign filtering
* Campaign recipient lookup
* Lead campaign history lookup

---

# Row Level Security

The CRM tables use PostgreSQL Row Level Security.

RLS is enabled for:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The migration configures policies for authenticated users and the service role according to the application's access model.

---

# Migration 0010

```text
0010_grant_crm_table_permissions.sql
```

This migration handles the required database permissions for the CRM tables.

The purpose is to ensure that the application backend can correctly access the dedicated CRM tables after their creation.

The migration works together with the RLS configuration established for the CRM architecture.

---

# Migration Safety

Production migrations must follow these principles:

1. Never delete existing CRM data unnecessarily.
2. Never recreate an existing production table without a migration requirement.
3. Use `IF NOT EXISTS` where appropriate.
4. Preserve existing IDs when migrating records.
5. Preserve relationships between records.
6. Make migrations as idempotent as possible.
7. Verify the database after applying migrations.
8. Test application functionality after schema changes.

---

# Existing Data Migration

When moving CRM data from an older storage mechanism to dedicated tables, existing records must be preserved.

The migration process should follow:

```text
Existing CRM Data
       ↓
Inspect Existing Records
       ↓
Validate Data
       ↓
Preserve IDs
       ↓
Insert Into Dedicated Tables
       ↓
Preserve Relationships
       ↓
Verify Row Counts
       ↓
Verify Foreign Keys
```

Existing records should not be overwritten when an equivalent dedicated-table record already exists.

---

# Production Database Architecture

After the CRM migrations are applied, production uses the dedicated tables as the primary source of truth:

```text
Supabase PostgreSQL
        │
        ├── public.leads
        │
        ├── public.lead_campaigns
        │
        └── public.campaign_leads
```

The application backend communicates directly with these tables for CRM operations.

---

# CRM Data Flow After Migration

## Lead Creation

```text
Admin Portal
     ↓
POST /api/admin/leads
     ↓
Supabase
     ↓
public.leads
```

---

## CSV Import

```text
CSV
 ↓
CSV Parser
 ↓
POST /api/admin/leads/import
 ↓
Validation
 ↓
Supabase
 ↓
public.leads
```

---

## Campaign Creation

```text
Admin Portal
     ↓
Create Campaign
     ↓
POST /api/admin/lead-campaigns
     ↓
public.lead_campaigns
```

---

## Campaign Recipients

```text
Selected Leads
      ↓
Campaign Enrollment
      ↓
public.campaign_leads
```

---

# Sequence Database Changes

The automated Email Sequences feature introduces additional persistence requirements for:

* Sequence definitions
* Sequence steps
* Lead enrollments
* Scheduling information
* Sequence progress
* Delivery history

Sequence-related schema changes should also be managed through versioned Supabase migration files.

The exact sequence migration names and table definitions should be treated as the source of truth in the repository's current `supabase/migrations/` directory.

---

# Applying Migrations

Before applying migrations to production:

1. Confirm the target Supabase project.
2. Verify the current migration state.
3. Review the migration SQL.
4. Confirm that existing production data will not be unintentionally deleted.
5. Apply migrations in order.
6. Check for SQL errors.
7. Verify the resulting tables and permissions.
8. Run application-level tests.

---

# Production Verification

After CRM migrations are applied, verify the main tables:

```sql
SELECT
    (SELECT COUNT(*) FROM public.leads) AS leads_count,
    (SELECT COUNT(*) FROM public.lead_campaigns) AS campaigns_count,
    (SELECT COUNT(*) FROM public.campaign_leads) AS campaign_leads_count;
```

---

# Verify Lead Table

```sql
SELECT *
FROM public.leads
ORDER BY created_at DESC;
```

---

# Verify Campaign Table

```sql
SELECT *
FROM public.lead_campaigns
ORDER BY created_at DESC;
```

---

# Verify Campaign Recipients

```sql
SELECT *
FROM public.campaign_leads
ORDER BY created_at DESC;
```

---

# Foreign Key Verification

Verify that every campaign recipient references a valid campaign:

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

Verify that every non-null recipient lead reference points to an existing lead:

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

# Verify CRM Permissions

After migration, verify that the application can perform the required operations:

```text
CREATE
READ
UPDATE
DELETE
IMPORT
CAMPAIGN CREATION
RECIPIENT CREATION
EMAIL DELIVERY LOGGING
```

Any permission or RLS failure should be resolved before the feature is considered production-ready.

---

# Migration and Application Compatibility

Database migrations and application code must remain compatible.

When adding a new database field:

```text
Migration
   ↓
Database Column
   ↓
Backend Type / API
   ↓
Frontend Model
   ↓
Admin UI
```

A schema change should not be considered complete until all required application layers support it.

---

# Rollback Considerations

Before applying a significant production migration:

* Review the SQL carefully.
* Take an appropriate database backup.
* Identify affected tables.
* Identify dependent application features.
* Prepare a rollback or recovery strategy where practical.

Do not blindly reverse migrations that contain destructive operations.

---

# Migration Checklist

Use this checklist before applying a production migration:

```text
[ ] Migration file reviewed
[ ] Correct Supabase project confirmed
[ ] Existing data checked
[ ] No unintended DROP/TRUNCATE operations
[ ] Foreign keys reviewed
[ ] Indexes reviewed
[ ] RLS policies reviewed
[ ] Permissions reviewed
[ ] Application compatibility checked
[ ] Backup/recovery plan confirmed
[ ] Migration applied successfully
[ ] Table structure verified
[ ] Row counts verified
[ ] Foreign-key integrity verified
[ ] Application tested
```

---

# CRM Production Migration Checklist

For CRM-related migrations specifically:

```text
[ ] public.leads exists
[ ] public.lead_campaigns exists
[ ] public.campaign_leads exists
[ ] CRM indexes exist
[ ] RLS enabled
[ ] Required policies exist
[ ] Required permissions exist
[ ] Lead creation works
[ ] Lead update works
[ ] Lead deletion works
[ ] CSV import works
[ ] Campaign creation works
[ ] Campaign recipient creation works
[ ] Email delivery logging works
[ ] Sequence persistence works
[ ] Sequence enrollment works
[ ] Sequence worker can read due records
```

---

# Important Production Rule

The production database is the authoritative source of truth for CRM data.

Application deployments must never depend on the local container filesystem for permanent CRM storage.

The correct architecture is:

```text
Admin Portal
     ↓
Backend API
     ↓
Supabase PostgreSQL
     ↓
Persistent CRM Data
```

not:

```text
Admin Portal
     ↓
Local Browser / Local JSON
     ↓
Temporary Data
```

---

# Migration Summary

The ProBitian migration architecture provides a controlled way to evolve the production database while protecting existing data.

The current B2B CRM foundation is based on:

```text
0009_add_lead_outreach_tables.sql
        ↓
CRM Tables
        ↓
0010_grant_crm_table_permissions.sql
        ↓
CRM Permissions
        ↓
Production Supabase
```

Together with the sequence-related migrations present in the repository, these migrations support the production B2B Lead CRM, outreach campaigns, and automated email sequence architecture.

```
```
