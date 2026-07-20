# Arclane Product Bible — Volume IV
# Design System

## 4.1 Purpose of this volume

This volume defines the visual language and design standards for Arclane Apparel.

Where the earlier volumes defined the product, brand, and customer experience, this volume defines how those ideas become a consistent visual system.

This document answers:
- How should Arclane look and feel?
- What design decisions are allowed?
- How do we keep the UI consistent across pages?
- What colors, spacing, typography, and components should be used?
- How do we design for mobile, accessibility, and performance?
- How do we ensure AI-generated UI stays aligned with the brand?

This is not just a style guide.
It is the Arclane Design Language.

---

## 4.2 Design philosophy

### Core design idea
Arclane should feel like **confidence through simplicity**.

The design should help the customer feel:
- calm,
- clear,
- premium,
- and in control.

### Design principles
1. **Clarity first**  
   Users should understand where they are, what they are looking at, and what to do next.

2. **Whitespace is valuable**  
   Space creates calm, hierarchy, and trust.

3. **Premium does not mean loud**  
   The brand should feel refined, not flashy.

4. **Design should reduce friction**  
   Layouts should make decisions easier, not harder.

5. **Consistency builds trust**  
   Repeated visual patterns should reinforce the brand.

6. **Motion should guide, not entertain**  
   Animations should improve usability and polish.

7. **Accessible by default**  
   Design should be usable by more people, not fewer.

### Design personality
Arclane should visually feel:
- rich,
- professional,
- everyday-friendly,
- calm,
- neutral,
- and premium without feeling excessive.

### Visual references
The design should borrow the feeling of:
- Airbnb
- Outdoorsy
- Patagonia
- Uniqlo
- Everlane
- Lululemon
- Apple in refinement

It should not copy them directly.
It should learn from their clarity and restraint.

---

## 4.3 Design goals

The design system should support:
- easy browsing,
- strong storytelling,
- high conversion,
- premium presentation,
- fast implementation,
- and long-term scalability.

### Business-aligned design goals
- Increase trust
- Increase product understanding
- Reduce choice overload
- Support repeat customers
- Make the brand feel intentional
- Improve perceived quality
- Support mobile-first commerce

---

## 4.4 Color system

### Core palette philosophy
The palette should be neutral, calm, and premium.

Colors should not compete with the clothing photography.
The product should remain the visual focus.

### Primary neutrals
- **Background:** White / Off-White
- **Surface:** Soft off-white or light neutral
- **Text Primary:** Near-black
- **Text Secondary:** Mid-gray
- **Border:** Light gray

### Accent color
Use a single accent color for primary CTAs and selected highlights.

The accent color should feel:
- confident,
- premium,
- and restrained.

### Semantic colors
Use semantic colors only where needed:
- Success
- Warning
- Error
- Info

These should be soft enough to fit the premium tone.

### Color rules
- Avoid loud gradients.
- Avoid decorative rainbow palettes.
- Avoid unnecessary color variety.
- Avoid using color as the only indicator of meaning.
- Keep product imagery dominant.

### Light theme philosophy
The primary experience should feel bright, open, and airy.

### Dark theme
Dark mode is not required for MVP.
If introduced later, it should be designed carefully so the brand still feels premium and calm rather than dramatic.

---

## 4.5 Typography system

### Typography philosophy
Typography should feel modern, legible, and refined.

It should support:
- hierarchy,
- readability,
- and a premium editorial tone.

### Primary typeface
Use a clean sans serif for most of the interface.

### Heading treatment
Headings should feel:
- bold enough to create structure,
- but not overly heavy.

### Font pairing guidance
- Primary UI text: modern sans serif
- Optional limited brand/editorial emphasis: a carefully used serif for selected marketing headlines only, if it strengthens the brand without hurting readability

### Type scale
A clear scale should be used across the product.

Suggested roles:
- Display / Hero
- H1
- H2
- H3
- H4
- Body
- Small
- Caption

### Typography rules
- Keep body copy readable.
- Avoid long lines of text.
- Use generous line height.
- Use consistent spacing around headings.
- Do not use more type styles than necessary.

### Copy and typography alignment
Typography should make the brand feel:
- calm,
- premium,
- and intentional.

---

## 4.6 Spacing system

### Spacing philosophy
Spacing should create structure and calm.

### Base scale
Use an 8px-based spacing system.

Suggested values:
- 4
- 8
- 12
- 16
- 24
- 32
- 48
- 64
- 96

### Rules
- Do not invent random spacing values.
- Use the same spacing tokens throughout.
- Prefer rhythm over ad hoc adjustment.
- Large whitespace is part of the brand.

### Vertical rhythm
Sections should feel separated but related.
Content should breathe.

---

## 4.7 Border radius system

### Radius philosophy
Rounded corners should feel soft, modern, and premium.

### Suggested radius roles
- Small UI elements: subtle rounding
- Buttons and inputs: medium rounding
- Cards: larger rounding
- Dialogs and drawers: more generous rounding
- Product imagery: consistent soft rounding

### Rules
- Keep radii consistent.
- Do not mix too many corner styles.
- Avoid sharp corners unless specifically needed for a functional reason.

---

## 4.8 Shadows and elevation

### Shadow philosophy
Shadows should be subtle and functional.

They should create:
- depth,
- hierarchy,
- and clarity.

### Elevation levels
The system should include:
- No shadow / flat
- Soft shadow
- Medium elevation
- Strong modal/drawer elevation

### Rules
- Avoid heavy shadows.
- Avoid dramatic glow effects.
- Shadows should not dominate the design.
- Elevation should support clarity, not decoration.

---

## 4.9 Layout system

### Layout philosophy
The layout should feel spacious, structured, and easy to scan.

### Container width
The content should sit within a controlled maximum width so it remains readable on large screens.

### Grid philosophy
Use a responsive grid that supports:
- editorial sections,
- product grids,
- feature cards,
- and flexible content blocks.

### Section spacing
Sections should have consistent vertical separation so the page reads clearly.

### Content width rules
- Text sections should not stretch too wide.
- Product grids should remain balanced.
- Hero and storytelling sections can use wider visual treatment.

### Mobile-first requirement
The entire layout system must degrade gracefully to smaller screens.

---

## 4.10 Responsive breakpoints

The design system should support:
- Mobile
- Large mobile
- Tablet
- Laptop
- Desktop
- Ultra-wide

### Responsive rules
- Navigation must adapt cleanly.
- Grids must reflow naturally.
- Typography must scale without breaking hierarchy.
- Tap targets must stay usable.
- Sections must remain readable.

### Mobile design principle
Mobile is not a reduced version of desktop.
It is a primary experience.

---

## 4.11 Component library philosophy

Every component should have:
- a clear purpose,
- a single responsibility,
- defined states,
- accessible behavior,
- and consistent visual language.

### Components should be reused when possible
Do not invent a new component if an existing one can be adapted cleanly.

### Component quality bar
A component should be:
- reusable,
- predictable,
- accessible,
- responsive,
- and visually aligned with the brand.

---

## 4.12 Core interface components

### Navigation
- Sticky header
- Mega menu
- Clear category structure
- Strong brand presence without overpowering content

### Buttons
- Primary
- Secondary
- Ghost
- Destructive
- Icon button

Buttons should be clear and calm, not overly flashy.

### Inputs
- Text input
- Search input
- Select
- Checkbox
- Radio
- Quantity input

Inputs should feel accessible and easy to use.

### Cards
- Product card
- Collection card
- Category card
- Review card
- Story card

Cards should feel consistent in spacing, radius, and elevation.

### Layout components
- Section wrapper
- Page header
- Content block
- Grid block
- Sidebar block
- Footer

### Overlays
- Modal
- Drawer
- Toast
- Tooltip
- Popover

### Status components
- Skeleton loader
- Empty state
- Error state
- No results state
- Success state

### Utility components
- Badge
- Chip
- Divider
- Breadcrumb
- Tabs
- Accordion
- Pagination

---

## 4.13 Ecommerce-specific components

These are essential to Arclane.

### Product gallery
Should support:
- multiple images,
- image zoom or close-up detail,
- lifestyle and product imagery,
- consistent cropping.

### Size selector
Must be:
- visually clear,
- easy to tap,
- and easy to understand.

### Color selector
Should show the actual product color clearly.
Avoid confusing swatches.

### Material selector / information block
Should communicate:
- fabric type,
- comfort,
- durability,
- and care relevance.

### Bundle card
Should support:
- office wear bundles,
- must casuals,
- gen z collection,
- seasonal groupings,
- and wardrobe-builder suggestions.

### Wardrobe Builder card
Should help users see how multiple items work together.

### Sustainability block
Should clearly explain:
- relevant sustainability practices,
- material choices,
- and care guidance without greenwashing.

### Care guide block
Should help customers maintain the product and extend its life.

### Shipping and returns block
Should be visible, simple, and reassuring.

### Reviews block
Should be easy to scan and trustworthy.

### Arclane Circle card
Should introduce the relationship layer without feeling like a hard sell.

---

## 4.14 Product card design system

The product card is one of the most important components in the system.

### Product card should show
- product image
- product name
- price
- review signal
- optional badge if needed
- optional quick trust cue

### Product card behavior
- Hover state on desktop
- Tap clarity on mobile
- Clear contrast
- Readable text hierarchy
- Fast loading image behavior

### Product card goal
The card should help the customer quickly decide whether to open the product.

### Product card should not
- feel cluttered,
- overload with information,
- or hide the key decision signals.

---

## 4.15 Product page UI system

### Product page structure
- Image gallery
- Product title
- Price
- Ratings
- Short story or summary
- Variant selection
- Size selector
- Add to cart
- Wishlist
- Shipping / returns
- Material / care
- Reviews
- Wardrobe compatibility
- Related products

### Product page hierarchy
The top of the page must answer:
1. What is this?
2. Why should I care?
3. Can I trust it?
4. What size / color should I choose?
5. What happens if I buy it?

### Product page behavior
It should feel confident, structured, and reassuring.

---

## 4.16 Motion system

### Motion philosophy
Motion should be subtle and help the page feel polished.

### Motion goals
- clarify transitions,
- guide attention,
- reduce abruptness,
- and make the product feel premium.

### Motion rules
- Keep animations short.
- Avoid playful or distracting motion.
- Respect reduced-motion preferences.
- Make state changes obvious but not loud.

### Good motion use cases
- dropdown opening
- cart drawer
- modal transitions
- subtle hover movement
- loading transitions

### Bad motion use cases
- excessive page motion,
- bounce-heavy effects,
- motion used for decoration only,
- or motion that hurts performance.

---

## 4.17 Iconography system

### Icon philosophy
Icons should be simple, readable, and consistent.

### Icon rules
- Use a single icon family.
- Keep line weight consistent.
- Avoid overly decorative icons.
- Use icons to improve clarity, not to add noise.

### Common uses
- navigation
- search
- cart
- wishlist
- account
- filters
- shipping
- returns
- trust cues

---

## 4.18 Forms and input UX

Forms should feel easy and low-stress.

### Form goals
- make checkout smooth,
- make login simple,
- and reduce user frustration.

### Form rules
- label clearly
- validate gently
- show errors near the field
- keep required fields minimal
- support autofill where possible
- use helpful placeholders only when appropriate

### Form experience
Forms should feel practical, not intimidating.

---

## 4.19 Empty states

Empty states should help the user recover, not feel lost.

### Empty state goals
- explain what happened,
- show what to do next,
- and keep the brand tone calm.

### Examples
- no products found
- empty wishlist
- empty cart
- no order history

### Empty state principle
Always provide a next step.

---

## 4.20 Loading states

Loading states should feel polished and intentional.

### Loading principles
- use skeletons where appropriate
- avoid layout jumps
- keep users informed
- maintain the brand feel during loading

### Loading should communicate
- the system is working,
- the brand is stable,
- and the page will be ready soon.

---

## 4.21 Error states

### Error philosophy
Errors should be clear, human, and recoverable.

### Error state rules
- explain the issue plainly
- avoid blaming the user
- offer a recovery path
- keep the tone calm

### Error examples
- network error
- validation error
- payment error
- product unavailable
- order tracking not found

---

## 4.22 Accessibility standards

### Accessibility goals
Target WCAG 2.2 AA behavior where practical.

### Required standards
- keyboard navigation
- visible focus states
- sufficient color contrast
- screen-reader-friendly structure
- semantic HTML
- accessible forms
- adequate touch targets
- reduced motion support

### Accessibility philosophy
Accessible design is part of premium design.
If people cannot use it, it is not good design.

---

## 4.23 Design QA checklist

Every screen should be checked against the following:

- Is the hierarchy clear?
- Does it communicate confidence?
- Is whitespace sufficient?
- Does it match the brand?
- Is it responsive?
- Is it accessible?
- Does it feel premium without being loud?
- Does it support conversion?
- Does it load quickly?
- Does it support repeat customers?

If not, revise the screen.

---

## 4.24 AI design rules

AI agents should follow strict design guidance.

### AI must
- use design tokens,
- reuse existing components,
- respect spacing and typography systems,
- avoid inventing new colors,
- and maintain consistent layout patterns.

### AI must not
- create random visual styles,
- hardcode ad hoc spacing,
- introduce unnecessary component variants,
- or override the system without a clear reason.

### AI design decision rule
If the AI introduces a new design pattern, it should explain why it is better than existing patterns.

---

## 4.25 Current, evolution, and rationale

### Current (MVP)
- Neutral premium palette
- Calm typography
- Reusable component library
- Product-centric but story-aware layout
- Mobile-first responsive system

### Evolution
- More refined motion language
- Additional product storytelling components
- Richer membership / wardrobe-builder UI
- Future theme expansions if needed

### Decision rationale
This system supports fast implementation without sacrificing brand quality or consistency.

---

## 4.26 Design token summary

The design system should define:
- color tokens
- spacing tokens
- typography tokens
- radius tokens
- shadow tokens
- motion tokens
- z-index layers
- container rules
- breakpoints

These tokens should be the source of truth for the UI.

---

## 4.27 Design system summary

Arclane should feel:
- calm,
- premium,
- intentional,
- readable,
- and confident.

The design system exists to make that feeling repeatable across every page and every component.

---

## 4.28 Closing statement

Design is not decoration.
Design is how the brand teaches confidence.

This volume defines the language that makes Arclane feel like Arclane.
