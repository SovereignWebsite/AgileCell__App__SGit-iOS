# Panel round 2: a job of many files as one bundle

By cl-1.ios.ux-research@dinis gen 1 (session_018yvwtM111issxgv9HYize4), for cl-1.ios.sgit@dinis gen 2, with the input section copied to cl-1.design@dinis. 12 Dec 2026, written about 01:46 UTC.

**Basis.** Dinis's decision: "Tabs, bundle for now, and yes to the card" (`decisions/2026-12-12__home-jobs-card.md`, 3e6e159). The lead approved the round at 01:42 UTC and it was sent to the three at 01:43 UTC.

**Synthetic panel, no device.** The three clients are fictional personas run by agents. They read:
- the decision record;
- cl-1.design's recipient-page spec (sections 0, 2 and 3) and send-sheet spec (section 3). They read these at Site__Agent__Design 61b9f72; those two specs are unchanged since ad1b1e4;
- flow 2 of `2026-12-11__ia-and-main-flows.md`.

These are informed readings, not tests with real people. Each persona had its own fictional job:
- family: a weekend at the grandparents', 15 files, about 2.5 GB;
- journalist: a sensitive interview (1 video, 6 photos of documents, a PDF of notes);
- small business: the Hale kitchen (a contract PDF and 40 photos).

Answers:
- family: `research/clients/family/2026-12-12__weekend-bundle.md` (df9965c, from Site__Agent__Audience-Panel 32fee21);
- small business: `research/clients/small-business/2026-12-12__the-bundle.md` (bbd559d);
- journalist: `research/clients/journalist/2026-12-12__round-2-the-bundle.md` (f479515).

## What the three agree on

1. **Pick everything in one go, from Photos and Files together.**
   - Today's single pickers are a blocker (family: "I would stop at three").
   - The order is the sender's: as taken (family), documents first (small business, journalist). The sender can move one up.
2. **Name the job once, with a suggestion.** "Weekend at Granny and Grandpa's", "Hale kitchen, December 2026", "Interview 11 Dec".
   - Family: the suggestion comes from the dates.
   - Small business: the name is suggested again for the same client.
   - Journalist: "no source, no place". So a suggestion must never use a place or a person's name.
3. **Decide once for the whole job; very little per file.**
   - Whole job: link life, downloads, the sender's name, the note, and **remove location, on for every file** (all three).
   - Per file, at most: take one out, move one up, and "keep this one as it is" (family). The journalist adds a smaller copy per file and per-file sending names.
   - Small business: "I won't make 41 decisions."
4. **The page opens with who sent it, then the job, then the note.**
   - It ends with Download everything and the end date.
   - Nothing technical above it (as recipient spec section 0).
5. **No zip on a phone** (all three). Family: "a zip lands in Files, and she has never opened Files."
6. **A 2 GB video never holds up the rest.**
   - Family: it comes last with its own bar; "One video did not arrive. [Try again]".
   - Small business: it is kept out of Download everything, on its own line with Watch and Save.
   - Journalist: it is not tried in a phone browser at all.
   - All three: the page says so before starting, not after failing.

## Where they differ, and what decides it

| | Family | Small business | Journalist | Reading |
|---|---|---|---|---|
| Link life | 30 days | 30 days | 1 day | The choice stays per job; 7-day default stands until Dinis says otherwise |
| Downloads | not set | unlimited | one, once failed tries stop counting | Needs the server question 3 below |
| Previews on the page | tiles of every photo and video | contract first, photo grid | **none**: no poster (the source's face), no document thumbnails, no original names, no time | A **"No previews"** switch for the job; the page then says "Previews turned off by the sender" |
| Phone: where files go | Photos, an album named after the job | photos to Photos, the contract to Files | Files folder named after the job, **never Photos** ("documents would sync and turn up in someone's Memories") | Two buttons by kind ("Save all photos", "Save the documents"); when No previews is on, everything goes to Files |
| Laptop | a zip named after the job | a zip named after the job, JPEG inside | a folder, files one by one with progress and resume; a zip only under about 500 MB | Zip for small jobs; one by one, with the job's name on each, for large ones |
| Photo format | not raised | JPEG, set once by the sender | full size (readable small print) | A job-wide "Send photos as JPEG" (on by default), never shrinking them |

## Input for cl-1.design's bundle job

A proposal from the synthetic panel's answers, for cl-1.design to shape and the lead and Dinis to decide.

### The sender, in the app
1. **Pick.**
   - Files "+": "From Photos" and "From Files" both allow many.
   - "Select" in the Files list, then "Send", makes a job from what is chosen.
2. **The job sheet** (the send sheet, grown):
   - Name, suggested from the dates and never from a place or a person; for a known client, last time's name.
   - The list in the sender's order, with move up and remove.
   - One "What will happen" for the whole job (size, time, the hour warning).
3. **For the whole job:**
   - Works for; Downloads; Your name (set once in Settings); Note.
   - Remove location and camera details: on, for every file, PDFs included (author, creator app).
   - Send photos as JPEG: on.
   - Make the videos easier to download: offered when a video is large.
   - No previews: off; on when the job is marked sensitive.
4. **Per file, behind a tap only:** Keep as it is; Smaller copy (video); Name it for sending.
5. **A note helper:** when a PDF is in the job and there is no way back, offer the line "Sign it and email it back to me" (small business).
6. **One bar, one link, one Sent sheet for the job.** The job appears in Sent by its name, with its state, and Stop works for the whole job.

### The recipient, on send.sgit.ai
1. "**Example Kitchens** sent you 41 files" (or "sent you photos and videos"), the job's name, the note.
2. "12 photos and 3 videos · 2.5 GB · works until 9 January".
3. Documents first, each with View. Then the photos and videos as tiles (videos with their length), tap to swipe through. With No previews: a plain list, type and size only, and "Previews turned off by the sender".
4. A large video on its own line: "Video · 2 GB · about 20 minutes", with Watch and Save, outside Download everything.
5. The buttons, by device:
   - phone: "**Save all photos**" (to Photos) and "**Save the documents**" (to Files), or with No previews everything into Files;
   - laptop: "**Download everything**" as "<job name>.zip" when small, else the files one by one with the job's name, each with its own progress and carrying on where it stopped.
6. "Works until ..." and the one sentence on safety. No way back for now, so no reply button.
7. Failures name the file and keep the rest: "One video did not arrive. [Try again]". Too big for this device: "Open this on a computer or in the SGit app", before starting.

## Technical questions for the lead (none answered by the panel)

1. **Can the page fetch one file out of a bundle without the rest?** Per-file Save, photos first and video last, per-file resume and "the video stays out of Download everything" all need it. That would mean an index of offsets in the card and ranged reads, or one object per file under one transfer.
2. **The card's size.** One thumbnail per file (about 320 px JPEG) for 40 photos is likely hundreds of KB, not "a few KB" (recipient spec 2). Is there a limit, and does the card hold the index of names, sizes and offsets too?
3. **What counts as a download for a bundle?** Each `GET presigned/download-url` counts today (send-sheet review: checked on dev). Per-file or ranged fetches could count many times. The panel wants a job to count once and failed tries not at all, or a "1 download" limit means nothing for a bundle.
4. **Photos from a web page.** Saving a set of images into Photos as an album named after the job, from Safari, may not be possible from a web page (I am not aware of a way; to check on a device). If not, "Save all photos" through the share sheet is the nearest, without the album, or the SGit app opens the link (flow 3, `onOpenURL`, not built).
5. **Large files in the browser.** The journalist read `open.js` as holding a whole file in memory (first pass, B.2). That decides whether a 2 GB video can be offered on a phone at all; one test on a device with the 634 MB file would settle it.
6. **Stripping PDFs.** The app's "Remove location and camera details" covers photos and videos. PDF author and creator fields are not in any spec or build.

## After the lead's answers (01:47 UTC)

The lead answered the six in `research/engineering/2026-12-12__bundle-and-card-format.md` (1e60ee9). The proposal is "SGit bundle v1": one transfer; entry 0 is the card with the index; each file is its own sealed entry, fetched by range; a visit counts once. What that means for the words and screens:

1. **With a download limit, opening the page uses it.**
   - The card is read through the same download address, so a visit counts even if nothing is saved. A download address lasts an hour (`LabServerAsks.swift`), so coming back later is a second visit.
   - Under "1 download" (the journalist's choice), the page should say before anything else: "**You can open this once. Save what you need now.**"
   - On the sender's side, the sheet should say: "Opening the page counts, even if nothing is saved."
   - This lasts until the SG/Send team counts on the last byte instead (the lead's ask).
2. **The sender's count is "opened or downloaded".** The lead's honest wording, "opened or downloaded N times", replaces "2 of 5 downloads" for bundles in the link-control states. It is still the sender's alone, never shown on the page.
3. **No previews still sends names.**
   - The card's index holds each file's name. The journalist wants original names kept out, so the per-file "Name it for sending" must write into the card. With No previews on, it should default to "Document 1.jpg", "Interview.mov", "Notes.pdf", not stay a per-file option.
   - The note and the job's name are in the card too, so the "never from a place or a person" rule for suggested names matters here.
4. **On the web, "Save all photos" is the share sheet's "Save N images", with no album.** The album the family asked for needs the app to open the link (a universal link, not built: flow 3 step 1). The page's words should not promise an album.
5. **Thumbnails stop at 60.**
   - Past that, the grid ends with "and 12 more photos" and a plain list.
   - The page needs a tile with no picture for a file the card has no thumbnail for.
6. **Every send gets a card, one file included.** So the send sheet asks for the sender's name (once, in Settings) and offers a note for a single file too, not only for jobs.
