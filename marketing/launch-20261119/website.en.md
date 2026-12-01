# Agent Kit landing section: English draft

**TLDR:** Final English copy for the proposed `/en/agent-kit` page, in page order. The route is proposed, not registered or deployed. The local design preview in the review workspace renders this exact copy. Each claim maps to [claims.json](claims.json).

## Route metadata (proposed)

| Field | Value |
| --- | --- |
| Path | `/en/agent-kit` (proposed; owner confirms in `site-routes.json`) |
| Counterpart | `/he/agent-kit` |
| Title | `Anyx Agent Kit: from WhatsApp group to reviewed brief \| Anyx` |
| Description | `Eight open-source agent skills that turn authorized WhatsApp group context into a sourced brief, then a dashboard, deck, video or proposed update. Public beta, MIT.` |
| Canonical | Self, absolute on the site origin, after deployment |
| hreflang | `en` ↔ `he`, plus `x-default` → `/en/agent-kit` |
| Indexing | `noindex` until the route is deployed and its links pass; then the owner decides |

## 1. Hero

- Eyebrow: `Anyx Agent Kit · Public beta`
- H1: **From a busy WhatsApp group to a brief you can check**
- Lead: Eight MIT-licensed skills for your AI agent. They read the group context Anyx captured, tie every decision to the message it came from, and turn the brief you reviewed into a dashboard, a deck, a video or a proposed update. The two starter workflows return drafts for you to review. Anyx MCP is read-only; sending or updating anything needs a separate tool in your host and your approval for that action.
- Primary CTA: **Download alpha.3 on GitHub** → `https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3`
- Secondary CTA: **Read the beta guide** → `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md`
- Note under CTAs: Needs an Anyx account with connected groups and an AI host that supports Agent Skills and authenticated MCP. This kit pilot ran in Claude Code on one Windows machine; it has not verified execution on other hosts.

## 2. How it works (`#how-it-works`)

H2: **One reviewed brief, then the output you need**

1. **Group context.** Your agent reads the messages Anyx captured for one group and one time window. It says what it could not read.
2. **Reviewed brief.** Decisions, withdrawals, quantities, owners and open questions, each linked to its source message. It is a draft for you to check before you use it.
3. **Output.** From the same brief: a local dashboard, an HTML deck, a rendered video, or an exact change proposal for your workspace that waits for your approval.

## 3. First uses (`#first-uses`)

H2: **Start with one of two read-only requests**

Lead: Replace `GROUP_NAME` and `TIMEZONE`. Results depend on the history available to your Anyx account.

**Project catch-up** (`anyx-team-catchup`): What changed, which decisions were confirmed or withdrawn, who accepted a next step, and what is still open.

```text
Use anyx-team-catchup for GROUP_NAME for the last seven days,
timezone TIMEZONE. Check Anyx status and select the matching returned group.
Read the available pages and recover referenced text when the imported tools allow it.
Give me a short update: what changed, confirmed or withdrawn decisions,
accepted next steps, and open questions, with sources.
Keep agent suggestions and reported work separate from human commitments
and independently verified execution. Do not send messages or update other systems.
```

**Materials review** (`anyx-materials-review`): Requested items, corrections and exact units by job, what is missing, and a supplier-inquiry draft for you to review.

```text
Use anyx-materials-review for GROUP_NAME for the last seven days,
timezone TIMEZONE. Check Anyx status and select the matching returned group.
Find actual material requests, corrections, cancellations and exact units.
Show the latest supported quantities, missing details and sources.
Prepare a supplier inquiry draft only if the information supports it.
Do not invent a request when none appears, and do not send the draft.
```

Copy button labels: `Copy prompt` / success `Copied. Paste it into your agent.` / failure `Could not copy. Select the text and copy it manually.`

## 4. Example (`#example`)

H2: **Check a brief against its sources**

Label (always visible): **Illustrative example.** Synthetic data from the kit's public example brief, 17 November 2026, 09:00–11:00 Asia/Jerusalem. Coverage: partial. Not a live product screen.

Tabs: `1. Sources` · `2. Reviewed brief` · `3. Outputs`

**Sources** (from `examples/rendered/video/brief.json`, in time order):

| Time | ID | System | Label |
| --- | --- | --- | --- |
| 09:05 | S5 | Anyx | Synthetic J22 request for three F20 pieces |
| 09:20 | S6 | Anyx | Synthetic increased-budget proposal |
| 10:00 | S1 | Anyx | Synthetic project hold message |
| 10:00 | S4 | Anyx | Synthetic J21 correction to four F20 pieces |
| 10:10 | S2 | Anyx | Synthetic J25 request for two F20 boxes, pack size unknown |
| 10:10 | S7 | Anyx | Synthetic revised-scope owner remains unassigned |
| 10:30 | S3 | GitHub | Synthetic draft PR, not an actual repository change |

Note: J42 scope and the J21/J22/J25 materials are separate jobs in one group window.

**Reviewed brief** (instruction: Select a line to see the sources it rests on.)

- Summary: J42 is on hold pending a revised signed scope and a new approval. [S1]
- Summary: Materials by job: J21 four F20 pieces; J22 three F20 pieces; J25 two F20 boxes with pack size unknown. [S2, S4, S5]
- Decision, withdrawn: J42: the prior conditional approval was withdrawn. [S1]
- Decision, proposed: J42: the increased budget remains a proposal. [S6, S1]
- Action, unassigned: J42: obtain the revised signed scope. [S1, S7]
- Action, proposed: J25: confirm the F20 box size. [S2]
- Action, proposed: Review implementation evidence for the scope change. [S3]
- Risk, open: J42: a current owner for the revised scope has not been established. [S7]
- Risk, open: A code change is still a draft and does not prove deployment. [S3]

**Outputs**

- Dashboard: a local HTML snapshot of this brief with a status filter. Link: `examples/rendered/dashboard.html` on GitHub.
- Deck: a ten-slide HTML presentation, not native slides. Link: `examples/rendered/presentation.html`.
- Video: a 124-second MP4 rendered from this brief on 17 November 2026. Link (opens GitHub): `examples/rendered/video/project-update.mp4` at tag `v0.1.0-alpha.3`.
- Proposed workspace update: not part of this example; it has no destination records. Workspace sync lists each exact change for approval; it has no destination writer of its own.

## 5. Workflows (`#workflows`)

H2: **Eight workflows, in four groups**

- **Understand the group:** `anyx-team-catchup` (short briefing with decisions, open questions and commitments, with sources) · `anyx-decision-log` (dated log separating decisions, proposals, changes and open points) · `anyx-project-control` (sourced health review: milestones, dependencies, risks, accepted commitments, next checks).
- **Prepare a request:** `anyx-materials-review` (materials or supplier review with missing details and a draft for human review).
- **Present the project:** `anyx-project-dashboard` (evidence-based dashboard as a local HTML snapshot) · `anyx-project-presentation` (native deck where the host has a backend, otherwise a labeled HTML deck) · `anyx-project-video` (update video through a local renderer; says so when rendering is still pending).
- **Propose an update:** `anyx-workspace-sync` (exact change proposal, validated locally; execution needs a destination connector and your separate approval).

## 6. Evidence (`#evidence`)

H2: **What has been tested, and when**

- **17 Nov 2026:** alpha.3 published under MIT. 69 local tests passed. All eight skills installed and run in a fresh Claude Code 2.1.319 project on an existing Windows machine.
- **18–19 Nov 2026:** on the same machine, fresh sign-in consent completed on 18 November, followed by authenticated reads of synthetic test messages in Claude Code 2.1.328 on 19 November. A long Hebrew and emoji message was reassembled exactly from two chunks. The installed catch-up skill read the context itself; eight installed skills then drafted from it.
- **19 Nov 2026:** all ten release files downloaded without signing in and matched their published checksums.
- **Not shown by this kit pilot:** real WhatsApp capture through the kit, a new machine, execution on other hosts, customer results and writes to other systems.

Link: **Full validation record** → `docs/validation.md`.

## 7. Install (`#install`)

H2: **Install and connect**

1. **Download alpha.3.** Release ZIPs or a clone of the repository. Check the checksum manifest.
2. **Install the skill folders.** Claude Code: `.claude/skills/<skill-name>/` in a project or `~/.claude/skills/`. Codex: `.agents/skills/`. Keep each folder complete.
3. **Connect Anyx MCP.** Needs an eligible Anyx account with connected groups and a host with authenticated Streamable HTTP MCP. Follow the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart).
4. **Choose a group and time window.** Run one of the two first requests and open the sources.

Callout: **Local outputs need extra tools.** Dashboard and HTML deck helpers need Python. Video needs Python plus an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. Catch-up and materials review need none of these.

Note: Release ZIPs keep the documentation as of 17 November 2026. For later connection evidence, use the current online beta guide and validation record.

Links: Installation guide → `docs/installation.md` · MCP quickstart.

## 8. FAQ (`#faq`)

- **Which AI hosts work?** This kit pilot ran in Claude Code on one Windows machine: installation in 2.1.319 and authenticated reads in 2.1.328. Codex documents a skills folder too, but this pilot has not verified execution there or on other hosts. Check your host before relying on it.
- **Does it send messages or update my CRM?** Anyx MCP is read-only, and the two starter workflows return drafts for review. The kit does not control other tools in your host: sending or updating needs a separate available tool and your approval for that action. Workspace sync prepares an exact proposal; carrying it out needs a destination connector and your separate approval. The fifteen systems in the compatibility matrix are API candidates, not built-in connectors.
- **Is the dashboard live?** No. The dashboard and deck are local HTML snapshots of one reviewed brief. Their local helpers need Python; video needs the additional toolchain listed under Install.
- **What does it cost?** The kit code is MIT-licensed. Using it with Anyx needs an eligible Anyx account; see [pricing](https://anyx.app/pricing) for plans.
- **What if a message is too long or missing?** The skills mark it incomplete instead of guessing. Recovering a long message needs the host to have imported the recovery tool.
- **Where do I report a problem?** In [GitHub issues](https://github.com/mkisilenko/anyx-agent-kit/issues/new), without private group content, identifiers or screenshots.

## 9. Closing band

H2: **Start with one group and one question**

Text: Install the kit, connect Anyx, and run a catch-up or a materials review. Check the sources before you use the result.

CTAs: **Download alpha.3 on GitHub** · **Read the beta guide**

## Not on this page

No testimonials, customer logos, usage numbers, time-saved or ROI claims, ranking or LLM-preference claims, pilot content, or links to gated/unlisted pages.
