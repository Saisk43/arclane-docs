# Arclane Product Bible — Volume VI-C
# Backend Engineering Handbook

## 6-C.1 Purpose of this volume

This volume defines how the Arclane backend should be designed, organized, secured, and maintained.

If Volume VI-A defined the overall system architecture and Volume VI-B defined the frontend engineering handbook, then this volume defines the backend engineering standards that power the business.

This document answers:
- How should backend logic be structured?
- What belongs in Server Actions versus Route Handlers?
- How should business rules be implemented safely?
- How should data be validated and persisted?
- How should integrations be isolated?
- How should errors be handled?
- How should authorization and security work?
- How should the backend remain scalable and AI-friendly?

The goal is a backend that is:
- predictable,
- secure,
- maintainable,
- testable,
- and aligned with the business model of Arclane.

---

## 6-C.2 Backend philosophy

### Core principle
The backend exists to protect the business truth.

### Backend mission
The backend should:
- enforce business rules,
- preserve data integrity,
- coordinate external services,
- authorize sensitive actions,
- and make the product reliable at scale.

### Backend priorities
1. Correctness
2. Security
3. Maintainability
4. Clarity
5. Performance
6. Extensibility
7. AI friendliness

### What the backend should do
- keep sensitive logic on the server
- validate all important inputs
- ensure consistent business behavior
- manage data changes safely
- isolate integrations behind clear interfaces
- expose predictable outputs to the frontend

### What the backend should not do
- contain random UI concerns
- scatter business logic across components
- trust client data blindly
- let integrations leak across the codebase
- become over-abstracted before necessary
- use unnecessary microservices for MVP

---

## 6-C.3 Backend architecture style

### Recommended style
Use a **server-first modular monolith** with clear domain boundaries.

### Why
This allows:
- fast development,
- low operational overhead,
- strong maintainability,
- and easier AI-assisted implementation.

### Backend layers
1. Input boundary
2. Validation boundary
3. Application/service layer
4. Domain logic layer
5. Data access layer
6. Integration layer

### Layer rule
Each layer should have a clearly defined responsibility.

### Backend design principle
The backend should make the right thing easy and the wrong thing difficult.

---

## 6-C.4 Server Actions vs Route Handlers

### Server Actions
Use Server Actions for:
- form submissions,
- cart updates,
- wishlist updates,
- account updates,
- address actions,
- checkout-related actions when appropriate,
- and other direct user-triggered state changes.

### Route Handlers
Use Route Handlers for:
- webhooks,
- API-style endpoints,
- external integrations,
- order tracking endpoints,
- public utility endpoints,
- and situations requiring explicit HTTP request/response control.

### Rule
Do not force every backend action into a Route Handler if a Server Action is simpler and safer.

### Boundary principle
Use the lowest-complexity mechanism that safely supports the use case.

---

## 6-C.5 Application/service architecture

### Service layer purpose
The service layer should contain business logic that is shared, testable, and reusable across multiple entry points.

### What belongs in services
- order creation logic
- pricing and totals calculation
- inventory reservation
- coupon application
- shipment state transitions
- membership / subscription rules
- review eligibility checks
- wishlist behavior rules
- notification orchestration
- integration coordination

### What should not live in services
- presentation concerns
- raw framework code
- uncontrolled database access if a dedicated data layer is used
- duplicated rules that should be centralized

### Service rule
Services should be explicit and focused.

---

## 6-C.6 Repository / data access layer

### Data access principle
Data access should be consistent and centralized where it provides clarity.

### Why a data access layer
A repository or data access layer can:
- isolate database queries,
- reduce duplication,
- simplify testing,
- and make schema evolution safer.

### When to use it
Use a data access layer when the same query or mutation pattern is repeated or when isolation improves clarity.

### When not to overuse it
Do not create a repository abstraction if it only wraps a single trivial query and adds no value.

### Data access rule
Business logic should not be tightly coupled to raw SQL or ORM details unless that coupling is deliberate and simple.

---

## 6-C.7 Domain modules

The backend should be organized around major product domains.

### Core backend domains
- Authentication
- Users / Profiles
- Catalog
- Collections
- Search
- Cart
- Checkout
- Orders
- Payments
- Reviews
- Wishlist
- Wardrobe Builder
- Arclane Circle
- Admin
- Shipping / Fulfillment
- Notifications
- Support
- Analytics events

### Module ownership
Each domain should own:
- its business rules,
- its validation schemas,
- its service functions,
- its data operations,
- and its integration logic where appropriate.

### Domain rule
Do not centralize all backend logic in one giant service file.

---

## 6-C.8 Business rules architecture

### Why business rules matter
Arclane is not just a website. It is a commerce system with meaningful rules:
- pricing,
- inventory,
- shipping,
- returns,
- loyalty,
- and order state transitions.

### Core business rules
- products must have valid variants
- checkout must validate stock and price consistency
- orders must be created atomically
- coupons must be validated against rules
- shipping must respect address and delivery availability
- returns must respect policy windows
- reviews should respect verification rules
- membership features must respect entitlement rules

### Rule
All business-critical decisions should happen on the server, not in the browser.

### Business rule principle
If the frontend and backend disagree, the backend wins.

---

## 6-C.9 Pricing and totals architecture

### Pricing principle
The backend should calculate and confirm all final totals.

### Totals should include
- item subtotal
- discounts
- shipping
- taxes if applicable
- final payable amount

### Important rule
The frontend can display estimated totals, but the backend must verify and finalize them before payment/order creation.

### Pricing consistency rule
Never trust the client’s displayed price as the final truth.

### Consequence
If a product price changes or a coupon is invalid, the backend should reject or recalculate accordingly.

---

## 6-C.10 Inventory architecture

### Inventory principle
Inventory must prevent overselling and maintain confidence in order fulfillment.

### Inventory responsibilities
- stock availability checks
- quantity reservation
- stock decrement after order confirmation
- stock release on failed payment / abandoned flow where appropriate
- low-stock awareness

### Inventory rule
Do not rely only on UI availability indicators.

### Inventory design note
Even for a single warehouse, inventory should be modeled clearly so it can later expand.

### Future considerations
Inventory logic should be able to evolve toward:
- more advanced reservation strategies,
- multi-location support,
- or fulfillment integration.

---

## 6-C.11 Cart architecture

### Cart principle
The cart should be a reliable temporary shopping state that can transition into checkout cleanly.

### Cart responsibilities
- hold selected items
- calculate interim totals
- preserve quantities
- reflect applicable stock limitations
- support guest and logged-in users
- support merge behavior when needed

### Cart rules
- validate variants exist
- validate quantities
- ensure the cart remains consistent if product data changes
- recalculate totals server-side before checkout

### Cart lifecycle
Cart state may be:
- guest/session-based
- user-based
- or a transition between the two

### Rule
Cart state should not become a chaotic hidden state machine.

---

## 6-C.12 Checkout architecture

### Checkout principle
Checkout is the most sensitive customer interaction and must be treated as a high-trust transaction.

### Checkout responsibilities
- validate cart state
- validate shipping address
- validate shipping eligibility
- validate totals
- create payment intent / order flow
- confirm payment result
- create order record
- send confirmation
- prepare fulfillment data

### Checkout rule
The order should only be created after all required checks pass.

### Important edge cases
- out of stock during checkout
- coupon invalid at final confirmation
- payment failure
- duplicated submission
- interrupted network flow
- retry behavior

### Checkout security rule
Never trust the frontend to finalize checkout.

---

## 6-C.13 Order architecture

### Order principle
Orders are the durable business record of purchase intent and fulfillment state.

### Order responsibilities
- preserve order history
- store pricing snapshots
- track fulfillment state
- support customer history
- support admin operations
- support support workflows

### Order data should include
- items purchased
- item snapshots
- selected size and color
- payment state
- shipping state
- customer details
- timestamps
- reference identifiers

### Order rule
Orders should remain auditable and resistant to accidental corruption.

---

## 6-C.14 Payment architecture

### Payment principle
Payments must be reliable, verifiable, and traceable.

### Payment responsibilities
- coordinate with Razorpay
- verify payment outcomes
- handle webhook validation
- store payment status
- map payment records to orders
- manage failure and retry states

### Payment rule
The payment gateway response is not enough by itself. The backend should verify the payment flow properly.

### Security rule
Payment-related webhooks must be verified and never assumed trustworthy just because they arrived.

### Failure handling
The backend should gracefully handle:
- incomplete payment
- failed payment
- duplicate webhook delivery
- delayed webhook arrival
- mismatched payment references

---

## 6-C.15 Review architecture

### Review principle
Reviews should build trust while protecting against abuse.

### Review responsibilities
- validate verified purchase eligibility
- prevent duplicate abuse
- attach reviews to products
- attach review ownership to users
- support moderation if needed

### Review rule
Only verified purchasers should be able to submit purchase-validated reviews unless future policy changes.

### Review moderation
Admin users should be able to:
- approve,
- hide,
- or moderate reviews when required.

---

## 6-C.16 Wishlist architecture

### Wishlist principle
Wishlist data should support future purchase decisions and wardrobe planning.

### Wishlist responsibilities
- save products
- persist for logged-in users
- support shareability
- support future wardrobe features
- preserve user preference signals

### Wishlist rule
Wishlist should be simple, reliable, and easy to reuse for future recommendation systems.

---

## 6-C.17 Wardrobe Builder architecture

### Wardrobe Builder principle
Wardrobe Builder is a system for connecting products into useful combinations.

### Backend responsibilities
- store product relationships
- store outfit suggestions
- support curated bundles
- connect wardrobe logic to collections and product taxonomy
- support future recommendation systems

### Wardrobe Builder rule
The backend should treat outfit logic as structured data, not just marketing content.

### Future value
This architecture can later power:
- recommendations,
- AI styling,
- capsule wardrobe logic,
- and membership personalization.

---

## 6-C.18 Arclane Circle architecture

### Arclane Circle principle
Arclane Circle is a relationship and loyalty layer.

### Backend responsibilities
- membership status
- benefits eligibility
- early access rules
- notifications
- loyalty-related data
- future personalization

### Arclane Circle rule
Membership should be manageable as a distinct business concept rather than a loose label.

### Future evolution
This system may later support:
- paid membership,
- loyalty behavior,
- stylist access,
- or premium delivery tiers.

---

## 6-C.19 Authentication and authorization

### Authentication
The backend should integrate with Clerk for identity management in the MVP.

### Authorization
Authorization should be explicit and role-aware.

### Roles
At minimum:
- guest
- customer
- staff
- admin

### Authorization responsibilities
- protect customer account actions
- protect admin actions
- prevent unauthorized data access
- validate ownership of orders, wishlists, and profiles

### Rule
Authentication proves identity. Authorization determines what the user is allowed to do.

### Backend security rule
Never assume the user can access a resource just because they are logged in.

---

## 6-C.20 Validation architecture

### Validation principle
Validation must happen at the boundary before data changes occur.

### Validation tools
Use shared schemas, ideally Zod, to validate:
- form submissions
- API payloads
- server actions
- webhook payloads
- and any other externally influenced input

### Validation responsibilities
- type checking
- shape checking
- business rule checks
- sanitization where needed

### Validation rule
Client validation is for usability. Server validation is for safety.

### Validation anti-pattern
Do not duplicate validation logic randomly across UI, server, and database without a clear reason.

---

## 6-C.21 Error handling architecture

### Error principle
Errors should be controlled, meaningful, and recoverable.

### Error categories
- validation errors
- not found errors
- authorization errors
- payment errors
- inventory errors
- integration errors
- unexpected server errors

### Error responsibilities
- produce clear user-facing messages where appropriate
- log internal diagnostics
- avoid leaking sensitive details
- allow recovery where possible

### Rule
Backend errors should be useful without exposing internal implementation details.

---

## 6-C.22 Integration architecture

### Integration principle
External services should be wrapped behind consistent backend interfaces.

### Core integrations
- Razorpay
- shipping / logistics provider
- email provider
- storage provider
- analytics event emission
- monitoring / error reporting

### Integration responsibilities
- isolate provider-specific code
- validate and normalize incoming data
- handle retries or duplicates safely
- keep provider changes localized

### Rule
The rest of the codebase should not need to know the provider’s quirks directly.

---

## 6-C.23 Webhook architecture

### Webhook principle
Webhooks should be treated as untrusted external input until verified.

### Webhook responsibilities
- signature verification
- payload validation
- idempotency handling
- event normalization
- safe state updates

### Webhook rule
Never assume a webhook is valid just because it arrived.

### Common webhook use cases
- payment confirmation
- shipment updates
- email events
- future membership events

---

## 6-C.24 Notifications architecture

### Notification principle
Notifications should be timely, helpful, and tied to meaningful events.

### Notification types
- order confirmation
- payment success/failure
- shipping updates
- account activity
- membership updates
- future care reminders

### Architecture note
Notification generation should usually happen from domain events or service outcomes, not directly from the UI.

### Rule
Notifications should feel supportive, not spammy.

---

## 6-C.25 Caching and revalidation backend support

### Caching principle
Backend logic should support safe caching and invalidation.

### Cacheable data
- product pages
- collection pages
- brand pages
- public help content
- some search results where appropriate

### Revalidation responsibilities
When product data changes, the backend should support:
- cache invalidation,
- tag-based revalidation,
- or equivalent strategies.

### Caching rule
Do not cache sensitive or rapidly changing data without a clear reason.

---

## 6-C.26 Logging and observability

### Observability principle
The backend should be easy to debug in production.

### What to log
- unexpected errors
- payment failures
- webhook failures
- order creation issues
- inventory conflicts
- validation anomalies
- suspicious authorization failures

### Logging rule
Logs should be structured, useful, and avoid sensitive data.

### Monitoring targets
- failed orders
- failed payments
- slow database queries
- integration errors
- excessive authorization failures

---

## 6-C.27 Security architecture

### Security principle
The backend is the trust boundary.

### Security goals
- protect secrets
- protect order data
- protect user identity
- protect admin operations
- protect payments
- protect webhooks

### Security controls
- server-side authorization
- environment variable safety
- webhook verification
- input validation
- rate limiting where needed
- secure cookies/session handling
- least privilege access

### Security rule
Never treat the client as trustworthy.

---

## 6-C.28 Performance architecture

### Performance principle
Backend performance should support fast UX and stable operations.

### Performance responsibilities
- avoid unnecessary database round-trips
- prevent N+1 query patterns where possible
- paginate large lists
- keep payloads relevant
- use efficient queries
- avoid expensive work on every request if caching is appropriate

### Performance rule
Choose the simplest query or structure that remains efficient and maintainable.

---

## 6-C.29 Testing strategy

### Backend testing priorities
- business rules
- validation
- authorization
- checkout
- payment verification
- order creation
- inventory behavior
- webhook handling
- membership rules

### Test types
- unit tests for business logic
- integration tests for data and service flows
- contract tests for provider boundaries where useful
- end-to-end tests for critical user journeys

### Testing rule
Test the revenue-critical and trust-critical paths first.

---

## 6-C.30 AI-friendly backend rules

### AI should
- keep service boundaries clear,
- use shared validation schemas,
- preserve existing architecture,
- reuse domain logic,
- and avoid duplicating business rules.

### AI should not
- put business logic inside random route files,
- create unnecessary abstractions,
- mix presentation with backend rules,
- or bypass service boundaries casually.

### AI rule
If AI writes backend code, a human should be able to identify where the business rules live immediately.

---

## 6-C.31 File organization guidance

### Recommended backend organization
- domain modules
- services
- data access
- validation
- integrations
- types
- utilities
- tests

### Organization rule
A file should have one obvious purpose.

### Code size rule
Avoid oversized files that combine too many concerns.

---

## 6-C.32 Current, evolution, and rationale

### Current (MVP)
- server-first modular monolith
- clear service boundaries
- strong validation
- explicit authorization
- Razorpay integration
- transactional email support
- structured logging

### Evolution
- more sophisticated background jobs
- richer membership logic
- more advanced shipment integrations
- stronger analytics pipelines
- possible service extraction if needed

### Decision rationale
This backend strategy supports the business while keeping the system understandable and safe.

---

## 6-C.33 Backend engineering summary

The Arclane backend should behave like a disciplined business engine.

It must protect trust, enforce rules, and coordinate the systems that make the customer experience reliable.

---

## 6-C.34 Closing statement

The backend is where the product becomes real.

This volume ensures that Arclane’s business logic is safe, clear, maintainable, and ready to grow.
