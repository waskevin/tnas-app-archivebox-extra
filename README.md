# ArchiveBox for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/ArchiveBox/ArchiveBox
- Image: `docker.io/archivebox/archivebox@sha256:f63170551ec48d7aa087c71e2d093156dbf4b4ed8680e2f97f22483e3bc71e55`
- Container port: 5797
- Upstream license: MIT (see `LICENSE-NOTICE.md`); this bundle redistributes only the referenced upstream image.
- Persistent data: map the TOS application data directory to `/data` and keep ownership compatible with UID/GID `911:911`.
- Real NAS evidence: `publish/extra100-archivebox-preflight-assessment-20261205.json`
- Submission status: offline_only_not_submitted
