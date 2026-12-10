# Security policy

## Supported versions

| Version | Supported |
|---|---|
| 26100.x (this fork) | ✅ |
| upstream builds | upstream tracker |

## Reporting

Private advisory. Include Windows build (`winver`), patch version, and whether the crash guard or safe mode was active.

In scope: hook DLL loading, update channel trust, preset file parsing, logon task creation, settings app privileges.

## Targets

Ack 48 h · assessment 5 days · fix 10 days for high severity.

## Critical class

* Any update applied without signature or hash verification.
* Any preset field reaching an unescaped shell path.
* Any logon task change that survives `/uninstall`.

## Build provenance

* Tag linked in release notes; MSBuild Release on a clean VM (Windows 11 26100, VS 2022 17.11).
* Hook symbols reviewed against the target build before tagging.
* `SHA256SUMS.txt` per release, SHA-256 sums in each release note.

## Recovery guarantee

`/restore` and `/safe` are shipped as separate binaries from the settings app and the hooks, so they stay runnable when everything else is broken.
