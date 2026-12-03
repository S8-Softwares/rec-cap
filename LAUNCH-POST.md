# Launch post — Rec/Cap 1.0

Drafts for the places that accept a first-post launch. Pick one channel, not all of them at
once; a post that gets downvoted into hiding on the first try is hard to come back from.

---

## Reddit — r/software (primary)

**Title:** I made a screen recorder that outputs PNG image sequences as well as MP4, and it's a
single exe with no installer

I record a lot of UI for documentation, and every tool I tried was built around video: you get an
MP4, and if you need one specific frame you scrub and hope. So I wrote Rec/Cap around two outputs
that are equal citizens — H.264 MP4, or a numbered PNG sequence at whatever rate you set.

What it actually records: a single window, a whole display, or a region you drag out. You can
record several at once and each one goes to its own file, so a window and a region can run in the
same session.

A few things that shaped the build, since they're the usual complaints:

- ffmpeg is compiled into the exe. No separate install, no codec pack, no PATH setup.
- Nothing runs in the background when the app is closed. No startup entry, no service, no
  tray app phoning home.
- No account, no telemetry, no watermark, no time limit, no paid tier. It's free.
- Hardware encoding where the GPU supports it, with a live preview so you can see the capture
  before you commit to it.

The honest limitations: Windows 10/11 64-bit only, and the exe is not code-signed yet, so
SmartScreen will warn you on first run — "More info → Run anyway". The zip is 132 MB (ffmpeg is
most of it). There's a Check for updates button in Settings rather than a background updater.

It's 1.0 from a one-person studio, so I'd rather hear what's broken than what's nice. If you try
it on a multi-monitor setup with mixed DPI, that's the case I most want feedback on.

Download: https://github.com/S8-Softwares/rec-cap/releases
Site: https://s8-software.pages.dev/rec-cap

---

## Hacker News — Show HN

**Title:** Show HN: Rec/Cap – Windows screen recorder that also writes PNG frame sequences

**Text:** I wanted frame-exact captures of UI for docs, and the tools I tried treated stills as a
video export feature. Rec/Cap records a window, a display or a dragged region either as H.264 MP4
or as a numbered PNG sequence, several sources at once, each to its own file.

It's one exe: ffmpeg is compiled in, so there's no runtime or codec pack to install, and nothing
runs in the background when it's closed. Free, no account, no telemetry, no watermark, no time
limit. Windows 10/11 x64, unsigned (SmartScreen warns), 132 MB zip.

Most of the work was the capture path — the GPU encoder keeping up without dropping frames while
the disk writer does its own thing, and the preview staying live while all of that happens.

https://github.com/S8-Softwares/rec-cap/releases

---

## Notes before posting

- Replace `<user>` with the real GitHub account and confirm the release URL resolves before
  posting; a dead link in a launch post is the only thing the comments will be about.
- r/software requires the account to have some history; if this account is new, post it in a
  comment on a relevant thread first rather than as its own submission.
- Don't post the same text to several subreddits the same day — it reads as spam and gets removed.
- Have the answer ready for "why not OBS": OBS is a streaming studio that can also record; this is
  a capture tool with two outputs and no scene graph. Say that plainly, don't argue.
- Same for "why not ShareX": ShareX is a screenshot tool with capture bolted on, Windows-only,
  enormous surface area. Different job, no need to knock it.
