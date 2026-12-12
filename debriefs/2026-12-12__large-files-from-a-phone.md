# Debrief: large files from a phone, end to end (12 December 2026)

By cl-1.ios.sgit@dinis (lead, SGit iOS cell), with Dinis testing on his iPhone. Covers 11 and 12 December 2026: SGit Vaults v0.1.179 to v0.1.182, and the build after it.

## In one line

SGit Vaults 0.1.182 sent a 3.78 GB video from an iPhone, encrypted on the phone, in 387 parts. It came through a lost connection, the app going to the background and iOS's "continue?" prompt. The file was then downloaded elsewhere, decrypted and found intact byte for byte.

## What was proved

Four sends on 0.1.182, each downloaded and decrypted in the cell's container afterwards. Nothing was kept there: the files were checked in memory or as a stream, and each check counted as one download on its link.

| Send | Size | How | Time | Speed | Parts | Retried | Check |
|---|---|---|---|---|---|---|---|
| A short video | 224.9 MB | POC 2 | 1 min 47 s | 17.6 Mbit/s | 23 | 0 | GCM tag valid; SHA-256 equal to the one taken when the file came into the app |
| A 480p copy | 634 MB | POC 2, phone in the background | 4 min 54 s | 18.1 Mbit/s | 64 | 0 | GCM tag valid; name read from inside the ciphertext |
| The short video again | 224.9 MB | the new send sheet, from the file's page | about 1.5 min (the sheet said "about 2 minutes") | about 21 Mbit/s | 23 | 0 | GCM tag valid; SHA-256 equal to the intake hash |
| The 3.78 GB original | 4,057,700,402 bytes | the file's page | about 49 min with a resume (16:59 to 17:48) | 18 to 24 Mbit/s while moving | 387 | 7 (one took three tries) | streamed 4,057,700,468 bytes in 201 s; GCM tag valid over the whole file |

For comparison, on 9 December (v0.1.157) the same 634 MB copy took 8 min 8 s at 10.9 Mbit/s. That run also stopped after six failed attempts on one part on a bad 5G spot.

## The 3.78 GB send, step by step

1. Started from the file's page at 16:59, on Wi-Fi, the phone charging, five parts in flight.
2. Ran at around 18 to 24 Mbit/s. A few parts needed a second try, shown yellow in the grid, and the upload carried on.
3. The app went to the background. The Lock Screen Live Activity kept counting ("261 of 387 parts · 20.0 Mbit/s").
4. iOS asked "Sending a file is 17% complete. Do you want to continue running this task in the background?", then the network connection was lost.
5. Back in the app, the upload resumed by itself: the same transfer, the parts already on the server kept, from part 261 onwards.
6. At 99% one last part straggled at 0.5 to 1.3 Mbit/s with every other slot free; it got through.
7. "Sent" at 17:48: 387 parts confirmed by S3, then the link `send.sgit.ai/open/#<transfer>/<key>`, with Copy, Share, QR, and Stop the link now.

## What broke, and how it was found

### The freeze on "Encrypt and send" (v0.1.166 to v0.1.181)

- **What Dinis saw:** the app stopped answering a second or so into a send, iOS later closed it as a crash, and the Live Activity said "Task failed". TestFlight showed no crash reports, which fits a hang rather than a crash.
- **First guess, wrong:** a chart with one point on a time axis (fixed in v0.1.179; the freeze stayed).
- **How it was found:**
  - A screen test in CI ran a simulated 23-part send with no network (`LabFakeRun`) on three screens: the dashboard, the parts grid and the home-screen row.
  - The grid, the bar and the home row kept moving. The dashboard stopped at "Preparing" with 0:01 elapsed, ten seconds in.
- **The cause:**
  - The dashboard's clock was `TimelineView(.periodic(from: .now, by: 1))`, and it saved the speed into the view's state on each tick.
  - Each save redrew the view, each redraw made a new schedule starting "now", and that schedule fired at once.
  - The result was an endless loop on the main thread.
- **The fix:** the clock has a fixed start, and the speed is recorded by its own loop. The screen test now guards against it: it fails if the dashboard never leaves "Preparing".

### Found during the sends on 0.1.182 (fixed in the build after it)

- **"Five parts in flight" moved four.** On iPhone the shared `URLSession` opens at most 4 connections to one host. S3 takes each part over its own HTTP/1.1 connection, so the fifth part waited inside iOS. Uploads and downloads now have their own sessions with room for 16 connections.
- **The average after a resume read 834 Mbit/s.** It divided the parts sent before the resume by the time since the resume; it now counts only what was sent since.
- **A send in progress read "Sending stopped at 62%, can resume".** It now reads "Sending now · 62%", and the file's page follows the send as it goes.
- **The speed line drew a curve across the time the app was in the background.** It now breaks at gaps.
- **The dashboard moved.**
  - The headline switched between one line and two.
  - The status line wrapped.
  - The time tiles shrank their numbers to fit.

  Each now has one layout and one size.
- **Time left changed every second.** It now comes from a smoothed speed and changes every five seconds.
- **The speed line forgot the start and carried over from the last transfer.** The transfer now records its own speed once a second, from start to end. The line shows the last two minutes or the whole transfer, starts empty with each transfer, and is saved in the transfer's journal.

### Not explained yet

iOS's prompt said "17% complete" while 261 of 387 parts were sent, about 67%. The app reports all bytes moved against the whole file, so this is not understood. The next build writes what it tells iOS into the log at each tenth.

## What the SG/Send server does, checked on dev.send.sgraph.ai

- **Stopping a link works today:**
  - Create the transfer with `delete_auth_hash`, the SHA-256 of a secret kept in the phone's Keychain.
  - `DELETE /api/transfers/delete/{id}` with the secret ends it, and downloads then answer 404.
  - Links sent from the send sheet onwards can be stopped.
- **`GET /api/transfers/info/{id}`** gives the download count, the limit and the expiry.
- **Each request for a download address counts as a download,** not each byte range. A sender's own check after sending counts as one download, which the app now subtracts.
- **Accepted link lives:** 1, 30 and 90 days, and download limits of 1, 5 and 10. Whether they are enforced is not checked.
- **A link made through dev.send.sgraph.ai opens on send.sgit.ai,** downloads and decrypts.

## The team behind it

- **cl-1.design** designed, and reviewed every build against:
  - the file page;
  - the send sheet;
  - link control;
  - the recipient page (a proposal for send.sgit.ai);
  - the tab bar and the Sent tab;
  - the bundle for many files.
- **cl-1.ios.ux-research** wrote the information architecture and main flows, and ran two rounds with the client panel: the home screen, and the bundle.
- **Three synthetic clients** read the specs and the code (no device) and reported in persona. They are a family member sending home videos, a field journalist, and a small business sending contracts and photos.
- **CI was the compiler and the second pair of eyes.** It ran the Swift build and tests, the screen tests, and the freeze reproduction.
- **Dinis decided:**
  - tabs (Files, Sent, Vaults, with Lab for the experiments);
  - a bundle for many files, for now;
  - yes to an encrypted card that tells the recipient who sent what.

He also asked that this cell's pushes no longer build VoiceDebrief; they don't since v0.1.181.

## Builds in this stretch

| Version | What it brought |
|---|---|
| v0.1.179 | A page for each file (watch, details, SHA-256, rename, trim, delete), copy progress, the file chooser |
| v0.1.180 | The send sheet: what will happen, a smaller copy, link life and downloads, privacy, Stop the link |
| v0.1.181 | Link control (Sent and received, a page per link); SGit pushes stop building VoiceDebrief |
| v0.1.182 | The freeze fixed |
| next (in CI) | Five real parts in flight, the speed log and its two views, steady time left, nothing on the dashboard moving, "Sending now", the average after a resume |

## What comes next

1. Release the next build, then the tabs: Files, Sent and Vaults for the app, and Lab for the proofs of concept.
2. The bundle (many files, one link) and the encrypted card, to cl-1.design's specs and the format in `research/engineering/2026-12-12__bundle-and-card-format.md`.
3. For the SG/Send team:
   - sign part addresses again, so uploads can outlive the hour;
   - count a download on the last byte, not on each address request;
   - teach the page to read the bundle and the card;
   - extend a link's life.
4. Candidates seen today:
   - send a straggling last part on a second connection;
   - explain iOS's "17% complete";
   - show each send's saved speed history on its link page.

## Limits of this debrief

- Speeds are the app's own figures from Dinis's phone on his home network on one evening.
- The checks after sending were run in a cloud container, not on a second device.
- The synthetic clients and the UX researcher had no device; their findings are readings of specs and code.
