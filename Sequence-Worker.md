````markdown
# Sequence Worker

## Overview

The **Sequence Worker** is the background processing component responsible for automatically executing scheduled steps in ProBitian's B2B Email Sequence system.

It continuously checks Supabase for enrolled leads that have an email step due for delivery and processes those steps through the configured SMTP email infrastructure.

The worker allows administrators to create a multi-step outreach sequence once and let the system automatically handle scheduled follow-ups.

---

# Sequence Worker Architecture

The worker follows this general flow:

```text
Supabase
    ↓
Sequence Enrollments
    ↓
Worker Checks Due Steps
    ↓
Validate Lead Status
    ↓
Calculate Scheduled Step
    ↓
Render Email Variables
    ↓
Send Email via SMTP
    ↓
Record Delivery Result
    ↓
Schedule Next Step
````

---

# Automatic Worker

The background worker runs automatically at approximately **60-second intervals**.

Each execution checks whether any enrolled leads have email steps that are due.

Conceptually:

```text
Every 60 seconds
       ↓
Find active sequence enrollments
       ↓
Find due sequence steps
       ↓
Process eligible leads
       ↓
Send emails
       ↓
Update delivery state
       ↓
Schedule next step
```

The worker does not require the administrator to manually trigger every email.

---

# Manual Worker Trigger

The Admin Portal also provides a manual trigger:

```text
Process Due Steps Now
```

This is useful when an administrator wants to immediately process scheduled steps instead of waiting for the next automatic worker interval.

Typical workflow:

```text
Email Sequences
      ↓
Process Due Steps Now
      ↓
Worker evaluates due enrollments
      ↓
Eligible emails are processed
```

---

# Sequence Enrollment

A lead must first be enrolled in a sequence before the worker can process it.

The enrollment workflow is:

```text
Lead CRM
    ↓
Select Leads
    ↓
Start Email Sequence
    ↓
Select Sequence
    ↓
Confirm Enrollment
    ↓
Sequence Enrollment Created
```

Only the selected leads are enrolled.

The worker does not automatically enroll every CRM lead.

---

# Selective Processing

The worker processes only leads that satisfy the required conditions.

A lead generally needs to have:

* A valid email address
* An active sequence enrollment
* A due sequence step
* A non-terminal lead status
* No previous successful delivery for the same step

Example:

```text
Lead A
Sequence: Manufacturing Outreach
Step: 2
Due: Yes
Status: Contacted
Email: Valid

→ Process
```

---

# Terminal Lead Statuses

The worker automatically stops sequence processing when a lead reaches a terminal status.

Configured terminal statuses include:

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
Sequence
   ↓
Step 1 → Sent
   ↓
Lead replies
   ↓
Status = Replied
   ↓
Worker detects terminal status
   ↓
Sequence stops
```

This prevents unnecessary follow-up emails after a prospect has already responded or opted out.

---

# Sequence Step Scheduling

Each sequence can contain multiple email steps.

Example:

```text
Step 1
Immediately

       ↓ 2 days

Step 2
Follow-up

       ↓ 4 days

Step 3
Final Follow-up
```

The worker calculates when each step becomes due based on the configured step interval.

Intervals can be configured using:

* Hours
* Days

Example:

```text
Step 1 → 0 hours
Step 2 → 48 hours
Step 3 → 96 hours
```

---

# Email Personalization

Before an email is sent, the worker renders the sequence template using the lead's CRM data.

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

Example template:

```text
Hello {{contact_person}},

I wanted to follow up regarding Power BI analytics
for {{company_name}}.

Based on your {{industry}} operations, we can help
build dashboards around {{powerbi_use_case}}.
```

For a specific lead, the worker converts the template into personalized email content before sending.

---

# Variable Fallbacks

If optional lead information is unavailable, configured fallback values are used.

For example:

```text
{{contact_person}}
```

may fall back to:

```text
Team
```

rather than producing an incomplete email.

Unresolved template tokens should not be delivered to recipients.

---

# SMTP Delivery

The worker uses the existing server-side email infrastructure for delivery.

The general flow is:

```text
Sequence Worker
      ↓
Email Rendering
      ↓
SMTP Transport
      ↓
Recipient Mailbox
```

SMTP credentials remain server-side and are not exposed to the browser.

---

# Delivery Tracking

After attempting to send an email, the worker records the result.

Typical information includes:

* Lead
* Sequence
* Step
* Recipient email
* Delivery status
* Provider message ID
* Sent timestamp
* Error information when applicable

Example:

```text
Lead:
ABC Manufacturing

Sequence:
Manufacturing Outreach

Step:
2

Status:
Sent

Sent At:
2026-08-25 10:30
```

---

# Failed Delivery

If an email cannot be delivered, the worker records the failure rather than silently treating it as successful.

Example:

```text
Step 2
   ↓
SMTP Attempt
   ↓
Failed
   ↓
Delivery Error Recorded
```

This allows administrators to inspect failed sequence activity.

---

# Duplicate Protection

The worker must not repeatedly send the same sequence step to the same lead.

Before processing a step, the system checks the existing sequence/delivery state.

Example:

```text
Lead A
Sequence X
Step 2

Already Sent
     ↓
Worker runs again
     ↓
Step skipped
```

This is particularly important because the worker executes repeatedly.

---

# Worker Restart Safety

The worker is designed around persisted sequence state rather than temporary browser state.

Therefore:

```text
Worker Restart
      ↓
Supabase State Remains
      ↓
Worker Starts Again
      ↓
Existing Enrollments Evaluated
```

A browser refresh or administrator logout does not remove sequence enrollment data.

---

# Browser Independence

The Sequence Worker is a backend process.

The administrator does **not** need to keep:

* Admin Portal open
* Browser tab open
* Leads page open
* Email Sequences page open

for the worker logic itself to evaluate persisted scheduled work.

The worker relies on server-side processing and Supabase persistence.

---

# Sequence Monitoring

Administrators can inspect sequence activity from the Admin Portal.

The lead drawer can display information such as:

```text
Sequence:
Manufacturing Outreach

Status:
Active

Current Step:
2 / 3

Next Send:
Tomorrow

Actions:
Stop Sequence
```

This provides visibility into the automated outreach state for individual leads.

---

# Stop Sequence

Administrators can manually stop a lead's sequence.

Example:

```text
Lead Drawer
    ↓
Active Sequence
    ↓
Stop Sequence
    ↓
Enrollment becomes inactive
    ↓
Worker no longer processes future steps
```

Stopping a sequence does not delete the lead from the CRM.

---

# Automatic Stop vs Manual Stop

There are two primary ways a sequence can stop.

### Automatic Stop

Triggered when the lead reaches a terminal status.

```text
Lead Status
    ↓
Replied / Interested / Converted / etc.
    ↓
Sequence Automatically Stops
```

### Manual Stop

Triggered by an administrator.

```text
Lead Drawer
    ↓
Stop Sequence
    ↓
Future Steps Disabled
```

---

# Recommended Sequence Workflow

A safe production workflow is:

```text
1. Create Sequence
        ↓
2. Add Email Steps
        ↓
3. Configure Intervals
        ↓
4. Add Personalization
        ↓
5. Send Test Email
        ↓
6. Verify Email
        ↓
7. Select Specific Leads
        ↓
8. Start Email Sequence
        ↓
9. Confirm Enrollment
        ↓
10. Worker Processes Due Steps
        ↓
11. Monitor Results
        ↓
12. Stop Automatically on Reply
```

---

# Production Safety Rules

The Sequence Worker should follow these rules:

* Never enroll leads automatically without an explicit targeting action.
* Never send to `Do Not Contact` leads.
* Never send to bounced leads.
* Stop sequences when configured terminal statuses are reached.
* Prevent duplicate processing of the same sequence step.
* Keep SMTP credentials server-side.
* Persist sequence state in Supabase.
* Record delivery results.
* Do not rely on browser storage for sequence state.
* Test sequences before enrolling production leads.

---

# Troubleshooting

## Sequence Is Not Sending

Check:

```text
Sequence Status
↓
Lead Enrollment
↓
Next Scheduled Send
↓
Lead Status
↓
Email Address
↓
SMTP Configuration
↓
Worker Status
```

Also use:

```text
Process Due Steps Now
```

to manually trigger a due-step evaluation.

---

## Lead Received Duplicate Email

Check:

```text
Sequence Enrollment
+
Step Delivery History
+
Duplicate Protection
```

The same successfully processed sequence step should not be sent repeatedly.

---

## Sequence Did Not Continue

Check whether the lead has reached a terminal status.

For example:

```text
Status = Replied
```

will stop future automated sequence emails.

---

# Data Flow Summary

```text
                    ┌─────────────────────┐
                    │      Lead CRM        │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │ Select Lead(s)      │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │ Sequence Enrollment │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │      Supabase       │
                    │ Persistent State    │
                    └──────────┬──────────┘
                               │
                               ↓
                    ┌─────────────────────┐
                    │   Sequence Worker   │
                    │   ~60 sec cycle     │
                    └──────────┬──────────┘
                               │
                    ┌──────────┴──────────┐
                    ↓                     ↓
             Eligible Lead          Terminal Lead
                    │                     │
                    ↓                     ↓
             Render Email            Stop Sequence
                    │
                    ↓
              SMTP Delivery
                    │
                    ↓
             Delivery Tracking
                    │
                    ↓
             Schedule Next Step
```

---

# Key Principle

The Sequence Worker is responsible for **execution**, not lead selection.

The administrator decides **which leads enter a sequence**.

Supabase stores the authoritative sequence state.

The worker determines **when an enrolled step is due** and processes it safely.

```text
Admin selects leads
        ↓
Supabase stores enrollment
        ↓
Worker evaluates schedule
        ↓
SMTP sends due email
        ↓
Delivery result persisted
        ↓
Next step scheduled
```

This separation keeps the ProBitian B2B outreach system targeted, persistent, and controllable.

```
```
