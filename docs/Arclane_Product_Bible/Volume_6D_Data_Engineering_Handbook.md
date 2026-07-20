# Arclane Product Bible — Volume VI-D
# Data Engineering Handbook

## 6-D.1 Purpose of this volume

This volume defines how Arclane should model, structure, protect, and evolve its data.

If Volume VI-A defined the system architecture, Volume VI-B defined the frontend engineering handbook, and Volume VI-C defined the backend engineering handbook, then this volume defines the data engineering standards that hold the product together.

This document answers:
- What is the data philosophy for Arclane?
- Which entities should exist?
- How should data relationships be modeled?
- What must be immutable?
- How should historical records behave?
- How should Prisma and PostgreSQL be structured?
- How should future features like Wardrobe Builder, Arclane Circle, and AI Stylist be supported?
- How do we keep the data model accurate, extensible, and AI-friendly?

The goal is a data layer that is:
- business-driven,
- reliable,
- auditable,
- performant,
- and ready to grow with the product.

---

## 6-D.2 Data philosophy

### Core principle
Data should model the business, not the UI.

### Data mission
The data layer should preserve the truth of:
- products,
- customers,
- orders,
- payments,
- inventory,
- reviews,
- membership,
- wardrobe relationships,
- and future AI behavior.

### Data priorities
1. Correctness
2. Referential integrity
3. Auditability
4. Performance
5. Extensibility
6. Maintainability
7. AI friendliness

### What data architecture should do
- capture real business entities
- avoid duplicated truth
- support predictable relationships
- preserve historical facts
- make reporting and operations possible
- support future features without a rewrite

### What it should not do
- mirror the UI too closely
- store random denormalized data without purpose
- allow ambiguous ownership
- ignore historical accuracy
- hide meaning in generic blobs when structured data is better

---

## 6-D.3 Data model principles

### Principle 1: One entity, one owner
Every major piece of data should have a clear owner.

### Principle 2: Use stable identifiers
Use UUIDs or similarly stable identifiers for primary keys and public references where appropriate.

### Principle 3: Keep historical truth intact
Important business events should be preserved as historical records.

### Principle 4: Separate current state from event history
Current state is not the same as history.
For example:
- a product price today is not the same as the price at purchase time
- order status today is not the same as the full order lifecycle

### Principle 5: Normalize where it matters
Normalize data where it improves correctness and maintainability.
Denormalize only with intention.

### Principle 6: Design for future expansion
The model should support future features like:
- AI Stylist
- Arclane Circle
- Wardrobe Builder
- multi-warehouse operations
- loyalty logic
- and future analytics

---

## 6-D.4 Core entity map

### Identity and access
- User
- Profile
- Role
- Session / Authentication identity

### Customer and account
- Address
- Wishlist
- Saved Preferences
- Wardrobe Preferences

### Catalog
- Product
- Variant
- Product Image
- Category
- Collection
- Material
- Tag
- Size
- Color

### Commerce
- Cart
- CartItem
- Order
- OrderItem
- Payment
- Coupon
- GiftCard
- Refund
- Return

### Operations
- Inventory
- Warehouse
- Fulfillment
- Shipment
- Notification

### Experience and trust
- Review
- Review Image
- Recently Viewed
- Search History
- Support Ticket (future if needed)

### Membership and future growth
- Arclane Circle
- Subscription
- Benefits
- Reward Points
- Entitlements

### AI and personalization
- Style Profile
- AI Conversation
- Outfit Recommendation
- Capsule Wardrobe
- Outfit Set
- Recommendation Feedback

### Analytics
- Event
- Product View
- Collection View
- Add to Cart
- Checkout Started
- Purchase
- Search Event
- Wishlist Event

---

## 6-D.5 PostgreSQL design standards

### Database choice
Use PostgreSQL as the primary relational database.

### Why PostgreSQL
It supports:
- relational integrity,
- transactional safety,
- flexible querying,
- strong indexing,
- and long-term maintainability.

### Table design principles
- use clear singular or consistently plural naming
- avoid ambiguous column names
- keep foreign keys explicit
- store timestamps consistently
- prefer stable references for public-facing data

### Primary key strategy
Use UUID primary keys for most tables.

### Foreign key strategy
Use explicit foreign keys for real business relationships:
- product -> variants
- product -> images
- order -> order items
- user -> addresses
- user -> wishlist
- user -> reviews

### Constraint strategy
Use constraints where they prevent real errors:
- unique constraints
- foreign key constraints
- check constraints
- not-null constraints
- enum restrictions where useful

### Index strategy
Index columns that are frequently used for:
- lookup
- filtering
- joins
- search
- order tracking
- ownership checks

### PostgreSQL rule
Do not over-index without evidence.
Every index should have a reason.

---

## 6-D.6 Prisma modeling standards

### Prisma purpose
Prisma is the data modeling and access layer for the MVP.

### Prisma goals
- type-safe schema definitions
- clear relationships
- maintainable migrations
- readable data access

### Prisma structure principles
- organize models clearly
- group related enums and models logically
- keep relation names meaningful
- use consistent timestamp fields
- avoid overcomplicated schema tricks

### Prisma rule
The Prisma schema should read like a business document, not just code.

### Migration rule
Schema changes should always be intentional and documented.

### Seed strategy
The seed process should support:
- realistic product data
- collections
- categories
- sample users
- sample orders
- reviews
- and demonstration data for design/testing purposes

---

## 6-D.7 Identity and account data model

### User
Represents the authenticated person or staff account.

#### Core fields
- id
- name
- email
- phone
- role
- auth provider reference
- createdAt
- updatedAt

### Profile
Stores shopping and preference-related metadata.

#### Possible fields
- userId
- default size preferences
- style preferences
- fit preferences
- wishlist settings
- membership state
- createdAt
- updatedAt

### Role
Defines what the user can do.

#### Minimum roles
- guest
- customer
- staff
- admin

### Identity rule
Authentication identity should stay separate from shopping preferences where it improves clarity.

---

## 6-D.8 Product catalog data model

### Product
Represents the core clothing item.

#### Core fields
- id
- name
- slug
- description
- story / brand copy
- base price
- compare-at price
- active status
- featured status
- sustainability flags
- care notes
- category relation
- collection relation
- audience relation
- createdAt
- updatedAt

### Variant
Represents size, color, and material combinations.

#### Core fields
- id
- productId
- sku
- size
- color
- material
- stock quantity
- price override if needed
- active status

### Product Image
Represents visual assets for a product.

#### Core fields
- id
- productId
- url
- alt text
- sort order
- type (hero, gallery, lifestyle)

### Category
Represents a navigational and merchandising group.

### Collection
Represents a curated merchandising group.

### Material
Represents fabric or composition data.

### Tag
Represents flexible descriptors.

### Size
Represents standardized fit options.

### Color
Represents product color variations.

### Catalog rule
The catalog should be modeled so that a single product can appear in multiple brand, merchandising, and wardrobe contexts without duplicating the product record.

---

## 6-D.9 Taxonomy and relationship model

### Taxonomy philosophy
The taxonomy should help customers think in wardrobe terms.

### Main axes
- audience
- category
- collection
- occasion
- fit
- material
- size
- color
- wardrobe role

### Wardrobe role examples
- core essential
- layering piece
- outfit anchor
- seasonal piece
- statement basic

### Relationship types
- One product to many variants
- One product to many images
- Many products to one collection
- Many products to many tags
- Many products to many wardrobe suggestions
- Many users to many saved products via wishlist items

### Taxonomy rule
The data model should support both browsing and future recommendation systems.

---

## 6-D.10 Cart data model

### Cart
Represents a temporary or persistent shopping container.

#### Core fields
- id
- userId nullable
- sessionId
- createdAt
- updatedAt
- expiresAt if needed

### CartItem
Represents an item inside a cart.

#### Core fields
- id
- cartId
- productId
- variantId
- quantity
- price snapshot
- createdAt
- updatedAt

### Cart principles
- carts should remain consistent even if the product catalog changes
- cart totals should be recalculated server-side
- variants should be validated against current availability

### Cart rule
The cart is not the source of truth for product pricing or inventory.

---

## 6-D.11 Order data model

### Order
Represents a confirmed purchase.

#### Core fields
- id
- public order reference
- userId nullable for guest
- order status
- payment status
- subtotal snapshot
- discount snapshot
- shipping snapshot
- tax snapshot if applicable
- total snapshot
- shipping address snapshot
- billing address snapshot
- createdAt
- updatedAt

### OrderItem
Represents items purchased in the order.

#### Core fields
- id
- orderId
- productId
- variantId
- quantity
- price snapshot
- size snapshot
- color snapshot
- material snapshot if relevant

### Order principle
Orders must preserve historical truth even if product data changes later.

### Order rule
Do not rely on live product data to reconstruct the original purchase record.

---

## 6-D.12 Payment data model

### Payment
Represents the payment record linked to an order.

#### Core fields
- id
- orderId
- provider
- provider payment reference
- amount
- currency
- payment status
- failure reason if any
- createdAt
- updatedAt

### Payment rule
The payment record should support verification, reconciliation, and support workflows.

### Payment integrity principle
A payment should be traceable and auditable.

---

## 6-D.13 Shipping and fulfillment data model

### Shipment
Represents delivery tracking and fulfillment details.

#### Core fields
- id
- orderId
- courier name
- tracking number
- tracking status
- estimated delivery
- shippedAt
- deliveredAt
- createdAt
- updatedAt

### Fulfillment
Represents internal or operational handling of the order.

#### Possible fields
- orderId
- fulfillment status
- warehouse
- pick-pack stage
- dispatch stage
- delivered stage

### Shipping principle
Shipping data should support both customer visibility and operational tracking.

### Shipping rule
The system should be able to show simple tracking to the customer while keeping operational details internal where needed.

---

## 6-D.14 Inventory data model

### Inventory
Represents available stock for sellable variants.

#### Core fields
- variantId
- warehouseId if applicable
- onHand quantity
- reserved quantity
- available quantity
- reorder threshold
- last updated

### Inventory principle
Inventory must help prevent overselling.

### Inventory rule
Stock availability should be validated before order confirmation.

### Inventory evolution
The model should be able to support:
- one warehouse today
- multiple locations later
- and more advanced reservation logic in future versions

---

## 6-D.15 Wishlist data model

### Wishlist
Represents a user’s saved product intent.

#### Core fields
- id
- userId
- share token if applicable
- createdAt
- updatedAt

### WishlistItem
Represents a saved product or variant.

#### Core fields
- id
- wishlistId
- productId
- variantId if needed
- createdAt

### Wishlist principle
Wishlist data is important for retention, sharing, and future recommendation features.

---

## 6-D.16 Review data model

### Review
Represents customer feedback on products.

#### Core fields
- id
- productId
- userId
- rating
- title
- content
- verified purchase flag
- moderation state
- createdAt
- updatedAt

### ReviewImage
Optional supporting media for reviews.

### Review principle
Verified purchase reviews should be prioritized for trust.

### Review rule
The review system should resist abuse and support moderation.

---

## 6-D.17 Coupon and promotion data model

### Coupon
Represents promotional or discount logic.

#### Core fields
- id
- code
- discount type
- discount value
- usage limit
- active window
- minimum cart value if needed
- status

### GiftCard
Represents prepaid value or future gifting.

#### Core fields
- id
- code
- balance
- status
- expiration if applicable

### Promotion principle
Promotions should be structured and auditable.

### Promotion rule
Discount logic should be validated server-side.

---

## 6-D.18 Membership and loyalty data model

### Arclane Circle
Represents the membership / relationship layer.

#### Core fields
- id
- userId
- membership status
- tier if applicable
- start date
- renewal date if applicable
- benefit state

### Subscription
Represents a future paid or recurring relationship model if Arclane Circle evolves that way.

#### Core fields
- id
- userId
- status
- plan
- billing cycle
- renewal date
- createdAt
- updatedAt

### Benefits
Represents entitlements.

#### Example benefits
- early access
- premium delivery
- wardrobe guidance
- care reminders
- future concierge or style support

### Loyalty principle
The membership model should remain flexible enough to evolve from a simple community layer to a more formal subscription model if needed.

---

## 6-D.19 Wardrobe Builder data model

### Wardrobe Builder
Represents curated outfit logic and compatibility.

#### Core data concepts
- Outfit
- OutfitItem
- OutfitCollection
- CapsuleWardrobe
- UseCase
- Occasion
- WardrobeRole

### Wardrobe principle
The system should model outfits as structured data, not just as marketing suggestions.

### Wardrobe Builder rule
Wardrobe Builder should be able to connect:
- products,
- colors,
- sizes,
- collections,
- and intended use cases.

### Future value
This data model can later support:
- recommendations,
- AI styling,
- outfit planning,
- and membership value.

---

## 6-D.20 AI and personalization data model

### Style Profile
Stores customer preferences relevant to future personalization.

#### Core fields
- userId
- fit preferences
- color preferences
- material preferences
- occasion preferences
- size preferences
- wardrobe history

### AI Conversation
Stores future style interaction history if needed.

### OutfitRecommendation
Stores system-generated suggestions.

### RecommendationFeedback
Stores whether a recommendation was useful.

### AI data principle
AI data should be structured enough to support recommendations without making the core product dependent on AI.

---

## 6-D.21 Analytics data model

### Event
Represents a trackable product or customer action.

#### Example event types
- product view
- collection view
- add to cart
- checkout started
- purchase completed
- search query
- wishlist action
- review submitted

### Analytics principle
Analytics should help improve the product, not just report activity.

### Event rule
Events should be structured, consistent, and privacy-aware.

---

## 6-D.22 Retention and lifecycle policy

### Principle
Not all data should be treated the same over time.

### Retention examples
- Orders: retain long term
- Payments: retain long term
- Inventory history: retain as needed for operations
- Cart sessions: expire after inactivity
- Analytics events: retain according to policy
- Search history: retain according to privacy and utility needs
- Support artifacts: retain according to service and legal requirements

### Lifecycle rule
Important business records should be durable.
Temporary operational data should be allowed to expire.

---

## 6-D.23 Auditability and history

### Audit principle
The system should be able to explain what happened.

### Audit-friendly records
- order snapshots
- payment history
- shipment changes
- membership changes
- moderation actions
- inventory movements if tracked

### Audit rule
For meaningful business events, keep enough history to answer support and operations questions later.

---

## 6-D.24 Soft delete and archival strategy

### Soft delete principle
Some records may be better archived than destroyed.

### Examples
- products
- reviews
- support records
- certain membership records

### Hard delete use cases
Use hard delete only when:
- privacy requires it,
- the data is truly temporary,
- or legal policy allows it safely.

### Archive rule
The system should preserve historical integrity while allowing cleanup where appropriate.

---

## 6-D.25 Indexing strategy

### Indexing principle
Indexes should support the product’s most common read and lookup patterns.

### Likely index candidates
- user email
- order reference
- product slug
- category slug
- collection slug
- SKU
- payment reference
- tracking number
- wishlist owner
- review product reference

### Index rule
Every index should be tied to a real query pattern or integrity need.

---

## 6-D.26 Query performance principles

### Query performance principle
The schema should support fast and clear queries.

### Query rules
- avoid unnecessary joins in critical paths
- paginate large lists
- fetch only required columns when appropriate
- precompute or cache when justified
- avoid N+1 patterns where possible

### Data rule
Good schema design reduces query pain later.

---

## 6-D.27 Backup and recovery posture

### Backup principle
The business should not depend on accidental data survival.

### Backup posture
- regular backups
- restore testing
- migration safety
- controlled schema changes

### Recovery rule
The team should be able to restore critical data with confidence.

---

## 6-D.28 Security and privacy principles

### Security principle
The database stores business truth and sensitive customer information.

### Data protection goals
- protect personal data
- protect order data
- protect payment references
- protect internal operational data
- protect membership state

### Privacy principle
Store only what the business needs and treat customer data carefully.

### Security rule
Database access should be limited to trusted server-side code and protected workflows.

---

## 6-D.29 AI-friendly data rules

### AI should
- respect model boundaries
- preserve relationships
- maintain naming consistency
- update migrations carefully
- understand snapshots versus live data

### AI should not
- rename fields casually,
- add duplicated truth,
- break historical records,
- or model business entities like UI objects.

### AI rule
If AI changes the schema, it must preserve the business meaning of the data.

---

## 6-D.30 Current, evolution, and rationale

### Current (MVP)
- PostgreSQL relational schema
- Prisma models
- clearly defined core commerce entities
- snapshot-based orders
- basic inventory
- wishlist and reviews
- room for membership and AI growth

### Evolution
- multi-warehouse support
- deeper recommendation models
- richer analytics
- AI Stylist interaction data
- loyalty and membership expansion

### Decision rationale
This data model supports the current product without blocking future product growth.

---

## 6-D.31 Data engineering summary

The Arclane data layer should represent the business accurately, safely, and in a way that is easy to evolve.

It should preserve trust, enable operations, and power future product intelligence.

---

## 6-D.32 Closing statement

Good data architecture is invisible when it works well.

It quietly powers the product, preserves the truth, and makes future features possible.

This volume ensures Arclane can grow without losing the integrity of its data.
