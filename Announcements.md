# Release announcements

## eNMS 4.6.5 — verified Docker registry distribution

The [v4.6.5-r1 release](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) is the current verified 4.6.5 distribution. It supersedes the earlier 4.6.5 distribution without rewriting its original source tag. The release includes:

- Digest-pinned prebuilt eNMS and scheduler images from GitHub Container Registry.
- Checksum-verified installer for fresh Linux/amd64 deployments; SQLite-first application database, separate persistent MySQL scheduler database and Redis, with optional MariaDB.
- Ansible named credentials, OpenSSH private-key support, structured task results and HTML reports.
- Files Manager discovery/watchdog fixes and workflow-editor improvements.
- jQuery 3.6.4 and CodeQL remediation.

Both fresh database modes passed automated installation testing; the published app and scheduler images and layers were independently verified. The exact image digests and source revision are in the release manifest. Scan your specific host and supporting images as part of deployment review.

## Get started

See [Prerequisites](https://github.com/SaneiSaya/docker-eNMS/wiki/Prerequisites) and [Docker installation](https://github.com/SaneiSaya/docker-eNMS/wiki/eNMS-Docker-Build). Existing installations need a separately validated migration/upgrade and backup procedure; the registry installer is for fresh deployments only.

## Community

- [Release announcement](https://github.com/SaneiSaya/docker-eNMS/discussions/75)
- [Proposed features and community feedback](https://github.com/SaneiSaya/docker-eNMS/discussions/76)
- [Report an issue](https://github.com/SaneiSaya/docker-eNMS/issues/new)

Please include the version and a redacted reproducer with reports. Never include passwords, API tokens, private keys, unredacted device configurations or internal infrastructure information.


---
[Wiki home](https://github.com/SaneiSaya/docker-eNMS/wiki) · [Release 4.6.5](https://github.com/SaneiSaya/docker-eNMS/releases/tag/v4.6.5-r1) · [Complete deployment guide](https://github.com/SaneiSaya/docker-eNMS/blob/public/docs/docker-deployment.md)
