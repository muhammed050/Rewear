# Marketplace Release Checklist

Use this checklist for every source-code package release. Do not mark a check complete without evidence from the release commit.

## Rights and package contents

- [ ] Confirm the seller owns or has redistribution rights for all original code.
- [ ] Audit photography, fonts, icons, logos, illustrations, and demo content.
- [ ] Complete and review the commercial source license draft.
- [ ] Include third-party notices and comply with dependency licenses.
- [ ] Confirm no seller-owned customer data, account identifiers, private URLs, or credentials are present.
- [ ] Scan the full Git history and release archive for accidentally committed secrets.

## Buyer isolation

- [ ] Verify every required service is configured with buyer-owned credentials.
- [ ] Confirm no seller's Supabase project, Whop plan, webhook secret, AI key, email account, domain, or analytics property is required.
- [ ] Confirm .env.local, build output, caches, and local database files are ignored.
- [ ] Verify the first-admin setup is documented and does not rely on seller identity.
- [ ] Test that one tenant cannot read or mutate another tenant's records or files.

## Technical verification

- [ ] Run npm ci from a clean checkout.
- [ ] Run npm run typecheck.
- [ ] Run npm test.
- [ ] Run npm run build.
- [ ] Run npm run test:e2e against a configured local app.
- [ ] Test Supabase Auth callbacks and email delivery.
- [ ] Test private Storage access and signed URL expiry.
- [ ] Test AI success, provider failure, malformed model output, timeout, and quota release.
- [ ] Test Whop successful checkout, duplicate webhook, delayed event, cancellation, expiry, failed renewal, refund, dispute, and forged signature.
- [ ] Test deployment using buyer-owned preview credentials and a production-like domain.
- [ ] Verify the README and setup instructions against a clean install.

## Listing readiness

- [ ] Prepare genuine screenshots from the current release.
- [ ] Record a short walkthrough using a clean demo account and non-sensitive demo data.
- [ ] List only implemented features.
- [ ] State the required third-party accounts and likely recurring costs.
- [ ] Explain that the purchaser self-hosts and supplies provider credentials.
- [ ] Publish the finalized license, support scope, update policy, and refund terms.
- [ ] Attach the exact tested release archive or tag to the product listing.
