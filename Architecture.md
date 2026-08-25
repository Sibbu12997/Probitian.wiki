# ProBitian Architecture

ProBitian is a full-stack Business Intelligence and Data Analytics platform with a public-facing website, authenticated Admin Control Center, backend APIs, Supabase PostgreSQL persistence, Supabase Storage, and SMTP-based email infrastructure.

---

## High-Level Architecture

```text
                         ┌──────────────────────┐
                         │   ProBitian Website  │
                         │  probitian.ai.studio │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Frontend / React   │
                         │     Web Application  │
                         └──────────┬───────────┘
                                    │
                         HTTP / REST API
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │     Backend API      │
                         │   Node.js / Express  │
                         └───────┬───────┬──────┘
                                 │       │
                    ┌────────────┘       └─────────────┐
                    ▼                                  ▼
          ┌──────────────────┐                ┌─────────────────┐
          │ Supabase         │                │ Gmail SMTP      │
          │ PostgreSQL       │                │ Email Delivery  │
          └────────┬─────────┘                └─────────────────┘
                   │
          ┌────────┴─────────┐
          │                  │
          ▼                  ▼
 ┌─────────────────┐  ┌─────────────────┐
 │ Application     │  │ B2B CRM &       │
 │ Data            │  │ Outreach Data   │
 └─────────────────┘  └─────────────────┘
                   │
                   ▼
          ┌─────────────────┐
          │ Supabase        │
          │ Storage         │
          └─────────────────┘
````

---

# 1. Frontend Layer

The frontend provides both the public ProBitian website and the authenticated Admin Control Center.

## Public Website

The public website provides:

* Landing pages
* Learning resources
* Courses
* Projects
* Blog
* YouTube content
* About information
* Contact and consultation
* Business Intelligence services

Production website:

[https://probitian.ai.studio/](https://probitian.ai.studio/)

---

# 2. Admin Control Center

The Admin Control Center is the internal administration interface.

It provides management capabilities for:

* Website content
* Projects
* Blog
* Courses
* Videos
* Media
* Contact messages
* Subscribers
* Newsletter campaigns
* B2B leads
* Lead campaigns
* Email sequences
* Website settings
* SEO
* Backup and maintenance

The Admin Portal communicates with protected backend APIs.

---

# 3. Backend Layer

The backend provides the application API and server-side business logic.

Responsibilities include:

* Authentication
* Authorization
* CRUD operations
* Database access
* Lead management
* Campaign management
* Sequence processing
* Email dispatch
* Validation
* Rate limiting
* Error handling
* Production security

Sensitive credentials are handled only on the server.

---

# 4. API Architecture

The frontend communicates with the backend through HTTP API endpoints.

Examples include:

```text
/api/admin/leads
/api/admin/leads/import
/api/admin/leads/:id/status
/api/admin/lead-campaigns
/api/admin/lead-campaigns/:id/send
```

Lead sequence functionality uses dedicated backend operations for:

* Sequence creation
* Sequence management
* Lead enrollment
* Due-step processing
* Sequence stopping
* Test email dispatch

All administrative endpoints require appropriate authentication.

---

# 5. Supabase PostgreSQL

Supabase PostgreSQL is the production database and authoritative source of truth.

Application data is persisted in PostgreSQL instead of relying on browser or container-local storage.

## CRM Tables

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

## Relationship

```text
                    ┌─────────────────────┐
                    │   lead_campaigns    │
                    │                     │
                    │ id                  │
                    │ name                │
                    │ subject             │
                    │ status              │
                    └──────────┬──────────┘
                               │
                         campaign_id
                               │
                               ▼
                    ┌─────────────────────┐
                    │   campaign_leads    │
                    │                     │
                    │ campaign_id         │
                    │ lead_id             │
                    │ lead_email          │
                    │ status              │
                    │ sent_at             │
                    └──────────┬──────────┘
                               │
                            lead_id
                               │
                               ▼
                    ┌─────────────────────┐
                    │       leads         │
                    │                     │
                    │ id                  │
                    │ company_name        │
                    │ contact_person      │
                    │ email               │
                    │ industry            │
                    │ location             │
                    │ powerbi_use_case    │
                    └─────────────────────┘
```

---

# 6. Single Source of Truth

Production CRM data follows this architecture:

```text
Admin Portal
      ↓
Backend API
      ↓
Supabase PostgreSQL
      ↓
Production CRM Data
```

The production CRM must not use the following as permanent storage:

* `localStorage`
* `sessionStorage`
* Local JSON files
* React state
* Container filesystem

If a production database operation fails, the application should return an error rather than silently storing CRM data somewhere else.

---

# 7. Supabase Storage

Supabase Storage is used for persistent media assets.

Examples include:

* Website images
* Logos
* Media library files
* Uploaded assets

Storage allows media to remain available independently of the application server.

---

# 8. Email Infrastructure

ProBitian uses server-side SMTP infrastructure for email delivery.

The email layer supports:

* Newsletter emails
* Test emails
* B2B outreach campaigns
* Automated sequence emails
* Delivery tracking
* Provider message IDs
* Rate limiting
* Duplicate-send protection

Email credentials must never be exposed to the browser.

---

# 9. B2B Outreach Architecture

The B2B outreach system consists of three major components:

```text
┌─────────────────────┐
│      Lead CRM       │
│                     │
│ Lead Management     │
│ CSV Import          │
│ Lead Selection      │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│ Outreach Campaigns  │
│                     │
│ Templates           │
│ Personalization     │
│ Test Emails         │
│ Campaign Sending    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Email Sequences   │
│                     │
│ Multi-step Emails   │
│ Scheduling          │
│ Follow-ups          │
│ Automatic Stop      │
└─────────────────────┘
```

---

# 10. Lead Sequence Worker

The automated sequence worker periodically checks the database for due sequence steps.

```text
Sequence Worker
      ↓
Find Active Enrollments
      ↓
Check Next Scheduled Step
      ↓
Check Lead Status
      ↓
Is Email Due?
      │
      ├── No → Wait
      │
      └── Yes
            ↓
      Personalize Email
            ↓
        SMTP Send
            ↓
      Record Delivery
            ↓
      Schedule Next Step
```

The worker operates approximately every 60 seconds.

Administrators can also manually trigger due-step processing from the Admin Portal.

---

# 11. Sequence Safety

Automated sequences stop when a lead reaches a terminal status.

Examples include:

* Replied
* Interested
* Demo Requested
* Converted
* Not Interested
* Bounced
* Do Not Contact

This prevents unnecessary automated follow-ups.

---

# 12. Authentication & Security

Administrative functionality is protected through server-side authentication and authorization.

Security principles include:

* Authenticated admin endpoints
* Server-side credential handling
* Supabase Row Level Security
* Input validation
* Email rate limiting
* Duplicate-send protection
* Controlled recipient selection
* Production error handling

---

# 13. Data Flow — Lead Creation

```text
Admin Portal
      ↓
Create Lead
      ↓
POST /api/admin/leads
      ↓
Backend Validation
      ↓
Supabase PostgreSQL
      ↓
public.leads
      ↓
GET /api/admin/leads
      ↓
Lead CRM UI
```

---

# 14. Data Flow — CSV Import

```text
CSV File
   ↓
Admin Portal
   ↓
CSV Parser
   ↓
Header / Field Validation
   ↓
Duplicate Detection
   ↓
POST /api/admin/leads/import
   ↓
Supabase PostgreSQL
   ↓
public.leads
   ↓
Re-fetch Leads
   ↓
Lead CRM
```

Imported records are persisted in Supabase and remain available after browser refresh or login/logout.

---

# 15. Data Flow — Outreach Campaign

```text
Lead CRM
    ↓
Select Leads
    ↓
Create Campaign
    ↓
Campaign Template
    ↓
Variable Interpolation
    ↓
Preview / Test
    ↓
Recipient Validation
    ↓
SMTP
    ↓
campaign_leads
    ↓
Delivery Tracking
```

---

# 16. Data Flow — Automated Sequence

```text
Selected Leads
      ↓
Sequence Enrollment
      ↓
Supabase
      ↓
Scheduled Step
      ↓
Sequence Worker
      ↓
Lead Status Check
      ↓
Personalization
      ↓
SMTP
      ↓
Delivery Result
      ↓
Next Scheduled Step
```

---

# 17. Production Environment

Production architecture is designed around persistent cloud services.

```text
Production Application
        │
        ├── Frontend
        │
        ├── Backend API
        │
        ├── Supabase PostgreSQL
        │
        ├── Supabase Storage
        │
        └── Gmail SMTP
```

Application containers are treated as ephemeral.

Persistent business data therefore belongs in Supabase rather than the application filesystem.

---

# 18. Core Architecture Principle

The central production architecture is:

```text
                  PROBITIAN
                      │
             ┌────────┴────────┐
             │                 │
         Frontend           Admin Portal
             │                 │
             └────────┬────────┘
                      │
                  Backend API
                      │
              ┌───────┴────────┐
              │                │
          PostgreSQL         SMTP
              │                │
          Supabase          Gmail
              │
       Single Source
         of Truth
```

This architecture keeps application data persistent, separates frontend and backend responsibilities, protects sensitive credentials, and provides a scalable foundation for the ProBitian B2B CRM and automated outreach system.

```