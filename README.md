# MorpheDeck

Self-hosted APK patch automation for **Morphe-compatible** patch bundles. It
discovers compatible app versions, downloads the original APK, runs the
official Morphe CLI, signs the result with a persistent key, keeps a build
history, and optionally delivers the APK to Telegram.

MorpheDeck is deliberately small: Python standard library only, SQLite, a
vanilla HTML/CSS/JS UI, one container, and no LLM or external SaaS dependency.

![MorpheDeck dashboard](docs/assets/dashboard.png)

> MorpheDeck is an independent project. It is not affiliated with Morphe or
> any app vendor. Morphe, its CLI, and patch bundles are separate upstream
> projects under their own licenses. MorpheDeck invokes the CLI as an external
> process and does not redistribute patched applications.

## What it does

- Tracks application profiles such as YouTube, YouTube Music, Reddit, or any
  app supported by a patch source.
- Manages patch sources: GitHub or GitLab repositories, metadata JSON URLs,
  and local `.mpp` or `.rvp` bundles.
- Resolves the newest app version supported by all selected patches.
- Downloads the original APK, APKM, or XAPK from archive.org, APKPure, or an
  optional APKMirror path through a FlareSolverr sidecar.
- Runs the Morphe CLI sequentially, signs with a persistent keystore, verifies
  the signed APK, and stores it atomically.
- Converts split-base results into standalone universal APKs, merging ABI
  native libraries and removing split requirements from the binary manifest.
- Skips builds when the deterministic fingerprint has not changed.
- Sends successful builds to Telegram, with retries and an optional local Bot
  API server for files over 50 MB.
- Exposes everything through a JSON REST API and a no-build-step web UI, plus
  a Hermes skill for natural-language operations.

## Architecture

```text
Browser / curl / Hermes -> HTTP API + UI -> SQLite (sources, profiles, jobs, artifacts)
                                      -> sequential job worker + scheduler
                                      -> source manager -> provider resolver -> Morphe CLI
                                      -> apksigner verify -> artifact store -> Telegram (optional)
```

## Quick start

Requirements: Docker with Compose, about 1 GB for the image and 2 to 4 GB for
builds. 64-bit amd64 or arm64 hosts are supported.

```bash
git clone <your-fork-url> patchdeck
cd patchdeck
cp .env.example .env
docker compose up -d
```

Read the generated API token:

```bash
cat data/api_token
```

Open `http://127.0.0.1:3180`, paste the token, then:

1. Add or refresh the `MorpheApp/morphe-patches` source.
2. Open **Apps -> + Add app** and enter a name and package.
3. Open the profile, choose **Patches** (Default or Custom), and save.
4. Press **Check**, then **Build**.

The default Compose binding is loopback-only. Put Nginx Proxy Manager or
another reverse proxy in front if you need remote access.

For Portainer, create a stack from this repository with the same `compose.yaml`,
add the environment variables from `.env.example`, map a persistent volume to
`/data`, and publish the port to your proxy. Do not mount the Docker socket
and do not run the container privileged.

## Configuration

Runtime settings live in SQLite and are editable from **Settings**. Environment
variables cover bootstrap and container wiring:

| Variable | Purpose |
| --- | --- |
| `PATCHDECK_DATA_DIR` | Persistent data root (default `/data`) |
| `PATCHDECK_TOKEN` | API token; generated at `data/api_token` when empty |
| `PATCHDECK_PORT` / `PATCHDECK_BIND` | HTTP listener |
| `PATCHDECK_TZ` | Default timezone (`Europe/Rome`) |
| `PATCHDECK_CLI_JAR` / `PATCHDECK_APKSIGNER_JAR` | Tool paths in the image |
| `PATCHDECK_JAVA_OPTS` | JVM heap, default `-Xmx4g`; Compose uses `-Xmx3g` |
| `PATCHDECK_GITHUB_TOKEN` | Optional GitHub token, raises refresh rate limits |
| `PATCHDECK_MAX_UPLOAD_MB` | Manual upload limit |
| `PATCHDECK_SCHEDULER` | Set to `0` to disable the built-in scheduler |
| `TELEGRAM_BOT_TOKEN` | Optional environment fallback for the bot token |

Keep real secrets out of the service `.env` and Compose file. This deployment
stores the Telegram token in `~/hermes-workspace/.secrets/patchdeck.env` with
mode `0600`.

Persistent data lives under the data directory:

```text
data/
├── api_token            # generated API token, mode 0600
├── keystore.jks         # signing identity, mode 0600
├── keystore.pass        # keystore password, mode 0600
├── patchdeck.db         # SQLite
├── artifacts/<profile>/ # signed APKs
├── bundles/source-*/    # cached .mpp bundles
├── logs/job-*.log       # build logs
├── morphe/              # Morphe CLI cache
├── tmp/                 # per-job scratch
└── uploads/             # manual APK uploads
```

## Core concepts

### Sources

Supported source kinds: GitHub repository (`owner/repo`), GitLab project,
metadata URL returning the `patches-bundle.json` shape, and local `.mpp` or
`.rvp` upload. Sources are untrusted by default except the pre-installed
official Morphe source; a source must be trusted before its patches can run.
Refreshes run as background jobs and store metadata and bundle digests in
SQLite.

Official metadata (`patches-list.json`) supplies option types, defaults,
allowed values, experimental targets, signing certificates, and package names.
For third-party bundles without that JSON, MorpheDeck parses CLI output; some
metadata may be unavailable and the CLI remains the compatibility gate.

### Profiles and patches

A profile stores name, package, enabled state, source IDs, channel, optional
app-version pin, architecture, provider order, patch mode and options,
schedule, Telegram destinations, retention, and experimental preference.

**Default mode** uses upstream recommended patches. **Custom mode** stores
per-patch flags and option values keyed by patch name (and scope when upstream
exposes duplicate names). Missing or renamed patches are reported instead of
silently dropped. Option values are validated against metadata type and
required rules. Architectures refer to the target APK, never the Docker host;
the default is `arm64-v8a`.

### APK discovery

Provider order defaults to `archive_org,apkpure` and is configurable globally
or per profile. `archive.org` (`jhc-apks`) is the primary source and needs no
CAPTCHA or browser. APKPure is the fallback for versions not in the archive.
APKMirror is opt-in per profile through a FlareSolverr sidecar. Manual URLs and
uploads are also supported.

Every downloaded APK is checked for package, version, architecture, ZIP
integrity, and, when metadata provides it, the original signing certificate.
Split bundles are patched on their base and merged into a universal APK; a
standalone split without its matching bundle is rejected.

### Scheduling

Per-profile schedules support `manual`, `daily`, `weekly`, `monthly`, a
five-field `cron` expression, or `disabled`. The built-in scheduler is
independent of Hermes. A deterministic fingerprint of app version, source
bundle digests, selected patches and options, CLI version, architecture, and
signing certificate prevents duplicate builds and uploads. Failed builds never
replace the last successful artifact.

### Telegram delivery

Configure the bot token, default chat ID, and optional forum topic in
**Settings**. Per-profile destinations override the global one. `GET` and
`PATCH /api/settings` never return the token.

`patchdeck.db` keeps a delivery ledger keyed by artifact SHA-256, chat ID, and
forum topic ID, so the same APK is never uploaded twice to one destination,
including after restarts or migration. Failed deliveries can be retried from
History without rebuilding. The cloud Bot API caps documents at 50 MB; see
[docs/OPERATIONS.md](docs/OPERATIONS.md) for the optional local Bot API profile.

### Signing keys

The keystore is created once on first start and never regenerated
automatically. Future builds signed with the same key install over previous
builds. Back up `keystore.jks` and `keystore.pass` together and keep the
archive offline. Never let MorpheDeck create a fresh key while the old one is
missing; Android rejects updates signed with a different key.

## REST API

See [docs/api.md](docs/api.md) for endpoints, authentication, fields, and
response shapes. All endpoints except `/api/health` require
`Authorization: Bearer <token>`. Errors use the shape
`{"error": {"code": "...", "message": "..."}}`.

```bash
TOKEN=$(cat data/api_token)
curl -s -H "Authorization: Bearer $TOKEN" http://127.0.0.1:3180/api/dashboard
curl -s -X POST -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' \
     -d '{}' http://127.0.0.1:3180/api/profiles/1/check
```

The Hermes skill in [hermes-skill/SKILL.md](hermes-skill/SKILL.md) maps
natural-language operations to these endpoints.

## Operations

Updating, migrating an installation, troubleshooting, security model,
limitations, measured performance, and tests are documented in
[docs/OPERATIONS.md](docs/OPERATIONS.md).

## License

MorpheDeck source is MIT-licensed; see [LICENSE](LICENSE) and
[NOTICE](NOTICE). Morphe and its patches remain under their own licenses and
are invoked as external tools; no Morphe code is included in this repository.
