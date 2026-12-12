# Decisions: the home, jobs of many files, the recipient's card (12 December 2026)

Dinis, in cl-1.ios.sgit@dinis's session, answering the three questions from the UX researcher (research/ux/2026-12-11__ia-and-main-flows.md, section c, and the round-1 file), verbatim: "Tabs, bundle for now, and yes to the card".

1. **Home: tabs.** Files, Sent, Vaults; Lab as a fourth tab while only Dinis tests, then at the bottom of Settings ("For testers") before anyone else gets a build (round 1: synthetic panel 3 to 0 for tabs; "Sent" from two of three).
2. **A job of many files: a bundle, for now.** One transfer, one link. A vault with a read link is not ruled out for later (a way back and history, at the cost of a vault key the holder can change things with).
3. **The recipient's card: yes.** A small card, encrypted with the file's key, holding the file's name, a poster frame, the sender's chosen name and a note, so the page can say who sent what before downloading (cl-1.design's recipient-page spec, section 2). The app writes it; send.sgit.ai and the SG/Send server need to read and store it: an ask for that team.

Also on 12 December: Dinis asked that this cell's work build only the SGit app, not VoiceDebrief. Done in VoiceDebrief__App__iOS work/sgit-app-lab-9 56d27c6 (ios.yml skips Apps/SGit/**).
