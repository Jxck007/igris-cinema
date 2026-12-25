# IGRIS Cinema
**Can a spare Android phone recover a private media service when its laptop controller is offline?**

I used a Realme 6 running Android 15 and Termux as the service host. This public case study records the design and measurements from December 2026. Deployment code, account data, device addresses and operational logs stay private.

## Architecture
- **BERU (phone)** runs Jellyfin, request management, a control panel and runit supervision. Guardian checks application health and records bounded telemetry in SQLite.
- **Private access** uses Tailscale MagicDNS and a phone-hosted proxy for selected loopback services. Nine web entry points loaded in a browser using the phone's hostname and explicit ports. A sign-in page establishes reachability only.
- **IGRIS (laptop)** provides an external watchdog, optional SSH tunnels and a browser automation service. The phone hosts ordinary media playback. Some integrations still rely on the laptop.

## Recovery experiment
I terminated supervised processes with SIGTERM and timed recovery using service-specific checks. SSH was tested with a separate management path available. The revised check reads the SSH banner because accepting a TCP connection alone can miss a hung daemon.

| Service | Observed recovery in seconds |
| --- | --- |
| SSH | 1.88, 1.83, 1.76 |
| Jellyfin | 8.63 |
| Seerr | 16.19 |
| Radarr | 1.36 |
| Sonarr | 1.48 |
| qBittorrent | 3.47 |
| Bazarr | 21.74 |
| Control Center | 1.52 |

Median SSH recovery was 1.83 seconds. Other rows show one observation per service. The laptop watchdog restored a stopped tunnel in 3.28 seconds after invocation. Its five-minute polling interval adds detection time.

## Lessons from failures
A failed HTTP probe emitted the failure code twice. The watchdog missed the exact match and skipped tunnel recovery. Normalizing the probe output restored the recovery trigger.

The package updater can pass a version check and still defer installation when another package manager holds the lock. Record installation separately from discovery and verify the running version before calling an update successful.

## Limits and next tests
This single-device study does not measure long-term availability. Process recovery does not prove Android reboot persistence. Test first unlock, Wi-Fi reconnection and mobile-data access with the laptop off separately. Missing Android counters are stored as null. No unattended cold boot or successful automatic rollback is claimed.

[Portfolio](https://jxcks.dev/)
