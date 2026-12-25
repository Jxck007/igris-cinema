# Media workflow and data safety

Use only media that you created, own, licensed for this use or have confirmed is public-domain/openly licensed. This repository contains no media, private source lists, indexer credentials, challenge-bypass instructions or unauthorized acquisition guides.

![Conceptual media flow: authorized request, transfer, import, library scan, playback with an independent control and audit plane.](images/media-flow.svg)

## One source of truth per stage

| Stage | Responsible system | Evidence to verify |
|---|---|---|
| Request | Seerr | Request accepted by intended household account; correct content identifier |
| Library automation | Radarr or Sonarr | Correct movie/series root and request state, matching transfer category |
| Authorized transfer | qBittorrent or direct file import | Expected source/license, completed file size and readable file |
| Import | Library manager | Correct destination, metadata and file integrity; no incoming temp files in library |
| Catalog | Jellyfin | Library scan finished; item returned for the intended user |
| Playback | Jellyfin client | Real 60-second playback and seeking, not just a file probe |
| Management | Control Center | Server-side integration, explicit admin actions and audit history |

Prowlarr integrates compatible authorized discovery sources; Bazarr manages permitted subtitle workflows. These are optional in a minimal personal media server. Native apps remain independent, and some transfer operations (pause, resume, cancel) remain in the transfer client's native UI.

## Configuration checklist

- Jellyfin: create distinct Movies, TV Shows and Anime libraries, choose folders and permissions, refresh metadata. Live TV requires a lawful supported tuner/playlist; channel discovery alone is not playback verification.
- Seerr: connect to Jellyfin and sync the available libraries. Link the intended Radarr/Sonarr instances under native settings only if using those features.
- Radarr/Sonarr: select distinct library roots and an authorized download client's category settings; preserve completed and incomplete directories. Test path permissions and whether copying/hardlinking is supported.
- Keep tokens server-side and avoid broad administrative access to household users. Do not use a single reused password across applications.
- For manual reproduction use a short self-created MP4 or an openly licensed test clip; copy into a disposable library, check file readability, scan, authenticate, play and seek.
- Use native user settings/library permissions to simplify navigation. The later private handoff recorded Movies, TV Shows, Anime and Live TV (plus built-in Favourites) configured for the account; cross-browser results still need visual validation. Do not confuse CSS or server-side preference updates with proof of final UI behavior.

## Incident: large-file import blocked

An automatic scanner integration used a 2,000 MiB cap, treating oversized files as incomplete/quarantined and interrupting normal imports. This was an availability and storage issue rather than proof of malware. The owner simplified the workflow: retired the mandatory interception and automatic retry/scan worker; left on-demand scanning possible; kept normal authentication and audit controls. This decision should not be copied blindly: understand file provenance and risk, and never release confirmed malicious material.

The deployment records show a 3,181,581,996-byte file restored by copying and matching full SHA-256. Three verified duplicate snapshots were removed after checking retained originals, reclaiming about 7.1 GiB. No filenames, personal media, hashes or private IDs are published. A redundant queue entry was removed and the library manager refreshed. **File integrity and refresh are different from catalog visibility and playback.** A later private handoff records a Jellyfin API item and account view configuration; long playback, seeking and a fresh end-to-end authorized workflow remain unverified.

## Safe deletion

The new Media Library/Storage interface uses opaque item identifiers, an approved-root containment check, traversal/symlink rejection and an explicit confirmation. It can default to stopping the corresponding monitoring action so the selected item is not immediately re-requested. A dedicated isolated temporary-media test passed; no such test should delete personal files. Stop if a path escapes its approved root or a transfer remains active, and distinguish deletion, metadata refresh and monitoring changes.

For replication, start with upstream [Jellyfin library docs](https://jellyfin.org/docs/general/server/libraries/), [Seerr](https://docs.seerr.dev/), [Radarr](https://wiki.servarr.com/en/radarr/quick-start-guide), and [Sonarr](https://wiki.servarr.com/sonarr/quick-start-guide). Confirm actual behavior of your versions.
