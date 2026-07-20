# Test Cases — Arclane MVP

## Critical flows

### 1. Browse products
- Open homepage
- Navigate to collection
- Open PLP
- Open PDP

Expected:
- Pages load correctly
- Navigation is clear
- Product data is displayed

### 2. Add to cart
- Open PDP
- Select size/color
- Add item to cart

Expected:
- Cart updates
- Item appears with correct variant and price

### 3. Guest checkout
- Open cart
- Proceed to checkout
- Enter address
- Pay with Razorpay
- Confirm order

Expected:
- Payment verifies
- Order is created
- Confirmation displays order ID

### 4. Authentication
- Sign in with email or Google
- Visit dashboard

Expected:
- Session is active
- Protected pages show user data only

### 5. Wishlist
- Save product
- Open wishlist
- Remove product

Expected:
- Wishlist persists for signed-in user
- State updates correctly

### 6. Reviews
- Read reviews on PDP
- Submit review (if eligible)

Expected:
- Reviews render correctly
- Moderation state is respected

### 7. Admin
- Sign into admin
- Edit product
- Update inventory
- Update order status

Expected:
- Permissions enforced
- Changes persist
- Actions are visible in logs if implemented

## Non-functional checks
- Mobile responsiveness
- Keyboard navigation
- Contrast and accessibility
- Image performance
- Load speed
- SEO metadata presence
- Error handling behavior
