# ProBitian

> Business Intelligence and Data Analytics platform for learning, portfolio development, and professional analytics workflows.

## Welcome to ProBitian

ProBitian is a full-stack Business Intelligence and Data Analytics platform built for Data Analysts, BI Developers, Analytics Engineers, and aspiring data professionals.

The platform combines:

- Power BI learning resources
- SQL and Excel learning
- Python and Microsoft Fabric content
- Portfolio projects
- Technical articles
- YouTube tutorials
- Business Intelligence dashboards
- Contact and consultation services
- B2B Lead CRM
- Lead Outreach Campaigns
- Automated Email Sequences
- Admin Control Center

---

## Official Links

| Resource | Link |
|---|---|
| Website | https://probitian.ai.studio/ |
| Contact | https://probitian.ai.studio/#/contact |
| Projects | https://probitian.ai.studio/#/projects |
| GitHub | https://github.com/Sibbu12997/Probitian |

---

## Platform Architecture

```text
                         PROBITIAN
                             │
              ┌──────────────┴──────────────┐
              │                             │
        Public Website                Admin Portal
              │                             │
              └──────────────┬──────────────┘
                             │
                       Backend API
                             │
                    ┌────────┴────────┐
                    │                 │
              Supabase DB       Supabase Storage
                    │
             PostgreSQL Database
                    │
        ┌───────────┼────────────┐
        │           │            │
      Content      CRM       Campaigns
        │           │            │
        │       Lead Sequences   │
        │           │            │
        └───────────┴────────────┘
                    │
                Gmail SMTP
Main Platform Areas
Public Website
Home
Learning
Projects
Blog
YouTube
About
Contact
Learning & Content

ProBitian provides resources around:

Power BI
DAX
Data Modeling
SQL
Excel
Python
Microsoft Fabric
Data Analytics
Business Intelligence
Dashboard Development
Portfolio & Projects

The platform showcases practical Business Intelligence and Data Analytics projects designed around real-world business scenarios.

Projects can include:

Power BI dashboards
Business reports
Data analysis
KPI reporting
Data modeling
SQL analytics
Business intelligence solutions
Admin Control Center

The Admin Control Center is the internal management system used to operate the ProBitian platform.

It provides centralized management for website content, users, communication, B2B leads, campaigns, and automated outreach.

Major Admin Modules
Dashboard
Content Management
Projects
Blog
Courses
Videos / YouTube
Media Library
Contact Messages
Subscribers
Email Campaigns
B2B Leads CRM
Email Sequences
Lead Outreach Campaigns
Website Settings
SEO
Legal & Policies
Backup & Maintenance
B2B Lead CRM

The B2B Lead CRM is designed for managing potential business clients for ProBitian's Power BI and Business Intelligence services.

Lead Information

Each lead can contain:

Company Name
Industry
Location
Contact Person
Email
Phone
LinkedIn
Power BI Use Case
Lead Priority
Lead Status
Follow-up Date
Internal Notes
Lead Priorities
High
Medium
Low
Lead Statuses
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
Lead Import

Leads can be added manually or imported through CSV.

CSV Workflow
CSV File
   ↓
Admin Portal
   ↓
CSV Parser
   ↓
Validation
   ↓
Duplicate Detection
   ↓
POST /api/admin/leads/import
   ↓
Supabase PostgreSQL
   ↓
public.leads
   ↓
Lead CRM

CSV import supports:

Header aliases
Quoted CSV fields
Email validation
Duplicate detection
Skip duplicate mode
Update duplicate mode
Import validation reporting
Lead Outreach Campaigns

Lead Outreach Campaigns allow selected B2B leads to receive personalized email campaigns.

Campaign Workflow
B2B Leads
    ↓
Select Leads
    ↓
Create Campaign
    ↓
Choose Template
    ↓
Personalize Content
    ↓
Preview
    ↓
Test Email
    ↓
Send
    ↓
Delivery Tracking

Campaigns support dynamic lead variables such as:

{{company_name}}
{{contact_person}}
{{first_name}}
{{industry}}
{{location}}
{{powerbi_use_case}}
{{phone}}
{{linkedin}}
{{lead_priority}}

Variables are replaced with the corresponding lead information before sending.

Automated Email Sequences

Email Sequences allow selected leads to receive multiple personalized emails over time.

Selective Enrollment

Only leads explicitly selected by the administrator are enrolled.

Lead CRM
   ↓
Select Specific Leads
   ↓
Start Email Sequence
   ↓
Enrollment Confirmation
   ↓
Sequence Starts

The system does not automatically enroll the entire CRM.

Sequence Structure

A sequence can contain multiple steps.

Example:

Step 1
Initial Introduction
Day 0
     ↓
Step 2
Follow-up
After 2 Days
     ↓
Step 3
Value / Case Study
After 4 Days
     ↓
Step 4
Final Follow-up
After 7 Days

Each step can have:

Subject
Email content
Delay
Dynamic variables
Sequence Worker

The sequence worker evaluates scheduled enrollments automatically.

Background Worker
       ↓
Check Due Enrollments
       ↓
Check Lead Status
       ↓
Check Sequence Status
       ↓
Calculate Due Step
       ↓
Personalize Email
       ↓
Send Through SMTP
       ↓
Record Result
       ↓
Schedule Next Step

The worker runs approximately every 60 seconds.

Administrators can also manually trigger:

Process Due Steps Now

Automatic Sequence Stop Rules

Sequences automatically stop when a lead reaches a terminal state.

Terminal statuses include:

Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested

This prevents unnecessary follow-up emails after a prospect has responded or opted out.

CRM Data Architecture

Supabase PostgreSQL is the authoritative production source of truth for CRM and outreach data.

Primary CRM Tables
public.leads

Stores B2B lead information.

public.lead_campaigns

Stores outreach campaign definitions and campaign-level delivery statistics.

public.campaign_leads

Stores the relationship between campaigns and leads and records delivery status.

Campaign Relationships
lead_campaigns
      │
      │ campaign_id
      ↓
campaign_leads
      │
      │ lead_id
      ↓
leads

This allows the system to track:

Which campaign was sent
Which lead received it
Delivery status
Provider message ID
Send timestamp
Errors
Campaign history
Production Persistence

Production CRM data must remain in Supabase PostgreSQL.

The CRM must not depend on:

localStorage
sessionStorage
Local JSON files
Browser state as permanent storage
React state as permanent storage

The production database is the Single Source of Truth.

Admin Portal
     ↓
Backend API
     ↓
Supabase PostgreSQL
     ↓
Authoritative CRM Data

If the database operation fails in production, the application should return an appropriate error instead of silently storing the data locally.

Email Infrastructure

ProBitian uses SMTP for transactional and B2B outreach email delivery.

Email functionality includes:

Test email
Lead outreach campaigns
Automated sequence emails
Delivery tracking
Provider message IDs
Rate limiting
Duplicate-send protection

Production email credentials must remain server-side and must never be exposed to the frontend.

Safety & Outreach Controls

The outreach system includes safeguards to reduce accidental or inappropriate email delivery.

Recipient Protection

The system excludes leads marked:

Do Not Contact
Bounced
Duplicate Protection

Campaign delivery records are checked before sending to prevent accidental duplicate delivery within the same campaign.

A lead may participate in different campaigns, but the same campaign should not repeatedly send the same message to the same lead.

Development & Production Principles

The ProBitian platform follows these principles:

Supabase as the production database
Server-side handling of sensitive credentials
Authenticated Admin API endpoints
Database-backed CRM persistence
Controlled email dispatch
Lead-level delivery tracking
Automated follow-up management
Clear separation between newsletter subscribers and B2B leads
Documentation

Detailed documentation should cover:

Platform Architecture
Admin Control Center
B2B Lead CRM
CSV Import
Lead Outreach Campaigns
Automated Email Sequences
Database Architecture
Database Migrations
Security
Production Deployment
Troubleshooting
Release Checklist
User Guide
Typical B2B Sales Workflow
Find Potential Business
          ↓
Add Lead to CRM
          ↓
Research Business Requirement
          ↓
Set Power BI Use Case
          ↓
Select Lead
          ↓
Create / Select Sequence
          ↓
Send Personalized Introduction
          ↓
Follow-up Automatically
          ↓
Lead Replies
          ↓
Stop Automated Sequence
          ↓
Discovery Call
          ↓
Requirement Gathering
          ↓
Proposal
          ↓
Project
          ↓
Client
ProBitian Business Intelligence Services

Potential B2B services can include:

Power BI Dashboard Development
Power BI Report Automation
DAX Development
Data Modeling
Business KPI Dashboards
Sales Analytics
Finance Dashboards
Inventory Analytics
Manufacturing Analytics
Production/OEE Reporting
Management Reporting
Excel to Power BI Migration
Manual Reporting Automation
Power BI Consulting
Production URLs
Website

https://probitian.ai.studio/

Contact

https://probitian.ai.studio/#/contact

Projects

https://probitian.ai.studio/#/projects

GitHub Repository

https://github.com/Sibbu12997/Probitian

Maintainer

Shivam Singh

Founder & Maintainer — ProBitian

For detailed technical information, see the individual Wiki pages for architecture, database design, CRM, campaigns, sequences, deployment, security, and troubleshooting.