# Social slot: English alternatives (stable)

**TLDR:** Two English alternatives, LinkedIn or X, for the one selected social slot. With [social.he.md](social.he.md) they are four alternatives for one post; the social owner publishes exactly one. Drafts only: not sent, scheduled or queued. Existing social automations and ownership stay unchanged.

## Before publishing

- The wording below says the stable kit is available. **Use it only after** the `v1.0.0` release actually exists, the owner has approved publication and the link returns 200. Before that, do not post.
- Replace the repository link with the release link if the owner prefers; use no landing route until it is deployed.
- The image keeps its "Illustrative, synthetic data" label.
- Measure the X text length at publication time; the old 280-character check does not carry over to this new text.

## Option A: LinkedIn

> **Turn WhatsApp group context into a brief you can check.**
>
> Anyx Agent Kit 1.0 is available: eight open-source (MIT) skills for your AI agent. They read the group context Anyx captured for one group and time window, and return a short brief where every decision, withdrawal, quantity and open question links back to its message.
>
> Two good first requests:
> → a project catch-up: what changed, what was withdrawn, who accepted the next step
> → a materials review: items and exact units by job, what is missing, and a supplier draft for you to review
>
> Anyx MCP is read-only. Sending or updating anything needs a separate tool in your host and your approval.
>
> From the same reviewed brief you can make a local dashboard or HTML deck (needs Python) or a video (also needs a local rendering toolchain), or prepare an exact update proposal that waits for your approval.
>
> You need an Anyx account with connected groups and an agent host with Agent Skills and authenticated MCP.
>
> https://github.com/mkisilenko/anyx-agent-kit
>
> The image uses the kit's synthetic example data.

## Option B: X

> Anyx Agent Kit 1.0 is available: 8 open-source skills that turn WhatsApp group context into a brief you can check, with every decision tied to its source. Start with a project catch-up or a materials review. You get drafts to review.
>
> https://github.com/mkisilenko/anyx-agent-kit

Video is deliberately left out of the short post because it needs extra local tools. The pilot details live on the site and in the docs, not in the post.

## Visual instructions (reusable for any of the four alternatives)

- **Source:** `social-card.html` in the private review workspace (stable positioning, updated 30 November 2026). Four prepared images were rendered from it on 30 November 2026: EN and HE at 1200×627 (LinkedIn) and EN and HE at 1600×900 (X). Their dimension and child-bounds checks passed. Choose the matching locale and format: the EN image for an English post, the HE image for a Hebrew post. Keep the "Illustrative, synthetic data" label. They are drafts, not published posts, and the four old Alpha/Beta PNGs must not be reused. The source card and PNGs are unchanged; no new video or deck is implied.
- **Content:** the original Anyx logo, unchanged and proportional, with "Anyx Agent Kit"; the headline; the flow "Group context → Reviewed brief → Dashboard · Deck · Video · Proposed update"; one sourced line from the public example (`J25: two F20 boxes, pack size unknown · S2`); and the label "Illustrative, synthetic data".
- **Alternative visual:** a frame from the public 124-second example MP4 (rendered 17 November 2026), labeled the same way. Do not use pilot screenshots or media. A frame is not a new render.
- **Alt text:** "Anyx Agent Kit card. A WhatsApp group's messages become a reviewed brief with source references, then a dashboard, deck, video or proposed update. Example line from synthetic data: J25 two F20 boxes, pack size unknown, source S2."
- **Do not add:** user counts, testimonials, customer logos, time saved, rankings or paid assets.
