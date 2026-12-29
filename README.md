# minio for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for minio RELEASE.2026-12-26T00-00-00Z,
packaged unmodified from the official upstream Docker image.
Official site: https://silo.pgsty.com
Help / documentation: https://github.com/pgsty/silo
Source repository: https://github.com/fe2131-art/tos-minio
Publisher: fe2131-art

## Package contents

The submitted package (`minio-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `minio-fe2131art.lang`, `minio-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-minio#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-minio (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. In-place updates, update polling, callhome and SUBNET registration are permanently disabled in Silo. The server contacts no external service; S3 clients and browsers connect to it on the LAN. The S3 API is on port 19746 and the web console on port 19748 (HTTP). Root credentials are generated randomly on first start and stored in appdata .silo-credentials/ (mode 600); there are no default credentials. It runs as a non-root user (1000:1000). This package is not affiliated with or endorsed by MinIO, Inc.; Silo is an independent, community-maintained fork of the open-source MinIO server.

## Licence

Upstream licence: AGPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no automatic update checks. In-place updates, update polling, callhome and SUBNET registration are permanently disabled in Silo. The server contacts no external service; S3 clients and browsers connect to it on the LAN. The S3 API is on port 19746 and the web console on port 19748 (HTTP). Root credentials are generated randomly on first start and stored in appdata .silo-credentials/ (mode 600); there are no default credentials. It runs as a non-root user (1000:1000). This package is not affiliated with or endorsed by MinIO, Inc.; Silo is an independent, community-maintained fork of the open-source MinIO server.
