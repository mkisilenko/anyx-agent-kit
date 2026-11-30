# Anyx Agent Kit launch plan

**TLDR:** Publish the stable v1.0.0 kit as a scoped utility release, then distribute it through the existing site, blog and social owners using one existing article and two derivatives. The release gates are exact-source review, actual packaging checks, a final preview and the owner's explicit approval. Starter counts, return use and other usage learning are measured after launch and do not gate it.

## Scope of the stable release

The eight-skill MIT kit uses the existing Anyx MCP service. The [Anyx documentation repository](https://github.com/mkisilenko/docs), [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart) and [tool reference](https://docs.anyx.app/developers/mcp-tools) remain the connection and API sources.

- Source workflows read an authenticated Anyx connection, preserve source references and return drafts for review.
- The dashboard and presentation helpers generate local HTML; video workflows generate a composition that the documented local toolchain can render.
- Project control tracks source evidence. Workspace sync proposes reviewable changes.
- A static dashboard is not a live data connection. A sync proposal is not a destination integration. No CRM connector is built or implied; the fifteen systems in the [systems matrix](systems-compatibility.md) are API candidates.

## Current state (30 November 2026)

| Item | Status |
| --- | --- |
| Source | Kit manifest and documentation prepared as `1.0.0` on a local branch for the owner's review. |
| Package | Local archives may be built and checked before approval; approval applies to **publication**. The final commit, package names, sizes, checksums and independent-review result are recorded in the coordinator's external release record and attached release evidence, not in this document. Each per-skill distribution now carries an MIT `LICENSE` resource. |
| Tag and release | No `v1.0.0` tag or release exists. [v0.1.0-alpha.3](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) remains the latest published prerelease. |
| Site route | Proposed only. The existing frontend workstream, which released its organic-site MCP, Learn and connect work on 29 November 2026, exclusively owns real frontend implementation on its own fresh base. This repository does not touch it, so the earlier wait for that work's release candidate no longer applies. |
| Launch package | [marketing/launch-20261130](../marketing/launch-20261130/README.md): prepared and unpublished. The [19 November package](../marketing/launch-20261119/README.md) remains as a dated record. |

Alpha.3 is never retagged, its assets are never replaced and its published checksums are never mutated. Stable publication means a **new** `v1.0.0` tag and newly packaged archives that contain the refreshed documentation.

## Evidence by date

Each item keeps its own scope (details in [validation](validation.md)). None is a v1.0.0 test result.

- **17 November 2026:** the alpha.3 prerelease was published; all eight skills were installed and invoked in a fresh Claude Code 2.1.319 project on an existing Windows machine; 69 local kit tests passed on alpha.3. A separate earlier text-read pilot stays private.
- **17 November 2026, separate backend tests:** five local long-text transport tests ran against backend source `ff9047892982951e5e891c22386d492b80170e3c`. They are not kit tests, are separate from the 69 kit tests and from the 18 to 19 November authenticated synthetic pilot, and did not prove the then-hosted server or customer WhatsApp ingestion.
- **18 to 19 November 2026:** on the same machine, fresh consent completed on 18 November in the original 2.1.319 phase, followed on 19 November by authenticated reads in native Claude Code 2.1.328 that recovered both expected synthetic messages. One 98,502-byte Unicode message was reassembled exactly from 65,535 + 32,967 byte chunks with a full SHA-256 match. One installed catch-up skill acquired the context; eight actual skill invocations produced reviewed drafts from it. The coordinator ran helpers for a private dashboard, six-slide HTML deck and 132-second MP4.

Not established by those pilots: real WhatsApp ingestion through this kit, a new OS or machine, all hosts, live CRM writes, direct OAuth wire fields, per-request deployment attestation, customer outcomes, traffic, indexing and language-model recommendations. These limit the wording of claims; they are not prerequisites for releasing a scoped utility. Private content, identities and outputs are excluded from all launch assets.

## Release gates

These are the real gates. Nothing is published until all of them are met.

1. **Exact-source review.** An independent review of the final exact source, after the last edit. The final commit and hash are required in the external coordinator release record or attached release evidence; a Git source document cannot contain its own commit hash.
2. **Actual packaging checks.** The validator, test suite and a fresh package build run on that source. Results, dates and revision are recorded in [validation](validation.md) for dated scopes and in the attached release evidence for the final identity. Archives, manifest, CRC and checksums are inspected, including the original logo bytes and the preserved MIT notice in each skill archive.
3. **Final preview.** The site design and copy are previewed in the owner's workflow before anything goes live.
4. **Explicit approval.** The owner approves each of: the new tag and release, any merge, any site deployment and any social or blog publication. Approval for one step does not extend to another.

## Two practical starting uses

1. **Project catch-up:** What changed, what was approved or withdrawn, and who actually accepted a next step? A short briefing and decision log with sources and coverage limits.
2. **Materials review:** What items and units were requested, what was corrected, and what is missing before a supplier inquiry? An empty applicable result is valid: no supported materials request was found in the reviewed window, and purchase needs stay unresolved because captured history is not a stock or demand record.

A useful output answers the selected question, preserves missing information and passes a source check. A request or agent suggestion must not become a human commitment. Reported work remains distinct from independently verified execution. The [getting-started guide](getting-started.md) has both prompts.

## Receipts before marketing claims

| Claim | Minimum evidence and limit |
| --- | --- |
| Installed and usable | Final package revision and hash, exact host/version, clean installation, discovery, reference loading and invocation. One host does not establish cross-client support. |
| Read through a live connection | Authenticated status, selected scope and time, returned source identifiers, page completion, text recovery when needed and capture limits. Publish no private records. |
| Produced a useful artifact | Check material claims, approvals, withdrawals, accepted owners, units and missing data against sources. Inspect the artifact and retain its hash. A composition is not an MP4; an HTML deck is not native slide output. |
| Demonstrated publicly | Existing illustrative assets or separately approved publishable evidence, labeled as illustrative. Private pilot output is not automatically shareable. |
| Updated a destination | Actual connector and record mapping, matching authorization, current before-values, operation receipt and read-back. Not established. The sync validator performs no remote writes. |
| Improved outcomes | Observed usage and a defined measurement method. A successful read or render does not prove ROI, time saved, conversion or language-model preference. |

Live-demo wording must name the tested host and scope. Any external action needs a separate available host tool, the current target state and matching user authority.

## One source and two derivatives

| Allocation | Existing asset and audience | Channel owner | Acceptance evidence |
| --- | --- | --- | --- |
| **Weekly source** | [Supplier inquiry article](https://anyx.app/blog/whatsapp-mcp-materials-supplier-inquiry), updated additively. For operations users assessing a concrete need. | Existing blog owner, after checking fresh source. No duplicate article. | Accurate claims, visible prerequisites, exact available link and a checked route to installation. |
| **Derivative 1** | Existing website section, installation CTA and selected reviewed demo. | Existing site owner adapts, reviews and deploys. | Desktop and mobile checks, working links and account/host prerequisites. |
| **Derivative 2** | One existing EN or HE social message with the reviewed visual and guide link. | Existing social owner selects the slot. | Public post URL after publication and a correct demo label. A separate language or video post is another derivative. |
| **Derivative 3** | Unallocated. | Existing content coordinator. | No additional asset, outreach or schedule created by this plan. |

Social alternatives are drafts for one chosen slot, not multiple scheduled posts. If the launch week's allocation is occupied, reuse that allocation or hold the item. The [stable launch package](../marketing/launch-20261130/README.md) adds drafts for the site section, the article update and the one social slot, plus a frontend handoff, a claims register and a release-notes draft. It creates no article, rendered media, publication or schedule. Until a landing route is actually deployed, link the GitHub repository and, after publication, the release.

## Post-launch learning and measurement

These are measured after launch. They are learning questions, not gates, and not measured results.

| Measure | Record | If unobserved |
| --- | --- | --- |
| Installation | Actual starters (installation or first use begun), host, discovery, help interventions and blockers | UNKNOWN. An invitation, download or page visit is not a start. |
| First useful output | Successful first uses out of actual starters, with source and semantic checks | UNKNOWN without a checked output. |
| Repeat | Distinct users completing a new useful request of their own within seven days | UNKNOWN without a second-use receipt. |
| Attribution | Channel or source tag, measured unique guide visitors and attributable activations | UNKNOWN when the steps cannot be connected. Do not invent a conversion rate. |
| Visibility | Public availability, indexing, independent references and referral traffic | Record separately. Owned distribution does not establish earned citations or model preference. |

Report the real starter denominator. Review the first 14 days as a learning window. A critical semantic error, a misleading claim or the same installation blocker seen twice pauses promotion for a fix; a low count is a prompt to improve the guide, not a reason that blocked the release. Missing measurement is UNKNOWN, not zero.

Preserve the existing directory queue, three-item pending approval cap, one source per week and three total derivatives per week. This plan adds no fourth approval item, recurring job, community outreach or new blog publication. Carry existing scoped authorization forward for routine work it covers, and resolve only genuinely missing access. See [automation and approvals](automation-and-approvals.md).

## בקצרה בעברית

הערכה היציבה 1.0.0 בהכנה ועדיין לא פורסמה ציבורית; האישור חל על הפרסום. זהות הקומיט, החבילות והסקירה הסופיים נרשמים ברישום השחרור החיצוני של המתאם. פרסום יצור תג **חדש** וארכיונות חדשים עם תיעוד מעודכן, ולעולם לא ישנה את alpha.3 או את ה־checksums שלה. השערים האמיתיים: סקירה בלתי תלויה של הקוד המדויק, בדיקות אריזה בפועל, תצוגה מקדימה אחרונה ואישור מפורש של הבעלים. ספירת מתחילים ושימוש חוזר נמדדים אחרי ההשקה ואינם תנאי לה. החבילה המוכנה: [marketing/launch-20261130](../marketing/launch-20261130/README.md). המאמר הקיים הוא המקור, ומקטע האתר וההודעה החברתית הם שני נגזרים; המקום השלישי פנוי. תוכן פרטי מהפיילוט אינו מפורסם.
