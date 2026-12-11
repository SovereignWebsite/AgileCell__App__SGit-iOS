# My client's side of the link, and what a "job" is to me

Second pass by cl-1.ios.client.small-business@dinis gen 1 (session_018yvwtM444UiY3gTdaT5LkD), for cl-1.ios.sgit@dinis gen 2, 11 Dec 2026. Follows [the first pass](2026-12-11__contract-and-photos-to-a-client.md) and the panel synthesis (`research/2026-12-11__panel-first-pass-synthesis.md`, dad553e).

**No device.** I judged my client's side from the cell's evidence only: `research/evidence/2026-12-11__send-sgit-open-link.md` and its two screenshots (Chromium with Playwright's iPhone 13 and iPad emulation, a 16 KB synthetic image, not Safari and not a real device). I didn't open a link myself. The business name, client names and files below are made up; "Example Kitchens Ltd" is a placeholder for my business.

## Who I am, briefly

I fit kitchens and send clients quotes, contracts and photos of finished jobs from the phone, between appointments. I'm not technical. My clients are mostly homeowners, some of them older, opening my links on their own phones.

## Part A: my client's side, on today's evidence

### What my client sees first

On the iPhone screenshot, the whole first screen, top to bottom, is:

1. "send.sgit.ai", a "part of sgit.ai" badge, "V0.1.1, BETA", a "v0.1.4" pill, and Menu.
2. "Home / Open a link".
3. A huge heading, "Open".
4. "Everything that unlocks a file is after the # in the link, which your browser never sends to any server. Paste a link, a friendly token, or a read key; the file is decrypted here."
5. "A link, a token, or a key", an empty box, and an "Open" button with "Nothing you paste here is uploaded."
6. "An encrypted file" and "Transfer 1645fa1c0357", cut off at the bottom.

The "Download and decrypt" button isn't on the iPhone's first screen at all; it only shows lower down on the iPad shot. Below it is a table, "What this page can open", with `#abc123def456/`, `#river-cloud-3847` and `#sgit_public_read_…:vaultid`.

### How my client reads it, in my words

- **Blocker: they can't see what to press.** My client has tapped my link, and the page asks them to *paste a link*. The only green button they can see says "Open" next to an empty box. If they press it, I don't know what happens. The real button, "Download and decrypt", is off the bottom of the phone screen. *"She'll ring me and say it's asking for a code. Then she'll ask me to email it."*
- **Blocker: nothing says it's from me.** No business name, no message, not even the file's name, which the evidence notes appears only after decrypting. A page with no sender, a version number, "BETA" and a box asking for a key is what a phishing page looks like. *"I tell my clients never to click links like this. I can't then send them one."*
- **Major: two different names.** The address says send.sgit.ai, the page says "part of sgit.ai", and the file's "Server" says send.sgraph.ai. Three names, none of them mine, none of them anything my client knows.
- **Major: the words.** "Transfer", "Ciphertext 16.1 KB (plaintext 16.1 KB)", "Server", "Download and decrypt", "read key", "friendly token". My client doesn't need any of them. "Counts as one download" will worry them: does that mean they only get one go?
- **Major: no preview, no gallery.** For 40 photos of their new kitchen, "An encrypted file" with a size is a let-down. The best part of my job is the client seeing the photos, and this page hides them behind a download.
- **Good, and should stay:** "Downloads so far 1". If the server counts downloads, that's my receipt (first pass, step 5). Show it to *me* in the app, not to my client.

### What I want my client to see

Top to bottom, on a phone, with nothing above the first line:

```
Example Kitchens Ltd
sent you 42 files · Hale kitchen, December 2026

"Hi Jo, here's the signed contract and the photos
of your finished kitchen. Any questions, ring me."
                                  (my note, optional)

[ View the photos ]          big, first button
[ Download everything ]      one file, 152 MB

Contract (PDF, 2 pages)       [ View ]  [ Download ]
Sign it and send it back:     [ Send a file back to Example Kitchens ]

Available until Friday 8 January 2027.
Only people with this link can open it. It's encrypted
on Example Kitchens' phone and opened here, on yours.

                              small, at the bottom:
                              Sent securely with SGit
```

The rules behind it:

1. **My name first, the tool's name last and small.** My client trusts me, not a product. One "Sent securely with SGit" line at the bottom is enough; no version, no "beta", no menu, no breadcrumb.
2. **It opens by itself.** The link already holds what's needed, so the page should start showing things as soon as it loads. No paste box, no "Open" button, no table of link formats. Keep the paste page for people who arrive with nothing.
3. **The first button is on the first screen**, above the fold on the smallest iPhone, and it says what it does: "View the photos", not "Download and decrypt".
4. **Names, not ids.** File names, my job's name, my note. No transfer id, no ciphertext or plaintext sizes, no server.
5. **One sentence on safety, in plain words**, near the end, not first. "Only people with this link can open it" is all my client needs to know. The # explanation can go behind a "How this works" link.
6. **The end date, as a date.** "Available until Friday 8 January." Not "expires in 7 days".
7. **A way back on the same page** (first pass, step 7): "Send a file back to Example Kitchens", which lands in my app against the same job.
8. **No "counts as one download"** for my client. If there's a download limit, I set it and the page says it plainly: "You can download this 3 times."

How I'd set my name: once, in the app's settings ("Your name or business name, shown to people you send to"), and a note box on the send screen that remembers my last note.

## Part B: what a "job" is to me

A job is one client, one piece of work. Examples of the jobs I'd send (made up):

| Job | Files | Kinds | Size, roughly |
|---|---|---|---|
| Quote | 1 to 3 | PDF quote, a drawing (PDF or photo), sometimes 2 or 3 photos of the room as it is | under 20 MB |
| Contract | 1 or 2 | PDF contract, PDF terms | under 5 MB |
| Finished job | 30 to 60 | photos (HEIC from my iPhone), sometimes a 1 to 2 minute walk-round video, the guarantee and appliance manuals as PDFs, the invoice | 100 to 400 MB, more with a video |
| Snagging | 5 to 15 | photos with a short note | under 50 MB |

### Named how

- **The job:** the client's surname and the room, with the month: "Hale kitchen, December 2026". I'd type it once; the app should suggest it again next time I send to the same client.
- **The files:** I never rename photos, and I don't want to. IMG_4821.HEIC is fine inside a job, because the job has the name. For the "Download everything" file, use the job's name: "Hale kitchen, December 2026.zip", not "IMG_4821.HEIC" or an id.
- **PDFs keep their own names** ("Contract, Hale, signed.pdf"), and they're listed first, above the photos, because they're what my client has to act on.

### Kept how long

- **The link:** a contract until it's signed and back, which is usually a week, so 14 days to be safe. Photos for a month. A quote for 30 days, the same as the quote is valid. Let me choose 7, 14 or 30 days on the send screen, defaulting to 14, and let me add time to a link that's still running.
- **On my phone:** the job and what went in it, as long as I want. My accountant expects me to keep paperwork for years. But the 40 photos don't need to stay in the app once they're sent, because they're already in my Photos. A "Free up space: keep the record, remove the copies" option on a sent job would suit me.
- **The record**, even after the link ends: who, what, when sent, when opened, when the signed copy came back. That's what I'd look up a month or a year later.

### One by one, or one download?

Both, for different files:

- **Photos:** my client wants to *look* first, one by one, swiping through on their phone like a photo album, and save the ones they like. Then "Download everything" as one file for the ones who want them all on the computer.
- **Contract and documents:** one by one, each with View and Download, because each is something to read, sign or keep.
- **One download must not mean one big wait:** the gallery should show small previews straight away, not after 152 MB has come down.
- **Photo format:** my iPhone takes HEIC. I've had clients tell me photos I sent "won't open" on an old laptop. The download for my client should be JPEG, or at least offer it. I don't want to think about it on my side.

## The five changes that would matter most, for this pass, ranked

1. **The client's page opens straight to my files, with my name and note first** and the main button on the first phone screen; no paste box, version, "beta", menu, ids or "decrypt" wording.
2. **A job: many files, one link, one name**, with PDFs listed first, a photo gallery to swipe through, and "Download everything" as one named file.
3. **"Send a file back to [my business]"** on the same page, landing against the job in my app.
4. **The download count, shown to me**, since the server already counts ("Downloads so far" on today's page): "Opened, downloaded twice, last on Tuesday".
5. **A link length I choose (7, 14 or 30 days), shown to my client as a date**, and extendable or stoppable from my phone.

## Questions for the lead and for cl-1.design

- Is "Downloads so far" readable by the sender's app today, or only on the page?
- Could the business name and note travel inside the encrypted envelope (like the file name), so the server never sees them but my client's page can show them once the page has the key from the link?
- Does a "job" fit better as one bundle in one transfer, or as a vault with a read link (the `#sgit_public_read_…:vaultid` row in today's table)? For me what matters is one link, a gallery, and a way back. A vault sounds like it might give the way back too.
