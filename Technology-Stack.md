````markdown
# Technology Stack

This page documents the technologies, frameworks, services, libraries, and infrastructure used by the ProBitian platform.

---

## 1. Technology Overview

ProBitian is a full-stack web application built around a modern frontend, server-side API layer, cloud database, cloud storage, and email infrastructure.

The platform consists of:

- Public-facing ProBitian website
- Admin Control Center
- Backend API
- Supabase PostgreSQL database
- Supabase Storage
- Gmail SMTP email infrastructure
- B2B Lead CRM
- Lead Outreach Campaigns
- Automated Email Sequences
- Sequence Worker
- Authentication and authorization
- GitHub-based source control

---

## 2. Frontend Technology

### React

React is used as the primary frontend framework.

It is responsible for:

- Public website UI
- Admin Control Center
- Dashboard interfaces
- Forms
- Data tables
- CRM interfaces
- Campaign management
- Email sequence management
- Content management interfaces
- Interactive components

The application follows a component-based architecture so that individual features can be developed and maintained independently.

---

### TypeScript

TypeScript is used throughout the application.

It provides:

- Static type checking
- Type-safe components
- Typed API responses
- Typed application models
- Better development tooling
- Compile-time error detection
- Improved maintainability

TypeScript validation is also used during production verification.

Example:

```bash
npm run typecheck
````

or:

```bash
tsc --noEmit
```

---

### Vite

Vite is used as the frontend development and build tool.

Vite provides:

* Fast development server
* Hot module replacement
* Frontend bundling
* Production builds
* Static asset processing

Production builds are generated using the project's configured Vite build process.

Example:

```bash
npm run build
```

---

## 3. Backend Technology

### Node.js

Node.js provides the server-side runtime for the ProBitian backend.

The backend is responsible for:

* API processing
* Authentication
* Authorization
* Database operations
* Lead management
* Campaign management
* Email sending
* Sequence processing
* Server-side validation
* Rate limiting
* Production error handling

Node.js allows the frontend and backend to communicate through server-side APIs while keeping sensitive credentials away from the browser.

---

### Express

Express is used as the HTTP API framework.

The backend exposes administrative and application APIs through Express routes.

Examples include:

```text
/api/admin/leads
/api/admin/leads/import
/api/admin/leads/:id/status
/api/admin/lead-campaigns
/api/admin/lead-campaigns/:id/send
```

The API layer acts as the bridge between the Admin Control Center and the production database.

---

## 4. Database Technology

### Supabase PostgreSQL

Supabase PostgreSQL is the primary production database.

It is the authoritative source of truth for persistent application and CRM data.

The database stores information including:

* Website content
* Projects
* Blog content
* Courses
* Videos
* Subscribers
* Newsletter campaigns
* B2B leads
* Lead campaigns
* Campaign recipients
* Email sequence information
* Application settings

Production CRM data is stored directly in PostgreSQL.

---

## 5. B2B CRM Database

The B2B Lead CRM uses dedicated PostgreSQL tables.

### `public.leads`

Stores B2B prospect information.

Main fields include:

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

### `public.lead_campaigns`

Stores B2B outreach campaigns.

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

---

### `public.campaign_leads`

Stores campaign-to-lead relationships and email delivery information.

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

Relationship:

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

## 6. Supabase Row Level Security

Supabase Row Level Security (RLS) is used to control database access.

CRM tables protected by RLS include:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

RLS provides an additional database-level security layer alongside backend authentication and authorization.

---

## 7. Supabase Storage

Supabase Storage is used for persistent application media.

Typical assets include:

* Website images
* Company logo
* Media library files
* Uploaded content
* Other website assets

The production application does not depend on the container filesystem for persistent media.

---

## 8. Email Infrastructure

### Gmail SMTP

Gmail SMTP is used for server-side email delivery.

The infrastructure supports:

* Newsletter emails
* B2B outreach emails
* Test emails
* Automated sequence emails
* Delivery tracking

SMTP credentials are stored on the server and are not exposed to frontend users.

---

### Nodemailer

Nodemailer is used as the server-side email transport layer.

The basic email flow is:

```text
Email Template
      ↓
Lead Variable Interpolation
      ↓
HTML Email Generation
      ↓
Nodemailer
      ↓
Gmail SMTP
      ↓
Recipient
      ↓
Delivery Result
```

Delivery information can then be recorded against the appropriate campaign recipient.

---

## 9. Email Personalization

The B2B outreach system supports dynamic lead variables.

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

During email processing, these variables are replaced with the corresponding lead information.

Example:

```text
Hello {{contact_person}},

I noticed that {{company_name}} operates in {{industry}}.

We can help build Power BI reporting around
{{powerbi_use_case}}.
```

After interpolation, the recipient receives a lead-specific message.

Fallback values are used where appropriate to prevent raw template variables from appearing in sent emails.

---

## 10. B2B Lead CRM

The B2B Lead CRM provides a dedicated prospect management system.

It supports:

* Manual lead creation
* Lead editing
* Lead deletion
* Lead search
* Status management
* Priority management
* Follow-up tracking
* Internal notes
* LinkedIn information
* Power BI use-case tracking
* CSV import
* Duplicate detection
* Lead selection
* Campaign enrollment
* Sequence enrollment

The CRM is available through the Admin Control Center.

---

## 11. CSV Lead Import

The CRM supports bulk lead ingestion through CSV files.

The import system supports:

* CSV parsing
* Quoted CSV values
* Column aliases
* Email validation
* Duplicate detection
* Duplicate skip mode
* Duplicate update mode
* Import validation
* Import result reporting

The production import flow is:

```text
CSV File
    ↓
Admin Portal
    ↓
CSV Parser
    ↓
Field Validation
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

Imported records are persisted in Supabase rather than only being added to frontend state.

---

## 12. Lead Outreach Campaigns

The Lead Outreach Campaign system provides targeted B2B email campaigns.

It supports:

* Campaign creation
* Campaign templates
* Subject customization
* Preheader configuration
* Dynamic lead variables
* Lead filtering
* Priority targeting
* Status targeting
* Test emails
* Recipient tracking
* Delivery tracking
* Duplicate-send protection

Campaign recipients are stored in:

```text
public.campaign_leads
```

---

## 13. Selective Lead Targeting

The CRM allows administrators to select specific leads before starting an outreach campaign or email sequence.

The workflow is:

```text
Lead CRM
    ↓
Select specific leads
    ↓
Choose campaign / sequence
    ↓
Review selected recipients
    ↓
Confirm
    ↓
Process selected leads
```

This prevents accidental targeting of the entire lead database.

---

## 14. Automated Email Sequences

The Email Sequence system provides multi-step automated follow-up.

A sequence can contain multiple steps.

Each step can define:

* Delay
* Subject
* Email content
* Dynamic variables

Example:

```text
Step 1
Immediately
     ↓
Step 2
After 2 days
     ↓
Step 3
After 5 days
     ↓
Step 4
After 7 days
```

Only leads explicitly enrolled into the sequence are processed.

---

## 15. Sequence Worker

The automated sequence worker checks for scheduled email steps.

The processing flow is:

```text
Sequence Worker
      ↓
Find active enrollments
      ↓
Check scheduled time
      ↓
Is step due?
      │
      ├── No
      │    ↓
      │   Wait
      │
      └── Yes
           ↓
      Check lead status
           ↓
      Personalize email
           ↓
      Send through SMTP
           ↓
      Record result
           ↓
      Schedule next step
```

The worker evaluates due sequence steps approximately every 60 seconds.

The Admin Portal also provides a manual:

```text
Process Due Steps Now
```

action for controlled testing and manual processing.

---

## 16. Automatic Sequence Stopping

Automated sequences include safety rules that stop further emails when a lead reaches a terminal state.

Examples include:

```text
Replied
Interested
Demo Requested
Converted
Not Interested
Bounced
Do Not Contact
```

This prevents unnecessary follow-up emails after a prospect has already responded, converted, opted out, or become undeliverable.

---

## 17. Email Safety & Rate Limiting

The email system includes multiple safety mechanisms.

These include:

* Test email functionality
* Recipient validation
* Selective targeting
* Duplicate-send prevention
* Idempotency checks
* Rate limiting
* `Do Not Contact` exclusion
* `Bounced` exclusion
* Automatic sequence stopping
* Delivery tracking

Bulk campaigns should be reviewed before dispatch.

---

## 18. Authentication & Authorization

Administrative functionality is protected through authenticated access.

Protected operations include:

* Lead management
* CSV import
* Campaign creation
* Campaign sending
* Email sequences
* Email test dispatch
* Website administration
* Settings
* Content management

Server-side authorization is used to prevent unauthorized access to administrative APIs.

---

## 19. Production Security

Sensitive credentials must remain server-side.

Examples include:

```text
GMAIL_APP_PASSWORD
SUPABASE_SERVICE_ROLE_KEY
SMTP credentials
Other private API credentials
```

These values must not be:

* Hard-coded into frontend code
* Committed to GitHub
* Exposed through browser JavaScript
* Stored in public documentation

---

## 20. Production Data Storage Principle

Supabase PostgreSQL is the **Single Source of Truth** for production CRM data.

The CRM must not use the following as permanent production storage:

```text
localStorage
sessionStorage
React state
Local JSON files
Container filesystem
```

The correct production flow is:

```text
Admin Portal
      ↓
Backend API
      ↓
Supabase PostgreSQL
      ↓
Persistent Production Data
```

If a production database operation fails, the application should return a clear error instead of silently storing CRM data locally.

---

## 21. Development & Build Tools

### npm

npm is used for:

* Installing dependencies
* Running development scripts
* Running build scripts
* Running validation commands

---

### TypeScript Compiler

TypeScript compilation is used to detect type errors.

Example:

```bash
tsc --noEmit
```

---

### Vite Build

The production frontend is built using Vite.

Example:

```bash
npm run build
```

---

### Git

Git is used for source-code version control.

The project is hosted on GitHub.

Repository:

[https://github.com/Sibbu12997/Probitian](https://github.com/Sibbu12997/Probitian)

---

## 22. Development Workflow

The general development workflow is:

```text
Developer
    ↓
GitHub Repository
    ↓
Local Development
    ↓
TypeScript Validation
    ↓
Production Build
    ↓
Deployment
    ↓
Production Application
```

Before production deployment, code should be validated through the project's configured build and type-checking commands.

---

## 23. Production Architecture

```text
                    PROBITIAN
                        │
          ┌─────────────┴─────────────┐
          │                           │
          ▼                           ▼
   Public Website               Admin Portal
          │                           │
          └─────────────┬─────────────┘
                        │
                        ▼
                  Backend API
                        │
          ┌─────────────┼─────────────┐
          │             │             │
          ▼             ▼             ▼
      Supabase       Supabase       Gmail
      PostgreSQL     Storage        SMTP
          │
          ▼
   Persistent Data
          │
    ┌─────┴─────────┐
    │               │
    ▼               ▼
   CRM          Application
   Data            Data
```

---

## 24. Core Technology Map

| Layer             | Technology       | Purpose                                 |
| ----------------- | ---------------- | --------------------------------------- |
| Frontend          | React            | User interface                          |
| Language          | TypeScript       | Type-safe application development       |
| Build Tool        | Vite             | Development and production builds       |
| Backend           | Node.js          | Server-side runtime                     |
| API               | Express          | HTTP API layer                          |
| Database          | PostgreSQL       | Persistent application data             |
| Database Platform | Supabase         | Managed PostgreSQL and backend services |
| Database Security | Supabase RLS     | Row-level database protection           |
| Storage           | Supabase Storage | Persistent media storage                |
| Email Transport   | Nodemailer       | Server-side email transport             |
| Email Provider    | Gmail SMTP       | Email delivery                          |
| CRM               | B2B Lead CRM     | Prospect management                     |
| Outreach          | Lead Campaigns   | Targeted B2B email campaigns            |
| Automation        | Email Sequences  | Automated multi-step follow-ups         |
| Worker            | Sequence Worker  | Scheduled sequence processing           |
| Source Control    | GitHub           | Code repository and version control     |
| Package Manager   | npm              | Dependency and script management        |

---

## 25. Production URLs

### Main Website

[https://probitian.ai.studio/](https://probitian.ai.studio/)

### Contact

[https://probitian.ai.studio/#/contact](https://probitian.ai.studio/#/contact)

### Projects

[https://probitian.ai.studio/#/projects](https://probitian.ai.studio/#/projects)

### GitHub Repository

[https://github.com/Sibbu12997/Probitian](https://github.com/Sibbu12997/Probitian)

---

## Related Documentation

* [[Home]]
* [[Architecture]]
* [[Project Structure]]
* [[Admin Control Center]]
* [[Lead CRM]]
* [[Lead Outreach Campaigns]]
* [[Email Sequences]]
* [[Database Architecture]]
* [[Database Migrations]]
* [[Security]]
* [[Deployment]]
* [[Troubleshooting]]

```