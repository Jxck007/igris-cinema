# Private access: what changed and why

![Network evolution: an earlier laptop-dependent access route versus the later phone-hosted private proxy, with the management laptop remaining optional.](images/network-evolution.svg)

## Original problem

Some native services accepted connections only on loopback. Jellyfin and Seerr could be reached from the management laptop while the other web interfaces timed out. The first solution exposed those loopback services through SSH local forwarding, which made a laptop-only URL such as `http://localhost:9696` work on that laptop but was unusable as a link on another phone.

A laptop-side Caddy proxy and local `*.home.arpa` names were then tested; a config reload failed because the Caddy admin endpoint was intentionally disabled. A reviewed service restart restored local HTTP responses. This was useful for desktop convenience, but local hosts-file entries do not propagate to other clients. On the Android host privileged port binds (53/80/443) were denied in the unprivileged environment. Creating a public DNS record or turning on an internet tunnel would not solve private application authorization.

## Final topology

The phone runs Tailscale, with MagicDNS supplying its hostname. A supervised phone-side reverse proxy exposes a fixed allowlist of otherwise loopback-only application listeners on high ports bound to the phone's private overlay address. The application origins are explicitly configured; cookie, CSRF, websocket and byte-range behavior is preserved where supported. Browser launch links point to the phone's private hostname, not the client's localhost. Guardian's raw health/control interface stays loopback-only; its admin view is routed through the authenticated Control Center.

The exact live hostname, addresses, listener configuration and keys are withheld. The following **example** URL/port map illustrates the architecture. Substitute your own MagicDNS host and confirm the actual configured ports.

| Interface | Typical local origin | Example private entry |
|---|---|---|
| Jellyfin | 8096 | `http://<phone-host>:8096` |
| Seerr | 5055 | `http://<phone-host>:5055` |
| Control Center | 9768 | `http://<phone-host>:9768/dashboard` |
| Guardian admin | authenticated Control Center | `http://<phone-host>:9768/guardian-admin` |
| Prowlarr | loopback 9696 | high-port private proxy, e.g. 19696 |
| Radarr | loopback 7878 | high-port private proxy, e.g. 17878 |
| Sonarr | loopback 8989 | high-port private proxy, e.g. 18989 |
| Bazarr | loopback 6767 | high-port private proxy, e.g. 16767 |
| Transfer client | loopback 8080 | high-port private proxy, e.g. 18080 |

Use the [Tailscale access control reference](https://tailscale.com/docs/reference/syntax/policy-file) to allow only selected users/devices to reach those ports. On your own network, review which apps bind to all interfaces; do not mistakenly claim Tailscale-only access for a service separately listening on LAN. Keep native authentication active. HTTP inside an encrypted tailnet is not the same thing as app-layer HTTPS. Port-free private HTTPS was only a proposed rootless proof of concept, not deployed in this release. Do not register a new node without deliberate operator approval.

## Diagnostic ladder

1. From the phone, check local listener/service readiness. `sv status` checks the supervisor; `curl -fsS --max-time 5 http://127.0.0.1:8096/System/Info/Public` checks a Jellyfin public-info endpoint.
2. From an authorized client on your tailnet, confirm device membership and use your own hostname: `getent hosts <phone-host>` (Linux) and `curl -IL --max-time 10 http://<phone-host>:8096/`. A redirect/login screen demonstrates reachability only.
3. Compare local vs remote response; if localhost works but the private entry fails, inspect bind address, private grant, proxy and origin configuration. Never loosen authentication just to get a 200.
4. Check browser behavior and authorized protected endpoints. An unauthenticated private API should fail closed; verify application sign-in independently.
5. Test HTTP range and websocket behavior with your own authorized sample data. Test from a second device on mobile data with the laptop physically off; prior HTTP checks were performed without tunnels, not proof of this physical test.
6. If a third-party HTTPS request resets during the TLS handshake, distinguish DNS, clock, CA and TCP failures. A reset reproduced across clients is not proof of ISP censorship. Respect upstream access decisions; retain certificate verification and stop rather than bypass service restrictions.

Reported final result: 9/9 private entry points returned HTTP success from an authorized client without laptop SSH forwarding. The new phone proxy recovered in under three seconds after a controlled process kill. The auxiliary laptop-hosted browser integration and external watchdog remained optional and separate. See [acceptance evidence](RECOVERY-AND-TESTING.md).
