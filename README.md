# SalesBill downloads

Public files for the SalesBill app: the update file and the APK. No source code is kept here.

## How an update is published

1. Build the release or debug APK on the PC with `tools\build-apk.ps1`, so it is signed with the same key as the installed app.
2. Create a GitHub Release (for example `v1.1`) and attach the APK, named `SalesBill-1.1.apk`.
3. Copy the APK's SHA-256 (`certutil -hashfile SalesBill-1.1.apk SHA256` on Windows) and put it in `update.json`.
4. Commit `update.json` to `main`.

The app reads this URL:

    https://raw.githubusercontent.com/arka7m/public-release/main/update.json

## update.json format

    {
      "versionCode": 2,
      "versionName": "1.1",
      "apkUrl": "https://github.com/arka7m/public-release/releases/download/v1.1/SalesBill-1.1.apk",
      "sha256": "paste the 64-character hash here",
      "notes": "What changed, shown to the user"
    }

`versionCode` must be higher than the version installed on the phone, or the app says it is up to date.
