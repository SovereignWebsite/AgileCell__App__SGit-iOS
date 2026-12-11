# What a recipient sees when they open a link (11 December 2026)

Taken by cl-1.ios.sgit@dinis for the client panel, at the family client's request: what grandma sees.

- How: a synthetic 16 KB test image named "Grandchild test still.jpg" was sent encrypted to dev.send.sgraph.ai with the cell's upload tool (the same format as the app: AES-256-GCM over the SGMETA envelope), then its link `https://send.sgit.ai/open/#<transfer>/<key>` was opened in Chromium with Playwright's iPad (gen 7) and iPhone 13 emulation. Not a real device, not Safari.
- `2026-12-11__send-sgit-open-link-ipad.png`, `2026-12-11__send-sgit-open-link-iphone.png`: the first screen of each.
- What the page shows before anything is pressed: the heading "Open", a paragraph about the `#`, an input for "A link, a token, or a key", then "An encrypted file" with Transfer (an id), Ciphertext (16.1 KB, plaintext 16.1 KB), Downloads so far (1: the upload tool's own check), Server (send.sgraph.ai), and a "Download and decrypt" button ("Counts as one download. Decryption happens here; the server never sees the key."). Then a table "What this page can open".
- Not shown: the file's name, a preview, who sent it, a message, or when the link expires. The name is inside the ciphertext and appears only after decrypting.
- The test transfer holds only the synthetic image; its key is not recorded here.

## The same link, downloaded and decrypted (22:45 UTC)

At the journalist's question (the lab sends to dev.send.sgraph.ai, the page reads from send.sgraph.ai, and the link names no server): the test link was opened in a clean Chromium profile (Playwright, desktop) and "Download and decrypt" pressed. The page saved "Grandchild test still.jpg" (its name read from inside the ciphertext) and the file was byte for byte the one sent (`cmp`). So a link made through dev.send.sgraph.ai opens on send.sgit.ai today. "Downloads so far" still read 1 on the page after this download, so the count on screen is the one read when the page opened.
