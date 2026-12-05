# K-Box updates

Public firmware files for the K-Box HVAC coil monitor. Boxes download these over HTTPS, with no login.

- `update.json` — current version, download address, file size, and MD5 check
- `kbox-v1.5.0-ota.bin` — version 1.5.0 app file used for Wi-Fi updates

These files contain no passwords, Wi-Fi names, or customer information. Anyone can read them.

To publish a newer version, add the new `kbox-vX.Y.Z-ota.bin`, then change `update.json` so `version`, `url`, `md5`, and `size` match that file.
