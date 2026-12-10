# Rewear — Source Code Template

Rewear is delivered as a self-hosted source-code starter for developers who want to build and operate an AI-assisted digital wardrobe product.

This is a software template, not a hosted service. Each purchaser must configure and pay for their own hosting, database, AI provider, authentication provider, email delivery, and Whop account.

## What the source includes

- Next.js application and responsive wardrobe-focused interface.
- Supabase authentication, database schema, row-level security, and private image buckets.
- Wardrobe item management, outfit analysis and closet matching.
- AI stylist and packing workflows.
- Whop checkout integration, signed webhook verification, subscription synchronization, and usage quotas.
- Administrative routes and controls.
- SEO metadata, sitemap, robots rules, PWA manifest, and service-worker fallback.
- Automated unit/database tests and Playwright test setup.
- Deployment and service configuration instructions in SETUP.md.

## What is not included

- A hosted Rewear account or managed production environment.
- Seller-owned Supabase, Whop, AI-provider, email, analytics, or Vercel credentials.
- A guarantee that third-party providers will approve or keep any account active.
- Virtual try-on, garment cut-out/background removal, embedding-based matching, durable AI queues, email notifications, or advanced revenue/retention analytics. These are not complete production subsystems in this repository.
- Live-provider certification. Local tests do not prove that a purchaser's external services are correctly configured.

## Buyer prerequisites

The purchaser should have:

1. A GitHub account and basic familiarity with Git.
2. Node.js 22 or 24 and npm.
3. A Supabase project.
4. An AI provider with an OpenAI-compatible vision endpoint that supports image input and JSON object output.
5. A Whop account and the relevant monthly/annual plans if paid memberships are required.
6. A Vercel account or another compatible Next.js host.
7. A domain name and a production email-delivery configuration for Supabase Auth.

Third-party accounts and usage charges are the purchaser's responsibility.

## Quick start

1. Download or clone the source package.
2. Install the pinned dependencies with npm ci.
3. Copy .env.example to .env.local.
4. Create the Supabase project and apply supabase/migrations/001_rewear.sql.
5. Configure Supabase Auth redirect URLs and create the first administrator using the trusted SQL operation in SETUP.md.
6. Add the AI provider credentials.
7. If paid plans are needed, create the Whop plans, configure webhook events and secrets, and test the checkout lifecycle.
8. Set NEXT_PUBLIC_APP_URL to the purchaser's canonical HTTPS URL.
9. Run npm run typecheck, npm test, and npm run build.
10. Deploy only after the environment-specific checks in SETUP.md pass.

For complete setup details and security boundaries, read SETUP.md before connecting live services.

## Environment variables

All secrets must be configured in the hosting provider's server-side environment settings. Never commit .env.local or expose service-role/Whop/AI secrets in browser code.

| Variable | Purpose |
|---|---|
| NEXT_PUBLIC_APP_URL | Canonical HTTPS app origin |
| NEXT_PUBLIC_SUPABASE_URL | Supabase project URL |
| NEXT_PUBLIC_SUPABASE_ANON_KEY | Supabase public anon/publishable key |
| SUPABASE_SERVICE_ROLE_KEY | Server-only privileged database access |
| AI_API_KEY | Server-side AI provider key |
| AI_BASE_URL | OpenAI-compatible API base URL |
| AI_VISION_MODEL | Vision-capable model identifier |
| WHOP_API_KEY | Server-side Whop API key |
| WHOP_WEBHOOK_SECRET | Whop webhook signing secret |
| WHOP_MONTHLY_PLAN_ID | Purchaser's monthly plan ID |
| WHOP_ANNUAL_PLAN_ID | Purchaser's annual plan ID |

## Product and branding customization

Before launch, replace or customize the product name, logo, domain, support contact, privacy/terms operator details, pricing, and marketing copy. Review every included image and font license before redistributing a customized build. Update Whop plan IDs and displayed prices together; the Whop plan is the source of the actual checkout amount.

## Verification status

The repository includes automated test scripts, but a marketplace release must not claim that tests, production deployment, or live provider flows have passed unless those checks have actually been run against the release commit and the purchaser's own service configuration.
