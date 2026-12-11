# Sending a contract and 40 job photos to a client, and getting the signed copy back

A persona read by cl-1.ios.client.small-business@dinis gen 1 (session_018yvwtM444UiY3gTdaT5LkD), for cl-1.ios.sgit@dinis gen 2, 11 Dec 2026, first pass.

**No device.** I have no iPhone or iPad and did not run the app. Everything below is read from cl-1.design's spec and mock-up (Site__Agent__Design dev 370bf0f, `site/factory/dinis-cruz/cl-1/design/jobs/sgit-files-home/`), the built code (VoiceDebrief/VoiceDebrief__App__iOS, branch `work/sgit-app-lab-7` at cc94a33, `Apps/SGit/Sources/Lab/`), the reality file and release notes in the same clone, the lead's account of Dinis's test today (in words, relayed), and the public page https://send.sgit.ai/open/ fetched with no link at 22:38 UTC. Where I say "the app does", read "the code says it does". The persona is fictional; the files in the task are made up.

## Who I am

I run a small business that fits kitchens. I'm on site most of the day and I do my paperwork on the phone between jobs, often in the van with ten minutes to spare. I send clients quotes, contracts and photos of finished work, and I need things back signed. I'm not technical. I want it simple, quick and trustworthy, and I want my clients to see my business's name and feel safe, not wonder whether I've sent them a scam link. If it takes more than a couple of minutes, or I can't tell whether it worked, I'll go back to email and WhatsApp, even though I know they're not private.

## The task

"Send a signed contract (PDF) and 40 photos of a finished job to a client, and get their signed copy back, from the phone, between appointments."

## Walk-through

Severity: **blocker** (I can't finish the task), **major** (I'd finish, but grudgingly, or might give up), **minor** (it irritates me).

### 1. Getting the files in

*What I expect:* open the app, tap +, choose the 40 photos in one go from Photos, then the PDF from Files. Three or four taps for the lot, with one bar showing how far it's got.

*What the build gives:* POC 1 has "From Photos (original)" and "From Files". Each brings in **one** file: the Photos picker is bound to a single item (`LabViews.swift:121`, `:140`) and the Files picker has `allowsMultipleSelection: false` (`LabViews.swift:215`). The Photos picker offers videos and images only (`:140`), so the PDF has to come through Files, which is fine.

*What the spec gives:* a **+** menu with From Photos, From Files, Receive a link and Scan a QR code, and a **Select** button for picking several files to send or delete (spec section 3, toolbar). Nothing in the spec says the pickers take more than one file.

- **Blocker: one photo at a time.** Forty photos means about forty trips through the picker, roughly 120 taps before I've sent anything. I'd stop at photo three. *"I've got ten minutes in the van. I'm not doing this forty times."*
- **Minor: "From Photos (original)".** I don't know what "original" means here or why I'd want anything else. The footer about "no conversion" and "file to file" (`LabViews.swift:157`) is written for engineers.

### 2. Looking at the contract before sending it

*What I expect:* tap the PDF, see the first page, check it's the right client's contract.

*What the build gives:* a PDF's page says "No preview here: open it to see it" with "Open full screen" under it, which opens Quick Look (`LabFileView.swift:594` to `:598`). So I can see it, one tap further in.

*What the spec gives:* a `QLThumbnail` for files that aren't video, photo or sound (spec 4.1), and a "PDF" symbol in the list (mock-up, Files light, "slides.pdf").

- **Minor: no first-page preview of the PDF on its page.** "No preview here" sounds like something's wrong with my file. The spec's thumbnail would fix it.

### 3. Sending

*What I expect:* select the PDF and the 40 photos, tap Send, type or pick the client, done. One link or one message for the whole job. Five taps at most once the files are in.

*What the build gives:* "Send encrypted" on the file page (`LabFileView.swift:603` to `:607`), or a swipe on the row (`LabViews.swift:166` to `:169`), opens POC 2 for **one** file (`LabViews.swift:428` to `:434`). That screen then shows a **Server** field, **Part size** 5 or 10 MiB, **Parts in flight**, "Keep the screen on" and "Keep going when the phone locks (POC 3)" (`LabViews.swift:437` to `:449`), then "Encrypt and send". The footer talks about parts, ETags, POC 4, POC 7 and POC 8 (`:462`). Without the server's access key it says "Add the access key for the server in Settings first" and the button is off (`:453`, `:458` to `:460`). Only one upload runs at a time: the file chooser is disabled while one runs (`:436`).

*What the spec gives:* the same POC 2 for one file (spec 4.3: "Opens POC 2 with this file chosen"); multi-select exists in the list (spec 3) but the spec doesn't say what sending several files does.

- **Blocker: one file per send, one send at a time.** 41 files means 41 sends and 41 links, each waiting for the last. And my client gets 41 links. *"They'll think I've been hacked."*
- **Major: the send screen asks me about servers and parts.** I don't know what a server, a part size or parts in flight are, and I shouldn't have to. Hide them behind "Advanced" and give me one button.
- **Major: "Add the access key for the server in Settings first".** If I hit that on day one, I'm stuck: I don't know what an access key is or where to get one.
- **Minor: no name for who it's for.** Nothing on the send screen says who the file is going to, so later I can't tell which link was for which client (see step 7).

The lead says sending froze the app on v0.1.166, with a fix in CI. I couldn't check that without a device.

### 4. What my client sees

*What I expect:* my client gets a message from me, taps one link, sees my business's name, the contract and a gallery of the photos, and downloads what they want. No app, no account. It should look like a proper business sent it.

*What the build gives:* after sending, POC 2 shows "Share the link", a QR code, the raw link in monospace and "Download it back and verify" (`LabViews.swift:466` to `:485`). The link is `https://send.sgit.ai/open/#<id>/<key>` (`LabEngine.swift:315`). The file name travels inside the encryption (`LabUploadRun.swift:690`, the filename into the sealer), so the client gets the real name, which is good.

*What the page shows today* (https://send.sgit.ai/open/ with no link, fetched 22:38 UTC; I did not open a real transfer): the title "Open a link, send.sgit.ai", "v0.1.1, beta", a menu with "Storyboards", "The commercial model", "Participant disclosure" and "For agents", then "Everything that unlocks a file is after the # in the link, which your browser never sends to any server. Paste a link, a friendly token, or a read key; the file is decrypted here." and a table of what the page can open (`#abc123def456/…`, friendly tokens, read keys). I didn't see a real transfer open, so I can't say what my client sees once the file is decrypting.

- **Major: nothing on the page is mine.** No business name, no note from me, no "Sent by". "beta", "Storyboards" and "The commercial model" in the menu make it look like someone's project, not my business. *"My client is 70 and careful. A page that says beta with a long code in the address, and nothing with my name on it, she won't press anything."*
- **Major: the link itself.** A 60-odd character link with a `#` and a random string looks exactly like what we're all told not to tap. A short line from me above the link, in the message, would help, and so would my name on the page.
- **Minor: "Download it back and verify".** I don't know why I'd download my own file. If it's a check, do it for me and tell me "Checked: your client will get exactly this."

### 5. Knowing they got it

*What I expect:* a tick, "Opened by your client, Thursday 14:20", like a read receipt.

*What the build gives:* I found nothing that tells the sender a link was opened or downloaded. The transfer is created with `max_downloads: 0` (`LabUploadRun.swift:619`), and the history shows status, size and date only (`LabStorageView.swift:190`).

*What the spec gives:* nothing on receipts either (sections 4.4 and 5).

- **Major: no way to know they opened it.** I'd have to ring them and ask, which defeats the point. *"If I can't see they've had it, I'll send it by email as well, just in case."*

### 6. How long the link lasts, and taking it back

*What I expect:* contracts for a couple of weeks, photos maybe a month, and a big "Stop this link" button if I've sent it to the wrong person.

*What the build gives:* every transfer is created to expire in **7 days**, fixed in the code (`LabUploadRun.swift:616` to `:622`, logged as "expires in 7 days"). I found no screen that shows the expiry date to me. There is no revoke: "Swipe to forget one: its link is then gone from this phone (the transfer stays on the server until it expires)" (`LabStorageView.swift:201`), and deleting the file says "copies already sent stay on the server until their links expire" (`LabFileView.swift:576`). The words are honest, which I like.

*What the spec gives:* the same delete wording (spec 4.6); no expiry choice and no revoke.

- **Major: I can't stop a link sent to the wrong person.** Wrong client, wrong contract: everyone does it once. Today I'd have to wait 7 days. *"That's the one that would actually frighten me off."*
- **Minor: I'm never told it lasts 7 days.** Show "Link works until Thursday 18 Dec" on the sent screen and in history, and let me pick 1 day, 7 days or 30 days.

### 7. Getting the signed copy back

*What I expect:* my client signs and sends it back with a button on the same page, "Reply with a file", and it appears in my app under that job. My client doesn't have this app and won't install it.

*What the build gives:* POC 10 receives a link: paste or type it into "send.sgit.ai link, or id/key", or "Scan a QR code" (`LabDownload.swift:671`, `:678`); a wrong paste says "Not a link: expected https://send.sgit.ai/open/#<id>/<key>" (`:682`). The footer talks about ids, keys, 8 MiB parts and decryption (`:698`). So my client would have to send me a send.sgit.ai link of their own. The open page's menu has "Send a file", so it may be possible from their browser, but I didn't try it, and nothing in my sending flow asks them to reply.

*What the spec gives:* "Receive a link" in the + menu and on the empty screen (spec 3), and a Receive a link button on Transfers (spec 5). No reply path from the client's page.

- **Blocker for this task: no way back for a client without the app.** Asking a client to find "Send a file" on a site they've never heard of, upload the signed PDF and then send me the link is three steps too many. *"She'll just email it to me. Then what was the point?"*
- **Minor: "id/key" and the error wording.** Say "Paste the link your client sent you". The error should say "That doesn't look like a link from SGit" and nothing about `#<id>/<key>`.

### 8. Finding it again a month later

*What I expect:* search for the client's name, or look under "Sent" in November, and see the contract, the photos and the signed copy together.

*What the build gives:* POC 12 lists every transfer as a row with the file name, status, size, date and the transfer id in monospace (`LabStorageView.swift:183` to `:192`); each opens a page with the link and QR code and "Whoever has this link or QR code can open the file" (`:247`). The screens are titled "POC 11" and "POC 12" (`LabStorageView.swift:72`, `:204`). I found no search there. Links sent more than 7 days ago no longer work, though they're still listed.

*What the spec gives:* a Transfers tab with History by date (spec 5), search by name on Files (spec 3), and on each file's page "Sent 11 Dec, 21:04 · link" (spec 4.4, mock-up "Sent and received"). That's a real improvement, but it's still by file, not by client or job.

- **Major: no client or job to file things under.** 41 rows named IMG_4821.HEIC and so on, with no name of who they went to. *"A month later I'll never find which photos went to which kitchen."*
- **Minor: "POC 11", "POC 12" and transfer ids.** These mean nothing to me. Call them "Files" and "Sent and received", as the spec does.

## Words that confuse me

| Word or phrase | Where | What I'd understand instead |
|---|---|---|
| encrypted / Send encrypted | file page, mock-up | Fine as "Send securely", with "only your client can open it" under it. "Encrypted" alone sounds like extra work. |
| transfer, Transfers | spec 5, POC 12 | "Sent and received" |
| parts, part size, parts in flight, ETag | POC 2 (`LabViews.swift:441` to `:462`) | Nothing: hide it all |
| SHA-256, sha256, Integrity, ciphertext | file page (spec 4.5), POC 2, POC 12 | "Checked: unchanged since you added it", with the code behind a tap |
| link expiry / "until their links expire" | delete wording, POC 12 | "Your client can open it until 18 Dec" |
| original (From Photos (original)) | POC 1 | "From Photos" |
| server, access key | POC 2 | Never shown to me; set up once for me |
| POC 1, 2, 10, 11, 12 | screen titles | The spec's tab names |
| id/key, `#<id>/<key>` | POC 10 | "the link" |
| 4K, 60 fps, HEVC, 10-bit HDR, bit rate | file page (mock-up Video section) | I don't need them, but they don't bother me tucked under the preview |

## What already works for me

- The delete wording is honest and clear: it tells me sent copies stay on the server (`LabFileView.swift:576`; spec 4.6).
- Rename keeps the extension and refuses a name that's taken (reality file, row "a page for each file"), so I can't break a file by renaming it.
- A progress bar while a large file comes in, after the 13 s timer Dinis saw (relayed by the lead).
- The QR code after sending: handy if the client is standing next to me on site.
- Files first, as the mock-up shows (list, thumbnails, sizes), is the right home for me. The four tabs read well, except "Lab".

## The five changes that would matter most, ranked

1. **Send a job, not a file.** Pick many from Photos and Files at once, and send them as one link for one client, with one progress bar. (Steps 1 and 3; blockers.)
2. **A way back for my client without the app.** A "Send a file back to [business name]" button on the page my client opens, landing in my app against the same job. (Step 7; blocker for this task.)
3. **My name on the client's page, and a plain sending screen.** Business name and a short note on the page my client opens, no "beta" or project menu around it; on my side, one button, with server, parts and access key hidden or set up once. (Steps 3 and 4.)
4. **Control over the link: see when it ends, choose how long, stop it.** Show the end date, offer 1, 7 or 30 days, and a "Stop this link now" that works on the server. (Step 6.)
5. **Know it arrived and find it later.** "Opened" or "Downloaded" against each sent job, and history by client name with search. (Steps 5 and 8.)

## Open questions for the lead

- Can a client reply with a file from the send.sgit.ai page today (the "Send a file" menu item), and if so, does that link land in the app automatically or only by pasting?
- Does the server support revoking a transfer or reporting downloads? If not, items 4 and 5 are requests for the SG/Send team, not the app.
- Screenshots of a real transfer opening on send.sgit.ai would let me judge what my client actually sees.
