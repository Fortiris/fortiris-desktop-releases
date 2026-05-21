# Fortiris Desktop Releases

Public release assets for Fortiris Desktop installers and auto-update metadata.

## Purpose

This repository hosts the public binaries used for:

- Fortiris Desktop downloads from the Fortiris dashboard
- Fortiris Desktop in-app update checks

Source code does not live here. The application code remains in private Fortiris repositories.

## What Gets Published Here

Desktop releases may include:

- `Fortiris-Desktop-Setup-<version>.exe`
- `Fortiris-Desktop-Setup-<version>.exe.blockmap`
- `latest.yml`
- `Fortiris-Desktop-<version>.dmg`

Windows assets are required for the current dashboard download and updater flow. macOS assets follow the same public release path when the signed build is available.

## Release Policy

- Only publish official Fortiris Desktop installers from the Fortiris organization.
- Do not upload source archives, internal build logs, or private implementation artifacts here.
- Release titles should use the format `Fortiris Desktop v<version>`.
- Keep release notes public-safe and product-facing.

Example release note structure:

- Windows installer: `Fortiris-Desktop-Setup-0.3.36.exe`
- macOS installer: `Fortiris-Desktop-0.3.36.dmg`
- Channel: `stable`
- Notes: short summary of user-visible installer or updater changes

## Security Notes

- Download installers only from the official Fortiris organization.
- Signed installers should be preferred whenever signing material is available.
- Customers still authenticate inside Fortiris after installation. Public installer availability does not grant product access.

## Support

For product support, release questions, or installation help, use:

- [Fortiris](https://fortiris.app)
- [Support Center](https://support.fortiris.app)
