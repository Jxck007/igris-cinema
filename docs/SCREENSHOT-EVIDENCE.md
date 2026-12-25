# Console screenshot evidence

These three user-supplied BERU Console screenshots are actual interface captures shared for the December 2026 case study. The public copies are lossless PNGs with explicitly bounded, opaque redactions of identifying network/account/route information; the dashboard browser chrome was cropped. Outside the redaction rectangles, every source pixel within the retained crop matched the original. No metrics, red/green states, graph values or other visible evidence were changed. No original private screenshots are published.

The clock values below are transcribed from the displayed interface. The captures have no independently established synchronized capture date/time; they represent separate UI observations. The one-hour selector is visible and is not a long-term measurement.

## Dashboard

![Redacted dashboard showing 11/11 supervised services, 6d 3h host uptime, 0 incidents, battery 70%, used RAM 4597 MiB and no historical CPU samples.](images/igris-cinema-dashboard-redacted.png)

UI **Updated 00:23:43 IST**, heartbeat displayed 00:21:39 IST; 1h history and 15s refresh selected.

- Availability indicator: 11/11 supervised services at the captured moment.
- Host uptime indicator: 6d 3h, not per-service availability or a tested uptime guarantee.
- Incidents: 0 active at that instant.
- Battery: 70%, charging over USB; used RAM: 4,597 MiB.
- Temperature chart legend: battery 37.4 °C, SoC 25.0 °C as displayed.
- CPU load panel says **“No historical samples yet.”** An absent counter is not zero load.

## Applications

![Redacted Applications view with individual status labels and Open/Details controls.](images/igris-cinema-applications-redacted.png)

No absolute time is visible in this tab. The application cards report healthy/running labels and the route summary says local and tunneled routes active. Opening or approving an application action was not tested by this screenshot. Application-card count is not the same metric as nine verified private web interfaces or the 11-service supervised count; the UI may include auxiliary components.

## Services

![Redacted Services table showing service-specific status, latency, uptime history, last check and Inspect controls, including an unavailable qBittorrent row.](images/igris-cinema-services-redacted.png)

Visible last-checked rows show **00:25:45**; the selected window is 1h. qBittorrent is explicitly **UNAVAILABLE** in red with a displayed history metric of **87.39%**. Other healthy rows display 100% in this selected view, while some rows have no reported value. This is not a long-term SLO, and these different views should not be combined into a claim of all services healthy at every instant. The unavailable state is useful evidence that the UI distinguishes an observed failure from a healthy status; it does not establish whether subsequent recovery succeeded.

## Boundaries

- Screenshots are captured UI states rather than a continuous log, stress test, physical cold-boot test, or playback test.
- The service table's visible latency is a monitoring observation, not measured user-facing request latency.
- Dashboard availability and Services state may differ across observations; no synchronized sampling or causal claim is inferred.
- The separate [process-recovery trials](RECOVERY-AND-TESTING.md) are the source for measured restart/readiness timings.
- Private network addresses/hostnames, admin identity, browser address bar and the internal route are not included in these artifacts.
