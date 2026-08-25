````markdown
# Database Architecture

ProBitian uses **Supabase PostgreSQL** as the primary production database and authoritative source of truth.

The database stores application content, administration data, B2B lead CRM information, outreach campaigns, campaign recipients, and automated email sequence data.

---

## Architecture Overview

```text
                    ProBitian Application
                            │
                            ▼
                    Admin Portal / Website
                            │
                            ▼
                    Backend API Layer
                            │
                            ▼
                  Supabase PostgreSQL
                            │
          ┌─────────────────┼─────────────────┐
          │                 │                 │
          ▼                 ▼                 ▼
      CMS Data          Lead CRM        Email Outreach
          │                 │                 │
          │                 ▼                 ▼
          │              leads       lead_campaigns
          │                 │                 │
          │                 │                 ▼
          │                 │          campaign_leads
          │                 │
          │                 ▼
          │             Sequences
          │                 │
          │                 ▼
          │        Sequence Enrollments
          │                 │
          └─────────────────┴─────────────────┐
                                             ▼
                                      SMTP / Email Service
````

---

# Single Source of Truth

Production CRM data is stored in Supabase PostgreSQL.

The following CRM information must not rely on browser or container-local storage:

* Leads
* Lead campaigns
* Campaign recipients
* Email sequence configuration
* Sequence enrollments
* Sequence progress
* Email delivery information

Production CRM persistence does **not** depend on:

* `localStorage`
* `sessionStorage`
* React state
* Local JSON files
* Container filesystem

If a production database operation fails, the application should return an appropriate error rather than silently storing the data locally.

---

# Core CRM Tables

The primary B2B CRM architecture consists of:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

These tables provide the foundation for lead management and one-time outreach campaigns.

---

# 1. `public.leads`

The `leads` table stores individual B2B prospects.

### Main Fields

| Field              | Type        | Description                    |
| ------------------ | ----------- | ------------------------------ |
| `id`               | UUID        | Unique lead identifier         |
| `company_name`     | TEXT        | Company or organization name   |
| `industry`         | TEXT        | Industry of the lead           |
| `location`         | TEXT        | Business location              |
| `contact_person`   | TEXT        | Primary contact                |
| `email`            | TEXT        | Contact email                  |
| `phone`            | TEXT        | Contact phone                  |
| `linkedin`         | TEXT        | LinkedIn profile               |
| `powerbi_use_case` | TEXT        | Potential Power BI requirement |
| `lead_priority`    | TEXT        | High / Medium / Low            |
| `status`           | TEXT        | Current CRM status             |
| `follow_up_date`   | DATE        | Planned follow-up              |
| `notes`            | TEXT        | Internal notes                 |
| `created_at`       | TIMESTAMPTZ | Creation timestamp             |
| `updated_at`       | TIMESTAMPTZ | Last update timestamp          |

---

# Lead Status

Lead status represents the current state of the prospect.

Supported statuses include:

```text
Not Contacted
Contacted
Opened
Replied
Interested
Demo Requested
Proposal Sent
Converted
Not Interested
Bounced
Do Not Contact
```

The status is also used by the outreach and sequence systems to determine whether further communication should occur.

---

# Lead Priority

Each lead can be assigned one of three priorities:

```text
High
Medium
Low
```

Priority can be used when filtering leads for outreach campaigns and sequences.

---

# 2. `public.lead_campaigns`

The `lead_campaigns` table stores B2B outreach campaigns.

A campaign represents a specific email outreach activity and contains the email content and delivery statistics.

### Main Fields

| Field              | Type        | Description                |
| ------------------ | ----------- | -------------------------- |
| `id`               | UUID        | Unique campaign identifier |
| `name`             | TEXT        | Campaign name              |
| `campaign_type`    | TEXT        | Campaign type              |
| `subject`          | TEXT        | Email subject              |
| `preheader`        | TEXT        | Email preheader            |
| `html_content`     | TEXT        | Email HTML content         |
| `status`           | TEXT        | Campaign state             |
| `total_recipients` | INTEGER     | Total recipients           |
| `successful_count` | INTEGER     | Successfully sent emails   |
| `failed_count`     | INTEGER     | Failed deliveries          |
| `sent_at`          | TIMESTAMPTZ | Campaign send timestamp    |
| `created_at`       | TIMESTAMPTZ | Creation timestamp         |
| `updated_at`       | TIMESTAMPTZ | Last update timestamp      |

---

# Campaign Status

Campaigns can move through the following states:

```text
draft
sending
sent
partially_sent
failed
```

Typical lifecycle:

```text
draft
  ↓
sending
  ↓
sent
```

If some recipients fail:

```text
sending
  ↓
partially_sent
```

---

# 3. `public.campaign_leads`

The `campaign_leads` table records the relationship between a campaign and its recipients.

It also stores delivery information.

### Main Fields

| Field                 | Type        | Description               |
| --------------------- | ----------- | ------------------------- |
| `id`                  | UUID        | Recipient record ID       |
| `campaign_id`         | UUID        | Related campaign          |
| `lead_id`             | UUID        | Related lead              |
| `lead_email`          | TEXT        | Recipient email           |
| `lead_company`        | TEXT        | Recipient company         |
| `status`              | TEXT        | Delivery status           |
| `provider_message_id` | TEXT        | SMTP/provider message ID  |
| `error_message`       | TEXT        | Delivery error            |
| `sent_at`             | TIMESTAMPTZ | Delivery timestamp        |
| `created_at`          | TIMESTAMPTZ | Record creation timestamp |

---

# Campaign Relationships

The campaign architecture follows:

```text
leads
  │
  │
  ├───────────────┐
  │               │
  ▼               ▼
Lead A          Lead B
  │               │
  └───────┬───────┘
          │
          ▼
   campaign_leads
          │
          ▼
  lead_campaigns
```

A lead can participate in multiple campaigns.

A campaign can contain multiple leads.

Therefore, `campaign_leads` acts as the relationship and delivery-tracking layer.

---

# Foreign Key Relationships

### Campaign → Recipient

```text
campaign_leads.campaign_id
        ↓
lead_campaigns.id
```

If a campaign is deleted, its related recipient records can be removed through the configured cascade relationship.

---

### Lead → Recipient

```text
campaign_leads.lead_id
        ↓
leads.id
```

The relationship allows the application to identify which CRM lead received a particular campaign.

---

# Email Sequence Architecture

The automated email sequence system extends the CRM architecture.

The sequence system stores:

* Sequence definitions
* Sequence steps
* Lead enrollments
* Current progress
* Scheduled next step
* Delivery history
* Sequence state

The exact sequence tables depend on the current production schema and migration version.

Conceptually:

```text
Lead
 │
 ▼
Sequence Enrollment
 │
 ▼
Email Sequence
 │
 ├── Step 1
 ├── Step 2
 ├── Step 3
 └── Step 4
```

---

# Sequence Workflow

```text
Lead CRM
   │
   │ Select leads
   ▼
Sequence Enrollment
   │
   ▼
Active Sequence
   │
   ▼
Sequence Worker
   │
   ├── Check due step
   │
   ├── Personalize email
   │
   ├── Send through SMTP
   │
   ├── Record result
   │
   └── Schedule next step
```

---

# Sequence Worker

The automated sequence worker evaluates active enrollments approximately every:

```text
60 seconds
```

The worker checks whether an email step is due.

```text
Active Enrollment
       ↓
Check Schedule
       ↓
Step Due?
   ┌───┴───┐
   │       │
  YES      NO
   │       │
   ▼       ▼
 Send    Wait
 Email
   │
   ▼
Record Result
   │
   ▼
Schedule Next Step
```

The system also provides a manual:

```text
Process Due Steps Now
```

operation for controlled processing and testing.

---

# Sequence Stop Logic

Sequence processing is integrated with CRM lead status.

Sequences automatically stop when a lead reaches a terminal status such as:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

Example:

```text
Active Sequence
      ↓
Lead replies
      ↓
CRM Status = Replied
      ↓
Sequence stopped
```

This prevents unnecessary follow-up emails.

---

# CMS and Application Data

In addition to the B2B CRM tables, ProBitian uses database-backed application data for other administrative modules.

These include areas such as:

* Website content
* Projects
* Blogs
* Courses
* Videos
* Media
* Subscribers
* Newsletter campaigns
* Application settings
* Administrative configuration

The CRM architecture remains logically separated from the existing subscriber/newsletter system.

---

# Subscriber vs B2B Lead Data

The B2B CRM and newsletter subscriber systems serve different purposes.

### Newsletter Subscribers

Used for:

```text
Website subscriptions
Newsletter communication
Subscriber campaigns
```

### B2B Leads

Used for:

```text
Business prospecting
Power BI outreach
Lead management
B2B campaigns
Automated email sequences
```

They should not be mixed automatically.

---

# Data Flow

## Lead Creation

```text
Admin Portal
     ↓
POST /api/admin/leads
     ↓
Supabase PostgreSQL
     ↓
public.leads
     ↓
GET /api/admin/leads
     ↓
Lead CRM
```

---

# CSV Import

```text
CSV File
   ↓
Frontend CSV Parser
   ↓
POST /api/admin/leads/import
   ↓
Validation
   ↓
Duplicate Detection
   ↓
Supabase
   ↓
public.leads
   ↓
GET /api/admin/leads
   ↓
Lead CRM
```

Imported records are persisted in the database and should remain available after browser refresh or administrator re-login.

---

# Campaign Creation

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

# Campaign Sending

```text
Campaign
   ↓
Select Recipients
   ↓
campaign_leads
   ↓
Recipient Validation
   ↓
Safety Checks
   ↓
SMTP
   ↓
Delivery Result
   ↓
campaign_leads
```

---

# Email Sequence Enrollment

```text
Lead CRM
   ↓
Select Leads
   ↓
Start Email Sequence
   ↓
Enrollment Validation
   ↓
Sequence Enrollment
   ↓
Supabase
```

Only explicitly selected leads should be enrolled.

---

# Personalization

Email templates can use lead variables such as:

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

Before delivery:

```text
Template
   ↓
Lead Data
   ↓
Variable Interpolation
   ↓
Personalized Email
   ↓
SMTP
```

---

# Data Integrity

The CRM architecture uses database relationships to maintain data integrity.

Important relationships include:

```text
campaign_leads.campaign_id
        ↓
lead_campaigns.id
```

and:

```text
campaign_leads.lead_id
        ↓
leads.id
```

Orphaned campaign relationships should not exist.

---

# Performance Indexes

Important indexes are maintained for frequently queried fields.

Examples include:

```text
idx_leads_email
idx_leads_status
idx_lead_campaigns_status
idx_campaign_leads_campaign_id
idx_campaign_leads_lead_id
```

These indexes improve filtering, campaign lookup, recipient lookup, and CRM operations.

---

# Row Level Security

CRM tables use PostgreSQL Row Level Security (RLS).

RLS is enabled on:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Access policies are configured for authenticated users and the service role according to the application's backend architecture.

The backend administrative routes also enforce administrator authentication.

---

# Backend Security

Administrative CRM endpoints require authenticated administrator access.

Examples:

```text
/api/admin/leads
/api/admin/leads/import
/api/admin/lead-campaigns
/api/admin/lead-campaigns/:id/send
```

Sensitive credentials such as SMTP credentials and Supabase server credentials must remain server-side.

They must never be exposed through the frontend application.

---

# Production Persistence Rules

The production environment must always treat Supabase PostgreSQL as the authoritative database.

The following must not be used as permanent production CRM storage:

```text
localStorage
sessionStorage
React state
Local JSON
Container filesystem
```

Temporary UI state is allowed for rendering and interaction, but permanent data must be written to Supabase.

---

# Error Handling

If Supabase is unavailable or a database operation fails:

```text
Application
    ↓
Database Error
    ↓
Return Error Response
    ↓
Show Error to Administrator
```

The application must not silently save the record locally and pretend that the database operation succeeded.

This prevents data divergence between users and environments.

---

# Backup and Migration

Database schema changes are managed through Supabase migrations.

Important CRM migrations include:

```text
0009_add_lead_outreach_tables.sql
0010_grant_crm_table_permissions.sql
```

Migrations should be applied carefully in production and should not recreate or destroy existing CRM data.

---

# Data Migration Principles

When migrating legacy CRM records:

1. Inspect existing data.
2. Preserve existing records.
3. Preserve IDs where possible.
4. Preserve relationships.
5. Do not overwrite existing dedicated-table records.
6. Validate migrated records.
7. Verify row counts.
8. Verify foreign-key relationships.

Migration should be idempotent wherever possible.

---

# Database Verification

The following query can be used to verify CRM table counts:

```sql
SELECT
    (SELECT COUNT(*) FROM public.leads) AS leads_count,
    (SELECT COUNT(*) FROM public.lead_campaigns) AS campaigns_count,
    (SELECT COUNT(*) FROM public.campaign_leads) AS campaign_leads_count;
```

---

# Campaign Relationship Verification

Verify that every campaign recipient references an existing campaign:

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

---

# Lead Relationship Verification

Verify that every non-null lead relationship references an existing lead:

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

# Example Production Architecture

```text
                         PROBITIAN
                            │
             ┌──────────────┴──────────────┐
             │                             │
          Website                     Admin Portal
             │                             │
             │                             │
             └──────────────┬──────────────┘
                            │
                       Backend API
                            │
                            ▼
                 Supabase PostgreSQL
                            │
       ┌────────────────────┼────────────────────┐
       │                    │                    │
       ▼                    ▼                    ▼
    CMS Data             B2B CRM             Outreach
                            │                    │
                            ▼                    ▼
                         leads            lead_campaigns
                            │                    │
                            └─────────┬──────────┘
                                      ▼
                               campaign_leads
                                      │
                                      ▼
                               Email Sequences
                                      │
                                      ▼
                               Sequence Worker
                                      │
                                      ▼
                                  SMTP Email
```

---

# Database Design Principles

The ProBitian database architecture follows these principles:

### Single Source of Truth

Supabase PostgreSQL is authoritative for production CRM data.

### Separation of Concerns

CRM, newsletter subscribers, campaigns, and application content remain logically separated.

### Referential Integrity

Foreign-key relationships maintain valid campaign and lead relationships.

### Secure Access

RLS and backend authentication protect administrative database operations.

### Durable Persistence

Production CRM records survive browser refreshes, logout/login, application restarts, and deployments.

### Controlled Automation

Automated email sequences operate only on explicitly enrolled leads and respect lead status safeguards.

### Auditability

Campaign recipient records and delivery results provide a persistent history of outreach activity.

---

# Summary

The ProBitian production database architecture can be summarized as:

```text
Supabase PostgreSQL
        │
        ├── Application / CMS Data
        │
        ├── Subscribers
        │
        ├── Newsletter Campaigns
        │
        ├── B2B Leads
        │
        ├── Lead Outreach Campaigns
        │
        ├── Campaign Recipient Logs
        │
        └── Automated Email Sequences
                    │
                    └── SMTP Delivery
```

The **B2B Lead CRM, Lead Outreach Campaigns, and Automated Email Sequences** are designed around Supabase PostgreSQL as the production source of truth, providing persistent storage, controlled outreach, relationship integrity, and automated follow-up capabilities.

```
```
