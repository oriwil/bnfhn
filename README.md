# EaaS Web (Next.js + Tailwind)

A production-ready scaffold for the Equipment-as-a-Service web application.

## Features
- Catalog browse & filters (SSR App Router)
- Equipment detail pages
- KYC upload (mocked; writes to /tmp)
- Checkout with schedule/calendar picker, address autocomplete (stub)
- Subscription creation (mocked Razorpay/Cashfree session)
- Admin dashboard with basic analytics (mocked)
- API routes under `/app/api/*`

## Getting Started
```bash
pnpm i
pnpm dev
# or: npm i && npm run dev
```

Open http://localhost:3000

## Environment Variables
Create `.env.local` if needed:
```
# For future integrations
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
CASHFREE_CLIENT_ID=
CASHFREE_CLIENT_SECRET=
MAPS_PROVIDER=google # or mapbox
MAPS_API_KEY=
```

## Hardening & Next Steps
- Wire Auth (Auth0/Firebase JWT) via middleware and protect `/admin`.
- Replace mock DB with real API (Node/Express) & Postgres.
- Upload KYC to S3 with server-side encryption; store metadata in DB.
- Integrate Razorpay/Cashfree subscriptions and webhooks.
- Connect logistics adapters (ShipRocket/Delhivery) via server actions or backend service.
- Add automated tests (Playwright for E2E, Jest/RTL for unit tests).
- Add Swagger/OpenAPI if exposing a separate backend service.

## License
MIT
