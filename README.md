# Anyx Agent Kit

<img src="assets/brand/anyx-logo.png" width="96" height="96" alt="Anyx logo">

**TLDR:** Eight MIT-licensed skills turn connected WhatsApp group context into a brief you can check, with every decision linked to its source message. From the same reviewed brief they can produce a local dashboard, a slide deck or a video composition, track project evidence and propose workspace changes for approval. Start with a project catch-up or a materials review. You need an Anyx account with connected groups and an AI host that supports Agent Skills and authenticated MCP.

The manifest in this source is version `1.0.0`. You can clone the [repository](https://github.com/mkisilenko/anyx-agent-kit) or use a verified published release; published archives and checksum manifests are in [GitHub Releases](https://github.com/mkisilenko/anyx-agent-kit/releases). Choose the version you intend to install and verify that version's published checksum manifest instead of assuming an artifact is current from its label. The [alpha.3 prerelease](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) of 17 November 2026 is a historical published snapshot, not a stable release, and keeps its original files and checksums.

[Anyx](https://anyx.app) connects the group context to a compatible agent through its authenticated MCP service. The kit adds workflow instructions and synthetic examples. The [Anyx documentation repository](https://github.com/mkisilenko/docs) remains the canonical source for connection and tool documentation.

## Start here

1. [Getting started](docs/getting-started.md): install, connect Anyx MCP, choose a group and time window, run your first request and check its sources.
2. [Installation](docs/installation.md): supported host routes, prerequisites and verification checks.
3. [Stable launch package](marketing/launch-20261130/README.md): a dated writer-preparation record with copy and handoff for the site, blog and social owners.

## Choose a workflow

| Skill | Result |
| --- | --- |
| `anyx-team-catchup` | A concise briefing with decisions, open questions, commitments, and source references. |
| `anyx-materials-review` | A materials or supplier inquiry review with missing details and a draft for human review. |
| `anyx-decision-log` | A dated log that distinguishes confirmed decisions, proposals, changes, and unresolved points. |
| `anyx-project-dashboard` | An evidence-based project dashboard, as a portable local HTML snapshot. |
| `anyx-project-presentation` | A project presentation using an available native backend or a clearly labeled HTML slide deck. |
| `anyx-project-video` | A video composition that a documented local toolchain can render, with preparation status explicit when rendering is pending. |
| `anyx-project-control` | A sourced health review covering milestones, dependencies, risks, accepted commitments, and next checks. |
| `anyx-workspace-sync` | An exact change proposal, validated locally. Execution needs an available authenticated destination tool and separate authorization; the helper itself writes nothing remotely. |

**The two starters** are `anyx-team-catchup` and `anyx-materials-review`. They read an authenticated Anyx connection through read-only MCP tools, preserve source references and return a draft in the conversation for you to review. Use an explicit group and time window. Outputs keep uncertainty visible when the retrieved history is incomplete. The skills instruct the agent not to send or update anything; they do not restrict other tools your host provides. A supplier message or other external action needs a separate available tool and your approval for that specific action.

## Prerequisites

- An eligible Anyx account with the intended groups already connected.
- A host that supports the Agent Skills format and authenticated Streamable HTTP MCP, with the current Anyx tools imported.
- A group, time window, timezone and output language that you choose.
- For the dashboard and HTML deck helpers: Python. They create local snapshots with no live data connection.
- For a finished video only: Python plus an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. Catch-up and materials review need none of these.
- Native presentation formats need their own host backend. Workspace updates need a destination connector and an approved record mapping. The [systems matrix](docs/systems-compatibility.md) lists fifteen API candidates with their access gates; they are candidates, not built-in integrations.

## Get started

1. Follow [installation](docs/installation.md) to install the complete skill folders through your host's supported route.
2. Connect Anyx using the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart).
3. Confirm that the host exposes the current Anyx tools.
4. Choose the group, time window and output language, then invoke a skill. The [getting-started guide](docs/getting-started.md) has both first requests.

After this setup, a saved, scoped prompt can make repeat runs close to one click. Account eligibility, authentication, host support and the initial scope remain prerequisites.

Example request:

```text
Use anyx-team-catchup for the demo project group from
2026-11-16 09:00 to 2026-11-17 09:00, Asia/Jerusalem.
Give me a short briefing with evidence and open questions.
```

### התחלה קצרה בעברית

התקינו את תיקיות היכולות לפי הוראות המארח, חברו את חשבון Anyx דרך MCP ובחרו קבוצה וטווח זמן. אחרי ההגדרה הראשונית אפשר להפעיל שוב בקשה שמורה וממוקדת. המדריך המלא באנגלית: [getting-started](docs/getting-started.md).

```text
הפעל anyx-materials-review על קבוצת ההדגמה בלבד,
לטווח הזמן שבחרתי. החזר פרטים חסרים וטיוטת פנייה לבדיקה.
```

## Synthetic artifact demos

The demos below are the public synthetic examples generated for the alpha.3 release and rendered on 17 November 2026. Private pilot artifacts from 19 November are not published. The [dashboard HTML](examples/rendered/dashboard.html) has a working status filter. The [presentation HTML](examples/rendered/presentation.html) is a navigable ten-slide deck with matching 1280×720 print geometry. The [124-second MP4](examples/rendered/video/project-update.mp4) was rendered on 17 November 2026 with local Hyperframes 0.9.61: 1280×720, H.264, 24 fps, without audio. Its [synthetic source brief](examples/rendered/video/brief.json) accompanies the video. Download the HTML files to view them locally; they have no live data connection. The group briefing keeps J42 scope separate from materials for J21/J22/J25. Independent replay cases are separate scenarios and do not form one shared project timeline.

These fictional examples demonstrate artifact generation. They do not establish a connected customer account or native CRM integration. As of the 30 November 2026 writer-preparation snapshot, no new video or presentation had been rendered for v1.0.0.

## Package contents

```text
skills/               The eight workflow folders and their SKILL.md files
examples/             Synthetic input and output examples
evals/                Evaluation cases and expected behavior
tools/                Local validation and ZIP packaging tools
tests/                Automated package checks
docs/                 Getting started, installation, validation and operation guidance
marketing/            Dated launch packages prepared for the existing owners
.github/workflows/    Proposed repository checks
```

The workflow layer uses the existing MCP service. Connection instructions, authentication details and the current tool contract belong in the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart) and [tool reference](https://docs.anyx.app/developers/mcp-tools). This package does not need a second REST reader.

The materials workflow is informed by the [Anyx supplier inquiry guide](https://anyx.app/blog/whatsapp-mcp-materials-supplier-inquiry). The examples in this kit are synthetic and should be described as demonstrations.

## Local checks

From the kit directory:

```text
python tools/validate_kit.py
python -B -m unittest discover -s tests
python tools/build_skill_zips.py
```

Optional public documentation drift check: `python tools/check_upstream.py --check`. It detects changes without rewriting skills. MIT is the selected open source license and is included in [LICENSE](LICENSE).

These checks validate package structure, fixtures and build behavior. Record the exact command results, with their date and source revision, for each release candidate.

## Evidence at a glance

Each row keeps its own date and scope. Full detail is in [validation](docs/validation.md).

| Scope | Evidence |
| --- | --- |
| v1.0.0 writer-preparation snapshot (30 Nov 2026) | Dated snapshot taken before the coordinator records final source identity, package hashes and exact-head independent review. Local checks: all 8 skills passed the structure validator; 69 unique test cases passed (initial run 67 passed plus 2 browser-dependent skips, then those 2 passed in a selected re-run). Later source, review and package identity belong to the coordinator's release record and to the attached published release when one exists. Details in [validation](docs/validation.md). No result from the rows below is relabeled as a v1.0.0 result. |
| Historical alpha.3 tests (17 Nov 2026) | All 8 portable skills and 69 local tests passed on alpha.3, including actual Chrome/PDF geometry and forced-hang cleanup. A 124-second local MP4 and the dashboard and deck examples were inspected. |
| Fresh project installed (17 Nov 2026) | Verified in Claude Code 2.1.319 on an existing Windows machine: all 8 skills discovered and invoked from newly extracted project paths, referenced files loaded, local helpers run and a saved dashboard request repeated. Existing binary and subscription authentication was reused; this was not a new OS installation. |
| Authenticated synthetic pilot (18–19 Nov 2026) | Same machine. Fresh sign-in consent completed on 18 November in the original Claude Code 2.1.319 phase; authenticated reads in Claude Code 2.1.328 on 19 November recovered both expected synthetic messages. One long message of 98,502 UTF-8 bytes was reassembled exactly from 65,535 + 32,967 byte chunks with a full SHA-256 match. The messages were synthetic database fixtures, not captured WhatsApp traffic. |
| Installed skills on that context (19 Nov 2026) | One installed catch-up skill acquired the context. Eight actual skill invocations then produced reviewed drafts from it; they were not eight independent live acquisitions. The coordinator ran the rendering helpers for a private dashboard, six-slide HTML deck and 132-second MP4. Those private outputs are not the public 124-second example or a launch render. |
| Local transport (17 Nov 2026) | Five local HTTP MCP/REST/SQL integration tests passed on separately pinned backend source. |
| Historical published snapshot | The [alpha.3 prerelease](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) was published on 17 November 2026; on 19 November all ten assets downloaded anonymously and matched their published sizes and SHA-256 values. Its archives keep the 17 November documentation and are never replaced. |
| Not established by these pilots | Real WhatsApp ingestion through this kit, setup on a new machine or OS, execution on other hosts, live CRM or other destination writes, direct OAuth wire fields, per-request deployment attestation, customer outcomes, traffic, indexing and language-model recommendations. These limit what may be claimed; they are not extra prerequisites for trying the starters. |

## Release path

A stable release is a new tag with newly packaged archives that contain the refreshed documentation; its identity and checksum manifest belong to the attached published release. It never retags alpha.3, replaces its assets or alters its published checksums. Post-launch learning, such as how many people start and return, is measured afterwards and does not gate the release. See the [launch plan](docs/launch-plan.md) and [automation and approvals](docs/automation-and-approvals.md).

The earlier [public-beta page](docs/public-beta.md) is kept as a historical record of the alpha.3 pilot.
