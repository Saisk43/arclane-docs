# Deployment Guide — Arclane MVP

## Target platform
Vercel

## Primary services
- Neon PostgreSQL
- Clerk
- Razorpay
- Resend
- Object storage provider

## Deployment steps
1. Configure environment variables in Vercel.
2. Connect GitHub repository.
3. Run Prisma migrations.
4. Seed preview or staging data.
5. Verify auth, payments, and data fetching.
6. Deploy to preview.
7. Run smoke tests.
8. Promote to production after approval.

## Environment variables
- DATABASE_URL
- NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY
- CLERK_SECRET_KEY
- RAZORPAY_KEY_ID
- RAZORPAY_KEY_SECRET
- RESEND_API_KEY
- STORAGE_PROVIDER credentials
- NEXT_PUBLIC_SITE_URL

## Operational checklist
- Backup database
- Verify secrets
- Confirm webhooks
- Validate redirects
- Test checkout
- Test admin access
- Monitor logs

## Rollback rule
If a release breaks checkout, auth, or catalog browsing, rollback immediately.
