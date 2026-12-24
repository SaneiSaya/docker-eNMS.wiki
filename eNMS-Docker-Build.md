# Docker deployment: eNMS 4.6.5

## Recommended: install from the GitHub Container Registry (GHCR)

The [verified 4.6.5 registry release](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) is intended for **fresh Linux/amd64 installations**. It includes the exact digest-pinned application and scheduler images, Compose files and installer, so you do not need Git, a source build, or a registry login.

### Prerequisites

- Linux x86-64 with Docker Engine running, Docker Compose v2.24.4 or newer and permission to run Docker.
- Python 3, `flock`, `curl`, `tar`, `sha256sum` and at least 5 GiB of free disk; allow additional space for runtime data and backups.
- Outbound HTTPS access to GitHub, GHCR and the supporting image registries.

### Fresh install

On a trusted Linux host, download the versioned archive, manifest and checksums from the release:

```bash
(
set -euo pipefail
mkdir -p enms-download
cd enms-download
release=https://github.com/SaneiSaya/docker-eNMS/releases/download/v4.6.5-r1
curl -fLO "$release/enms-4.6.5-df560a837ac1-51492929834-2.tar.gz"
curl -fLO "$release/enms-release.json"
curl -fLO "$release/SHA256SUMS"
sha256sum -c SHA256SUMS
tar -xzf enms-4.6.5-df560a837ac1-51492929834-2.tar.gz
cd enms-4.6.5-df560a837ac1-51492929834-2
./install.sh --registry
)
```

Run the extraction and installer only if checksum verification succeeds. The installer validates the digest-pinned image references, platform and source revision, creates a protected `.env` with unique secrets for a new project, pulls the prebuilt images and waits for startup without building the application or scheduler. It prints the local URL. Sign in as `admin` using the initial password privately stored in the owner-only `.env` (mode 600). Never share that file or its values.

The default registry installation has **four services**: eNMS with persistent SQLite application data, a separate scheduler, persistent MySQL scheduler database and Redis. No MariaDB container is started. If you prefer MariaDB for a new application database, choose this at the initial install instead:

```bash
./install.sh --registry --app-db mariadb
```

This starts the additional MariaDB service. The scheduler still uses its separate MySQL database. Do not switch an existing database backend by changing the flag.

### Manage a registry installation

Run Compose from the extracted release directory; keep the generated `.env`, project name, and persistent volumes together. For SQLite, include all three files:

```bash
docker compose -f docker-compose.yml -f deploy/compose.sqlite.yml -f deploy/compose.registry.yml ps
docker compose -f docker-compose.yml -f deploy/compose.sqlite.yml -f deploy/compose.registry.yml logs --tail=100 enms
```

For the MariaDB option, omit `-f deploy/compose.sqlite.yml`. Use the same file set for routine Compose operations. Re-running `./install.sh --registry` verifies the same release and reuses existing state; do not use `--build`, change digest references, or run `down --volumes`. The registry bundle intentionally does not implement an in-place upgrade from a different release, split deployments, or external proxy/Vault overlays. For an existing deployment, retain the original `.env` and take consistent database and volume backups before following a separately validated migration/upgrade procedure. The advanced source-checkout options below are not files included in the fresh-install registry bundle.

The exact source revision and immutable app/scheduler digests are recorded in `enms-release.json`. Both fresh database modes were tested using the published images, and anonymous downloads were independently verified. Linux/amd64 is the tested platform.



## Alternative: build from a source checkout

Use a trusted Linux host with Git, Docker Engine, the Compose v2 plugin,
OpenSSL and network access to package and image repositories. The application
and scheduler are built from the checked-out repository; no eNMS archive or
prebuilt eNMS image is required. Docker still pulls base images and database
services. New installs use empty volumes; take separate backups before
migrating any existing deployment.

## Automated source installation

From the Git checkout, run `./install.sh`. It checks Docker and Compose,
generates unique secrets into a new owner-only `.env` if this project has
no existing state, builds the two images from the selected source revision,
and waits for the complete stack. If `.env` already exists, it is reused
unchanged. Restore the original file if an existing project has lost it.
Keep the protected `.env` and volume backups together; never copy secret
values into a ticket or a shared log. The installer reports the URL and
where to read the initial admin password privately. It requires Git,
Python 3, `flock`, Compose v2 with `--wait-timeout`, and 5 GiB free disk.
This section applies to the source build only. The verified registry release is described above.

MariaDB is the default for **source builds**. For a new SQLite-based deployment,
run `./install.sh --app-db sqlite`; the scheduler still uses separate MySQL.
For switching a current acceptance app without losing its admin password or
deleting MariaDB, follow [the SQLite acceptance runbook](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/sqlite-acceptance.md).



To build the exact published source instead of downloading the registry bundle, clone the repository and check out the verified tag. The source installer defaults to MariaDB; explicitly select SQLite for the same database architecture as a default registry installation.

```bash
git clone --branch v4.6.5-r1 https://github.com/SaneiSaya/docker-eNMS.git docker-enms
cd docker-enms
./install.sh --app-db sqlite
```

For manual source configuration, migration, isolation of optional demo data, and advanced proxy deployments, follow the [complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md).

## Persistent state and upgrades

- **SQLite or MariaDB** holds application state; **MySQL** holds the scheduler job
  store. Back up the application database and scheduler database separately. For SQLite, use a consistent SQLite backup rather than copying a live database file. `docker compose down` keeps
  volumes; `docker compose down -v` destroys project volumes. Do not use
  `-v` for routine shutdowns or rebuilds.
- Named volumes also keep application setup JSON, files (including
  playbooks), device configuration history, projects, logs, and Redis data.
  Use a protected configuration-copy or restore procedure for administrator
  changes. Do not bind-mount source over `/eNMS` or scheduler code.
- Keep the Fernet and Flask secret keys stable when rebuilding or restoring.
  Database init environment variables only apply to a new DB volume;
  rotate existing database credentials through the database itself.
- This standard layout does not copy legacy bind-mounted host paths or
  migrate jobs automatically. An existing SQLite job store remains a
  separate source to back up and migrate deliberately. Do not point a
  new service at an untrusted serialized job database. Disable the old
  scheduler before enabling the replacement to avoid duplicate callbacks.
- The app/scheduler image CI report does not cover supporting databases,
  Redis, Vault, reverse proxies or your host. Scan your exact deployed
  images as part of deployment review.


## Verify before use

Check Compose health, sign in using the generated administrator credentials, and test a harmless manual service run plus a scheduled run. Verify that results and reports appear after completion. Only enable real automation after verifying credentials, permissions and the target inventory. Do not run sample workflows on production-connected systems.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
