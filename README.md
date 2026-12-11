# Grafana for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Grafana](https://grafana.com/) — the open-source monitoring and
observability platform: query, visualize and alert on metrics and
logs from your data sources with dashboards in the web interface —
for TerraMaster NAS devices running TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
Grafana Open Source Docker image on Docker Hub,
`grafana/grafana:13.3.2` (package version is 13.3.2). This is the
AGPL-3.0 Open Source edition, not the separate Grafana Enterprise
image.

## License

Grafana is licensed under the **AGPL-3.0** (see
`upstream-LICENSE.txt`). There is no commercial carve-out in the
shipped image.

## First run

On first use, sign in with the upstream default administrator
account `admin` / `admin` and change the password when prompted.
Until the password is changed, anyone who can reach the port could
sign in as administrator, so change it promptly and keep it on a
trusted LAN. Self sign-up and anonymous access are disabled by
upstream default; additional accounts are created by the
administrator only.

The `data/` subfolder of the TOS data folder holds the embedded
SQLite database (configuration, users, dashboards and data
sources) and installed plugins. Back the whole TOS data folder up
with the rest of the NAS data.

Only the web interface port is published (18128 → 3000).

## Package contents

The submitted package (`grafana-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide: `config.ini`, `grafana-fe2131art.lang`,
`grafana-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Grafana Docker installation documentation:
  https://grafana.com/docs/grafana/latest/setup-grafana/installation/docker/
- Grafana website: https://grafana.com/

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-grafana#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
