# Operations

Operator notes for running, moving, and troubleshooting MorpheDeck. See
[README.md](../README.md) for the overview and quick start and
[docs/api.md](api.md) for the API reference.

## Telegram delivery at scale

The cloud Bot API allows 50 MB per document, which YouTube-sized APKs exceed.
For larger files, run the optional local Bot API profile:

```bash
docker compose --profile telegram-local up -d
```

Set `TELEGRAM_API_ID` and `TELEGRAM_API_HASH` in `.env`, then point **Bot API
base** at `http://telegram-bot-api:8081`.

Delivery failures keep the artifact and can be retried from History without
rebuilding. `data/patchdeck.db` contains a `delivery_history` ledger keyed by
artifact SHA-256, chat ID, and forum topic ID. A successful upload is recorded
before the job is considered complete, so the same APK is never uploaded to
the same destination again after a restart, container recreation,
redeployment, or migration. The ledger survives artifact retention because it
is not tied to the artifact file.

Legacy `deliveries` rows with `status=sent` are backfilled automatically on
startup. Failed deliveries can be retried. An interrupted `sending` entry is
deliberately not auto-resent because the upload may have reached Telegram
before the process died. The per-artifact view is exposed at
`GET /api/artifacts/{id}/deliveries`.

## Signing key backup and restore

The keystore is created once on first start and never regenerated
automatically. Back up both files together:

```bash
docker compose stop patchdeck
tar czf patchdeck-signing-backup.tgz -C data keystore.jks keystore.pass
docker compose start patchdeck
```

Store the archive offline. To restore, put both files back with the same
names and permissions (`0600`). Do not let MorpheDeck create a fresh key while
the old one is missing: Android rejects updates signed with a different key.

## Security model

- Non-root container user; no Docker socket, no privileged mode, no host
  mounts beyond `/data`.
- API token required for sensitive endpoints; constant-time comparison;
  secrets are never included in API output or logs.
- Patch sources are untrusted until marked trusted; bundle SHA-256 is stored
  and GitHub asset digests are verified when provided.
- URL validation blocks loopback, private, and link-local destinations by
  default; private URLs need an explicit setting, such as a local metadata
  server.
- Downloads have size limits and timeouts; path traversal is blocked by
  resolving paths under the data root.
- Subprocesses run without a shell; temporary directories are per-job and
  cleaned in `finally`.
- Signed output is verified with `apksigner`; the certificate must match the
  persistent keystore.
- Retention never removes the newest successful artifact.

The container runs the officially downloaded Morphe CLI and the patch bundles
you add. Those are executable third-party code; review sources before trusting
them. Use MorpheDeck only for applications you are authorized to modify.

## Updating

```bash
git pull
docker compose build
docker compose up -d
```

The data volume and keystore stay in place. Pin a new Morphe CLI version in
the `Dockerfile` build args when you intentionally upgrade the patcher.
Changing it changes the build fingerprint and triggers one rebuild per
profile.

## Migrating an installation

Treat `data/` as the complete state: `patchdeck.db` (profiles, jobs,
artifacts, delivery ledger), `keystore.jks`, `keystore.pass`, `bundles/`,
`artifacts/`, `uploads/`, `logs/`, and `api_token`. Copy it only while the
source service is stopped so SQLite WAL is not split across two hosts:

```bash
# old host
cd /path/to/patchdeck
docker compose stop patchdeck
tar czf /tmp/patchdeck-data.tgz -C . data
sha256sum /tmp/patchdeck-data.tgz

# new host, same or newer MorpheDeck version
tar xzf patchdeck-data.tgz -C /path/to/patchdeck
chmod 600 data/keystore.pass data/api_token
docker compose up -d
```

Set `PATCHDECK_SCHEDULER=0` in the new host's `.env` while validating, then
restart with `PATCHDECK_SCHEDULER=1` only after the old instance is stopped.
Verify `/api/health`, the profile list, and
`GET /api/artifacts/{id}/deliveries` before enabling the scheduler on the new
host. Never run both schedulers at once: stop the old container first, or set
every old profile to `schedule=disabled`. After the new instance is verified,
remove the old deployment and keep the tarball as a rollback. The delivery
ledger is enforced inside the copied database, so even a migrated artifact
with the same SHA-256 will not be re-uploaded to a destination that already
received it.

## Troubleshooting

- **`/api/health` fails:** check `docker compose logs patchdeck`; the
  healthcheck runs the same endpoint inside the container.
- **Source refresh fails:** transient DNS or network errors are retried. If
  it persists, check that the container can reach `api.github.com` and
  `archive.org`. Refresh is queued, so inspect the job log in History.
- **No compatible version:** refresh the source, check the patch selection's
  target intersection, or pin a version the bundle declares.
- **Patch run fails:** read the job log. The CLI remains the authority on
  compatibility; a selected patch may require a different app version or a
  different source.
- **Telegram "too large":** configure the local Bot API profile and API base;
  the artifact is kept locally.
- **`signature verification failed`:** do not reuse an artifact from a
  different keystore; restore `keystore.jks` and `keystore.pass` from backup.
- **Disk growth:** lower the retention count or days; the newest artifact is
  always kept. Cached bundles remain after source deletion and can be removed
  from `data/bundles` when no source uses them.

## Known limitations

- APKMirror is opt-in and requires a reachable FlareSolverr sidecar; it is not
  in the default provider order.
- The archive.org catalog does not contain every app or version. APKPure is
  best-effort and can rate-limit or change markup.
- Google Play downloads, ADB installs, and root or Magisk module generation
  are out of scope.
- Split-base conversion uses APKEditor for full-resource universal APKs. The
  internal ABI-only helper is a fallback when APKEditor is unavailable. A
  standalone split base without the matching bundle is rejected.
- Telegram cloud delivery is limited to 50 MB per file; use the optional local
  Bot API server.
- Third-party `.mpp` bundles without `patches-list.json` expose less metadata,
  notably experimental flags and original signing certificates.
- The web UI has no multi-user accounts: one API token for a private
  self-hosted deployment.
- Only one build runs at a time by design to bound peak memory.

## Measured on the test VPS

Measurements from the deployment on a 4-vCPU, 7.6 GB Debian 13 VPS
(2026-12-03). These are observed values, not estimates.

- Docker image: 557,002,903 bytes (about 531 MiB).
- Idle container: 23 to 57 MiB RSS, 0.01 to 0.12% CPU.
- YouTube Music `9.30.53`, 62 official patches: about 185 s wall clock cold
  (provider discovery and download), patch phase 14.8 s, peak JVM RSS 976 MB,
  artifact 78,915,459 bytes.
- Same build locally outside Docker: 28.4 s wall clock, peak 1,076 MB
  (network and provider calls were warm).
- Persistent data after one build and one source bundle: about 95 MB (76 MB
  artifact, 19 MB bundle, database and logs).

These numbers vary with network conditions and app size.

## Tests

```bash
python3 -m unittest discover -s tests -v
```

42 tests cover version ordering, metadata parsing, default and custom
selection, duplicate-name handling, option validation, fingerprinting, APK
binary manifest parsing, split bundle inspection, provider fallback and
preference, scheduling and cron, CLI argument construction, Telegram multipart
delivery, and API authentication and UI static serving.

The Docker end-to-end test used the real official bundle and a real YouTube
Music APK; see the measurements above. APKMirror, real Telegram delivery, and
the optional local Bot API container are not claimed as tested.
