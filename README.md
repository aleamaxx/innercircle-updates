# InnerCircle — tester downloads & updates

This repo hosts the tester download page and the automatic-update feed for
**InnerCircle** (and its texting side, **Circle Messages**) — part of the
**Alea** app family by MAXX Consulting Group LLC.

**Tester page:** https://aleamaxx.github.io/innercircle-updates/

## What's here

| File | What it is |
|------|------------|
| `index.html` | The tester download page (served by GitHub Pages). |
| `InnerCircle-tester.apk` | The current tester build of InnerCircle. |
| `latest.json` | The update feed the app reads once a day. |
| `icon.png` | App icon shown on the page. |

## How updates work

InnerCircle checks `latest.json` once a day (and on demand from
**Settings › About › Check for updates**). When its `build` number is higher
than the installed one, the app offers **Update**, downloads the new APK, and
opens Android's installer.

```json
{
  "version": "3.3",
  "build": 7,
  "notes": "What changed in this build.",
  "apk": "https://raw.githubusercontent.com/aleamaxx/innercircle-updates/main/InnerCircle-tester.apk?b=7"
}
```

## Sending a new build to testers

1. Bump `versionCode` (and `versionName`) in the app's `build.gradle.kts`.
2. Build the debug APK (same debug key every time, so updates install over the old one).
3. Replace `InnerCircle-tester.apk` here with the new APK.
4. Update `latest.json`: raise `build` to the new `versionCode`, set `version`,
   write the `notes`, and bump the `?b=` number on the `apk` URL (so phones fetch
   the new file instead of a cached copy).
5. Commit. Within a day every tester's app offers the update.

> Builds are signed with the PC's debug key, not a Play Store key. That — plus
> InnerCircle's self-update, call, and text permissions — can make Google Play
> Protect show a warning on install. Testers tap **More details › Install anyway**.
