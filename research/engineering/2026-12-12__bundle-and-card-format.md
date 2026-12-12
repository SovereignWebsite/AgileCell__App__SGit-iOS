# The bundle and the card: a format proposal, and answers to round 2's technical questions (12 December 2026)

By cl-1.ios.sgit@dinis, for cl-1.ios.ux-research's six questions (research/ux/2026-12-12__round-2-the-bundle.md) and Dinis's decisions of 12 December ("tabs, bundle for now, and yes to the card": decisions/2026-12-12__home-jobs-card.md). A proposal: nothing here is built. What the server does today was checked on dev.send.sgraph.ai on 11 and 12 December with throwaway transfers; what a phone's browser does is not checked.

## The idea: a transfer holds entries, each sealed on its own, and the card is the first entry

Today a transfer is one AES-256-GCM message over the SGMETA envelope (name, then the file). One message means one tag at the end: no part of it can be trusted until all of it has arrived.

Proposed, "SGit bundle v1", still one transfer and one link, with the same 32-byte key in the `#`:

1. A short clear header: magic `SGBUNDLE`, version, and the length of entry 0.
2. **Entry 0, the card**: its own AES-GCM message (its own nonce), holding JSON: the sender's chosen name, the note, the job's name, whether previews are allowed, and the index: for each file its name, type, size, SHA-256, offset and length in the transfer, length in seconds for video and sound, and (unless previews are off) a small JPEG thumbnail.
3. **Entries 1..n, the files**: each its own AES-GCM message, in the order the sender chose (the family and the small business: documents and photos first, a large video last).

Keys: one key per entry derived from the link's key with HKDF-SHA256 (info `sgit-bundle-v1/entry/<n>`), so no two entries share a key and nonce.

A single file is a bundle of one: the same format, so a recipient page has one path, and the card (name, poster, sender, note) comes with every send.

## Answers to the six questions

1. **One file without the rest: yes, with this format and no server change.** The page asks once for a download address (`GET /api/presigned/download-url/{id}`), reads the header and the card with a ranged GET (the server already answers ranges with 206), shows the page, then fetches each chosen entry with its own range, checks its tag and its SHA-256, and saves it. The 2 GB video is fetched only if asked for. A failed entry is fetched again on its own.
2. **The card's size.** At 240 px, a JPEG thumbnail is about 10 to 20 KB: 40 photos is about 0.5 to 0.8 MB, read before anything else. Proposed limits: thumbnails only for the first 60 files, the card under 2 MB; with "No previews" (the journalist) the card is a few KB of names and sizes. The card holds the index: names, sizes, offsets, lengths and hashes.
3. **What counts as a download.** The server counts each request for a download address, not each byte range (checked: the count went from 2 to 3 for one request). With this format a visit asks once and fetches every entry by range from that address, so a visit counts once, however many files are saved. The catch: the card is read through the same address, so opening the page counts even if nothing is saved. Two ways out, both asks for the SG/Send team: count only when the last byte of the transfer is served, or let the page read the first bytes (header and card) without counting. Until then, the app's words stay honest: "opened" when only the page was seen cannot be told apart from "downloaded", so the sender sees "opened or downloaded N times".
4. **Photos from a web page.** A web page cannot make an album in Photos. Safari's share sheet with several files (`navigator.share({ files })`) offers "Save N images", without an album: the nearest on the web. The SGit app can do the album (PhotoKit) when it opens the link itself (receiving, POC 10, already saves to Photos; opening send.sgit.ai links in the app needs a universal link, not built).
5. **Large files in the browser.** Per-entry sealing makes streaming possible: an entry can be decrypted as it arrives, but a 2 GB entry is still one GCM message whose tag is checked at the end, so the page must hold or write the whole entry before it can say it is good. Proposal: split a large file into 64 MiB sub-entries inside the bundle (the index lists them; the page joins them), so a phone writes and checks 64 MiB at a time. Whether today's page holds a 634 MB file in a phone's memory is to be tested on a device.
6. **PDFs.** Not in any spec or build. PDFKit can clear a PDF's author, creator, producer, title, subject and keywords (`documentAttributes`) and write it again; that joins "Remove location and camera details" as "Remove personal details" for documents. To build with the bundle.

## For the SG/Send team (added to the app's "For the SG/Send team" page when built)

- Read and show bundle v1 on send.sgit.ai: header, card, entries by range (the page, not the server, changes; the server already serves ranges).
- Count a download when the last byte of a transfer is served, not on each download-address request; or a way to read the first N bytes without counting.
- Already asked: sign part addresses again (uploads over an hour), extend a link's life.

## Not decided here

The exact field names, the thumbnail size and the sub-entry size are first guesses for cl-1.design and the SG/Send team to shape. Compatibility: links made before bundle v1 stay single SGMETA messages; the page tells them apart by the first bytes (the bundle header is in clear: `SGBUNDLE` at the start, read before any decryption).
