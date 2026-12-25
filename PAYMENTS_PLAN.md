# SLEDAK Payments — implementation plan

This document defines the first safe version of SLEDAK's own in-app balance and purchases.

## Product
- SLEDAK Balance: an in-app balance shown in the user's profile/settings.
- SLEDAK Premium: subscription entitlement.
- SLEDAK Stars: virtual credits purchased by the user and spent on supported digital features.
- Purchase history: provider reference, amount, currency, status, and timestamp.

## Payment flow
1. The Android app requests a payment session from the SLEDAK backend.
2. The backend creates a checkout session with the selected payment provider.
3. The user completes payment on the provider's hosted checkout page.
4. The provider sends a signed webhook to the backend.
5. The backend verifies the webhook and records an immutable ledger entry.
6. The app refreshes the balance and entitlements from the backend.

## Security requirements
- Never store card numbers, CVV, or banking credentials in SLEDAK.
- Never let the Android client directly increase a balance or grant Premium.
- Verify provider webhooks server-side; make webhook processing idempotent.
- Keep an immutable transaction ledger and reconcile refunds/chargebacks.
- Use HTTPS, authenticated user identity, and server-side authorization.
- Clearly disclose prices, renewal terms, cancellation and refund rules before purchase.

## Provider and launch configuration
The payment provider is not selected or connected yet. Before live payments, choose a provider that supports the merchant's country and business requirements, create merchant credentials, configure webhook secrets on the backend, and complete provider onboarding. Keep credentials out of the Android app and Git repository.

## Initial development mode
Until provider credentials and a backend are configured, show purchases as a clearly labelled test/demo flow only. Do not represent demo credits as real money or real paid entitlements.
