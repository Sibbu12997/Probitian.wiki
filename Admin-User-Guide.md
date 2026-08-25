````markdown
# ProBitian Admin User Guide

## Overview

The ProBitian Admin Control Center is the internal administration interface used to manage the ProBitian website, content, subscribers, communications, B2B leads, outreach campaigns, automated email sequences, media, settings, and administrative operations.

This guide explains how administrators can use the available modules and perform common day-to-day tasks.

---

# 1. Accessing the Admin Portal

Open the ProBitian website and access the administrative area using the configured administrator login.

After successful authentication, the Admin Control Center becomes available.

The admin interface provides access to the available management modules through the navigation menu.

---

# 2. Admin Dashboard

The Dashboard provides an overview of the current platform.

Depending on the configured modules, the dashboard can display information such as:

- B2B Lead count
- Outreach Campaign count
- Website content
- Subscriber information
- Other administrative statistics

Use the dashboard as the starting point for monitoring the platform.

---

# 3. Admin Navigation

The Admin Control Center is organized into functional sections.

```text
Admin Control Center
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
│
└── Backup
````

---

# 4. Managing Projects

## Open Projects

Navigate to:

**Admin Portal → Projects**

The Projects module is used to manage project information displayed on the ProBitian website.

Depending on the available fields, project records may contain:

* Project name
* Description
* Technology
* Images
* Links
* Project information
* Categories
* Other project metadata

## Add a Project

1. Open **Projects**.
2. Select the option to add a project.
3. Enter the required project information.
4. Upload or select required media.
5. Review the information.
6. Save the project.

## Edit a Project

1. Open the Projects module.
2. Locate the project.
3. Open the project.
4. Modify the required information.
5. Save the changes.

---

# 5. Managing Blogs

Navigate to:

**Admin Portal → Blogs**

The Blog module is used to manage website articles.

Typical operations include:

* Create blog posts
* Edit blog posts
* Update titles
* Update content
* Manage images
* Manage categories
* Update publishing information

## Create a Blog

1. Open **Blogs**.
2. Select **Add/Create Blog**.
3. Enter the title.
4. Add the article content.
5. Add the required media and metadata.
6. Review the content.
7. Save/publish according to the available workflow.

---

# 6. Managing Courses

Navigate to:

**Admin Portal → Courses**

The Courses module manages course information used by the website.

Typical workflow:

1. Open **Courses**.
2. Create or select a course.
3. Enter the course information.
4. Add the required content.
5. Review the information.
6. Save the changes.

---

# 7. Managing Videos

Navigate to:

**Admin Portal → Videos**

The Videos module is used to manage video-related website content.

Administrators can add or update available video information and associated content.

---

# 8. Media Library

Navigate to:

**Admin Portal → Media Library**

The Media Library provides centralized access to website media assets.

Use it when you need to:

* Upload media
* Find existing media
* Reuse website assets
* Manage images and other supported files

For frequently used assets such as logos, prefer using the centralized media asset rather than creating duplicate copies.

---

# 9. Messages

Navigate to:

**Admin Portal → Messages**

The Messages module is used to review messages submitted through the website.

Use this section to:

1. Open incoming messages.
2. Review the sender information.
3. Read the submitted message.
4. Identify potential business inquiries.
5. Follow up through the appropriate communication channel.

Business inquiries that become sales prospects can subsequently be added to the B2B Lead CRM.

---

# 10. Subscribers

Navigate to:

**Admin Portal → Subscribers**

The Subscribers module manages newsletter subscribers.

The newsletter subscriber system is separate from the B2B Lead CRM.

Use Subscribers for newsletter communication.

Use B2B Leads CRM for targeted business prospecting.

---

# 11. Newsletter Campaigns

Navigate to:

**Admin Portal → Newsletter Campaigns**

Newsletter campaigns are intended for newsletter subscribers.

Basic workflow:

```text
Subscribers
     │
     ▼
Create Newsletter Campaign
     │
     ▼
Select Newsletter Audience
     │
     ▼
Review Content
     │
     ▼
Send Campaign
```

Do not use the newsletter campaign system as a substitute for the B2B Lead Outreach system.

---

# 12. B2B Leads CRM

Navigate to:

**Admin Portal → Lead Outreach & CRM → B2B Leads CRM**

The B2B Leads CRM is used to manage business prospects.

A lead can contain:

* Company Name
* Industry
* Location
* Contact Person
* Email
* Phone
* LinkedIn
* Power BI Use Case
* Lead Priority
* Status
* Follow-up Date
* Notes

---

# 13. Adding a B2B Lead Manually

To create a lead:

1. Open **B2B Leads CRM**.
2. Select **Add Lead**.
3. Enter the company name.
4. Enter the industry.
5. Enter the location.
6. Enter the contact person if available.
7. Enter the business email.
8. Enter phone information if available.
9. Add LinkedIn information if available.
10. Describe the Power BI use case.
11. Select the lead priority.
12. Select the current status.
13. Add a follow-up date if required.
14. Add internal notes.
15. Save the lead.

The lead is stored in the production database.

---

# 14. Lead Priority

The CRM supports three priority levels:

```text
High
Medium
Low
```

Use priority to determine which prospects should receive attention first.

Example:

```text
High
→ Strong Power BI requirement
→ Decision-maker identified
→ Good business potential

Medium
→ Potential requirement
→ More discovery required

Low
→ Early-stage prospect
→ Limited information
```

---

# 15. Lead Status

The CRM supports multiple lead lifecycle statuses.

Common statuses include:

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

Keep the status updated as the relationship progresses.

---

# 16. Searching Leads

Use the CRM search functionality to locate prospects.

You can search using available lead information such as:

* Company
* Contact
* Email
* Location
* Power BI use case

Use search together with filters when working with a large lead database.

---

# 17. Filtering Leads

Available filters can include:

* Priority
* Status
* Industry
* Follow-up date

Useful views include:

```text
Today's Follow-ups
Overdue
Upcoming
High Priority
Status-based Leads
```

Use these filters to create a daily sales-work queue.

---

# 18. Lead Profile

Open a lead to view the complete lead profile.

The profile can contain:

* Company information
* Contact information
* Business requirement
* Priority
* Status
* Follow-up information
* Internal notes
* Outreach history
* Email sequence information

Use the profile before contacting a prospect so that the outreach is relevant to the actual business requirement.

---

# 19. Importing Leads Through CSV

The CRM supports bulk CSV lead import.

Recommended workflow:

```text
Prepare CSV
     │
     ▼
Upload CSV
     │
     ▼
Validate CSV
     │
     ▼
Check Duplicates
     │
     ▼
Import
     │
     ▼
Refresh CRM
     │
     ▼
Verify Records
```

---

# 20. CSV Format

A basic CSV can contain:

```csv
Company,Industry,Location,Contact Person,Email,Phone,Power BI Use Case,Priority,Status
Example Company,Manufacturing,Indore,John Doe,john@example.com,9999999999,Sales Dashboard,High,Not Contacted
```

Make sure the email address is valid.

Avoid accidentally importing newsletter subscribers as B2B leads unless they are intentionally being treated as business prospects.

---

# 21. CSV Duplicate Handling

The import system supports duplicate detection.

Depending on the configured import option, duplicate records can be:

```text
Skip
```

or

```text
Update
```

Always review the import summary after uploading a large CSV.

Check:

* Imported records
* Updated records
* Skipped records
* Invalid records
* Duplicate records

---

# 22. Selecting Leads for Outreach

The CRM supports lead selection using checkboxes.

Workflow:

```text
B2B Leads CRM
      │
      ▼
Select individual leads
      │
      ▼
Review selected leads
      │
      ├───────────────┐
      ▼               ▼
Campaign          Sequence
```

Only the selected leads should be targeted by the chosen outreach workflow.

---

# 23. Starting a Lead Outreach Campaign

Navigate to:

**Lead Outreach & CRM → Lead Outreach Campaigns**

Create a campaign containing:

* Campaign name
* Subject
* Preheader
* Email content

Use personalization variables where appropriate.

---

# 24. Personalization Variables

Supported lead variables include:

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

Example:

```text
Hello {{contact_person}},

I noticed that {{company_name}} operates in the {{industry}} space.

We help businesses build Power BI reporting solutions around
{{powerbi_use_case}}.
```

When the email is sent, the variables are replaced with the selected lead's information.

---

# 25. Previewing an Outreach Email

Before sending:

1. Create the campaign.
2. Add the subject.
3. Add the email content.
4. Insert personalization variables.
5. Preview the email.
6. Verify the company/contact information.
7. Check all links.
8. Send a test email if required.
9. Review the test email.
10. Only then proceed with the production campaign.

---

# 26. Test Email

Always use the test-email functionality before a major campaign.

The test should verify:

* Subject
* Preheader
* Logo
* Website link
* Contact link
* Personalization
* Formatting
* Mobile layout
* Signature
* Call-to-action buttons

Production leads should not be used as test recipients unless explicitly intended.

---

# 27. Sending a Campaign

Before sending a campaign:

1. Confirm the campaign content.
2. Verify the recipient list.
3. Check lead status.
4. Check lead priority.
5. Confirm `Do Not Contact` leads are excluded.
6. Confirm bounced leads are excluded.
7. Review the campaign preview.
8. Send only after confirming the audience.

Do not send a bulk campaign when the recipient selection has not been reviewed.

---

# 28. Campaign Safety

The outreach system provides safeguards such as:

* Recipient filtering
* Status filtering
* Priority filtering
* Duplicate protection
* `Do Not Contact` exclusion
* Bounced lead exclusion
* Rate limiting
* Batch processing
* Delivery tracking

Use these controls before every production campaign.

---

# 29. Email Sequences

Navigate to:

**Lead Outreach & CRM → Email Sequences**

Email Sequences are used for automated multi-step follow-up.

A sequence can contain multiple email steps.

Example:

```text
Step 1
Initial Outreach
Immediately

        ↓

Step 2
Follow-up
After configured delay

        ↓

Step 3
Final Follow-up
After configured delay
```

---

# 30. Creating an Email Sequence

To create a sequence:

1. Open **Email Sequences**.
2. Create a new sequence.
3. Enter the sequence name.
4. Add the first email step.
5. Configure the delay.
6. Enter the subject.
7. Enter the message.
8. Add personalization variables.
9. Add additional steps if required.
10. Review the sequence.
11. Save the sequence.

---

# 31. Sequence Step Timing

Each sequence step can have a configured interval.

Intervals can be configured using supported:

* Days
* Hours

Example:

```text
Step 1 → Immediately

Step 2 → 2 days later

Step 3 → 5 days later
```

The sequence worker evaluates active enrollments and determines when each step becomes due.

---

# 32. Enrolling Selected Leads in a Sequence

To start a sequence for specific prospects:

1. Open **B2B Leads CRM**.
2. Select the required leads.
3. Click **Start Email Sequence**.
4. Select the desired sequence.
5. Review the selected companies.
6. Review the selected email addresses.
7. Confirm the enrollment.
8. The selected leads become enrolled.

Only the selected leads should be enrolled.

---

# 33. Sequence Eligibility

Before enrollment, review the lead status.

Sequences should not continue for terminal lead statuses such as:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

These statuses are used to stop automated follow-up.

---

# 34. Sequence Worker

The sequence worker automatically checks active sequence enrollments.

The worker:

1. Finds active enrollments.
2. Checks the next scheduled step.
3. Determines whether the step is due.
4. Checks the lead status.
5. Generates the personalized email.
6. Sends the email through the configured SMTP system.
7. Records the delivery result.
8. Schedules the next step.

The worker normally evaluates due steps approximately every 60 seconds.

---

# 35. Process Due Steps Now

The Email Sequences module provides a manual worker trigger:

**Process Due Steps Now**

Use this when you want to immediately evaluate sequence steps that are currently due instead of waiting for the next automatic worker cycle.

---

# 36. Monitoring a Lead's Sequence

Open the lead profile from the CRM.

Sequence information can include:

* Sequence name
* Current step
* Progress
* Next scheduled send
* Enrollment status
* Manual stop option

Use this information to monitor automated follow-up.

---

# 37. Stopping a Sequence

A sequence can be stopped manually from the lead's sequence information.

Use manual stopping when:

* The prospect asks not to be contacted.
* The prospect has already been contacted through another channel.
* The business opportunity is no longer relevant.
* You want to take over communication manually.
* The prospect has converted to another sales stage.

---

# 38. Lead Status and Automated Sequences

Lead status is important because it controls automated follow-up behavior.

For example:

```text
Not Contacted
      │
      ▼
Contacted
      │
      ▼
Replied
      │
      ▼
Sequence Stops
```

Another example:

```text
Not Contacted
      │
      ▼
Sequence Active
      │
      ▼
Interested
      │
      ▼
Sequence Stops
```

This prevents unnecessary automated messages after meaningful engagement.

---

# 39. Follow-up Management

Use the lead's follow-up date to manage manual sales activities.

Useful workflow:

```text
Today's Follow-ups
        │
        ▼
Open Lead
        │
        ▼
Review Outreach History
        │
        ▼
Contact Prospect
        │
        ▼
Update Status
        │
        ▼
Set Next Follow-up
```

---

# 40. Outreach History

The lead profile can display previous outreach information.

Use the history to understand:

* Which campaign was sent
* When it was sent
* Delivery status
* Sequence progress
* Previous outreach activity

Review outreach history before manually contacting a prospect again.

---

# 41. Recommended B2B Outreach Workflow

A practical workflow is:

```text
Research Prospect
       │
       ▼
Add / Import Lead
       │
       ▼
Complete CRM Information
       │
       ▼
Assign Priority
       │
       ▼
Select Relevant Leads
       │
       ▼
Test Outreach
       │
       ▼
Send Initial Campaign
       │
       ▼
Enroll Eligible Leads in Sequence
       │
       ▼
Monitor Responses
       │
       ▼
Update Lead Status
       │
       ▼
Stop Automation When Required
       │
       ▼
Sales Conversation
       │
       ▼
Proposal / Demo
       │
       ▼
Conversion
```

---

# 42. Settings

Navigate to:

**Admin Portal → Settings**

Use Settings to manage the application's available configuration options.

Do not expose or store sensitive credentials in frontend code.

---

# 43. Backup

Navigate to:

**Admin Portal → Backup**

Use the Backup functionality according to the configured backup process.

Production CRM records are persisted in Supabase PostgreSQL.

---

# 44. Production Data Persistence

Production CRM records use Supabase PostgreSQL as the authoritative data source.

The production CRM should not depend on:

```text
localStorage
sessionStorage
React state
Browser cache
Local JSON files
```

The production data flow is:

```text
Admin Portal
      │
      ▼
Backend API
      │
      ▼
Supabase PostgreSQL
      │
      ▼
Persistent CRM Data
```

Important CRM tables include:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

---

# 45. Troubleshooting — Leads Not Appearing

If a newly created lead does not appear:

1. Refresh the CRM.
2. Check the search/filter settings.
3. Verify the lead was successfully saved.
4. Check the backend/API response.
5. Verify the record exists in Supabase.
6. Check the browser/server console for errors.

Do not assume that a record was saved merely because the frontend displayed it temporarily.

---

# 46. Troubleshooting — CSV Import

If CSV records are not appearing:

1. Check that the CSV headers are valid.
2. Check email addresses.
3. Check quotation and comma formatting.
4. Check for duplicate email addresses.
5. Review the import result.
6. Refresh the CRM.
7. Verify the records in Supabase.
8. Check the server response if the import failed.

The import flow should persist records to the production database rather than relying on frontend state.

---

# 47. Troubleshooting — Email Sequence Not Sending

If a due sequence email does not send:

1. Open Email Sequences.
2. Check the enrollment status.
3. Check the next scheduled send time.
4. Check the lead's current status.
5. Verify the lead has a valid email.
6. Use **Process Due Steps Now**.
7. Review the delivery result.
8. Check SMTP configuration if the send continues to fail.

Remember that terminal lead statuses automatically stop sequences.

---

# 48. Troubleshooting — Campaign Not Sending

If a campaign does not send:

1. Check the campaign status.
2. Verify that recipients were selected.
3. Check recipient email addresses.
4. Confirm that recipients are not `Do Not Contact`.
5. Confirm that recipients are not `Bounced`.
6. Check duplicate-send protection.
7. Send a test email.
8. Review the server/email delivery response.

Never bypass recipient safety controls simply to force a campaign to send.

---

# 49. Email Testing Procedure

Before a production outreach campaign:

```text
Create Campaign
      │
      ▼
Add Test Content
      │
      ▼
Send Test Email
      │
      ▼
Check Inbox
      │
      ├── Logo
      ├── Subject
      ├── Links
      ├── Personalization
      ├── Contact CTA
      └── Formatting
      │
      ▼
Fix Issues
      │
      ▼
Review Recipients
      │
      ▼
Production Send
```

---

# 50. Recommended Daily Admin Routine

For B2B lead generation and outreach:

### Morning

1. Open Dashboard.
2. Check new leads.
3. Check today's follow-ups.
4. Check overdue leads.
5. Review replies and interested leads.
6. Update lead statuses.

### During Outreach

1. Research selected prospects.
2. Update CRM information.
3. Select relevant leads.
4. Prepare campaign or sequence.
5. Test the email.
6. Review recipients.
7. Start outreach.

### End of Day

1. Review contacted leads.
2. Update statuses.
3. Add notes.
4. Set follow-up dates.
5. Check active sequences.
6. Stop automation where required.

---

# 51. Lead Management Best Practices

Keep the CRM clean and actionable.

Recommended practices:

* Use accurate company information.
* Use verified business email addresses.
* Keep contact information updated.
* Add a meaningful Power BI use case.
* Assign realistic priorities.
* Update statuses immediately after interactions.
* Add useful internal notes.
* Set follow-up dates.
* Avoid duplicate leads.
* Respect `Do Not Contact` requests.

---

# 52. Email Outreach Best Practices

Before contacting a business prospect:

* Understand the company's likely requirement.
* Personalize the message.
* Keep the first email concise.
* Clearly explain the value of Power BI.
* Use the appropriate call-to-action.
* Verify the website and contact links.
* Test the email before sending.
* Avoid unnecessary bulk outreach.
* Monitor replies.
* Stop automated sequences when the prospect responds.

---

# 53. CRM Status Lifecycle

A typical sales lifecycle can look like:

```text
Not Contacted
      │
      ▼
Contacted
      │
      ▼
Opened
      │
      ▼
Replied
      │
      ▼
Interested
      │
      ▼
Demo Requested
      │
      ▼
Proposal Sent
      │
      ▼
Converted
```

Alternative outcomes:

```text
Contacted
   ├── Not Interested
   ├── Do Not Contact
   └── Bounced
```

Keep the CRM status aligned with the actual relationship.

---

# 54. Security Guidelines

Administrators should:

* Keep admin credentials private.
* Never share SMTP credentials.
* Never expose database secrets.
* Use authenticated admin access.
* Review recipient lists before sending.
* Avoid exporting sensitive information unnecessarily.
* Do not send confidential information through outreach emails.
* Use `Do Not Contact` appropriately.

---

# 55. Production Safety Checklist

Before a production email campaign:

```text
[ ] Correct campaign selected
[ ] Correct subject
[ ] Correct email content
[ ] Correct website URL
[ ] Correct contact URL
[ ] Correct logo
[ ] Personalization verified
[ ] Test email reviewed
[ ] Recipient list reviewed
[ ] Duplicate protection checked
[ ] Do Not Contact leads excluded
[ ] Bounced leads excluded
[ ] Campaign purpose verified
[ ] Send action confirmed
```

---

# 56. Quick Reference

| Task                          | Admin Location                 |
| ----------------------------- | ------------------------------ |
| View dashboard                | Dashboard                      |
| Manage projects               | Projects                       |
| Manage blogs                  | Blogs                          |
| Manage courses                | Courses                        |
| Manage videos                 | Videos                         |
| Manage media                  | Media Library                  |
| Review messages               | Messages                       |
| Manage newsletter subscribers | Subscribers                    |
| Create newsletter campaign    | Newsletter Campaigns           |
| Add B2B lead                  | B2B Leads CRM                  |
| Import leads                  | B2B Leads CRM                  |
| Search/filter leads           | B2B Leads CRM                  |
| Send targeted outreach        | Lead Outreach Campaigns        |
| Create automated sequence     | Email Sequences                |
| Enroll selected leads         | B2B Leads CRM                  |
| Stop sequence                 | Lead Profile / Email Sequences |
| Process due sequence steps    | Email Sequences                |
| Application configuration     | Settings                       |
| Backup operations             | Backup                         |

---

# 57. Final Operating Principle

The ProBitian Admin Control Center should be used as the central operational interface for managing the platform.

For B2B sales activity, follow this principle:

```text
CRM
 ↓
Select
 ↓
Personalize
 ↓
Test
 ↓
Send
 ↓
Monitor
 ↓
Update Status
 ↓
Follow Up
 ↓
Convert
```

Use targeted outreach rather than indiscriminate bulk communication, keep lead information accurate, and always verify production recipients before sending emails.

```
```
