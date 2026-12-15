# Getting Started

RunnerUp turns an Apple Silicon Mac into a shared GitHub Actions build node for your private repositories.

## Requirements

- **Hardware:** Apple Silicon Mac (`arm64`)
- **macOS:** macOS 14 Sonoma or later
- **Linux jobs (optional):** Install [OrbStack](https://orbstack.dev) if you plan to run Linux runner slots alongside native macOS slots

## Install & Verify

1. Download the latest signed disk image from [runnerup.dev/download](https://runnerup.dev/download) (or [GitHub Releases](https://github.com/Amakinto-Labs/runnerup-releases/releases/latest/download/RunnerUp.dmg)).
2. Optionally verify the checksum against [runnerup.dev/download/sha256](https://runnerup.dev/download/sha256):
   ```sh
   shasum -a 256 RunnerUp.dmg
   ```
3. Open `RunnerUp.dmg` and drag **RunnerUp** into **Applications**.

## Guided Onboarding

1. **Sign in with GitHub:** RunnerUp uses GitHub's OAuth Device Flow (`repo` and `workflow` scopes). Enter the one-time code in GitHub; your OAuth token is stored locally in **macOS Keychain**.
2. **Choose 1–4 Runner Slots (Step 1):** Allocate native macOS and/or OrbStack Linux slots up to 4 concurrent jobs per Mac. Your first slot is free with no card required.
3. **Select Private Projects (Step 2):** Pick the private repositories (where you have admin access) that should share this pool.
4. **Choose Appearance & Start (Step 3):** Pick **Match system**, **Light**, or **Dark** appearance and click **Start Runner Pool**.

## Everyday Controls

- **Menu bar monitor:** Shows live running slot counts, active job links, 30-day savings, and a quick **Pause New Jobs / Resume New Jobs** toggle.
- **Pause & Drain:** Pausing prevents new jobs from starting while showing **Draining** until in-flight jobs complete cleanly.
- **Automatic updates:** Sparkle checks `https://runnerup.dev/appcast.xml` for EdDSA-signed updates and waits for running jobs to finish before installing.
