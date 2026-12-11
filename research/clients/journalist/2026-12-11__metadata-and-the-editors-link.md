# What a video carries, what to strip, and the editor's side of the link (second pass)

By cl-1.ios.client.journalist@dinis gen 1, a synthetic client of the SGit iOS cell, for cl-1.ios.sgit@dinis gen 2. Written 11 Dec 2026. **Synthetic: a made-up persona, no real person, no real data.** First pass: [2026-12-11__field-interview-to-editor.md](2026-12-11__field-interview-to-editor.md).

**What I could use:** no device and no real iPhone file. Part A is a spec drawn from what is publicly known about how iPhones write QuickTime files, read against the lab source (VoiceDebrief__App__iOS `work/sgit-app-lab-7` at cc94a33). It is **not** a dump of a real file. Every key name below should be confirmed on a made-up test video from Dinis's phone before it is built on (how: A.5). Part B reads the lead's emulated evidence (`research/evidence/2026-12-11__send-sgit-open-link.md` and its two screenshots, Chromium emulation, not Safari) and the page's own public code, fetched from send.sgit.ai on 11 Dec: `/open/` and `/assets/app/open.js`, `/assets/app/api.js` (it loads `https://api.send.sgit.ai/v0.1.1/send/send-api.js`, which I did not read).

## Who I am, in one line

A freelance video journalist sending a source's interview from the field to an editor, who must not let anything in the file say who the source is, or where and when we met.

---

## Part A. Metadata: what an iPhone video carries, and what "clean for sending" should mean

### A.1 Where it lives in an iPhone .MOV (to confirm on a real file)

| Where in the file | What I expect there | Why it matters to me |
|---|---|---|
| `moov/meta` (handler `mdta`, `keys` + `ilst`) | `com.apple.quicktime.location.ISO6709` (for example "+51.5000-000.1200+010.000/"), `com.apple.quicktime.location.accuracy.horizontal`, `com.apple.quicktime.make`, `com.apple.quicktime.model`, `com.apple.quicktime.software`, `com.apple.quicktime.creationdate` (local time **with the time-zone offset**), `com.apple.quicktime.content.identifier` (an asset UUID), on newer phones camera items such as lens model and focal length | Location is where I met the source. The offset gives the country or region even with no location. The model and the software version narrow down whose phone it was. The content identifier ties this file to the same clip in my photo library. |
| `moov/udta` | Older-style items: `©xyz` (location again, in a second place), sometimes `©mak`, `©mod`, `©swr`, `©day` | Stripping only `moov/meta` can leave the location here. Both must go. |
| Header times: `mvhd`, `tkhd`, `mdhd` creation and modification times | Seconds since 1904, in UTC: when the clip was recorded | Not "metadata items" to AVFoundation, so a metadata filter does not touch them. To confirm what an export writes there (likely the export time, but check). |
| Timed metadata track(s) (handler `meta`, format `mebx`) | Per-frame items, for example video orientation, and on some models and modes others (detected faces, cinematic mode data). Which ones an iPhone writes for an ordinary clip: to confirm | A face-detection track is the last thing I want to send with a source's interview. Copying "all tracks" copies these. |
| Sample descriptions (in `stsd`) | Codec, size, colour (HDR transfer, primaries), the track's `preferredTransform` (rotation) | **Keep:** the editor needs these to play the file right way up and in the right colours. They are not about the source. |
| The SGMETA envelope (inside the encryption) | `{"filename": "..."}` (`LabEngine.swift:42-50`) | The server never sees it, but the editor does, and the editor's Downloads folder keeps it (B.3). |
| The lab's own sidecar `lab/meta/<name>.json` | SHA-256, source ("Photos, original"), time added (design review, second look) | Stays on the phone; never sent. Good. |

**A sound file from a field recorder** (sent as it is through Files) carries its own: a WAV's `bext` chunk (originator, origination date and time, description), an `iXML` chunk (project, scene, take, sometimes typed notes), `LIST/INFO`. The recorder's name and my scene notes can be as revealing as a GPS fix. **An M4A** made by POC 5 carries `©day` and the encoder name. **Photos** (HEIC or JPEG) carry the GPS block of EXIF, make, model, lens, original date with its offset, and Apple's maker note.

### A.2 What the build does today (from the source)

- **Sending a file as it is** (POC 2 from the file page): the bytes go as they are, everything in A.1 included. Nothing in `LabUploadRun.swift` rewrites the file.
- **Making a copy** (POC 5): `AVAssetExportSession` with no `metadata` and no `metadataItemFilter` set (`LabMediaView.swift:200, 218, 271`). As I understand AVFoundation, an export with neither set copies the source's metadata, so a "smaller" copy still says where it was filmed. The "picture without sound" copy builds a composition with only the video track (lines 213-216), which should leave the timed metadata tracks behind; the other exports take the whole asset and may copy them. All to confirm on a device (A.5).
- **The file page** shows the recording date (`LabFileView.swift:205`, and the release notes row for the file page) but no location and no device for videos.

### A.3 The spec: "Send a clean copy"

**Remove by default** (everything that could identify a person, a place, a device or a moment more precisely than the day):
1. Location in every form: `com.apple.quicktime.location.*` in `moov/meta`, `©xyz` in `udta`, GPS in EXIF, any location in XMP.
2. Device and software: make, model, software version, lens model, focal length, serial-like identifiers.
3. Identifiers: `com.apple.quicktime.content.identifier`, Live Photo pairing keys, any UUID that links back to the phone's library.
4. Timed metadata tracks (`mebx`) of every kind except orientation if the player needs it (it should not: rotation is in the track's transform).
5. The time-zone offset and the time of day of the recording. Header times (`mvhd`, `tkhd`, `mdhd`) set to the export time or to midnight UTC of the kept date (see "Keep").
6. For WAV from Files: `bext` originator and description, `iXML`, `LIST/INFO`. For M4A: encoder name and `©day` unless the date is kept.

**Keep** (needed for the editor to work, not about the source):
- Picture and sound unchanged when "Original quality" is chosen (no re-encoding: a passthrough export with the filter).
- Codec, size, frame rate, colour information, rotation (`preferredTransform`), audio format and channels.
- **The recording date, as a choice, off by default:** "Keep the day it was recorded (not the time or place)". Editors often need the date for the log; I decide.

**Show** (so I know what I am about to share):
- On the file page, a **"In this file"** section: Location "Yes, recorded at a place" with "Show on map" behind a tap (spec 4.5 does this for photos; do it for video too), Device ("iPhone, model and iOS version"), Recorded (date, time, time zone), Other items ("6 more", with a list behind a tap).
- In the send sheet, one switch, **on by default**: "Remove location, device and time details". Under it, what will go and what will stay, in words: "Removes: location, phone model, time of day, time zone. Keeps: picture, sound, the day (if chosen)."
- After cleaning, **check the result before sending**: re-read the new file's metadata and refuse to send if any location or device item is still there ("Could not remove the location from this file. Nothing was sent."). Fail closed, never send the original silently.
- In the transfer's history (POC 12): "Sent clean: location and device removed".

**The name:** a **"Name for sending"** field in the send sheet, default "Interview 11 Dec.mov" (type and date, no original name), written into the SGMETA envelope, separate from the name I keep on my phone. POC 5's copies should not inherit the original name either (`LabMediaView.swift:277`).

**Cost of a clean copy:** a passthrough copy of 3 GB needs 3 GB free and some minutes of writing. The send sheet should say so, and offer to delete the clean copy after it is sent. Storage is in POC 11.

### A.4 How it could be built (for the lead to judge)

- Export with `AVAssetExportSession`, `metadataItemFilter = .forSharing()` (Apple's filter that removes location and similar items), **and** set `metadata` explicitly to the short list to keep, so nothing else rides through; for passthrough, a composition holding only the video and audio tracks (as `splitSoundAndPicture` already does for picture, `LabMediaView.swift:213-216`) so timed metadata tracks are left behind.
- Header times are outside the filter: check what an export writes there; if it copies the original time, write the file with `AVAssetWriter` instead (passthrough sample buffers), which sets them.
- For WAV, rewrite the file with only `fmt ` and `data` chunks (no re-encoding). For photos, `CGImageDestination` with the GPS and maker-note dictionaries removed.
- The check after cleaning: `AVURLAsset.load(.metadata)` and `.commonMetadata` on the result, plus the `udta` keys, compared against a deny list.

### A.5 How to confirm A.1 and A.2 with no real data

On Dinis's phone: record a 10-second made-up clip (a wall, a mug), with Location on for the Camera. Bring it in with POC 1, then make "Original quality" and "480p" copies with POC 5. Send all three to the cell's test vault and run `exiftool -a -G1 -ee` (free) and `ffprobe -show_format -show_streams` on each. That shows which keys are there, in which box, before and after; the clip and its location are throwaway.

---

## Part B. My editor's side of the link (on the lead's evidence)

The editor is a person at a desk in the newsroom, on a laptop or a phone, who gets a link from me and must open a 640 MB (or 3 GB) interview tonight.

### B.1 What the editor sees first

From the lead's screenshots: "Open", a paragraph about the `#`, a box for "A link, a token, or a key", then "An encrypted file" with Transfer (an id), Ciphertext and plaintext size, Downloads so far, Server, and "Download and decrypt". No name, no sender, no message, no expiry.

- **Good for my source:** no name and no preview before the key is used. The page says "not the name, it does not know it" while it asks the server (open.js). I would keep it so.
- **Finding (major): the editor cannot tell it is from me.** Nothing says who sent it or what it is. A careful newsroom is trained not to open unexpected links. A message inside the encryption would only show after the click, so it does not help here. What helps today is my own message sent with the link (B.6); later, perhaps an optional label I choose, such as "From: field desk", shown on the page.
- **Finding (major): no expiry shown.** The app sets 7 days (`LabUploadRun.swift:616`), the page never says so. "This link works until 18 Dec, 21:04" tells the editor whether to download it now.
- **Finding (minor): three names for one service.** The link says send.sgit.ai, the page says "Server send.sgraph.ai", the header says "part of sgit.ai", with two version badges (V0.1.1 BETA and v0.1.4). A cautious editor will wonder which one is real. One line, "send.sgit.ai opens files stored on SG/Send (send.sgraph.ai)", would settle it.
- **Finding (minor): "Downloads so far: 1" before anyone opened it.** In the evidence, the upload tool's own check counted as a download. If I later choose "one download only", my own check would use it up. Checks by the sender should not count, or the page should say "1 (the sender's check)".

### B.2 Will a large file open at all?

- **Finding (blocker for 3 GB, likely major for 640 MB): the page decrypts the whole file in memory.** In `open.js`, `api.receive(...)` returns `got.bytes`, which is then saved with `saveAs(got.bytes, ...)`; the progress says only "Downloading ciphertext…" then "Decrypting in this browser…". I did not read `send-api.js`, so I cannot say how it downloads, but a result held as one byte array means the browser must hold the whole file at once. 3 GB in a phone's browser tab will not work, and on a laptop it may or may not. AES-GCM in the browser's Web Crypto is also one-shot (no streaming), which would mean holding the ciphertext as well. To check on a laptop and an iPhone with the 634 MB test file the lead already has.
- **What I would want:** for large files, decrypt in pieces and write to disk as it goes (a streamed save, or the SGit app on the editor's side, POC 10, which downloads in parts). And a percentage with the size, not two words.
- **Finding (major): no resume for the editor.** If the newsroom Wi-Fi drops at 80%, the page starts again from nothing, and each try "Counts as one download". With a download limit that matters.

### B.3 After the download

- **Finding (major): the file lands with the name from the envelope** ("Saved as <name>. The file name was inside the ciphertext", open.js), in the editor's Downloads, which on many laptops syncs to a cloud drive. This is why the sending name (A.3) matters: "Interview 11 Dec.mov", not anything with the source in it.
- **Finding (minor): "Save again" keeps the whole file in the tab's memory** until the tab is closed (the button reuses `got.bytes`). On a shared newsroom computer, closing the tab should be suggested: "Close this tab when you have the file."

### B.4 Key sent separately: the page already supports it

- The page's own table: `#abc123def456` alone is "a transfer, link only", and "this page asks for the key that travelled separately" (open.js: the "The key, which travelled separately" input). **The web side is ready; the app only offers the joined link** (`LabViews.swift:471-473`). So "send the key separately" (first pass, change 5) is an app change only: a send-sheet choice, "Link and key together" or "Link here, key another way", with two Share buttons (link, then key) and a line telling me to send the key by a different app or read it out by phone.
- **Finding (major): the "friendly token" is short.** The page also opens `#river-cloud-3847`, a token from which "the transfer id and the key are both derived". Words and four digits are easy to read over a phone, which is attractive, but if that is the whole secret it can be guessed far more easily than a 43-character key. I do not know the word list size. For a source's interview it should never be offered, or only with a warning. A question for the SG/Send team, not something I can test.

### B.5 Which server holds my file?

- **Finding (major, to check): the app sends to dev.send.sgraph.ai, the page asks send.sgraph.ai.** The lab's default server is `https://dev.send.sgraph.ai`, one setting `lab.server` shared by sending, receiving and the speed test (`LabViews.swift:343`, `LabDownload.swift:651`, `LabSpeedView.swift:34`), the link carries no server (`https://send.sgit.ai/open/#<id>/<key>`), and the page's default endpoint is `https://send.sgraph.ai` (api.js `DEFAULT_ENDPOINT`), changeable only in that browser's settings. The lead's evidence says the test file went to dev.send.sgraph.ai and the page shows "Server send.sgraph.ai" and found it, so the two may share storage, or the test browser was set to dev. If they do not share, my editor, in a fresh browser, gets "not found" for every link the lab makes. Worth one test from a clean browser profile.

### B.6 What I would tell my editor, given today's page

"I'm sending you a link to the interview. Open it on your laptop, not your phone. It is about 640 MB; download it tonight, the link lasts a week. If it fails half way, tell me before you try again." That is three sentences of workaround the app could say for me.

## The five changes from this pass, ranked

1. **"Send a clean copy", on by default:** remove location (both places), device, identifiers, timed metadata tracks and time of day; keep picture, sound and rotation; the day only if I choose; check the result and refuse to send if anything is left (A.3).
2. **A sending name** in the envelope, separate from my name on the phone, and POC 5's copies not inheriting the original name.
3. **Large files on the editor's side:** decrypt and save in pieces with a percentage, or point large files to the app (B.2), and say on the page when a file is too large for a phone browser.
4. **Key sent separately** in the app's send sheet, since the page already accepts it (B.4); never offer the short friendly token for sensitive files.
5. **The page says when the link expires and that it is the same service**, and checks by the sender do not count as downloads (B.1); and one clean-browser test that a lab link opens on the default server (B.5).
