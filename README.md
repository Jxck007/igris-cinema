# IGRIS Cinema — ARM64 Android Infrastructure & Service Reliability Lab

> A personal infrastructure engineering case study: repurposing an Android phone into a privately accessible Linux service host, with measured process recovery and a lightweight observability layer.

[Portfolio case study](https://jxcks.dev/work/igris-cinema/) · [Build guide](docs/BUILD-GUIDE.md) · [Documentation](docs/README.md) · [Recovery measurements](#recovery-experiment) · [Limitations](#limitations-and-next-steps)

**Status: v1.0.0-rc1 research documentation.** The core architecture and process recovery were demonstrated; physical reboot, laptop-off second-phone access, complete media workflow, and some authenticated UI tests remain open.

## Problem

Can a resource-constrained mobile device operate as a self-hosted service platform, recover failed processes and remain accessible to authorized clients even when a separate laptop controller is unavailable? I built this lab to learn Linux operations, private networking, automation and reliability engineering using hardware I already owned, rather than treating a spare phone as disposable.

This is a single-device home lab, not an enterprise production service. This repository is a sanitized engineering case study; live deployment configuration, media, credentials, host addresses and operational logs remain private.

## At a glance

| Measure | Documented result |
|:--|--:|
| Monitored services | 11 |
| Private web interfaces | 9 |
| Median SSH process recovery (three observations) | 1.83 s |
| SSH tunnel recovery after watchdog invocation | 3.28 s |
| Isolated smart-updater tests | 12 passed |
| Dashboard assets (measured snapshot) | ~81.3 KB |
| External frontend JavaScript dependencies | 0 |

The counts and measurements describe the documented December 2026 test snapshot, not an availability guarantee or ongoing service-level objective.

## Reproduce the lab

| Guide | What you will learn |
|:--|:--|
| [Build from a spare Android phone](docs/BUILD-GUIDE.md) | Termux, SSH, Tailscale, app setup, supervised reference service and validation |
| [Stack and compatibility](docs/STACK.md) | Components, version evidence and upstream links |
| [Private networking](docs/NETWORKING.md) | Why localhost tunnels and laptop DNS were replaced with phone-hosted access |
| [Media workflow and data safety](docs/MEDIA-FLOW.md) | Authorized requests, imports, catalog verification, and safe storage handling |
| [Control Center and maintenance](docs/OPERATIONS.md) | Actual mobile QA image, SQLite telemetry, UI, Smart Updates |
| [Recovery runbook and evidence](docs/RECOVERY-AND-TESTING.md) | Experiments, remaining gates, troubleshooting and backup restoration |

The guide supports a staged reference build using upstream applications. Custom private source, live network coordinates, media and credentials are intentionally not shipped. It is not a one-command replica.

## Architecture

![Conceptual architecture: authorized devices connect over a private Tailscale network to an Android Termux host, with a phone-hosted proxy, local services supervised by runit, Guardian monitoring, SQLite telemetry and optional laptop watchdog.](docs/architecture.svg)

- **Android service host:** An ARM64 Realme 6 running Android 15 and Termux provides the Linux userspace for Jellyfin, request management, the control panel and supporting services.
- **Private network:** Tailscale and MagicDNS provide discovery and transport for authorized tailnet clients. A phone-hosted proxy exposes selected loopback application entry points only on the private network; native authentication remains in place.
- **Service supervision:** runit supervises long-running processes. Guardian checks service health, records bounded historical telemetry in SQLite and supports recovery operations through a lightweight control panel.
- **Optional management plane:** A separate Linux laptop hosts an external watchdog, optional SSH tunnels and browser automation. Ordinary phone-hosted media playback no longer requires a laptop tunnel; some auxiliary integrations still depend on the laptop.

The deployment reports record nine private interfaces responding over the phone's private network without laptop SSH forwarding. Browser-visible login screens and HTTP reachability were verified in limited scope. A login page confirms HTTP reachability, not authenticated functionality. Intentional architecture labels are generic; no private network coordinates are published.

## Hardware and software

| Layer | Stack |
|:--|:--|
| Compute | ARM64 Android phone (Realme 6, Android 15), separate Linux management laptop |
| Linux administration | Termux, shell tooling, package manager, runit, SSH |
| Networking | Tailscale private networking, MagicDNS, phone-hosted proxy, optional SSH tunnel |
| Workloads | Media streaming, request management, media management and control panel |
| Observability and automation | Python health checks and recovery logic, SQLite historical telemetry, dependency-light browser dashboard |
| Testing | Controlled SIGTERM process failures, service-specific probes, isolated package-updater tests |

### Engineering decisions

- **Supervision rather than a foreground terminal:** Long-running processes are managed through runit so a process exit can trigger a restart without a person manually relaunching each application.
- **Separate access and health:** Private, authorized access uses Tailscale, while health probes examine addresses and protocols relevant to each service. A TCP connection alone is insufficient evidence for SSH readiness; an SSH banner check gives better signal.
- **Prefer phone-hosted access:** The phone-hosted proxy reduces the need for laptop-hosted SSH forwarding for the ordinary private web entry points. The optional laptop watchdog still covers laptop-managed components.
- **Keep observability lightweight:** A dependency-light dashboard and SQLite history fit a resource-constrained host. Missing Android counters are stored as null, rather than reported as zero.
- **Defensive maintenance:** A package update being available is not proof that it was installed. The updater distinguishes observations, deferrals and outcomes; a held package-manager lock is a legitimate deferral, not a reason to force the lock.

## Recovery experiment

In controlled trials I terminated supervised processes with SIGTERM and timed recovery using service-specific checks. SSH was tested with a separate management path available. The revised SSH check reads the protocol banner, since a socket accepting a connection can still conceal a hung daemon.

| Service | Observed recovery | Observations |
|:--|--:|--:|
| SSH | 1.88 s, 1.83 s, 1.76 s | 3 |
| Jellyfin | 8.63 s | 1 |
| Seerr | 16.19 s | 1 |
| Radarr | 1.36 s | 1 |
| Sonarr | 1.48 s | 1 |
| qBittorrent | 3.47 s | 1 |
| Control Center | 1.52 s | 1 |
| Bazarr | 21.74 s | 1 |

![Recovery-chart visualization of the recorded service timings](docs/images/recovery-times.svg)

**Median SSH recovery: 1.83 seconds.** The other rows are individual observations, not averages or percentiles. The external laptop watchdog restored a stopped SSH tunnel in **3.28 seconds after invocation**; its five-minute polling interval adds detection time before invocation.

A successful process recovery does not demonstrate uninterrupted streaming, data integrity following every class of failure, or recovery from a device power cycle.

### Failure scenarios and responses

| Scenario | Evidence and response |
|:--|:--|
| Supervised process terminated | Observed restart and service-specific readiness; timing varies between applications. |
| SSH accepts TCP but fails to serve correctly | Revised probe reads the SSH protocol banner. |
| Failed HTTP probe generates duplicate status output | Exact-match watchdog skipped recovery; normalizing output restored the trigger. |
| Package manager is busy | Defer safely; distinguish discovery from installation; verify running version before reporting update success. |
| Laptop controller unavailable | Ordinary browser access is designed around the phone-hosted private proxy; laptop-managed integrations are not represented as independent. |

## Observability and package maintenance

Guardian gathers service health and records bounded historical observations in SQLite. The dashboard exposes health and recovery context for operators without requiring external frontend JavaScript dependencies; dashboard assets measured approximately 81.3 KB at the documented snapshot. The public repo omits private operational logs and live network coordinates; selected, redacted point-in-time screenshots are documented below.

The smart updater was exercised in **12 isolated tests**. Its maintenance policy is to inspect first, distinguish discovery and installation, defer when another package-manager process owns the lock, and confirm the running version/health following a change. Passing isolated tests is not proof of unattended real-world upgrades or successful automatic rollback. The later deployment record reports a 185 KiB private archive and extraction of 18 files into an isolated restore directory. This demonstrates limited archive/restore integrity, not a full device rebuild or tested unattended rollback.

![Original mobile Control Center sign-in capture](docs/images/control-center-mobile-signin.png)

Actual unauthenticated mobile QA capture (393 × 852); later console views are documented below. Authenticated media playback and administrative interactions still require separate verification.

## Console screenshots: actual captured evidence

![Redacted BERU Console dashboard with availability, host uptime, active incidents, battery, memory and temperature charts. CPU load shows no historical samples yet.](docs/images/igris-cinema-dashboard-redacted.png)

Dashboard UI shows **00:23:43 IST**: 11/11 supervised services at that instant, host uptime 6d 3h, zero active incidents, and 4,597 MiB used RAM. The CPU panel explicitly has no historical samples. These are captured indicators, not a long-term availability measurement.

- [Applications grid (redacted)](docs/images/igris-cinema-applications-redacted.png) — application status labels and local/tunneled route view; no visible timestamp, not proof of authenticated application functionality.
- [Service health table (redacted)](docs/images/igris-cinema-services-redacted.png) — last-checked UI time 00:25:45, one-hour window selected. qBittorrent is **UNAVAILABLE** with a displayed history metric of 87.39%. This failed state is intentionally preserved.

[Full screenshot evidence and privacy-redaction notes](docs/SCREENSHOT-EVIDENCE.md). The screenshots show different views and observations, not a synchronized end-to-end test. Browser chrome, private network details, account identity and one internal route are redacted; all displayed status and telemetry pixels remain unchanged.

## Lessons learned

- A reachable port and a healthy application are different measurements.
- Recovery latency includes failure detection, restart work and readiness. Timer placement matters.
- A small platform benefits from targeted automation and clear operator-visible state rather than adding a large observability stack.
- Private access and application authentication should be treated as separate controls.
- Safe maintenance includes recognizing a deferred update as an expected outcome rather than reporting a false success.

## Limitations and next steps

- This one-device study does not establish long-term uptime, an SLO or repeatable performance across hardware. Expand repeated service trials and record distributions.
- SIGTERM recovery does not establish Android cold-boot persistence. Verify first unlock, Wi-Fi reconnection and mobile data independently, including with the laptop off.
- Browser reachability does not establish full end-to-end authenticated application coverage; add functional checks where authorized.
- Some integrations still depend on the laptop. Test each independently before claiming complete autonomy.
- Extend isolated archive restoration to a full replacement-device recovery drill; test scheduled unattended installation and rollback. No successful automatic rollback or recovery-from-device-loss claim is made.
- A prior import incident was addressed and a later handoff records catalog/API and view configuration; verify fresh authenticated UI and recovered media playback including seeking. The complete authorized end-to-end workflow is not yet proven.

The public project documents the architecture and bounded observations, not a deployable replica of the private system. Diagrams are conceptual and intentionally sanitized, the recovery chart is based on recorded values, and console screenshots are actual inspected, privacy-redacted captures.
