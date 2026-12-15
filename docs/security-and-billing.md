# Security & Billing

RunnerUp is built for private repositories with strict separation between GitHub access and subscription billing.

## Security Boundaries

- **Private repositories only:** RunnerUp lists and activates only private repositories where you have GitHub admin access, preventing arbitrary untrusted code execution from public pull requests. Remove a repository from the pool before switching it to public visibility.
- **Credential isolation in macOS Keychain:**
  - GitHub OAuth device tokens stay in your Mac's Keychain (`dev.runnerup.github-device.v1`) and talk directly to GitHub (`repo` and `workflow` scopes). Your source code, build artifacts, and GitHub tokens never pass through RunnerUp's billing server.
  - Billing account tokens are stored separately (`dev.runnerup.billing-account.v1`) solely to manage your subscription status and registered Macs.
- **SHA-256 verified runner binaries:** RunnerUp downloads the official `actions/runner` archive over HTTPS and verifies its SHA-256 digest before extracting or running it.
- **Signed builds & verified auto-updates:** Releases are signed with Developer ID, notarized by Apple, and delivered via Sparkle 2 using EdDSA signature verification (`SUPublicEDKey`).

## Plans & Stripe Billing

| Plan | Price | What's included |
|---|---|---|
| **Free** | €0 (no card needed) | 1 runner slot on 1 Mac · Native macOS or OrbStack Linux · Unlimited private repos · One-click workflow setup |
| **Starter** | €9.95 / month | Everything in Free, plus up to 4 parallel slots on 1 Mac (run macOS and Linux jobs at the same time) |
| **Pro** | €19.95 / month | Everything in Starter, plus unlimited Macs on one account with up to 4 parallel slots on every Mac |

Subscriptions are completed in the RunnerUp macOS app via Stripe Checkout (including promo codes) and can be updated or canceled anytime in Stripe.
