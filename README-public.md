# PS5 Payloads Feed — 14.xx

A community-maintained payload source for **PS5 Payload Manager**, with a focus on PS5 firmware versions 14.xx.

Maintained by [Levram1](https://github.com/Levram1).

## Add the feed to Payload Manager

1. Open PS5 Payload Manager.
2. Go to the sources section and select **Add New Source**.
3. Paste the following URL:
   
   ```text
   https://raw.githubusercontent.com/Levram1/ps5-Payloads-feed/main/payloads.json
   ```

4. Add the source and refresh the catalog.

The feed is public and does not require a GitHub account or an access token.

## About this project

This catalog brings together a curated selection of payloads from the original developers and the [itsPLK payload mirror](https://itsplk.github.io/ps5-payloads-mirror/payloads_v2.json). It is designed to make it easier to find payloads with documented support for PS5 firmware 14.xx, including projects with partial or experimental compatibility.

The catalog is checked automatically every hour. Payload versions, download links, icons and available SHA-256 checksums are synchronized from their upstream sources. New releases may not have been reviewed yet, so always check the developer's release notes before use.

This repository hosts catalog metadata, not copies of the ELF payload binaries.

## Payload selection and firmware compatibility

The initial selection contains 28 main entries and up to four additional experimental entries (32 in total). The actual number available in the catalog may change.

The table below summarizes the compatibility identified during the initial review on December 29, 2026, with ViceTuner, PS5-FGNG and AnyPad added on December 30, 2026. A listed firmware range does not guarantee that every feature works, and SDK support is not the same as confirmed application compatibility.

**Legend**

- ✅ Included — declared support, compatible SDK or relevant community evidence.
- 🧪 Included with partial or experimental support, or an optional experimental variant.
- ⚠️ Included by request — 14.xx compatibility remains unconfirmed.
- ❌ Not included — see the compatibility report for excluded entries.
- 🔗 Update through the official source.

| Payload | Documented firmware compatibility |
| --- | --- |
| Kstuff NG (original) | ✅ 14.00–14.42, using the dedicated 14.xx variant |
| Kstuff NG P2K | 🧪 1.00–14.42; more testing on 14.00 and 14.10 |
| ElKerninoStuff | 🧪 14.00–14.42; experimental |
| ElNino Autoloader (eymenhuda) | 🧪 14.00–14.42; experimental |
| nexHEN | 🧪 14.00–14.42 |
| Kraken Mount | ✅ Up to 14.42 |
| ShadowMountPlus | 🧪 14.00–14.42; beta |
| PS5Upload | ✅ 14.xx; some functionality remains unverified |
| PS5 Web File Manager | ✅ SDK support up to 14.42 |
| PS5 App Dumper | ⚠️ 14.xx compatibility unconfirmed; retained by request |
| PS5Debug NG | ✅ 14.00–14.42 |
| PS5 Dump Forge | ✅ Up to 14.42 |
| CheatRunner | ✅ Up to 14.42; local, offline use |
| NeoEnabler | ✅ Up to 14.42; dependency compatibility must be checked |
| zftpd | ✅ Up to 14.42 |
| PrefBar | 🧪 14.00–14.40; experimental |
| WelcomeHubActivator | 🧪 Up to 14.42; experimental |
| BFpilot | 🧪 Up to 14.42; several firmware versions remain unverified on hardware |
| nanoDNS | ✅ 1.00–14.42 |
| FTPsrv (drakmor) | 🧪 14.00–14.23 for the reviewed main release |
| PS5 PKG Manager | ✅ SDK support up to 14.42 |
| PS5 Cooling & System Center Pro | ✅ Up to 14.42 |
| Garlic SaveMgr | ✅ SDK support up to 14.42 |
| PS5Save | 🧪 SDK support for 14.00, 14.10, 14.20 and 14.22 |
| FTPsrv (original) | 🧪 Partial support documented for 14.23; reported failure on 14.42 |
| ELF Loader | 🧪 Partial 14.xx support; 14.23, 14.40 and 14.42 not supported by the reviewed v0.28 |
| [ViceTuner (GTA VI FPS Unlocker)](https://github.com/HSgod/ViceTuner/releases/tag/v2.4.4) | 🧪 v2.4.4: firmware support declared up to 14.42; 30/40/60 FPS cap selection and graphics tuning. A stable native 60 FPS is not guaranteed. Frame generation is restricted to compatible Full Mode environments and is unavailable for retail PSN/disc copies running in XOM Data-Only Mode. |
| [PS5-FGNG (GTA VI Frame Generation)](https://github.com/Swordpdf/ps5-fgng/releases/tag/v1.0.0) | 🧪 Official v1.0.0 MOTION/FSR3 build recognizes 14.00 and 14.10 according to [PR #310](https://github.com/Swordpdf/ps5-fgng/pull/310); later 14.xx firmware support remains unconfirmed for the published ELF. Designed for GTA VI 01.002.001. 30→60 generated frames, not native 60 FPS. |
| FTPsrv (drakmor beta) | 🧪 14.00–14.42; optional pre-release |
| PS Patch System (14.42 fork) | 🧪 14.42; optional experimental variant |
| PS5 Web Browser Fullscreen | 🧪 Experimental 14.10 adjustments; 14.42 offsets mentioned, full compatibility unconfirmed |
| [AnyPad PS5](https://github.com/brunocdasilva79-dev/AnyPad-PS5/releases/tag/v3) | ⚠️ Optional, specifically v3 (testing). Author tested only PS5 Slim on firmware 13.60; other firmware versions are experimental and 14.xx is not confirmed. Included by request. |

See [COMPATIBILITY.md](COMPATIBILITY.md) for the automated compatibility report and the status of entries reviewed from the original catalog.

🔗 Payload Manager itself should be updated through its official source.

## Issues and feedback

If you find an incorrect download link, outdated catalog entry, missing icon or inaccurate compatibility information, please open an issue in this repository. Include the payload name, version and firmware version, where relevant.

For problems with the payload itself, contact its original developer through the upstream project repository. Please do not include personal information, credentials or other sensitive data in public issue reports.

## Credits and licensing

Special thanks to [itsPLK](https://github.com/itsPLK) for PS5 Payload Manager and the original public payload catalog, and to all the developers and contributors who maintain the upstream projects.

All third-party software and trademarks belong to their respective owners. Each payload retains its original license. Icons are reused from the original catalog or the upstream developer when applicable; some additional icons are AI-assisted SVG illustrations created for this feed, or simple automatically generated identifiers. These are not official project logos.

This is an independent community catalog. It is not affiliated with or endorsed by Sony, itsPLK or the individual payload developers. Levram1 maintains the catalog and its synchronization, not the upstream payload software.
