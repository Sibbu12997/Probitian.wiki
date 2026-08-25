````markdown
# Email Sequences

The **Email Sequences** module allows administrators to create automated, multi-step email follow-up workflows for selected B2B leads.

It works together with the **Lead CRM** and **Lead Outreach Campaigns** modules to provide controlled and personalized lead follow-up.

---

## Overview

Email Sequences are designed for situations where a single outreach email is not enough.

A sequence can contain multiple emails that are automatically sent according to a defined schedule.

Example:

```text
Day 0
↓
Initial Power BI introduction

Day 2
↓
Follow-up email

Day 5
↓
Power BI use-case / business value email

Day 10
↓
Final follow-up
````

Only leads explicitly selected and enrolled into a sequence will receive sequence emails.

---

## Main Features

* Create multiple email sequences
* Add multiple steps to each sequence
* Configure delay between steps
* Customize subject and email content
* Use lead-specific personalization variables
* Preview personalized emails
* Test emails before activating a sequence
* Select specific leads from Lead CRM
* Enroll multiple selected leads at once
* Prevent duplicate enrollment
* Automatically process due emails
* Automatically stop sequences for qualified terminal statuses
* Manually stop a lead's sequence
* Track sequence progress
* Track the next scheduled email
* Persist sequence data in Supabase
* Use the configured SMTP email infrastructure

---

# Accessing Email Sequences

From the Admin Control Center:

**Lead Outreach & CRM → Email Sequences**

The Email Sequences page provides access to sequence creation, editing, monitoring, and processing.

---

# Sequence Structure

Each sequence consists of:

* Sequence name
* Description or internal purpose
* Active/inactive state
* Multiple email steps
* Step delay
* Email subject
* Email content
* Enrolled leads
* Sequence progress

Example:

```text
Sequence:
Power BI Manufacturing Outreach

Step 1
Delay: 0 days
Subject: Power BI Analytics for {{company_name}}

Step 2
Delay: 2 days
Subject: Quick follow-up — Power BI reporting

Step 3
Delay: 5 days
Subject: Manufacturing dashboard discussion

Step 4
Delay: 10 days
Subject: Final follow-up
```

---

# Creating a Sequence

## Step 1 — Open Email Sequences

Go to:

**Admin Control Center → Lead Outreach & CRM → Email Sequences**

---

## Step 2 — Create a New Sequence

Create a new sequence and provide a meaningful name.

Example:

```text
Manufacturing Power BI Outreach
```

Use names that clearly describe the purpose of the sequence.

Examples:

```text
Manufacturing Power BI Outreach
CFO Dashboard Outreach
Power BI Automation Follow-up
Indore Manufacturing Leads
Power BI Discovery Sequence
```

---

# Adding Sequence Steps

A sequence can contain multiple email steps.

Each step contains:

* Delay
* Email subject
* Email message

Example:

### Step 1

```text
Delay: 0 days

Subject:
Power BI Analytics for {{company_name}}

Message:
Hello {{contact_person}},

I work with businesses on Power BI dashboards and reporting automation.

I noticed that {{company_name}} operates in the {{industry}} sector.

We can help build reporting around {{powerbi_use_case}}.

Regards,
Shivam
ProBitian
```

---

### Step 2

```text
Delay:
2 days

Subject:
Quick follow-up — Power BI for {{company_name}}

Message:
Hello {{contact_person}},

Just following up on my previous email regarding Power BI reporting for {{company_name}}.

If improving {{powerbi_use_case}} is currently a priority, I would be happy to discuss a possible approach.

Regards,
Shivam
ProBitian
```

---

### Step 3

```text
Delay:
5 days

Subject:
Power BI reporting discussion

Message:
Hello {{contact_person}},

I wanted to check whether your team currently uses automated dashboards for {{powerbi_use_case}}.

If useful, I can share a few examples of how this can be structured in Power BI.

Regards,
Shivam
ProBitian
```

---

# Step Intervals

Each email step can have its own delay.

The delay determines when that step becomes eligible for delivery.

Example:

```text
Step 1 → Immediately

Step 2 → 2 days later

Step 3 → 5 days later

Step 4 → 10 days later
```

The sequence worker evaluates scheduled steps and sends emails when they become due.

---

# Personalization Variables

Email sequences support dynamic lead variables.

These variables are replaced with information from the selected lead before the email is sent.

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

---

# Variable Examples

Instead of writing:

```text
Hello,
```

You can write:

```text
Hello {{contact_person}},
```

For a lead named Shivam, the final email becomes:

```text
Hello Shivam,
```

---

Instead of:

```text
We help manufacturing companies improve reporting.
```

You can write:

```text
We help {{industry}} companies improve reporting.
```

The system automatically replaces the variable with the lead's industry.

---

# Power BI Use Case Personalization

The `{{powerbi_use_case}}` variable is particularly useful for B2B outreach.

Example:

```text
I noticed that your team may benefit from better reporting around {{powerbi_use_case}}.
```

For a lead with:

```text
Power BI Use Case:
Production & Inventory Dashboard
```

The final email becomes:

```text
I noticed that your team may benefit from better reporting around Production & Inventory Dashboard.
```

---

# Lead Selection

Sequences are **not automatically sent to every CRM lead**.

Leads must be explicitly selected and enrolled.

From the Lead CRM:

1. Open **B2B Leads CRM**
2. Select the required leads using checkboxes
3. Click **Start Email Sequence**
4. Select the desired sequence
5. Review the selected recipients
6. Confirm enrollment

Example:

```text
Selected Leads: 3

Company A
companyA@example.com

Company B
companyB@example.com

Company C
companyC@example.com
```

Only these selected leads are enrolled.

---

# Enrollment Safety

Before enrollment, the system checks the selected leads.

The system prevents inappropriate enrollment such as:

* Duplicate enrollment into the same sequence
* Invalid email addresses
* Do Not Contact leads
* Bounced leads
* Leads that have reached terminal statuses

The confirmation screen should always be reviewed before activating enrollment.

---

# Sequence Processing

The system includes a background sequence worker.

The worker automatically checks for emails that are due.

The worker runs approximately every:

```text
60 seconds
```

The worker evaluates:

```text
Active enrollments
        ↓
Check next scheduled step
        ↓
Is the step due?
        ↓
YES
        ↓
Generate personalized email
        ↓
Send through SMTP
        ↓
Record delivery result
        ↓
Schedule next step
```

---

# Process Due Steps Now

The Email Sequences module also provides a manual processing option:

**Process Due Steps Now**

This allows an administrator to immediately trigger processing of currently due sequence steps instead of waiting for the next automatic worker cycle.

This is useful for:

* Testing
* Troubleshooting
* Verifying scheduled steps
* Manually processing due emails

---

# Automatic Sequence Stopping

Sequences automatically stop when a lead reaches a terminal status.

The system stops further sequence emails for statuses including:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

Example:

```text
Lead Status:
Not Contacted
        ↓
Sequence active
        ↓
Lead replies
        ↓
Status becomes:
Replied
        ↓
Sequence automatically stops
```

This prevents unnecessary follow-up emails after a lead has already responded or opted out.

---

# Manual Sequence Stop

An administrator can manually stop an active sequence from the lead's profile.

Open:

**Lead CRM → Lead → Lead Drawer**

The lead's sequence information includes:

* Sequence name
* Current step
* Total steps
* Next scheduled send
* Current status

Use the available stop action to immediately terminate the sequence for that lead.

---

# Sequence Progress

The Lead Drawer provides visibility into the current sequence state.

Example:

```text
Sequence:
Manufacturing Power BI Outreach

Progress:
Step 2 of 4

Status:
Active

Next Send:
Scheduled

Next Step:
Follow-up Email
```

This allows administrators to understand exactly where a lead is within the sequence.

---

# Test Email

Before using a sequence with real leads, use the test email functionality.

The test email functionality is restricted to authorized test addresses.

Recommended testing process:

```text
Create Sequence
      ↓
Add Steps
      ↓
Preview Email
      ↓
Send Test Email
      ↓
Check Inbox
      ↓
Verify Personalization
      ↓
Verify Links
      ↓
Verify Formatting
      ↓
Enroll Real Leads
```

Never use the production lead list for initial testing.

---

# Email Personalization Testing

When testing a sequence, verify that variables are correctly replaced.

Check that the final email does not contain raw variables such as:

```text
{{company_name}}
{{contact_person}}
{{industry}}
```

The delivered email should contain actual lead information.

---

# Recommended Sequence Strategy

For B2B Power BI outreach, avoid sending too many emails.

A practical sequence could be:

```text
Step 1
Day 0
Initial introduction

Step 2
Day 2
Short follow-up

Step 3
Day 5
Relevant Power BI use case

Step 4
Day 10
Final follow-up
```

Keep every email focused on one clear purpose.

---

# Example Power BI Sequence

## Step 1 — Introduction

```text
Subject:
Power BI Reporting for {{company_name}}

Hello {{contact_person}},

I work with businesses on Power BI dashboards and reporting automation.

For companies in the {{industry}} sector, Power BI can help bring sales, operations, inventory and management reporting into a single dashboard.

I would be happy to understand how {{company_name}} currently handles {{powerbi_use_case}}.

Regards,
Shivam
ProBitian
```

---

## Step 2 — Follow-up

```text
Subject:
Quick follow-up — Power BI

Hello {{contact_person}},

Just following up on my previous message.

If your team is currently working with Excel-based reporting or multiple reporting sources for {{powerbi_use_case}}, there may be an opportunity to simplify the process with Power BI.

Happy to discuss if this is relevant.

Regards,
Shivam
ProBitian
```

---

## Step 3 — Use Case

```text
Subject:
Power BI use case for {{company_name}}

Hello {{contact_person}},

One area where Power BI can provide significant value is {{powerbi_use_case}}.

The objective is to provide management with a clear view of performance without manually preparing recurring reports.

If this is something your team is exploring, I can share a few examples.

Regards,
Shivam
ProBitian
```

---

## Step 4 — Final Follow-up

```text
Subject:
Closing the loop — Power BI

Hello {{contact_person}},

I wanted to make one final follow-up regarding Power BI reporting for {{company_name}}.

If improving {{powerbi_use_case}} is not currently a priority, no problem.

If it becomes relevant in the future, I would be happy to connect.

Regards,
Shivam
ProBitian
```

---

# Best Practices

### 1. Select Leads Carefully

Do not enroll the entire CRM without reviewing the audience.

Use Lead CRM filters such as:

* Industry
* Location
* Priority
* Status
* Power BI Use Case

---

### 2. Personalize the Message

Use lead-specific information wherever possible.

Good:

```text
I noticed {{company_name}} operates in {{industry}}.
```

Better:

```text
I noticed {{company_name}} operates in {{industry}} and may have an opportunity to improve {{powerbi_use_case}} reporting.
```

---

### 3. Keep Emails Short

B2B outreach emails should be easy to scan.

Avoid long technical explanations in the first email.

---

### 4. Do Not Over-Contact

A sequence should have a clear stopping point.

Do not create endless follow-ups.

---

### 5. Respect Lead Status

If a lead replies or asks not to be contacted, the sequence must stop.

The CRM status should be updated accordingly.

---

# Sequence Lifecycle

A typical sequence lifecycle is:

```text
Draft
  ↓
Configure Steps
  ↓
Test
  ↓
Select Leads
  ↓
Enroll
  ↓
Active
  ↓
Worker Checks Due Steps
  ↓
Email Sent
  ↓
Next Step Scheduled
  ↓
Continue
  ↓
Lead Responds / Converts / Opts Out
  ↓
Sequence Stopped
```

---

# Data Persistence

Sequence information is persisted in the production Supabase database.

The CRM architecture uses Supabase PostgreSQL as the authoritative source of truth.

Sequence-related information must not depend on:

* localStorage
* sessionStorage
* browser state
* temporary React state
* local JSON files in production

This ensures that sequence data survives:

* Browser refresh
* Logout/login
* Application restart
* Deployment
* Container restart

---

# Operational Safety

The sequence system is designed for controlled B2B outreach.

Before activating a sequence:

1. Verify the sequence content.
2. Verify the sender identity.
3. Test the email.
4. Verify website links.
5. Verify contact links.
6. Review selected leads.
7. Confirm lead statuses.
8. Confirm there are no Do Not Contact or Bounced leads.
9. Confirm the sequence timing.
10. Enroll only the intended leads.

---

# Troubleshooting

## Sequence email did not send

Check:

1. Lead is enrolled.
2. Sequence is active.
3. Step is due.
4. Lead has a valid email.
5. Lead has not reached a terminal status.
6. SMTP configuration is working.
7. Sequence worker is running.
8. Use **Process Due Steps Now** to manually trigger processing.

---

## Sequence stopped unexpectedly

Check the lead's current CRM status.

The sequence automatically stops when the lead reaches a terminal status such as:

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

## Duplicate enrollment

The system checks whether the lead is already enrolled in the same sequence.

A lead should not be unnecessarily enrolled multiple times into the same active sequence.

---

## Variables are not replaced

Verify the variable syntax.

Correct:

```text
{{company_name}}
```

Incorrect:

```text
{company_name}
```

or:

```text
{{ company_name }}
```

Use the supported variables documented in this guide.

---

# Quick Reference

| Feature              | Description                            |
| -------------------- | -------------------------------------- |
| Sequence             | Multi-step automated email workflow    |
| Lead Enrollment      | Explicitly selected CRM leads          |
| Step                 | Individual email within a sequence     |
| Delay                | Time before a step becomes due         |
| Personalization      | Dynamic lead-specific variables        |
| Worker               | Automatically processes due emails     |
| Worker Interval      | Approximately 60 seconds               |
| Manual Trigger       | Process Due Steps Now                  |
| Test Email           | Controlled test delivery               |
| Auto Stop            | Stops on terminal lead statuses        |
| Manual Stop          | Available from Lead Drawer             |
| Persistence          | Supabase PostgreSQL                    |
| Duplicate Protection | Prevents duplicate sequence enrollment |
| CRM Integration      | Directly connected with Lead CRM       |

---

# Recommended Workflow

```text
1. Add or import leads
        ↓
2. Verify lead information
        ↓
3. Create Email Sequence
        ↓
4. Add email steps
        ↓
5. Add personalization variables
        ↓
6. Preview emails
        ↓
7. Send test email
        ↓
8. Select specific leads
        ↓
9. Start Email Sequence
        ↓
10. Confirm enrollment
        ↓
11. Worker processes due emails
        ↓
12. Monitor sequence progress
        ↓
13. Lead replies / converts
        ↓
14. Sequence automatically stops
```

---

## Important

**Email Sequences should only be used for leads that have been intentionally selected for outreach.**

Always verify the recipient list and email content before activating a sequence.

```
```
