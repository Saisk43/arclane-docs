# API Contract Outline — Arclane MVP

## Principles
- Keep endpoints minimal.
- Use server actions where direct form submission is simpler.
- Use route handlers for webhooks and external integrations.
- Validate all inputs with Zod.
- Return consistent error structures.

## Core domains
- Auth
- Catalog
- Collections
- Search
- Cart
- Orders
- Wishlist
- Reviews
- Admin
- Returns

## Example response shape
```json
{
  "success": true,
  "data": {},
  "error": null
}
```

## Example error shape
```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input"
  }
}
```

## Required actions/endpoints
### Catalog
- Get collections
- Get collection details
- Get product listing
- Get product details
- Search products

### Cart
- Create cart
- Add item
- Update quantity
- Remove item
- Apply coupon

### Checkout
- Start checkout
- Create payment intent / payment session
- Confirm order
- Verify payment

### Orders
- Get order history
- Get order details
- Track shipment

### Wishlist
- Add item
- Remove item
- Get wishlist
- Share wishlist

### Admin
- Create / update / deactivate product
- Update inventory
- Update order status
- Moderate review

### Webhooks
- Razorpay payment events
- Shipping status events
- Email delivery events

## Security rules
- Authenticate sensitive endpoints.
- Authorize ownership.
- Verify webhook signatures.
- Do not trust client price totals.
- Do not trust client order success states.
