# Campaign Management

## Overview

Campaign Management is the ProBitian Admin Control Center module used to create, manage, monitor, and send email campaigns to subscribers and B2B leads.

The system supports two separate email workflows:

1. **Subscriber / Newsletter Campaigns**
2. **B2B Lead Outreach Campaigns**

These workflows remain logically separated to prevent accidental communication between newsletter subscribers and business prospects.

---

## Campaign Types

### 1. Newsletter Campaigns

Newsletter campaigns are designed for ProBitian website subscribers.

Typical use cases:

* Product updates
* New features
* Blog announcements
* Educational content
* Company announcements
* Promotional communication

Newsletter campaigns use the existing subscriber campaign infrastructure.

### 2. B2B Lead Campaigns

B2B campaigns are designed specifically for prospects stored in the **Lead CRM**.

Typical use cases:

* Power BI consulting outreach
* Dashboard development proposals
* Business Intelligence automation
* Manufacturing analytics
* Sales and financial reporting
* Data analytics consulting
* Power BI assessment or discovery calls

B2B campaigns use the dedicated CRM database:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

---

# Newsletter Campaign Management

## Creating a Campaign

Navigate to:

```text
Admin Control Center
    ↓
Campaigns
    ↓
Create Campaign
```

Provide the required campaign information:

* Campaign name
* Email subject
* Preheader
* Email content
* Target audience

The campaign is initially saved as a draft.

---

## Campaign Status

A campaign can move through the following states:

```text
Draft
  ↓
Sending
  ↓
Sent
```

If only part of the audience receives the message:

```text
Sending
  ↓
Partially Sent
```

If the campaign fails:

```text
Sending
  ↓
Failed
```

---

# B2B Lead Campaign Management

B2B campaigns are managed separately from newsletter campaigns.

Navigate to:

```text
Admin Control Center
    ↓
Lead Outreach & CRM
    ↓
Lead Outreach Campaigns
```

The campaign manager allows administrators to create targeted outreach campaigns using CRM lead information.

---

## Creating a B2B Campaign

A campaign can contain:

* Campaign name
* Subject
* Preheader
* HTML email content
* Target leads
* Lead priority
* Lead status

Example:

```text
Campaign:
Manufacturing Power BI Outreach

Subject:
Power BI Analytics for {{company_name}}

Target:
High Priority
+
Not Contacted
```

---

# Lead Targeting

Administrators can select which leads should receive a campaign.

Targeting can be based on:

* Lead priority
* Lead status
* Individual lead selection
* CRM filters

For example:

```text
Priority:
High

Status:
Not Contacted

Industry:
Manufacturing
```

Only matching leads should be included in the campaign.

---

# Dynamic Lead Personalization

B2B campaign emails support dynamic CRM variables.

Example:

```text
Hello {{contact_person}},

I was looking at {{company_name}} and noticed that
Power BI could potentially help with {{powerbi_use_case}}.

We help businesses build automated Power BI dashboards
for sales, operations and management reporting.
```

During sending, variables are replaced using the selected lead's CRM data.

---

## Supported Variables

Common variables include:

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

```text
{{company_name}}
```

can become:

```text
ABC Manufacturing Pvt Ltd
```

---

# Email Preview

Before sending a campaign, administrators can preview the email using actual lead information.

The preview helps verify:

* Personalization
* Subject
* Formatting
* Company name
* Contact person
* Power BI use case
* Links
* Contact information
* Call-to-action buttons

Any unresolved personalization variables should be removed or replaced by their configured fallback values before delivery.

---

# Campaign Website Links

B2B campaign templates should use the current ProBitian production URLs.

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

These URLs should be verified whenever email templates are updated.

---

# Test Email

Before sending a campaign to real prospects, administrators should use the available test-email functionality.

The test email should be sent only to an authorized internal test address.

Recommended workflow:

```text
Create Campaign
      ↓
Add Template
      ↓
Preview
      ↓
Send Test Email
      ↓
Check Email
      ↓
Verify Links
      ↓
Verify Personalization
      ↓
Approve Campaign
```

Do not use the production lead list for testing.

---

# Recipient Safety

The campaign system includes recipient protection mechanisms.

Leads with the following statuses must not receive normal outreach:

```text
Do Not Contact
Bounced
Not Interested
```

Sequence-specific terminal statuses can also stop automated follow-up:

```text
Replied
Interested
Demo Requested
Converted
```

This prevents unnecessary or unwanted follow-up communication.

---

# Duplicate Send Protection

B2B campaign delivery uses `campaign_leads` to track campaign recipients.

The relationship is:

```text
lead_campaigns
       │
       │ campaign_id
       ↓
campaign_leads
       │
       │ lead_id
       ↓
     leads
```

Before sending, the system checks whether the lead has already been successfully processed for that campaign.

This prevents accidental duplicate sends.

A lead can still participate in different campaigns when appropriate.

Example:

```text
Campaign A → Lead 1 → Sent
Campaign A → Lead 1 → Blocked

Campaign B → Lead 1 → Allowed
```

---

# Campaign Delivery Tracking

Each campaign recipient can have a delivery record.

Tracked information includes:

* Campaign ID
* Lead ID
* Lead email
* Lead company
* Delivery status
* Provider message ID
* Error message
* Sent timestamp

Possible recipient states include:

```text
Pending
Sent
Failed
Opened
Clicked
Bounced
```

---

# Campaign Statistics

Campaigns maintain delivery statistics such as:

```text
Total Recipients
Successful
Failed
```

Example:

```text
Campaign:
Manufacturing Power BI Outreach

Total Recipients: 25
Successful: 23
Failed: 2
```

These statistics allow administrators to quickly understand campaign delivery results.

---

# Campaign Lifecycle

A typical B2B campaign workflow is:

```text
Lead CRM
   ↓
Filter / Select Leads
   ↓
Create Campaign
   ↓
Write Email
   ↓
Add Personalization
   ↓
Preview
   ↓
Send Test
   ↓
Verify Test Email
   ↓
Confirm Recipients
   ↓
Send Campaign
   ↓
Track Delivery
   ↓
Update Lead Status
```

---

# Recommended B2B Outreach Workflow

For Power BI consulting outreach, use a controlled approach.

### Step 1 — Build the Lead List

Import or manually create qualified prospects in the Lead CRM.

### Step 2 — Enrich the Lead

Add:

* Company
* Industry
* Location
* Contact person
* Email
* Phone
* LinkedIn
* Power BI use case
* Priority

### Step 3 — Segment Leads

Example:

```text
Industry = Manufacturing
Priority = High
Status = Not Contacted
```

### Step 4 — Create Campaign

Create a campaign specifically for that segment.

### Step 5 — Personalize

Use CRM variables to make the email relevant to the prospect.

### Step 6 — Test

Send one test email and verify the complete email.

### Step 7 — Review Recipients

Confirm that only the intended leads are selected.

### Step 8 — Send

Send the campaign through the configured SMTP infrastructure.

### Step 9 — Monitor

Review:

* Sent
* Failed
* Opened
* Clicked
* Bounced
* Replies

### Step 10 — Follow Up

Move interested prospects into the appropriate follow-up or automated email sequence.

---

# Campaign vs Email Sequence

Campaigns and sequences serve different purposes.

| Feature              | Campaign          | Email Sequence      |
| -------------------- | ----------------- | ------------------- |
| Purpose              | One-time outreach | Automated follow-up |
| Recipients           | Selected leads    | Enrolled leads      |
| Sending              | Manual            | Automated           |
| Multiple steps       | No                | Yes                 |
| Delay between emails | No                | Yes                 |
| Stop on reply        | Not applicable    | Yes                 |
| Best for             | Initial outreach  | Follow-up           |

Example:

```text
Campaign
   ↓
Initial Power BI Proposal
   ↓
Lead receives email
   ↓
Email Sequence
   ↓
Follow-up #1
   ↓
Follow-up #2
   ↓
Follow-up #3
```

---

# Campaign Safety Checklist

Before sending a production campaign:

* [ ] Correct campaign selected
* [ ] Correct subject
* [ ] Correct email content
* [ ] Personalization verified
* [ ] Website URL verified
* [ ] Contact URL verified
* [ ] Test email received successfully
* [ ] Recipient count reviewed
* [ ] No `Do Not Contact` leads selected
* [ ] No bounced leads selected
* [ ] Duplicate recipients checked
* [ ] Correct SMTP configuration
* [ ] Campaign approved for sending

---

# Production Data Architecture

B2B campaign data is stored in Supabase PostgreSQL.

```text
Supabase
│
├── public.leads
│
├── public.lead_campaigns
│
└── public.campaign_leads
```

Supabase is the authoritative source of truth for B2B campaign data.

Production CRM data must not rely on:

```text
localStorage
sessionStorage
local JSON files
React state
```

---

# Important Safety Rule

**Never send a bulk production campaign while testing.**

Testing should use a controlled internal test address.

Recommended sequence:

```text
Draft
 ↓
Preview
 ↓
Test Email
 ↓
Verify
 ↓
Select Leads
 ↓
Final Recipient Review
 ↓
Send
```

This workflow minimizes accidental emails and helps ensure that every production campaign is correctly targeted.
