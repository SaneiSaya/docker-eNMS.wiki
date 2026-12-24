# Optional GitHub integration

eNMS can read configuration history from a Git repository. This is separate from pulling the public eNMS container images or building the application source; no GitHub account or token is required for fresh registry installation.

The Compose application receives these optional variables from the protected `.env`:

| Setting | Purpose |
| --- | --- |
| `ENMS_GIT_REPOSITORY` | Configuration-history repository URL, without credentials |
| `GITHUB_API_TOKEN` | Optional GitHub API credential; leave unset unless your integration requires it |
| `GIT_USER_NAME` and `GIT_USER_EMAIL` | Optional Git identity variables |

For a new test deployment, edit the protected project's `.env` with a repository URL suitable for your application's configuration data. Example (replace with an authorized test repository):

```dotenv
ENMS_GIT_REPOSITORY=https://github.com/example-org/example-network-config.git
```

The Docker-managed configuration uses this value for the app's Git repository. eNMS stores its local repository under `/eNMS/network_data`, backed by the `app-network-data` named volume. Its Git-content update pulls an existing checkout or clones the configured repository, then updates configuration data from Git.

**Do not** use credentials embedded in the remote URL, hardcoded tokens in settings JSON, a global entrypoint script, or tokens in Dockerfiles or public examples. A GitHub API token environment variable is not a guarantee that Git remote authentication is configured. For private repositories, configure and test an approved, least-privilege authentication mechanism separately; use read-only access where reading history is sufficient. Keep configuration repositories private when they contain sensitive network data and avoid broad permissions. Do not change a preexisting checkout's remote or replace the network-data volume without a verified backup and migration plan.

After a configuration change, recreate only the application service using the same Compose files and project name. For the default registry installation:

```bash
docker compose -f docker-compose.yml -f deploy/compose.sqlite.yml -f deploy/compose.registry.yml up -d --no-deps --no-build --wait enms
```

For MariaDB omit the SQLite overlay. For source builds use their applicable overlays. Do not rebuild a registry image or change the digest references to configure Git access.

Test the Git-content update against an approved test repository with synthetic device configuration data. Confirm actual clone or pull success and expected history; a successful container health check or a generic status line alone does not establish that Git authentication or the update worked. Do not treat this page as a validated private-repository integration recipe.

For source contribution and release packaging, use the [project repository](https://github.com/SaneiSaya/docker-eNMS), a topic branch and a pull request. Keep Git author identity and authentication separate from eNMS deployment configuration.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
