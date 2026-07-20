# Arclane Product Bible — Volume VI-F
# Security Engineering Handbook

## 6-F.1 Purpose of this volume

This volume defines how Arclane protects customers, staff, business operations, payments, and data.

If the previous volumes defined the product, brand, system structure, frontend, backend, data, and platform foundations, then this volume defines the security standards that protect the entire product from misuse, abuse, and compromise.

This document answers:
- What are the major security threats to Arclane?
- How should authentication and authorization work?
- How should APIs, server actions, and webhooks be protected?
- How should secrets, payments, and customer data be handled?
- What security rules should AI agents follow?
- What is the definition of secure completion?

The goal is not to make security invisible only to engineers.
The goal is to make customers feel safe without making the product hard to use.

---

## 6-F.2 Security philosophy

### Core principle
Security should protect trust without adding unnecessary friction.

### Security mission
The security model should ensure that:
- customer information is protected,
- payments are verified,
- sensitive actions are authorized,
- operational misuse is minimized,
- and the business can respond safely to incidents.

### Security priorities
1. Customer data protection
2. Authentication integrity
3. Authorization and ownership
4. Payment security
5. Webhook security
6. Admin security
7. Infrastructure security
8. Supply chain security
9. Monitoring and recovery

### What security should do
- preserve trust,
- reduce attack surface,
- prevent unauthorized access,
- validate all important inputs,
- and make failures visible and recoverable.

### What security should not do
- create confusing UX,
- rely only on client-side checks,
- expose secrets,
- or depend on undocumented manual discipline.

---

## 6-F.3 Threat model

Arclane should assume that adversarial behavior exists.

### Customer-facing threats
- credential stuffing
- account takeover
- session hijacking
- fake reviews
- fraudulent orders
- coupon abuse
- bot traffic
- spam submissions
- refund abuse

### Business threats
- admin compromise
- inventory manipulation
- payment spoofing
- webhook spoofing
- data leaks
- internal privilege misuse
- order tampering

### Platform threats
- SQL injection
- XSS
- CSRF
- SSRF
- dependency compromise
- secrets exposure
- insecure file uploads
- misconfigured access controls

### Security principle
If something can be abused, it should be assumed that someone will eventually try.

---

## 6-F.4 Identity security

### Authentication providers
Arclane may use:
- email-based login
- Google login
- phone-based login
- future passkeys where appropriate

### Authentication rules
- never store plaintext passwords
- require verified identity where appropriate
- protect reset and recovery flows
- keep session handling secure
- invalidate sessions when necessary

### Session security
- use secure cookies where applicable
- keep tokens protected
- avoid exposing session secrets to the client
- rotate credentials when needed

### Identity principle
Authentication proves who the user is.
Authorization determines what the user is allowed to do.

---

## 6-F.5 Authorization security

### Roles
At minimum, the system should distinguish:
- guest
- customer
- staff
- admin
- super admin (if ever needed)

### Authorization responsibilities
- protect customer account data
- protect admin operations
- protect order data
- protect membership settings
- protect fulfillment actions
- protect refund and coupon operations

### Authorization rule
Never trust the frontend to enforce access control.

### Ownership rule
A user may access only their own customer data unless explicitly authorized for a staff role.

### Least privilege
Each role should receive only the access it truly needs.

---

## 6-F.6 API security

### API principle
Every API or mutation endpoint is a trust boundary.

### Security requirements for every mutation
- authentication check
- authorization check
- input validation
- ownership verification
- rate limiting where appropriate
- safe error handling

### API rule
Never trust request bodies, query strings, headers, or client-side state by default.

### API design principle
Endpoints should return predictable, safe, and minimally revealing responses.

---

## 6-F.7 Server Actions security

### Server Actions principle
Server Actions are convenient, but they are not automatically safe.

### Required checks
- validate input with shared schemas
- check session identity
- check permissions
- verify ownership if needed
- guard against duplicate submission where relevant

### Server Action rule
Never assume hidden form fields are trustworthy.

### Security note
Server Actions should be kept thin and should delegate to backend business logic when possible.

---

## 6-F.8 Webhook security

### Webhook principle
Webhooks are external input and must be treated as untrusted until verified.

### Webhook requirements
- signature verification
- payload validation
- timestamp or replay protection where supported
- idempotency handling
- event type validation

### Common webhook sources
- payment provider
- shipping provider
- email provider
- future membership or AI services

### Webhook rule
A webhook should never be enough on its own to change sensitive state without verification.

---

## 6-F.9 Payment security

### Payment principle
Payment processing must be traceable and verified on the server.

### Payment requirements
- use the selected payment provider securely
- verify results server-side
- store payment references safely
- reconcile payment events with orders
- handle duplicate events gracefully

### Payment rule
Never mark an order as paid because the client says it succeeded.

### Payment risk areas
- failed callbacks
- duplicated notifications
- spoofed responses
- partial completion
- customer refresh during redirect
- network interruptions

### Payment security outcome
The system should be resilient enough that the order state remains accurate despite payment complexity.

---

## 6-F.10 Data security

### Data principle
Customer data is valuable and should be protected accordingly.

### Sensitive data categories
- personal contact information
- addresses
- order history
- payment references
- login identifiers
- staff actions
- membership data
- support records

### Data rules
- collect only what is needed
- retain only what is useful or required
- protect access based on role and ownership
- avoid exposing sensitive data unnecessarily in logs or UI

### Data security rule
If a piece of data does not need to be public, it should not be public.

---

## 6-F.11 Input validation and sanitization

### Validation principle
All externally influenced input must be validated before it affects business state.

### Validation responsibilities
- shape validation
- type validation
- business rule validation
- length checks
- format checks
- safe enumerations

### Sanitization rules
- sanitize user-generated content where needed
- avoid unsafe HTML rendering
- strip or escape dangerous input where appropriate

### Validation rule
Client-side validation improves usability.
Server-side validation preserves safety.

---

## 6-F.12 XSS protection

### XSS principle
Never render unsafe content without proper handling.

### XSS protection rules
- avoid dangerouslySetInnerHTML unless absolutely necessary
- sanitize rich text if supported
- escape user content properly
- keep content rendering safe by default

### XSS rule
Any user-generated content should be assumed hostile until safely processed.

---

## 6-F.13 CSRF protection

### CSRF principle
State-changing requests should be protected against forgery.

### Protection rules
- use framework protections
- keep mutations server-bound
- verify request legitimacy where needed
- avoid insecure cookie usage patterns

### CSRF rule
Do not rely on obscurity for protection.

---

## 6-F.14 SSRF protection

### SSRF principle
The backend should not fetch arbitrary untrusted URLs without safeguards.

### SSRF rules
- whitelist safe destinations
- validate URL inputs
- avoid arbitrary server-side fetches from user input
- protect any outbound fetch-based utilities carefully

### SSRF rule
If the user controls the URL, the backend must assume risk.

---

## 6-F.15 File upload security

### Upload principle
Uploaded files are untrusted.

### Rules
- validate file type
- validate size
- restrict allowed formats
- generate safe filenames
- store files outside the application server
- never execute uploaded files
- scan if necessary in future

### File upload use cases
- product images
- user review images in future
- support attachments in future

### Upload rule
Do not trust file extensions alone.

---

## 6-F.16 Admin security

### Admin principle
Admin access should be treated as high trust.

### Admin requirements
- strong authentication
- explicit authorization
- role separation
- audit logging
- session timeout
- protected routes
- minimized privileges

### Admin security rule
Admin features must never be exposed to unauthorized users, even accidentally.

### Future admin hardening
- MFA
- device awareness
- audit dashboards
- approval flows for sensitive operations

---

## 6-F.17 Secrets management

### Secrets principle
Secrets are production-critical and should never be exposed.

### Secrets rules
- keep secrets in environment variables or a secret manager
- never commit secrets to Git
- never expose secrets to the browser
- never log secrets
- rotate compromised secrets promptly

### Secrets rule
If a secret is needed on the client, it should be rethought rather than exposed.

---

## 6-F.18 Security headers and transport

### Transport principle
All traffic should use HTTPS.

### Security headers to consider
- Content Security Policy
- HSTS
- X-Frame-Options or frame protections
- Referrer Policy
- Permissions Policy

### Transport rule
Security headers should support the brand’s trust posture and reduce avoidable exposure.

---

## 6-F.19 Dependency and supply chain security

### Dependency principle
Every dependency is part of the trust boundary.

### Rules
- keep dependencies minimal
- pin versions
- review maintenance status
- monitor advisories
- remove unused packages
- avoid unnecessary packages
- review package changes carefully

### Supply chain rule
A dependency should be added only if the value clearly outweighs the security and maintenance cost.

---

## 6-F.20 Logging security

### Logging principle
Logs should help operations without exposing sensitive data.

### Do not log
- passwords
- tokens
- OTPs
- payment secrets
- full payment payloads unless safe
- unnecessary PII

### Log instead
- request identifiers
- route names
- error categories
- safe metadata
- operational context

### Logging rule
Logs should be useful and privacy-aware.

---

## 6-F.21 Rate limiting and abuse protection

### Abuse protection principle
The platform should resist repetitive abuse patterns.

### Protect
- login
- OTP
- password reset
- checkout
- coupon usage
- review submission
- search endpoints
- support forms
- admin actions

### Rule
Rate limits should be applied where abuse is likely and where abuse would harm trust or cost.

### Abuse protection note
Invisible or low-friction controls are preferred when they do not harm usability.

---

## 6-F.22 Fraud and fraud-like behavior

### Fraud principle
Commerce systems attract abuse.

### Watch for
- fake orders
- repeated failed payments
- coupon abuse
- refund abuse
- multiple review spam
- account farming
- shipping manipulation

### Rule
Suspicious activity should be trackable and reviewable.

### Future improvements
- risk scoring
- behavioral analytics
- device trust
- fraud detection rules

---

## 6-F.23 Privacy and data minimization

### Privacy principle
Collect only the data required for the product and business.

### Data minimization rules
- avoid collecting unnecessary personal data
- reduce retention of temporary data
- use appropriate consent patterns
- support data requests where required
- document retention policies

### Privacy rule
Privacy should be respected by default.

---

## 6-F.24 Audit logging

### Audit principle
Sensitive actions should be traceable.

### Log audit events for
- admin actions
- role changes
- coupon creation
- refund actions
- order edits
- inventory changes
- membership changes
- support interventions

### Audit rule
If an action can affect money, access, or trust, it should be auditable.

### Audit note
Audit logs should be tamper-resistant where practical.

---

## 6-F.25 Monitoring security events

### Events to monitor
- failed login spikes
- unusual admin activity
- payment anomalies
- webhook failures
- rate limit violations
- repeated validation failures
- permission errors

### Security monitoring rule
Security monitoring should support early detection, not just post-incident analysis.

---

## 6-F.26 Incident response

### Incident principle
Security incidents should be handled calmly and consistently.

### Incident severity example
- P0: active compromise or critical exposure
- P1: severe risk or major abuse
- P2: limited impact but important
- P3: minor issue

### Incident response steps
1. Detect
2. Contain
3. Investigate
4. Remediate
5. Verify
6. Document
7. Improve

### Incident rule
Every meaningful incident should produce a learning artifact.

---

## 6-F.27 Testing security

### Security tests should cover
- authorization checks
- input validation
- webhook verification
- payment verification
- admin route protection
- session behavior
- error message safety
- rate-limited behavior

### Testing rule
Security-sensitive paths deserve explicit tests.

### Security test principle
If a security rule exists, it should be tested or otherwise verified.

---

## 6-F.28 AI security rules

### AI must never
- expose secrets
- bypass authorization
- disable validation
- remove security headers
- weaken webhook verification
- suggest unsafe shortcuts for sensitive systems

### AI must
- explain security-related changes
- preserve existing protections
- recommend tests for sensitive flows
- update documentation if security behavior changes

### AI rule
Security is never a place for silent experimentation.

---

## 6-F.29 Definition of Done

A security-sensitive feature is complete only if:
- authorization is enforced
- validation is implemented
- secrets are protected
- payment or webhook logic is verified if relevant
- logs are safe
- tests exist
- error messages are safe
- documentation is updated

---

## 6-F.30 Current, evolution, and rationale

### Current (MVP)
- secure authentication
- protected customer and admin flows
- server-side validation
- payment verification
- webhook verification
- safe logging
- basic rate limiting
- clear roles and ownership

### Evolution
- MFA
- passkeys
- fraud detection
- device trust
- stronger audit tooling
- advanced security monitoring

### Decision rationale
This security model protects the core commerce experience without slowing the product down unnecessarily.

---

## 6-F.31 Security summary

Arclane should feel safe to use because the system is designed to protect users, money, and data from the beginning.

Security is a foundation of trust, not a separate concern.

---

## 6-F.32 Closing statement

If customers trust Arclane with their data and payment, the security model is doing its job.

This volume defines the standards that make that trust possible.
