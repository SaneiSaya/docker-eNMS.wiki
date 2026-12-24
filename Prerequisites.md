# Deployment prerequisites

## Standard registry installation

- Linux x86-64 (linux/amd64), Docker Engine running and Docker Compose v2.24.4 or newer.
- Python 3, `flock`, `curl`, `tar` and `sha256sum`.
- At least 5 GiB free storage, plus room for runtime data, logs and backups.
- Outbound HTTPS access to GitHub, GHCR and supporting image registries.
- Permission to use Docker and a trusted host. Docker access is privileged; use your organization's approved access controls.

Verify the environment before starting:

```bash
uname -m
docker version
docker compose version
df -h .
command -v python3 flock curl tar sha256sum
```

The standard install creates its own networks and persistent volumes. It does not require an existing database, reverse proxy, Git checkout, or HashiCorp Vault. MariaDB is optional for the registry application database; the scheduler always has its own MySQL job database.

## Secure access and persistence

- The default application binding is loopback, port 5000. For remote administration, use an approved TLS proxy or SSH tunnel, rather than exposing the application, scheduler or database ports directly.
- Keep the generated `.env` owner-only (mode 600). Unique initial credentials are generated; there is no universal default admin password.
- Keep the application and scheduler databases, persistent volumes, and original secret keys backed up separately. Do not remove or replace volumes when following new documentation.
- Before an upgrade, test the source and target data layout, take consistent backups and have a rollback procedure.

## Advanced source-checkout options

Git and supporting build dependencies are needed if building from source instead of using GHCR. The optional proxy and Vault overlays are source-checkout features, not part of the fresh registry archive.

### Optional NGINX and Vault (source checkout)

#### Host-based NGINX

For host-based NGINX, point the application upstream at
`http://127.0.0.1:5000`. Terminate TLS there, forward the original Host
and trusted `X-Forwarded-Proto`, and preserve WebSocket upgrades if you
use those features. The default configuration does not expose the legacy
per-session terminal ports; keep them behind an authenticated, restricted
proxy if you need that optional deployment. Set `SERVER_URL` to the externally used HTTPS URL.
Set `FORWARDED_ALLOW_IPS` only to the actual trusted proxy source address
as seen from the container, not a wildcard. The app is also usable directly
on the host without NGINX.

#### NGINX in another Docker project on the same host

Use [Docker Compose external networking](https://docs.docker.com/compose/how-tos/networking/#use-an-existing-network) so Compose reattaches eNMS when it recreates the container. A one-off `docker network connect` is not part of the service definition. This overlay attaches only the application to the existing proxy network; MariaDB, MySQL, Redis, and the scheduler keep their original networks and ports. The standard install does not require NGINX or an external network.

Set `SERVER_URL` in `.env` to the externally reachable HTTPS base URL without a trailing slash. Include the application prefix if applicable. The proxy overlay removes host port publishing. Container health checks still use internal port 5000. After deployment generate a fresh report and verify its results link.

1. Verify NGINX and eNMS are on the same Docker host and that `docker network inspect nginx_proxy` succeeds. If the operator uses a different existing network, set `ENMS_PROXY_NETWORK` in the eNMS `.env`. Declare the same network as external in the NGINX Compose project and attach the NGINX service to it there as well.
2. Keep your existing checkout path, Compose project name, and `.env`. Run the following from the eNMS checkout, using the same `-p` argument if you originally set it explicitly:

   ```sh
   docker compose -f docker-compose.yml -f deploy/compose.reverse-proxy.yml config --quiet
   docker compose -f docker-compose.yml -f deploy/compose.reverse-proxy.yml up -d --no-deps --wait enms
   ```

   For SQLite deployments, preserve the SQLite overlay before the reverse-proxy overlay. Use the same applicable files on every command that can recreate eNMS, including future `up --build` upgrades. The standard `./install.sh` currently uses only the base file; for a proxy-connected install, use the two-file Compose commands instead. Do not run `down -v`; this change does not require rebuilding the image, recreating the databases, or deleting volumes.
3. Configure the containerized NGINX upstream as `http://enms:5000`, not a container IP. If multiple eNMS deployments share the network, set a unique `ENMS_PROXY_ALIAS` per project and use that alias for its upstream. Validate NGINX with `nginx -t` and reload it if an existing upstream still points at an old container address after recreation. Verify the external HTTPS URL returns the expected responses for GET and HEAD.

Keep the external network limited to trusted proxy and app services. If using forwarded headers, set `FORWARDED_ALLOW_IPS` to the trusted proxy source address as seen by eNMS, not a wildcard. Keep TLS at NGINX and use the loopback binding only for standalone or host-proxy deployments.

#### Vault

For an existing Vault, set `ENMS_VAULT_ENABLED=1`, a trusted HTTPS
`VAULT_ADDR` and the application-scoped `VAULT_TOKEN`; initialize policy and
credential storage before enabling it. For a single-host lab Vault, use
`docker compose -f docker-compose.yml -f deploy/compose.vault.yml up -d vault`,
initialize and unseal it with `docker compose` using the same two files,
then enable eNMS with a scoped token and restart the app using those files.
The sample Vault uses a persistent named volume, is not in dev mode, and
does not publish a port. It uses HTTP on an isolated Docker bridge and is
not a substitute for a properly secured TLS Vault cluster. Never store
unseal keys or a root token in the app's `.env`. Back up Vault storage and
retain unseal recovery material separately. For optional services on fresh
hosts, consult your organization's trust, backup and scan requirements.



**NGINX is the recommended reverse proxy for eNMS 4.6.5**, based on validation in a test deployment. For remote access, use a TLS-terminating proxy; for local-only use, a separate proxy is optional. Neither NGINX nor Traefik is bundled with the standard deployment. Operators may configure Traefik or another suitable proxy separately, but modern Traefik configuration has not been validated for this release. The old Traefik recipe, manual unseal-key configuration, and public scheduler-port examples are historical and are not current setup instructions.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
