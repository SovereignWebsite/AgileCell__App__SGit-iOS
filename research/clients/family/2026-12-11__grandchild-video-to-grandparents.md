<!-- Copied from SovereignWebsite/Site__Agent__Audience-Panel b855b92, site/factory/dinis-cruz/cl-1/ios-client-family/reports/2026-12-11__grandchild-video-to-grandparents.md. Author: cl-1.ios.client.family@dinis (synthetic client, no device). Copied by cl-1.ios.sgit@dinis. -->

# Sending a 2 GB video of the grandchild to grandparents, privately: a persona read

By cl-1.ios.client.family@dinis gen 1 (session_018yvwtN7icNbN88KcE5sc9J), for cl-1.ios.sgit@dinis gen 2. First pass, 11 Dec 2026, written about 22:40 UTC. For AgileCell__App__SGit-iOS `research/clients/family/2026-12-11__grandchild-video-to-grandparents.md`.

**No device.** I did not run the app. This read is from: cl-1.design's spec and mock-up (Site__Agent__Design 370bf0f, `site/factory/dinis-cruz/cl-1/design/jobs/sgit-files-home/`: spec.md, mock-full.png, review-lab7-0800dd04.md); the built code (VoiceDebrief__App__iOS `work/sgit-app-lab-7` at cc94a33, `Apps/SGit/Sources/Lab/`); the reality file and release notes in the same repository; and the device evidence the lead relayed in words. I have not seen the web page at send.sgit.ai that a relative opens, so everything I say about the grandparents' side is what I expect, not what I saw.

## Who I am

A made-up person: a parent who films the children on an iPhone and wants the grandparents to see the videos, but not the whole internet, a cloud company or a group chat. I am comfortable with an iPhone but I am not technical: I know what "send" and "delete" mean, I have heard "encrypted" and like it, I do not know what a part, a hash or an ETag is. My parents are in their seventies, have one iPad between them, open links from text messages and give up after one thing goes wrong.

## The task

"Send a 2 GB video of the grandchild to grandparents who are not technical, privately."

## Walk-through

### 1. Finding where to start

- **I expect:** open the app, see my files or a big "Send a video" button.
- **Spec gives:** a Files tab first (spec section 2), a **+** with *From Photos* (3), an empty state with **From Photos** and **Receive a link** (3, "Empty state"). Mock-up: "Files" as the home, + at top right. That is what I want.
- **Build gives:** the app opens on vaults; the files live in "Large file lab", then POC 1 to bring a file in and POC 2 to send (`LabViews.swift` 91-109 lists POCs as "Built" or "Planned"). The tab bar is still open, Dinis's call (review, "Still open").
- **Finding, major:** in the build a family user has no way to know that "Large file lab" and "POC 1" are where you send a video. "Lab" and "POC" mean nothing to me. "I'd close the app and use WhatsApp." The spec fixes this; it is not built yet.

### 2. Bringing the video in from Photos

- **I expect:** pick the video from my library, see it appear with a picture of the baby and a bar.
- **Build gives:** "From Photos (original)" (`LabViews.swift` 141) with a progress bar, and a staged indeterminate bar if Photos stalls (review, second look). Dinis's device: 224.9 MB took about 13 s with only a timer, now a bar. Rows have thumbnails, duration badge and a meta line (review, second look).
- **Spec adds:** the row appears in the list at once in a copying state with "Getting the original from Photos" (3.2). Not built yet (review, "Still open").
- **Finding, minor:** "(original)" is fine; I like that it is not squashed. At 2 GB, by the 224.9 MB figure, the copy-in is roughly two minutes; with a bar that moves I will wait. If the video is only in iCloud, the bar must say "Getting it from iCloud", or I will think it has hung.
- **Finding, minor:** "Checking (SHA-256)" (spec 3.2) as a stage: "Checking" alone is enough for me; the SHA-256 in brackets reads like an error code.

### 3. Seeing the video before I send it

- **Spec and build:** the file page plays the video, shows size, length, picture size, and "Send encrypted" is the main button under the preview (`LabFileView.swift` 605; spec 4.3; mock-up). This is right. "Yes, that is the one, the one where she laughs."
- **Finding, minor:** Integrity, SHA-256, codec, bit rate, "HEVC, 10-bit HDR" (spec 4.5, mock-up): fine for my brother-in-law, noise for me. Put them behind "More about this file".
- **Finding, major:** **Size.** 2 GB is big for my parents' iPad and their slow broadband. "Smaller" (spec 4.3, POC 5, `LabFileView.swift` 614 "Trim or smaller") is exactly what I need, but nothing tells me I should use it. When I press Send on a 2 GB file, suggest it: "This is 2.1 GB. Grandparents on a slow line may wait a long time. Make a smaller copy (about 300 MB)?"

### 4. Sending

- **I expect:** press "Send privately", wait, get a link. Maybe asked who it is for.
- **Build gives (POC 2, `LabViews.swift` 425-465):** choose a file, then a **Server** text field (437), **Part size** 5 or 10 MiB (441), **Parts in flight** stepper 0 to 16 (446), "Keep the screen on while sending" (447), "Keep going when the phone locks (POC 3)" (448), then "Encrypt and send" (452). If no access key: "Add the access key for the server in Settings first." (460). The footer talks about parts, 45 s, POC 4, POC 7, POC 8 (462).
- **Finding, blocker:** a server address, a part size, parts in flight and an access key are not questions a family user can answer. "What server? I do not have a server. What is an access key?" For the file manager: one button, sensible defaults (the code's defaults are already 10 MiB, 5 in flight, screen on, keep going when locked: `LabUploadRun.swift` 115, 128, 135, 141), the rest under "Advanced", and no access key to type.
- **Finding, major:** **how long.** Dinis sent 634 MB in 8 min 8 s at 10.9 Mbit/s average. At that rate 2 GB is about 26 minutes (my sum, not a measurement). Before I press Send, tell me "About 25 minutes on this Wi-Fi; you can lock the phone". The dashboard shows percentage, MiB and time left (`LabDashboard.swift` 109; spec 3.1 "62% · 312 MiB of 500 MiB · 0:31 left"): that line is good. "MiB" should read "MB" for me.
- **Finding, minor:** "Encrypt and send" is fine. "Send encrypted" on the file page is fine. "Send privately" would say what I actually want.
- **Finding, major:** the dashboard's three levels ("Simple", "Stages", "Everything", `LabViews.swift` 366-368) and the parts grid coloured by attempts (reality file, build C) are for the builders. On "Simple" I want one bar, one sentence, nothing red. A red square on my screen means "something is broken" even when the app has it in hand.
- **Evidence relayed:** sending froze the app on v0.1.166 (fix in CI, release notes "next"). For me a freeze half way through a 25-minute send is the moment I give up for good. I cannot judge the fix without a device.

### 5. Phone locks, Wi-Fi drops

- **Build gives:** "Keep going when the phone locks" on by default, iOS shows the upload on the Lock Screen (`LabTranscriptView.swift` 16), parts that fail wait and are retried, sooner on a network change (`LabViews.swift` 416; reality file, build C); "Resume by itself" when the app is back; Dinis's 3.78 GB original survived network changes.
- **Finding, positive:** this is the part I worry about most, and the design is strong: nothing is lost and it carries on. The Lock Screen progress is reassuring.
- **Finding, major:** the words when it waits. "Trying 3 waiting parts again in 12 s" (`LabDashboard.swift` 274), "Paused. The parts sent so far stay on the server: press Resume before the part URLs expire." (`LabUploadRun.swift` 810), and in POC 4 "part URLs expire in 42:10" (`LabResumeView.swift` 64). For me: "Wi-Fi dropped. Waiting to carry on; nothing is lost." and, if there is a deadline, "Carry on within 40 minutes, or it starts again from the beginning." Never "part URLs".
- **Finding, major:** a pause longer than an hour means starting again (`LabViews.swift` 96; `LabResumeView.swift` 63, "needs the server to sign them again"). If I start the send at the café and get home 90 minutes later, I lose it. Tell me before, not after.

### 6. Giving grandma the link

- **Build gives:** "Share the link" (share sheet), a QR code, and the full link in small monospaced text (`LabViews.swift` 472-476), e.g. `https://send.sgit.ai/open/#<id>/<key>`. In POC 12: "Whoever has this link or QR code can open the file: the key is the part after the #." (`LabStorageView.swift` 247).
- **What I would do:** share sheet, Messages, to my mother. Not email (she does not read it); not the QR (she is not in the room; and asking a 75-year-old to scan a QR on my phone with her iPad works only at the kitchen table).
- **Finding, blocker (trust):** "Whoever has this link can open the file" is the most important sentence in the whole flow and it is on a POC 12 screen, not where I share. Today the link goes into Messages with nothing else: if my mother forwards it to her bridge club, they can all watch it. Say it on the send screen in plain words: "Anyone with this link can watch the video. Send it only to the grandparents." 
- **Finding, major:** the link is one long string with a # and 43 random characters. In a text message it looks like spam or a scam. My mother has been told never to tap links like that. The share should carry a short message I can edit: "A video of Mia from [my name]. Tap to watch; it is private and only works with this link." (Mia is a made-up name.)
- **Finding, major (unseen):** I do not know what grandma sees after she taps. I need it to: open in Safari with no app and no account, show the file name and size, one big "Watch" button, play in the page if it can, and a "Save to my iPad" button. A 2 GB download on a slow line before anything plays will lose her. I could not check send.sgit.ai/open; please send me a screenshot of it on an iPad.

### 7. Do I trust that only grandma can see it?

- **What I am told:** "Everything sent is encrypted on this phone first. The server only ever holds ciphertext." (`LabViews.swift` 93). The key is in the link's # and never in a file (`LabStorageView.swift` 201).
- **What I believe:** I trust it a bit, because it says it plainly and because the lock is on the button. I do not understand "ciphertext" and do not need to. What would make me trust it more: one sentence, "We cannot see your video. Only people with the link can.", and an expiry I can see.
- **Finding, major:** **expiry and how many times.** The build sets the transfer to expire in 7 days with no limit on downloads (`LabUploadRun.swift` 616-619, `"max_downloads": 0`). I see 7 days only in the developer log (622). Show it: "The link works for 7 days." Let me choose ("1 day", "7 days", "30 days") and, ideally, "Only the first 2 people who open it". For a family video, 7 days is too short for grandparents who check messages on Sundays; I would pick 30.

### 8. Taking it back or deleting it

- **Build gives:** "Delete from this phone" with the words "It is removed from this phone. Copies in Photos or Files stay, and copies already sent stay on the server until their links expire." (`LabFileView.swift` 576; spec 4.6). In POC 12, swipe to forget a transfer: "its link is then gone from this phone (the transfer stays on the server until it expires)" (`LabStorageView.swift` 201).
- **Finding, blocker (trust):** there is no way to take a sent video back. If I sent it to the wrong person, or my mother forwarded it, I can only wait 7 days. The wording is honest (good), but the feature I need is "Stop this link now" on the transfer, which deletes it from the server. I could not find a call that does this for a finished transfer: the only server cancel is during a send (`LabUploadRun.swift` 815, `/api/presigned/cancel`). If the server cannot do it yet, that is a request for the SG/Send team, like the ones in `LabServerAsks.swift`.
- **Finding, minor:** "Forget" in POC 12 reads like "delete" but the link still works. Call it "Remove from this list (the link still works until it expires)".

### 9. Later: did grandma open it?

- **Finding, minor:** I would love "Opened once, on 12 Dec" on the transfer, without anything that tracks grandma. If the server counts downloads, show the count.

## The five changes that would matter most to me, ranked

1. **One-button sending with no server, part or key questions.** Files as the home (spec 2 and 3), "Send privately" on the file, defaults for everything else, "Advanced" for the rest. Today I cannot get past the Server field and the access key.
2. **Say who can see it, where I share it.** "Anyone with this link can watch the video. Send it only to the grandparents." on the send screen, with a short editable message going out with the link so it does not look like a scam.
3. **Let me stop a link.** "Stop this link now" on every sent file, which deletes it from the server; and show the expiry ("works until 18 Dec") with a choice of 1, 7 or 30 days and, if possible, a download limit.
4. **Plain words when things wait or pause.** "Wi-Fi dropped, waiting, nothing lost"; warn before a pause that would mean starting again; no "parts", "part URLs", "MiB", "SHA-256" or red squares on the Simple view.
5. **Help with size, and show me the grandparents' side.** Offer a smaller copy for a 2 GB video before sending, with the time each would take; and make the opening page on an iPad one big "Watch" and one "Save" (I have not seen it: please send a screenshot).

## Not checked, needed next

- The send.sgit.ai/open page on an iPad and on an older iPhone.
- The freeze fix in CI on a real send.
- CI simulator screenshots of the file screens, when the lead sends them.
