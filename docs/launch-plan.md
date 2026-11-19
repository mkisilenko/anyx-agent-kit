# Anyx Agent Kit launch plan

**TLDR:** Prove two useful workflows in a closed pilot, open a limited release to 3–5 users, then distribute through the existing site, blog and social owners. Use one existing article and two derivatives. The gates below are proposed learning targets, not measured results.

## Current boundary

The eight-skill MIT kit uses the existing Anyx MCP service. The [Anyx documentation repository](https://github.com/mkisilenko/docs), [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart) and [tool reference](https://docs.anyx.app/developers/mcp-tools) remain the connection and API sources.

Evidence by date, each with its own scope (details in [validation](validation.md)):

- **17 November 2026:** all eight skills were installed and invoked in a fresh Claude Code 2.1.319 project on an existing Windows machine; 69 local tests and five local long-text transport tests passed. An earlier authorized text-read pilot on one existing host stays private.
- **18 to 19 November 2026:** on the same machine, fresh sign-in consent completed on 18 November, followed on 19 November by authenticated reads in native Claude Code 2.1.328 that recovered both expected synthetic test messages, including a 98,502-byte Unicode message reassembled exactly from two chunks. One installed catch-up skill read that context; eight installed skill invocations then produced reviewed drafts from it, and the coordinator ran the dashboard, deck and video helpers.

Still open for this kit pilot: real WhatsApp capture through the kit, onboarding on a new machine, kit execution on other hosts, customer activation, outcomes and writes to destination systems. Private content, identities and outputs are excluded from public launch assets.

The owner authorized publication of `0.1.0-alpha.3` and preparation of the public beta in the chat on 17 November 2026. The prerelease was published that day at 23:31:36 Asia/Jerusalem from source `1cef823`, and on 19 November all ten assets downloaded anonymously with matching sizes and SHA-256 values. It remains the current release; documentation updates after that date are not yet published. The release ZIPs are kept unchanged and still contain the 17 November documentation, so download guidance points readers to the current online beta and validation guides for later connection evidence. The [public-beta guide](public-beta.md) uses alpha.3 as its download artifact and keeps release, participant activity and broader promotion separate.

## Two practical starting uses

1. **Project catch-up:** What changed, what was approved or withdrawn, and who actually accepted a next step? Return a short briefing and decision log with sources and coverage limits.
2. **Materials review:** What items and units were requested, what was corrected, and what is missing before a supplier inquiry? Use this workflow only when the selected context contains a real materials request. An empty applicable result is valid: no supported materials request was found in the reviewed window, and purchase needs stay unresolved because captured history is not a stock or demand record.

A useful output answers the selected question, preserves missing information and passes a source check. A request or agent suggestion must not become a human commitment. Reported work remains distinct from independently verified execution.

## Three stages

These are proposed learning windows, not new schedules. Advance on evidence rather than a calendar deadline.

| Stage | Audience and asset | Owner and intended result | Proposed learning gate | Proof | Stop criteria |
| --- | --- | --- | --- | --- | --- |
| **1. Closed pilot** | Internal operator and independent checker. Corrected package, installation guide and the two workflows above. | Pilot coordinator and repository owner establish a reproducible source-to-output path. | One clean compatible host; two scoped workflow attempts and one repeat of a saved request; no critical semantic errors. | Revision/package hash, host/version, discovery, reference loading, authenticated scoped read, completed pagination, source checks and inspected output. Retain private evidence locally. | Any critical semantic error; the same installation blocker observed twice; access or coverage insufficient to answer. Resolve before widening the pilot. |
| **2. Limited release** | 3–5 suitable operations users. Reuse the guide and reviewed assets. | Existing pilot owner tests useful first use and repeat use. Invitations need an applicable existing grant and channel. | Target three useful first outputs among up to five actual starters, each with at most one help intervention. At least two users repeat within seven days of their first useful output. | One row per starter: package/host, first-use result, help count, repeat, blocker and private evidence reference. User confirms usefulness. | Any critical semantic error or the same install blocker twice. Missed first-use/repeat targets trigger a workflow or guide improvement before wider distribution. |
| **3. Public launch** | International operations and field-service teams using WhatsApp. Existing article, site section and one social message. | Existing blog, site and social owners publish through their current processes after earlier gates and release verification. | Working guide/download links, evidence-backed wording and observed activation. Review the first 14 days as a learning window. | Public URLs, release/download checks, available attribution and separate first-use/repeat receipts. | After 20 measured unique guide visitors and zero verified activations, pause further distribution and debug the funnel. Missing activation measurement is UNKNOWN, not zero. Critical semantic errors or misleading claims stop promotion immediately. |

An **actual starter** begins installation or first use. An invitation or page visit is not a start. Report `3/5` only when five started; report `3/3` when three started. Fewer than three starters is insufficient evidence for this small-cohort gate, not a product failure. A help intervention is direct operator assistance beyond the guide, counted consistently. Repeat means a new useful request chosen by the user, not a coordinator replay.

## Receipts before marketing claims

| Claim | Minimum evidence and limit |
| --- | --- |
| Installed and usable | Final package revision/hash, exact host/version, clean installation, discovery, reference loading and invocation. One host does not establish cross-client support. |
| Read through a live connection | Authenticated status, selected scope/time, returned source identifiers, page completion, text recovery when needed and capture limits. Publish no private records. |
| Produced a useful artifact | Check material claims, approvals, withdrawals, accepted owners, units and missing data against sources. Inspect the generated artifact and retain its hash. A composition is not an MP4; an HTML deck is not native slide output. |
| Demonstrated publicly | Use existing illustrative assets or separately approved publishable evidence. Label illustrative demos. Private live-pilot output is not automatically shareable. |
| Updated a destination | Actual connector/account and record mapping, matching authorization, current before-values/version, operation receipt and read-back. This remains open. The sync validator performs no remote writes. |
| Improved outcomes | Observed usage and a defined measurement method. A successful read or render does not prove ROI, time saved, conversion or LLM recommendation preference. |

Live-demo wording must name the tested host and scope. The [systems matrix](systems-compatibility.md) documents API/auth candidates, not fifteen native integrations.

## One source and two derivatives

| Allocation | Existing asset and audience | Channel owner | Acceptance evidence |
| --- | --- | --- | --- |
| **Weekly source** | [Supplier inquiry article](https://anyx.app/blog/whatsapp-mcp-materials-supplier-inquiry), with an approved installation route and clearly labeled demonstration. For operations users assessing a concrete need. | Existing blog owner incorporates material into the current queue. No duplicate article. | Accurate claims, visible prerequisites, exact available release link and checked route to installation. |
| **Derivative 1** | Existing website section, installation CTA and selected reviewed demo. | Existing Anyx site owner adapts, reviews and deploys. | Desktop/mobile checks, working guide/download links and account/host prerequisites. |
| **Derivative 2** | One existing EN or HE social message with the reviewed visual or video and guide link. | Existing social owner selects the slot. | Public post URL after publication, correct demo label and available attribution. A separate language or video post is another derivative. |
| **Derivative 3** | Unallocated. | Existing content coordinator retains the slot. | No additional asset, outreach or schedule created by this plan. |

If the launch week's allocation is occupied, reuse that allocation or hold this item. Owners share the same cap. The [public-beta owner handoff](../marketing/public-beta/README.md) adapts the existing deck, dashboard, video, visual and EN/HE drafts. The [19 November launch review package](../marketing/launch-20261119/README.md) adds review drafts for the site section, the existing article update and the one social slot, plus a frontend handoff. Neither adds a new article, generated media, publication or schedule. A proposed landing route stays proposed until its owner deploys it; until then, link the GitHub release and beta guide.

Near one click repeat use follows account eligibility, connected groups, authenticated compatible MCP support, installed skills and initial group/time choice. Rendering and destination changes require their actual available tools. Keep these prerequisites near the relevant CTA.

## Separate measurements and operating limits

| Measure | Record | If unobserved |
| --- | --- | --- |
| Installation | Actual starters, package/host, discovery, help interventions and blockers | UNKNOWN. Existing-host discovery is not a clean install. |
| First useful output | Successful first uses / actual starters, with source and semantic checks | UNKNOWN without a checked output. Downloads are not activation. |
| Repeat | Distinct users completing another useful request within seven days | UNKNOWN without a second-use receipt. |
| Attribution | Existing channel/source tag, measured unique guide visitors and attributable activations | UNKNOWN when the measurement cannot connect steps. Do not invent a conversion rate. |
| Visibility | Public availability, indexing, independent references and referral traffic | Record separately. Owned distribution does not establish earned citations or LLM preference. |

Preserve the existing directory queue, three-item pending approval cap, two useful work items per pilot run, one source per week and three total derivatives per week. Preserve the original pilot schedule, counters and stop date. Items held outside a full approval queue remain held. This plan adds no fourth approval item, recurring job, community outreach or new blog publication.

Carry existing scoped authorization forward for routine work it covers. Resolve only genuinely missing access or work outside that scope. Release, site and social publication retain their existing owners and execution boundaries. See [automation and approvals](automation-and-approvals.md).

## בקצרה בעברית

1. **פיילוט סגור:** ב־17 בנובמבר 2026 הותקנו והופעלו שמונת הסקילים בפרויקט Claude Code 2.1.319 חדש במחשב Windows קיים. אישור התחברות חדש הושלם באותו מחשב ב־18 בנובמבר, וב־19 בנובמבר נקראו ב־Claude Code 2.1.328 דרך החיבור המאומת הודעות בדיקה סינתטיות, כולל הודעה ארוכה שהורכבה במדויק משני חלקים. קליטת WhatsApp אמיתית דרך הערכה, מחשב חדש, הפעלת הערכה אצל מארחים אחרים וכתיבה למערכת אחרת עדיין פתוחים.
2. **פתיחה מוגבלת:** 3–5 משתמשים. יעד מוצע: שלוש הפעלות ראשונות מועילות, עד עזרה נקודתית אחת לכל משתמש, ושני משתמשים חוזרים בתוך שבעה ימים. מציגים את מספר המתחילים בפועל.
3. **השקה ציבורית:** המאמר הקיים כמקור, מקטע האתר והודעה חברתית כשני נגזרים. המקום השלישי פנוי. טעות מהותית או חסם התקנה חוזר עוצרים הרחבה; 20 מבקרים מדודים ללא הפעלה מאומתת מחייבים בדיקת המשפך.

פרסום alpha.3 והכנת הבטא הציבורית אושרו בצ׳אט ב־17 בנובמבר 2026. הגרסה פורסמה באותו יום, וב־19 בנובמבר כל עשרת הקבצים הורדו ללא התחברות והתאימו לגודל ול־SHA-256 שפורסמו. [מדריך הבטא](public-beta.md) מרכז התקנה, בקשות פתיחה ומשוב. אין לפרסם תוכן מהפיילוט הפרטי.
