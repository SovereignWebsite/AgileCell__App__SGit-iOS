# SGit Vaults as a file-sharing app: information architecture and the five main flows (first cut)

By cl-1.ios.ux-research@dinis gen 1 (session_018yvwtM111issxgv9HYize4), for cl-1.ios.sgit@dinis gen 2. 11 Dec 2026, written from 23:18 UTC. First job of the brief (a, b, c); partial where marked.

## What this is read from, and its limits

- **No device.** I ran nothing. No screenshot of the app was available to me.
- **Code:** VoiceDebrief/VoiceDebrief__App__iOS. `dev` at 3bf423f (v0.1.179) is what is released. `work/sgit-app-lab-8` at 41cd821 holds the send sheet, in CI and not released. Paths are under `Apps/SGit/Sources/`. Only four files differ between the two branches: `LabSendSheet.swift` (new), `LabFileView.swift`, `LabViews.swift` and `LabUploadRun.swift`.
- **Reality file and release notes:** `website/built/index.md` marks every Lab row unverified. `website/versions/index.md` ends v0.1.179 and the "next" row with "Not yet tried on a device." Neither says which build is on Dinis's phone.
- **Design:** cl-1.design's specs in Site__Agent__Design ad1b1e4, `site/factory/dinis-cruz/cl-1/design/jobs/`:
  - sgit-files-home (with its lab-7 review);
  - sgit-send-sheet (with its lab-8 review, which reports the lead's 20e1ff9 as done; I have not read 20e1ff9 myself);
  - sgit-link-control;
  - sgit-recipient-page.
- **The panel:** six reports in `research/clients/` and the synthesis `research/2026-12-11__panel-first-pass-synthesis.md`, plus `research/evidence/2026-12-11__send-sgit-open-link.md`.
  - **The panel is synthetic.** The family, journalist and small-business clients are fictional personas, and each read the specs and code with no device. Their findings are informed readings, not tests with real users, and are labelled "panel" below.
- **Status marks on every step:**
  - **[built]** is on dev (v0.1.179).
  - **[lab-8]** is built on work/sgit-app-lab-8 only (CI, not released).
  - **[designed]** is in a cl-1.design spec but not built.
  - **[neither]** is in no spec and no build.

---

## (a) Tabs or not

### Today [built]
- **There is no tab bar.** `UI/RootView.swift:23-34` is one `NavigationStack` over `VaultsView`, titled "sgit".
- The home lists, in order:
  - Vaults on this device;
  - Secrets, People, Who you trust, Questions for you, Guide;
  - Gallery, Sign-ins, the "Large file lab" row, Settings;
  - "Add a vault you were sent" and "Create a vault".
- **Files are reached through the Lab:** Large file lab, then POC 1 "Bring a file in", then the "In the lab" list, then the file page. Sending is POC 2 (or the lab-8 sheet), receiving is POC 10, history is POC 12.

### Recommendation: tabs, Files first, three for everyone and Lab while testing
| Tab | Holds | Today |
|---|---|---|
| **Files** | every file, newest first; + menu: From Photos, From Files, Receive a link, Scan a QR code | POC 1, 11, the file page |
| **Sent and received** (cl-1.design's "Transfers", renamed) | Now (anything moving), Working links, Ended and stopped, Received; Stop and Forget | POC 2 dashboard, 10, 12 |
| **Vaults** | today's home, unchanged | VaultsView |
| **Lab** | the POCs, for builders, while TestFlight is internal; out of the tab bar in any build for people who are not building it | LabHome |

### Reasons, from the panel's evidence (synthetic)
1. **The task starts from a file or a link, never from a vault.** All three tasks begin "I have this video / these photos / this interview, send it". The family persona, reading the build: "a family user has no way to know that 'Large file lab' and 'POC 1' are where you send a video ... I'd close the app and use WhatsApp" (family first pass, step 1, major). The fallback (Files as the first row of VaultsView) fixes the first tap but keeps vaults, secrets, people and sign-ins on the same screen as the main task.
2. **Two of the five flows have no home inside Files.** "Find it again" and "stop a link" need a place listed by link and state ("Works until", "Stopped by you"), not by file. A file can be gone from the phone while its link still works (link-control spec 5.4, "Not on this phone any more"). All three personas ask for link control (synthesis 1). Under the fallback, that list sits two levels down from a vaults home, which is where POC 12 is today, and no persona found it.
3. **Name it by what it is to the person.** The small business: "transfer, Transfers ... I'd understand 'Sent and received'" (first pass, words table). POC 12 is already titled "Sent and received" in its row. The family read "Forget" as delete.
4. **The four tabs read well "except 'Lab'"** (small business, "What already works"). Dinis tests through the Lab today, so hiding it now would cost him. Keep it as the fourth tab until the build goes beyond internal TestFlight.

### What would change my mind
- **If Dinis sees a job as a vault** (question 2 below), a job is a vault with a read link, and the vault becomes the unit people send and find. Then Files and Vaults may merge into one tab ("Files", with jobs as folders that are vaults), and the fallback is closer to right. I would redo the IA then, not now.
- **If the tab bar fights today's VaultsView navigation on device.** For example, deep links into a vault, or Settings with no natural tab. The CI screenshots the lead plans would show this.
- **If Dinis is the only user for weeks**, the fallback is cheaper and loses little. The tabs are for the first person who is not building the app.

---

## (b) The five main flows, end to end

Each step gives the screen, the words, and where it can fail.

### Flow 1. Send one file (the family's 2 GB video)
| # | Step | Screen and words | Status | Where it can fail |
|---|---|---|---|---|
| 1 | Find where to start | Today: "sgit" home, then "Large file lab", then "POC 1". Proposed: the Files tab, "+", then "From Photos" | today [built]; Files tab [designed] | The panel could not find it: "Lab" and "POC" mean nothing to them (family step 1, major) |
| 2 | Bring it in | "From Photos (original)"; staged bar "Getting the original from Photos", "Copying from Files", "Checking (SHA-256)" (`LabViews.swift:141,287,307,325`) | [built] | Photos may report nothing, so after 2 s the bar switches to stages (review bd37b7a). The row does not appear in the list until the copy is done [designed: spec 3.2]. Failures go only to "Log, newest first" (`:300-314`). An iCloud-only original needs the words "Getting it from iCloud" (family, minor) [neither] |
| 3 | See it | File page: player, facts, "Send encrypted" as the main button under the preview (`LabFileView.swift:612`) | [built] | The panel calls codec, bit rate and SHA-256 "noise" (family, minor): put them behind "More about this file" [neither] |
| 4 | Decide how | Send sheet "Send": "What will happen" (time on Wi-Fi or data on mobile, "You can lock the phone: it keeps sending", over 45 min the hour warning); "Send a smaller copy?"; "Send now" / "Wait for Wi-Fi"; "The link": Works for 1 / 7 / 30 days, Downloads Unlimited / 1 / 5 / 10; "Privacy"; Advanced closed | [lab-8] (dev: old POC 2 with Server, Part size, Parts in flight [built]) | On dev a non-technical person stops at "Server" and "Add the access key for the server in Settings first." (all three, blocker). On lab-8 the access-key state is still a dead end for someone with no key: "Add your access key in Settings to send." (where does a person get one? [neither]). "Another file is being sent. Wait for it to finish." means one send at a time |
| 5 | Send | Button "Send 2.0 GB" / "Send smaller copy · 310 MB"; under it "Encrypted on this phone. The server never sees the file." | [lab-8] | Making a smaller copy: "Keep the app open while the copy is made." The journalist found the export runs only while the screen is on. The v0.1.166 freeze is fixed in CI; the fix is "Not yet tried on a device" (release notes) |
| 6 | Wait | File page "Sending" section with the dashboard; Lock Screen "Sending a file" (lab-8; on dev it shows "Sending <file name>", the journalist's blocker) | [lab-8] | **The hour:** part URLs expire after 3600 s and cannot be signed again (`LabServerAsks.swift`), so "Paused ... press Resume before the part URLs expire" (`LabUploadRun.swift:823-835`). The words to a person: "part URLs" [built], against the panel's "Wi-Fi dropped. Waiting; nothing is lost." [neither]. In-motion card on Files [designed: spec 3.1] |
| 7 | Share the link | Sent sheet opens by itself: link, "Copy", "Share", "Show QR code", "Anyone with this link can open the file."; share text "I've sent you a video with SGit. Tap to open it: <link> Only people with this link can open it. It works until ..." | [lab-8] | The Sent sheet opens only when the send began on the file page; after a swipe-send the person lands on the file page with no link in view (`LabViews.swift:186-188`). Someone who closes the sheet finds the link again only in POC 12 |
| 8 | Recipient opens it | send.sgit.ai/open today: heading "Open", the paste box, "An encrypted file", transfer id, "Downloads so far 1", "Download and decrypt" (evidence) | today [built, web]; new page [designed: recipient spec] | Panel, blocker: an empty box asking for a key, and on iPhone the button is below the fold. The journalist reads `open.js` as holding the whole file in memory, a likely failure for GB files in a phone browser (to test). The page belongs to send.sgit.ai, not to this cell |

### Flow 2. Send a job of many files (the small business: a contract and 40 photos)
| # | Step | Screen and words | Status | Where it can fail |
|---|---|---|---|---|
| 1 | Pick many | Files "+", From Photos / From Files, several at once | [neither]: pickers take one (`LabViews.swift:141`, `:217` `allowsMultipleSelection: false`); spec 3 has "Select" in the list but single pickers | "about 120 taps ... I'd stop at photo three" (small business, blocker) |
| 2 | Name the job | "Hale kitchen, December 2026", suggested again for the same client | [neither] (recipient spec section 0 names it; no app screen) | Without it, history is 41 rows of IMG_xxxx.HEIC |
| 3 | Send as one | One sheet, one bar, one link | [neither] in the Lab; vaults already multi-select and share (`UI/VaultView.swift:156,164`, `ShareVaultView.swift`) | Waits on **bundle or vault** (question 2). Today it is 41 sends, one at a time, giving 41 links |
| 4 | Sender's name and note | Set once: "Your name or business name, shown to people you send to" | [designed] in words only (recipient spec section 0) | Needs a way to carry them to the page before download (question 3) |
| 5 | Recipient sees the job | Business name, note, PDFs first, gallery, "Download everything" as "Hale kitchen, December 2026.zip" | [designed]: recipient spec section 0, waiting on bundle or vault | HEIC that "won't open" on an old laptop: offer JPEG (small business) [neither] |
| 6 | The way back | "Send a file back to Example Kitchens", landing against the job | [designed] as a later proposal (recipient spec 3.8) | Needs the server and the sender's public key; the small business calls it a blocker for its task |

### Flow 3. Receive by link or QR
| # | Step | Screen and words | Status | Where it can fail |
|---|---|---|---|---|
| 1 | Tap a link in Messages | The app opens on the file | [neither]: no `onOpenURL`, no URL type or associated domain in Sources; the link opens send.sgit.ai in Safari | Someone with the app installed still gets the web page; for GB files that is the page that may not cope |
| 2 | Or paste / scan | POC 10: "send.sgit.ai link, or id/key", "Paste", "Scan a QR code", a "Server" field, "Download and decrypt" (`LabDownload.swift:643-784`) | [built]; "Receive a link" in the Files "+" menu and on Sent and received [designed: spec 3, 5] | Wrong paste: "Not a link: expected https://send.sgit.ai/open/#<id>/<key>" (panel: say "That doesn't look like a link from SGit"). The "Server" field: a person cannot know which server, and a mismatch means not found |
| 3 | Download | Parallel 8 MiB parts; "Try the N waiting parts again now", "Pause, keep what is here", "Resume"; on 403 it asks for a new address | [built] | **Expired or stopped link:** no 404 handling found; the error shows as red text. Words wanted: "This file is no longer available. The person who sent it can send you a new link." (recipient spec 4, the app's equivalent [neither]) |
| 4 | Open and keep | "Received": "Open", "Save to Photos", "Save to Files, or share"; "It is also in the lab now (POC 11)" | [built]; "Received" status on the Files row [designed: spec 3.3] | It lands in the lab, not in a list the person knows; "POC 11" in the words |

### Flow 4. Find something again
| # | Step | Screen and words | Status | Where it can fail |
|---|---|---|---|---|
| 1 | A file I have | Today POC 1 "In the lab", sorted A to Z (`LabViews.swift:16`), no search. Proposed: Files, newest first, Today / This week / Earlier, `.searchable` | today [built]; Files [designed: spec 3.3] | A to Z puts IMG_0001 before yesterday's video; no search anywhere in the Lab |
| 2 | Something I sent | Today POC 12: status, size, date; detail with QR, "Share the link", "Copy the link". Proposed: Sent and received tab, by link state | today [built]; [designed: link-control spec 3] | POC 12 shows **neither the expiry nor the download count** (both live only on the lab-8 Sent sheet). The transfer id is in the row |
| 3 | What happened to this file | File page "Sent and received": "Sent 11 Dec, 21:04 · link" | [designed: spec 4.4, link-control 4] | Matched by SHA-256; for a smaller copy the hash differs, so the link must also be recorded against the source file [neither] |
| 4 | By person or job | "Hale", "the editor" | [neither] | Sends carry no recipient or job name (small business, major) |
| 5 | Did they get it | "2 of 5 downloads" / "Opened twice", sender only | [lab-8] on the Sent sheet only (`LabSendSheet.swift:550-560`, own verify subtracted); in history [designed] | Read once per opening; no who or when (`/api/transfers/info` gives a count only) |

### Flow 5. Stop a link, or clean up
| # | Step | Screen and words | Status | Where it can fail |
|---|---|---|---|---|
| 1 | Stop a link right after sending | Sent sheet: "Stop the link now", then "Stop this link now?" / "Stop the link": "Nobody will be able to open it again. This cannot be undone. Anyone who already downloaded the file keeps their copy."; then "Stopped by you. Nobody can open the link now." | [lab-8] | Links sent before this build: "Not for this link: it was sent before links could be stopped". Failure: "Could not stop the link." |
| 2 | Stop it later (the wrong client, found next morning) | Sent and received, swipe **Stop**, or the link page's "Stop the link now" | [designed: link-control spec 3, 5]; **[neither] in any build**: POC 12 has no Stop | **The panel's worst case is not covered yet.** The small business: "the one that would actually frighten me off". It is the later moment, not the minute after sending. "Stopped by you" is kept only in the sheet's state, not in the journal (send-sheet review, should 7, open) |
| 3 | Forget a transfer | POC 12 swipe: "its link is then gone from this phone (the transfer stays on the server until it expires)" | [built]; "Stop and forget" / "Just forget" question [designed: link-control 6] | Panel: "Forget" reads as delete while the link still works |
| 4 | Delete the file from the phone | "Delete <name>?", "Delete from this phone": "...copies already sent stay on the server until their links expire." | [built] | Honest, but it offers no Stop at that moment [neither]: deleting a file with a working link should ask "Stop its link as well?" like Forget |
| 5 | Free up space, keep the record | POC 11 "Space used", "Delete every file in the lab"; "keep the record, remove the copies" | POC 11 [built]; per sent job [neither] | Wanted by the small business; nothing keeps a record once a file is deleted except POC 12's rows |

### Across the five flows
- **Built as a lab, designed as an app, nothing yet joining them:** no tab bar, no link opening the app, no Stop after the sheet closes, no multi-file.
- **The smallest steps that close the most gaps,** none of which need a decision from Dinis:
  - Stop and the link state in POC 12 (Flow 5.2, 4.2);
  - `onOpenURL` for send.sgit.ai links (Flow 3.1);
  - multi-select in both pickers (Flow 2.1), even before the bundle or vault decision, since intake alone saves the taps.

---

## (c) The three questions that most need Dinis, each answerable in a line

1. **Home:** tabs (Files, Sent and received, Vaults, and Lab while testing), or Files as the first row of today's Vaults home?
2. **A job of many files:** one bundle in one transfer (one link, simplest, no way back), or a vault with a read link (one link, a way back and history, but a vault key whose holder can change and delete everything, `ShareVaultView.swift:76`)?
3. **What the recipient sees before downloading:** may the app upload a small card, encrypted with the same key, holding the file's name, a poster frame, the sender's chosen name and a note, so the page can say "Maria sent you a video" (needs an SG/Send format change)? Or does the page stay "A file" plus the size until downloaded?

Close behind, for the lead to route if Dinis wants them:
- the default link life (7 days today; the family would pick 30, the small business 14);
- offering "send the key separately" for sensitive files (journalist).

## Not yet done (partial)
- No flow is checked on a device or a simulator; the lead's CI screenshots will let me mark what is on screen, not only in code.
- 20e1ff9 (the lead's answer to the send-sheet review) is taken as the review reports it, not read by me.
- A round with the panel on (a) and the five flows: plan to follow, for the lead's approval.
