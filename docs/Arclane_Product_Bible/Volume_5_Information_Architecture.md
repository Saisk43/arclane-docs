# Arclane Product Bible — Volume V
# Information Architecture

## 5.1 Purpose of this volume

This volume defines the information architecture of Arclane Apparel.

It explains how the product is organized, how users move through the site, how content relates to content, and how the navigation structure supports the brand, the customer journey, and the business.

If Volume 0 defines the founding philosophy, Volume I defines product strategy, Volume II defines brand strategy, Volume III defines customer experience, and Volume IV defines design language, then Volume V defines the structure that holds the entire experience together.

This document answers:
- How should the website be organized?
- How should users find products and content?
- What is the hierarchy of pages?
- How should categories and collections relate?
- How should search, navigation, and breadcrumbs work?
- How should admin and customer areas be structured?
- How should URLs and content relationships be designed?
- How should the site scale without becoming chaotic?

The goal is not just to make the site navigable.
The goal is to make the brand feel coherent, calm, and easy to explore.

---

## 5.2 Information architecture philosophy

### Core principle
Arclane should organize information in a way that helps customers think less, not more.

### IA philosophy
The product should feel:
- intuitive,
- calm,
- predictable,
- and purposeful.

The architecture should support the brand philosophy of:
- comfort,
- simplicity,
- trust,
- and intentional wardrobes.

### IA design priorities
1. Findability
2. Clarity
3. Relationship structure
4. Scalability
5. SEO support
6. Brand alignment

### What good IA does
Good IA makes it easy for a customer to:
- understand where they are,
- know what is available,
- compare options,
- and return later without confusion.

### What bad IA does
Bad IA creates:
- clutter,
- duplicate paths,
- inconsistent naming,
- unclear page relationships,
- and unnecessary cognitive load.

---

## 5.3 Site structure overview

Arclane should be structured around the way people actually shop for wardrobe essentials.

### Primary structure
- Home
- Men
- Women
- Collections
- Products
- Wardrobe Builder
- Wishlist
- Cart
- Checkout
- Account
- Help
- About
- Sustainability
- Arclane Circle

### Secondary structure
- Category pages
- Seasonal pages
- Product detail pages
- Reviews
- Order tracking
- Returns
- Shipping information
- Customer support
- Admin tools

### Structure principle
The site should feel like a curated retail experience, not a raw database of products.

---

## 5.4 Public sitemap

### Core public pages
- Home
- Men
- Women
- Collections
- Product detail pages
- Wardrobe Builder
- Wishlist
- About
- Sustainability
- Arclane Circle
- Help / Support
- Shipping & Returns
- Order Tracking
- FAQ
- Contact

### Marketing / brand pages
- Why We Exist
- How We Design
- Quality Promise
- Built for Professionals
- Customer Stories
- Wardrobe Philosophy

### Seasonal / campaign pages
- Summer Collection
- Monsoon Collection
- Winter Collection
- Travel Collection
- Office Wear
- Must Casuals
- Gen Z Collection

### Commerce pages
- Cart
- Checkout
- Payment confirmation
- Order confirmation

### Customer account pages
- Sign in
- Sign up
- Profile
- Orders
- Saved addresses
- Wishlist
- Track order

---

## 5.5 Product taxonomy

### Taxonomy philosophy
The taxonomy should help users browse the catalog in a logical and wardrobe-friendly way.

### Primary product dimensions
- Gender / audience
- Category
- Collection
- Occasion
- Material
- Size
- Color

### Main audience groups
- Men
- Women

### Main category types
- Shirts
- T-Shirts
- Pants
- Jeans
- Tops
- Dresses
- Kurtas
- Outerwear
- Accessories (future)

### Collection types
- Office Wear
- Must Casuals
- Gen Z Collection
- Summer
- Monsoon
- Winter
- Travel

### Additional logical dimensions
- Fit
- Material
- Season
- Use case
- Wardrobe role

### Taxonomy rule
The taxonomy should help customers think in wardrobe terms, not inventory terms.

---

## 5.6 Product grouping strategy

Arclane should organize products in more than one useful way.

### Grouping methods
1. **By category**
   - Shirts
   - Pants
   - Dresses

2. **By collection**
   - Office Wear
   - Travel
   - Winter

3. **By use case**
   - Work
   - Casual
   - Travel
   - Everyday

4. **By wardrobe role**
   - Core essentials
   - Statement basics
   - Layering pieces
   - Outfit builders

5. **By future recommendations**
   - Wardrobe Builder suggestions
   - AI Stylist suggestions

### IA principle
A product should be easy to find whether the customer thinks in terms of:
- what it is,
- when to wear it,
- or how it fits into a wardrobe.

---

## 5.7 Navigation architecture

### Primary navigation
The header should focus on the highest-value paths:
- Men
- Women
- Collections
- Wardrobe Builder
- Search
- Wishlist
- Cart
- Account

### Secondary navigation
The footer and supporting menus should expose:
- About
- Sustainability
- Help
- Shipping & Returns
- Order Tracking
- Arclane Circle
- Contact

### Mega menu
A mega menu is appropriate because the catalog is structured and the brand is curated.

#### Mega menu purpose
It should help users quickly navigate:
- Men
- Women
- Categories
- Collections
- Seasonal capsules
- Office wear
- Casual wear

#### Mega menu rule
The menu should feel organized, not crowded.

### Mobile navigation
The mobile nav should be:
- simple,
- shallow,
- and easy to return from.

### Navigation rule
The customer should always know:
- where they are,
- where they can go,
- and how to get back.

---

## 5.8 Information hierarchy principles

### Hierarchy rule 1
The homepage should lead with brand meaning before product depth.

### Hierarchy rule 2
Collection pages should show curation before volume.

### Hierarchy rule 3
Product pages should show trust and confidence before secondary detail.

### Hierarchy rule 4
Administrative tools should not interfere with customer-facing clarity.

### Hierarchy rule 5
The site should support exploration without creating confusion.

---

## 5.9 URL architecture

### URL philosophy
URLs should be:
- readable,
- consistent,
- SEO-friendly,
- and predictable.

### Suggested conventions
- /men
- /women
- /collections
- /collections/office-wear
- /collections/summer
- /product/[slug]
- /wardrobe-builder
- /wishlist
- /about
- /sustainability
- /arclane-circle
- /help
- /shipping-returns
- /order-tracking
- /account
- /account/orders

### URL rules
- Use lowercase.
- Use hyphens instead of spaces.
- Avoid unnecessary query-based URLs for important pages when clean static paths are possible.
- Keep URLs stable for SEO.

### URL hygiene
URL naming should reflect user mental models and content hierarchy.

---

## 5.10 Breadcrumb architecture

### Breadcrumb purpose
Breadcrumbs should help users understand where they are in the structure and how to navigate upward.

### Breadcrumb use cases
- product pages
- category pages
- collection pages
- help articles
- admin sections

### Breadcrumb rule
Breadcrumbs should reflect actual hierarchy, not just a visual convenience.

### Example
Home > Women > Office Wear > Product Name

### IA benefit
Breadcrumbs help both users and search engines understand the structure of the site.

---

## 5.11 Search architecture

### Search role
Search should support discovery when users know what they want.

### Search behavior
Search should help with:
- product names
- categories
- collections
- use cases
- material-related queries

### Search expectation for MVP
Keyword search is sufficient initially.

### Search result structure
Search results should display:
- relevant products first,
- with support for collection and category filtering.

### Search UX principles
- fast
- predictable
- simple
- relevant
- not overloaded

### Search architecture rule
Search is a utility layer, not the core brand story.

---

## 5.12 Filter architecture

### Filter philosophy
Filters should help users narrow the catalog without feeling overwhelmed.

### Recommended filters
- Price
- Size
- Color
- Material
- Review
- Collection
- Occasion
- Category

### Filter design principle
Filters should be:
- easy to understand,
- easy to apply,
- easy to clear,
- and easy to combine.

### Filter rule
The user should never feel trapped by filters.

---

## 5.13 Sorting architecture

### Sorting purpose
Sorting should support customer intent.

### Recommended sorting options
- Featured
- Newest
- Price low to high
- Price high to low
- Top rated

### Sorting rule
Sorting must be predictable and stable.

---

## 5.14 Content architecture

### Content types
Arclane will have several distinct content types:

#### Brand content
- Why We Exist
- How We Design
- Brand Story
- Quality Promise

#### Product content
- Product detail pages
- Product care
- Fit guide
- Material details
- Reviews

#### Merchandising content
- Collections
- Seasonal pages
- Wardrobe Builder suggestions

#### Utility content
- Help
- Shipping & Returns
- Order Tracking
- FAQ
- Support

#### Relationship content
- Arclane Circle
- newsletters
- post-purchase communications
- care reminders

### Content rule
Each content type should have a clear purpose and placement in the hierarchy.

---

## 5.15 Page relationship model

### Home page relationship
The home page acts as the entry point and brand introduction.

### Collection page relationship
Collections are curated entry points into the catalog.

### Product page relationship
Product pages are decision pages.

### Help page relationship
Help content supports trust and reduces friction.

### Account page relationship
Account pages help returning customers manage their relationship with the brand.

### Admin page relationship
Admin pages should be logically separate from customer-facing experiences.

---

## 5.16 Customer relationship architecture

### Relationship layers
Arclane should support the customer relationship through:
- discovery
- purchase
- repeat visits
- wishlist saving
- wardrobe building
- community participation
- future AI assistance

### Relationship principle
The architecture should support the idea that customers are building a relationship with the brand, not just completing transactions.

---

## 5.17 Wardrobe Builder architecture

Wardrobe Builder is a content and product relationship system.

### What it connects
- products
- outfits
- categories
- collections
- occasions
- wardrobe roles

### Purpose
To help customers assemble useful combinations, not random single purchases.

### IA implication
Wardrobe Builder should sit alongside navigation and collections as a first-class discovery layer.

---

## 5.18 Arclane Circle architecture

### Arclane Circle purpose
Arclane Circle should sit in the product architecture as a relationship layer between commerce and loyalty.

### What it should connect
- customer profile
- purchase history
- benefits
- recommendations
- care reminders
- early access
- future personalization

### IA principle
Arclane Circle should feel like a membership system for people who care about their wardrobe.

---

## 5.19 Help and support architecture

### Support goals
Support content should be easy to find and calm to use.

### Support content should include
- shipping and returns
- order tracking
- size guide
- care guide
- contact support
- FAQs

### Support placement
Support should be accessible from:
- header
- footer
- checkout
- product pages
- order confirmation
- account area

### Support rule
Customers should not have to search deeply for help.

---

## 5.20 Account architecture

### Account areas
- Sign in
- Sign up
- Orders
- Saved addresses
- Wishlist
- Track order
- Profile

### Account principle
Account pages should help repeat customers move quickly and confidently.

### Guest-first architecture
The site should allow customers to complete a purchase before requiring account commitment.

---

## 5.21 Admin architecture

### Admin areas
- Dashboard
- Products
- Inventory
- Orders
- Customers
- Reviews
- Coupons
- Shipping
- Settings

### Admin principle
Admin architecture should be clean, separate, and easy to operate.

### Separation rule
The admin experience should be logically distinct from the customer experience.

---

## 5.22 SEO architecture

### SEO requirements
The site architecture should support:
- unique page URLs
- strong metadata
- canonical URLs
- structured data
- category hierarchy
- internal linking
- breadcrumb markup
- indexable product and collection pages

### SEO principle
A good information architecture is also good SEO architecture.

---

## 5.23 Internal linking strategy

### Internal linking goals
- guide discovery
- support related browsing
- strengthen SEO
- connect content to commerce
- help users move from trust to decision

### Linking examples
- Home -> Collections
- Collection -> Product
- Product -> Wardrobe Builder
- Product -> Related products
- Help -> Shipping & Returns
- Brand story -> Featured products

### Internal linking rule
Linking should feel helpful, not manipulative.

---

## 5.24 Feature hierarchy

### Must-have priority
1. Home
2. Collections
3. Product pages
4. Search
5. Filters
6. Cart
7. Checkout
8. Order tracking
9. Account
10. Help

### Future priority
- Wardrobe Builder
- Arclane Circle
- AI Stylist
- Sustainability deep pages
- Editorial content
- Mobile app expansion

### Hierarchy principle
Core commerce must remain easy to reach.

---

## 5.25 Content findability rules

The architecture should support multiple user intents:
- browsing by category
- browsing by collection
- searching by specific need
- reading about trust and quality
- managing orders after purchase

### Findability rule
A user should find the most relevant path in one or two obvious steps whenever possible.

---

## 5.26 Current, evolution, and rationale

### Current (MVP)
- Simple public sitemap
- Clear navigation hierarchy
- Category and collection structure
- Product and account architecture
- Help and trust pages

### Evolution
- More robust wardrobe-builder structure
- More advanced search and filters
- Better recommendation layers
- More editorial and community content

### Decision rationale
A clean information architecture makes the product easier to build, easier to understand, and easier to scale.

---

## 5.27 Information architecture summary

Arclane should feel organized, intentional, and easy to navigate.

The structure should help customers:
- understand the brand,
- find products quickly,
- build wardrobes deliberately,
- and return with confidence.

---

## 5.28 Closing statement

Information architecture is the hidden structure behind every good experience.

If the structure is clear, the brand feels calm.
If the structure is confusing, the brand feels chaotic.

This volume keeps Arclane coherent as it grows.
