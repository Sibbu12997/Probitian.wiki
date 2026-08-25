````markdown
# System Architecture

## Overview

ProBitian is a full-stack web application designed to provide a modern digital platform for showcasing services, projects, technical capabilities, and managing business operations through a secure Admin Portal.

The application follows a modular architecture where the public website, administrative system, CRM, email campaigns, automated email sequences, database, and email infrastructure work together through controlled backend APIs.

The architecture is designed around **Supabase PostgreSQL as the primary source of truth** for persistent application and CRM data.

---

## High-Level Architecture

```text
                         ┌─────────────────────────┐
                         │     Public Website      │
                         │   probitian.ai.studio   │
                         └────────────┬────────────┘
                                      │
                                      ▼
                         ┌─────────────────────────┐
                         │      React Frontend     │
                         │      Vite Application   │
                         └────────────┬────────────┘
                                      │
                         ┌────────────┴────────────┐
                         │                         │
                         ▼                         ▼
                ┌──────────────────┐      ┌──────────────────┐
                │  Public APIs     │      │   Admin Portal   │
                │  & Website Data  │      │  Protected Area  │
                └────────┬─────────┘      └────────┬─────────┘
                         │                         │
                         └────────────┬────────────┘
                                      ▼
                         ┌─────────────────────────┐
                         │      Backend / API      │
                         │      Server Layer       │
                         └────────────┬────────────┘
                                      │
                ┌─────────────────────┼─────────────────────┐
                │                     │                     │
                ▼                     ▼                     ▼
       ┌────────────────┐    ┌──────────────────┐   ┌─────────────────┐
       │    Supabase    │    │   Email / SMTP   │   │ Background      │
       │   PostgreSQL   │    │    Nodemailer    │   │ Sequence Worker │
       └────────────────┘    └──────────────────┘   └────────┬────────┘
                                                              │
                                                              ▼
                                                     ┌─────────────────┐
                                                     │ Lead Sequences  │
                                                     │ & Scheduled Mail│
                                                     └─────────────────┘
````

---

# 1. Frontend Architecture

The ProBitian frontend is built using **React** and bundled using **Vite**.

The frontend is responsible for:

* Public website rendering
* Admin Portal interface
* CMS management
* Lead CRM interface
* Campaign management
* Email sequence management
* Form handling
* Data visualization
* API communication
* Client-side validation
* Responsive UI

The frontend does **not** act as the permanent storage layer for CRM information.

All important CRM and campaign data is retrieved from the backend and persisted in Supabase.

---

# 2. Public Website

The public website is the customer-facing portion of ProBitian.

Production URL:

[https://probitian.ai.studio/](https://probitian.ai.studio/)

The website provides:

* Company information
* Services
* Projects
* Case studies
* Blog/content
* Courses
* Videos
* Contact/consultation functionality
* Newsletter subscription
* Public media/content

The public website communicates with backend APIs when dynamic data is required.

---

# 3. Admin Portal

The Admin Portal is the internal management system for ProBitian.

It provides centralized administration for:

* Dashboard
* Subscribers
* Newsletter campaigns
* Projects
* Blogs
* Courses
* Videos
* Media Library
* Messages
* Settings
* Backup
* B2B Lead CRM
* Lead Outreach Campaigns
* Automated Email Sequences

The Admin Portal is protected by administrator authentication.

Administrative API endpoints require server-side admin authorization.

---

# 4. Backend Architecture

The backend provides the application API layer between the frontend and persistent services.

The backend is responsible for:

* Authentication and authorization
* CRUD operations
* Supabase communication
* CRM management
* Campaign management
* Email dispatch
* Email sequence processing
* Data validation
* Duplicate protection
* Rate limiting
* Security checks
* Error handling

The frontend should not directly manage sensitive server credentials.

---

# 5. Supabase PostgreSQL

Supabase PostgreSQL is the primary persistent data store.

The database is the **Single Source of Truth** for production CRM and outreach data.

Important CRM tables include:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Sequence-related tables are also persisted in Supabase.

---

# 6. Lead CRM Architecture

The Lead CRM manages B2B prospects.

A lead contains information such as:

```text
Company Name
Industry
Location
Contact Person
Email
Phone
LinkedIn
Power BI Use Case
Lead Priority
Status
Follow-up Date
Notes
Created At
Updated At
```

The CRM supports:

* Manual lead creation
* Lead editing
* Lead deletion
* Search
* Filtering
* Priority management
* Status management
* Follow-up tracking
* CSV import
* Duplicate detection
* Lead selection
* Sequence enrollment
* Campaign enrollment

---

# 7. CSV Import Architecture

The CSV import pipeline follows this flow:

```text
CSV File
   │
   ▼
Frontend CSV Parser
   │
   ▼
Validation
   │
   ▼
POST /api/admin/leads/import
   │
   ▼
Backend Validation
   │
   ▼
Duplicate Detection
   │
   ▼
Supabase PostgreSQL
   │
   ▼
public.leads
   │
   ▼
GET /api/admin/leads
   │
   ▼
Lead CRM
```

Imported leads are not treated as permanent frontend state.

After successful import, the application retrieves the authoritative data from the server.

---

# 8. Lead Outreach Campaign Architecture

Lead Outreach Campaigns allow administrators to send controlled email campaigns to selected B2B leads.

Campaign data is stored in:

```text
public.lead_campaigns
public.campaign_leads
```

The architecture separates B2B lead campaigns from the existing newsletter subscriber campaign system.

This prevents accidental mixing of:

* Newsletter subscribers
* B2B leads
* Campaign recipients

---

# 9. Campaign Recipient Architecture

The relationship between campaigns and leads is maintained through:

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

This allows the system to track:

* Recipient
* Campaign
* Delivery status
* Provider message ID
* Error information
* Send timestamp
* Campaign history

---

# 10. Email Architecture

Email delivery is handled server-side through SMTP.

The application uses the configured SMTP infrastructure through the backend email service.

The general flow is:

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
SMTP Transport
     │
     ▼
Recipient Mailbox
```

Sensitive SMTP credentials remain server-side.

They are never exposed to the browser.

---

# 11. Email Personalization

B2B emails support dynamic lead variables.

Examples include:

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

Before an email is sent, the backend replaces these variables with the corresponding lead information.

Fallback values are used when optional information is unavailable.

Unresolved template tokens are removed before delivery.

---

# 12. Automated Email Sequence Architecture

The Email Sequence system provides multi-step automated outreach.

The system supports:

* Multiple sequence steps
* Custom email subjects
* Custom email content
* Configurable delays
* Lead-specific personalization
* Selective lead enrollment
* Sequence progress tracking
* Manual sequence stopping
* Automatic sequence stopping

Example:

```text
Lead Selected
      │
      ▼
Sequence Enrollment
      │
      ▼
Step 1
      │
      │ Wait
      ▼
Step 2
      │
      │ Wait
      ▼
Step 3
      │
      ▼
Sequence Completed
```

---

# 13. Selective Lead Enrollment

Administrators can select specific leads from the CRM.

The workflow is:

```text
Lead CRM
   │
   ▼
Select Leads
   │
   ▼
Start Email Sequence
   │
   ▼
Review Selected Leads
   │
   ▼
Duplicate / Status Checks
   │
   ▼
Confirm Enrollment
   │
   ▼
Sequence Enrollment
```

Only explicitly selected leads are enrolled.

This prevents accidental enrollment of the entire CRM.

---

# 14. Background Sequence Worker

The sequence worker periodically checks for due sequence steps.

The worker:

1. Finds active sequence enrollments.
2. Calculates whether the next step is due.
3. Checks the lead status.
4. Verifies that the lead is still eligible.
5. Generates the personalized email.
6. Sends the email through SMTP.
7. Records the result.
8. Updates sequence progress.
9. Calculates the next scheduled step.

The worker automatically evaluates due steps approximately every 60 seconds.

Administrators can also manually trigger:

```text
Process Due Steps Now
```

---

# 15. Automatic Sequence Stop Conditions

Sequences are automatically stopped when a lead reaches a terminal status.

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

This prevents unnecessary follow-up emails after a lead has already responded, converted, opted out, or become undeliverable.

---

# 16. Campaign Safety

The outreach system includes multiple safety mechanisms.

### Duplicate Protection

Previously sent campaign recipients are not sent the same campaign again.

### Status Exclusions

Leads marked as:

```text
Do Not Contact
Bounced
```

are excluded from bulk outreach.

### Test Email Protection

Test email functionality is restricted to authorized test addresses.

### Rate Limiting

Email dispatch operations are rate-limited to reduce accidental excessive sending.

### Batch Processing

Bulk dispatches are processed in controlled batches rather than sending the entire recipient list simultaneously.

---

# 17. Authentication & Authorization

Administrative operations require authentication.

Protected operations include:

```text
Lead Management
Campaign Management
Sequence Management
Email Dispatch
CSV Import
Database Administration
```

Server-side authorization prevents unauthorized users from accessing administrative APIs.

---

# 18. Row Level Security

Supabase Row Level Security is enabled for CRM tables.

Protected tables include:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Database policies control access for authenticated users and service-level backend operations.

---

# 19. Secret Management

Sensitive credentials are kept on the server.

Examples include:

```text
Supabase service credentials
SMTP credentials
Gmail application password
Other server-side secrets
```

These values must never be exposed in:

* React source code
* Browser local storage
* Client-side environment variables
* Public GitHub repositories
* Email templates

---

# 20. Production Persistence Model

Production CRM data uses Supabase as the authoritative database.

The architecture does not depend on:

```text
localStorage
sessionStorage
React state
Local JSON files
Browser cache
```

for permanent CRM storage.

The correct production flow is:

```text
User Action
    │
    ▼
Frontend
    │
    ▼
Backend API
    │
    ▼
Supabase PostgreSQL
    │
    ▼
Persistent Cloud Data
```

Refreshing the browser does not remove CRM data.

Logging out and logging back in does not remove CRM data.

Redeploying the application does not remove CRM data.

---

# 21. Error Handling

If Supabase is unavailable or a database operation fails in production:

```text
Frontend
    │
    ▼
Backend API
    │
    ▼
Supabase Error
    │
    ▼
Clear API Error
    │
    ▼
User Notification
```

Production CRM operations should not silently fall back to local storage.

This prevents data divergence between application instances.

---

# 22. Data Integrity

The database architecture maintains relationships between:

```text
leads
   │
   ├── lead_campaigns
   │
   └── campaign_leads
```

Foreign-key relationships ensure that campaign recipient records reference valid campaign and lead records.

The system also performs validation for:

* Email addresses
* Lead status
* Lead priority
* Required fields
* Campaign recipients
* Sequence eligibility
* Duplicate records

---

# 23. Existing Newsletter System Separation

The B2B Lead CRM is architecturally separated from the existing newsletter system.

Newsletter campaigns operate on newsletter subscribers.

B2B outreach operates on CRM leads.

```text
Newsletter Subscribers
        │
        ▼
Newsletter Campaign System


B2B Leads
        │
        ├── Lead Outreach Campaigns
        │
        └── Automated Email Sequences
```

Changes to the B2B CRM should not modify or interfere with existing subscriber campaigns.

---

# 24. Overall Production Flow

The complete ProBitian architecture can be summarized as:

```text
                    PROBITIAN PLATFORM
                           │
          ┌────────────────┴────────────────┐
          │                                 │
          ▼                                 ▼
    Public Website                     Admin Portal
          │                                 │
          │                    ┌────────────┼────────────┐
          │                    │            │            │
          │                    ▼            ▼            ▼
          │                  CRM       Campaigns     Sequences
          │                    │            │            │
          │                    └────────────┼────────────┘
          │                                 │
          └────────────────┬────────────────┘
                           ▼
                     Backend APIs
                           │
             ┌─────────────┴─────────────┐
             │                           │
             ▼                           ▼
      Supabase PostgreSQL            SMTP Email
             │                           │
             │                           ▼
             │                    Recipient Mailbox
             │
             ▼
       Persistent Cloud Data
```

---

# 25. Architecture Principles

ProBitian follows these core architectural principles:

### Single Source of Truth

Supabase PostgreSQL is the authoritative production data store.

### Separation of Concerns

Public website, Admin Portal, CRM, campaigns, sequences, and newsletter systems remain logically separated.

### Server-Side Security

Sensitive credentials and privileged operations remain on the backend.

### Controlled Outreach

Emails are sent only through explicit campaign or sequence workflows.

### Selective Targeting

Administrators can choose exactly which leads receive an outreach sequence.

### Persistent Data

CRM and campaign records survive browser refreshes, authentication changes, and application redeployments.

### Safe Automation

Automated sequences respect lead status, duplicate protection, and opt-out conditions.

### Production Reliability

Database failures are surfaced clearly instead of silently storing CRM information in temporary local storage.

---

## Production URLs

### Main Website

[https://probitian.ai.studio/](https://probitian.ai.studio/)

### Contact / Consultation

[https://probitian.ai.studio/#/contact](https://probitian.ai.studio/#/contact)

### Projects

[https://probitian.ai.studio/#/projects](https://probitian.ai.studio/#/projects)

---

## Summary

ProBitian uses a modular full-stack architecture combining:

* React
* Vite
* Backend APIs
* Supabase PostgreSQL
* Row Level Security
* SMTP email delivery
* B2B Lead CRM
* Lead Outreach Campaigns
* Automated Email Sequences
* Background sequence processing
* Server-side authentication
* Production-grade persistent storage

The architecture is designed to support the complete lifecycle from **website visitor → business inquiry → B2B lead → targeted outreach → automated follow-up → response → conversion**.

```