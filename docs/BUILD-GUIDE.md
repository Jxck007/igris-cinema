# Build your own Android home lab

This guide reproduces the **architecture and operational techniques** of IGRIS Cinema, not the private deployment. The custom Guardian, Control Center and proxy implementation contains household configuration and is not distributed here. Use the upstream projects for the base stack and the minimal supervision example below for a safe starting point. Do not assume a fresh installation reproduces the measured benchmark.

## 1. Prepare the hardware

The original lab repurposes a Realme 6 (ARM64, Android 15 / crDroid), with an optional CachyOS laptop for management. The phone runs Linux userspace applications through Termux, not a Linux VM or Docker host. No root or privileged port access is required for the core design.

- Use a spare supported Android phone, dependable charger, Wi-Fi and adequate storage; check battery health and thermal conditions before leaving a device running unattended.
- Back up the phone before installing applications. Keep at least one independent recovery path and physical access.
- Install [Termux](https://github.com/termux/termux-app#installation), [Termux:Boot](https://github.com/termux/termux-boot) and, for optional battery/Wi-Fi telemetry, [Termux:API](https://github.com/termux/termux-api). Install all Termux apps/add-ons from the same compatible signing source.
- Open each app once, grant only required storage and notification permissions, and configure Android's battery settings appropriately. Do not disable safety protections or assume the OS will never suspend a background process.

In **Termux**:

```sh
pkg update
pkg install python openssh termux-services curl git
termux-setup-storage
uname -m
getprop ro.build.version.release
df -h
```

Restart the Termux shell after installing termux-services. Confirm the version/architecture and review package-manager changes before installing them; never blindly upgrade a working production host.

## 2. Establish private networking and SSH

Install [Tailscale for Android](https://tailscale.com/docs/install/android) on the host and on each authorized client; add the devices to your own tailnet and enable [MagicDNS](https://tailscale.com/docs/features/magicdns). Use scoped [access-control grants](https://tailscale.com/docs/reference/syntax/policy-file) so only intended users/devices reach media and management ports. Disable UPnP/public router forwarding for the web applications. Do not make private control panels public.

Generate a key on your **management computer** if you do not have one:

```sh
ssh-keygen -t ed25519 -f ~/.ssh/home-lab-ed25519
```

Transfer the **public** key only to the phone using a trusted local mechanism, append it to `~/.ssh/authorized_keys` with restrictive file permissions, then start the package-provided SSH service:

```sh
# On the phone
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
export SVDIR="$PREFIX/var/service"
sv-enable sshd
sv status sshd
whoami
```

Test SSH from the authorized client using the username printed by `whoami` and your own MagicDNS hostname:

```sh
ssh -p 8022 -i ~/.ssh/home-lab-ed25519 <termux-user>@<phone-host>
```

Verify key authentication before disabling password logins. Prefer a bind/ACL combination appropriate to the platform; keep a trusted LAN or local-console recovery path. Never copy private keys or a real tailnet identity into this repository. See [Networking](NETWORKING.md).

## 3. Install application workloads one at a time

The original used Android-compatible builds (Termux packages and a Python/venv install where necessary). On a fresh host check which packages are actually available, their repository and dependencies; Android's Bionic environment is not interchangeable with glibc Linux.

```sh
# Inspect available builds, do not blindly install this whole list.
for p in jellyfin seerr prowlarr radarr sonarr bazarr qbittorrent; do
  apt-cache policy "$p"
done
```

If the intended package is absent or has no compatible candidate, follow its published source/install documentation, use a supported host or stop and reevaluate. Do not install an arbitrary downloaded binary or add an unreviewed repository. Install only the chosen packages after reviewing their package-manager plan. Check each foreground launch, data directory and package-provided runit service before enabling it. See [Stack and compatibility](STACK.md).

Start with Jellyfin and a short media file that **you own or have permission to use**. In Jellyfin's [setup wizard](https://jellyfin.org/docs/general/post-install/setup-wizard/), create individual accounts, add a library containing that file, refresh the library, and test playback and seeking. Keep configuration and databases in app-private storage; keep media in a deliberately chosen shared-storage root. Example layout:

```text
~/storage/shared/HomeLabMedia/
  Movies/
  TV-Shows/
  Anime/
  Incoming/
    Incomplete/
    Complete/
```

Do not put temporary downloads directly into Jellyfin library roots. Android shared storage may not support hard links; measure whether imports copy files and account for temporary double disk use. Prefer direct-play codecs supported by the client; transcoding can overload a phone.

## 4. Add request management and authorized media automation

Use [Seerr](https://docs.seerr.dev/) with your Jellyfin account and choose only the intended libraries. Test its connection to Jellyfin before adding optional media applications. Configure Radarr/Sonarr using their own API settings, choose separate final library roots, and configure a download client and matching categories for **authorized/public-domain or self-created media only**. Keep API credentials in private server configuration, never browser JavaScript or a public repo. Allow native authentication and ensure each process can read the required directory.

See the [media flow](MEDIA-FLOW.md) for stage-by-stage checks, safe deletion, and the real import-related incident. Testing a read-only HTTP endpoint is not proof that automatic import or actual playback works.

## 5. Supervise processes with runit

Before running the full media stack, prove the operating model with a disposable loopback-only service. This **reference example** is not the original Guardian implementation. It serves an empty directory on an unused high port and demonstrates the runit mechanism. Check that port 18765 is unused first.

```sh
export SVDIR="$PREFIX/var/service"
mkdir -p "$HOME/.local/share/lab-check" "$SVDIR/lab-check"
printf 'healthy\n' > "$HOME/.local/share/lab-check/index.html"
cat > "$SVDIR/lab-check/run" <<'SH'
#!/data/data/com.termux/files/usr/bin/sh
cd "$HOME/.local/share/lab-check" || exit 1
exec python -m http.server 18765 --bind 127.0.0.1
SH
chmod 700 "$SVDIR/lab-check/run"
sv-enable lab-check
sv up lab-check
sv status lab-check
curl -fsS http://127.0.0.1:18765/
```

For a disposable process only, record its PID via `sv status lab-check`, then send SIGTERM to that specific PID. Time from termination until a new PID and verified response. Repeat three or more times and record samples; avoid killing SSH or a production service remotely without independent access. Stop the example with `sv down lab-check` and `sv-disable lab-check`. See [Termux services](https://github.com/termux/termux-services) and the [recovery experiments](RECOVERY-AND-TESTING.md).

The original's boot chain used Termux:Boot, wake lock and a single runsvdir supervisor. A minimal example for a fresh host:

```sh
mkdir -p ~/.termux/boot
cat > ~/.termux/boot/start-services <<'SH'
#!/data/data/com.termux/files/usr/bin/sh
termux-wake-lock
export SVDIR="$PREFIX/var/service"
if ! pgrep -x runsvdir >/dev/null 2>&1; then
  nohup runsvdir -P "$SVDIR" >/dev/null 2>&1 &
fi
sv up sshd
# Add only service names that you installed and tested.
SH
chmod 700 ~/.termux/boot/start-services
```

Open Termux:Boot once as documented. This reference is expected to need Android first unlock and platform-specific battery management. The original's full Android reboot test remains unverified.

## 6. Add health checks, telemetry and recovery

Start with per-service readiness (not just a port), an externally observed heartbeat, an explicit restart budget, cooldown and a durable event history. Once the supervisor has time to restart a service, invoke bounded recovery only when a probe still fails. Prefer a known local command and fixed target names rather than taking user-supplied shell commands from an HTTP request.

A lightweight Python/SQLite monitor can store timestamp, service name, health state, measured latency, restart count and device metrics; use `NULL` for unavailable values. The original Control Center samples every 30 seconds, keeps raw data for 24 hours and five-minute aggregates for seven days. Use parameterized SQL, retention/pruning and an authenticated read interface. Configure a [Healthchecks.io](https://healthchecks.io/docs/) heartbeat for detection of a host outage; treat the unique ping URL as a secret. Do not ping success when your intended check failed.

See [Observability and updates](OPERATIONS.md) for the implemented state machine and policy. These are design instructions, not a promise that the private custom components are installable from this documentation repo.

## 7. Accept the build before relying on it

- Confirm service processes and local readiness, then authorized private network reachability from a different device.
- Authenticate and check functionality (library indexing, 60 seconds of authorized playback and seeking; admin actions with disposable data only).
- Stop optional laptop tunnels, then test from a second phone on mobile data with the laptop actually powered off.
- Check that unauthenticated private APIs deny access, a non-authorized peer cannot reach administrative ports, and credentials never leave their intended backend.
- Exercise a supervised disposable service restart; check persisted telemetry; restore a backup in an isolated directory.
- Test reboot only with sufficient battery, physical unlock access and a separate recovery method. Do not claim full power-off auto-start unless hardware supports and passes it.

Read [Acceptance](RECOVERY-AND-TESTING.md) for what the original actually verified and what remains pending.
