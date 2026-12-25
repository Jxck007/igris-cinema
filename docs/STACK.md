# Stack and implementation inventory

The original IGRIS Cinema infrastructure is a single ARM64 Android host with optional laptop-assisted features. The app versions below represent the December 2026 experiment, not a recommendation to install old versions or proof the same packages exist on every Android device.

| Component | Role | Observed implementation / historical version | Upstream |
|---|---|---|---|
| Android / Termux | Linux userspace on phone | Realme 6, Android 15 / crDroid, ARM64 | [Termux](https://github.com/termux/termux-app) |
| Termux:Boot / API | Startup and permitted Android metrics | Wake lock, boot scripts; battery/Wi-Fi data when allowed | [Boot](https://github.com/termux/termux-boot), [API](https://github.com/termux/termux-api) |
| runit / SSH | Process supervision, private administration | Package services, explicit SVDIR, SSH banner readiness | [termux-services](https://github.com/termux/termux-services), [OpenSSH](https://www.openssh.com/) |
| Tailscale / MagicDNS | Private discovery and encrypted transport | Device-to-device access, phone-hosted loopback bridge | [Tailscale](https://tailscale.com/docs/) |
| Jellyfin | Media catalog and playback | Termux-compatible package; report lists 12.4.0 | [Jellyfin](https://jellyfin.org/docs/) |
| Seerr | Request/catalog frontend | 3.5.2, Jellyfin identity and library sync | [Seerr](https://docs.seerr.dev/) |
| Prowlarr | Source integration manager | 3.2.1.5871 from 3.1.0.5799, package-managed upgrade | [Servarr documentation](https://wiki.servarr.com/prowlarr) |
| Radarr | Authorized movie library automation | 7.0.3.10918 | [Radarr](https://wiki.servarr.com/en/radarr/quick-start-guide) |
| Sonarr | Authorized series library automation | 4.0.20.3014 | [Sonarr](https://wiki.servarr.com/sonarr/quick-start-guide) |
| qBittorrent | Transfer client | 5.3.1 | [qBittorrent](https://www.qbittorrent.org/) |
| Bazarr | Subtitle workflow | 1.6.2; missing 7zip caused process error | [Bazarr](https://wiki.bazarr.media/) |
| Guardian v2 | Local health, restart budgets, notifications | Python standard library health and recovery; private loopback API | Custom project, design documented here |
| Control Center | Unified management UI | Python backend, HTML/CSS/JS, SQLite WAL, native app APIs, Canvas charts | Custom project, design documented here |
| Healthchecks.io | External dead-man heartbeat | 120-second check-in | [Healthchecks.io](https://healthchecks.io/docs/) |
| Optional laptop | Out-of-band recovery and convenience proxy | systemd user watchdog, Caddy, optional auxiliary service; not required for core phone-hosted entry points | [systemd](https://systemd.io/), [Caddy](https://caddyserver.com/docs/) |

The final dashboard service keeps its legacy runit name `beru-security` for compatibility, despite the removal of automatic file quarantine. Its *logical* name is Control Center. The original project contains separate supervisor, health, telemetry, notification, smart-update, unified request and media-manager modules. The public repository is an explanation, not a release of the private deployment source.

## Why these choices

- **Native Android userspace:** avoids attempting to run a general-purpose Docker daemon or unsupported glibc packages on the phone. Packaging compatibility is a gate, not an assumption.
- **runit:** supervisors can restart failed processes without requiring a terminal to remain in the foreground.
- **Tailscale:** a private overlay reduces public exposure and the need for router port forwarding. Native authentication and scoped network grants are separate controls.
- **SQLite:** bounded observations and update history in a single local database; no heavyweight central monitoring service.
- **Browser UI:** compact operations console runs on any authorized client. No external frontend JavaScript dependencies in the measured snapshot.
- **Optional Linux laptop:** a distinct failure domain for auxiliary workflows, a timer-based watchdog and development. It does not host core media requests or browser entry points in the final topology.

**Version caveat:** the reported Bazarr candidate 1.6.3 and several other pending package updates were not proven installed by the final preflight. Prowlarr's running 3.2.1.5871 was explicitly verified after a package-manager upgrade. Do not treat a check or candidate version as an installation.
