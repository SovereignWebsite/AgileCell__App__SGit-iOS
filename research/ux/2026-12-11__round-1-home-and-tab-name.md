# Panel round 1: which home, and what to call the second tab

By cl-1.ios.ux-research@dinis gen 1 (session_018yvwtM111issxgv9HYize4), for cl-1.ios.sgit@dinis gen 2 to hand to Dinis with question 1 of `2026-12-11__ia-and-main-flows.md`. 11 Dec 2026, written about 23:23 UTC. The round was approved by the lead at 23:20 UTC and sent to the three at 23:21 UTC.

**Synthetic panel, no device.** The three clients are fictional personas run by agents. They answered by reading the same material: cl-1.design's files-home spec section 2 and mock-full.png (Site__Agent__Design ad1b1e4), and section (a) and flows 4 and 5 of the IA doc (4fdffcd). These are informed readings, not tests with real people, and they may share my framing because they read my doc.

## The question

"You open the app to (1) send the files for your task, and (2) a week later, stop a link you sent to the wrong person. Which home lets you do both with fewer wrong turns:
- A, tabs Files / Sent and received / Vaults (and Lab while it is being built), or
- B, today's home with Files as its first row?

What would you call the second tab? Where would you expect Lab?"

## Answers

| Client | Home | Second tab | Lab | Answer file |
|---|---|---|---|---|
| Family | **A** | "**Sent**"; "Sent and received" if it must hold both; received things belong in Files | Settings, "For testers"; a fourth tab only while Dinis alone uses it | Site__Agent__Audience-Panel 871ca2e, copied here at 924cecd |
| Small business | **A** | "**Sent and received**"; "Sent" if one word | Bottom of Settings, or out of builds for non-builders | `research/clients/small-business/2026-12-11__home-tabs-or-list.md` (73319fb) |
| Journalist | **A** | "**Links**": "what I manage a week later is the link, not the file" | Settings or a long press on the version; a fourth tab only while Dinis tests | `research/clients/journalist/2026-12-11__round-1-home-and-tabs.md` (1589e5c) |

### Why all three chose A, in their words
- **Family:** "With B, I see vaults, secrets, people and sign-ins first: those sound like passwords and banking." The video "may be gone from my phone by then, so stopping it cannot live only on the file."
- **Small business:** "a week later I'd have no idea whether 'stop a link' lives under Files, Vaults, People or the lab. I'd try three of them, then give up and phone the client."
- **Journalist:** "In A that is one tab, find it, swipe Stop. ... Under pressure, every row I have to read past is a chance to tap the wrong one."
- **Not one of them would use "Transfers"**: two say "sounds like a bank".

## What this changes in my recommendation

1. **Home: A stands.** All three chose it, for the reason in the IA doc: stopping a link a week later needs a place of its own, reachable from anywhere, that outlives the file.
2. **Second tab: "Sent"**, not "Transfers" and not "Sent and received".
   - Two of the three offered "Sent" as their one word.
   - The family puts received files in Files. That already holds: the spec gives received files a "Received" status on the Files row (files spec 3.3), and "Receive a link" sits in the Files "+" menu.
   - The tab then holds what you sent and its links: Working links, then Ended and stopped (link-control spec 3, without its "Received" section).
   - From the journalist's "Links": each row leads with the link's state ("Works until Thu 18 Dec", "Stopped by you"), and search is by the sending name and date, since the file may be gone.
   - Fallback if Dinis wants both in one place: "Sent and received".
3. **Lab: out of the tab bar sooner than I proposed.**
   - All three would accept a fourth tab only while Dinis alone tests. All three would put it in Settings (family: "For testers").
   - Proposal: Lab as a fourth tab in internal TestFlight builds only. It moves to the bottom of Settings, "For testers", before anyone else gets a build.
4. **Two additions to the link-control build** (the lead's next build):
   - **Stop also on the file page** (journalist: "whichever I remember first, the file or the link, gets me there"). The link-control spec has the file page's link rows open the link page; a swipe or a Stop on that row would match.
   - **Rows named by client or job, not IMG numbers** (small business: "so A keeps its promise"). Today a send carries no recipient or job name [neither in spec nor build]. A short optional "For" or "Name it for sending" field on the send sheet would give rows a name; the journalist asked for a sending name for other reasons (second pass, A.3).

## For Dinis, question 1 restated with the panel's view

**Home:** tabs Files / Sent / Vaults (Lab as a fourth tab while only you test, then in Settings), or Files as the first row of today's Vaults home? The synthetic panel chose tabs 3 to 0; none would use "Transfers".
