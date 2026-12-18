English | [Español](README.es.md)

# Homelab Media Library

Self-hosted library stack for my own comic, manga, novel and music collection: Komga with Komf for metadata, a Komga reverse proxy behind Cloudflare, Suwayomi as a manga reader, Navidrome for music streaming, and a nightly backup of the Komga state.

> **Documentation only.** This repository describes the configuration and the decisions behind it. It does not contain the upstream source code of Komga, Komf, Suwayomi or Navidrome, which belong to their respective authors and are distributed under their own licenses. The compose file is a sanitized excerpt, and all hostnames, ports, paths and credentials are placeholders.

## Badges

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED.svg)
![Komga](https://img.shields.io/badge/Komga-Comics%20%26%20Manga-0066CC.svg)
![Komf](https://img.shields.io/badge/Komf-Metadata-F5A623.svg)
![Suwayomi](https://img.shields.io/badge/Suwayomi-Manga%20Reader-6E40C9.svg)
![Navidrome](https://img.shields.io/badge/Navidrome-Music-1DB954.svg)
![License: AGPL-3.0](https://img.shields.io/badge/License-AGPL--3.0-blue.svg)

## Why

Comics, manga and music were scattered across folders, devices and apps. The goal was one place per media type, with proper metadata, a reader that works from a browser or a phone, and a backup that actually restores. Everything runs on a single Ubuntu server at home, with no third-party cloud holding the collection.

## Architecture

```mermaid
flowchart LR
    subgraph Internet
        U[Reader on phone or browser]
    end

    subgraph Edge
        CF[Cloudflare Tunnel<br/>TLS terminated here]
    end

    subgraph Server["Ubuntu homelab (Docker, one bridge network)"]
        P[komga-proxy<br/>nginx, plain HTTP]
        K[Komga<br/>comics and manga]
        KF[Komf<br/>metadata enrichment]
        S[Suwayomi<br/>manga reader and downloader]
        N[Navidrome<br/>music streaming]
        MANGA[(manga folder)]
        COMICS[(comics folder)]
        MUSIC[(music folder, read-only)]
        SNAP[(sqlite snapshot dir)]
        DUP[Duplicati<br/>scheduled backup]
    end

    U -->|HTTPS| CF --> P --> K
    KF <-->|library events and API| K
    S -->|CBZ chapters| MANGA
    K --- MANGA
    K --- COMICS
    N --> MUSIC
    K -->|sqlite .backup, daily| SNAP --> DUP
```

Key points:

- **Only one entry point is public**: the Komga web UI and OPDS, through the tunnel and the proxy. Navidrome and Suwayomi are not routed through the tunnel and are meant for the local network.
- **Komf never faces the internet.** It listens on loopback for its admin UI and talks to Komga over the internal network.
- **Suwayomi and Komga share the manga folder.** Suwayomi downloads chapters as CBZ into the folder Komga already indexes, so there is no import step.
- **Navidrome sees the music folder read-only.** It cannot modify or delete files in the library.

## Stack

| Service | Role | Image |
|---|---|---|
| Komga | Comics, manga and book server with OPDS | `gotson/komga` |
| Komf | Metadata matching driven by Komga library events | `sndxr/komf` |
| komga-proxy | nginx reverse proxy in front of Komga | `nginx` |
| Suwayomi | Manga source reader and CBZ downloader | `ghcr.io/suwayomi/tachidesk` |
| Navidrome | Subsonic-compatible music server | `deluan/navidrome` |
| Duplicati | Scheduled backup of the snapshot directory | `duplicati/duplicati` |

## Features

- Comic and manga libraries indexed by Komga, with read progress tracked per user.
- Komf enriches Komga libraries with metadata. Libraries are typed (comic, manga, novel), and each type has its own provider order, so a manga series does not pick up comic-book metadata.
- Suwayomi downloads chapters as CBZ and keeps them where Komga reads them.
- Navidrome streams music over the Subsonic API, with scheduled rescans.
- Nightly backup of Komga's configuration databases, verified by log.

## Configuration decisions

### Komga behind a proxy, not published directly

Komga listens on its internal port only (`expose`, not `ports`). The nginx proxy is the single hop from the tunnel:

- `proxy_buffering off` and long read timeouts, so large CBZ downloads and page streams are not cut off.
- `X-Forwarded-Proto https` is set explicitly because TLS ends at the edge; without it, Komga generates `http://` links.
- A catch-all `server` block redirects requests with an unknown `Host` header to the canonical name instead of serving the library under any hostname.

### Komf runs non-root, with no new privileges

Komf runs as UID/GID `1000:1000` with `no-new-privileges`, and its admin port is bound to `127.0.0.1` only. It needs write access only to its own config directory.

### Navidrome music is mounted read-only

The music volume is `:ro`. Navidrome reads tags and serves streams; it has no reason to write into the library, so a compromised or buggy scanner cannot alter files.

### Shared manga folder, one writer per concern

Suwayomi writes CBZ files and Komga only reads them, both through the same bind mount. Komga's own state lives in a separate config directory, so the library folder contains only the collection.

### Memory caps and JVM tuning

Komga has a 1.5 GB memory limit with a 512 MB to 1 GB heap and G1 with string deduplication, which keeps the server responsive during large library scans. Komf uses Shenandoah with a compact heuristic and periodic native-heap trimming, because it is mostly idle and wakes up for events.

### Logs are capped

Komga uses the `local` logging driver with a 10 MB limit and three files, so a long scan cannot fill the disk.

## Backups

Komga keeps its state in SQLite databases that run in WAL mode. Copying those files while Komga writes produces inconsistent backups, and Duplicati validation fails with `DatabaseInconsistency`.

The fix is a short script that runs once a day:

1. For each `*.sqlite` file in Komga's config directory, run `sqlite3 <db> ".backup '<snapshot>'"`. This creates an atomic, consistent copy in a separate snapshot directory.
2. Stop the Duplicati container if it is running, run a one-off Duplicati backup of the snapshot directory, then start it again.
3. Append `OK` or the last lines of the failure to a log file.

The script exits non-zero on failure, so a broken backup is visible in the log instead of silently producing a useless archive.

## Screenshots

**Komga sign-in page** (the public entry point, after the proxy):

![Komga sign-in](docs/screenshots/komga-login.png)

**Suwayomi settings** (reader and downloader configuration, no library content):

![Suwayomi settings](docs/screenshots/suwayomi-settings.png)

## Deploying this layout

1. Copy `.env.example` to `.env` and set `TZ`, `MEDIA_ROOT` and `MUSIC_ROOT`.
2. Copy `komga-proxy/default.conf` and replace `ebook.example.com` with your hostname.
3. Replace every `<PLACEHOLDER>` in `docker-compose.example.yml` (publish ports) with values that fit your network.
4. `docker compose up -d`, then create the admin accounts in each application's first-run screen.

Do not publish Navidrome or Suwayomi to `0.0.0.0` on a router-facing host. Bind them to the LAN address or to loopback, and put any remote access behind the tunnel.

## Origin and configuration on this server

- Komga container created: 2026-11-06. This is the date of the initial commit.
- The other services were created within the same month (Komf in October 2026, Navidrome and Suwayomi in early November 2026).
- The configuration described here is the state of the server at the time of writing. Later changes are tracked in the commit history.

## Upstream software

Komga, Komf, Suwayomi, Navidrome, nginx and Duplicati are third-party projects with their own licenses and copyright. This repository does not vendor or redistribute their code. The compose file and nginx configuration are original configuration written for this server, released under AGPL-3.0 (see [LICENSE](LICENSE)).
