# Arclane Apparel — Component Inventory
## MVP Reusable UI System

**Version:** 1.0  
**Purpose:** Define every reusable UI component required for the Arclane MVP

---

## 1. Purpose of this document

This document translates the wireframes and PRDs into a reusable component inventory.

It defines:
- what components exist,
- what each component does,
- where it is used,
- what states it supports,
- and what should be reused across the MVP.

Use this as the source of truth for:
- design implementation,
- Bolt.new prompting,
- frontend component development,
- and QA review.

---

## 2. Component philosophy

### 2.1 Reuse before creation
If a component can be reused, it should be reused.

### 2.2 Small, predictable components
Components should be easy to understand, test, and compose.

### 2.3 Brand-aligned by default
Every reusable element should support Arclane’s calm, premium, confidence-building identity.

### 2.4 Mobile-first
Every component must work on mobile as a first-class experience.

### 2.5 Accessible by default
Keyboard, screen reader, focus, contrast, and semantics must be considered from the start.

---

## 3. Component inventory structure

Each component entry includes:
- Purpose
- Used in
- Core states
- Notes

---

## 4. Global layout components

### 4.1 App Shell
Purpose: Provides the overall page frame for public and account areas.

Used in:
- Homepage
- Collection pages
- PLP
- PDP
- Cart
- Checkout
- Account pages

States:
- Public shell
- Account shell
- Checkout shell
- Admin shell

Notes:
- Public pages may use a more open layout.
- Checkout may reduce navigation noise.
- Admin may use denser layouts.

---

### 4.2 Header
Purpose: Main navigation and utility access.

Used in:
- All public pages
- Account pages
- Optional simplified checkout header

States:
- Default
- Sticky
- Scrolled
- Mobile collapsed
- Mobile expanded

Notes:
- Includes logo, main nav, search, wishlist, cart, account access.
- Must be lightweight and consistent.

---

### 4.3 Footer
Purpose: Brand, policy, support, and trust links.

Used in:
- Public pages
- Collection pages
- PDP
- Policy pages

States:
- Standard
- Minimal
- Checkout-safe minimal version if needed

Notes:
- Should include brand statement, policies, support links, and social links if used.

---

### 4.4 Section Container
Purpose: Standard horizontal spacing and width control.

Used in:
- All pages

States:
- Narrow
- Standard
- Wide

Notes:
- Keeps layout consistency across the site.

---

### 4.5 Page Title Block
Purpose: Shows the page title and supporting context.

Used in:
- Collections
- PLP
- Search
- Account
- Admin
- Policy pages

States:
- Simple title
- Title with subtitle
- Title with breadcrumb

---

## 5. Navigation components

### 5.1 Primary Navigation Item
Purpose: Links to core shopping and brand areas.

Used in:
- Header
- Mega menu
- Mobile nav

States:
- Default
- Active
- Hover
- Focus

---

### 5.2 Mega Menu Panel
Purpose: Structured category browsing.

Used in:
- Desktop header

States:
- Closed
- Open
- Keyboard-focused

Notes:
- Must reflect product taxonomy.

---

### 5.3 Mobile Navigation Sheet
Purpose: Full-screen or sheet-based navigation for mobile.

Used in:
- Mobile header

States:
- Closed
- Open
- Nested category expanded

---

### 5.4 Breadcrumbs
Purpose: Show the user’s current location.

Used in:
- Collection pages
- PDP
- Policy pages
- Account areas

States:
- Standard
- Shortened on smaller screens

---

### 5.5 Search Trigger
Purpose: Open search from the header or page.

Used in:
- Header
- Search entry points

States:
- Default
- Active
- Focus

---

## 6. Discovery and browsing components

### 6.1 Hero Block
Purpose: Large headline section used to introduce a page or collection.

Used in:
- Homepage
- Collection pages
- About page
- Quality / sustainability page

States:
- Text-led hero
- Image-led hero
- Split hero

Notes:
- Primary CTA should be obvious.

---

### 6.2 Collection Card
Purpose: Represents a curated collection.

Used in:
- Homepage
- Collection index
- Related collection sections

States:
- Default
- Hover
- Focus
- Featured

---

### 6.3 Brand Promise Block
Purpose: Communicates why Arclane exists and what it stands for.

Used in:
- Homepage
- About page
- Quality page

States:
- Short block
- Extended storytelling block

---

### 6.4 Best Seller Card
Purpose: Highlights proven products.

Used in:
- Homepage
- Collection pages
- Related product sections

States:
- Default
- Hover
- Focus

---

### 6.5 Story / Testimonial Card
Purpose: Shows customer trust and social proof.

Used in:
- Homepage
- PDP
- Brand page

States:
- Short quote
- Long quote
- Verified buyer indicator

---

## 7. Product components

### 7.1 Product Card
Purpose: Core product preview component.

Used in:
- PLP
- Homepage best sellers
- Collection pages
- Search results
- Related products

States:
- Default
- Hover
- Focus
- Out of stock
- Sale / badge present
- Loaded / image pending

Core content:
- image
- title
- price
- rating / review count
- badge or collection label if needed

---

### 7.2 Product Image Gallery
Purpose: Show product images on PDP.

Used in:
- PDP

States:
- Default
- Thumbnail selected
- Zoom / detail view if supported
- Loading

---

### 7.3 Product Price Block
Purpose: Show current price and supporting pricing context.

Used in:
- PLP
- PDP
- Cart

States:
- Regular price
- Discounted price
- Compare-at price
- Price unavailable

---

### 7.4 Variant Selector
Purpose: Let users select size, color, and material.

Used in:
- PDP
- Admin product editor

States:
- Default
- Selected
- Disabled
- Out of stock
- Error

---

### 7.5 Size Guide Trigger
Purpose: Open size guidance.

Used in:
- PDP
- Product help sections

States:
- Closed
- Open

---

### 7.6 Fit Guide Block
Purpose: Explain how the garment fits.

Used in:
- PDP

States:
- Standard
- Compact

---

### 7.7 Material & Care Block
Purpose: Communicate fabric, durability, and care.

Used in:
- PDP
- Quality page
- Care guides

States:
- Standard
- Extended

---

### 7.8 Shipping & Returns Info Block
Purpose: Summarize delivery and return policy.

Used in:
- PDP
- Cart
- Checkout
- Policy pages

States:
- Compact
- Expanded

---

### 7.9 Related Products Block
Purpose: Show complementary or similar products.

Used in:
- PDP
- Cart
- Home
- Future Wardrobe Builder

States:
- Default
- Compact carousel
- Grid

---

## 8. Commerce components

### 8.1 Cart Item
Purpose: Represents one line item in cart.

Used in:
- Cart

States:
- Default
- Editing
- Removed
- Out of stock warning

---

### 8.2 Cart Summary
Purpose: Shows subtotal, shipping, discounts, and total.

Used in:
- Cart
- Checkout

States:
- Compact
- Sticky
- Expanded

---

### 8.3 Coupon Input
Purpose: Accept promo or offer codes.

Used in:
- Cart
- Checkout

States:
- Empty
- Valid
- Invalid
- Applied
- Expired

---

### 8.4 Shipping Threshold Banner
Purpose: Encourage free-shipping awareness.

Used in:
- Cart
- Header cart preview
- PDP if needed

States:
- Not reached
- Nearly reached
- Reached

---

### 8.5 Primary CTA Button
Purpose: Main conversion action on a page.

Used in:
- Homepage
- PLP
- PDP
- Cart
- Checkout
- About / collection pages

States:
- Default
- Hover
- Focus
- Disabled
- Loading

---

### 8.6 Secondary CTA Button
Purpose: Supporting action with less emphasis.

Used in:
- All major pages

States:
- Default
- Hover
- Focus
- Disabled

---

### 8.7 Add to Cart Button
Purpose: Main PDP conversion action.

Used in:
- PDP

States:
- Ready
- Disabled
- Loading
- Added confirmation

---

### 8.8 Checkout Step Indicator
Purpose: Show progress during checkout.

Used in:
- Checkout

States:
- Step 1
- Step 2
- Step 3
- Completed
- Error handling state if needed

---

### 8.9 Order Confirmation Block
Purpose: Reassure the customer after payment.

Used in:
- Checkout success page
- Order history summary

States:
- Success
- Pending payment verification
- Error / retry

---

## 9. Account components

### 9.1 Sign In Form
Purpose: Authentication entry for email or Google.

Used in:
- Login page
- Auth modal if used

States:
- Email mode
- Google button mode
- Error
- Loading

---

### 9.2 Profile Summary Card
Purpose: Shows customer name and key account details.

Used in:
- Customer dashboard
- Account home

States:
- Basic
- Editable
- Read-only

---

### 9.3 Address Card
Purpose: Displays and manages saved addresses.

Used in:
- Dashboard
- Checkout

States:
- Default
- Selected
- Editing
- Delete confirmation

---

### 9.4 Order Card
Purpose: Summarizes a past or current order.

Used in:
- Customer dashboard
- Order history

States:
- Pending
- Confirmed
- Shipped
- Delivered
- Cancelled
- Returned

---

### 9.5 Wishlist Item Row / Card
Purpose: Shows saved items in the wishlist.

Used in:
- Wishlist
- Dashboard

States:
- Available
- Out of stock
- Move to cart
- Removed

---

## 10. Admin components

### 10.1 Admin Metric Card
Purpose: Show key dashboard metrics.

Used in:
- Admin dashboard

States:
- Default
- Trend up
- Trend down
- Neutral

---

### 10.2 Admin Table
Purpose: Display lists of orders, products, customers, or inventory.

Used in:
- Admin dashboard
- Product management
- Order management
- Inventory views

States:
- Loading
- Empty
- Data present
- Pagination

---

### 10.3 Admin Filter Bar
Purpose: Narrow admin data lists.

Used in:
- Orders
- Products
- Inventory
- Reviews

States:
- Default
- Active filters
- Cleared

---

### 10.4 Admin Action Button
Purpose: Perform a controlled admin action.

Used in:
- Product CRUD
- Order updates
- Review moderation
- Inventory changes

States:
- Default
- Loading
- Disabled
- Confirm required

---

### 10.5 Review Moderation Card
Purpose: View and manage customer reviews.

Used in:
- Admin moderation

States:
- Pending
- Approved
- Hidden
- Flagged

---

## 11. Trust and quality components

### 11.1 Trust Badge
Purpose: Reinforce authenticity or key brand promise.

Used in:
- Homepage
- PDP
- Cart
- Checkout

States:
- Standard
- Highlighted
- Compact

---

### 11.2 Quality Statement Block
Purpose: Explain quality, comfort, and sustainability in plain language.

Used in:
- Homepage
- About page
- Quality page
- PDP support sections

States:
- Short
- Long

---

### 11.3 Sustainability Note
Purpose: Communicate responsible production and care.

Used in:
- Product pages
- Quality page
- About page

States:
- Short
- Detailed

---

## 12. Content and utility components

### 12.1 Accordion
Purpose: Collapse detailed content into manageable sections.

Used in:
- FAQ
- PDP
- policy pages
- checkout support content
- returns page

States:
- Closed
- Open
- Disabled

---

### 12.2 Tabs
Purpose: Switch between related views without leaving the page.

Used in:
- PDP
- account pages
- admin modules

States:
- Active
- Inactive
- Disabled

---

### 12.3 Badge
Purpose: Show short labels or statuses.

Used in:
- Product cards
- Orders
- Admin views
- Reviews
- Trust cues

States:
- Default
- Highlight
- Warning
- Success
- Neutral

---

### 12.4 Toast
Purpose: Show transient feedback after an action.

Used in:
- Wishlist actions
- Cart actions
- Account updates
- Admin actions

States:
- Success
- Error
- Loading
- Info

---

### 12.5 Modal
Purpose: Focus the user on a single task or confirmation.

Used in:
- Login prompts
- Delete confirmations
- Size guide
- Trust information
- admin confirmations

States:
- Open
- Closed
- Confirm / cancel

---

### 12.6 Drawer / Sheet
Purpose: Mobile-friendly sliding panel for navigation or filters.

Used in:
- Mobile menu
- Filters
- Cart preview
- Support content

States:
- Closed
- Open
- Nested content

---

### 12.7 Empty State
Purpose: Guide the user when no content exists.

Used in:
- Search
- Wishlist
- Orders
- Cart
- Reviews
- Admin lists

States:
- Empty
- Helpful action prompt

---

### 12.8 Error State
Purpose: Explain a failure without creating anxiety.

Used in:
- Forms
- checkout
- auth
- data fetches
- admin actions

States:
- Field error
- Page-level error
- Retry state

---

### 12.9 Loading State / Skeleton
Purpose: Maintain structure while content is loading.

Used in:
- PLP
- PDP
- dashboard
- admin tables
- search results

States:
- Skeleton
- Spinner if needed
- Progressive reveal

---

## 13. Page-level component map

### Homepage
- Header
- Hero Block
- Brand Promise Block
- Collection Card
- Best Seller Card
- Story / Testimonial Card
- Quality Statement Block
- Footer

### Collection Page
- Page Title Block
- Collection Hero
- Filter / Sort Row
- Product Card
- Footer

### PLP
- Page Title Block
- Filter Panel
- Sort Control
- Product Card
- Empty State

### PDP
- Breadcrumbs
- Product Image Gallery
- Product Price Block
- Variant Selector
- Size Guide Trigger
- Fit Guide Block
- Material & Care Block
- Shipping & Returns Info Block
- Reviews
- Related Products Block
- Add to Cart Button

### Cart
- Cart Item
- Cart Summary
- Coupon Input
- Shipping Threshold Banner
- Primary CTA Button

### Checkout
- Checkout Step Indicator
- Address Form
- Shipping Selector
- Cart Summary
- Payment Block
- Order Confirmation Block

### Dashboard
- Profile Summary Card
- Address Card
- Order Card
- Wishlist Item Row / Card

### Admin
- Admin Metric Card
- Admin Table
- Admin Filter Bar
- Admin Action Button
- Review Moderation Card

---

## 14. Reuse rules

- Use the same button system across all screens.
- Use one card system for products, collections, and stories where possible.
- Use one empty state pattern across the app.
- Use one modal and one drawer system.
- Use one badge system for all statuses.

---

## 15. Component acceptance checklist

Every component should have:
- Purpose
- Reuse location
- States
- Accessibility notes
- Responsive notes
- Example usage
- Edge cases

---

## 16. Recommended next step

The next document should be the **Design Tokens and Visual System Spec**.

That document should define:
- colors
- typography
- spacing
- radius
- shadows
- motion
- icon rules
- responsive breakpoints

It will allow the component inventory to become visually consistent and implementation-ready.
