# OffARO Server

[![Docker image](https://img.shields.io/docker/v/offaro/offaro-server?sort=semver&logo=docker&label=docker%20hub)](https://hub.docker.com/r/offaro/offaro-server)
[![Latest release](https://img.shields.io/github/v/release/OffARO/OffARO-Server?sort=semver)](https://github.com/OffARO/OffARO-Server/releases)

The optional server for [OffARO](https://offaro.io) — a small relay that keeps a
live **Event** in sync across several OffARO operators (positions, drawings, the
Event log and tracked stations, in real time).

It is **content-agnostic**: every Event is end-to-end encrypted by the clients, so
the server only ever stores **opaque ciphertext** and never sees the Event
password. Running one does not let you read anyone's data.

Most operators never need a server — a new Event is local-only by default. Run one
when a club (KO) or a group of remote operators needs to share live Events.

> This repository distributes the ready-to-run server: the **Docker image** and the
> **desktop app installers**. The source lives in a separate repository.

---

## Run with Docker (recommended for a permanent server)

The image is published on Docker Hub as **`offaro/offaro-server`** — no source
checkout needed.

```bash
docker run -d --name offaro-server \
  -p 17777:17777 \
  -v offaro-data:/data \
  -e OFFARO_NAME="My OffARO Server" \
  offaro/offaro-server:latest
```

Or with Compose — grab [`docker-compose.example.yml`](docker-compose.example.yml)
and:

```bash
docker compose -f docker-compose.example.yml up -d
```

The SQLite database lives under `/data`; keep it on a named volume (as above) so
Events survive a restart. OffARO clients then add the server by its host and port
(default **17777**), or discover it automatically on the LAN.

**Internet-facing?** Don't expose plaintext 17777 to the internet — put a TLS
reverse proxy in front (clients then get the 🔒 TLS indicator). The example compose
file includes a ready nginx-proxy-manager variant in its comments.

## Desktop app (macOS / Windows / Linux)

Prefer a click-to-run server on a laptop? Download an installer from the
[**Releases**](https://github.com/OffARO/OffARO-Server/releases) page. The desktop
app runs an embedded server, lives in the system tray, shows a live dashboard, lets
you name your server, and advertises it on the LAN so clients find it under
*Found on your network*.

> The installers are currently **unsigned**, so macOS Gatekeeper / Windows
> SmartScreen will warn on first launch — open it anyway (right-click → Open on
> macOS; "More info → Run anyway" on Windows).

## Configuration

Set options as environment variables (Docker) or in a JSON config file
([`config.example.json`](config.example.json), passed with `OFFARO_CONFIG`). The
most common:

| Environment variable | Purpose | Default |
|---|---|---|
| `OFFARO_NAME` | Name clients see on the LAN | `OffARO Server` |
| `OFFARO_PORT` | Listen port | `17777` |
| `OFFARO_TRANSPORT_PSK` | Extra transport encryption (optional) | *(none)* |
| `OFFARO_STATS_TOKEN` | Bearer token to expose `/stats` remotely | *(loopback only)* |
| `OFFARO_TRUST_PROXY` | Honour `X-Forwarded-For` behind a TLS proxy | `false` |
| `OFFARO_ANNOUNCE` | Advertise on the LAN via mDNS | `true` |
| `OFFARO_ENDED_RETENTION_DAYS` | Keep ended Events (days) | `7` |
| `OFFARO_LOG_LEVEL` | Log level | `info` |

The full reference (every flag, environment variable and config-file key) is in the
OffARO client's in-app **Help → Running a Server**.

## Endpoints

| Endpoint | Purpose |
|---|---|
| `GET /status` | Open liveness + capabilities + transport mode |
| `POST /sar/rpc` | Control operations (opaque encrypted envelope) |
| `WS /sar/stream` | Live event push |
| `GET /stats` | Aggregate stats for the dashboard — token-gated |

## Security

- **Event content is always end-to-end encrypted** (AES-256-GCM) by the clients; the
  server stores only ciphertext and never receives the Event password.
- **TLS** is provided by a reverse proxy in front of the server (the server itself
  speaks plain HTTP/WS); set `OFFARO_TRUST_PROXY=true` behind one.
- A **transport pre-shared key** (`OFFARO_TRANSPORT_PSK`) can wrap the transport in
  an extra layer on open networks — independent of, and underneath, the content
  encryption.
