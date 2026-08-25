````markdown
# Lead Outreach Campaigns

The ProBitian Admin Control Center provides a dedicated **Lead Outreach Campaigns** module for sending targeted, personalized email campaigns to selected B2B leads from the Lead CRM.

The campaign system is designed specifically for Power BI consulting and B2B business development outreach.

---

## Overview

The Lead Outreach Campaign workflow is:

```text
Lead CRM
   ↓
Select Target Leads
   ↓
Create Outreach Campaign
   ↓
Select Recipients
   ↓
Write / Select Email Template
   ↓
Add Personalization Variables
   ↓
Preview Email
   ↓
Send Test Email
   ↓
Review Campaign
   ↓
Send Campaign
   ↓
SMTP / Gmail
   ↓
Recipient
   ↓
Campaign Delivery Log
   ↓
Lead Status / Outreach History
````

Campaign data and delivery records are persisted in the production Supabase database.

---

# Where to Find Lead Outreach Campaigns

Open:

```text
Admin Portal
→ Lead Outreach & CRM
→ Lead Outreach Campaigns
```

The module provides access to:

* Existing campaigns
* Campaign creation
* Campaign status
* Recipient information
* Delivery results
* Test email functionality
* Campaign history

---

# Campaign Types

The system supports targeted B2B outreach campaigns for different Power BI use cases.

Typical campaign categories include:

### Executive Power BI Analytics

Designed for business owners, directors, and senior management.

Typical use cases:

* Management dashboards
* Executive MIS
* Sales performance
* Business KPIs
* Financial reporting
* Management visibility

---

### Manufacturing Analytics

Designed for manufacturing and industrial companies.

Typical use cases:

* OEE dashboards
* Production monitoring
* Downtime analysis
* Scrap analysis
* Machine performance
* Production MIS
* Inventory analytics

---

### Sales & Revenue Analytics

Designed for companies that need better sales visibility.

Typical use cases:

* Sales dashboards
* Region-wise sales
* Product performance
* Customer performance
* Sales targets
* Revenue trends

---

### Finance & Management Reporting

Typical use cases:

* P&L reporting
* Expense analysis
* Revenue reporting
* Margin analysis
* Financial dashboards
* Management MIS

---

# Creating a Campaign

## Step 1 — Open Campaigns

Navigate to:

```text
Admin Portal
→ Lead Outreach & CRM
→ Lead Outreach Campaigns
```

---

## Step 2 — Create Campaign

Create a new campaign.

Provide:

```text
Campaign Name
Subject
Preheader
Email Content
```

Example:

```text
Campaign Name:
Indore Manufacturing Power BI Outreach

Subject:
Power BI Dashboard for Manufacturing Operations

Preheader:
Improve production and management visibility with Power BI
```

---

# Campaign Email Content

The email content should be written specifically for the target audience.

A typical B2B Power BI outreach email can contain:

```text
Greeting
↓
Company-specific introduction
↓
Business problem
↓
Power BI solution
↓
Relevant use cases
↓
Expected business benefit
↓
Call to action
↓
Website
↓
Contact / Consultation link
↓
Signature
```

---

# Dynamic Personalization

Campaign emails support dynamic variables.

Variables allow one campaign template to be personalized automatically for every recipient.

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

---

## Company Name

Use:

```text
{{company_name}}
```

Example:

```text
Hi {{company_name}} Team,
```

For a lead from ABC Manufacturing, the result becomes:

```text
Hi ABC Manufacturing Team,
```

---

## Contact Person

Use:

```text
{{contact_person}}
```

Example:

```text
Hi {{contact_person}},
```

Result:

```text
Hi Rajesh,
```

---

## First Name

Use:

```text
{{first_name}}
```

This can be used for a more natural greeting.

Example:

```text
Hi {{first_name}},
```

---

## Industry

Use:

```text
{{industry}}
```

Example:

```text
We work with businesses in the {{industry}} sector to improve reporting and operational visibility.
```

---

## Location

Use:

```text
{{location}}
```

Example:

```text
We are currently working with businesses across {{location}}.
```

---

## Power BI Use Case

Use:

```text
{{powerbi_use_case}}
```

Example:

```text
Based on your business profile, a {{powerbi_use_case}} could help improve management visibility.
```

---

# Safe Variable Fallbacks

If a lead does not contain a particular field, the system uses safe fallback values where configured.

For example:

```text
{{company_name}}
```

can fall back to:

```text
your company
```

Similarly, missing contact information should not result in broken email content.

The system also removes remaining unsupported/unresolved template tokens before sending.

This prevents emails containing raw text such as:

```text
{{company_name}}
```

from accidentally reaching a recipient.

---

# Example Personalized Email

Campaign template:

```text
Hi {{contact_person}},

I was looking at {{company_name}} and noticed that businesses in the {{industry}} sector often manage large amounts of operational and sales data across different systems.

We help businesses build Power BI dashboards for areas such as:

• Sales performance
• Production monitoring
• Inventory
• Management MIS
• Operational KPIs

For {{company_name}}, a {{powerbi_use_case}} could provide management with a single view of the most important KPIs.

If this is something your team is currently exploring, I would be happy to discuss a small Power BI proof of concept.

Website:
https://probitian.ai.studio/

Contact:
https://probitian.ai.studio/#/contact

Regards,
Shivam
ProBitian
```

The same campaign can automatically become personalized for each lead.

---

# Live Campaign Preview

The campaign manager provides a preview of the email before sending.

The preview should be checked using real lead information to confirm:

* Personalization
* Formatting
* Company name
* Contact name
* Use case
* Links
* Signature
* Mobile layout
* Desktop layout

---

# Preview as Lead

The **Preview as Lead** functionality allows the administrator to select a lead and see how the final email will look.

Example:

```text
Template:

Hi {{contact_person}},

We can help {{company_name}} build a
{{powerbi_use_case}}.
```

Preview:

```text
Hi Rajesh,

We can help ABC Manufacturing build a
Production & OEE Dashboard.
```

This makes it possible to verify personalization before sending the campaign.

---

# Test Email

Never send a new campaign to production leads before testing it.

Use the campaign's **Test Email** functionality.

The test email should be sent only to an authorized test address.

Recommended testing flow:

```text
Create Campaign
      ↓
Add Template
      ↓
Select Test Lead / Sample Data
      ↓
Send Test Email
      ↓
Check Inbox
      ↓
Check Links
      ↓
Check Mobile Rendering
      ↓
Check Personalization
      ↓
Approve Campaign
```

---

# Production Website Links

All campaign templates should use the production ProBitian website.

### Website

```text
https://probitian.ai.studio/
```

### Contact / Consultation

```text
https://probitian.ai.studio/#/contact
```

### Projects / Case Studies

```text
https://probitian.ai.studio/#/projects
```

Do not use development or outdated website URLs in production campaigns.

---

# Recipient Selection

Campaigns should be targeted rather than blindly sent to the entire CRM.

Recipients can be selected using CRM criteria such as:

```text
Lead Priority
Lead Status
Industry
Selected Leads
```

The preferred workflow is:

```text
Lead CRM
↓
Select specific leads
↓
Launch Outreach
↓
Campaign
```

---

# Selective Outreach

The system supports targeted outreach to selected leads.

Example:

```text
Selected Leads:

✓ ABC Manufacturing
✓ XYZ Packaging
✓ MP Industrial Systems

Not Selected:

□ Central Pharma
□ Indore Retail Group
```

Only the selected recipients should be added to the campaign.

---

# Lead Status Filtering

Campaign targeting can use lead status.

Examples:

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

---

# Safety Exclusions

The campaign system automatically excludes leads that should not receive outreach.

The following statuses are excluded from normal campaign sending:

```text
Do Not Contact
Bounced
```

This prevents accidental outreach to known invalid or restricted recipients.

---

# Duplicate Send Protection

The campaign system tracks recipients using:

```text
campaign_leads
```

Before sending, the system checks whether the recipient has already been successfully sent the same campaign.

If the campaign has already been delivered to that lead:

```text
Existing Sent Record
        ↓
Skip Recipient
```

This prevents accidental duplicate sends.

---

# Multi-Campaign Support

A lead can participate in different campaigns.

For example:

```text
Lead: ABC Manufacturing

Campaign 1:
Manufacturing Power BI Dashboard

Campaign 2:
OEE Analytics Proposal
```

The system prevents duplicate sending of the same campaign to the same lead while allowing legitimate engagement with different campaigns.

---

# Campaign Status

Campaigns can move through states such as:

```text
Draft
↓
Sending
↓
Sent
```

Other possible outcomes include:

```text
Partially Sent
Failed
```

---

# Campaign Statistics

Campaign records maintain delivery statistics such as:

```text
Total Recipients
Successful Count
Failed Count
Sent At
Campaign Status
```

Example:

```text
Campaign:
Indore Manufacturing Outreach

Total Recipients: 25
Successful: 23
Failed: 2
Status: Partially Sent
```

---

# Recipient Delivery Tracking

Individual recipient activity is stored in:

```text
public.campaign_leads
```

The record can contain information such as:

```text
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

This provides campaign-level and recipient-level traceability.

---

# Supabase Persistence

Campaign data is stored in:

```text
public.lead_campaigns
```

Recipient delivery records are stored in:

```text
public.campaign_leads
```

Lead information is stored in:

```text
public.leads
```

The relationship is:

```text
public.leads
        │
        │ lead_id
        ↓
public.campaign_leads
        ↑
        │ campaign_id
        │
public.lead_campaigns
```

---

# Database Relationship

Every campaign recipient should have a valid relationship.

```text
campaign_leads.campaign_id
        ↓
lead_campaigns.id
```

And when a lead is associated:

```text
campaign_leads.lead_id
        ↓
leads.id
```

This allows the system to maintain a complete outreach history.

---

# Email Delivery

Production campaign emails are sent through the configured SMTP email service.

The system uses the server-side email configuration.

Sensitive SMTP credentials must remain server-side and must never be exposed in:

```text
Frontend JavaScript
React state
Browser localStorage
sessionStorage
Public GitHub repository
```

---

# Campaign Safety

Before sending a production campaign:

### Verify Recipients

```text
✓ Correct leads selected
✓ Correct email addresses
✓ No Do Not Contact leads
✓ No bounced leads
✓ No unintended newsletter subscribers
```

### Verify Content

```text
✓ Correct subject
✓ Correct company personalization
✓ Correct contact name
✓ Correct Power BI use case
✓ Correct website
✓ Correct contact page
✓ Correct signature
```

### Verify Test Email

```text
✓ Test email received
✓ Links work
✓ Formatting works
✓ Mobile layout works
✓ No {{variables}} remain
```

---

# Recommended B2B Outreach Strategy

Avoid sending the same generic email to every company.

Instead, segment campaigns by business problem.

Example:

```text
Manufacturing
        ↓
OEE / Production / Downtime

Packaging
        ↓
Production / Inventory / Sales

Pharma
        ↓
Batch / Quality / Compliance

Retail
        ↓
Sales / Inventory / Customer Analytics

Finance
        ↓
P&L / Revenue / Management MIS
```

This produces more relevant outreach.

---

# Recommended Campaign Structure

A strong Power BI campaign can follow this structure:

```text
Subject
↓
Personalized Greeting
↓
Why You Are Contacting Them
↓
Specific Business Problem
↓
Relevant Power BI Solution
↓
Example Dashboard / KPI
↓
Business Benefit
↓
Low-Friction Call To Action
↓
Website
↓
Contact Link
↓
Signature
```

---

# Example Campaign

### Campaign Name

```text
Pithampur Manufacturing Power BI Outreach
```

### Subject

```text
Power BI dashboards for {{company_name}}
```

### Email

```text
Hi {{contact_person}},

I came across {{company_name}} and noticed that you operate in the {{industry}} space in {{location}}.

For manufacturing businesses, management teams often need a clearer view of production, sales, inventory and operational KPIs without manually combining multiple Excel reports.

We help businesses build Power BI dashboards that bring these metrics together in a single management view.

For {{company_name}}, a {{powerbi_use_case}} could be a practical starting point.

If this is something your team is currently exploring, I would be happy to discuss the requirement and suggest a small proof of concept.

Website:
https://probitian.ai.studio/

Contact / Consultation:
https://probitian.ai.studio/#/contact

Regards,

Shivam
ProBitian
```

---

# Campaign Follow-Up

Campaigns can be combined with the **Automated Email Sequence** system when multiple follow-ups are required.

For example:

```text
Initial Campaign
      ↓
Wait
      ↓
Follow-up Email
      ↓
Wait
      ↓
Value / Case Study Email
      ↓
Wait
      ↓
Final Follow-up
```

The automated sequence system should stop outreach when a lead reaches an appropriate terminal status such as:

```text
Replied
Interested
Demo Requested
Converted
Not Interested
Do Not Contact
Bounced
```

---

# Campaign vs Email Sequence

| Feature              | Campaign         | Email Sequence       |
| -------------------- | ---------------- | -------------------- |
| One-time outreach    | Yes              | No                   |
| Multiple follow-ups  | Manual           | Yes                  |
| Select leads         | Yes              | Yes                  |
| Personalization      | Yes              | Yes                  |
| Dynamic variables    | Yes              | Yes                  |
| Scheduled follow-ups | No / limited     | Yes                  |
| Automatic worker     | No               | Yes                  |
| Stop on reply/status | Campaign safety  | Yes                  |
| Best for             | Initial outreach | Follow-up automation |

---

# Recommended Workflow

For normal B2B Power BI prospecting:

```text
1. Find Lead
      ↓
2. Add Lead to CRM
      ↓
3. Verify Email
      ↓
4. Define Power BI Use Case
      ↓
5. Assign Priority
      ↓
6. Select Target Leads
      ↓
7. Create Outreach Campaign
      ↓
8. Personalize Email
      ↓
9. Preview
      ↓
10. Send Test Email
      ↓
11. Verify Test
      ↓
12. Send Campaign
      ↓
13. Monitor Delivery
      ↓
14. Track Lead Status
      ↓
15. Start Follow-up Sequence if required
```

---

# Campaign Checklist

Before sending:

* [ ] Campaign name is correct
* [ ] Subject is relevant
* [ ] Correct recipients selected
* [ ] No Do Not Contact leads
* [ ] No bounced leads
* [ ] Company personalization verified
* [ ] Contact personalization verified
* [ ] Power BI use case verified
* [ ] Website URL verified
* [ ] Contact URL verified
* [ ] Test email sent
* [ ] Test email received
* [ ] Links tested
* [ ] No unresolved `{{variables}}`
* [ ] Campaign reviewed before production send

---

# Production URLs

### ProBitian Website

```text
https://probitian.ai.studio/
```

### Contact / Consultation

```text
https://probitian.ai.studio/#/contact
```

### Projects / Case Studies

```text
https://probitian.ai.studio/#/projects
```

---

# Quick Reference

| Action            | Location                                      |
| ----------------- | --------------------------------------------- |
| View Campaigns    | Lead Outreach & CRM → Lead Outreach Campaigns |
| Create Campaign   | Lead Outreach Campaigns → Create Campaign     |
| Select Leads      | B2B Leads CRM                                 |
| Preview Email     | Campaign Editor                               |
| Send Test         | Campaign Editor → Test Email                  |
| Send Campaign     | Campaign Editor → Send                        |
| View Lead History | B2B Lead CRM → Lead Drawer                    |
| Manage Sequences  | Lead Outreach & CRM → Email Sequences         |
| Lead Database     | Supabase → `public.leads`                     |
| Campaign Database | Supabase → `public.lead_campaigns`            |
| Delivery Database | Supabase → `public.campaign_leads`            |

```
```
