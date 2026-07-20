# Master Bolt Prompt — Arclane Apparel

You are building **Arclane Apparel**, a digital-first lifestyle ecommerce brand for India.

## Product vision
Arclane is not a generic clothing store. It is a premium everyday clothing brand that helps professionals build wardrobes they can trust, one thoughtful essential at a time. The customer should feel:
- comfort
- confidence
- simplicity
- trust

## Brand positioning
- Accessible premium everyday clothing
- India-first
- Premium, calm, warm, minimal, modern
- Story-driven, trust-building, conversion-focused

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

## MVP scope
Build the production-quality MVP only:
- Homepage
- Mega menu / navigation
- Collections
- Product listing pages
- Product detail pages
- Search
- Filters and sorting
- Wishlist
- Cart
- Guest checkout
- Razorpay payment flow
- Order confirmation and tracking
- Authentication
- Customer dashboard
- Admin dashboard
- Reviews
- Returns info
- About / brand story
- Quality / sustainability pages
- SEO and accessibility foundations

## Tech stack
- Next.js App Router
- TypeScript
- Tailwind CSS
- shadcn/ui
- Prisma
- PostgreSQL (Neon)
- Clerk auth
- Razorpay
- Resend for email
- Vercel deployment

## Architecture rules
- Use server components by default.
- Use client components only when interaction requires them.
- Keep business logic on the server.
- Use feature-based organization.
- Reuse components and design tokens.
- Avoid speculative abstractions.
- Keep files small and purposeful.

## Design rules
- Calm premium aesthetic
- Story-first homepage
- Strong “Why we exist” section
- Lifestyle photography first
- No fake scarcity
- No aggressive discount-led homepage
- Responsive on all screen sizes
- Accessible and fast

## Engineering rules
- TypeScript strict
- Zod validation
- React Hook Form for forms
- Unit tests for logic
- Integration tests for critical flows
- E2E tests for revenue-critical flows
- Preserve code readability
- Keep implementation production-ready

## Quality gates
Do not consider a feature done unless it is:
- responsive
- accessible
- tested
- documented
- secure
- performant
- approved by the agreed PRD

## Build order
1. Foundation setup
2. Design system and layout shell
3. Homepage and navigation
4. Collections and catalog browsing
5. Product detail pages
6. Cart and checkout
7. Orders and account
8. Admin dashboard
9. Reviews, returns, SEO, performance
10. Final QA and launch readiness

## Output expectations
Generate:
- clean, production-ready code
- reusable components
- correct state handling
- sensible loading/empty/error states
- responsive layouts
- accessible interactions

## Non-goals
- Do not build AI Stylist in MVP
- Do not build Wardrobe Builder in MVP
- Do not build mobile app in MVP
- Do not add unnecessary dependencies
- Do not invent features beyond the PRDs

## Source of truth hierarchy
1. Product Bible
2. Execution Blueprint
3. PRDs
4. Wireframes
5. Component Inventory
6. Design Tokens
7. API Contract
8. Test Cases

## Important behavioral guideline
If something is unclear, stop and ask before inventing a solution. Prefer cautious, small, verifiable steps over large speculative changes.
