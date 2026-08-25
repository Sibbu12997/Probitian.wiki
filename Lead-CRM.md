````markdown
# Lead CRM

## Overview

The ProBitian Lead CRM is the central system for managing B2B prospects and Power BI consulting opportunities.

It allows administrators to:

- Add leads manually
- Import leads through CSV
- Search and filter prospects
- Manage lead information
- Assign priorities
- Track lead status
- Set follow-up dates
- Maintain internal notes
- Review outreach history
- Select leads for targeted campaigns
- Enroll selected leads into automated email sequences
- Monitor sequence progress

Production CRM data is persisted in Supabase PostgreSQL.

---

# 1. Lead CRM Navigation

Open:

**Admin Portal → Lead Outreach & CRM → B2B Leads CRM**

The CRM provides the main interface for managing all B2B prospects.

```text
Lead Outreach & CRM
        │
        ▼
   B2B Leads CRM
        │
        ├── Lead List
        ├── Search & Filters
        ├── Add Lead
        ├── CSV Import
        ├── Lead Selection
        └── Lead Profile
````

---

# 2. Lead Data Structure

Each lead can contain the following information:

| Field             | Description                               |
| ----------------- | ----------------------------------------- |
| Company Name      | Name of the prospect's company            |
| Industry          | Industry or business sector               |
| Location          | City, region, or operating location       |
| Contact Person    | Primary business contact                  |
| Email             | Business email address                    |
| Phone             | Contact phone number                      |
| LinkedIn          | LinkedIn profile or company URL           |
| Power BI Use Case | Potential reporting/analytics requirement |
| Lead Priority     | High, Medium, or Low                      |
| Status            | Current sales/outreach stage              |
| Follow-up Date    | Date for the next follow-up               |
| Notes             | Internal information about the prospect   |
| Created At        | Lead creation timestamp                   |
| Updated At        | Last update timestamp                     |

---

# 3. Adding a Lead Manually

To add a new prospect:

1. Open **B2B Leads CRM**.
2. Select **Add Lead**.
3. Enter the company name.
4. Enter the industry.
5. Enter the location.
6. Enter the contact person.
7. Enter the email address.
8. Add the phone number if available.
9. Add LinkedIn information if available.
10. Enter the Power BI use case.
11. Select lead priority.
12. Select the current lead status.
13. Add a follow-up date if required.
14. Add internal notes.
15. Save the lead.

After saving, the CRM retrieves the lead from the production database.

---

# 4. Lead Priority

Lead priority helps determine which prospects should receive attention first.

Available priorities:

```text
High
Medium
Low
```

### High

Use when the prospect has strong potential, a clear Power BI requirement, or a high-value opportunity.

### Medium

Use when the prospect appears relevant but additional qualification is required.

### Low

Use when the opportunity is uncertain or requires further research.

---

# 5. Lead Status

The CRM supports the following lead statuses:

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

The status should represent the current relationship with the prospect.

---

# 6. Recommended Lead Lifecycle

A typical lead lifecycle is:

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

---

# 7. Searching Leads

The CRM provides lead search functionality.

Search can be used to locate prospects using available information such as:

* Company name
* Contact person
* Email
* Location
* Power BI use case

For large datasets, combine search with filters.

---

# 8. Lead Filters

Available CRM filtering options can include:

* Status
* Priority
* Industry
* Follow-up date

Common operational views include:

```text
Today's Follow-ups
Overdue
Upcoming
High Priority
Status
```

These filters can be used to create a daily sales-work queue.

---

# 9. Today's Follow-ups

Use the **Today's Follow-ups** filter to identify leads requiring action today.

Recommended workflow:

```text
Today's Follow-ups
       │
       ▼
Open Lead
       │
       ▼
Review Previous Outreach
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

# 10. Overdue Leads

Use the **Overdue** filter to find leads whose follow-up date has already passed.

Prioritize these leads before creating new outreach whenever appropriate.

After completing the follow-up:

1. Open the lead.
2. Update the status.
3. Add notes.
4. Set the next follow-up date.

---

# 11. Lead Profile

Clicking a lead opens its profile/drawer.

The profile can provide:

* Company information
* Contact information
* Power BI requirement
* Priority
* Status
* Follow-up date
* Notes
* Outreach history
* Campaign information
* Email sequence information

Review the profile before contacting a prospect.

---

# 12. Editing a Lead

To update a lead:

1. Open the lead.
2. Edit the required information.
3. Update the status or priority if necessary.
4. Update notes.
5. Update the follow-up date.
6. Save the changes.

Keep important changes synchronized with the actual sales relationship.

---

# 13. CSV Import

The Lead CRM supports bulk lead import using CSV files.

The import process is:

```text
CSV File
   │
   ▼
Upload
   │
   ▼
Parse CSV
   │
   ▼
Validate Fields
   │
   ▼
Detect Duplicates
   │
   ▼
Import / Update
   │
   ▼
Supabase
   │
   ▼
Refresh CRM
```

---

# 14. CSV Format

A basic CSV can use:

```csv
Company,Industry,Location,Contact Person,Email,Phone,Power BI Use Case,Priority,Status
Example Company,Manufacturing,Indore,John Doe,john@example.com,9999999999,Sales Dashboard,High,Not Contacted
```

Additional supported CRM fields can also be included.

---

# 15. CSV Header Aliases

The import system supports common header variations.

Examples include:

```text
Company
Organization
Contact
Name
Email
Phone
Mobile
LinkedIn
PowerBI
UseCase
Priority
Status
Follow-up
Notes
```

The importer maps supported aliases to the CRM's standard fields.

---

# 16. CSV Validation

Before records are inserted, the import process validates the uploaded data.

Validation can include:

* Required fields
* Email format
* Supported priority values
* Supported status values
* Field mapping
* Duplicate records

Invalid records should be reviewed in the import result.

---

# 17. Duplicate Leads

Email address is used as an important duplicate identifier.

Depending on the selected import mode:

```text
Skip Duplicate
```

or

```text
Update Duplicate
```

can be used.

### Skip

Existing records are left unchanged.

### Update

Existing records can be updated with the imported information.

---

# 18. Import Result

After a CSV import, review the import summary.

The result can show:

```text
Imported
Updated
Skipped
Invalid
```

After importing, refresh the CRM and verify the records.

---

# 19. Production Persistence

The production CRM uses Supabase PostgreSQL as the authoritative source of truth.

The main CRM tables are:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The normal production data flow is:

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
CRM
```

CRM records should not depend on:

```text
localStorage
sessionStorage
React state
Browser cache
Local JSON files
```

---

# 20. Selecting Leads

The CRM supports selecting individual leads using checkboxes.

This allows administrators to perform targeted actions.

Example:

```text
Lead A     ☑
Lead B     ☐
Lead C     ☑
Lead D     ☐
Lead E     ☑
```

Only selected leads are targeted.

---

# 21. Starting Lead Outreach

After selecting leads, the administrator can launch an outreach action.

The selected leads can be targeted for:

* Lead Outreach Campaign
* Email Sequence

Before proceeding, review:

* Company names
* Contact emails
* Lead status
* Lead priority
* Number of selected recipients

---

# 22. Lead Outreach Campaign

For a one-time outreach campaign:

```text
Select Leads
     │
     ▼
Launch Campaign
     │
     ▼
Create / Select Campaign
     │
     ▼
Review Recipients
     │
     ▼
Test Email
     │
     ▼
Send
```

Use campaigns when the selected leads should receive the same outreach campaign at a controlled point in time.

---

# 23. Automated Email Sequence

For automated multi-step follow-up:

```text
Select Leads
     │
     ▼
Start Email Sequence
     │
     ▼
Select Sequence
     │
     ▼
Review Leads
     │
     ▼
Confirm Enrollment
     │
     ▼
Sequence Worker
     │
     ▼
Automated Follow-up
```

Only explicitly selected leads should be enrolled.

---

# 24. Lead Eligibility for Sequences

Before enrolling a lead, verify the current status.

Automated sequences stop for terminal statuses such as:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

This prevents inappropriate follow-up after the prospect has responded, converted, opted out, or become undeliverable.

---

# 25. Power BI Use Case

The **Power BI Use Case** field is one of the most important fields for personalized B2B outreach.

Examples:

```text
Sales Dashboard
Production Dashboard
OEE Monitoring
Inventory Dashboard
Financial Reporting
Management MIS
Procurement Analytics
Supply Chain Analytics
Customer Analytics
```

Use this field to describe the likely business problem rather than simply writing:

```text
Power BI
```

A more useful entry would be:

```text
Production OEE and downtime reporting
```

---

# 26. Lead Notes

Use internal notes to record useful information that helps with future follow-ups.

Examples:

```text
Interested in production reporting.
Currently using Excel for monthly MIS.
Decision maker requested a demo.
Follow up next Monday.
```

Avoid storing unnecessary sensitive information.

---

# 27. Follow-up Date

The follow-up date identifies when the next manual action should occur.

Example:

```text
Initial Outreach
      │
      ▼
Follow-up Date
      │
      ▼
Contact Prospect
      │
      ▼
Update Lead
      │
      ▼
Next Follow-up
```

Always update the follow-up date after completing a meaningful sales interaction.

---

# 28. Outreach History

The lead profile can show previous outreach activity.

Use it to determine:

* Which campaign was sent
* Previous email activity
* Delivery status
* Sequence progress
* Previous communication attempts

Always check outreach history before sending another manual message.

---

# 29. Duplicate Send Protection

The outreach system contains duplicate-send protection.

A campaign tracks recipient activity through:

```text
public.campaign_leads
```

The system can identify recipients that have already received the same campaign and prevent accidental duplicate sends.

---

# 30. Do Not Contact

Use:

**Do Not Contact**

when a prospect should not receive further outreach.

This status is important because it is also used as an automated outreach exclusion.

Do not manually override this safeguard without a valid business reason and appropriate authorization.

---

# 31. Bounced Leads

A bounced lead represents an email delivery problem.

Bounced leads should not continue receiving automated outreach.

Verify the email address before changing the lead's status.

---

# 32. Lead Conversion

When a prospect becomes a customer or successfully closes the opportunity, update the lead status to:

```text
Converted
```

Before conversion:

```text
Lead
 ↓
Interested
 ↓
Demo Requested
 ↓
Proposal Sent
```

After successful closure:

```text
Converted
```

The lead's notes should contain useful information about the outcome where appropriate.

---

# 33. Daily Lead Management Workflow

A practical daily workflow is:

```text
Open CRM
   │
   ▼
Check Today's Follow-ups
   │
   ▼
Check Overdue Leads
   │
   ▼
Review New Leads
   │
   ▼
Review Replies
   │
   ▼
Update Statuses
   │
   ▼
Select New Prospects
   │
   ▼
Launch Targeted Outreach
   │
   ▼
Review Active Sequences
```

---

# 34. Recommended Lead Quality

Before a lead is used for outreach, try to have:

```text
✓ Correct Company
✓ Valid Business Email
✓ Industry
✓ Location
✓ Contact Person
✓ Power BI Use Case
✓ Lead Priority
✓ Current Status
```

A lead with more context allows better personalization and more relevant outreach.

---

# 35. Lead Qualification

A prospect can be evaluated using:

```text
Company Fit
      +
Power BI Requirement
      +
Decision-Maker Access
      +
Business Potential
      +
Timing
```

Use the CRM fields and notes to capture this information.

---

# 36. Recommended Outreach Strategy

Avoid sending the same generic message to every company.

Instead:

```text
Company Research
       │
       ▼
Identify Business Problem
       │
       ▼
Record Power BI Use Case
       │
       ▼
Personalize Outreach
       │
       ▼
Target Selected Lead
       │
       ▼
Follow Up
```

For example, a manufacturing prospect may be approached around:

```text
Production
OEE
Downtime
Scrap
Inventory
Sales
Management MIS
```

while another industry may require a different analytics use case.

---

# 37. CRM Safety Checklist

Before adding or importing leads:

```text
[ ] Company information checked
[ ] Email address checked
[ ] Duplicate checked
[ ] Industry identified
[ ] Power BI use case added
[ ] Priority assigned
[ ] Status assigned
```

Before outreach:

```text
[ ] Correct leads selected
[ ] Recipient emails reviewed
[ ] Status checked
[ ] Do Not Contact excluded
[ ] Bounced leads excluded
[ ] Personalization reviewed
[ ] Test email completed
```

---

# 38. Common Problems

## Lead disappeared after refresh

Check:

1. Whether the save operation succeeded.
2. Backend API response.
3. Supabase `public.leads`.
4. Search/filter settings.
5. Browser/server errors.

Production CRM records should be retrieved from Supabase rather than temporary frontend state.

---

## CSV records are missing

Check:

1. CSV format.
2. Required headers.
3. Email validity.
4. Duplicate handling.
5. Import result.
6. Supabase `public.leads`.
7. CRM refresh.

---

## Lead cannot be added

Check:

1. Required fields.
2. Email format.
3. Duplicate email.
4. Backend/API response.
5. Database connection.

---

## Sequence is not sending

Check:

1. Lead enrollment.
2. Sequence status.
3. Next scheduled step.
4. Lead status.
5. Email address.
6. SMTP configuration.
7. Sequence worker.
8. **Process Due Steps Now**.

---

# 39. Database Relationship

The CRM and outreach system use the following relationship:

```text
public.leads
      │
      │ lead_id
      ▼
public.campaign_leads
      │
      │ campaign_id
      ▼
public.lead_campaigns
```

This allows the system to associate:

* Leads
* Campaigns
* Recipients
* Delivery records

---

# 40. Lead CRM Quick Reference

| Action         | Location                              |
| -------------- | ------------------------------------- |
| Add lead       | B2B Leads CRM                         |
| Search lead    | B2B Leads CRM                         |
| Filter leads   | B2B Leads CRM                         |
| Edit lead      | Lead Profile                          |
| Delete lead    | Lead Profile / CRM                    |
| Import CSV     | B2B Leads CRM                         |
| Select leads   | B2B Leads CRM                         |
| Start campaign | Selected Leads → Outreach             |
| Start sequence | Selected Leads → Start Email Sequence |
| View outreach  | Lead Profile                          |
| View sequence  | Lead Profile                          |
| Set follow-up  | Lead Profile                          |
| Update status  | Lead Profile / CRM                    |

---

# 41. Best Practice

The Lead CRM should be treated as the central record for every B2B prospect.

The recommended process is:

```text
Capture
  ↓
Qualify
  ↓
Prioritize
  ↓
Personalize
  ↓
Contact
  ↓
Follow Up
  ↓
Update Status
  ↓
Convert
```

Keep the CRM updated after every meaningful interaction so that outreach campaigns and automated sequences always operate using accurate lead information.

```
```
