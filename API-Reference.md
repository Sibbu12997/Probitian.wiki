````markdown
# API Reference

This page documents the API architecture and backend endpoints used by the ProBitian application.

ProBitian is a React Single Page Application with **hash-based client-side navigation**. The website routes use the `#/route` format, while backend API endpoints use standard `/api/...` paths.

---

## 1. Application Architecture

The ProBitian application follows this architecture:

```text
Browser
   │
   ▼
React SPA
   │
   ├── Hash-based Navigation
   │      ├── #/
   │      ├── #/projects
   │      ├── #/learn
   │      ├── #/contact
   │      └── #/admin
   │
   ▼
Express Backend
   │
   ├── Authentication
   ├── Admin APIs
   ├── CMS APIs
   ├── CRM APIs
   ├── Email Services
   │
   ├── Supabase PostgreSQL
   ├── Supabase Storage
   └── Gmail SMTP
````

The backend entry point is:

```text
server.ts
```

---

# 2. Website Navigation vs API Routes

These two routing systems must not be confused.

## Website Navigation

ProBitian uses hash-based navigation:

```text
https://probitian.ai.studio/#/
https://probitian.ai.studio/#/projects
https://probitian.ai.studio/#/learn
https://probitian.ai.studio/#/blog
https://probitian.ai.studio/#/youtube
https://probitian.ai.studio/#/about
https://probitian.ai.studio/#/contact
https://probitian.ai.studio/#/terms
https://probitian.ai.studio/#/privacy-policy
https://probitian.ai.studio/#/admin
```

The `#` portion is handled by the browser and React client-side router.

It is **not sent to the backend server as part of the HTTP request path**.

## Backend API Routes

API requests use normal HTTP paths:

```text
https://probitian.ai.studio/api/...
```

Example:

```text
https://probitian.ai.studio/api/admin/leads
```

Therefore:

```text
Website:
https://probitian.ai.studio/#/contact

API:
https://probitian.ai.studio/api/admin/leads
```

These are separate routing systems.

---

# 3. API Base URL

## Production

```text
https://probitian.ai.studio
```

Example:

```text
https://probitian.ai.studio/api/admin/leads
```

## Local Development

The API uses the local application server configured for development.

Example:

```text
http://localhost:3000/api/admin/leads
```

The exact local port should be taken from the development server configuration.

---

# 4. Authentication

Administrative APIs require an authenticated Admin session.

Admin authentication is handled server-side.

Protected API requests must contain the valid authentication/session information expected by the Admin Portal.

Examples of protected API areas include:

```text
/api/admin/*
/api/cms/*
```

Unauthenticated requests should not be able to perform administrative operations.

---

# 5. API Security

The backend implements multiple security controls around API requests.

These include:

* Authentication
* Admin authorization
* CORS validation
* CSRF/origin validation
* Request validation
* Security headers
* Rate limiting for sensitive operations
* Server-side credential handling

Sensitive credentials must never be exposed to the React frontend.

---

# 6. CORS

The backend uses an explicit origin allowlist rather than unrestricted cross-origin access.

Production origins include the ProBitian website.

Development origins include local development addresses such as:

```text
http://localhost:3000
http://localhost:5173
http://127.0.0.1
```

Additional allowed origins can be configured through environment variables.

---

# 7. CSRF / Origin Protection

State-changing administrative requests are protected against untrusted cross-site requests.

The protection applies to methods such as:

```text
POST
PATCH
PUT
DELETE
```

Administrative and CMS API routes are checked against trusted origins.

Requests from untrusted origins should be rejected.

---

# 8. Request Body Limits

The Express backend applies request-size limits to normal JSON and URL-encoded requests.

Large file or CSV operations should use their dedicated upload/import handling rather than bypassing the server-side validation layer.

---

# 9. B2B Lead CRM API

The B2B Lead CRM uses dedicated Supabase PostgreSQL tables as the production source of truth.

Primary tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The CRM API sits between the Admin Portal and these tables.

Architecture:

```text
Admin Portal
     │
     ▼
CRM API
     │
     ▼
Supabase PostgreSQL
```

Production CRM data must not rely on:

```text
localStorage
sessionStorage
local JSON files
React state as permanent storage
```

---

# 10. Get Leads

## `GET /api/admin/leads`

Returns CRM leads for the Admin Portal.

Example:

```http
GET /api/admin/leads
```

The endpoint supports CRM operations such as:

* Searching leads
* Filtering by status
* Filtering by priority
* Filtering by industry
* Filtering by follow-up date
* Retrieving lead records

Example production request:

```text
https://probitian.ai.studio/api/admin/leads
```

---

# 11. Create Lead

## `POST /api/admin/leads`

Creates a new B2B CRM lead.

Example request:

```json
{
  "company_name": "Example Company",
  "industry": "Manufacturing",
  "location": "Indore",
  "contact_person": "Shivam",
  "email": "example@company.com",
  "phone": "+91 9999999999",
  "linkedin": "",
  "powerbi_use_case": "Sales Dashboard",
  "lead_priority": "High",
  "status": "Not Contacted",
  "follow_up_date": null,
  "notes": ""
}
```

The record is persisted in:

```text
public.leads
```

---

# 12. Update Lead Status

## `PATCH /api/admin/leads/:id/status`

Updates the status of a CRM lead.

Example:

```http
PATCH /api/admin/leads/{lead_id}/status
```

Example request:

```json
{
  "status": "Contacted"
}
```

The updated record remains persisted in:

```text
public.leads
```

---

# 13. Delete Lead

## `DELETE /api/admin/leads/:id`

Deletes a specific CRM lead.

Example:

```http
DELETE /api/admin/leads/{lead_id}
```

The operation is performed server-side against the production CRM database.

---

# 14. Batch Delete Leads

## `POST /api/admin/leads/batch-delete`

Used by the Admin Portal when multiple CRM leads are selected for deletion.

The operation should be treated as a destructive administrative action and must only be available to authenticated administrators.

---

# 15. CSV Lead Import

## `POST /api/admin/leads/import`

Imports CRM leads from a CSV file.

The production flow is:

```text
CSV File
   │
   ▼
Admin Portal
   │
   ▼
POST /api/admin/leads/import
   │
   ▼
CSV Validation / Parsing
   │
   ▼
Duplicate Detection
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

The CSV import system supports:

* Flexible column names
* CSV quoted values
* Email validation
* Duplicate detection
* Skip duplicate mode
* Update duplicate mode
* Import result reporting

After import, the frontend must re-fetch the lead list from the API.

Imported records must not exist only in React state.

---

# 16. Lead Campaigns

B2B Lead Outreach Campaigns are separate from the existing website subscriber/newsletter campaign system.

## `GET /api/admin/lead-campaigns`

Returns B2B lead outreach campaigns.

Example:

```http
GET /api/admin/lead-campaigns
```

---

# 17. Create Lead Campaign

## `POST /api/admin/lead-campaigns`

Creates a B2B outreach campaign.

Example:

```json
{
  "name": "Power BI Manufacturing Outreach",
  "subject": "Power BI Analytics for Your Business",
  "preheader": "A quick idea for your analytics workflow",
  "html_content": "<p>Hello {{contact_person}}</p>"
}
```

Campaign data is persisted in:

```text
public.lead_campaigns
```

---

# 18. Send Lead Campaign

## `POST /api/admin/lead-campaigns/:id/send`

Starts dispatch of a B2B lead outreach campaign.

Example:

```http
POST /api/admin/lead-campaigns/{campaign_id}/send
```

Before dispatch, the system performs recipient and safety checks.

These include:

* Recipient validation
* Duplicate-send protection
* Do Not Contact exclusion
* Bounced lead exclusion
* Campaign recipient tracking
* Delivery result tracking

---

# 19. Campaign Recipient Records

Campaign recipient relationships are stored in:

```text
public.campaign_leads
```

The relationship is:

```text
public.lead_campaigns
        │
        │ campaign_id
        ▼
public.campaign_leads
        ▲
        │ lead_id
        │
public.leads
```

Important fields include:

```text
campaign_id
lead_id
lead_email
lead_company
status
provider_message_id
error_message
sent_at
```

---

# 20. Campaign Idempotency

The campaign system prevents the same campaign from accidentally sending again to a recipient that has already been successfully processed.

The system checks campaign recipient history before dispatch.

Conceptually:

```text
Campaign
   │
   ▼
campaign_leads
   │
   ├── Already sent → Skip
   │
   └── Not sent → Send
```

This allows a lead to participate in different campaigns while preventing accidental duplicate delivery of the same campaign.

---

# 21. Email Test Workflow

The Lead Outreach system provides test-email functionality.

The recommended testing process is:

```text
Create Campaign
      ↓
Select Test Lead
      ↓
Render Email
      ↓
Replace Variables
      ↓
Send Test Email
      ↓
Verify Inbox
      ↓
Verify Campaign Recipient Record
```

Test emails must be restricted to authorized test addresses.

Production bulk recipients should not be used for initial testing.

---

# 22. Email Personalization

Lead campaigns support dynamic variables.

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
{{email}}
```

Example:

```html
<p>Hello {{contact_person}},</p>

<p>
I wanted to share an idea for improving analytics at
{{company_name}} using Power BI.
</p>

<p>
Your {{powerbi_use_case}} requirement could be a good
starting point for an analytics solution.
</p>
```

Before delivery, the variables are replaced with lead-specific values.

---

# 23. Email Sequence System

ProBitian also provides automated multi-step email sequences for selected CRM leads.

The sequence system supports:

* Sequence creation
* Multiple email steps
* Configurable intervals
* Dynamic lead variables
* Selective lead enrollment
* Sequence progress
* Manual stopping
* Automatic stopping
* Due-step processing

The sequence system operates on CRM leads stored in Supabase.

---

# 24. Sequence Worker

The sequence worker evaluates active sequence enrollments and determines whether an email step is due.

Processing flow:

```text
Sequence Worker
      │
      ▼
Find Active Enrollments
      │
      ▼
Check Due Time
      │
      ▼
Check Lead Status
      │
      ▼
Apply Safety Rules
      │
      ▼
Render Email
      │
      ▼
Send Through SMTP
      │
      ▼
Record Result
      │
      ▼
Schedule Next Step
```

Terminal lead statuses stop automated sequences.

These include:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

---

# 25. Selective Sequence Enrollment

Sequences are designed for targeted outreach rather than automatically enrolling every lead.

The Admin Portal workflow is:

```text
Lead CRM
   │
   ▼
Select Specific Leads
   │
   ▼
Start Email Sequence
   │
   ▼
Select Sequence
   │
   ▼
Review Recipients
   │
   ▼
Confirm Enrollment
   │
   ▼
Sequence Worker
```

This allows the operator to decide exactly which leads should receive automated follow-up.

---

# 26. Subscriber / Newsletter APIs

The existing subscriber system is separate from B2B CRM.

The architecture is intentionally divided:

```text
Website Subscribers
        │
        ▼
Newsletter Campaigns
```

and:

```text
B2B Leads
        │
        ├── Lead Outreach Campaigns
        │
        └── Email Sequences
```

Changes to the B2B CRM API must not modify the existing subscriber/newsletter system.

---

# 27. Contact API

The public website contains the Contact page:

```text
https://probitian.ai.studio/#/contact
```

The `#/contact` portion is a frontend route.

It should not be confused with the backend API endpoint that processes contact submissions.

Frontend navigation:

```text
/#/contact
```

Backend API:

```text
/api/...
```

The exact API endpoint used by the current contact form should be treated as an implementation detail of the backend and verified in `server.ts` before making changes.

---

# 28. Supabase Integration

Production persistent data is stored in Supabase PostgreSQL.

For the B2B CRM:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The database is the authoritative source of truth.

The application flow is:

```text
React
  ↓
Express API
  ↓
Supabase
  ↓
PostgreSQL
```

The frontend should always retrieve persistent CRM state from the API/database.

---

# 29. API Error Handling

API failures should be returned to the frontend as explicit errors.

Example:

```json
{
  "error": "Unauthorized"
}
```

or:

```json
{
  "error": "Invalid request"
}
```

Database failures must not silently result in local CRM persistence in production.

If Supabase is unavailable, the Admin Portal should display an appropriate error rather than pretending that the operation was successfully persisted.

---

# 30. Testing API Endpoints

For CRM development, test through the actual Admin Portal whenever possible.

Recommended verification:

```text
Admin Portal
     ↓
API Request
     ↓
Authentication
     ↓
Backend Validation
     ↓
Supabase
     ↓
API Response
     ↓
Admin Portal Refresh
```

A successful UI operation alone is not sufficient for persistence verification.

The corresponding Supabase record should also be verified for important production changes.

---

# 31. CRM End-to-End Test

Recommended CRM test:

```text
Create Lead
    ↓
GET /api/admin/leads
    ↓
Verify public.leads
    ↓
Update Lead Status
    ↓
Verify public.leads
    ↓
Create Campaign
    ↓
Verify public.lead_campaigns
    ↓
Add Recipient
    ↓
Verify public.campaign_leads
    ↓
Send Test Email
    ↓
Verify Delivery
```

---

# 32. CSV End-to-End Test

Recommended CSV test:

```text
Create Test CSV
      ↓
Upload Through Admin Portal
      ↓
POST /api/admin/leads/import
      ↓
Verify Import Result
      ↓
GET /api/admin/leads
      ↓
Verify CRM
      ↓
Verify public.leads
      ↓
Refresh Browser
      ↓
Verify Records Remain
```

---

# 33. API and Website Routing Summary

| Purpose         | Format      | Example                     |
| --------------- | ----------- | --------------------------- |
| Website Home    | Hash route  | `/#/`                       |
| Projects        | Hash route  | `/#/projects`               |
| Learn           | Hash route  | `/#/learn`                  |
| Blog            | Hash route  | `/#/blog`                   |
| Contact         | Hash route  | `/#/contact`                |
| Admin Portal    | Hash route  | `/#/admin`                  |
| Backend API     | Normal path | `/api/...`                  |
| CRM Leads API   | Normal path | `/api/admin/leads`          |
| Lead Import API | Normal path | `/api/admin/leads/import`   |
| Campaign API    | Normal path | `/api/admin/lead-campaigns` |

---

# 34. Important Rule for Developers

Do not convert ProBitian's existing hash navigation to normal path navigation simply because an API uses normal paths.

These are intentionally different:

```text
Frontend:
https://probitian.ai.studio/#/projects
```

```text
Backend:
https://probitian.ai.studio/api/admin/leads
```

The `#` belongs to the client-side routing system.

The `/api/...` path belongs to the Express backend.

---

# 35. Related Documentation

For more information, see:

* [Development Setup](Development-Setup)
* [Admin Control Center](Admin-Control-Center)
* [Admin User Guide](Admin-User-Guide)
* [Lead CRM](Lead-CRM)
* [CSV Lead Import](CSV-Lead-Import)
* [Lead Outreach Campaigns](Lead-Outreach-Campaigns)
* [Email Sequences](Email-Sequences)
* [Database Architecture](Database-Architecture)
* [Database Migrations](Database-Migrations)
* [Supabase Configuration](Supabase-Configuration)
* [Email Infrastructure](Email-Infrastructure)
* [Sequence Worker](Sequence-Worker)
* [Email Safety & Compliance](Email-Safety-&-Compliance)

```
```
