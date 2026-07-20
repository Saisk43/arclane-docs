# Arclane Apparel — Wireframe Pack
## MVP Screen Blueprint

**Version:** 1.0  
**Purpose:** Low-fidelity structure for the Arclane MVP

---

## 1. Purpose of this document

This document translates the MVP PRDs into low-fidelity wireframe guidance.

It does not define final visual style.

It defines:
- layout structure
- content hierarchy
- component placement
- interaction flow
- responsive behavior
- page relationships

Use this pack as the basis for Figma wireframes, Bolt.new page composition, and implementation planning.

---

## 2. Wireframe principles

### 2.1 Structure before style
Focus on layout, hierarchy, and flow before aesthetics.

### 2.2 Brand first
The wireframes should support Arclane's story-driven, premium, and trust-building approach.

### 2.3 Mobile-first
Every screen should be understandable and usable on mobile before desktop refinement.

### 2.4 Conversion-aware
Wireframes should support the shopping journey, not just display content.

### 2.5 Reusable patterns
Use the same layout language where it makes sense to improve consistency.

---

## 3. Wireframe inventory

This pack covers the core MVP screens:

1. Homepage
2. Mega Menu
3. Collection Page
4. Product Listing Page
5. Product Detail Page
6. Cart
7. Checkout
8. Authentication
9. Customer Dashboard
10. Admin Dashboard
11. Search Results
12. Wishlist
13. Order History / Tracking
14. Returns / Exchanges
15. About / Brand Story
16. Quality / Sustainability
17. SEO / Policy pages (shared pattern)

---

## 4. Global layout system

### Desktop
- Top header with logo, nav, search, wishlist, cart, account
- Main content area
- Footer with story, links, policy, and trust info

### Mobile
- Top header with logo, search, cart, menu
- Bottom-safe spacing
- Full-screen or sheet-based navigation
- Single-column content flow
- Clear CTA placement

### Shared behavior
- Sticky header where appropriate
- Clear page title and context
- Scannable section hierarchy
- Strong primary CTA placement

---

## 5. Screen-by-screen wireframes

### 5.1 Homepage
**Purpose:** Introduce Arclane and move users into collections or best-selling products.

**Structure**
1. Header
2. Hero section
3. Brand promise / positioning block
4. Featured collections
5. Why we exist
6. Best sellers
7. Customer stories / reviews
8. Brand philosophy / quality / sustainability
9. Newsletter CTA
10. Footer

**Mobile**
- Hero stacks vertically.
- One strong CTA appears early.
- Sections stack as cards or compact blocks.

### 5.2 Mega Menu
**Purpose:** Provide quick, structured access to shopping categories.

**Structure**
- Top-level nav items
- Men column
- Women column
- Collections column
- Utility links column
- Search shortcut
- Featured panel (optional)

**Mobile**
- Full-screen panel or sheet
- Top-level items first
- Nested categories expand clearly

### 5.3 Collection Page
**Purpose:** Present a curated group of products with clear identity.

**Structure**
1. Collection hero
2. Collection intro copy
3. Key trust line
4. Filter / sort row
5. Product grid
6. Optional supporting block
7. Footer

**Mobile**
- Intro text should be brief
- Filters in drawer/collapsible panel
- Product grid stays easy to scan

### 5.4 Product Listing Page (PLP)
**Purpose:** Help users browse products efficiently.

**Structure**
1. Page title / category header
2. Filter + sort row
3. Product grid
4. Pagination / load more
5. Empty state if needed

**Product card**
- image
- product name
- price
- rating / review count
- badge / collection label if needed

### 5.5 Product Detail Page (PDP)
**Purpose:** Help the user make a confident purchase decision.

**Structure**
1. Breadcrumbs
2. Product gallery
3. Product title / price / rating
4. Variant selection
5. CTA block
6. Trust info
7. Description
8. Material / care
9. Fit guide
10. Shipping / returns
11. Reviews
12. Related products / wardrobe suggestions

**Mobile**
- Gallery first, then decision block
- Sticky add-to-cart may be used if it helps conversion

### 5.6 Cart
**Purpose:** Summarize selected items and move toward checkout.

**Structure**
1. Cart title
2. Item list
3. Quantity controls
4. Remove / save for later
5. Order summary
6. Shipping threshold indicator
7. Coupon input
8. Checkout CTA

### 5.7 Checkout
**Purpose:** Complete the purchase with minimal friction.

**Structure**
1. Checkout title / step indicator
2. Contact / shipping form
3. Shipping method block
4. Order summary
5. Payment method block
6. Final review
7. Place order CTA
8. Confirmation screen

### 5.8 Authentication
**Purpose:** Let users sign in simply and securely.

**Structure**
1. Sign in title
2. Email login
3. Google login button
4. Optional phone login
5. Trust note
6. Alternate path to account creation

### 5.9 Customer Dashboard
**Purpose:** Give customers a personal control center.

**Structure**
1. Dashboard header / profile summary
2. Order history module
3. Wishlist module
4. Address module
5. Profile settings module
6. Security / sign out links

### 5.10 Admin Dashboard
**Purpose:** Give staff a secure operating interface.

**Structure**
1. Admin overview metrics
2. Recent orders
3. Product management shortcut
4. Inventory status
5. Review moderation
6. Customer support shortcuts
7. Operational alerts

### 5.11 Search Results
**Purpose:** Help users find products or collections directly.

**Structure**
1. Search bar
2. Search summary
3. Results grid or list
4. No-result guidance

### 5.12 Wishlist
**Purpose:** Help users save products and return later.

**Structure**
1. Wishlist header
2. Saved product list
3. Move to cart / remove actions
4. Empty state with shopping CTA
5. Share option if enabled

### 5.13 Order History / Tracking
**Purpose:** Let customers revisit purchases and track current orders.

**Structure**
1. Order list
2. Order status summary
3. Order detail panel
4. Status timeline
5. Tracking reference
6. Support / return actions

### 5.14 Returns / Exchanges
**Purpose:** Provide a simple trust-building post-purchase flow.

**Structure**
1. Policy summary
2. Eligible order selection
3. Return / exchange reason
4. Item selection
5. Submission confirmation
6. Status tracking

### 5.15 About / Brand Story
**Purpose:** Explain why Arclane exists and what it believes.

**Structure**
1. Hero / brand statement
2. Founder / purpose narrative
3. What Arclane stands for
4. Customer promise
5. Sustainability / quality note
6. Browse collections CTA

### 5.16 Quality / Sustainability page
**Purpose:** Show quality, care, and sustainability as part of the brand.

**Structure**
1. Quality promise
2. Materials / craftsmanship
3. Care guidance
4. Sustainability principles
5. Long-term wardrobe thinking
6. Related collection CTA

### 5.17 SEO / Policy pages
**Purpose:** Support search visibility and legal clarity.

**Pages**
- Shipping policy
- Returns policy
- Privacy policy
- Terms
- FAQ
- Size guide
- Care guide

**Wireframe pattern**
- Page title
- Short intro
- Structured content sections
- Last updated note
- Support / contact CTA

---

## 6. Component-level wireframe notes

Reusable elements:
- Header
- Footer
- Hero block
- Section heading
- Product card
- Collection card
- Badge
- Tabs
- Accordion
- Drawer
- Modal
- Filter panel
- Order summary
- Trust block
- Review block
- CTA block
- Empty state block

Rule:
If a component appears in multiple screens, it should be wireframed once and reused consistently.

---

## 7. Responsive behavior notes

### Mobile
- Stack content vertically
- Reduce visual clutter
- Preserve primary CTAs
- Keep filters accessible
- Use drawers where needed

### Tablet
- Keep browsing comfortable
- Use flexible grids
- Keep text readable

### Desktop
- Show more context
- Support side-by-side decision areas
- Use wider grids and supporting panels carefully

---

## 8. Wireframe quality checklist

A good wireframe should show:
- content order
- primary action
- supporting action
- trust cues
- error / empty state locations
- responsive stacking behavior
- navigation behavior

A good wireframe should not try to solve:
- final colors
- final fonts
- final imagery styling
- final motion

---

## 9. Recommended next step

The next document should be the Component Inventory, because it will convert these wireframe layouts into a concrete reusable UI system for Bolt.new and the design team.
