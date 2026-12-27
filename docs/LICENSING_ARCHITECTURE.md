# Dropcast Paid Licensing Architecture (Prepared for 1.0)

> **Status**: Prepared design only. Payment is **not** available in the `1.0.0-beta.1` public beta, and no Buy button is shown in the app.

## 1. Offline-First Ed25519 License Keys
- **Format**: Base64url-encoded JSON payload (`licenseId`, `emailHash`, `maxDevices`, `issuedAt`) paired with a 64-byte Ed25519 signature.
- **Verification**: Verified offline inside the app via `CryptoKit.Curve25519.Signing.PublicKey` (`DropcastLicenseVerifier` in `DropcastEntitlement.swift`).
- **Offline Guarantee**: Once activated, a valid license is stored in the macOS Keychain and verified offline. A server or network outage never locks out a licensed user.

## 2. Cloudflare Worker Issuance (Zero Monthly Cost)
- **Free Tier**: Cloudflare Workers (100,000 requests/day free) + Cloudflare KV/D1.
- **Flow**:
  1. Payment provider sends a signed webhook (`order.completed` / `subscription.active`) to the Worker.
  2. Worker generates a unique `licenseId`, signs the payload with the Ed25519 private key (stored as a Cloudflare Worker Secret), and emails the license key to the buyer.
  3. **Device Limits**: Worker `/activate` endpoint binds a Keychain-generated `deviceUUID` (hashed) up to `maxDevices` (e.g., 2 Macs).
  4. **Restore**: Buyer enters their license key or requests a magic-link email from `/restore`.
  5. **Refunds / Chargebacks**: Webhook marks `licenseId` as revoked in KV; optional background check revokes refunded keys without ever blocking offline valid users on network errors.

## 3. Payment Providers Supporting India ($0/month)
Verified terms (no monthly subscription fee):
1. **Dodo Payments** *(Recommended for India + Global)* — $0/month pay-as-you-go MoR, bi-monthly payouts to India (USD/EUR/GBP wallets), supports UPI + global cards, built-in license keys & webhooks.
2. **Paddle** — $0/month MoR, monthly payouts to India via SWIFT/Payoneer ($15 SWIFT fee may apply), built-in license keys & webhooks.
3. **Polar.sh** — $0/month Starter plan (`5% + 50¢` + `1.5%` international card surcharge), payouts to India via Stripe Connect Express (cards only, no UPI).
*(Note: Lemon Squeezy wound down new registrations following its Stripe acquisition.)*
