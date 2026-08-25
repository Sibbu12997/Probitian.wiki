````markdown
# Development Setup

This page explains how to set up the ProBitian project locally for development.

ProBitian is a full-stack Single Page Application built with React on the frontend and Node.js/Express on the backend, with Supabase PostgreSQL used for persistent production data.

---

## Repository

GitHub Repository:

https://github.com/Sibbu12997/Probitian

Default Branch:

```text
main
````

---

# 1. Prerequisites

Before starting development, install the following:

* Node.js
* npm
* Git

The project uses TypeScript, Vite, React, Express, and Supabase.

The repository also contains a `bun.lock` file, but the project scripts defined in `package.json` use the standard Node/npm workflow.

---

# 2. Clone the Repository

Clone the production repository:

```bash
git clone https://github.com/Sibbu12997/Probitian.git
```

Move into the project directory:

```bash
cd Probitian
```

---

# 3. Install Dependencies

Install all project dependencies:

```bash
npm install
```

The project dependencies include:

* React 19
* React DOM
* Vite
* TypeScript
* Express
* Supabase JavaScript Client
* Nodemailer
* Google GenAI
* Tailwind CSS
* Lucide React
* Motion
* jsPDF
* dotenv
* esbuild

The exact package versions are maintained in `package.json`.

---

# 4. Environment Configuration

The repository contains:

```text
.env.example
```

Use this file as the reference for the environment variables required by ProBitian.

Create a local environment file:

```bash
cp .env.example .env
```

On Windows, create `.env` manually if required.

Never commit the real `.env` file to GitHub.

---

# 5. Supabase Configuration

ProBitian uses Supabase for persistent application data.

The application uses the Supabase JavaScript client:

```text
@supabase/supabase-js
```

The production architecture uses Supabase PostgreSQL as the authoritative source of truth.

CRM data is stored in dedicated production tables including:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Other application data is also persisted through the Supabase-backed application architecture.

The production application must not depend on:

```text
localStorage
sessionStorage
local JSON files
React state as permanent storage
```

for authoritative production data.

---

# 6. Development Environment Variables

Use the variable names defined in the repository's `.env.example`.

Typical configuration areas include:

```text
Supabase configuration
Application configuration
Admin authentication
SMTP / Gmail configuration
Google / Analytics configuration
AI configuration
```

Do not copy production secrets into documentation.

Do not commit:

```text
.env
```

or any file containing real credentials.

---

# 7. Start the Development Server

ProBitian's development script is defined in `package.json` as:

```bash
npm run dev
```

This starts the application through:

```text
tsx server.ts
```

The development application uses the same full-stack architecture rather than running only the React frontend.

---

# 8. Development Architecture

The local development flow is:

```text
Browser
   │
   ▼
React Application
   │
   ▼
Vite / Frontend
   │
   ▼
Node.js + Express
   │
   ├── Supabase PostgreSQL
   ├── Supabase Storage
   ├── Gmail SMTP
   ├── Google Analytics
   └── Google GenAI
```

The backend is implemented around:

```text
server.ts
```

The frontend is built using React and Vite.

---

# 9. Frontend Development

The public website is implemented as a React Single Page Application.

The application uses hash-based routing.

Important routes include:

```text
#/
#/learn
#/projects
#/blog
#/youtube
#/about
#/contact
#/terms
#/privacy-policy
#/admin
```

Examples:

```text
https://probitian.ai.studio/
https://probitian.ai.studio/#/learn
https://probitian.ai.studio/#/projects
https://probitian.ai.studio/#/contact
```

---

# 10. Admin Portal Development

The Admin Control Center is accessible through:

```text
#/admin
```

The Admin Portal contains modules for:

* Dashboard
* GA4 Analytics
* Home Page
* Projects
* Blog
* Learn & Courses
* YouTube
* Media Library
* Contact Messages
* Subscribers
* Email Campaigns
* B2B Leads CRM
* Email Sequences
* Lead Outreach Campaigns
* Website Branding
* Social Links
* Navigation
* SEO & Meta Tags
* Website Settings
* Legal & Policies

The CRM and email modules are integrated into the same Admin Control Center rather than being separate applications.

---

# 11. B2B CRM Development

The B2B CRM uses Supabase PostgreSQL as its production persistence layer.

Primary tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The CRM supports:

* Manual lead creation
* Lead editing
* Lead deletion
* Lead status management
* Lead priority
* Follow-up dates
* Search
* Filtering
* CSV import
* Duplicate detection
* Lead profiles
* Outreach history
* Campaign enrollment
* Automated sequences

---

# 12. Email Development

ProBitian's server-side email infrastructure uses:

```text
Nodemailer
+
Gmail SMTP
```

The official sender configured for the platform is:

```text
probitianofficial@gmail.com
```

Email functionality includes:

* Subscriber welcome emails
* Contact inquiry notifications
* Admin direct replies
* Newsletter campaigns
* B2B lead outreach
* Automated email sequences
* Test email dispatch
* Delivery tracking

SMTP credentials must remain server-side.

---

# 13. Automated Email Sequences

The B2B CRM includes an automated multi-step email sequence system.

Sequences support:

* Multiple email steps
* Day/hour intervals
* Custom subjects
* Message templates
* Dynamic lead variables
* Selective lead enrollment
* Manual sequence stopping
* Automatic sequence stopping
* Delivery tracking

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

The sequence worker evaluates due steps automatically.

A manual trigger is also available through:

```text
Process Due Steps Now
```

---

# 14. Lead Outreach Campaigns

Lead Outreach Campaigns are separate from newsletter campaigns.

Newsletter campaigns target:

```text
Website Subscribers
```

B2B outreach campaigns target:

```text
CRM Leads
```

The B2B campaign workflow supports:

```text
Select Leads
      ↓
Create Campaign
      ↓
Personalize Content
      ↓
Preview
      ↓
Send Test Email
      ↓
Review Recipients
      ↓
Send Campaign
      ↓
Track Delivery
```

---

# 15. Database Migrations

Database migrations are maintained inside the repository.

The migration system is used for database schema changes such as:

```text
CRM tables
Campaign tables
Sequence persistence
Permissions
Indexes
RLS policies
```

When working with the database:

1. Inspect the existing migration history.
2. Do not recreate existing production tables unnecessarily.
3. Create a new migration for new schema changes.
4. Test the migration against a safe environment.
5. Verify production data before applying destructive changes.

Never delete production data as part of normal development setup.

---

# 16. Supabase Storage

ProBitian uses Supabase Storage for media assets.

The project uses the production media bucket:

```text
probitian-media
```

Media functionality includes:

* Website images
* Logos
* Banners
* Uploaded assets
* SVG assets
* Admin media management

Media should be stored in Supabase Storage rather than committed directly into the application source when the asset is intended to be managed through the Admin Portal.

---

# 17. Type Checking

The repository defines the following lint/type-check command:

```bash
npm run lint
```

This runs:

```bash
tsc --noEmit
```

Use it before committing changes:

```bash
npm run lint
```

A successful result should contain zero TypeScript errors.

---

# 18. Production Build

The repository defines the production build command:

```bash
npm run build
```

The build performs:

```text
Vite production build
        +
esbuild server.ts
```

The resulting backend bundle is:

```text
dist/server.cjs
```

The frontend production assets are generated by Vite.

---

# 19. Start the Production Build Locally

After building:

```bash
npm run start
```

This runs:

```bash
node dist/server.cjs
```

This is useful for verifying that the compiled production application works independently of the development server.

---

# 20. Preview Frontend Build

The repository also provides:

```bash
npm run preview
```

This runs the Vite preview server for inspecting the generated frontend build.

---

# 21. Clean Build Files

The repository provides:

```bash
npm run clean
```

The configured command removes:

```text
dist
server.js
```

Use this when you need to rebuild from a clean generated-output state.

---

# 22. Recommended Development Workflow

Use this workflow when making changes:

```text
Pull latest main
        ↓
Install dependencies if required
        ↓
Configure .env
        ↓
Run npm run dev
        ↓
Develop / Test
        ↓
Run npm run lint
        ↓
Run npm run build
        ↓
Test production build
        ↓
Review database impact
        ↓
Commit changes
        ↓
Push / Pull Request
```

---

# 23. Before Changing Existing Features

Before modifying an existing ProBitian module:

1. Identify the existing component.
2. Identify the backend route.
3. Identify the database table involved.
4. Check whether the feature is used by another module.
5. Check existing documentation.
6. Make the smallest required change.
7. Run TypeScript validation.
8. Run the production build.
9. Test the affected Admin Portal or public route.

Avoid replacing existing working functionality when a targeted modification is sufficient.

---

# 24. Development vs Production Data

Development testing must not accidentally modify production business data.

Be especially careful when testing:

* Lead creation
* CSV imports
* Campaign sending
* Email sequences
* SMTP
* Subscriber campaigns
* Database migrations
* Media uploads

For email testing, use authorized test addresses and never trigger a production broadcast accidentally.

---

# 25. Email Testing Workflow

Before testing a production email feature:

```text
Create / Edit Template
        ↓
Preview
        ↓
Send Test Email
        ↓
Verify Inbox
        ↓
Verify Personalization
        ↓
Verify Links
        ↓
Verify Formatting
        ↓
Only then consider production dispatch
```

Never use a production lead list as the first test target.

---

# 26. CRM Testing Workflow

For CRM changes:

```text
Create Test Lead
        ↓
Verify UI
        ↓
Verify API
        ↓
Verify Supabase Record
        ↓
Refresh Browser
        ↓
Verify Record Still Exists
        ↓
Test Update
        ↓
Test Delete / Status Change
```

For CSV changes:

```text
Create Test CSV
        ↓
Import Through Admin Portal
        ↓
Verify Import Result
        ↓
Verify Lead CRM
        ↓
Verify Supabase
        ↓
Refresh Browser
        ↓
Verify Persistence
```

---

# 27. Git Workflow

The main development branch is:

```text
main
```

Before starting work:

```bash
git pull origin main
```

Check the current working tree:

```bash
git status
```

After making changes:

```bash
git add .
git commit -m "Describe the change"
git push origin main
```

For larger changes, use a dedicated feature branch and submit a Pull Request.

---

# 28. Important Security Rules

Never commit:

```text
.env
SMTP passwords
Gmail App Passwords
Supabase service-role keys
API secrets
Private credentials
Production authentication secrets
```

Use environment variables for sensitive configuration.

The repository already includes security-related documentation such as:

```text
SECURITY.md
```

and contribution guidance:

```text
CONTRIBUTING.md
```

Review these before making security-sensitive changes.

---

# 29. Useful Commands

### Install dependencies

```bash
npm install
```

### Start development

```bash
npm run dev
```

### Type check

```bash
npm run lint
```

### Production build

```bash
npm run build
```

### Start production build

```bash
npm run start
```

### Preview frontend

```bash
npm run preview
```

### Clean generated build

```bash
npm run clean
```

---

# 30. Development Checklist

Before considering a development change complete:

* [ ] Repository is up to date
* [ ] `.env` is configured locally
* [ ] No secrets were committed
* [ ] Feature works locally
* [ ] Existing functionality still works
* [ ] Supabase changes are verified
* [ ] CRM changes persist correctly
* [ ] Email changes are tested safely
* [ ] `npm run lint` passes
* [ ] `npm run build` passes
* [ ] Production-sensitive functionality was not accidentally triggered
* [ ] Documentation is updated when required

---

# 31. Project Principle

The ProBitian development environment should preserve the same core architecture used by the production application:

```text
React
  ↓
Vite
  ↓
Node.js / Express
  ↓
Supabase PostgreSQL
  +
Supabase Storage
  +
Gmail SMTP
  +
External Analytics / AI Services
```

The most important production principle is:

> **Supabase PostgreSQL is the authoritative source of truth for persistent application data.**

Development changes should preserve this architecture and should not introduce temporary browser or filesystem persistence as a replacement for the production database.

```
```
