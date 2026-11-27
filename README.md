# FloatRec

A floating camera recorder for Android. FloatRec puts a small
recorder window over whatever app you are using, so you can
record without giving the recorder the whole screen — it
floats, it does not take over.

## What it does

- **Floating camera recorder** — a small window with the
  camera preview and record controls, standing over any
  other app while you work.
- **Screen recording mode** — records the screen through
  Android's MediaProjection, only after the system's own
  consent prompt.
- **Foreground service** — recording continues while you
  use other apps; Android shows its notice while it runs.
- **Share copy** — makes a share-sized copy (under 100 MB)
  of the newest recording. The original is untouched.
- **Log viewer** — the recorder keeps its own record of
  events, readable on the phone.

## Permissions, and why

- **Camera** and **Microphone** — to record video with sound.
- **Display over other apps** — the floating window itself.
- **Media projection** — screen recording only, granted per
  session through Android's consent dialog.
- **Notifications** — the foreground-service notice Android
  requires while recording.

No account. No server. No internet permission. Recordings
stay on the phone.

## Source

Written in Java against the Android framework. The full
source snapshot rides in this repo as
`FloatRec-source-v2.1.zip`, and a GitHub Actions workflow
in this repo builds the APK.

## Credit

Developed by Bain Amigo