# Vikunja for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[Vikunja](https://vikunja.io/) — an open-source to-do and project
management app: projects, tasks, Kanban boards, Gantt charts and
reminders in the web interface — for TerraMaster NAS devices running
TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
Vikunja Docker image on Docker Hub, `vikunja/vikunja:2.8.0` (package
version is 2.8.0).

## License

Vikunja is licensed under the **GNU Affero General Public License
v3.0** (see `upstream-LICENSE.txt`). Optional license-gated features
(admin panel, time tracking, audit logs, user invites) need a paid
Vikunja license and are not included; the core is fully functional
without one.

## First run

Vikunja has **no default password and no pre-created account**. On
first start, open the web interface and register your account.
Registration stays open — anyone who can reach the port can create
their own account — so keep this app on a trusted local network and
do not expose it to the internet. Sessions end when the app restarts
(sign in again); accounts and data persist. All data is stored in the
TOS data folder — back it up with the rest of the NAS data.

Only the web interface port is published (18124 → 3456). CORS is
disabled (no public URL), so the bundled web interface is the
supported surface; cross-origin API access is not available. Email
reminders are off (no mailer configured).

## Package contents

The submitted package (`vikunja-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide: `config.ini`, `vikunja-fe2131art.lang`,
`vikunja-fe2131art.svg` and `docker-compose.yml` at the archive root.
Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- Vikunja documentation: https://vikunja.io/docs/installing/
- Vikunja website: https://vikunja.io/

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-vikunja#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
