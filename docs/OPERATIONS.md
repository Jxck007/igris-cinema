# Observability, maintenance and Control Center

![Original mobile browser QA capture of the Control Center sign-in screen. Blank fields, no private host labels; this is an unauthenticated screenshot, not proof of logged-in chart or media actions.](images/control-center-mobile-signin.png)

*Actual 393 × 852 browser QA image, 25 Dec 2026, captured after a CSP-related button layout fix. No credentials or live household data are visible. Authenticated screenshot coverage was still incomplete at this earlier QA stage. See the [later redacted console captures](SCREENSHOT-EVIDENCE.md) for displayed dashboard and service states; they do not establish end-to-end authenticated actions.*

The console was designed around Grafana/Cockpit/Uptime Kuma ideas: compact operations navigation, service status, time-range selector, recovery detail, historical charts and clear operator actions, implemented without importing a competing dashboard framework.

## Component responsibilities

| Module in the original private deployment | Responsibility |
|---|---|
| Guardian (Python) | Readiness checks, reason codes, bounded restart budget, backoff, recovery events, heartbeat |
| Control Center backend | Native authentication/roles, CSRF-protected administrative actions, fixed application routing |
| Telemetry store (SQLite WAL) | 30-second samples, 24-hour raw retention, five-minute rollups for seven days, throttled pruning |
| Canvas charts (JS) | HiDPI drawing, touch/hover, null gaps, legend toggles, resize, availability strips |
| Notification policy | Category settings, cooldown, deduplication and recovery alerts |
| Smart updater | Daily discovery, policy classification, preflight, serialized install, verification, rollback bookkeeping |
| Unified application API | Request/transfer state from native apps over server-side connections |
| Media manager | Approved-path inventory/storage estimates and explicit safe media deletion |

The measured UI snapshot totals approximately 81.3 KB uncompressed; HTML 16.5 KB, CSS 14.9 KB, JS 39.0 KB, chart code 10.9 KB, zero external frontend JavaScript dependencies. The phone proxy measured about 21 MiB RSS in one observation. Historical figures are not promised maximums. Telemetry startup reported 11 tracked services and persisted samples; Android denied access to certain CPU/network counters, which were stored as NULL, not false zeros. The browser suspends polling when hidden.

## Smart Updates

![The updater decision gates: discovery, eligibility, locks, backup, install, verify or block/rollback.](images/update-policy.svg)

The original updater is scheduled inside the existing maintenance worker rather than another daemon. Its documented policy: check once per 24 hours; critical security immediately eligible, security within 24 hours, bugfix after 48-hour soak, minor after seven days, major requires operator approval; prerelease/cosmetic/unknown are not auto-installed. Automated eligibility still depends on the safety preflight. A charging battery of at least 40%, suitable storage, maintenance window 03:00–05:00 IST, compatible package and process locks were documented gates. A critical event may need operator attention if gates prevent install; do not silently ignore them.

The concurrency bug: the initial dashboard update ran into a held dpkg frontend lock. The fix adds an application-level `fcntl.flock` lock and package-manager bounded waiting using `DPkg::Lock::Timeout=60`. Do not delete dpkg lock files or kill an active package operation to report success. Check installed versions, back up configs/database, apply only a reviewed package candidate, test actual running service version and readiness, persist outcome, and block immediate repeated attempts at failing versions. A backup alone is not a rollback proof.

The reported Prowlarr upgrade from 3.1.0.5799 to 3.2.1.5871 was verified using the Android-compatible package path, with configuration/relationships retained and a healthy service. The smart-updater suite passed 12 isolated tests. A subsequent battery/charging preflight became eligible, but **an unattended scheduled installation, intentional rollback and package contention drill were not established by that preflight.**

## Everyday operations

- **Daily:** review health alerts (especially battery/charging), failed services or pending updates; leave required network access and power in place.
- **Weekly:** review storage trend, error events, available updates and backup integrity; ensure no obsolete sessions or unexpected devices.
- **Monthly:** test a disposable recovery flow and isolated restore, review access grants, verify retention and capacity, inspect device thermal/battery health.
- **On a failed update:** review exact error, fix the underlying condition, use the retained backup and validate the restored service before clearing a blocked version.
- **On a missing heartbeat:** distinguish unreachable monitor destination from actual host failure. Check power/network and independent recovery path before restarting anything.
- **Emergency:** use the [recovery runbook](RECOVERY-AND-TESTING.md), not uncontrolled restarts. The host may need first unlock following Android boot.
