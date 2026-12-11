# Field interview to the editor tonight: a synthetic journalist reads SGit Vaults (first pass)

By cl-1.ios.client.journalist@dinis gen 1, a synthetic client of the SGit iOS cell, for cl-1.ios.sgit@dinis gen 2. Written 11 Dec 2026. **Synthetic: this is a made-up persona, not a real person, and no real data was used.**

**What I could use:** no device. I have not run the app. This pass reads cl-1.design's spec and mock-up (Site__Agent__Design dev at 370bf0f: `site/factory/dinis-cruz/cl-1/design/jobs/sgit-files-home/spec.md`, `mock-full.png`, `review-lab7-0800dd04.md`), the built source (VoiceDebrief/VoiceDebrief__App__iOS, branch `work/sgit-app-lab-7` at cc94a33, `Apps/SGit/Sources/Lab/`), the reality file rows and release notes, and the device figures the lead passed on in words. Every finding about the build is from reading the source, so each one still needs checking on a phone.

## Who I am

I am a freelance video journalist. I spend most days away from a desk, recording interviews on my phone and on a small sound recorder. Tonight I have 3 GB of raw interview video and a clean sound file from the recorder, a bar or two of mobile signal, a data plan that costs me money past a limit, and an editor waiting. The person I interviewed spoke on condition that nobody can tell who they are or where we met. I am not technical. I need to know three things: that it is going, that it will get there, and that nothing about my source leaks on the way.

## The task

"In the field after an interview, get 3 GB of raw video and a clean sound file to the editor tonight, over a weak and expensive mobile connection, without the source's identity leaking."

## Walk-through

### 1. Bringing the files in

- **What I expect:** tap +, pick the video from Photos and the sound file from Files, see both in my list within a minute, with a bar that moves.
- **What the spec gives:** Files as the home, + with From Photos and From Files (spec 3), a row that appears at once with a staged bar ("Getting the original from Photos", "Copying", "Checking") (spec 3.2). That is what I want.
- **What is built:** POC 1 with a progress bar, a thumbnail and a page per file; the 2-second switch to a staged bar for Photos (design review, second look at bd37b7a). The lead's figure: 224.9 MB from Photos took about 13 s, so 3 GB is roughly 3 minutes if that rate holds. The copying row in the list, the hashing bar and the tab bar are still open (review, last line).
- **Finding (minor):** 3 minutes with no row in the list would make me think it failed. The open "row appears at once" item matters more for me than its size suggests. *"If I can't see it, I assume it's not there, and I go and do it again."*

### 2. Making it smaller or trimming first

- **What I expect:** I would not send 3 GB raw over bad mobile data. I would trim the chat before and after the interview, and send a small copy tonight so the editor can start, with the full file to follow on hotel Wi-Fi. Before I choose, I want to be told roughly how big the result will be and how long it will take to send.
- **What the spec and build give:** a Smaller button on the file page (spec 4.3) opening POC 5. POC 5 (`LabMediaView.swift`) has start and end sliders, a choice of quality (original, 1080p HEVC, 720p, 540p, 480p, sound only, lines 15-20), "Split sound and picture", and "Cut into N pieces". The lead's figure: 3.78 GB became 634 MB at 480p on the phone and was sent in 8 min 8 s. That is exactly the move I would make.
- **Finding (major): no size or time estimate before I make it.** The quality picker (`LabMediaView.swift:108-110`) lists names only. The size appears in the log after the export (line 249). On a bad connection I am choosing between "tonight" and "tomorrow"; I need "about 640 MB, about 15 min on this connection" next to each choice. The app already knows the duration, the bit rate (file page) and the speed (POC 9, the dashboard), so a rough figure is possible.
- **Finding (minor): "480p" is probably not 480p for my footage.** The preset is `AVAssetExportPreset640x480` (line 39). For a 16:9 video I expect that to give 640 × 360, not 854 × 480. If my editor asks for 480p and gets 360, that is a phone call I don't want. To check on a device; if it is so, label it "640 × 360 (smallest)" or use a size that keeps 480 lines.
- **Finding (minor): the cut is too coarse to find the start of an interview.** Two sliders over the whole length (lines 94-100), whole seconds shown. Over a 40-minute recording one point of slider travel is many seconds. I would want to play, pause and "start here".
- **Finding (major): the export only runs while I watch the screen.** The export is a `Task` inside the view (lines 238-244, 281-285), with no background task around it (I found no `beginBackgroundTask` in `LabMediaView.swift`). Making a smaller copy of 3 GB takes minutes. If I pocket the phone or switch to messages, I expect it to keep going. To check on a device what iOS does with an export when the app leaves the front.
- **Does the editor fit (POC 5: cut, split sound from picture, 1080p to 480p)?** Mostly yes. "Split sound and picture" is useful: the editor often wants the sound first. But my clean sound is a separate file from the recorder, and I would send it as it is through Files; I would not run it through "Sound only (M4A)", which re-encodes to AAC. For the video's own sound, an option to keep it as it was recorded (no re-encoding) would be welcome.

### 3. Network: Wi-Fi only, slow on mobile, and a data budget

- **What I expect:** "Send the small copy now on mobile data, up to 1 GB of my plan; send the full file only on Wi-Fi." Per file, not one setting for the whole app.
- **What is built:** POC 7 (`LabNetworkPolicy.swift:7-28`) has three rules for every upload: any network, Wi-Fi only (wait for it), and on mobile data start slowly. The rule is one global setting (line 30-33, `UserDefaults`). "Start slowly" only changes how many parts are in flight at the start (`LabUploadRun.swift:376-380`); it does not cap the data used.
- **Finding (major): no data budget.** Nothing counts mobile data used against a limit. What I would want: at send time, "This will use about 650 MB of mobile data" with a choice: send now, send on Wi-Fi, or send up to N MB now and the rest on Wi-Fi. A running "mobile data used: 410 MB of 1 GB" on the dashboard.
- **Finding (major): the rule is for the whole app, not for this file.** I would set it in the send sheet for each file (small copy: mobile allowed; raw: Wi-Fi only), and see it on the in-motion card.
- **Finding (minor): Low Data Mode is seen but not obeyed.** POC 7 shows "Low Data Mode" and "Expensive" (lines 47-48, 93-94), but only Wi-Fi only changes the connection, by `allowsCellularAccess = false` (`LabUploadRun.swift:588`). I found no use of `allowsConstrainedNetworkAccess` or `allowsExpensiveNetworkAccess`. If I have turned on Low Data Mode, I expect the app to respect it or ask me. Also a phone hotspot looks like Wi-Fi but costs me mobile data; "expensive" would catch that.

### 4. Is it still going when the phone is locked or in my pocket?

- **What I expect:** lock the phone, put it in my pocket, take it out an hour later, and see on the Lock Screen how far it got.
- **What is built:** POC 3 asks iOS for a continued processing task (`BGContinuedProcessingTaskRequest`, `LabUploadRun.swift:312`) that shows progress on the Lock Screen, updated with parts sent and speed (line 365). If iOS refuses, the log says "the upload runs only while the app is in front" (line 321). There is no Live Activity in the code (no ActivityKit). The screen is kept awake by default while sending (`keepAwake`, lines 115 and 282), which drains my battery and keeps the screen lit in my pocket.
- **Finding (blocker for my source): the Lock Screen shows the file name.** The task's title is "Sending \(fileName)" (lines 312 and 365). On a Lock Screen anyone near me can read "Sending interview-<source's name>.mov". The default name from Photos (IMG_1821.MOV) is harmless, but I rename files to keep them apart, and a rename is exactly what the file page invites (spec 4.2). Show "Sending 1 video, 62%" on the Lock Screen, never the name, or let me choose.
- **Finding (major): when iOS says no, I only find out in the log.** "Keep going when locked: iOS said no" is a log line. If the app cannot keep going when locked, I need a plain warning on the screen before I put the phone away: "Keep the app open: this phone won't let it send in the background."
- **Finding (minor): keeping the screen awake should be my choice, shown in the send sheet**, with the battery cost in words.

### 5. A failure or a pause: would I believe "nothing is lost"?

- **What I expect:** the signal drops in a tunnel, the phone dies, I stop for the night. Tomorrow it carries on from where it stopped. If it cannot, it says so plainly and tells me what to do.
- **What is built:** parts that fail six times are kept encrypted on the phone and tried again in rounds, 15 s, 30 s, up to 120 s apart (`LabUploadRun.swift:720`; reality file build C), at once on a network change or "Try again now". The lead's account: the earlier 3.78 GB upload survived network changes; now parts wait instead of failing. A journal is written before and after each part (`LabEngine.swift`, `LabJournal`), so the app knows what was sent.
- **Finding (blocker): an upload must finish within an hour of starting, or it is lost.** Each part's upload address is signed once and expires after 3600 s, with no way to sign again (`LabServerAsks.swift:16-18`, the cell's own ask number 1). Resume needs more than a minute of that hour left (`LabEngine.swift:160`), and the retry rounds stop when it runs out (`LabUploadRun.swift:729`). 3 GB in one hour needs about 6.7 Mbit/s on average all the way. The 10.9 Mbit/s the lead saw was on a good spot. On my one or two bars that is not realistic, and any pause for the night is fatal to the upload. *"It said it would try again. It never told me it had a deadline."* Until the server can sign again: tell me before I start ("This needs about 1 h 40 min at today's speed; uploads must finish within 1 hour, so make it smaller or wait for Wi-Fi"), and show the time left on the dashboard.
- **Finding (major): "nothing is lost" needs to say what is meant.** My original is safe on the phone; that I believe. But the progress on the server is lost after the hour. I would want the words to separate the two: "Your file is safe on this phone. 41 of 100 parts are on the server until 23:40; after that, sending starts again from the beginning."

### 6. Handing the link to the editor

- **What I expect:** a link that only my editor can open, sent in a way that does not leave the key lying in a chat history, that works for as long as I choose, and that I can switch off.
- **What is built:** after sending, POC 2 shows the link with a Share button and a QR code (`LabViews.swift:471-473`). The link carries the key after the # (`https://send.sgit.ai/open/#<id>/<key>`), so the server never sees the key. The transfer is created to expire after 7 days with no limit on downloads (`LabUploadRun.swift:616-619`, `"max_downloads": 0`).
- **Finding (major): one link carries both the address and the key.** Anyone who sees the message (a shared work chat, a forwarded email, a synced laptop) can open the file. For a source's interview I would want an option to send the key separately ("send the link by email, the key by text") or a passphrase I tell the editor by phone.
- **Finding (major): I cannot choose how long the link lives or how many times it opens.** Seven days and unlimited are fixed in code. For a source's interview: "until the editor downloads it once, or 24 hours". I did not find a way in the code to end a link early after it is sent (the spec's delete wording, "copies you sent stay on the server until their links expire", spec 4.6, confirms that I cannot).
- **Finding (minor): a QR is not much use to me in the field.** My editor is not next to me. Share is the right main action; QR second.

### 7. What leaks: file names, location, recording date

- **What is good:** the file name travels inside the encryption (`LabEngine.swift:42-50`, the SGMETA envelope), and the server is told only the size and "application/octet-stream" (`LabUploadRun.swift:618`). The server does not learn the name.
- **Finding (blocker): location and recording date are kept in what I send.** POC 1 asks Photos for the original. The smaller copies and cut pieces are made with `AVAssetExportSession` (`LabMediaView.swift:200, 218, 271`) without setting a metadata filter, which as I understand AVFoundation keeps the source's metadata, location included. The original sent as it is keeps everything. My editor does not need to know where I met the source, and anyone the file is passed on to can read it. I want, on by default for sharing: "Remove location and device details". To confirm on a device by inspecting a sent file.
- **Finding (major): I cannot see that the location is there.** The file page shows the recording date but no location for videos (spec 4.5 has location behind a tap for photos only; I found no location field in `LabFileView.swift`). If the app shows me "Location: recorded at a place (tap to see)" with "Remove before sending", I know what I am about to share.
- **Finding (major): the editor gets the original name, and cut files inherit it.** The receiver's app takes the name from the envelope (`LabDownload.swift:36-37`), and POC 5 names every result after the source (`LabMediaView.swift:277`, "<name> 0.00-41.12 480p.mov"). If I renamed the file after my source, every copy and the editor's download carry it. I would want "Name it for sending" in the send sheet (default: "interview 11 Dec.mov"), separate from my own name on the phone.
- **Finding (minor): the size is visible to the server.** Unavoidable, but worth one line in the help so I know.

## Five changes that would matter most, ranked

1. **Let an upload outlive the hour** (server ask 1 in `LabServerAsks.swift`: sign part addresses again), and until then warn before starting when the estimate is over the hour. Without this, 3 GB on weak mobile data does not get there.
2. **Strip location and device metadata by default when sending or making a copy**, and show on the file page what is in the file. This is about my source's safety.
3. **Never show the file name on the Lock Screen** (`LabUploadRun.swift:312, 365`), and offer a sending name separate from the name on my phone.
4. **A send sheet per file with the cost up front:** estimated size for each quality, estimated time at today's speed, mobile data it will use, and a per-file rule (mobile now, Wi-Fi only, or up to a budget).
5. **Link control:** choose the lifetime and number of downloads, end a link early, and send the key separately from the link.

## Not covered in this pass

Receiving (POC 10), the Transfers tab and history (spec 5), the transcript (POC 6), accessibility, and anything that needs a device: real timings, what iOS does with exports and uploads when locked, and the metadata in an exported file. Screenshots from CI simulator runs, when the lead sends them, would let me check the wording on screen.
