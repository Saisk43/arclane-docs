# AI_CONTEXT.md — Arclane Apparel
## Single Source of Truth for Bolt.new

**Version:** 1.0  
**Purpose:** Provide a compact but complete working context for Bolt.new and other AI coding assistants.

---

# 1. How to use this file

Read this file first in every AI session.

This file is the operational summary of the Arclane documentation system. It is designed to be the single starting point for Bolt.new.

Use detailed documents only when working on the relevant phase or feature:
- Product Bible volumes
- Execution Blueprint
- PRD Pack
- Wireframe Pack
- Component Inventory
- Design Tokens & Visual System Spec
- Delivery Pack
- Bolt Execution Sequence
- AI Engineering Playbook

Rule:
Do not invent product strategy, scope, architecture, or UI patterns that conflict with this file. If anything is unclear, stop and ask.

---

# 2. Project identity

## Product name
Arclane Apparel

## Company context
Arclane is a digital-first lifestyle brand and ecommerce business focused on premium everyday clothing for India.

## Brand position
Arclane is not a generic clothing store. It is a brand that helps professionals build wardrobes they can trust, one thoughtful essential at a time.

## Core product promise
The customer should feel:
- comfort
- confidence
- simplicity
- trust

## One-line product statement
Arclane helps professionals build intentional wardrobes with premium everyday essentials that feel comfortable, timeless, and dependable.

## What the brand should be famous for
Comfort

## What the brand should never do
- fake scarcity
- misleading discounts
- noisy design
- trend-first positioning
- speculative features outside the approved roadmap

---

# 3. Target customer

## Core audience
- Age 25–38
- Urban professionals
- Hybrid workers
- Young managers
- Founders
- Consultants
- Software engineers
- Designers
- Architects
- People who value quality over quantity

## Customer mindset
- Wants fewer but better wardrobe choices
- Wants clothes that work for office, casual, and travel use cases
- Values comfort and dependable fit
- Wants premium feel without luxury-only pricing
- Wants a brand they can return to repeatedly

## Key emotional outcome
“These clothes look like they’re made for me.”

---

# 4. Business goals

## Primary business goal
Build a real, repeatable commerce brand with strong customer trust and returning customers.

## Ranked business priorities
1. Returning customers
2. Sales
3. Brand awareness
4. SEO
5. Social media
6. Community
7. Newsletter growth

## Success metrics
- Repeat purchase rate
- Customer Lifetime Value
- Net Promoter Score (NPS)
- Conversion rate
- Add-to-cart rate
- Checkout completion
- Search success rate
- Return rate
- Membership adoption (future)
- Organic traffic growth

---

# 5. MVP scope

## Must-have customer features
- Homepage
- Men and Women entry points
- Collections
- Product listing pages
- Product detail pages
- Search
- Filters and sorting
- Wishlist
- Cart
- Guest checkout
- Razorpay payment flow
- Order confirmation
- Order tracking
- Reviews
- Shipping and returns information
- About / brand story pages
- Sustainability / quality pages
- Responsive design

## Must-have account features
- Email login
- Google login
- Optional phone login if feasible
- Profile
- Saved addresses
- Order history
- Wishlist persistence

## Must-have operations features
- Admin dashboard
- Product management
- Order management
- Inventory visibility
- Review moderation
- Basic customer management

## Post-MVP / future features
- Wardrobe Builder
- Arclane Circle
- AI Stylist
- Personalized recommendations
- Gift cards
- Bundle intelligence
- Seasonal personalization
- Mobile app
- Advanced analytics
- Referral program
- Loyalty automation

---

# 6. Tech stack decisions

## Frontend
- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui

## Forms and validation
- React Hook Form
- Zod

## Data and backend
- Prisma ORM
- PostgreSQL (Neon)

## Authentication
- Clerk
- Email login
- Google login
- Phone login if later needed

## Payments
- Razorpay

## Email
- Resend

## Deployment
- Vercel

## Storage
- Use a managed object storage solution where needed for product and lifestyle media

## Why this stack
- Fast to build
- Production-friendly
- AI-friendly
- Scales cleanly for a small team
- Works well with Next.js App Router and server-first patterns

---

# 7. Architecture summary

## Architectural philosophy
- Server components by default
- Client components only when interaction requires them
- Business logic stays on the server
- Keep implementation feature-based
- Reuse components wherever possible
- Keep abstractions small and purposeful
- Avoid speculative architecture

## High-level app structure
- App shell
- Public storefront
- Account area
- Admin area
- Shared design system
- Shared utility/service layer
- Database layer
- Integration layer for auth, payments, email, and storage

## Data modeling principles
- Preserve real business relationships
- Use stable identifiers
- Keep inventory, orders, and product variants distinct
- Support product history and order history
- Do not optimize schema for convenience at the expense of business truth

## Security principles
- Never trust client-submitted pricing or payment success
- Enforce authorization on the server
- Verify payment webhooks
- Protect admin routes
- Keep secrets in environment variables only

## Performance principles
- Minimize JavaScript
- Optimize images
- Use server rendering where possible
- Keep catalog and PDP pages fast
- Respect Core Web Vitals

---

# 8. Product philosophy

## Brand and product principles
- Comfort
- Simplicity
- Quality
- Sustainability
- Accessible premium positioning
- Everyday usefulness
- Trust over hype
- Long-term relationship over short-term conversion tricks

## Founder promises
- We will never use fake scarcity
- Every product must solve a real need and earn its place in the wardrobe
- Do not train customers to wait for discounts
- Do not put offers above product truth
- Do not add features that do not serve the product mission

## Positioning language that should guide the product
- Affordable premium everyday clothing
- Accessible premium
- Premium everyday essentials
- Built for everyday confidence
- Quality that earns its place in your wardrobe

---

# 9. Design direction

## Design personality
- Rich
- Professional
- Everyday
- Calm
- Neutral

## Design inspirations
- Airbnb
- Outdoorsy
- Patagonia
- Nike
- Uniqlo
- Everlane
- Lululemon

## Visual style
- Calm premium aesthetic
- Minimal but not empty
- Strong hierarchy
- Editorial storytelling
- Lifestyle first photography
- Clean product presentation
- Quiet motion
- Strong trust cues

## Homepage philosophy
The homepage should tell a story:
- Hero
- Brand promise
- Featured collections
- Why we exist
- Built for professionals
- Best sellers
- How we design
- Customer stories
- Wardrobe philosophy
- Newsletter
- Footer

## Design rules
- No fake scarcity
- No aggressive discount-led hero
- No cluttered UI
- No random visual experiments
- No unnecessary gradients or noise
- Prefer consistency over novelty

## Motion rules
- Premium
- Subtle
- Functional
- Fast
- Apple-level polish only where it improves usability

---

# 10. Design system summary

## Core token themes
- Neutral surfaces
- Strong typographic hierarchy
- Soft radius
- Controlled shadows
- Minimal motion
- Mobile-first breakpoints
- Clear semantic colors

## Design token intent
The design tokens exist to make every component feel like the same brand across:
- homepage
- collections
- PDP
- checkout
- account
- admin
- policy pages

## Reusable component families
- Buttons
- Cards
- Navigation
- Filters
- Product cards
- Gallery
- Modals
- Drawers
- Form fields
- Badges
- Alerts
- Toasts
- Empty states
- Loading states
- Tables
- Admin controls

## Component rules
- Reuse before inventing
- Accessible by default
- Mobile-first behavior
- Clear states
- Consistent spacing and typography

---

# 11. Information architecture summary

## Primary top-level structure
- Home
- Men
- Women
- Collections
- Search
- Wishlist
- Cart
- Account
- About
- Sustainability / Quality
- Policies
- Admin

## User journey
Discover → Understand → Trust → Compare → Purchase → Receive → Wear → Return → Recommend → Buy again

## Product structure
- Category
- Collection
- Gender
- Size
- Color
- Material
- Fit
- Inventory status
- Reviews
- Shipping / returns
- SEO metadata

---

# 12. MVP execution order

## Phase 0 — Onboarding and understanding
Goal: make Bolt understand the product, rules, and process.

## Phase 1 — Foundation
- project setup
- design tokens
- reusable primitives
- Prisma
- Clerk
- base layout
- shared utilities

## Phase 2 — Public storefront
- homepage
- navigation
- collections
- PLP
- PDP

## Phase 3 — Commerce flow
- wishlist
- cart
- guest checkout
- Razorpay
- order confirmation
- order tracking

## Phase 4 — Accounts and admin
- authentication
- customer dashboard
- admin dashboard
- product CRUD
- order management

## Phase 5 — Quality and launch
- SEO
- accessibility
- performance
- monitoring
- analytics
- testing
- deployment readiness

---

# 13. Documentation hierarchy for Bolt

Use documents in this order:
1. AI_CONTEXT.md
2. AI Engineering Playbook
3. Product Bible Executive Summary / relevant volumes
4. Execution Blueprint
5. PRD for the feature being built
6. Wireframe section for that feature
7. Component Inventory
8. Design Tokens & Visual System Spec
9. Delivery Pack
10. Test Cases / Launch Checklist when relevant

---

# 14. How Bolt should behave

## Bolt should
- ask clarifying questions when needed
- implement only the requested scope
- follow the PRD exactly
- use reusable components
- keep code readable and production-ready
- preserve existing architecture
- return a summary of files changed, assumptions, and next step

## Bolt should not
- invent features
- redesign approved layouts
- add speculative dependencies
- silently change architecture
- ignore accessibility
- ignore performance
- ignore security
- continue past the requested scope

---

# 15. Prompting protocol for Bolt

## Prompt template
Use this pattern for each task:
- Context
- Objective
- Documents to follow
- Scope
- Non-goals
- Acceptance criteria
- Output format
- Review requirement

## Example
Build only PRD-001 Homepage Experience.
Follow AI_CONTEXT.md, the Product Bible, the Execution Blueprint, the PRD, the Wireframe Pack, the Component Inventory, and the Design Tokens.
Do not add features outside scope.
Return the files changed, assumptions, and risks.

---

# 16. Quality gates

A feature is not done unless it is:
- responsive
- accessible
- tested
- documented
- secure
- performant
- aligned with the PRD
- aligned with the design system

## Definition of Done
A task is done only if:
- it matches the PRD
- it matches the design system
- it passes checks
- it is reviewable
- it is safe to ship or stage

---

# 17. Open constraints and decisions

## Final MVP decisions
- India-first launch
- single warehouse
- Razorpay payments
- guest checkout
- verified reviews
- shareable wishlist
- free shipping above ₹799
- 15-day return window
- 80 curated products
- production-quality UI

## Explicit non-goals for MVP
- mobile app
- AI Stylist
- Wardrobe Builder
- complex referral engine
- multi-warehouse ops
- international shipping
- overbuilt CMS

---

# 18. Preferred file and folder strategy

If possible, keep documentation and implementation separated conceptually:
- /docs for all planning material
- /app for routes
- /components for shared UI
- /features for feature modules
- /lib for utilities
- /services for integrations
- /db for schema and data
- /tests for automated tests

---

# 19. Use with Bolt

For best results:
- start with one role prompt at a time
- then one feature at a time
- never send all documents together unless the task is explicitly to summarize or cross-check them
- review every major change before moving forward

---

# 20. Final summary

Arclane is a premium everyday clothing brand built for professionals who value comfort, quality, simplicity, and trust.

The product should feel like it was made for the customer.
The engineering should be production-ready.
The design should feel calm and premium.
The workflow should be disciplined and review-driven.

This file is the starting point for all Bolt sessions.

If something conflicts with this file, pause and ask.
