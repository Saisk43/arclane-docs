# Arclane Product Bible — Volume V.5
# Architecture Decision Records (ADR)

## 5.5.1 Purpose of this volume

This volume records the major architecture decisions behind Arclane Apparel.

If Volume V defines how the product is organized, this volume defines **why the system is built the way it is**.

This document answers:
- Why did we choose this stack?
- Why did we reject other options?
- What tradeoffs were accepted?
- What decisions should remain stable?
- What future changes are possible without breaking the architecture?
- What principles should guide technical choices going forward?

This volume exists so that future developers, designers, product managers, and AI agents understand the reasoning behind the architecture rather than only the implementation.

---

## 5.5.2 ADR philosophy

### Core principle
Architecture should be deliberate, documented, and reversible where possible.

### ADR goals
- preserve decision history,
- reduce repeated debates,
- make future refactoring easier,
- and keep the system understandable.

### ADR rule
Every major technical decision should have:
- a decision,
- a reason,
- alternatives considered,
- tradeoffs,
- and future considerations.

---

## 5.5.3 Decision format

Each ADR should follow this format:

### Decision
What was chosen?

### Context
Why did the decision need to be made?

### Alternatives considered
What other options were evaluated?

### Reasoning
Why was the chosen option selected?

### Tradeoffs
What was gained and what was sacrificed?

### Consequences
What does this mean for implementation and maintenance?

### Future evolution
What might change later if the product scales or requirements evolve?

---

## 5.5.4 ADR-001 — Frontend framework

### Decision
Use **Next.js with the App Router** as the primary application framework.

### Context
Arclane needs a web platform that supports:
- SEO,
- fast rendering,
- route-based architecture,
- server-side data access,
- and production deployment on Vercel.

### Alternatives considered
- React SPA with Vite
- Remix
- Nuxt
- Separate frontend/backend architecture

### Reasoning
Next.js provides:
- strong SEO support,
- server rendering,
- React Server Components,
- Server Actions,
- route colocation,
- and an excellent deployment path with Vercel.

It is also AI-friendly and aligns with the project’s need for rapid, production-ready implementation.

### Tradeoffs
- Slightly more framework complexity than a basic SPA
- More conventions to learn
- Requires discipline around server/client boundaries

### Consequences
The app should be designed around server-first data flow and route-based feature organization.

### Future evolution
If the app ever requires a different frontend architecture, migration should only happen after a clear business reason exists.

---

## 5.5.5 ADR-002 — Language choice

### Decision
Use **TypeScript** across the codebase.

### Context
Arclane must be maintainable by both humans and AI agents.

### Alternatives considered
- JavaScript
- TypeScript

### Reasoning
TypeScript improves:
- type safety,
- maintainability,
- editor support,
- refactor confidence,
- and AI-generated code quality.

### Tradeoffs
- More upfront typing effort
- Slightly more verbose code

### Consequences
Types and shared contracts should be treated as first-class citizens.

### Future evolution
No change recommended unless a niche performance or tooling issue strongly justifies it.

---

## 5.5.6 ADR-003 — Styling system

### Decision
Use **Tailwind CSS** as the styling foundation.

### Context
Arclane needs a fast, consistent design implementation approach that works well with AI tooling.

### Alternatives considered
- CSS Modules
- Styled Components
- Emotion
- SCSS
- Utility CSS frameworks

### Reasoning
Tailwind supports:
- rapid iteration,
- design token consistency,
- responsive design,
- and predictable styling patterns.

### Tradeoffs
- Can become noisy without component discipline
- Requires good design-token governance

### Consequences
Design tokens and reusable components must be used consistently.

### Future evolution
Tailwind remains appropriate unless a very different design tooling strategy becomes necessary.

---

## 5.5.7 ADR-004 — Component foundation

### Decision
Use **shadcn/ui** as the base component system, customized with Arclane design tokens.

### Context
Arclane needs a strong starting point for accessible, polished components without building everything from scratch.

### Alternatives considered
- Material UI
- Chakra UI
- Mantine
- Ant Design
- Fully custom components only

### Reasoning
shadcn/ui offers:
- flexible composition,
- accessibility-friendly primitives,
- strong developer ergonomics,
- and easy brand customization.

It is a better fit for a premium custom brand than heavier opinionated libraries.

### Tradeoffs
- Requires careful styling discipline
- More ownership than a plug-and-play component library

### Consequences
The final UI must feel like Arclane, not like generic shadcn defaults.

### Future evolution
A custom internal component library may emerge over time, but shadcn/ui is the right MVP foundation.

---

## 5.5.8 ADR-005 — Animation system

### Decision
Use **Framer Motion** for meaningful animations and transitions.

### Context
Arclane needs subtle, premium motion without excessive complexity.

### Alternatives considered
- CSS animations only
- GSAP
- No animation framework

### Reasoning
Framer Motion is:
- expressive,
- React-friendly,
- and suitable for subtle premium interactions.

### Tradeoffs
- Additional dependency
- Potential for overuse if not governed

### Consequences
Motion must stay intentional, minimal, and performance-aware.

### Future evolution
If motion needs increase substantially, the system can expand—but only if justified by user value.

---

## 5.5.9 ADR-006 — UI icons

### Decision
Use **Lucide React** for icons.

### Context
Arclane needs a consistent, lightweight, modern icon set.

### Alternatives considered
- Heroicons
- Font Awesome
- Custom SVG set
- Other icon libraries

### Reasoning
Lucide is:
- clean,
- consistent,
- lightweight,
- and easy to integrate.

### Tradeoffs
- Icon customization is somewhat limited compared with fully custom SVGs

### Consequences
The product should use icons only when they improve clarity.

### Future evolution
A custom icon set may be introduced for brand moments later.

---

## 5.5.10 ADR-007 — Backend architecture

### Decision
Use **Next.js server-side capabilities** rather than building a separate backend service for MVP.

### Context
The product needs to move quickly while staying maintainable.

### Alternatives considered
- Separate Node.js API
- Express
- NestJS
- Django backend
- Microservices

### Reasoning
A single Next.js application with Server Actions and Route Handlers keeps:
- development simple,
- deployment easy,
- latency low,
- and AI implementation more predictable.

### Tradeoffs
- Less separation between frontend and backend concerns
- Might require later refactoring if the system grows significantly

### Consequences
Business logic, validation, and data access should be structured clearly inside the Next.js app.

### Future evolution
A dedicated backend may be introduced later if operational complexity grows enough to justify it.

---

## 5.5.11 ADR-008 — Database choice

### Decision
Use **PostgreSQL** as the primary database.

### Context
Arclane is an ecommerce system with relational data:
- users,
- products,
- variants,
- orders,
- payments,
- reviews,
- addresses,
- shipping,
- and membership data.

### Alternatives considered
- MongoDB
- MySQL
- SQLite
- Firestore

### Reasoning
PostgreSQL is well suited for:
- relational integrity,
- ecommerce schemas,
- flexible querying,
- and long-term maintainability.

### Tradeoffs
- Requires schema discipline
- More modeling effort than document storage for simple content

### Consequences
The data model should be normalized thoughtfully and indexed appropriately.

### Future evolution
PostgreSQL should remain the core data store unless a specific use case strongly suggests a complementary store.

---

## 5.5.12 ADR-009 — ORM choice

### Decision
Use **Prisma** as the ORM.

### Context
The team needs a type-safe, developer-friendly way to access PostgreSQL.

### Alternatives considered
- Raw SQL only
- Drizzle
- Sequelize
- TypeORM
- Knex

### Reasoning
Prisma supports:
- strong TypeScript integration,
- schema clarity,
- migrations,
- and good AI/code generation compatibility.

### Tradeoffs
- Prisma abstraction adds a layer between application and database
- Some advanced SQL patterns may need raw queries

### Consequences
Prisma schemas should reflect business entities clearly and remain well structured.

### Future evolution
Raw SQL may be introduced selectively for performance-sensitive queries.

---

## 5.5.13 ADR-010 — Authentication

### Decision
Use **Clerk** for MVP authentication.

### Context
Arclane needs fast implementation of:
- email login,
- Google login,
- and possibly phone login.

### Alternatives considered
- Custom auth
- Better Auth
- Auth.js
- Firebase Auth

### Reasoning
Clerk reduces time-to-market and handles common auth concerns efficiently.

### Tradeoffs
- Vendor dependency
- Some long-term control is outsourced

### Consequences
Auth flows should be designed so they can later be abstracted if needed.

### Future evolution
If vendor independence becomes important, the auth layer should be abstracted before migration.

---

## 5.5.14 ADR-011 — Payments

### Decision
Use **Razorpay** for payments.

### Context
Arclane is India-first, and payment behavior should match that market.

### Alternatives considered
- Stripe only
- Custom payment integration
- Other regional gateways

### Reasoning
Razorpay is aligned with Indian payment expectations and supports the target market effectively.

### Tradeoffs
- Regional vendor dependence
- Additional gateway-specific logic

### Consequences
Payment handling should be encapsulated behind a service boundary.

### Future evolution
A second gateway can be added later if expansion requires it.

---

## 5.5.15 ADR-012 — Emails

### Decision
Use a transactional email provider such as **Resend** or similar.

### Context
Arclane needs transactional emails for:
- order confirmation,
- shipping updates,
- account-related notifications,
- and future membership communication.

### Alternatives considered
- SMTP directly
- Hand-rolled email infrastructure
- Other email APIs

### Reasoning
A transactional provider is simpler, more reliable, and easier to monitor.

### Tradeoffs
- External provider dependency

### Consequences
Email templates should be designed as branded, reusable assets.

### Future evolution
More advanced lifecycle/email automation can be layered later.

---

## 5.5.16 ADR-013 — Image storage

### Decision
Use object storage for images rather than storing media in the database.

### Context
Arclane is heavily visual and product imagery will be a major part of the experience.

### Alternatives considered
- Database storage
- Local filesystem only
- Object storage

### Reasoning
Object storage supports:
- scalability,
- performance,
- CDN delivery,
- and easier media management.

### Tradeoffs
- Slightly more operational setup than storing files locally

### Consequences
Product image handling should be abstracted into a media service.

### Future evolution
Cloud storage providers can be changed later behind a consistent interface.

---

## 5.5.17 ADR-014 — Search

### Decision
Use **PostgreSQL full-text search** for MVP.

### Context
The MVP catalog is not expected to be huge enough to require an external search engine.

### Alternatives considered
- Algolia
- Elasticsearch
- Meilisearch
- Custom search service

### Reasoning
PostgreSQL search is sufficient initially and avoids unnecessary complexity and cost.

### Tradeoffs
- Less advanced search relevance than dedicated search systems
- Fewer merchandising/search analytics features

### Consequences
The search architecture should be modular so it can evolve later.

### Future evolution
If catalog size or search sophistication increases, a dedicated search engine may be introduced.

---

## 5.5.18 ADR-015 — State management

### Decision
Avoid Redux for MVP.

### Context
Arclane needs a maintainable and low-complexity state strategy.

### Alternatives considered
- Redux
- Zustand
- Jotai
- Context only
- Server state with minimal client state

### Reasoning
Most state can be handled with:
- Server Components,
- local React state,
- and scoped client-side state.

### Tradeoffs
- Complex cross-page client state may require additional solutions later

### Consequences
Client state should be minimized and justified.

### Future evolution
If a specific state complexity emerges, a lightweight state library may be introduced later.

---

## 5.5.19 ADR-016 — Testing strategy

### Decision
Use a layered testing strategy:
- unit tests,
- component tests,
- and end-to-end tests.

### Context
Arclane needs protection for important business-critical flows.

### Alternatives considered
- Only unit tests
- Only manual QA
- Full test coverage for everything

### Reasoning
A layered strategy is practical and effective:
- Unit tests protect business logic
- Component tests protect UI behavior
- E2E tests protect key journeys like checkout

### Tradeoffs
- More testing setup and maintenance

### Consequences
Critical user flows should receive priority.

### Future evolution
Coverage can increase over time as the product matures.

---

## 5.5.20 ADR-017 — Observability

### Decision
Use analytics and error monitoring from the beginning.

### Context
The team needs visibility into production behavior.

### Alternatives considered
- No monitoring until later
- Only web analytics
- Full observability stack immediately

### Reasoning
A baseline of analytics + error reporting is necessary for a production product.

### Tradeoffs
- Additional setup and cost

### Consequences
Instrumentation should be deliberate and privacy-aware.

### Future evolution
More advanced product analytics can be added later.

---

## 5.5.21 ADR-018 — Architecture style

### Decision
Use a feature-based, domain-oriented structure.

### Context
Arclane has distinct product domains:
- catalog,
- cart,
- checkout,
- orders,
- admin,
- and future membership / AI features.

### Alternatives considered
- Type-based folder structure
- Flat utility structure
- Page-only architecture

### Reasoning
Feature-based architecture improves:
- maintainability,
- ownership,
- reuse,
- and AI code generation quality.

### Tradeoffs
- Requires discipline in feature boundaries

### Consequences
Each feature should own its UI, logic, validation, and data access patterns where practical.

### Future evolution
As the system grows, each feature can become more modular without disrupting the whole app.

---

## 5.5.22 ADR-019 — Performance philosophy

### Decision
Optimize for fast initial load and efficient interaction, but do not overengineer premature performance solutions.

### Context
Arclane must feel fast and premium.

### Alternatives considered
- heavy client-side rendering
- overly aggressive optimization
- premature caching or infra complexity

### Reasoning
The product should be fast by design:
- server-first rendering,
- optimized assets,
- and limited client-side complexity.

### Tradeoffs
- Requires architecture discipline
- Some advanced optimizations may be deferred

### Consequences
Performance budgets should be defined and reviewed regularly.

### Future evolution
Additional caching, edge strategies, or search optimization can be introduced as needed.

---

## 5.5.23 ADR-020 — AI-friendly implementation

### Decision
Design the architecture to be understandable and usable by AI coding agents.

### Context
Bolt.new is a core implementation tool, so the codebase must remain AI-friendly.

### Alternatives considered
- Highly abstracted enterprise architecture
- Loose ad hoc structure
- AI-assisted but undocumented implementation

### Reasoning
AI tools work best when:
- features are modular,
- responsibilities are clear,
- file sizes are reasonable,
- and decisions are documented.

### Tradeoffs
- Requires stronger upfront documentation
- More discipline around consistency

### Consequences
Documentation, naming, and modularity are not optional.

### Future evolution
As the project matures, the AI rules may become more detailed, not less.

---

## 5.5.24 Decision log summary

### Stable decisions
These should remain stable unless a strong reason emerges:
- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- Framer Motion
- PostgreSQL
- Prisma
- Clerk for MVP auth
- Razorpay
- Feature-based architecture
- PostgreSQL full-text search for MVP
- Server-first implementation approach

### Flexible decisions
These may change later:
- email provider
- storage provider
- auth provider (if abstraction is clean)
- monitoring stack expansion
- search engine upgrade
- membership implementation details

---

## 5.5.25 ADR maintenance rule

Every major technical change should be added to this record.

This includes:
- new libraries,
- architectural pivots,
- authentication changes,
- payment changes,
- data model changes,
- or deployment changes.

If the decision matters enough to affect implementation or maintenance, it should be documented here.

---

## 5.5.26 Current, evolution, and rationale

### Current (MVP)
- Production-friendly monolithic Next.js app
- TypeScript everywhere
- PostgreSQL + Prisma
- Clerk auth
- Razorpay payments
- Feature-based structure
- Minimal unnecessary complexity

### Evolution
- More modular services if needed
- More advanced search if needed
- More robust observability
- More sophisticated membership and AI systems

### Decision rationale
This keeps the product fast to build, easy to understand, and stable enough to support real business growth.

---

## 5.5.27 Closing statement

Architecture decisions should not live in people’s heads.

They should live in the Product Bible.

This volume protects the system from confusion, drift, and unnecessary complexity.
