# eNMS scheduler in 4.6.5

## Standard installation

The scheduler is not embedded in the app image and does not require a separate install. The verified registry bundle includes a dedicated scheduler image; the Compose stack starts it automatically with MySQL 8.4 for its job store. The application uses SQLite by default (MariaDB optional) and Redis. The scheduler listens internally on port 8000; the standard installation does not publish that port.

The app calls the scheduler using `SCHEDULER_API_TOKEN`; scheduler callbacks to the app use `ENMS_USER` and `ENMS_PASSWORD`. These are distinct authentication paths. Use the narrowly authorized callback account required for your tasks; keep the shared token confidential. When rotating the app API credential, update the scheduler configuration deliberately and recreate the scheduler with the same Compose files.

### Check scheduler health

From the extracted registry release directory, for the default SQLite setup:

```bash
docker compose -f docker-compose.yml -f deploy/compose.sqlite.yml -f deploy/compose.registry.yml ps
docker compose -f docker-compose.yml -f deploy/compose.sqlite.yml -f deploy/compose.registry.yml logs --tail=100 enms-scheduler
```

For MariaDB omit `-f deploy/compose.sqlite.yml`. For source builds use the corresponding source Compose files, not the registry overlay.

Use the application scheduling interface to create a non-destructive scheduled test on an authorized test target. Verify the task executes at the expected time, the stored run status matches its results, and any report renders correctly. Disable test tasks afterwards.

If scheduler status is unreachable, check that both services and the scheduler database are healthy, the app and scheduler agree on the shared token and callback credentials, and that both URLs are reachable from their respective containers. Check logs privately and redact secrets before sharing them.

Back up the scheduler job database independently from the application database. Never start two scheduler instances against the same APScheduler 3 job store; disable the old scheduler before a migration to prevent duplicate execution.

## Split deployments (source checkout)

Use separate hosts or separate project names (`docker compose -p NAME`).
Keep the same `SCHEDULER_API_TOKEN` on both sides. Compose interpolates the
whole standard configuration when you select individual services. In
application-only mode, satisfy unused scheduler database variables with fresh
random values, not other systems’ credentials. The standalone scheduler file
only needs its two DB passwords, the shared token, and remote app URL and
credentials. When using that file by itself, pass the project root’s
`--env-file .env` explicitly as shown below.

- **Application and remote scheduler.** Set `SCHEDULER_ADDR` to the
  standalone scheduler's protected HTTPS URL and run
  `docker compose -f docker-compose.yml -f deploy/compose.application-only.yml up -d --build enms`. Compose starts only the app, MariaDB
  and Redis. The remote scheduler's `ENMS_ADDR` must point back to the
  protected app URL. To trust a private scheduler CA, set
  `SCHEDULER_CA_BUNDLE` to the container path of that CA file.
- **Standalone scheduler and remote application.** Set `ENMS_ADDR` to the
  app's protected HTTPS URL. Set `ENMS_USER` and `ENMS_PASSWORD` for its REST
  API, and leave `VERIFY_CERTIFICATE=1`. Run
  `docker compose --env-file .env -f deploy/compose.scheduler.yml -f deploy/compose.remote-scheduler.yml up -d --build`.
  Only MySQL and the scheduler start. Without the loopback overlay, no port
  is published. The overlay binds only to loopback; route traffic through a
  dedicated HTTPS reverse proxy
  and restrict its source to the remote application. Do not publish port
  8000 on all host interfaces. Forward the
  `X-eNMS-Scheduler-Token` header to the upstream without logging it.

Both directions are distinct: eNMS authenticates scheduling operations
with the shared token, and the scheduler authenticates task callbacks with
eNMS REST credentials. Keep the scheduler a single instance per job
database; an APScheduler 3 SQL job store is not a distributed worker lock.



These advanced split configurations use the source checkout. Do not publish the scheduler directly to the internet. For the standard single-host registry installation, use the bundled Compose configuration without rebuilding or editing Dockerfiles.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
