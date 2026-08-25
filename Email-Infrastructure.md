````markdown
# Email Infrastructure

ProBitian uses a server-side email infrastructure for transactional emails, newsletter campaigns, B2B lead outreach, and automated email sequences.

The email system is designed around a centralized SMTP delivery layer while keeping email credentials isolated from the frontend.

---

# Email Architecture

The production email flow is:

```text
ProBitian Admin Portal
        ↓
Backend API
        ↓
Email Service
        ↓
Nodemailer
        ↓
Gmail SMTP
        ↓
Recipient
````

For automated sequences:

```text
Supabase
    ↓
Sequence Worker
    ↓
Due Email
    ↓
Email Service
    ↓
Nodemailer
    ↓
Gmail SMTP
    ↓
Lead
```

---

# Email Infrastructure Components

The email infrastructure consists of:

* Gmail SMTP
* Nodemailer
* Server-side email service
* Newsletter campaign system
* B2B Lead Outreach Campaign system
* Automated Email Sequence system
* Supabase delivery tracking
* Rate limiting
* Duplicate-send protection
* Test email functionality

---

# SMTP Provider

ProBitian currently uses **Gmail SMTP** for email delivery.

The application connects to Gmail through SMTP rather than sending email directly from the browser.

This keeps SMTP credentials on the backend and prevents sensitive credentials from being exposed to website visitors.

---

# SMTP Configuration

The email service requires server-side SMTP credentials.

The production configuration uses:

```text
GMAIL_APP_PASSWORD
```

The application should never expose this value to the frontend.

The actual credential must be configured through the deployment environment or secret management system.

---

# Gmail App Password

The SMTP authentication uses a Gmail App Password rather than exposing the normal Gmail account password.

The App Password must remain private.

Never add the actual value to:

```text
GitHub
README files
Wiki
Frontend code
Public documentation
Screenshots
Logs
```

---

# Nodemailer

ProBitian uses **Nodemailer** as the server-side SMTP transport layer.

The general flow is:

```text
Application
    ↓
Email Service
    ↓
Nodemailer SMTP Transport
    ↓
Gmail SMTP
```

Nodemailer handles the connection between the application backend and the SMTP provider.

---

# Server-Side Email Delivery

Email delivery must happen on the server.

Correct:

```text
Admin Portal
     ↓
Backend API
     ↓
Nodemailer
     ↓
SMTP
```

Incorrect:

```text
Browser
     ↓
SMTP Credentials
     ↓
Gmail
```

SMTP credentials must never be sent to the browser.

---

# Email Service

The application contains a centralized email service responsible for sending emails.

The email service is used by different parts of the application rather than implementing independent SMTP connections throughout the frontend.

Major consumers include:

```text
Newsletter Campaigns
B2B Lead Outreach
Automated Email Sequences
Test Email Dispatch
```

---

# Newsletter Email Flow

Existing subscriber/newsletter functionality uses the existing campaign infrastructure.

```text
Newsletter Subscribers
        ↓
Newsletter Campaign
        ↓
Backend
        ↓
Email Service
        ↓
Gmail SMTP
        ↓
Subscribers
```

The B2B Lead CRM system remains separate from the existing newsletter subscriber system.

---

# B2B Lead Outreach Flow

Lead outreach emails use the dedicated CRM campaign system.

```text
Selected B2B Leads
        ↓
Lead Campaign
        ↓
Recipient Selection
        ↓
Personalization
        ↓
Email Service
        ↓
Gmail SMTP
        ↓
Lead
```

Only selected and eligible leads should be included in an outreach campaign.

---

# Automated Email Sequence Flow

The Email Sequence system automatically processes enrolled leads.

```text
Selected Leads
      ↓
Sequence Enrollment
      ↓
Supabase
      ↓
Sequence Worker
      ↓
Due Step Detection
      ↓
Variable Personalization
      ↓
SMTP Email
      ↓
Delivery Tracking
```

The worker evaluates due sequence steps periodically.

---

# Sequence Worker

The automated sequence worker runs approximately every **60 seconds**.

Its basic process is:

```text
Every ~60 seconds
        ↓
Check Supabase
        ↓
Find due sequence steps
        ↓
Validate enrollment
        ↓
Check lead status
        ↓
Render email
        ↓
Send email
        ↓
Record result
        ↓
Schedule next step
```

A manual **Process Due Steps Now** action is also available for controlled testing and operational processing.

---

# Lead Status Safety

Automated sequences must stop when a lead reaches a terminal status.

The configured terminal statuses include:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

This prevents the system from continuing automated outreach after the lead has reached a stop condition.

---

# Email Personalization

B2B outreach and sequence emails support dynamic lead variables.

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
```

Example:

```text
Hello {{contact_person}},

I noticed that {{company_name}} operates in the
{{industry}} sector.

We help businesses build Power BI dashboards
for {{powerbi_use_case}}.
```

The system replaces these variables with the corresponding lead data before sending.

---

# Variable Fallbacks

If a lead does not contain a value for a variable, the email rendering system uses safe fallback values where configured.

For example:

```text
{{contact_person}}
        ↓
Contact Person available?
        ↓
Yes → Use contact name
No  → Use safe fallback
```

Raw template variables should not accidentally appear in the final email.

Incorrect:

```text
Hello {{contact_person}}
```

Correct:

```text
Hello Shivam
```

or an appropriate fallback.

---

# Email Templates

The outreach system supports reusable email templates.

Templates can contain:

* Subject
* Preheader
* Email body
* Dynamic variables
* CTA buttons
* Website links
* Contact links
* Signature
* Company branding

Templates can be previewed before dispatch.

---

# ProBitian Branding

Outbound emails should use the ProBitian branding consistently.

Production website:

```text
https://probitian.ai.studio/
```

Contact / consultation page:

```text
https://probitian.ai.studio/#/contact
```

The ProBitian logo can be used inside branded email templates.

Logo asset:

```text
https://dlaehchzzkjsrarktfsf.supabase.co/storage/v1/object/public/probitian-media/general/1786857432327-d4d5d41a-probitian_logo.svg
```

Email templates should use the production logo asset rather than unrelated or outdated branding.

---

# Email CTA

B2B outreach emails can direct prospects to the ProBitian website or consultation page.

Primary website:

```text
https://probitian.ai.studio/
```

Contact / consultation:

```text
https://probitian.ai.studio/#/contact
```

CTA examples:

```text
View ProBitian
```

```text
Book a Consultation
```

```text
Discuss Your Power BI Requirements
```

---

# Test Email System

The application includes a controlled test-email mechanism.

Test emails are intended to verify:

* SMTP authentication
* Email rendering
* Personalization
* Branding
* Links
* Delivery
* Backend email processing

Test emails should be sent only to authorized test addresses.

---

# Test Email Safety

Before testing a new campaign:

```text
Create Campaign
      ↓
Select Test Email
      ↓
Send Test
      ↓
Verify Email
      ↓
Verify Links
      ↓
Verify Personalization
      ↓
Only Then Consider Production Outreach
```

Do not use the production lead list for email testing.

---

# Bulk Email Safety

Production campaigns should never be accidentally sent to the entire CRM.

The system supports controlled recipient selection.

```text
All Leads
   ↓
Apply Filters
   ↓
Select Specific Leads
   ↓
Review Recipients
   ↓
Send Campaign
```

The Email Sequence system similarly requires explicit lead enrollment.

---

# Recipient Eligibility

Before sending an outreach email, the system should verify:

```text
Valid Email
       ↓
Eligible Lead Status
       ↓
Not Do Not Contact
       ↓
Not Bounced
       ↓
Not Already Sent for Same Campaign
       ↓
Eligible for Dispatch
```

---

# Do Not Contact Protection

Leads marked:

```text
Do Not Contact
```

must not receive automated outreach.

This protection applies to bulk outreach and automated sequences.

---

# Bounced Lead Protection

Leads marked:

```text
Bounced
```

must be excluded from future automated outreach.

This prevents repeated delivery attempts to known invalid or rejected addresses.

---

# Duplicate Send Protection

The campaign system uses recipient history to prevent accidental duplicate sends.

The basic logic is:

```text
Campaign
   ↓
Check campaign_leads
   ↓
Already sent?
   ├── Yes → Skip
   └── No  → Send
```

A lead can participate in multiple campaigns, but the same campaign should not repeatedly send the same email to the same lead.

---

# Campaign Batching

Large campaign dispatches are processed in batches rather than attempting to send every recipient simultaneously.

The current implementation uses chunked processing.

Conceptually:

```text
Recipients
    ↓
Batch 1
    ↓
Batch 2
    ↓
Batch 3
    ↓
...
```

This helps control SMTP load and reduces the risk of uncontrolled dispatch bursts.

---

# Rate Limiting

The email infrastructure includes server-side rate limiting for sensitive email operations.

Rate limiting is used to help protect against:

* Accidental repeated sends
* Rapid campaign dispatch requests
* Excessive test emails
* SMTP abuse
* Application misuse

Separate limits can be applied to test and production email operations.

---

# Delivery Tracking

B2B outreach delivery information is stored in Supabase.

The `campaign_leads` table can contain:

```text
campaign_id
lead_id
lead_email
status
provider_message_id
error_message
sent_at
```

This allows the CRM to maintain a persistent delivery record.

---

# Delivery Status

Recipient delivery records can represent states such as:

```text
pending
sent
failed
opened
clicked
bounced
```

The exact status depends on the available email provider and tracking implementation.

---

# Provider Message ID

When the SMTP provider returns a message identifier, it can be stored as:

```text
provider_message_id
```

This provides a reference for delivery troubleshooting and message tracing.

---

# Failed Email Handling

If an email cannot be sent:

```text
Email Attempt
      ↓
SMTP Error
      ↓
Record Failure
      ↓
campaign_leads
      ↓
error_message
```

The system should not treat a failed SMTP request as a successful delivery.

---

# Email Status and CRM Status

Successful outreach can update the CRM lead status.

For example:

```text
Not Contacted
      ↓
Successful Outreach
      ↓
Contacted
```

Further lead activity can move the lead through the CRM lifecycle.

Example:

```text
Contacted
    ↓
Replied
    ↓
Interested
    ↓
Demo Requested
    ↓
Proposal Sent
    ↓
Converted
```

Terminal statuses can stop automated sequences.

---

# Email Sequence Stop Logic

Sequence processing should check the current lead status before sending each step.

```text
Due Sequence Step
       ↓
Check Lead Status
       ↓
Terminal?
   ┌───┴───┐
  Yes      No
   ↓        ↓
Stop      Send
Sequence   Email
```

This check is important because a lead's status can change between sequence steps.

---

# Email Infrastructure Security

The following rules are mandatory:

```text
[ ] SMTP credentials remain server-side
[ ] Gmail App Password is never exposed
[ ] Supabase service role remains server-side
[ ] No credentials in frontend bundles
[ ] No credentials in GitHub
[ ] No credentials in documentation
[ ] Test emails use authorized addresses
[ ] Bulk sends require explicit recipient selection
[ ] Do Not Contact leads are excluded
[ ] Bounced leads are excluded
```

---

# Environment Configuration

Production email configuration should be supplied through secure environment variables.

Example:

```text
GMAIL_APP_PASSWORD=<server-side-secret>
```

The actual secret must not be placed in this documentation.

If additional SMTP configuration is required by the implementation, those values should also be provided through server-side environment configuration.

---

# Local Development

When testing email functionality locally:

```text
Application
    ↓
Local Backend
    ↓
SMTP Configuration
    ↓
Test Recipient
```

Use dedicated test addresses whenever possible.

Avoid testing against real prospect lists during development.

---

# Production Email Testing Checklist

Before enabling a new production email workflow:

```text
[ ] SMTP authentication tested
[ ] Test email delivered
[ ] Sender information verified
[ ] ProBitian logo verified
[ ] Website URL verified
[ ] Contact URL verified
[ ] Subject verified
[ ] Preheader verified
[ ] Personalization verified
[ ] Mobile rendering checked
[ ] Desktop rendering checked
[ ] CTA links tested
[ ] No raw {{variables}} remain
[ ] Do Not Contact exclusion tested
[ ] Bounced exclusion tested
[ ] Duplicate protection tested
[ ] Delivery record stored
[ ] No bulk email accidentally triggered
```

---

# Recommended B2B Outreach Testing

For a new Power BI outreach campaign:

```text
1. Create campaign
2. Add email template
3. Add personalization variables
4. Preview as lead
5. Send test email
6. Check received email
7. Verify logo
8. Verify website URL
9. Verify contact URL
10. Verify personalization
11. Select a small group of leads
12. Confirm recipient list
13. Send controlled campaign
14. Verify Supabase delivery records
15. Monitor replies
```

---

# Email Sequence Testing

For automated sequences:

```text
1. Create test sequence
2. Add Step 1
3. Add Step 2
4. Configure intervals
5. Select test lead
6. Enroll test lead
7. Run "Process Due Steps Now"
8. Verify Step 1 email
9. Verify Supabase record
10. Verify next scheduled step
11. Change lead to a terminal status
12. Run worker again
13. Confirm sequence stops
```

---

# Email Infrastructure Troubleshooting

## Emails Are Not Sending

Check:

```text
1. SMTP credentials
2. Gmail App Password
3. Backend environment variables
4. SMTP connection
5. Server logs
6. Rate limits
7. Recipient email
```

---

## Test Email Works but Campaign Does Not

Check:

```text
1. Recipient selection
2. Lead status
3. Do Not Contact exclusion
4. Bounced exclusion
5. campaign_leads history
6. Campaign status
7. Server dispatch logs
```

---

## Personalization Is Incorrect

Check:

```text
1. Lead data
2. Variable spelling
3. Template interpolation
4. Fallback values
5. Rendered preview
```

---

## Sequence Does Not Send

Check:

```text
1. Sequence is active
2. Lead is enrolled
3. Step is due
4. Lead is not in a terminal status
5. SMTP is working
6. Worker is running
7. Supabase sequence records exist
```

---

# Email Infrastructure Operational Checklist

```text
[ ] Gmail SMTP configured
[ ] Gmail App Password configured
[ ] SMTP credentials server-side
[ ] Nodemailer configured
[ ] Email service operational
[ ] Newsletter emails operational
[ ] B2B campaigns operational
[ ] Test email operational
[ ] Email sequences operational
[ ] Rate limiting enabled
[ ] Duplicate protection enabled
[ ] Do Not Contact protection enabled
[ ] Bounced lead protection enabled
[ ] Delivery logs persisted
[ ] Supabase integration verified
[ ] ProBitian branding verified
[ ] Production URLs verified
```

---

# Production Email Architecture

```text
                         PROBITIAN
                             │
                             ▼
                    Admin Control Center
                             │
                ┌────────────┼────────────┐
                │            │            │
                ▼            ▼            ▼
            Newsletter    B2B CRM     Sequences
                │            │            │
                └────────────┼────────────┘
                             ▼
                       Backend API
                             │
                             ▼
                       Email Service
                             │
                             ▼
                         Nodemailer
                             │
                             ▼
                       Gmail SMTP
                             │
                             ▼
                         Recipient
```

For B2B CRM activity, delivery and campaign state are persisted in Supabase:

```text
Email Service
      ↓
Delivery Result
      ↓
Supabase
      ↓
campaign_leads
      ↓
Lead Outreach History
```

This provides a controlled, server-side email delivery architecture while keeping CRM state and outreach history persistent in the production database.

```
```
