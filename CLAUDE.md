# BinktermPHP Installer

## Maintaining the installer version

At startup the installer fetches `version.json` from the `main` branch and compares it with `Installer::INSTALLER_VERSION` in `install.php`.

### Releasing a new installer

- Bump `INSTALLER_VERSION` whenever a change to `install.php`, `src/` or `cron.example` should reach sysops. Without a bump, existing copies are not told about it.
- Use `MAJOR.MINOR.PATCH`. It is compared with PHP's `version_compare`.
- Keep the declaration in the form `const INSTALLER_VERSION = 'x.y.z';`. `build.php` reads it with a regex.
- Do not edit `latest` in `version.json`. `build.php` sets it from the constant, and the GitHub Actions workflow commits it together with the rebuilt PHAR. Editing it by hand can announce a version before its PHAR exists.
- Do not commit a locally built PHAR; the workflow builds it.

### Fields edited by hand in `version.json`

- `minimum`: installers older than this refuse to run. Raise it only when an old installer would break or damage an installation. It must not be higher than `latest`, so to require a new release, raise it after the workflow has committed that PHAR.
- `message`: optional one-line note shown to sysops with outdated installers. Clear or update it at the next release.

Changes to these two fields take effect once pushed to `main`, with no rebuild. GitHub's raw file cache can delay them by a few minutes.

### Compatibility

Installers already in the field depend on the `version.json` URL, its field names and the PHAR download URL. Do not move or rename any of them.

Copies released before 1.1.0 have no update check and ignore `version.json`, including `minimum`.
