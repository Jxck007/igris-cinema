# Recovery experiments, evidence and runbook

![Recorded recovery durations in seconds from the original single-device experiment. SSH is the median of three observations; other bars represent individual trials.](images/recovery-times.svg)

## Actual December 2026 observations

| Service / experiment | Observations | Status and scope |
|---|---|---|
| SSH | 1.88, 1.83, 1.76 s (median 1.83) | Three terminated supervised process tests; banner readiness, independent recovery access |
| Radarr | 1.36 s | One observed readiness recovery |
| Sonarr | 1.48 s | One observed readiness recovery |
| Control Center | 1.52 s | One observed readiness recovery |
| qBittorrent | 3.47 s | One observed readiness recovery |
| Guardian | <4 s | Supervised process recovery reported |
| Jellyfin | 8.63 s | One observed readiness recovery |
| Seerr | 16.19 s | One observed readiness recovery |
| Bazarr | 21.74 s | One observed readiness recovery |
| Phone private proxy | <3 s | SIGTERM restart then private entry HTTP success reported |
| Laptop external tunnel | 3.28 s after watchdog invocation | Excludes up to five-minute timer detection; not a measured end-to-end SLA |

The SSH fix required explicit SVDIR, runit's bounded wait and a protocol-banner readiness check. The watchdog fix normalized duplicate status output for a failed curl call: curl's write-out may already emit a status on failure, and blindly appending another value prevented the exact-match check from firing.

## Evidence matrix — release candidate, not general availability

| Test / result | Status | Evidence boundary |
|---|---|---|
| 9 private interfaces / no laptop SSH tunnel | Reported verified | HTTP responses; does not prove full authenticated journeys or physically powered-off laptop |
| Process restart recovery | Reported verified | Measurements above, one device; no uninterrupted streaming or uptime guarantee |
| Smart updater classification/preflight | Reported verified | 12 isolated tests; power gate accepted after proper charging |
| Prowlarr package upgrade | Reported verified | Running version and readiness checked; not proof of scheduled dashboard auto-install |
| Notifications | Reported verified | 11 isolated tests and live mandatory-alert lock check at time |
| Historical telemetry | Reported verified | 11 tracked services, persisted samples; permission-denied metrics NULL |
| Media inventory and safe deletion | Reported verified in limited scope | Live seven-item scan and isolated temporary-media deletion test |
| Import false-positive incident | Reported verified in limited scope | Copy hash, duplicate cleanup ~7.1 GiB, redundant queue cleared |
| Library indexing and navigation settings | Reported in later local handoff | API item/view configuration recorded; user had previously reported missing title and old UI; no final authenticated playback or cross-device screenshots verified |
| Backup archive integrity / isolated restore | Reported verified | 185 KiB private configuration archive, 18 files extracted in isolated restore; not a full system rebuild, device-loss recovery or automated rollback |
| Mobile sign-in layout | Visually inspected artifact | Original 393×852 headless QA image in [Operations](OPERATIONS.md) |
| Android boot configured | Implemented, unverified reboot | Termux:Boot/wake lock/service config exists; no actual final phone reboot and first-unlock timing |
| Second phone on mobile data, laptop off | Not verified | Critical physical test outstanding |
| Complete request → download → import → watch | Not verified | Stage-specific evidence does not establish complete connected workflow |
| 60-second authenticated playback/seek on recovered file | Not verified | File probe or API item not equivalent to playback |
| Full authenticated dashboard QA, automated scheduled update, forced rollback | Not verified | Pending separate acceptance |
| Port-free private HTTPS | Proposed only | Rootless proof of concept, no new node or deployed HTTPS gateway |
| Full power-off recovery, silent Wi-Fi enable | Hardware/OS restriction | No proven auto-power-on; non-root Android restricts radio controls |

**Provenance:** the project documentation and dated deployment reports from Dec 24–25 2026 were reviewed, including the private final handoff and the original mobile QA image. This publication synthesizes those records; it does not rerun live operations or disclose private logs. A newer local handoff reports API indexing and account settings after an earlier user complaint; until browser playback and fresh-session UI tests are captured, these are not release-complete. Physical tests and live integration remain open.

## Repeatable acceptance protocol

For a fresh host record Android and app versions, power, free storage, test date and time, exact configured service name, local readiness check and private-network check. Use a disposable service as described in [Build guide](BUILD-GUIDE.md); terminate only its actual supervised process (never a production service unless you have a recovery route and consent). Start a monotonic timer on termination, measure a fresh PID plus successful application response, repeat at least three times. Distinguish detection latency, supervisor restart latency and readiness latency. Use a fixed timeout and record failures, not just successes.

For an authorized sample media file verify ordered stages: request/transfer evidence, complete file and hash, correct library path, catalog item for intended user, 60 seconds and seeking, then safe disposable deletion plus library refresh. For backups use a fresh restore directory, check manifest and hashes, inspect compatibility, and test isolated configuration/database restoration. Do not restore over running services.

## Emergency runbook

**Phone / Termux** (read-only status before changes):

```sh
export SVDIR="$PREFIX/var/service"
sv status "$SVDIR"/*
df -h
termux-battery-status   # requires the Termux:API app and package
```

After identifying an actual unhealthy service and confirming its exact installed name, use `sv up <service>` or `sv restart <service>` and validate readiness. Example: `sv restart jellyfin` is a service interruption; avoid restarting during active playback. Inspect the applicable service logs, e.g. `tail -n 40 "$PREFIX/var/log/sv/sshd/current"` if that log exists. Do not reset restart limits without understanding the reason.

**Authorized client / laptop**:

```sh
curl -IL --max-time 10 http://<phone-host>:8096/
ssh -p 8022 <termux-user>@<phone-host>
```

If the phone cannot be reached, inspect Android Settings locally for power, network, Tailscale and Termux status. For a phone you own with authorized debugging already enabled, `adb mdns services` can discover the current wireless debugging service; pair/unlock on the device when asked. Do not turn on debugging or expose ADB across the internet to make a recovery test pass.

Check missing media via library permissions, folder paths and scan logs. Check stuck downloads through native app status, not by deleting arbitrary files. If storage is low, identify verified duplicate data and retain a healthy original. If package manager is busy, wait for it to complete; never remove a held lock. If battery is discharging on USB, use a compatible charger and postpone maintenance. If the device is fully off, hardware may need a physical power button.

## Restore and release gate

Keep encrypted/private backups of service configs, keys, database snapshots, boot scripts, and source/version metadata outside shared storage. Inspect archived paths before extracting (avoid traversal); extract into an isolated directory with restrictive permissions, verify integrity, and use supported database backup/restore mechanisms. Test using a disposable service or alternate host first. Restore only a selected backed-up configuration after stopping the affected service and with a rollback point.

The public research project is intentionally at **v1.0.0-rc1**, with explicit unresolved checks. Do not call it GA merely because its surfaces return 200.
