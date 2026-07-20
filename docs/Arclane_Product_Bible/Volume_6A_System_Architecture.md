# Arclane Product Bible — Volume VI-A
# System Architecture

## 6-A.1 Purpose of this volume

This volume defines the high-level system architecture for Arclane Apparel.

If Volume 0 defines the founding philosophy, Volume I defines product strategy, Volume II defines brand strategy, Volume III defines customer experience, Volume IV defines the design language, Volume V defines information architecture, and Volume V.5 defines the architecture decisions, then Volume VI-A defines how the entire system is organized at a structural level.

This document answers:
- What is the overall system shape?
- What are the major technical domains?
- How do frontend, backend, database, and external services fit together?
- What should be a first-class module?
- What should remain isolated?
- How should requests flow through the system?
- How do we keep the architecture simple, scalable, and AI-friendly?
- What boundaries should never be blurred?

The goal is to define a system that is:
- production-ready,
- easy to understand,
- easy to maintain,
- fast to deploy,
- and easy for Bolt.new or other AI agents to work with safely.

---

## 6-A.2 System architecture philosophy

### Core principle
The architecture should be simple enough to move quickly, but structured enough to scale responsibly.

### Architecture goals
- support a real ecommerce business,
- keep the codebase understandable,
- avoid premature complexity,
- enable strong UX and performance,
- and preserve future flexibility.

### Architecture priorities
1. Product clarity
2. Maintainability
3. Performance
4. Security
5. Scalability
6. AI friendliness
7. Cost efficiency

### What the architecture should do
The system should:
- clearly separate business domains,
- keep data flow predictable,
- minimize duplicated logic,
- support reusable components and services,
- and make future evolution safe.

### What the architecture should not do
- overuse microservices,
- create unnecessary abstraction layers,
- split the system before it needs to be split,
- or obscure business logic behind technical complexity.

---

## 6-A.3 High-level system shape

### Recommended shape
Arclane should begin as a **modular monolith**.

This means:
- one main web application,
- one primary backend boundary,
- one relational database,
- and clear domain modules inside the app.

### Why modular monolith
A modular monolith is the best fit for:
- MVP speed,
- lower operational overhead,
- AI-assisted development,
- and maintainability.

### Major system layers
The system should be organized into these layers:
1. Presentation layer
2. Application / orchestration layer
3. Domain / business logic layer
4. Data access layer
5. Infrastructure / integration layer

### Layer principle
Each layer should know as little as possible about the others.

---

## 6-A.4 Domain-oriented architecture

Arclane should be organized by business capability rather than by purely technical type.

### Main domain modules
- Authentication
- Catalog
- Collections
- Search
- Cart
- Checkout
- Orders
- Reviews
- Wishlist
- Wardrobe Builder
- Arclane Circle
- Customer Account
- Admin
- Support
- Marketing Content
- Shipping / Fulfillment
- Notifications
- Analytics

### Why domain-oriented
This makes the system easier to:
- understand,
- navigate,
- test,
- and extend.

### Module ownership principle
Each module should own:
- its UI pieces,
- its business rules,
- its validation,
- and the data operations it directly needs.

### Rule
Do not centralize everything into a giant utility folder or a generic services dump.

---

## 6-A.5 System context

### External actors
- Customers
- Guests
- Staff / Admin users
- Payment provider
- Authentication provider
- Email provider
- Storage provider
- Shipping / logistics provider
- Analytics provider
- Error monitoring provider

### Internal actors
- Web app
- Server actions / backend logic
- Database
- Media storage
- Background processing
- Logging / monitoring

### Context principle
The app should clearly distinguish between:
- internal business logic,
- and external integrations.

---

## 6-A.6 Request lifecycle

A typical user request should follow a clear path.

### Example request lifecycle
1. User visits a page.
2. Next.js resolves route and layout.
3. Server-side data is fetched if needed.
4. Domain logic determines what data to show.
5. UI renders the experience.
6. Client interaction is used only where needed.
7. Subsequent user action may trigger a server action or route handler.
8. Database is updated through a controlled data access path.
9. Response is returned.
10. UI updates or navigates accordingly.

### Request lifecycle rule
The request path should be predictable and easy to reason about.

### Important principle
The architecture should avoid making the browser responsible for business-critical logic whenever possible.

---

## 6-A.7 Frontend architecture overview

### Frontend purpose
The frontend is the primary customer experience layer.

It should:
- tell the brand story,
- support browsing,
- support product decisions,
- support checkout,
- and feel premium and responsive.

### Frontend structural shape
- App Router routes
- shared layouts
- reusable UI components
- feature-specific UI modules
- server-rendered pages
- client-only islands for interactive components

### Frontend principles
- server-first by default
- client-only where interaction is required
- component reuse wherever possible
- visual consistency through design tokens
- responsive by default
- accessible by default

### Frontend rule
Do not make everything a client component.

---

## 6-A.8 Backend architecture overview

### Backend purpose
The backend should:
- protect business rules,
- validate inputs,
- handle data changes,
- manage authorization,
- and coordinate with external services.

### Backend structural shape
- Server Actions for most write operations where appropriate
- Route Handlers for API-style operations and webhooks
- service layer for business logic
- repository or data access layer where appropriate
- shared validation schemas

### Backend principles
- business rules live on the server,
- validation happens before writes,
- authorization is explicit,
- integrations are encapsulated,
- and responses are shaped for the caller’s needs.

### Backend rule
Do not spread critical business rules across random components.

---

## 6-A.9 Database architecture overview

### Database purpose
The database should store the product truth for:
- users,
- products,
- variants,
- orders,
- payments,
- reviews,
- addresses,
- wishlist data,
- and membership / future AI data.

### Database principles
- relational modeling where it matters,
- normalized where useful,
- denormalized only with intention,
- indexed for search and lookup efficiency,
- and protected by constraints.

### Database rule
Do not model the database around the UI.
Model it around the business.

---

## 6-A.10 Infrastructure architecture overview

### Infrastructure purpose
Infrastructure should support:
- deployment,
- media delivery,
- secure auth,
- email delivery,
- monitoring,
- and performance.

### Infrastructure targets
- Vercel for deployment
- object storage for media
- transactional email provider
- analytics provider
- error monitoring provider
- shipping provider integration

### Infrastructure principle
Infrastructure should stay as simple as possible while still being production-grade.

---

## 6-A.11 Core architectural boundaries

### Boundary 1 — Presentation vs business logic
UI should not contain business rules that belong on the server.

### Boundary 2 — Business logic vs data access
Business logic should not directly become tangled with raw database operations unless the abstraction is trivial and safe.

### Boundary 3 — Internal logic vs external integrations
External providers should be wrapped in integration adapters or service modules.

### Boundary 4 — Public customer experience vs admin experience
Customer-facing and staff-facing flows should be clearly separated.

### Boundary 5 — MVP vs future features
Future systems should not pollute MVP architecture unless they are required for the launch scope.

---

## 6-A.12 Major domains and how they connect

### Authentication
Auth connects to:
- customer accounts,
- admin access,
- wishlist persistence,
- order history,
- and future membership features.

### Catalog
Catalog connects to:
- collections,
- search,
- filters,
- product pages,
- wardrobe builder,
- and recommendations.

### Cart / Checkout
Cart and checkout connect to:
- products,
- variants,
- pricing,
- tax / shipping logic,
- payment provider,
- orders,
- and confirmation emails.

### Orders
Orders connect to:
- payments,
- shipments,
- support,
- account history,
- and notifications.

### Reviews
Reviews connect to:
- products,
- verified purchases,
- customer trust,
- and product page persuasion.

### Wishlist
Wishlist connects to:
- customers,
- products,
- sharing,
- and future wardrobe planning.

### Wardrobe Builder
Wardrobe Builder connects to:
- product taxonomy,
- collections,
- outfit logic,
- and future AI styling.

### Arclane Circle
Arclane Circle connects to:
- customer profiles,
- loyalty / membership,
- recommendations,
- and future experiential features.

---

## 6-A.13 Environment architecture

### Environments
The system should support at least:
- Development
- Preview / staging
- Production

### Environment principle
Each environment should be clearly separated and safe.

### Environment rules
- Development should be easy to run locally.
- Preview should mirror production closely.
- Production should use secure, hardened settings.
- Secrets must not be shared across environments unintentionally.

---

## 6-A.14 Configuration architecture

### Configuration principle
Configuration should be driven by environment variables and not hardcoded.

### Configuration categories
- authentication keys
- database connection
- payment settings
- email provider keys
- storage provider keys
- analytics keys
- monitoring keys
- feature flags
- environment mode

### Rule
Do not scatter config values across the codebase.

---

## 6-A.15 Feature architecture alignment

Each major product feature should map to a clear system area.

### Example mapping
- Home -> brand presentation + curated modules
- Product listing -> catalog + filters + search
- Product detail -> product data + reviews + trust blocks
- Cart -> session/state + price calculation
- Checkout -> payment + order creation
- Account -> auth + profile + history
- Admin -> permissions + management tools
- Help -> content + support flows
- Wardrobe Builder -> relationships between products and outfit logic

### Principle
A feature should have one clear home in the architecture.

---

## 6-A.16 Scalability assumptions

### Near-term scale
The MVP should expect:
- modest catalog size,
- modest traffic,
- and a manageable operational footprint.

### Future scale
The architecture should be able to grow into:
- larger catalog size,
- advanced personalization,
- richer membership features,
- and more complex operations.

### Scaling principle
Do not engineer for a scale you do not yet have.
Build with enough structure to scale without creating unnecessary complexity.

---

## 6-A.17 AI-friendly architecture principles

Because Bolt.new and other AI tools will be used heavily, the system must be easy to understand.

### AI-friendly rules
- keep features modular,
- keep files reasonably small,
- use explicit naming,
- avoid hidden coupling,
- separate concerns clearly,
- and document architectural decisions.

### AI risk
AI tools tend to produce fragile code when architecture is vague.

### Mitigation
The architecture should make the “right way” obvious.

---

## 6-A.18 Reliability principles

### Reliability goals
- predictable data updates
- safe checkout handling
- recoverable errors
- graceful loading states
- safe retries where appropriate

### Reliability rule
The user should never lose trust because the system behaved strangely during a critical task.

---

## 6-A.19 Security at architecture level

Security is part of the architecture, not an afterthought.

### Architecture security goals
- authenticated routes where needed
- authorization checks for staff actions
- safe data validation boundaries
- protected secrets
- controlled external integrations
- secure payment handling
- safe webhook handling

### Security rule
Sensitive actions should never rely purely on client trust.

---

## 6-A.20 Performance at architecture level

### Performance goals
The architecture should support:
- fast initial page load,
- efficient data fetching,
- optimized image delivery,
- and minimal unnecessary client-side work.

### Performance principles
- render on the server where possible,
- cache where safe,
- split code by feature,
- and only hydrate interactive parts.

### Performance rule
Do not build an architecture that forces the browser to do work the server can do better.

---

## 6-A.21 Observability at architecture level

### Observability goals
The system should be understandable in production.

### Signals to capture
- errors
- order failures
- payment issues
- slow queries
- checkout drop-off
- search performance
- route-level performance
- webhook failures

### Observability rule
If a failure can happen in production, the architecture should make it visible.

---

## 6-A.22 Evolution path

### Current (MVP)
- single Next.js application
- modular monolith
- PostgreSQL
- feature-based domains
- controlled integrations

### Evolution
- more specialized modules
- richer membership systems
- deeper search and recommendation layers
- possible background job expansion
- more robust operational tooling

### Long-term possibility
If Arclane becomes large enough, some modules may later be separated into independent services—but only when there is a real need.

---

## 6-A.23 Architecture decision alignment

This architecture supports the decisions recorded in Volume V.5:
- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- PostgreSQL
- Prisma
- Clerk
- Razorpay
- feature-based structure
- server-first data flow

This volume explains how those decisions work together.

---

## 6-A.24 System summary

Arclane should begin as a modular monolith with clear domain boundaries, server-first rendering, a relational database, strong external service isolation, and a feature-based code structure.

This gives the product:
- speed,
- clarity,
- maintainability,
- and room to grow.

---

## 6-A.25 Closing statement

Good architecture does not call attention to itself.

It quietly makes the product faster, safer, easier to maintain, and easier to grow.

This volume defines the structural foundation that lets Arclane behave like a real product, not just a website.
