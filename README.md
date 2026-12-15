# RunnerUp

Native macOS app for turning an Apple Silicon Mac into a shared GitHub Actions runner pool (1–4 parallel **macOS** and **OrbStack Linux** slots) for your private repositories.

- **Download:** [RunnerUp.dmg](https://runnerup.dev/download) ([direct release asset](https://github.com/Amakinto-Labs/runnerup-releases/releases/latest/download/RunnerUp.dmg))
- **SHA-256 Checksum:** [RunnerUp.dmg.sha256](https://runnerup.dev/download/sha256)
- **Sparkle Appcast:** [appcast.xml](https://runnerup.dev/appcast.xml)
- **Website:** [runnerup.dev](https://runnerup.dev)

## Overview

- **Shared Runner Pools:** Configure **1 to 4** parallel runner slots on your Mac and share them across any private repositories you administer. Idle slots are assigned dynamically to queued jobs via ephemeral just-in-time (JIT) GitHub runner registrations.
- **Native macOS + OrbStack Linux:** Mix native Apple Silicon macOS slots (`Xcode`, `Swift`, macOS tools) and isolated Ubuntu Linux slots in OrbStack inside the same pool.
- **Workflow Routing in One PR:** Select default-branch jobs in RunnerUp to open a single pull request updating `runs-on`, or copy the selector directly:
  ```yaml
  runs-on: [self-hosted, runnerdeck, project-<repo>, macOS]
  # or
  runs-on: [self-hosted, runnerdeck, project-<repo>, Linux]
  ```
- **Signed, Notarized & Auto-Updated:** Signed with Developer ID, notarized by Apple, verified via SHA-256 against official `actions/runner` releases, and updated cleanly between active jobs with Sparkle EdDSA signatures.
- **Pricing:** First slot free (no card required), **Starter** at €9.95/month (up to 4 slots on 1 Mac), **Pro** at €19.95/month (unlimited Macs, up to 4 slots per Mac).

## Requirements

- Apple Silicon Mac (`arm64`) running **macOS 14 Sonoma or later**
- Optional: **OrbStack** installed if you want Linux runner slots

Open `RunnerUp.dmg` and drag **RunnerUp** to **Applications** before launching it.

## Documentation

- [Getting Started](docs/getting-started.md) — installation, checksum verification, GitHub sign-in, and first pool setup
- [Workflow Routing](docs/workflow-routing.md) — `runs-on` label format, one-PR migration, matrix & multi-Mac routing
- [Shared Pools & Architecture](docs/shared-pools-and-architecture.md) — JIT leases, macOS vs OrbStack Linux execution, outbound polling
- [Security & Billing](docs/security-and-billing.md) — private repo boundaries, Keychain separation, code signing, plans & Stripe portal

---

*© Amakinto · This public repository hosts RunnerUp downloads and documentation.*
