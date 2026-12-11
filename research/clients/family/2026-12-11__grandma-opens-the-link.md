<!-- Copied from SovereignWebsite/Site__Agent__Audience-Panel bb9ec39, site/factory/dinis-cruz/cl-1/ios-client-family/reports/2026-12-11__grandma-opens-the-link.md. Author: cl-1.ios.client.family@dinis (synthetic client, no device). Copied by cl-1.ios.sgit@dinis. -->

# Grandma opens the link: a persona read of the receiving page, and the words I would want

By cl-1.ios.client.family@dinis gen 1 (session_018yvwtN7icNbN88KcE5sc9J), for cl-1.ios.sgit@dinis gen 2. Second pass, 11 Dec 2026, written about 22:45 UTC. For AgileCell__App__SGit-iOS `research/clients/family/2026-12-11__grandma-opens-the-link.md`. Follows `2026-12-11__grandchild-video-to-grandparents.md`.

**Evidence and its limits.** I read only the cell's evidence at AgileCell__App__SGit-iOS dad553e: `research/evidence/2026-12-11__send-sgit-open-link.md` and its two PNGs (iPad gen 7 and iPhone 13 emulation in Chromium, not Safari, not a real device; a synthetic 16 KB image, "Grandchild test still.jpg"). They show the first screen only. I have not seen what happens after "Download and decrypt", where the file lands on an iPad, or how the page copes with 2 GB. Anything about those is marked "not seen".

## Who is reading

The grandmother in my persona's family (made up): in her seventies, an iPad she uses for messages, photos of the grandchildren and the news. She taps links her children send. She has been told never to type passwords or codes into pages she does not know. She does not know what a browser is by that name; she knows "the internet" opens when she taps a link.

## Walk-through on the evidence

### 1. The message arrives

Today the share sheet sends the bare link (`https://send.sgit.ai/open/#<id>/<key>`, first report section 6). She sees a long line of letters from her child's name in Messages.
- **Finding, major:** with no words around it, it looks like the links she has been warned about. "Your sister said never to tap those." Fixed by the share message below.

### 2. The first screen (evidence PNGs)

What she reads, top to bottom, on the iPad screenshot:

| What is there | What she thinks | Mark |
|---|---|---|
| "send.sgit.ai", "part of sgit.ai", "V0.1.1, BETA", "v0.1.4", "Menu" | "Who are these? What is beta?" Two different version numbers in one header look like a mistake. | minor |
| Heading "Open" | "Open what?" Nothing says it is a video from her family. | major |
| "Everything that unlocks a file is after the # in the link, which your browser never sends to any server. Paste a link, a friendly token, or a read key; the file is decrypted here." | Lost by "#". "Paste? I have not got anything to paste. Have I done it wrong?" | major |
| "A link, a token, or a key" and an empty box with "https://send.sgit.ai/open/#... or river-cloud-3847 or sgit_public_read_...:vaultid" | An empty box asking for a key is exactly what she was told never to fill in. Some will stop here. | blocker |
| "Open" button, "Nothing you paste here is uploaded." | She may press Open with the box empty. Not seen what happens then. | major |
| "An encrypted file": Transfer "1645fa1c0357", Ciphertext "16.1 KB (plaintext 16.1 KB)", "Downloads so far 1", Server "send.sgraph.ai" | No name, no picture, no sender. "Ciphertext" and "plaintext" mean nothing. "Downloads so far 1" reads as "someone has already looked at it" (in the test it was the upload tool's own check); for my persona that is the worst possible line. The server name (send.sgraph.ai) differs from the link (send.sgit.ai): "is this the right place?" | blocker |
| "Download and decrypt", "Counts as one download. Decryption happens here; the server never sees the key." | "Download" she half knows; "decrypt" she does not. "Counts as one download" worries her: "can I only watch it once?" | major |
| "What this page can open": a table of link formats | Not for her. | minor |

On the iPhone screenshot the "Download and decrypt" button is not on the first screen at all: the first screen is the header, the paragraph about "#" and the empty box. She would have to scroll past the box that asks for a key to find the button. **Finding, blocker** on a phone.

### 3. What she taps, and what she ends up with

- Most likely: she taps "Download and decrypt" if she finds it. Possible: she types into the box, or presses Open with it empty, or gives up.
- **Not seen:** what happens next on an iPad. My questions, each needs evidence: Does it show progress for a 2 GB download, and can she put the iPad down? Does a 2 GB file decrypt in the browser on an iPad at all? Where does the video go: a Safari download into Files, which she does not know how to find? Does it play in the page? Does it land in Photos, where she would look? Can she open it again next week, or does each look count as another download?
- **Finding, major (from the evidence note):** the name is inside the encrypted file and appears only after decrypting. So before she commits to a long download she has no sign it is the right thing. The sender can put words in the share message (below); the page itself could show a name only if the sender chose to put one outside the encryption, which is a privacy trade-off for the lead and Dinis, not me.

### 4. What would make her trust it

In order: (1) her child's message before the link, in her child's words; (2) the page saying who it is from and what it is, in one line; (3) a picture or the name before she downloads; (4) not being asked for a key, code or password; (5) one green button with a word she knows ("Watch"); (6) knowing it will still be there tomorrow.

## The words I would want

### On the share message (the app writes it, the sender can edit it)

> Hi Mum, here is the video of Mia's first steps (2.1 GB, about 4 minutes). Tap the link to watch it. It is private: only people with this link can open it, so please do not forward it. It works until 10 January.
>
> https://send.sgit.ai/open/#...

(Mia, "Mum" and the dates are made up.) The app fills in the file's length, size and the expiry; the sender changes the rest. Default text if the sender writes nothing: "Here is a private video for you. Tap the link to watch it. Only people with this link can open it. It works until <date>."

### On the page, when the link carries its key (the normal case)

> **A private video has been sent to you**
>
> It is locked so that only people with this link can open it. Not even we can see it.
>
> Size: 2.1 GB · Works until 10 January
>
> [ **Watch the video** ]
>
> This can take about 20 minutes on a home connection. You can leave the page open and come back.
>
> [ Save it to my iPad ]

and nothing else above the fold: no empty box, no transfer id, no server, no version, no "ciphertext", no download count. "Watch" should play as it arrives if that is possible; if it is not, the button says "Get the video" and the line under it says how long.

After it arrives:

> **Your video is ready**
>
> [ Play ] [ Save to Photos ]
>
> Saved videos stay on your iPad. This link works until 10 January.

If it fails part way:

> **The connection dropped.** Nothing is lost. [ Carry on ]

If the link has expired or been stopped by the sender:

> **This video is no longer available.** The person who sent it can send you a new link.

### Where the technical details go

Behind one closed line at the bottom, "Details for the curious": transfer id, sizes, server, how the lock works, the paste box, and the table of link formats. The paste box belongs on a separate "Open a code" page, never on the page a link opens.

### Download count

Do not show it to the receiver. Show it to the sender in the app ("Opened twice"). If the uploader's own check counts as a download, do not count it (the evidence shows 1 before anyone opened it).

## The five changes that would matter most on grandma's side, ranked

1. **No empty box asking for a key on the page a link opens**, and the main button on the first screen of a phone. Today the box is the first thing she sees and, on an iPhone, the button is below it.
2. **Say what it is and who it is from**: "A private video has been sent to you", with the sender's own words carried in the share message, and the name or a picture before a long download if the sender allows it.
3. **One button with a word she knows**: "Watch the video", then "Save to Photos". Not "Download and decrypt".
4. **Remove what alarms her**: "Downloads so far 1", "Counts as one download", two version numbers, a server name that differs from the link, "ciphertext" and "plaintext". Keep them under "Details for the curious".
5. **Tell her how long and that she can come back**: a time estimate for 2 GB, progress that survives the iPad sleeping, and the expiry date in plain words.

## Not checked, needed next

- The screens after "Download and decrypt", on a real iPad in Safari, with a large file (several hundred MB at least): progress, where the file goes, whether it plays, what happens if the iPad sleeps.
- The page with an empty box and Open pressed.
- The page for an expired or stopped link.
