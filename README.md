# App Timer Root

> This app allows you to embed into Android via root the ability to disable and enable apps for a certain amount of time you choose. Use example: A timeout. If your kid gets into trouble, set 2 hours of timeout from YouTube app and the app disappears. This uses magisk and root to embed itself within the system modules to block reenabling the app, Reinstall after uninstall. Once the timer runs out, the app appears back exactly as it was before, no data lost.


Owner-controlled Android focus/timer tool for **rooted** devices with Magisk.

Pick apps → set a duration → Start Lock. The app freezes those packages with
root (`am force-stop` + `pm disable-user`). A Magisk late-start daemon
re-applies the freeze across reboot / force-stop until the unlock epoch
elapses. **No early-unlock button in the UI** — use the documented owner
escape hatch instead.

## Contents

| Path | What |
| --- | --- |
| `AppTimerRoot/` | Complete Kotlin Android Studio / Gradle project (`com.apptimerroot.lock`) |
| `magisk/apptimerroot-module/` | Magisk module sources (`module.prop`, `service.sh`, `lockd.sh`, …) |
| `INSTALL.md` | Install steps for the APK + Magisk module |
| `BYPASS-NOTES.md` | Remaining bypasses **and the owner escape hatch** |

## Quick install

1. install the module via Magisk → Modules → Install
    then reboot.
2. install the APK
3. Open **App Timer Root**, check apps, enter minutes, tap **Start Lock**.

Full steps: [INSTALL.md](INSTALL.md).

## Owner escape hatch (required safety)

Remove the
Magisk module and either uninstall then reinstall or re-enable/unfreeze the app in app settings. Details: [BYPASS-NOTES.md](BYPASS-NOTES.md).

## License / intent

**For personal self-control only.** Install only on a device you own, to manage
your own focus. Not for controlling or monitoring anyone else's device.
