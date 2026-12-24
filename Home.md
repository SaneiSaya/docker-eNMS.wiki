# Docker eNMS 4.6.5

Welcome to the Docker eNMS deployment and operations wiki. This documentation describes the verified registry release **v4.6.5-r1** and its accompanying source-build alternative. eNMS is an open-source, vendor-agnostic network automation platform.

## Start here

- [Announcements](https://github.com/SaneiSaya/docker-eNMS/wiki/Announcements): current release, changes and community discussions.
- [Prerequisites](https://github.com/SaneiSaya/docker-eNMS/wiki/Prerequisites): Linux, Docker Compose, storage, access and security requirements.
- [eNMS Docker Build](https://github.com/SaneiSaya/docker-eNMS/wiki/eNMS-Docker-Build): recommended prebuilt registry installation, optional MariaDB, source builds and routine operations.
- [eNMS Scheduler](https://github.com/SaneiSaya/docker-eNMS/wiki/eNMS%E2%80%90Scheduler): automatic scheduler deployment, verification and advanced split deployments.
- [GitHub Integration](https://github.com/SaneiSaya/docker-eNMS/wiki/Github-Integration): optional configuration-history repository setup and credential handling.

## Recommended deployment

Download the [verified 4.6.5 release](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1), check the attached SHA256SUMS, extract the archive and run `./install.sh --registry` on Linux/amd64. No source build, registry login, separate scheduler installation, external proxy or Vault is required for the standard fresh install.

| Service | Default registry install | Optional MariaDB |
| --- | --- | --- |
| eNMS application | SQLite (persistent) | MariaDB (persistent) |
| Independent scheduler | Included | Included |
| Scheduler job store | MySQL (persistent) | MySQL (persistent) |
| Redis | Included | Included |

This bundle is for fresh deployments, not automatic in-place upgrades. Follow the [complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md) and preserve the existing application database, scheduler database, volumes, and protected `.env` before migrating any older installation.

The project is based on [upstream eNMS](https://github.com/afourmy/eNMS); see the source repository's license and attribution. Earlier wiki revisions remain available in each page's history. Do not follow legacy Docker, credential, proxy or scheduler instructions from those revisions on current releases.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
