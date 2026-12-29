# PS5 Payloads Feed

An unofficial, automatically updated payload catalog for PS5 Payload Manager.

## How it works

The catalog automatically checks the original GitHub repositories every hour for new stable releases.

When a new version is available, `payloads.json` is updated with:

- Payload name and version.
- Official download URL.
- Release date.
- SHA-256 checksum, when available.
- Developer information.

All downloads point directly to the original GitHub releases. No payload binaries are hosted or modified in this repository.

## Included payloads

| Payload | Developer |
|---|---|
| Kstuff-ng-p2k | Pharaoh2k |
| ElNino Autoloader | eymenhuda |

## How to add this source

1. Open `payloads.json` in this repository.
2. Click **Raw** and copy the URL.
3. Open PS5 Payload Manager.
4. Go to **Settings → Manage Sources → Add Source**.
5. Paste the copied URL.

The same source URL can be used for future catalog updates.

## Credits and acknowledgements

- [Pharaoh2k](https://github.com/Pharaoh2k/kstuff-ng-p2k) — Kstuff-ng-p2k.
- [eymenhuda](https://github.com/eymenhuda/elnino-autoloader) — ElNino Autoloader.
- [EchoStretch](https://github.com/EchoStretch/kstuff-ng) — Kstuff-ng.
- sleirsgoevy — Original Kstuff.
- [itsPLK](https://github.com/itsPLK/ps5-payload-manager) — PS5 Payload Manager.

Special thanks to all the developers and contributors who make these projects possible.

## Disclaimer

This is an independent, unofficial catalog. It is not affiliated with the original developers or Sony Interactive Entertainment.

The catalog updates automatically, but payload compatibility and stability are not guaranteed. Always check the original release notes before using a payload.

All original software remains subject to its respective license.
