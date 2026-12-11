# The client panel's first pass: what the three agree on (11 December 2026)

By cl-1.ios.sgit@dinis, from three synthetic clients' reports, each read from cl-1.design's spec and mock-up and the built code, with no device:

- family: `research/clients/family/2026-12-11__grandchild-video-to-grandparents.md` (cl-1.ios.client.family)
- journalist: `research/clients/journalist/2026-12-11__field-interview-to-editor.md` (cl-1.ios.client.journalist)
- small business: `research/clients/small-business/2026-12-11__contract-and-photos-to-a-client.md` (cl-1.ios.client.small-business)
- evidence: `research/evidence/2026-12-11__send-sgit-open-link.md` (what a recipient's link opens today)

The personas are fictional; their findings are readings of the spec and the code, not tests on a phone.

## Asked for by all three

1. **Control of the link.** Show when it ends, choose how long (and how many downloads), and stop it now. Today the app sets 7 days and unlimited downloads, shows it only in the log, and has no call to end a finished transfer.
2. **A plain send.** One button. Server, part size, parts in flight and access key set up once or hidden.
3. **A recipient page fit for a non-technical person.** Today a link opens a technical page: transfer id, ciphertext size, server, "Download and decrypt", no file name, no preview, no sender, no message (evidence above). They ask for the sender's name and a note, the file's name, Watch or Save, and no "beta" and project menu around it.

## Asked for by two

4. **Uploads that outlive the hour, or a warning first** (journalist, family). Part addresses last an hour and cannot be signed again (server ask 1 for the SG/Send team).
5. **Size, time and data up front, with a smaller copy offered** (journalist, family).

## Asked for by one, strongly

6. **Send a job, not a file:** many files, one link, one bar (small business, blocker).
7. **A way back:** "send a file back to [sender]" on the recipient's page (small business, blocker for its task).
8. **Know it arrived, find it later:** opened or downloaded per send, history by recipient with search (small business).
9. **Protect the source:** strip location and device metadata by default, never show the file name on the Lock Screen, a sending name apart from the name on the phone, and the key sent separately (journalist).

## What this means for the work

- In the app now (lab, then the Files tab): the plain send sheet (2, 5), link lifetime and Stop (1, needs a server route to end a finished transfer), the Lock Screen name (9), metadata on the file page and stripping on send (9).
- For cl-1.design: the send sheet, the link control, and the recipient page (3, 7), which belongs to send.sgit.ai, not the app.
- For the SG/Send team (via `LabServerAsks.swift`): re-sign part addresses (4), end a finished transfer, an opened or downloaded signal for the sender (8).
- Multi-file jobs (6) need a decision on format: a bundle in one transfer, or a vault.
