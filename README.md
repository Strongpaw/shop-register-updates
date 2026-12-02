# Shop Register updates

Update files for the **Shop Register** desktop app (Running Wild Leatherworks).

The app checks `latest.json` on this branch when it opens and every few hours. When a newer
version is listed, it downloads the update package from `releases/<version>/`, checks its size
and SHA-256 fingerprint against `latest.json`, installs it, and reopens itself. Sales data stays
on the computer and is never uploaded here.

- `latest.json`: the current version, download address, size, fingerprint and notes
- `releases/<version>/`: the update package for each version
- `CHANGELOG.md`: what changed in each version

Releases are published with `build/release.sh` from the app's project.
