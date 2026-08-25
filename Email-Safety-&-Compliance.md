````markdown
# Email Safety & Compliance

## Overview

ProBitian's email infrastructure is designed to support controlled, targeted, and auditable email communication for both newsletter subscribers and B2B prospects.

The system separates subscriber communication from B2B lead outreach and provides safeguards against accidental bulk sending, duplicate emails, unwanted follow-ups, and unauthorized recipient selection.

---

# Email Systems

ProBitian supports two separate email workflows:

```text
Newsletter / Subscriber Emails
        │
        └── Website Subscribers

B2B Outreach Emails
        │
        ├── Lead CRM
        ├── Lead Campaigns
        └── Email Sequences
````

These workflows should not be mixed.

A B2B campaign must not accidentally target newsletter subscribers, and newsletter campaigns must not automatically include CRM leads.

---

# Recipient Authorization

Production emails should only be sent to recipients who are intentionally included in the campaign or sequence.

The system supports:

* Individual lead selection
* Filtered lead selection
* Priority-based targeting
* Status-based targeting
* Explicit sequence enrollment

The system should never automatically enroll every CRM lead into an outreach sequence.

---

# Lead Status Protection

Lead status is used as an important safety control.

The following statuses must be excluded from normal outreach:

```text
Do Not Contact
Bounced
Not Interested
```

Automated sequences should also stop when a lead reaches:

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
Lead
  ↓
Email Sequence
  ↓
Lead replies
  ↓
Status = Replied
  ↓
Sequence stops
  ↓
No further automated emails
```

---

# Do Not Contact

`Do Not Contact` is a hard suppression state.

When a lead is marked:

```text
Do Not Contact
```

the system must prevent:

* New outreach campaign emails
* Automated sequence emails
* Follow-up emails

The administrator should only re-enable communication after an appropriate internal review and valid basis for contact.

---

# Bounced Email Protection

When an email address is identified as bounced, the lead should be excluded from future automated outreach.

Example:

```text
Email Send
    ↓
Delivery Failure
    ↓
Bounced
    ↓
Lead Status Updated
    ↓
Future Outreach Blocked
```

This helps prevent repeatedly sending messages to invalid addresses.

---

# Duplicate Email Protection

The CRM uses email-based duplicate detection when importing or creating leads.

During CSV import, administrators can use duplicate handling such as:

```text
Skip Duplicate
```

or:

```text
Update Duplicate
```

The campaign system also maintains recipient-level delivery records to prevent the same campaign from being sent repeatedly to the same lead.

---

# Campaign-Level Idempotency

B2B campaign delivery is tracked through:

```text
public.campaign_leads
```

The relationship is:

```text
lead_campaigns
      ↓
campaign_leads
      ↓
leads
```

Before sending a campaign, the system checks whether a recipient has already been successfully processed for that campaign.

Example:

```text
Campaign A
    ↓
Lead A
    ↓
Sent
    ↓
Send requested again
    ↓
Skipped
```

This protects against accidental repeated broadcasts.

---

# Sequence-Level Duplicate Protection

Email sequences also require step-level protection.

A sequence step that has already been successfully delivered should not be sent again merely because the worker runs another time.

Example:

```text
Sequence
   ↓
Step 1
   ↓
Sent
   ↓
Worker runs again
   ↓
Step 1 skipped
```

This is particularly important because the sequence worker evaluates scheduled work repeatedly.

---

# Selective Sequence Enrollment

Email sequences are opt-in at the lead-selection level.

The recommended workflow is:

```text
Lead CRM
    ↓
Select Specific Leads
    ↓
Start Email Sequence
    ↓
Review Selected Recipients
    ↓
Confirm Enrollment
    ↓
Sequence Begins
```

The administrator should verify the selected companies and email addresses before confirming enrollment.

---

# Test Email Safety

Before sending production outreach, use the test-email functionality.

Recommended process:

```text
Create Campaign
      ↓
Preview
      ↓
Send Test
      ↓
Check Inbox
      ↓
Verify Content
      ↓
Verify Links
      ↓
Verify Personalization
      ↓
Approve Production Send
```

Test emails should be restricted to authorized internal test addresses.

Testing must not involve the full production lead list.

---

# Bulk Email Protection

Bulk sending should always require an explicit administrator action.

The system should not automatically send a campaign simply because:

* Leads were imported
* A campaign was created
* Leads were selected in a previous campaign
* A sequence was created

Sending should occur only after the administrator intentionally starts the dispatch.

---

# Recipient Review

Before production dispatch, verify:

```text
Campaign Name
Subject
Recipient Count
Selected Leads
Lead Status
Lead Priority
Email Addresses
Personalization
Website Links
Contact Links
```

A final recipient review is recommended before every production campaign.

---

# Personalization Safety

B2B emails support dynamic variables such as:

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

Before sending, variables must be resolved using the selected lead's CRM information.

Raw variables should never appear in a production email.

Incorrect:

```text
Hello {{contact_person}},
```

Correct:

```text
Hello Shivam,
```

---

# Fallback Values

When optional CRM information is unavailable, configured fallback values should be used.

For example:

```text
{{contact_person}}
```

may use:

```text
Team
```

when no contact person is available.

This prevents broken personalization from reaching recipients.

---

# Link Verification

Production email templates should use the current ProBitian website URLs.

### Website

```text
https://probitian.ai.studio/
```

### Contact / Consultation

```text
https://probitian.ai.studio/#/contact
```

### Projects

```text
https://probitian.ai.studio/#/projects
```

Before a campaign is sent, verify that all links point to the intended production pages.

---

# Email Content Safety

Production outreach should be:

* Relevant to the recipient
* Clearly associated with ProBitian
* Professional
* Honest
* Easy to understand
* Free from misleading claims
* Free from deceptive subject lines
* Appropriate for the intended audience

Avoid excessive claims such as guaranteed business results unless they can be substantiated.

---

# Sender Identity

Production emails should use the configured ProBitian business email infrastructure and a consistent sender identity.

The email should make it clear who is contacting the recipient.

Recommended signature structure:

```text
Regards,

Shivam
ProBitian

https://probitian.ai.studio/
```

---

# SMTP Credential Security

SMTP credentials must remain server-side.

Sensitive credentials must not be:

* Stored in frontend code
* Exposed through browser JavaScript
* Included in HTML emails
* Committed to the Git repository
* Stored in public configuration files

The browser should communicate with authenticated backend APIs rather than directly accessing SMTP credentials.

---

# Authentication & Authorization

Administrative email operations must require authenticated administrator access.

Protected operations include:

```text
Create Campaign
Edit Campaign
Delete Campaign
Import Leads
Send Campaign
Create Sequence
Enroll Leads
Stop Sequence
Process Due Steps
Send Test Email
```

Unauthorized users must not be able to trigger production email delivery.

---

# Separation of Production and Testing

Testing and production communication should remain clearly separated.

```text
TEST
 ↓
Authorized Test Address
 ↓
Verify

PRODUCTION
 ↓
Selected Real Leads
 ↓
Final Review
 ↓
Send
```

Never use a production broadcast as a system test.

---

# Sequence Worker Safety

The Sequence Worker runs automatically and therefore requires additional protection.

Before processing a scheduled step, it should verify:

```text
Enrollment Active?
        ↓
Lead Exists?
        ↓
Valid Email?
        ↓
Lead Status Allowed?
        ↓
Step Already Sent?
        ↓
Step Due?
        ↓
Send
```

If any safety condition fails, the email should not be sent.

---

# Automatic Sequence Stop

Sequences should automatically stop when a lead reaches a configured terminal state.

Example:

```text
Step 1
  ↓
Step 2
  ↓
Lead replies
  ↓
Status = Replied
  ↓
Sequence stopped
  ↓
Step 3 is not sent
```

This is one of the most important protections in automated outreach.

---

# Manual Sequence Stop

Administrators can manually stop an active sequence from the lead management interface.

```text
Lead Drawer
    ↓
Active Sequence
    ↓
Stop Sequence
    ↓
Future Steps Disabled
```

Stopping a sequence does not delete the lead or campaign history.

---

# Delivery Tracking

Email delivery activity should be recorded so administrators can understand what happened to each recipient.

Tracked information may include:

```text
Lead
Campaign
Sequence
Step
Recipient Email
Status
Provider Message ID
Sent At
Error Message
```

This creates an audit trail for email operations.

---

# Error Handling

Email failures should be recorded rather than silently ignored.

Example:

```text
SMTP Send
    ↓
Failure
    ↓
Error Recorded
    ↓
Recipient Marked Failed
```

Administrators should be able to identify failed recipients and investigate the reason.

---

# Production Data Persistence

CRM and outreach state must be stored in Supabase.

Primary B2B tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

Sequence-related persistence should also remain server-side and database-backed.

Production email state must not depend on:

```text
localStorage
sessionStorage
React state
local JSON files
browser cache
```

---

# Auditability

The system should maintain enough information to determine:

```text
Who
   ↓
Selected / Enrolled
   ↓
Which Lead
   ↓
Which Campaign / Sequence
   ↓
Which Email Step
   ↓
When
   ↓
Delivery Result
```

This makes email activity easier to troubleshoot and review.

---

# Recommended Production Workflow

Use the following process for B2B outreach:

```text
1. Add / Import Leads
        ↓
2. Validate Lead Data
        ↓
3. Segment Leads
        ↓
4. Create Campaign
        ↓
5. Personalize Email
        ↓
6. Preview
        ↓
7. Send Test Email
        ↓
8. Verify Test
        ↓
9. Select Production Leads
        ↓
10. Review Recipient List
        ↓
11. Confirm Send
        ↓
12. Monitor Delivery
        ↓
13. Update Lead Status
        ↓
14. Enroll Relevant Leads in Follow-up Sequence
```

---

# Production Email Checklist

Before sending a campaign:

* [ ] Correct campaign selected
* [ ] Correct recipient segment
* [ ] Recipient count verified
* [ ] No `Do Not Contact` leads
* [ ] No bounced leads
* [ ] No `Not Interested` leads
* [ ] Duplicate recipients checked
* [ ] Subject verified
* [ ] Personalization verified
* [ ] No unresolved `{{variables}}`
* [ ] Website URL verified
* [ ] Contact URL verified
* [ ] Test email received
* [ ] Test email formatting verified
* [ ] Test links verified
* [ ] SMTP configuration verified
* [ ] Final recipient list reviewed
* [ ] Production send explicitly approved

---

# Compliance Principle

Email safety is not only about preventing technical errors.

Every outreach campaign should also follow applicable email, privacy, and anti-spam requirements for the recipients' jurisdictions and the nature of the communication.

Administrators are responsible for ensuring that recipients have an appropriate basis for receiving the communication and that applicable requirements such as identification, opt-out/unsubscribe mechanisms, and suppression requests are handled correctly.

For production outreach, use the principle:

```text
Relevant Recipient
        +
Appropriate Communication
        +
Clear Sender Identity
        +
Easy Opt-Out / Suppression
        +
Accurate Content
        +
Controlled Sending
        =
Responsible Email Outreach
```

---

# Important Rule

**Never treat successful SMTP delivery as proof that an email was compliant.**

A message can be technically delivered and still be inappropriate to send.

ProBitian's CRM and email infrastructure should therefore be used to support controlled, targeted, transparent, and auditable communication rather than indiscriminate bulk emailing.

```
```
