# Arclane Product Bible — Volume VI-B
# Frontend Engineering Handbook

## 6-B.1 Purpose of this volume

This volume defines how the Arclane frontend should be built, structured, rendered, and maintained.

If Volume VI-A defined the overall system architecture, this volume translates that system into the frontend engineering rules that shape the customer experience.

This document answers:
- How should the frontend be organized?
- What belongs in Server Components versus Client Components?
- How should pages, layouts, and routes be structured?
- How should reusable UI be built?
- How should forms, loading states, and errors behave?
- How should the frontend stay fast, accessible, and maintainable?
- How should AI tools such as Bolt.new build the frontend safely?
- What should never be overcomplicated?

The goal is a frontend that is:
- premium,
- fast,
- accessible,
- responsive,
- modular,
- and easy for both humans and AI agents to work with.

---

## 6-B.2 Frontend philosophy

### Core principle
The frontend should make the brand feel calm, clear, and confident while minimizing friction for the customer.

### Frontend mission
The frontend exists to:
- tell the brand story,
- help users discover products,
- help them make confident decisions,
- support checkout and account flows,
- and create a premium experience that feels effortless.

### Frontend priorities
1. Clarity
2. Performance
3. Accessibility
4. Maintainability
5. Consistency
6. Reusability
7. Conversion support

### What the frontend should do
- Feel premium without feeling heavy
- Support mobile-first behavior
- Load quickly
- Be easy to scan
- Make product discovery simple
- Reduce decision fatigue
- Preserve the Arclane brand tone across all screens

### What the frontend should not do
- Become a pile of one-off screens
- Hide business logic in UI components
- Overuse client-side rendering
- Add unnecessary animation
- Invent new visual patterns without a reason
- Break consistency between pages

---

## 6-B.3 Frontend architecture style

### Recommended style
Use a **server-first, feature-oriented frontend architecture**.

This means:
- pages and layouts are defined in Next.js App Router,
- reusable UI is shared where appropriate,
- feature-specific UI stays inside feature modules,
- client-side interactivity is used only where necessary.

### Why this works
It aligns with:
- performance,
- SEO,
- AI-friendly implementation,
- and cleaner maintainability.

### Architecture rule
Do not make the frontend a collection of unrelated components with no feature ownership.

### Architectural layers in the frontend
1. Route and layout layer
2. Feature UI layer
3. Shared component layer
4. Data/interaction layer
5. Presentation tokens and style rules

---

## 6-B.4 Next.js App Router structure

### Recommended route organization
The frontend should use the App Router with clear route groupings.

### Suggested route areas
- public marketing pages
- catalog pages
- product pages
- cart and checkout
- account pages
- help and support
- admin pages
- future membership and AI feature pages

### Route rule
Route structure should mirror customer intent and business capability.

### Layout hierarchy
Use nested layouts where needed to maintain:
- brand identity,
- navigation consistency,
- and page-specific structure.

### Examples of layout responsibility
- global branding and shell
- shop browsing layout
- checkout layout
- account layout
- admin layout

### Route principle
A route should feel like a purposeful experience, not just a URL.

---

## 6-B.5 Rendering strategy

### Core principle
Render on the server by default.

### Why
Server rendering helps:
- SEO,
- load performance,
- consistent data delivery,
- and reduced client-side complexity.

### Server Components usage
Use Server Components for:
- content-heavy pages
- product listing pages
- product detail pages
- collection pages
- most marketing pages
- account views where interactivity is limited

### Client Components usage
Use Client Components only for:
- forms,
- cart interactions,
- filters,
- drawers,
- modals,
- wishlist toggles,
- interactive selectors,
- and other local UI interactions.

### Rendering rule
Do not convert a page to client rendering just because one small interaction exists.

### Rendering strategy principles
- server-first by default
- client-only where interaction is necessary
- keep hydration limited
- use Suspense where useful
- avoid unnecessary rendering work in the browser

---

## 6-B.6 Component architecture

### Component philosophy
Components should be reusable, predictable, and small enough to understand quickly.

### Component ownership
Every component should belong to one of these categories:
- shared UI
- feature UI
- layout UI
- page-specific composition
- utility UI

### Component hierarchy
1. Atoms
2. Molecules
3. Organisms
4. Page sections
5. Route compositions

### Practical examples
- Atoms: button, badge, input, icon
- Molecules: search field, filter chip, product price block
- Organisms: header, footer, product grid, checkout form
- Page sections: hero section, trust section, story section
- Route compositions: homepage, product page, collection page

### Reusability rule
Create reusable components only when they genuinely reduce duplication and improve consistency.

### Component rule
Do not create abstractions for one-time use unless they reduce future complexity.

---

## 6-B.7 Shared UI foundations

### Shared UI purpose
Shared UI should carry the brand consistently across the application.

### Shared UI examples
- buttons
- form fields
- cards
- modals
- drawers
- toasts
- badges
- breadcrumbs
- tabs
- accordions
- pagination
- skeletons
- empty states
- error states

### Shared UI rule
Shared UI should be visually aligned with the design system and should not behave differently across features unless intentionally required.

---

## 6-B.8 Design token implementation

### Token-driven frontend
The frontend should consume design tokens rather than inventing values ad hoc.

### Token categories
- color tokens
- spacing tokens
- typography tokens
- radius tokens
- shadow tokens
- motion tokens
- container tokens
- z-index tokens

### Token principle
The frontend should express Arclane’s design language consistently through tokens and component usage.

### Frontend rule
Do not hardcode random spacing, font sizes, or colors inside page code if a token exists.

---

## 6-B.9 State management strategy

### Core principle
Use the simplest state mechanism that solves the problem.

### State categories
1. Server state
2. URL state
3. Local UI state
4. Form state
5. Shared client state

### Server state
Use server data for:
- products,
- collections,
- orders,
- reviews,
- user account data,
- and other persisted business data.

### URL state
Use URL state for:
- filters,
- sorting,
- search queries,
- pagination,
- and shareable browsing states.

### Local UI state
Use local state for:
- toggles,
- drawers,
- modals,
- hover-like behavior,
- and temporary UI actions.

### Shared client state
Use shared client state only when several components need the same temporary state.

### State rule
Do not reach for a global state store unless it solves a real problem.

### State anti-pattern
Avoid overusing Redux or other heavy state systems for MVP.

---

## 6-B.10 Forms and validation

### Form philosophy
Forms should feel easy, safe, and low-friction.

### Recommended tools
- React Hook Form
- Zod

### Form principles
- validate inputs clearly
- show helpful messages close to the field
- keep form steps short
- support autofill
- preserve user inputs on validation errors when possible

### Common forms
- sign in
- sign up
- address entry
- checkout
- contact support
- order tracking
- coupon entry

### Validation principle
Validation should happen both client-side for guidance and server-side for safety.

### Form UX rule
Forms should never feel punitive.

---

## 6-B.11 Responsive frontend strategy

### Mobile-first philosophy
Design and implement mobile behavior first, then expand upward.

### Breakpoint behavior
The frontend should support:
- mobile
- large mobile
- tablet
- laptop
- desktop
- ultra-wide

### Responsive principles
- touch targets must remain usable
- product grids should reflow naturally
- navigation should adapt gracefully
- typography should scale with hierarchy preserved
- drawers and filters should be mobile-friendly

### Responsive rule
Do not build a desktop experience and then squeeze it down.

### Mobile UX note
Mobile is likely a primary browsing and purchase context for this brand.

---

## 6-B.12 Accessibility strategy

### Accessibility goal
Target WCAG 2.2 AA as a practical standard.

### Required behaviors
- keyboard accessible interactions
- visible focus states
- semantic HTML
- proper headings
- clear labels
- sufficient contrast
- reduced-motion support
- accessible forms
- meaningful button text
- screen-reader-friendly structure

### Accessibility principle
Accessibility is not a separate feature.
It is part of a premium product.

### Accessibility rule
If a component is hard to use with a keyboard or screen reader, it is not finished.

---

## 6-B.13 Performance strategy

### Performance philosophy
The frontend should feel fast and lightweight.

### Performance goals
- fast initial load
- minimal client-side JavaScript
- optimized images
- limited hydration
- good Core Web Vitals
- efficient route transitions

### Performance tactics
- use Next.js image optimization
- load only necessary client components
- split code by route and feature
- prefer server-rendered data
- avoid unnecessary re-renders
- use lazy loading where appropriate

### Performance rule
Do not add frontend work the browser does not need to do.

### Performance perception
The site should feel fast even on average mobile networks.

---

## 6-B.14 Motion and interaction

### Motion philosophy
Motion should support clarity and premium feel, not entertainment.

### Motion goals
- guide attention
- show state changes
- add polish
- reduce abruptness

### Good motion use cases
- menu opening
- cart drawer
- modal transitions
- subtle hover feedback
- loading transitions

### Bad motion use cases
- over-animation
- distracting page movement
- heavy scroll theatrics
- motion that slows browsing

### Motion rule
If motion does not help the user understand or feel more confident, remove it.

### Reduced motion
Respect user preferences for reduced motion.

---

## 6-B.15 Navigation frontend behavior

### Header behavior
The header should be:
- sticky or persistently accessible,
- simple,
- and visually calm.

### Mega menu behavior
Mega menus should:
- reveal category structure clearly,
- support curated browsing,
- and keep the brand tidy rather than crowded.

### Mobile navigation behavior
Mobile navigation should:
- be easy to open and close,
- require little cognitive effort,
- and return the user to browsing quickly.

### Navigation rule
The user should always know how to navigate upward and sideways through the product structure.

---

## 6-B.16 Commerce-specific frontend patterns

### Product listing pages
Should support:
- collection context
- filters
- sorting
- fast scanning
- responsive product cards

### Product detail pages
Should support:
- large gallery
- product identity
- price clarity
- ratings and reviews
- fit guidance
- material details
- shipping and returns
- wardrobe compatibility

### Cart experience
Should support:
- item review
- quantity changes
- shipping threshold visibility
- clear subtotal and totals
- easy checkout progression

### Checkout experience
Should support:
- guest-first flow
- trust cues
- minimal friction
- transparent actions
- clear confirmation

### Wishlist experience
Should support:
- saving items
- shareability
- future wardrobe planning
- logged-in persistence

### Wardrobe Builder experience
Should support:
- outfit combinations
- set suggestions
- helping users build a wardrobe rather than random purchases

---

## 6-B.17 Loading, empty, and error states

### Loading states
Should feel polished and maintain structure.

### Empty states
Should explain what happened and what to do next.

### Error states
Should be helpful, calm, and non-blaming.

### Examples
- No search results
- Empty cart
- Empty wishlist
- Product unavailable
- Failed checkout
- Order not found

### State rule
These screens are part of the brand experience.

---

## 6-B.18 Security considerations in the frontend

### Frontend security principle
The frontend should never be treated as a trust boundary.

### Frontend security rules
- do not expose secrets in the client
- do not assume client-side checks are enough
- do not render unsafe user-generated content without sanitization
- do not rely on hidden UI for protection
- handle tokens carefully
- keep sensitive logic on the server

### Security rule
UI can guide the user, but the server must enforce the rules.

---

## 6-B.19 Frontend testing strategy

### Testing priorities
- critical rendering behavior
- navigation behavior
- forms
- cart interactions
- checkout steps
- empty and error states
- responsive behavior
- accessibility-critical interactions

### Testing layers
- unit tests for utility and business-adjacent logic
- component tests for reusable UI
- end-to-end tests for major shopping flows

### Testing rule
Protect revenue-critical flows first.

### Future testing possibility
Visual regression testing may be introduced later if the UI grows significantly.

---

## 6-B.20 File and code structure guidance

### Structure principle
Keep frontend code organized by feature and purpose.

### Suggested structure
- app routes and layouts
- feature modules
- shared components
- utilities
- hooks
- types
- design tokens
- test files

### Code organization rule
Avoid giant files that combine routing, rendering, data fetching, and business logic unnecessarily.

### Maintainability rule
The easiest code to maintain is code whose intent is obvious.

---

## 6-B.21 AI-friendly frontend rules

### AI must
- reuse existing components,
- follow tokens,
- respect layout patterns,
- keep file size reasonable,
- and stay aligned with feature ownership.

### AI must not
- invent random UI treatments,
- duplicate component logic,
- ignore responsive behavior,
- or create unnecessary abstractions.

### AI rule
If the AI writes new frontend code, it should be easy for a human to understand why each piece exists.

---

## 6-B.22 Current, evolution, and rationale

### Current (MVP)
- Server-first Next.js frontend
- Minimal client-side rendering
- Reusable component structure
- Token-driven styling
- Accessible interactions
- Performance-aware pages

### Evolution
- More refined interaction patterns
- Stronger wardrobe-builder experiences
- More personalized browsing
- More sophisticated membership UI

### Decision rationale
This frontend strategy supports speed, clarity, and quality while keeping the codebase understandable for humans and AI agents.

---

## 6-B.23 Frontend engineering summary

The Arclane frontend should feel calm, premium, responsive, and easy to use.

Its job is to turn the product strategy and brand strategy into an experience that helps customers browse, decide, and return with confidence.

---

## 6-B.24 Closing statement

Good frontend engineering is invisible when it works well.

It helps the brand feel trustworthy, the product feel clear, and the customer feel confident.

This volume defines how Arclane should behave on the screen.
