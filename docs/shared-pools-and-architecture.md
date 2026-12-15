# Shared Pools & Architecture

RunnerUp uses a **Shared Runner Pool** architecture instead of keeping permanent idle runners tied one-to-one with every repository.

## How Shared Slots Work

- Each Apple Silicon Mac runs **1 to 4 concurrent slots**, split however you choose between **macOS** and **Linux**.
- You assign any number of private repositories you administer to the pool.
- When GitHub queues a job targeting `[self-hosted, runnerdeck, project-<repo>, macOS]` or `[self-hosted, runnerdeck, project-<repo>, Linux]`, RunnerUp reserves a free matching slot, generates a scoped single-use just-in-time (JIT) runner registration for that repository, and executes the job.
- Once the job finishes, the slot cleans up its lease and is immediately ready for the next matching job from any assigned project.

## macOS vs. OrbStack Linux Execution

| Platform | Runtime | Execution environment |
|---|---|---|
| **macOS** | Native Apple Silicon | Runs under your macOS login session with access to local Xcode, simulators, SDKs, and macOS filesystem tools. |
| **Linux** | OrbStack Ubuntu VM | Runs inside a dedicated app-owned Ubuntu guest verified via `/etc/runnerdeck-owner`, isolated as the unprivileged `runnerdeck-worker` systemd user. |

## Network & Observability

- **Outbound HTTPS only (port 443):** RunnerUp and its runners communicate with GitHub exclusively over outbound HTTPS. No inbound ports, VPNs, or public tunnels are required.
- **Live timers & 30-day savings:** Active slots show live elapsed duration timers (`m:ss`) and direct GitHub job log links. Completed runs populate the **Recent Activity** feed and estimate hosted runner minutes saved over the last 30 days.
