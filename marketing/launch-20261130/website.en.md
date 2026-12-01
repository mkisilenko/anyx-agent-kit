# Agent Kit landing section: English draft (stable)

**TLDR:** Prepared, unpublished English copy for the proposed `/en/agent-kit` page, in page order. The route is proposed, not registered or deployed. The local design preview renders this copy. Each claim maps to [claims.json](claims.json). Release links marked *after publication* must not go live before a real `v1.0.0` tag exists.

## Route metadata (proposed)

| Field | Value |
| --- | --- |
| Path | `/en/agent-kit` (proposed; the owner confirms in the route registry) |
| Counterpart | `/he/agent-kit` |
| Title | `Anyx Agent Kit: from WhatsApp group to reviewed brief \| Anyx` |
| Description | `Eight open-source agent skills that turn connected WhatsApp group context into a brief you can check, then a dashboard, deck or video. MIT.` |
| Canonical | Self, absolute on the site origin, after deployment |
| hreflang | `en` ↔ `he`, plus `x-default` → `/en/agent-kit` |
| Indexing | `noindex` until deployed and its links pass; then the owner decides |

## 1. Hero

- Eyebrow: `Anyx Agent Kit · Open source · MIT`
- H1: **Turn WhatsApp group context into a brief you can check**
- Lead: Your AI agent reads the group context Anyx captured and returns a short brief where every decision links to the message it came from. Then turn it into a dashboard, a deck or a video. Eight skills; the two starters return drafts for you to review.
- Quick steps: **Install** the skill folders · **Connect** Anyx MCP · **Ask** about one group and time window
- Primary CTA: **View the kit on GitHub** → `https://github.com/mkisilenko/anyx-agent-kit`. After publication, the owner may point it at the `v1.0.0` release.
- Secondary CTA: **How to start** → `#install`
- Concise prerequisite: Needs an Anyx account with connected groups and an AI host with Agent Skills and authenticated MCP. Sending or updating anything needs a separate tool and your approval. Link: *Compatibility and scope* → `#faq`

## 2. How it works (`#how-it-works`)

H2: **One reviewed brief, then the output you need**

1. **Group context.** Your agent reads the messages Anyx captured for one group and one time window. It says what it could not read.
2. **Reviewed brief.** Decisions, withdrawals, quantities, owners and open questions, each linked to its source message. It is a draft for you to check before you use it.
3. **Output.** From the same brief: a local dashboard, an HTML deck, a video composition rendered with a local toolchain, or an exact change proposal for your workspace that waits for your approval.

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

**Outputs** (made on 17 November 2026; links open GitHub)

- Dashboard: a local HTML snapshot of this brief with a status filter. `examples/rendered/dashboard.html`.
- Deck: a ten-slide HTML presentation, not native slides. `examples/rendered/presentation.html`.
- Video: a 124-second MP4 rendered from this brief on 17 November 2026. `examples/rendered/video/project-update.mp4`.
- Proposed workspace update: not part of this example; it has no destination records. Workspace sync lists each exact change for approval and has no destination writer of its own.

No new video or deck was rendered for this launch.

## 5. Workflows (`#workflows`)

H2: **Eight workflows, in four groups**

- **Understand the group:** `anyx-team-catchup` (start here; short briefing with decisions, open questions and commitments, with sources) · `anyx-decision-log` (dated log separating decisions, proposals, changes and open points) · `anyx-project-control` (sourced health review: milestones, dependencies, risks, accepted commitments, next checks).
- **Prepare a request:** `anyx-materials-review` (start here; materials or supplier review with missing details and a draft for human review).
- **Present the project:** `anyx-project-dashboard` (evidence-based local HTML snapshot) · `anyx-project-presentation` (native deck where the host has a backend, otherwise a labeled HTML deck) · `anyx-project-video` (video composition for a local renderer; says so when rendering is still pending).
- **Propose an update:** `anyx-workspace-sync` (exact change proposal, validated locally; execution needs a destination connector and your separate approval).

## 6. Evidence (`#evidence`)

H2: **What has been tested, and when**

- **17 Nov 2026 (alpha.3):** the alpha.3 prerelease was published under MIT. 69 local tests passed on alpha.3. All eight skills installed and run in a fresh Claude Code 2.1.319 project on an existing Windows machine.
- **18–19 Nov 2026:** on the same machine, fresh sign-in consent completed on 18 November, followed by authenticated reads of synthetic test messages in Claude Code 2.1.328 on 19 November. A long Hebrew and emoji message was reassembled exactly from two chunks. The installed catch-up skill read the context itself; eight installed skills then drafted from it.
- **19 Nov 2026:** all ten alpha.3 release files downloaded without signing in and matched their published checksums.
- **v1.0.0 candidate:** prepared locally on 30 November 2026; its checks, packaging and review are pending and are not part of the results above.
- **Not shown by the 19 Nov pilot:** real WhatsApp capture through the kit, a new machine, execution on other hosts, customer results and writes to other systems.

Link: **Full validation record** → `docs/validation.md`.

## 7. Install (`#install`)

H2: **Install and connect**

1. **Get the kit.** Clone the current public repository, or select a verified published archive and its checksum from the [GitHub Releases page](https://github.com/mkisilenko/anyx-agent-kit/releases). The alpha.3 prerelease (17 November 2026) is a dated historical snapshot, not the stable kit.
2. **Install the skill folders.** Claude Code: `.claude/skills/<skill-name>/` in a project or `~/.claude/skills/`. Codex: `.agents/skills/`. Keep each folder complete. *Needs:* a host that supports Agent Skills.
3. **Connect Anyx MCP.** *Needs:* an eligible Anyx account with connected groups and authenticated Streamable HTTP MCP in the host. Follow the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart).
4. **Choose a group and time window.** Run one of the two first requests and open the sources.

Callout: **Local outputs need extra tools.** Dashboard and HTML deck helpers need Python. Video needs Python plus an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. Catch-up and materials review need none of these.

Links: Getting started guide and installation guide (after the kit docs merge, on `main`; the guide does not exist on `main` yet) · MCP quickstart.

## 8. FAQ (`#faq`)

- **Which AI hosts work?** This kit's pilot ran in Claude Code on one Windows machine: installation in 2.1.319 and authenticated reads in 2.1.328. Codex documents a skills folder too, but the pilot has not verified execution there or on other hosts. Check your host before relying on it.
- **What has not been verified?** The 19 November pilot used synthetic test messages held in the service database. It did not show real WhatsApp ingestion through this kit, a new machine or OS, other hosts, writes to a CRM or other destination, the OAuth wire fields, customer results, traffic or recommendations by language models. These limit what is claimed; they are not extra prerequisites for trying the two starters.
- **Is v1.0 available yet?** (Preview only; remove or replace after publication.) Not from this preview. Stable 1.0 source and local packages exist, but no public v1.0 release or deployed Agent Kit page is evidenced yet. The alpha.3 prerelease stays as published.
- **Does it send messages or update my CRM?** Anyx MCP is read-only, and the two starter workflows return drafts for review. The kit does not control other tools in your host: sending or updating needs a separate available tool and your approval for that action. Workspace sync prepares an exact proposal; carrying it out needs a destination connector and your separate approval. The fifteen systems in the compatibility matrix are API candidates, not built-in connectors.
- **Is the dashboard live?** No. The dashboard and deck are local HTML snapshots of one reviewed brief. Their helpers need Python; video needs the toolchain listed under Install.
- **What does it cost?** The kit code is MIT-licensed. Using it with Anyx needs an eligible Anyx account; see [pricing](https://anyx.app/pricing) for plans.
- **What if a message is too long or missing?** The skills mark it incomplete instead of guessing. Recovering a long message needs the host to have imported the recovery tool.
- **Where do I report a problem?** In [GitHub issues](https://github.com/mkisilenko/anyx-agent-kit/issues/new), without private group content, identifiers or screenshots.

## 9. Closing band

H2: **Start with one group and one question**

Text: Install the kit, connect Anyx, and run a catch-up or a materials review. Check the sources before you use the result.

CTAs: **View the kit on GitHub** · **How to start**

## Not on this page

No testimonials, customer logos, usage numbers, time-saved or ROI claims, ranking or LLM-preference claims, pilot content, machine paths, or links to gated or unlisted pages.
