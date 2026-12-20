# deluge for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for deluge 2.2.0,
packaged unmodified from the official upstream Docker image.
Official site: https://deluge-torrent.org/
Help / documentation: https://github.com/linuxserver/docker-deluge
Source repository: https://github.com/fe2131-art/tos-deluge
Publisher: fe2131-art

## Package contents

The submitted package (`deluge-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `deluge-fe2131art.lang`, `deluge-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-deluge#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-deluge (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry (send_info is false). The update check GETs only a version string from ftp.osuosl.org. The weekly GeoIP update is disabled (the image ships a GeoIP.dat). BitTorrent tracker, DHT and peer connections are its core function. It runs as a non-root user (1000:1000) via an entrypoint bypass: the stock s6 init needs a writable /run. The first-start WebUI password is randomly generated into deluge-web-password.txt (600) in the app data; the default admin/deluge does not remain. Inbound peer port is not published, so downloads use outbound connections only. Plain HTTP by design; trusted LAN only. This package is not affiliated with or endorsed by the Deluge project.

## Licence

Upstream licence: GPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry (send_info is false). The update check GETs only a version string from ftp.osuosl.org. The weekly GeoIP update is disabled (the image ships a GeoIP.dat). BitTorrent tracker, DHT and peer connections are its core function. It runs as a non-root user (1000:1000) via an entrypoint bypass: the stock s6 init needs a writable /run. The first-start WebUI password is randomly generated into deluge-web-password.txt (600) in the app data; the default admin/deluge does not remain. Inbound peer port is not published, so downloads use outbound connections only. Plain HTTP by design; trusted LAN only. This package is not affiliated with or endorsed by the Deluge project.
