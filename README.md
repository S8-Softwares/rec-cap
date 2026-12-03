# Rec/Cap

Screen recorder for Windows 10 and 11. Record a window, a whole display, or a region you drag
out — as H.264 MP4 video or as a frame-by-frame PNG image sequence. Several sources at once,
each to its own file.

This repository is the download and release-notes home for Rec/Cap. The application source is
closed; only builds are published here.

![Rec/Cap recording a window](https://s8-software.pages.dev/assets/rc-live-record.png)

## Download

Grab `RecCap-<version>-win64.zip` from [Releases](../../releases/latest), unpack it anywhere,
and run `RecCap.exe`. There is no installer and nothing to configure first.

- Windows 10 or Windows 11, 64-bit
- Any GPU that can drive the display; hardware encoding is used when available
- No runtime, codec pack or PATH setup — ffmpeg is compiled into the exe

Verify a download against the SHA-256 published in the release notes:

```powershell
Get-FileHash .\RecCap-1.0-win64.zip -Algorithm SHA256
```

### First run

The exe is not code-signed, so SmartScreen shows "Windows protected your PC" the first time.
Choose **More info → Run anyway**. Signing is on the roadmap; the hash above is the check that
matters until then.

## What it does not do

No installer that bundles anything else. No background process, no startup entry, no service.
No account, no sign-in, no telemetry. No watermarks, no recording time limit, no paid tier.

## Updates

Settings → Check for updates. Each release here is the update source, so the changelog in the
release notes is the full history.

## Support

- Website: https://s8-software.pages.dev/rec-cap
- Contact: S8Softwares@proton.me
- Bugs and requests: open an issue here

## Licence

Proprietary, all rights reserved. Free to download and use, including commercially; not free to
modify, rebrand or redistribute. See [LICENSE](LICENSE).
