````markdown
# CSV Lead Import

The ProBitian Admin Control Center provides a dedicated **CSV Lead Import** system for adding multiple B2B prospects to the Lead CRM in bulk.

This allows administrators to prepare leads in Excel or Google Sheets, export them as CSV, and import them directly into the ProBitian Lead CRM.

---

## Overview

The CSV Lead Import workflow is:

CSV File  
↓  
Upload CSV  
↓  
Validate Headers & Data  
↓  
Parse Lead Records  
↓  
Validate Email & Required Fields  
↓  
Check Duplicate Leads  
↓  
Insert / Update Leads in Supabase  
↓  
Refresh Lead CRM  
↓  
Imported Leads Available for Outreach

All imported CRM records are persisted in the production **Supabase PostgreSQL database**.

---

## Where to Find CSV Import

1. Open the **ProBitian Admin Control Center**.
2. Navigate to:

**Lead Outreach & CRM → B2B Leads CRM**

3. Open the **CSV Import** option.
4. Upload your CSV file.
5. Review the import results.
6. Confirm that the imported leads appear in the Lead CRM.

---

## Required CSV Format

The recommended CSV structure is:

```csv
Company,Industry,Location,Contact Person,Email,Phone,Power BI Use Case,Priority,Status
ABC Manufacturing,Manufacturing,Indore,John Doe,john@example.com,9999999999,Sales Dashboard,High,Not Contacted
XYZ Packaging,Packaging,Pithampur,Jane Doe,jane@example.com,9999999998,Inventory Dashboard,Medium,Not Contacted
````

---

## Supported Lead Fields

| CSV Field         | CRM Field          | Required |
| ----------------- | ------------------ | -------- |
| Company           | `company_name`     | Yes      |
| Industry          | `industry`         | No       |
| Location          | `location`         | No       |
| Contact Person    | `contact_person`   | No       |
| Email             | `email`            | Yes      |
| Phone             | `phone`            | No       |
| LinkedIn          | `linkedin`         | No       |
| Power BI Use Case | `powerbi_use_case` | No       |
| Priority          | `lead_priority`    | No       |
| Status            | `status`           | No       |
| Follow Up Date    | `follow_up_date`   | No       |
| Notes             | `notes`            | No       |

---

## Header Aliases

The importer supports common alternative column names.

### Company

Supported examples:

```text
Company
Company Name
Organization
Organization Name
```

Maps to:

```text
company_name
```

### Contact Person

Supported examples:

```text
Contact
Contact Person
Contact Name
Name
```

Maps to:

```text
contact_person
```

### Email

Supported examples:

```text
Email
Email Address
E-mail
```

Maps to:

```text
email
```

### Phone

Supported examples:

```text
Phone
Mobile
Mobile Number
Phone Number
Contact Number
```

Maps to:

```text
phone
```

### LinkedIn

Supported examples:

```text
LinkedIn
LinkedIn URL
LinkedIn Profile
```

Maps to:

```text
linkedin
```

### Power BI Use Case

Supported examples:

```text
Power BI
PowerBI
Power BI Use Case
PowerBI Use Case
Use Case
```

Maps to:

```text
powerbi_use_case
```

### Priority

Supported examples:

```text
Priority
Lead Priority
```

Maps to:

```text
lead_priority
```

### Status

Supported examples:

```text
Status
Lead Status
```

Maps to:

```text
status
```

### Follow-Up Date

Supported examples:

```text
Follow Up
Follow-up
Follow Up Date
Follow-up Date
```

Maps to:

```text
follow_up_date
```

---

## Required Fields

Every imported lead must contain:

### Company

The company or organization name.

Example:

```text
ABC Manufacturing Pvt Ltd
```

### Email

A valid email address.

Example:

```text
contact@abcmfg.com
```

These fields are required because they identify the prospect and provide the primary outreach destination.

---

## Example CSV

```csv
Company,Industry,Location,Contact Person,Email,Phone,Power BI Use Case,Priority,Status
Udaan Industries,Packaging Manufacturing,Indore,,contact@udaanindustries.com,919669338888,Sales Production Inventory Dashboard,High,Not Contacted
Shree Ved Industries,Precision Manufacturing,Pithampur,Tejas,tejasg@vedindustries.com,919584942692,Production MIS,High,Not Contacted
Suryavanshi Machine Tools,Machine Tools,Pithampur,,suryavanshimachinetools@gmail.com,918878808887,Production Quality Sales Dashboard,High,Not Contacted
```

---

# Duplicate Detection

The CRM uses the lead's email address as the primary duplicate-checking field.

For example:

```text
existing@example.com
```

If the CSV contains:

```text
existing@example.com
```

the system recognizes the record as an existing lead.

This prevents accidental creation of duplicate prospects.

---

## Duplicate Handling

Depending on the selected import mode, duplicate records can be handled in two ways.

### Skip Duplicates

Existing leads are not modified.

Example:

```text
Existing Lead → SKIPPED
New Lead → IMPORTED
```

### Update Duplicates

Existing leads can be updated using the information supplied by the CSV.

Example:

```text
Existing Lead → UPDATED
New Lead → IMPORTED
```

---

# CSV Validation

Before records are inserted, the importer validates the uploaded data.

Validation includes:

* Required headers
* Company name
* Email address
* Email format
* Lead priority
* Lead status
* CSV structure
* Duplicate records
* Invalid rows

Invalid records should not be blindly inserted into the CRM.

---

# CSV Quotation Support

The importer supports quoted CSV values.

Example:

```csv
Company,Industry,Location,Notes
"ABC Industries","Manufacturing","Indore","Interested in sales and inventory reporting"
```

Values containing commas can therefore be safely imported.

Example:

```csv
Company,Notes
"ABC Manufacturing","Needs dashboards for sales, inventory, production and finance"
```

---

# Import Process

## Step 1 — Prepare the CSV

Create your lead list in:

* Microsoft Excel
* Google Sheets
* LibreOffice Calc
* Any CSV-compatible editor

Make sure the first row contains column headers.

---

## Step 2 — Save as CSV

Export the spreadsheet as:

```text
CSV UTF-8
```

Recommended filename:

```text
powerbi_indore_leads.csv
```

---

## Step 3 — Open Lead CRM

Navigate to:

```text
Admin Portal
→ Lead Outreach & CRM
→ B2B Leads CRM
```

---

## Step 4 — Upload CSV

Select:

```text
CSV Import
```

Upload your prepared CSV file.

---

## Step 5 — Review Validation

Review the import summary before proceeding.

The system should show information such as:

```text
Total Rows
Valid Rows
Invalid Rows
New Leads
Duplicate Leads
```

---

## Step 6 — Import

Start the import.

The backend processes the CSV and stores valid leads in the production CRM database.

---

## Step 7 — Refresh CRM

After import, the Lead CRM retrieves the latest records from the server.

Imported records should appear in the CRM automatically.

The application should not rely on simply appending imported records to temporary React state.

---

# Supabase Persistence

Imported leads are stored in:

```text
public.leads
```

Supabase PostgreSQL is the authoritative source of truth for CRM data.

The production architecture is:

```text
CSV
 ↓
Admin Portal
 ↓
POST /api/admin/leads/import
 ↓
Supabase PostgreSQL
 ↓
public.leads
 ↓
GET /api/admin/leads
 ↓
Lead CRM
```

---

# Persistence Verification

After importing leads, verify that they remain available after:

### Browser Refresh

Refresh the Admin Portal.

Expected result:

```text
Imported leads remain visible.
```

### Logout / Login

Log out of the Admin Portal and log back in.

Expected result:

```text
Imported leads remain visible.
```

### Deployment / Restart

CRM records must remain available after application redeployment or container restart because they are stored in Supabase rather than local files.

---

# Import Result

A successful import should provide a clear summary.

Example:

```text
Import Complete

Imported: 45
Updated: 5
Skipped: 3
Invalid: 2
```

This allows the administrator to immediately understand what happened to every CSV record.

---

# Common CSV Problems

## Problem: Company Column Not Recognized

Check that the CSV contains a supported company header such as:

```text
Company
```

or:

```text
Company Name
```

---

## Problem: Email Column Not Recognized

Use:

```text
Email
```

or:

```text
Email Address
```

---

## Problem: Leads Are Not Appearing

Check:

1. Import result.
2. Invalid row count.
3. Duplicate count.
4. Lead CRM refresh.
5. Supabase `public.leads` table.
6. Browser/network errors.
7. Admin authentication.

---

## Problem: Duplicate Lead

Search the CRM using the lead's email address.

If the email already exists, the importer will treat it as an existing lead according to the selected duplicate-handling mode.

---

# Recommended CSV Preparation

For B2B Power BI prospecting, collect at minimum:

```text
Company
Industry
Location
Contact Person
Email
Phone
LinkedIn
Power BI Use Case
Priority
Status
```

A stronger lead record should also contain:

```text
Follow Up Date
Notes
```

Example:

```csv
Company,Industry,Location,Contact Person,Email,Phone,LinkedIn,Power BI Use Case,Priority,Status,Follow Up Date,Notes
ABC Manufacturing,Manufacturing,Indore,John Doe,john@abc.com,9999999999,https://linkedin.com/in/johndoe,Sales and Production Dashboard,High,Not Contacted,2026-09-01,Manufacturing company with multiple reporting requirements
```

---

# Recommended Lead Workflow

After importing leads:

```text
CSV Import
     ↓
Validate Leads
     ↓
Review Lead CRM
     ↓
Set Priority
     ↓
Review Power BI Use Case
     ↓
Select Target Leads
     ↓
Create Outreach Campaign
     ↓
OR
     ↓
Start Email Sequence
     ↓
Track Responses
     ↓
Follow Up
     ↓
Demo
     ↓
Proposal
     ↓
Conversion
```

---

# CSV Import Best Practices

### 1. Use one lead per row

Avoid putting multiple companies in one row.

### 2. Use one primary email per lead

This makes duplicate detection and outreach tracking more reliable.

### 3. Keep company names consistent

For example, avoid entering the same company as:

```text
ABC Pvt Ltd
ABC Private Limited
ABC PVT. LTD.
```

unless they are genuinely different entities.

### 4. Verify email addresses

Avoid importing guessed or invalid email addresses.

### 5. Add a Power BI use case

A specific use case makes personalized outreach significantly easier.

Examples:

```text
Sales Dashboard
Production MIS
OEE Dashboard
Inventory Dashboard
Finance Dashboard
Management Dashboard
```

### 6. Set lead priority

Use:

```text
High
Medium
Low
```

to control outreach targeting.

---

# Example Power BI Lead Dataset

```csv
Company,Industry,Location,Contact Person,Email,Phone,Power BI Use Case,Priority,Status
ABC Auto Components,Automotive,Indore,Rajesh Sharma,rajesh@abcauto.com,9999999991,OEE and Production Dashboard,High,Not Contacted
XYZ Packaging,Packaging,Pithampur,Amit Jain,amit@xyzpack.com,9999999992,Sales and Inventory Dashboard,High,Not Contacted
MP Industrial Systems,Manufacturing,Indore,Neha Singh,neha@mpindustrial.com,9999999993,Management MIS Dashboard,Medium,Not Contacted
Central Pharma,Pharmaceutical,Pithampur,Rohit Verma,rohit@centralpharma.com,9999999994,Production and Quality Dashboard,High,Not Contacted
Indore Retail Group,Retail,Indore,Priya Gupta,priya@indoreretail.com,9999999995,Sales and Inventory Analytics,Medium,Not Contacted
```

---

# Security & Data Integrity

CRM CSV imports are processed through authenticated Admin Portal APIs.

Production CRM data must not be stored permanently in:

```text
localStorage
sessionStorage
React state
local JSON files
```

The authoritative production storage is:

```text
Supabase PostgreSQL
```

Specifically:

```text
public.leads
```

---

# Related Features

CSV-imported leads can subsequently be used with:

* **Lead CRM**
* **Lead Outreach Campaigns**
* **Email Sequences**
* **Lead Follow-ups**
* **Lead Status Tracking**
* **Power BI Use Case Tracking**
* **Outreach History**
* **Campaign Recipient Tracking**

---

# Quick Reference

| Action           | Location                                            |
| ---------------- | --------------------------------------------------- |
| View Leads       | Lead Outreach & CRM → B2B Leads CRM                 |
| Import CSV       | B2B Leads CRM → CSV Import                          |
| Create Lead      | B2B Leads CRM → Add Lead                            |
| Create Campaign  | Lead Outreach & CRM → Lead Outreach Campaigns       |
| Start Sequence   | B2B Leads CRM → Select Leads → Start Email Sequence |
| Manage Sequences | Lead Outreach & CRM → Email Sequences               |
| Database         | Supabase → `public.leads`                           |

---

## CSV Import Checklist

Before importing:

* [ ] CSV is saved as UTF-8
* [ ] Company column exists
* [ ] Email column exists
* [ ] Email addresses are valid
* [ ] Duplicate handling mode is selected
* [ ] Lead priority is correct
* [ ] Lead status is correct
* [ ] Power BI use case is populated where possible
* [ ] Sensitive/private data has not been unnecessarily included

After importing:

* [ ] Import summary reviewed
* [ ] New leads visible in CRM
* [ ] Duplicate count reviewed
* [ ] Invalid records reviewed
* [ ] Supabase `public.leads` verified when required
* [ ] Browser refresh tested for persistence

```
```
