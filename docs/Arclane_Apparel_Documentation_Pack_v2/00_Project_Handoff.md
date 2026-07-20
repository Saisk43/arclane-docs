# Arclane Apparel — Comprehensive Project Handoff (Revised)

## 1) Product Overview

### What the app does
Arclane Apparel is a full-stack ecommerce web application for a modern clothing brand selling men’s and women’s apparel. The product is designed as a **digital-first lifestyle brand** that helps professionals build a timeless wardrobe through thoughtfully designed essentials that balance comfort, quality, simplicity, and sustainability.

This is not meant to feel like a generic ecommerce template. It should feel like a brand experience that helps users:
- discover clothing that fits their lifestyle,
- trust the brand enough to buy,
- return for repeat purchases,
- and eventually engage with long-term relationship features like subscriptions, personalization, and style guidance.

### Core product idea
Arclane should not be positioned as “just selling clothes.”

It should be positioned as helping people feel:
- confident,
- calm,
- prepared,
- and like they no longer have to wonder what to wear.

The product is not the shirt, trouser, or dress itself.
The product is the feeling of:
> “These clothes look like they’re made for me.”

### Core problem it solves
The app solves **decision fatigue, fast-fashion disappointment, and uncertainty about fit/style/value**.

The target customer wants clothing that is:
- comfortable,
- sustainable,
- premium-looking without being overly expensive,
- appropriate for office, casual, and everyday use,
- and easy to trust without spending too much time comparing options.

### Target users
The audience should be narrowed slightly from the original broad range to make the brand stronger.

Primary audience:
- Age: **25–38**
- Profession: **urban professionals, hybrid workers, young managers, founders, consultants, software engineers, architects, designers**
- Mindset: people who value **quality over quantity**
- Income: generally middle to upper-middle income
- Lifestyle: modern, quality-conscious, frequent online shoppers
- Purchase frequency: roughly once every few months

Brand impression goals:
- Inspired
- Calm
- Premium
- Comfortable
- Trusting

Brand values:
- Sustainability
- Affordable basics
- Premium essentials
- Everyday comfort
- Minimalist wardrobe
- Accessible premium positioning

### Recommended product statement
Use this as the internal product statement:

> Arclane Apparel is a digital-first lifestyle brand helping professionals build wardrobes that feel intentional rather than excessive. We believe getting dressed shouldn’t be stressful. Instead of chasing trends, we create timeless essentials designed for comfort, confidence, and everyday performance. Every piece earns its place in your wardrobe.

This is the brand direction the rest of the project should support.


## 2) Key Features

### MVP features
These are the core features required for a realistic, portfolio-quality production ecommerce application.

#### Public storefront
- Homepage with strong brand storytelling
- Product listing pages
- Product detail pages
- Collection pages
- Men’s section
- Women’s section
- Category browsing
- Search by typing
- Filters
- Sorting
- Wishlist
- Shareable wishlist
- Customer reviews
- Ratings
- Size and color selection
- Material information
- Delivery estimate
- Return policy visibility
- Trust-building content blocks
- Footer with brand/story/support links

#### Shopping and checkout
- Add to cart
- Cart management
- Guest checkout
- Order placement
- Razorpay payment integration
- Order confirmation screen
- Guest order tracking using order ID
- Shipping and logistics integration
- Free shipping threshold logic (₹799)

#### Authentication and account
- Email login/signup
- Google login
- Phone-based login
- Optional customer account creation after checkout
- Customer profile
- Saved orders
- Saved addresses
- Wishlist persistence for logged-in users

#### Product and catalog structure
- Men’s products
- Women’s products
- Sizes: S to XXL
- Colors: 4–5 color variants
- Materials: cotton, poly cotton, and other commonly used materials
- Bundles / collections:
  - Office Wear
  - Must Casuals
  - Gen Z Collection
  - Seasonal collections:
    - Summer
    - Monsoon
    - Winter
    - Travel

#### Admin / internal operations
- Multi-staff access
- Product management
- Inventory management
- Order management
- Coupon management
- Customer management
- Review moderation
- Simple internal dashboard

### Important product additions and refinements
These ideas were recommended after the first discovery pass and should be kept in the project direction.

#### Wardrobe Builder
A Wardrobe Builder feature helps customers build outfits instead of collecting random products.

Examples:
- White Oxford Shirt → Slim Navy Trouser → Leather Belt → Sneakers
- A collection of items that work together as a wardrobe system

This aligns with the brand promise of helping users feel like they never have to wonder what to wear.

#### Wardrobe Care
Every product page can include:
- How to wash
- How to fold
- How long it lasts
- Storage tips

This supports sustainability and strengthens quality perception.

#### Arclane Circle
The subscription/membership concept should be framed more like a community or premium relationship layer than a generic paid plan.

Potential benefits:
- Personalized wardrobe recommendations
- Early access to collections
- Faster delivery
- Wardrobe planning
- Sustainability challenges
- Care reminders
- Birthday rewards
- Future free alterations

#### AI Stylist
The AI stylist concept should be stronger than basic recommendations.

It should be able to:
- Suggest outfits
- Recommend sizes
- Build capsule wardrobes
- Match existing purchases
- Recommend colors
- Generate packing lists
- Suggest weather-aware layering
- Support event-based styling guidance

### Nice-to-have / future features
These are part of the long-term product direction but should remain future enhancements unless they fit naturally into the MVP.

- AI Stylist
- Product recommendations
- Capsule wardrobe suggestions
- Outfit matching suggestions
- Sizing recommendations
- Packing list generation
- Personalized recommendations
- Style advisor subscription
- Faster delivery / premium delivery tier
- Activity / awareness programs
- Mobile app
- Wardrobe builder
- Wardrobe care tips and reminders
- Sustainability program details
- Clothing recycling program
- Referral program
- Verified buyer badges
- Social proof expansion
- Customer profile-based recommendations

### Features to avoid in the MVP
Do not build these unless explicitly requested later:
- Marketplace / multi-vendor support
- Blog CMS
- Community feed
- Dark mode (unless later requested)
- Multi-language support
- Multi-currency support
- Complex analytics dashboards
- Full ERP-style admin tooling
- Heavy gamification


## 3) User Flows

### A. Homepage discovery flow
1. User lands on the homepage.
2. They immediately see the brand promise and identity.
3. They understand Arclane is for premium everyday essentials, not generic fast fashion.
4. They browse featured collections, best sellers, and storytelling sections.
5. They click into a collection or product that matches their needs.

### B. Browse collection flow
1. User opens a men’s, women’s, or seasonal collection.
2. They filter by price, color, size, review, material, or collection.
3. They sort the results.
4. They scan product cards with strong imagery and trust signals.
5. They open a product detail page.

### C. Product detail flow
1. User views product gallery images first.
2. They read reviews and ratings.
3. They inspect material information.
4. They check fit guide and return policy.
5. They view color and size options.
6. They decide whether the product feels right for them.
7. They add the item to the cart or wishlist.

### D. Cart flow
1. User opens cart.
2. They review selected items, quantity, and pricing.
3. They check shipping eligibility and free shipping threshold.
4. They apply coupon if available.
5. They proceed to checkout.

### E. Checkout flow
1. User chooses guest checkout or login.
2. User enters shipping details.
3. User selects payment method.
4. Payment is completed using Razorpay.
5. Order is created.
6. User sees confirmation and order ID.
7. Guest users can track the order later using the order ID.

### F. Wishlist flow
1. User saves a product to wishlist.
2. If logged in, wishlist persists across sessions.
3. If desired, the wishlist can be shared.
4. User returns later and continues browsing or purchasing.

### G. Account flow
1. User signs in using email, Google, or phone.
2. User views order history.
3. User manages saved addresses.
4. User reviews their wishlist.
5. User updates profile details.

### H. Guest order tracking flow
1. Guest completes checkout.
2. User receives an order ID.
3. User can revisit the site and enter the order ID.
4. The site shows order status and shipping updates.

### I. Admin flow
1. Staff member logs into the internal admin area.
2. They manage products, inventory, and orders.
3. They update coupons and product availability.
4. They review customer feedback and product reviews.
5. They coordinate fulfillment with logistics.

### J. Future AI stylist flow
1. User provides a style need, event, weather, or wardrobe goal.
2. AI suggests products, outfits, sizes, and accessories.
3. The system can generate packing lists, capsule wardrobe suggestions, and matching combinations.


## 4) Tech Stack Decisions

### Final agreed stack
- **Frontend framework:** Next.js (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS
- **UI foundation:** shadcn/ui
- **Icons:** Lucide React
- **Motion:** Framer Motion
- **Authentication:** Clerk
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Payments:** Razorpay
- **Email:** Resend
- **Image storage:** Cloudinary
- **Deployment:** Vercel
- **Analytics:** Vercel Analytics
- **Monitoring:** Sentry
- **Forms:** React Hook Form
- **Validation:** Zod
- **Testing:** Vitest and Playwright
- **Package manager:** pnpm

### Why this stack
- **Next.js** supports SEO, server rendering, server components, route handling, and image optimization.
- **TypeScript** improves maintainability and reduces bugs in a production application.
- **Tailwind + shadcn/ui** give a fast, consistent UI workflow while still allowing a custom brand look.
- **Prisma + PostgreSQL** are well suited for structured ecommerce data like products, orders, variants, reviews, and inventory.
- **Clerk** simplifies authentication across email, Google, and phone login.
- **Razorpay** fits the India-first use case.
- **Cloudinary** is ideal for managing product photos and media delivery.
- **Vercel** provides an easy, production-friendly deployment path for Next.js.
- **Sentry + Analytics** support production visibility and decision-making.
- **Zod + React Hook Form** are a strong combination for safe and maintainable forms.
- **Vitest + Playwright** provide a balanced testing strategy for unit and end-to-end flows.

### Architecture preference
Use **Server Components by default**, and use client-side components only when interactivity is required.


## 5) Data Model

### Core entities / objects

#### User
Represents a logged-in customer or staff user.
- id
- name
- email
- phone
- role
- authentication provider info
- createdAt
- updatedAt

#### Customer Profile
Represents the user’s shopping identity and preferences.
- userId
- default address
- wishlist preferences
- sizing preferences
- style preferences
- subscription state
- createdAt
- updatedAt

#### Product
Represents a clothing item.
- id
- name
- slug
- description
- brand story / product story
- price
- compareAtPrice
- categoryId
- collectionId
- gender target
- active status
- featured status
- sustainability flags
- care instructions
- createdAt
- updatedAt

#### Product Variant
Represents size/color/material combinations.
- id
- productId
- size
- color
- material
- sku
- stock quantity
- availability status
- createdAt
- updatedAt

#### Product Image
Represents media assets for products.
- id
- productId
- url
- alt text
- sort order
- image type (hero, gallery, lifestyle)

#### Category
Represents a product grouping.
Examples:
- Men
- Women
- Shirts
- T-Shirts
- Pants
- Jeans
- Tops
- Dresses
- Kurtas
- Office Wear
- Must Casuals
- Gen Z Collection
- Travel
- Winter

#### Collection
Represents a curated merchandising grouping.
Examples:
- Office Wear
- Must Casuals
- Gen Z Collection
- Summer
- Monsoon
- Winter
- Travel

#### Cart
Represents a temporary or persistent shopping cart.
- id
- userId (nullable for guest)
- sessionId
- items
- subtotal
- discount
- shipping
- total

#### Cart Item
Represents one item in a cart.
- id
- cartId
- productId
- variantId
- quantity
- price snapshot

#### Wishlist
Represents a user’s saved items.
- id
- userId
- shareable token
- items
- createdAt
- updatedAt

#### Order
Represents a completed purchase.
- id
- orderId public reference
- userId nullable for guest
- status
- payment status
- subtotal
- shipping amount
- discount amount
- total
- shipping address
- billing address
- tracking info
- createdAt
- updatedAt

#### Order Item
Represents products purchased in an order.
- id
- orderId
- productId
- variantId
- quantity
- price snapshot
- size
- color

#### Payment
Represents payment records.
- id
- orderId
- provider
- provider transaction id
- amount
- status
- failure reason

#### Address
Represents saved shipping addresses.
- id
- userId
- name
- phone
- line1
- line2
- city
- state
- postal code
- country
- default flag

#### Review
Represents product feedback.
- id
- productId
- userId
- verified purchase flag
- rating
- title
- content
- createdAt

#### Coupon
Represents discounts or offers.
- id
- code
- discount type
- discount value
- min purchase amount
- active dates
- usage limit

#### Shipment / Fulfillment
Represents logistics and tracking.
- id
- orderId
- courier name
- tracking number
- tracking status
- estimated delivery
- shippedAt
- deliveredAt

#### Subscription / Membership
Future-facing object for personalization and premium services.
- id
- userId
- status
- billing cycle
- benefits tier
- personalization profile
- active since

#### AI Recommendation Profile
Future object for style personalization.
- userId
- size preferences
- style preferences
- fit preferences
- color preferences
- outfit history
- recommendation history

### Relationship expectations
- A **User** can have multiple **Orders**, **Addresses**, **Reviews**, and **Wishlist** entries.
- A **Product** can have multiple **Variants**, **Images**, **Reviews**, and can belong to one or more merchandising categories/collections.
- A **Cart** can contain multiple **Cart Items**.
- An **Order** contains multiple **Order Items** and may have one associated **Payment** and one or more fulfillment records.
- A **Product Variant** belongs to exactly one Product.
- A **Review** should ideally be tied to verified purchase behavior.


## 6) Design / UX Direction

### Overall style direction
The design direction is:
- rich,
- professional,
- everyday-friendly,
- calm,
- neutral,
- premium without feeling flashy.

### Brand and inspiration notes
Design inspiration comes from:
- Airbnb
- Outdoorsy
- Patagonia
- Nike
- Uniqlo
- Everlane
- Lululemon

These references are not for direct copying, but for the underlying design principles:
- spacious layouts,
- strong hierarchy,
- premium photography,
- trust-building content,
- clean navigation,
- calm and approachable feel,
- modern commercial presentation.

### Typography and visual tone
The brand should feel:
- Friendly
- Minimal
- Luxury-adjacent but not true luxury
- Warm
- Modern

### Navigation preference
- Use a **mega menu**.
- Make browsing intuitive, especially for categories, collections, and gender-specific sections.
- Navigation should help users quickly find men’s, women’s, seasonal, office wear, and casual products.

### Photography preference
- **Lifestyle-first photography** is the primary visual style.
- Product visuals should still be clear enough to support purchase decisions.
- Use realistic dummy clothing images for reference.
- Avoid generic or low-quality stock imagery.
- Maintain consistent photography aspect ratios.

### Homepage priorities
The homepage should emphasize:
1. Story
2. Collections
3. Offers should not dominate the first impression
4. Reviews
5. Categories
6. Products
7. Brand reinforcement

### Emotional goals
The site should make users feel:
- This brand understands my style.
- This is not fast fashion noise.
- This is comfortable and premium enough for my everyday life.
- I can trust the quality.
- I want to come back.
- I never have to wonder what to wear.

### Homepage structure direction
A suggested homepage flow:
- Hero with brand promise
- Brand promise / value statement
- Featured collection
- Why we exist
- Built for professionals
- Best sellers
- How we design / quality promise
- Customer stories / reviews
- Wardrobe philosophy
- Newsletter
- Footer

### Product page priorities
On product pages, the most important conversion drivers are ranked as:
1. Images
2. Reviews
3. Material
4. Returns
5. Fit guide
6. Delivery
7. Story
8. Styling suggestions

### Storytelling and brand copy
The site should not speak like a generic ecommerce catalog. It should speak like a brand with a perspective.

Example tone direction:
- “Designed for everyday confidence.”
- “Quality that earns its place in your wardrobe.”
- “Pieces you’ll reach for every day.”
- “Comfortable and sustainable office wear for the right price.”

### Visual and interaction style
- Premium-level motion, but subtle.
- Avoid flashy, distracting motion.
- Aim for Apple-like refinement in transitions and microinteractions.
- Interactions should feel polished, smooth, and responsive.

### Layout preferences
- Clean spacing.
- Strong visual hierarchy.
- Large hero sections.
- Trust-building content blocks.
- Product grids that are scannable and responsive.
- Easy-to-read information hierarchy on product detail pages.

### Content style for About / brand story
The brand story should be written collaboratively and should express that Arclane Apparel is a digital-first lifestyle brand helping professionals build a timeless wardrobe through thoughtful essentials.

### Homepage copy philosophy
Avoid making discounts the hero message. Don’t train customers to wait for sales. Lead with:
- Quality
- Comfort
- Fit
- Sustainability
- Everyday versatility

Offers can appear later in the journey if needed.


## 7) Integrations

### Confirmed integrations
- Clerk for authentication
- Razorpay for payments
- Cloudinary for images/media
- Resend for transactional email
- Vercel Analytics for analytics
- Sentry for monitoring/error tracking
- Logistics / shipping provider integration for shipment tracking and fulfillment

### Expected integration needs
- Authentication across email, Google, and phone login
- Payment handling for Indian users through Razorpay
- Shipping and logistics integration for order fulfillment and tracking
- Email notifications for order confirmation, shipping updates, and account actions
- Image upload and delivery for product photography and lifestyle assets

### Future integration possibilities
- AI recommendation engine
- AI stylist / wardrobe advisor
- Subscription engine / membership perks
- Mobile app backend
- Activity / awareness program tracking


## 8) Constraints & Requirements

### Timeline
- Target build window: **2 months**

### Priority level
- Primary purpose: **Agency showcase**
- Secondary purpose: **Real business**
- Also valuable for: **Learning** and **Portfolio**

### Platform requirement
- Web application first
- Must be responsive across screen sizes
- Mobile-first behavior is important even if a mobile app is planned later

### Performance requirements
The site must be:
- fast,
- responsive,
- production-ready,
- and optimized for conversion.

Desired performance goals:
- strong Lighthouse scores
- optimized bundle size
- image optimization
- server-rendered content where appropriate
- minimal client-side overhead

### Business requirements
- Support returning customers strongly
- Build trust and long-term relationship behavior
- Optimize for repeat visits, not just first conversion
- Build a brand identity that supports a loyal audience

### Product constraints
- MVP should remain realistic
- Do not overbuild features that belong in future phases
- Avoid unnecessary complexity
- Keep the application focused on the clothing brand and the shopping journey

### Security and compliance considerations
- Secure authentication
- Protected routes for customers and staff
- Proper validation for all user input
- Safe handling of payment and order data
- Reasonable privacy/security practices for production usage

### Commercial constraints
- Free shipping threshold should be **₹799**
- Returns window should be **15 days**
- Guest checkout should be available
- Guest users should be able to track orders using order ID


## 9) Open Questions / Decisions Still Pending

### Product and brand questions
- Final wording of the public brand positioning statement
- Exact final copy for the About page / story sections
- Whether sustainability is a core functional pillar or a strong brand value with selected practices
- Whether the brand tone should lean more premium, more warm, or more minimalist in the final UI copy

### Product catalog questions
- Exact number of categories and subcategories at launch beyond the initial set
- Which products specifically are in the 80-product MVP catalog
- How deep seasonal collections should go in phase 1
- Whether bundles are only curated collections or also purchasable product bundles

### Future-feature questions
- Subscription structure and naming
- Whether the future “subscription” is actually a paid membership, a loyalty program, or a personalization service
- AI Stylist scope and interaction model
- Whether the mobile app is a shopping app, subscription app, or shopping + community app

### Operational questions
- Which logistics provider or aggregation service to use
- What level of staff permissions the admin system needs
- What fulfillment statuses should be exposed to customers
- Whether returns are self-service or managed by staff

### Technical questions
- Final internal folder conventions
- Exact schema naming conventions
- Whether order tracking is implemented via internal status only or external courier API integration
- Whether search will remain basic keyword search in MVP or later become indexed/faceted search


## 10) Everything Else Worth Knowing

### Business positioning summary
Arclane Apparel should be treated as:
- Affordable premium everyday clothing
- Accessible premium, not true luxury
- Clothing designed for professionals who want comfort, sustainability, and timeless style at the right price

### Brand promise summary
Arclane’s promise is:
- Comfortable
- Sustainable
- Minimal
- Office-friendly
- Premium-feeling
- Fairly priced
- Designed for everyday confidence

### Customer journey philosophy
The website should not feel like a generic product catalog. It should feel like a guided journey:
- Discover
- Trust
- Explore
- Compare
- Feel confident
- Purchase
- Return again

### What the site should not feel like
It should not feel like:
- fast fashion noise,
- overly flashy luxury branding,
- cluttered ecommerce,
- discount-led shopping,
- or a generic template site.

### Return customer strategy
Because repeat customers are a top priority, the product should support:
- trust,
- quality perception,
- product discoverability,
- wardrobe-building behavior,
- and long-term brand affinity.

### Important recommendation retained from discovery
The strongest summary of the product direction is:

> Arclane Apparel is not just an online clothing store. It is a digital-first lifestyle brand that helps professionals build a timeless wardrobe through thoughtfully designed essentials that balance comfort, quality, and simplicity.

### Suggested future differentiation ideas
If implemented later, the brand could stand out through:
- wardrobe builder tools,
- outfit suggestions,
- sustainability storytelling,
- care instructions,
- curated collections for professionals,
- and personalized style guidance.

### AI / implementation approach
Build this like a real product, not just a demo:
- product strategy first,
- design system second,
- architecture third,
- engineering fourth,
- quality fifth.

Keep scope under control. Build only what supports the business goals and customer experience.
