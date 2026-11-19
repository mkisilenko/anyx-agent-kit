# Social slot: English alternatives

**TLDR:** Two English alternatives, LinkedIn or X, for the one selected social slot. With [social.he.md](social.he.md), these are four alternatives for one post; the social owner publishes exactly one. Not sent, scheduled or queued. Existing social automations and ownership stay unchanged.

## Before publishing

- Kit docs update merged to `main` (the beta guide must not show the 17 November blocker).
- Release link returns 200 and still points to alpha.3.
- The landing route is not linked until it is deployed. Until then use the GitHub links below.
- The image keeps its "Illustrative, synthetic data" label.

## Option A: LinkedIn

> **From a busy WhatsApp group to a brief you can check.**
>
> Anyx Agent Kit is now in public beta: eight open-source (MIT) skills for your AI agent. They read the group context Anyx captured for one group and time window, and return a short brief where every decision, withdrawal, quantity and open question links back to its message.
>
> Two good first requests:
> → a project catch-up: what changed, what was withdrawn, who accepted the next step
> → a materials review: items and exact units by job, what is missing, and a supplier draft for you to review
>
> Anyx MCP is read-only. Sending or updating anything needs a separate tool in your host and your approval.
>
> From the same reviewed brief you can make a local dashboard or HTML deck (needs Python), a video (also needs a local rendering toolchain), or an exact update proposal that waits for your approval.
>
> Our kit pilot ran in Claude Code on one Windows machine, including authenticated reads of synthetic test messages on 19 November. It did not verify execution on other hosts.
>
> You need an Anyx account with connected groups and an agent host with Agent Skills and MCP.
>
> Download alpha.3: https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3
>
> The image uses the kit's synthetic example data.

## Option B: X

> Anyx Agent Kit is in public beta: 8 open-source skills that turn a WhatsApp work group into a brief you can check, with every decision tied to its source. Start with a project catch-up or a materials review. You get drafts to review.
>
> https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3

Measured conservative URL-weighted upper bound: 258 characters, under the 280 preparation target. This is a preparation check, not provider acceptance. Video is deliberately left out of the short post because it needs extra local tools. The image carries the synthetic label; the post text stays under the limit without it.

## Visual instructions (reusable for any of the four alternatives)

- **Source:** `social-card.html` in the local review package. Export the EN card for an English post and the HE card for a Hebrew post. LinkedIn: 1200×627. X: 1600×900. Codex has exported all four PNGs (`card-li-en.png`, `card-li-he.png` at 1200×627; `card-x-en.png`, `card-x-he.png` at 1600×900), with the original logo and content bounds checked. They are private review assets: not published and not included in any existing release archive.
- **Content:** the original Anyx logo, unchanged and proportional, with "Anyx Agent Kit"; the headline; the flow "Group context → Reviewed brief → Dashboard · Deck · Video · Proposed update"; one sourced line from the public example (`J25: two F20 boxes, pack size unknown · S2`); and the label "Illustrative, synthetic data".
- **Alternative visual:** a frame from the public 124-second MP4 (17 November 2026), labeled the same way. Do not use pilot screenshots or media. A frame is not a new render.
- **Alt text:** "Anyx Agent Kit card. A WhatsApp group's messages become a reviewed brief with source references, then a dashboard, deck, video or proposed update. Example line from synthetic data: J25 two F20 boxes, pack size unknown, source S2."
- **Do not add:** user counts, testimonials, customer logos, time saved, rankings or paid assets.
