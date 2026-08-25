````markdown
# Project Structure

## Overview

ProBitian follows a modular full-stack project structure that separates the public website, Admin Portal, backend APIs, database migrations, documentation, and reusable application components.

The structure is designed to keep business logic, UI components, database operations, and documentation organized and maintainable.

---

## Root Directory

```text
Probitian/
│
├── src/
├── public/
├── server/
├── supabase/
├── docs/
├── data/
├── scripts/
├── tests/
│
├── README.md
├── package.json
├── tsconfig.json
├── vite.config.ts
├── .env
└── .gitignore
````

---

# 1. `src/`

The `src` directory contains the main frontend application.

```text
src/
│
├── components/
├── pages/
├── services/
├── hooks/
├── utils/
├── types.ts
├── App.tsx
└── main.tsx
```

The frontend is responsible for:

* Public website
* Admin Portal
* UI components
* Forms
* CRM interface
* Campaign interface
* Email sequence interface
* API communication
* Client-side validation

---

# 2. `src/components/`

Contains reusable React components used throughout the application.

Examples include:

```text
src/components/
│
├── AdminPortal.tsx
├── DashboardOverview.tsx
├── LeadsManager.tsx
├── LeadCampaignsManager.tsx
├── LeadSequencesManager.tsx
├── CampaignsManager.tsx
└── ...
```

### Lead CRM Components

`LeadsManager.tsx`

Responsible for:

* Lead listing
* Lead search
* Lead filtering
* Lead creation
* Lead editing
* Lead deletion
* CSV import
* Lead selection
* Sequence enrollment

### Campaign Components

`LeadCampaignsManager.tsx`

Responsible for:

* Campaign creation
* Campaign templates
* Lead targeting
* Personalization
* Campaign preview
* Test email
* Campaign dispatch
* Campaign history

### Sequence Components

`LeadSequencesManager.tsx`

Responsible for:

* Creating sequences
* Editing sequences
* Managing sequence steps
* Configuring delays
* Selecting leads
* Enrollment
* Sequence monitoring
* Manual sequence stopping
* Processing due steps

---

# 3. `src/pages/`

Contains page-level components and application views.

```text
src/pages/
│
├── Home
├── Projects
├── Blog
├── Courses
├── Videos
├── Contact
└── ...
```

Public pages are separated from administrative functionality.

---

# 4. `src/services/`

Contains frontend service modules responsible for communicating with backend APIs and external application services.

Typical responsibilities include:

```text
API communication
Email-related service integration
Authentication
Data fetching
CRM operations
Campaign operations
Sequence operations
```

The frontend service layer keeps API communication separate from UI components.

---

# 5. `src/hooks/`

Contains reusable React hooks.

These hooks are used for:

* Data fetching
* Authentication state
* UI state
* Form state
* Application-specific reusable logic

---

# 6. `src/utils/`

Contains reusable utility functions.

Examples include:

```text
CSV parsing
Validation
Formatting
Variable interpolation
Date handling
Data transformation
Preview sanitization
```

The lead outreach system uses utility functions for dynamic email variable replacement and CSV processing.

---

# 7. `src/types.ts`

Contains shared TypeScript type definitions.

CRM-related types include structures for:

```text
Lead
LeadStatus
LeadPriority
LeadCampaign
CampaignLead
EmailSequence
SequenceStep
SequenceEnrollment
```

Using shared types helps keep frontend and backend data structures consistent.

---

# 8. `server/`

The backend server contains API routes, authentication, database access, email services, and background processing.

```text
server/
│
├── server.ts
├── emailService.ts
├── campaignEmailService.ts
└── ...
```

---

# 9. `server.ts`

The main backend application entry point.

It handles:

* API routes
* Authentication
* Authorization
* Supabase operations
* Lead CRUD
* CSV imports
* Campaign operations
* Sequence operations
* Admin APIs
* Validation
* Rate limiting
* Error handling

Important CRM endpoints include:

```text
GET    /api/admin/leads

POST   /api/admin/leads

PATCH  /api/admin/leads/:id/status

DELETE /api/admin/leads/:id

POST   /api/admin/leads/import

GET    /api/admin/lead-campaigns

POST   /api/admin/lead-campaigns

POST   /api/admin/lead-campaigns/:id/send
```

---

# 10. `emailService.ts`

Responsible for server-side email delivery.

The service manages:

* SMTP transport
* Authentication
* Email sending
* Delivery errors
* Email configuration

Sensitive SMTP credentials remain server-side.

---

# 11. `campaignEmailService.ts`

Contains email-specific functionality for B2B outreach.

Responsibilities include:

* Lead variable interpolation
* Email template rendering
* Personalized email generation
* Campaign email preparation
* Sequence email preparation
* Test email generation

Supported variables include:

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

---

# 12. `supabase/`

Contains Supabase database configuration and migrations.

```text
supabase/
│
└── migrations/
    ├── 0001_*.sql
    ├── 0002_*.sql
    ├── ...
    ├── 0009_add_lead_outreach_tables.sql
    └── 0010_grant_crm_table_permissions.sql
```

Database migrations are version-controlled and provide reproducible database changes.

---

# 13. CRM Database Tables

The B2B CRM primarily uses the following production tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Sequence-related data is also persisted in Supabase.

The database acts as the production **Single Source of Truth**.

---

# 14. `docs/`

Contains technical documentation and operational guides.

```text
docs/
│
├── README.md
├── DATABASE_ARCHITECTURE.md
├── DATABASE_MIGRATIONS.md
├── LEAD_OUTREACH_AND_SEQUENCES_WORKFLOW.md
├── PROBITIAN_ADMIN_CONTROL_CENTER_USER_GUIDE.md
├── PRODUCTION_RELEASE_CHECKLIST.md
└── TROUBLESHOOTING.md
```

### `DATABASE_ARCHITECTURE.md`

Documents:

* Database structure
* Tables
* Relationships
* Supabase architecture
* Persistence model

### `DATABASE_MIGRATIONS.md`

Documents:

* Migration history
* Migration purpose
* Database changes
* Production migration requirements

### `LEAD_OUTREACH_AND_SEQUENCES_WORKFLOW.md`

Documents:

* Lead CRM
* CSV imports
* Campaigns
* Email personalization
* Sequences
* Sequence worker
* Lead lifecycle
* Stop conditions

### `PROBITIAN_ADMIN_CONTROL_CENTER_USER_GUIDE.md`

Provides non-technical instructions for administrators.

### `PRODUCTION_RELEASE_CHECKLIST.md`

Contains production deployment verification steps.

### `TROUBLESHOOTING.md`

Contains common problems and their solutions.

---

# 15. `public/`

Contains static assets served by the frontend.

```text
public/
│
├── images/
├── icons/
├── fonts/
└── ...
```

These assets can include:

* Logos
* Icons
* Images
* Static media
* Public resources

---

# 16. `data/`

Contains application data used by development or non-production workflows where applicable.

Production CRM persistence does **not** depend on local JSON storage.

Production CRM data is stored in Supabase.

---

# 17. `scripts/`

Contains utility and development scripts.

Possible responsibilities include:

```text
Database utilities
Build utilities
Migration helpers
Development automation
Testing utilities
Data processing
```

---

# 18. `tests/`

Contains automated tests and verification logic.

Testing areas include:

```text
API tests
CRM validation
CSV import
Campaign logic
Sequence logic
Authentication
Data integrity
Email safety
```

---

# 19. Configuration Files

### `package.json`

Defines:

* Project dependencies
* Development scripts
* Build scripts
* Test scripts
* Runtime dependencies

### `tsconfig.json`

Defines TypeScript compiler configuration.

### `vite.config.ts`

Defines Vite development and production build configuration.

### `.env`

Contains environment-specific configuration and secrets.

Sensitive values must never be committed to GitHub.

---

# 20. Admin Portal Structure

The Admin Portal is organized into multiple functional modules.

```text
Admin Portal
│
├── Dashboard
│
├── Content Management
│   ├── Projects
│   ├── Blogs
│   ├── Courses
│   ├── Videos
│   └── Media Library
│
├── Communication
│   ├── Messages
│   ├── Subscribers
│   └── Newsletter Campaigns
│
├── Lead Outreach & CRM
│   ├── B2B Leads CRM
│   ├── Lead Outreach Campaigns
│   └── Email Sequences
│
├── Settings
└── Backup
```

---

# 21. B2B Lead CRM Structure

```text
B2B Leads CRM
│
├── Lead List
├── Search
├── Filters
├── Lead Profile
├── Add Lead
├── Edit Lead
├── Delete Lead
├── CSV Import
├── Bulk Selection
├── Start Email Sequence
└── Outreach History
```

---

# 22. Lead Outreach Structure

```text
Lead Outreach Campaigns
│
├── Campaign List
├── Create Campaign
├── Templates
├── Lead Targeting
├── Personalization
├── Preview
├── Test Email
├── Send Campaign
└── Delivery History
```

---

# 23. Email Sequence Structure

```text
Email Sequences
│
├── Sequence List
├── Create Sequence
├── Sequence Steps
│   ├── Step 1
│   ├── Step 2
│   ├── Step 3
│   └── ...
│
├── Step Delay
├── Email Subject
├── Email Content
├── Personalization
├── Lead Enrollment
├── Sequence Progress
├── Next Scheduled Send
├── Process Due Steps Now
└── Stop Sequence
```

---

# 24. Data Flow

The main application data flow is:

```text
React UI
   │
   ▼
Frontend Service
   │
   ▼
Backend API
   │
   ▼
Supabase PostgreSQL
   │
   ▼
Persistent Application Data
```

For email operations:

```text
Admin Portal
   │
   ▼
Backend API
   │
   ▼
Email Service
   │
   ▼
SMTP
   │
   ▼
Recipient
```

For automated sequences:

```text
Lead
   │
   ▼
Sequence Enrollment
   │
   ▼
Supabase
   │
   ▼
Background Worker
   │
   ▼
Due Step Detection
   │
   ▼
Email Service
   │
   ▼
SMTP
   │
   ▼
Recipient
   │
   ▼
Delivery Result
   │
   ▼
Supabase
```

---

# 25. Production Storage Principle

The production application follows this rule:

```text
                PRODUCTION DATA
                      │
                      ▼
             Supabase PostgreSQL
                      │
          ┌───────────┼───────────┐
          ▼           ▼           ▼
        Leads      Campaigns   Sequences
          │           │           │
          └───────────┼───────────┘
                      ▼
              Single Source
                 of Truth
```

The following are not authoritative production storage:

```text
localStorage
sessionStorage
React state
Browser cache
Local JSON files
```

---

# 26. Architectural Separation

The project maintains clear separation between:

```text
Public Website
       │
       ├── Public Content
       └── Public Forms


Admin Portal
       │
       ├── CMS
       ├── Subscribers
       ├── Newsletter
       └── B2B CRM


B2B CRM
       │
       ├── Leads
       ├── Campaigns
       └── Sequences


Infrastructure
       │
       ├── Supabase
       ├── Backend APIs
       └── SMTP
```

This separation allows individual modules to evolve without unnecessarily affecting unrelated systems.

---

# 27. Development Philosophy

The project structure follows these principles:

* Modular components
* Reusable services
* Strong TypeScript typing
* Server-side security
* Centralized production persistence
* Separation between public and administrative functionality
* Controlled email automation
* Version-controlled database migrations
* Documented production workflows
* Minimal coupling between independent modules

---

## Summary

The ProBitian project is organized around four major layers:

```text
┌──────────────────────────────────────┐
│          Presentation Layer          │
│      React + Vite + Admin Portal     │
├──────────────────────────────────────┤
│           Application Layer          │
│       Backend APIs + Services        │
├──────────────────────────────────────┤
│             Data Layer               │
│        Supabase PostgreSQL           │
├──────────────────────────────────────┤
│          Infrastructure Layer        │
│        SMTP + Deployment + CI/CD     │
└──────────────────────────────────────┘
```

This structure supports the complete ProBitian workflow from the public website and content management through B2B lead acquisition, targeted outreach, automated email sequences, and persistent production data management.

```