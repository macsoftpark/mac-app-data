# Mac apps: chips, minimum macOS, signature

What the installer of each of 1090 Mac apps is built for, read from the installer file itself:
which chips the app runs on, the lowest macOS it declares, who signed it and whether Apple holds a
notarization ticket for it. The apps were not run.

The data comes from [MacSoftPark](https://macsoftpark.net/), a catalog of Mac software, and is refreshed every night.
Last check: 2026-12-11.

| Built for | Apps |
| --- | --- |
| One universal build for both chips | 647 |
| Separate builds for Apple Silicon and Intel | 319 |
| Apple Silicon only | 79 |
| Intel only | 16 |

## Files

- [`data/apps.csv`](data/apps.csv) and [`data/apps.json`](data/apps.json): one row per app.
- The same data live: <https://macsoftpark.net/wp-json/mtc/v1/report.csv> and <https://macsoftpark.net/wp-json/mtc/v1/dataset.json>.

## Fields

| Field | Meaning |
| --- | --- |
| `app`, `page`, `category`, `version` | the app, its page in the catalog, its category and the version that was checked |
| `built_for` | universal: one file for both chips; separate builds: one file per chip; Apple Silicon only; Intel only; empty: not determined |
| `minimum_macos` | lowest macOS the app runs on, as stated by the developer or declared by the app |
| `confirmed_in_installer_file` | true when the installer file itself shows the chips given in built_for |
| `last_release_for_intel_still_offered` | for Apple Silicon only apps: the earlier release the developer still offers for Intel Macs |
| `signature` | developer_id, app_store, other (another certificate), adhoc or none; empty when the installer was not read |
| `notarized_by_apple` | true when Apple's ticket service returned a notarization ticket for the app; false means no ticket was found, not that the app is unsafe |
| `built_with` | electron, qt, cef, flutter, nwjs or catalyst when the app carries that framework; empty otherwise or when the installer was not read |
| `runs_in_app_sandbox` | true or false as the signature's entitlements say; null when there is no signature to read |
| `may_ask_for` | kinds of access the app announces in its Info.plist that it may ask for (camera, microphone, location, ...) |
| `updates` | appstore; sparkle: the installer carries a Sparkle update feed; auto: Homebrew marks the app as updating itself; manual: neither |
| `signed_by` | the name in the Developer ID certificate |

## Reading it

- The report built on this data: [Which Mac apps no longer run on Intel Macs](https://macsoftpark.net/guides/mac-apps-without-intel-support/).
- Filter the catalog by your Mac's chip and macOS version: [Which apps run on my Mac?](https://macsoftpark.net/tools/runs-on-my-mac/).
- How the installers are read is described on each app's page under "Inside the download file".

## Licence

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Use the data for anything; name MacSoftPark (https://macsoftpark.net/) as the source.
If a row is wrong, tell us through the contact page of the site and it will be corrected.
