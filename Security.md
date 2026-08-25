````markdown
# Security

This document describes the security controls currently implemented in the ProBitian application.

The security model is implemented primarily in the Express backend (`server.ts`) and protects the public website, Admin Portal, CMS APIs, CRM APIs, file uploads, email operations, Supabase access, and administrative sessions.

---

# 1. Security Architecture

ProBitian uses a server-controlled security architecture:

```text
Browser
   │
   ▼
React Application
   │
   ▼
Express Backend
   │
   ├── Origin Validation
   ├── CORS Protection
   ├── CSRF Protection
   ├── Admin Authentication
   ├── Rate Limiting
   ├── Request Validation
   ├── File Validation
   ├── Content Sanitization
   │
   ├── Supabase PostgreSQL
   ├── Supabase Storage
   └── Gmail SMTP
````

Sensitive operations are performed server-side.

---

# 2. Security Headers

The backend adds security-related HTTP response headers.

Implemented headers include:

```text
X-Content-Type-Options
X-Frame-Options
Content-Security-Policy
X-XSS-Protection
Referrer-Policy
Permissions-Policy
Strict-Transport-Security
```

These headers are applied centrally through Express middleware.

---

# 3. MIME Sniffing Protection

The backend sends:

```http
X-Content-Type-Options: nosniff
```

This prevents browsers from attempting to reinterpret files as a different MIME type than the server declares.

---

# 4. Clickjacking Protection

Production responses use:

```http
X-Frame-Options: SAMEORIGIN
```

and:

```text
Content-Security-Policy:
frame-ancestors 'self'
```

This prevents the production ProBitian application from being embedded inside an arbitrary external website.

AI Studio development and preview environments have a more permissive frame policy because the application may need to be rendered inside AI Studio.

---

# 5. Content Security Policy

The backend applies a Content Security Policy through the `Content-Security-Policy` response header.

Production uses:

```text
frame-ancestors 'self'
```

Development / AI Studio preview environments allow the specific AI Studio and Google-related origins required by the development environment.

This environment-aware behavior prevents development embedding requirements from weakening the production clickjacking policy.

---

# 6. Referrer Policy

ProBitian uses:

```http
Referrer-Policy: strict-origin-when-cross-origin
```

This limits the amount of referring URL information exposed to external origins.

---

# 7. Permissions Policy

The backend disables browser access to sensitive device capabilities:

```text
camera=()
microphone=()
geolocation=()
```

Therefore, the application does not request these browser capabilities through its standard Permissions Policy.

---

# 8. HTTPS / HSTS

When ProBitian is running through HTTPS in production, the backend enables:

```http
Strict-Transport-Security:
max-age=31536000; includeSubDomains
```

This instructs compatible browsers to use HTTPS for future requests to the application.

The backend detects HTTPS through:

```text
req.secure
x-forwarded-proto
x-forwarded-ssl
```

This is important because ProBitian may run behind a reverse proxy or Cloud Run.

---

# 9. Reverse Proxy Configuration

The Express server explicitly trusts the first reverse proxy:

```text
app.set('trust proxy', 1)
```

This allows the application to correctly determine client IP information when running behind infrastructure such as:

```text
Nginx
Cloud Run
```

The resolved client IP is also used by the server-side rate limiting system.

---

# 10. CORS Protection

ProBitian does not use unrestricted CORS.

The backend implements an explicit origin allowlist.

Allowed production domains include:

```text
https://probitian.com
https://www.probitian.com
https://*.probitian.com
https://probitian.ai.studio
```

Development origins include:

```text
http://localhost:3000
http://127.0.0.1:3000
http://localhost:5173
http://127.0.0.1:5173
```

The backend also supports the AI Studio development/preview environment.

---

# 11. Configurable CORS Origins

Additional trusted origins can be supplied through environment configuration.

The backend checks:

```text
APP_URL
FRONTEND_URL
PUBLIC_URL
VITE_SITE_URL
CORS_ALLOWED_ORIGINS
```

This allows deployment-specific trusted origins without hardcoding every environment into the application.

---

# 12. Unauthorized Origin Handling

When an Origin header is supplied, the backend validates it against the allowlist.

Unauthorized CORS preflight requests receive:

```json
{
  "error": "CORS policy violation: Unauthorized origin"
}
```

The application therefore does not simply return:

```text
Access-Control-Allow-Origin: *
```

for administrative functionality.

---

# 13. CSRF Protection

State-changing requests to sensitive API areas are protected against untrusted cross-site requests.

Protected HTTP methods include:

```text
POST
PATCH
PUT
DELETE
```

The protection applies to:

```text
/api/admin/*
/api/cms/*
```

The backend validates the request Origin.

If an Origin is not trusted, the request is rejected.

---

# 14. Referer Validation

When a state-changing request does not contain an Origin header but contains a Referer header, the backend validates the Referer origin.

Invalid Referer values are rejected.

Possible responses include:

```json
{
  "error": "Forbidden: Untrusted cross-site request referer"
}
```

Malformed Referer values are also rejected.

---

# 15. Protected Administrative APIs

Administrative APIs require a valid Admin session.

Examples include:

```text
/api/admin/*
```

The backend uses the `requireAdmin` middleware to validate the authenticated administrator before allowing protected operations.

If authentication is missing or invalid:

```http
401 Unauthorized
```

is returned.

Example:

```json
{
  "error": "Unauthorized: Admin authentication required"
}
```

---

# 16. Admin Session Architecture

ProBitian uses signed Admin session tokens.

The session payload contains:

```text
email
createdAt
expiresAt
nonce
```

The session token is cryptographically signed using:

```text
HMAC-SHA256
```

The signature is generated server-side.

---

# 17. Session Secret

The signing secret is resolved from server-side environment configuration.

The current priority is:

```text
ADMIN_PASSKEY
SUPABASE_SECRET_KEY
SESSION_SECRET
```

If none are available, the server generates an ephemeral cryptographic key for that process instance.

Production deployments should always provide a stable explicit secret through secure environment configuration.

---

# 18. Timing-Safe Session Verification

Session signatures are compared using Node.js cryptographic timing-safe comparison:

```text
crypto.timingSafeEqual()
```

This avoids a simple byte-by-byte comparison for the signed session token.

The server also validates:

```text
token format
signature
payload
email
expiration
```

before accepting the session.

---

# 19. Session Expiration

Admin sessions have a default maximum age of:

```text
24 hours
```

The token contains an explicit:

```text
expiresAt
```

timestamp.

Expired sessions are rejected.

The server also periodically cleans expired entries from the in-memory session cache.

---

# 20. Session Revocation

The backend maintains a revoked-session collection.

A revoked token is rejected even when the token itself remains cryptographically valid.

This provides server-side session invalidation for the current application process.

---

# 21. Secure Admin Cookie

The Admin session is stored in the:

```text
admin_session
```

cookie.

In HTTPS environments the cookie uses:

```text
HttpOnly
Secure
SameSite=None
Path=/
```

In non-HTTPS development environments it uses:

```text
HttpOnly
SameSite=Lax
Path=/
```

The `HttpOnly` attribute prevents normal client-side JavaScript from directly reading the Admin session cookie.

---

# 22. Multi-Instance Session Support

The application includes a stateless cryptographic fallback for session validation.

This is important for deployments where multiple application instances may exist, such as Cloud Run.

The server can validate the signed token even when the token is not present in the local in-memory session cache.

Architecture:

```text
Request
   │
   ▼
Admin Cookie
   │
   ├── In-memory session
   │
   └── Cryptographic token verification
```

---

# 23. Rate Limiting

ProBitian implements server-side IP-based rate limiting.

The limiter uses the resolved client IP from Express.

Rate limits are maintained independently for different operations.

---

# 24. Login Rate Limit

Admin login attempts are limited to:

```text
10 requests
per 15 minutes
```

When exceeded:

```json
{
  "error": "Too many login attempts. Please try again in 15 minutes."
}
```

is returned.

---

# 25. Newsletter Subscription Rate Limit

Newsletter subscription requests are limited to:

```text
10 requests
per 15 minutes
```

---

# 26. Unsubscribe Rate Limit

Unsubscribe requests are limited to:

```text
20 requests
per 15 minutes
```

---

# 27. Contact Form Rate Limit

Public contact form submissions are limited to:

```text
10 requests
per 15 minutes
```

This helps reduce automated contact-form abuse.

---

# 28. Upload Rate Limit

Upload operations are limited to:

```text
30 requests
per 15 minutes
```

---

# 29. Email Test Rate Limit

Test email operations are limited to:

```text
10 requests
per 15 minutes
```

This prevents repeated automated test-email abuse.

---

# 30. Campaign Broadcast Rate Limit

Production campaign broadcast requests are limited to:

```text
5 requests
per 15 minutes
```

This is particularly important because campaign operations can result in real external email delivery.

---

# 31. Rate Limit Response

When a rate limit is exceeded, the backend returns:

```http
429 Too Many Requests
```

Example:

```json
{
  "error": "Too many requests. Please try again later."
}
```

---

# 32. Request Body Protection

Normal JSON requests are limited to:

```text
500 KB
```

URL-encoded requests are also limited to:

```text
500 KB
```

This provides a baseline protection against unnecessarily large request bodies.

Large upload operations use their dedicated processing path rather than simply increasing the global request limit.

---

# 33. Protected Source Files

The backend blocks direct access to sensitive development artifacts.

Requests targeting:

```text
.map
.env
.git
```

are rejected with:

```json
{
  "error": "Access denied"
}
```

This prevents accidental exposure of:

```text
source maps
environment files
Git metadata
```

---

# 34. TypeScript Source Protection

In production mode, direct requests for TypeScript source files are blocked.

For example:

```text
.ts
```

requests receive:

```json
{
  "error": "Access denied"
}
```

This prevents the deployed application from serving backend TypeScript source files directly.

---

# 35. Cache Protection for HTML

For the main application HTML responses, the backend applies:

```http
Cache-Control: no-cache, no-store, must-revalidate
Pragma: no-cache
Expires: 0
```

This reduces the possibility of users receiving stale administrative/application HTML.

---

# 36. Server-Side Supabase Credentials

The backend creates the server-side Supabase client using:

```text
SUPABASE_URL
SUPABASE_SECRET_KEY
```

or:

```text
SUPABASE_SERVICE_ROLE_KEY
```

These credentials are loaded by the backend.

They must never be exposed to the browser.

---

# 37. Supabase Session Persistence

The server-side Supabase client is created with:

```text
persistSession: false
```

The server therefore does not use a browser-style persistent Supabase authentication session for its privileged backend client.

---

# 38. CRM Data Security

The B2B CRM uses dedicated Supabase PostgreSQL tables:

```text
public.leads
public.lead_campaigns
public.campaign_leads
```

The production application treats Supabase as the authoritative source of truth.

CRM records must not be persisted permanently in:

```text
localStorage
sessionStorage
React state
local JSON files
```

The backend should return a database error when the production database operation fails rather than silently storing the record elsewhere.

---

# 39. CRM Administrative Protection

CRM operations are administrative operations.

Examples include:

```text
GET /api/admin/leads
POST /api/admin/leads
PATCH /api/admin/leads/:id/status
DELETE /api/admin/leads/:id
POST /api/admin/leads/import
GET /api/admin/lead-campaigns
POST /api/admin/lead-campaigns
POST /api/admin/lead-campaigns/:id/send
```

These operations are protected by the Admin authentication layer.

---

# 40. Campaign Email Protection

Email operations have additional rate limiting because they can communicate externally.

The system separates:

```text
Test Email
```

from:

```text
Campaign Broadcast
```

The server applies separate rate limiters:

```text
emailTestLimiter
emailSendLimiter
```

This prevents unrestricted repeated email dispatch requests.

---

# 41. Campaign Recipient Safety

The B2B outreach system contains recipient-level safeguards.

The campaign system excludes leads that should not receive outreach, including:

```text
Do Not Contact
Bounced
```

It also uses campaign recipient history to prevent accidental duplicate sends.

---

# 42. Automated Sequence Safety

The automated email sequence system also respects terminal lead states.

Sequences stop when a lead reaches a terminal status such as:

```text
Replied
Interested
Demo Requested
Converted
Do Not Contact
Bounced
Not Interested
```

This prevents automated follow-up from continuing after a meaningful response, conversion, opt-out, or delivery failure.

---

# 43. Signed Unsubscribe Tokens

ProBitian generates signed unsubscribe tokens.

The token contains the normalized subscriber email and an HMAC signature.

The signature uses:

```text
HMAC-SHA256
```

The backend verifies the signature before accepting the unsubscribe identity.

---

# 44. Constant-Time Unsubscribe Verification

Unsubscribe signatures are compared using:

```text
crypto.timingSafeEqual()
```

This prevents simple timing-based comparison weaknesses.

The implementation also maintains compatibility with the application's legacy 16-character signature format.

---

# 45. HTML Escaping

The backend contains an HTML escaping function that converts dangerous HTML characters:

```text
&
<
>
"
'
```

into safe HTML entities.

This is used where server-generated content needs to be safely represented in HTML.

---

# 46. SVG Security

ProBitian allows SVG media but sanitizes SVG content before accepting it for application use.

The sanitizer removes:

```text
DOCTYPE
ENTITY
script
iframe
object
embed
foreignObject
applet
meta
link
form
base
frame
frameset
input
textarea
button
select
option
canvas
video
audio
source
```

This is specifically intended to prevent executable or embedded content from being introduced through uploaded SVG files.

---

# 47. SVG Event Handler Protection

The SVG sanitizer removes inline DOM event handlers such as:

```text
onload
onerror
onclick
onmouseover
```

and other `on*` attributes.

This prevents uploaded SVG content from carrying executable browser event handlers.

---

# 48. SVG URL Scheme Protection

The SVG sanitizer also blocks dangerous URL schemes such as:

```text
javascript:
vbscript:
data:text/html
```

in relevant attributes including:

```text
href
src
xlink:href
action
data
```

Unsafe values are replaced with a safe placeholder.

---

# 49. File Signature Validation

Uploaded files are not trusted solely because the browser declares a MIME type.

The backend includes file-signature validation.

The validation inspects the actual file buffer and claimed extension/MIME information.

---

# 50. Executable File Protection

The upload validator specifically blocks Windows executable signatures.

For example, the Windows PE/MZ signature:

```text
4D 5A
```

is rejected.

The backend returns an error similar to:

```text
Executable binary files are strictly forbidden
```

This prevents executable binaries from being accepted as normal media uploads.

---

# 51. Supabase Storage

The production media bucket is:

```text
probitian-media
```

The server-side application manages this bucket through Supabase Storage.

Storage operations occur through the server-side Supabase client.

---

# 52. Media Upload Security

Media uploads pass through server-side validation before being stored.

The upload security layer is designed to validate:

```text
File content
Claimed MIME type
Extension
File signature
```

This is stronger than trusting the filename or browser-provided MIME type alone.

---

# 53. Production vs Development Security

Some security behavior intentionally differs between environments.

Development / AI Studio preview may allow:

```text
AI Studio embedding
Google-related preview origins
Localhost development origins
```

Production applies stricter controls, including:

```text
SAMEORIGIN frame protection
Strict frame-ancestors policy
HTTPS HSTS
Production source-file blocking
```

Development exceptions should not be interpreted as production security policy.

---

# 54. Environment Secrets

The following types of credentials must remain server-side:

```text
ADMIN_PASSKEY
SESSION_SECRET
SUPABASE_SECRET_KEY
SUPABASE_SERVICE_ROLE_KEY
SMTP credentials
Gmail App Password
AI/API credentials
```

They must not be committed into the Git repository.

---

# 55. Public vs Server-Side Configuration

ProBitian distinguishes between browser-safe configuration and server secrets.

Browser-facing configuration may contain public application information.

Privileged credentials must only be available to:

```text
Node.js / Express
Server-side services
```

The server-side Supabase client is intentionally configured with session persistence disabled.

---

# 56. Security Boundaries

The main security boundaries in ProBitian are:

```text
Public Website
     │
     ▼
Public APIs
     │
     ├── Rate Limits
     ├── Input Validation
     └── Origin Protection
     
Admin Portal
     │
     ▼
Admin APIs
     │
     ├── Admin Session
     ├── CSRF / Origin Protection
     ├── Rate Limits
     └── Supabase
```

---

# 57. Security-Critical Email Boundary

Email sending is treated as a high-impact operation.

```text
Admin
  │
  ▼
Authenticated API
  │
  ▼
Recipient Validation
  │
  ▼
Rate Limiter
  │
  ▼
Duplicate / Safety Checks
  │
  ▼
SMTP
  │
  ▼
External Recipient
```

This is why campaign broadcasts and test emails have separate server-side controls.

---

# 58. Security-Critical CRM Boundary

CRM persistence follows:

```text
Admin User
    │
    ▼
Authenticated Admin Portal
    │
    ▼
Protected CRM API
    │
    ▼
Validation
    │
    ▼
Supabase PostgreSQL
```

The browser is not the source of truth.

---

# 59. Security Development Rules

When modifying ProBitian:

* Do not expose server secrets to React.
* Do not add unrestricted CORS.
* Do not bypass `requireAdmin` for Admin APIs.
* Do not remove CSRF/origin protection from state-changing Admin APIs.
* Do not disable rate limits on email operations without a specific security review.
* Do not store production CRM data in browser storage.
* Do not trust uploaded file extensions alone.
* Do not accept executable file signatures as media.
* Do not allow executable SVG content.
* Do not expose `.env` or `.git` files.
* Do not expose production TypeScript source files.
* Do not commit credentials.
* Do not weaken production security to solve a development-only problem.

---

# 60. Security Testing Checklist

Before deploying a security-sensitive change:

* [ ] `npm run lint` passes
* [ ] `npm run build` passes
* [ ] Admin API rejects unauthenticated requests
* [ ] Invalid Admin sessions are rejected
* [ ] Expired sessions are rejected
* [ ] Untrusted CORS origins are rejected
* [ ] Untrusted state-changing requests are rejected
* [ ] Rate limits return HTTP 429 when exceeded
* [ ] CRM data still persists only through Supabase
* [ ] Campaign duplicate protection still works
* [ ] Do Not Contact leads remain excluded
* [ ] Bounced leads remain excluded
* [ ] Sequence terminal-status stopping still works
* [ ] Test-email restrictions remain active
* [ ] Uploaded SVG content is sanitized
* [ ] Executable file signatures are rejected
* [ ] `.env` and `.git` paths remain blocked
* [ ] Production `.ts` source access remains blocked
* [ ] No secret appears in frontend code or API responses

---

# 61. Security Incident Response

If a production credential is accidentally exposed:

1. Do not commit additional copies of the credential.
2. Immediately rotate the affected credential.
3. Update the production environment variable.
4. Restart/redeploy the affected application.
5. Check whether the credential was used.
6. Review relevant application and provider logs.
7. Remove the exposed secret from the repository history when appropriate.
8. Re-test the affected integration.

For Gmail SMTP credentials, rotate the Gmail App Password rather than continuing to use an exposed credential.

For Supabase privileged credentials, rotate the affected key according to the production Supabase configuration.

---

# 62. Security Philosophy

The ProBitian security model is based on several concrete principles:

```text
Authenticate administrative users
            +
Validate request origins
            +
Limit sensitive operations
            +
Keep secrets server-side
            +
Validate uploaded files
            +
Sanitize uploaded SVG content
            +
Protect production source files
            +
Persist authoritative data in Supabase
            +
Protect external email operations
```

The security controls described on this page are based on the current implementation in `server.ts` and should be updated whenever the application's security architecture changes.

