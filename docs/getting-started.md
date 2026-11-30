# Getting started with Anyx Agent Kit

<img src="../assets/brand/anyx-logo.png" width="80" height="80" alt="Anyx logo">

**TLDR:** Install complete skill folders, connect Anyx MCP, choose one connected group and a time window, and run a project catch-up or a materials review. Open the source references and the listed unknowns before you use anything. Create a dashboard, deck or video from the reviewed brief only if you want one.

This guide is for the `1.0.0` kit source. A clone of the [repository](https://github.com/mkisilenko/anyx-agent-kit) and a verified published release are both normal choices; published archives and checksum manifests are in [GitHub Releases](https://github.com/mkisilenko/anyx-agent-kit/releases). Choose the version you intend to install and verify its published checksum manifest instead of assuming an artifact is current from its label. Alpha.3 is a historical published snapshot with its original files and checksums, not a stable release. Its evidence stays in [validation](validation.md).

## Before you start

- An eligible [Anyx](https://anyx.app) account with the groups you intend to use already connected.
- An AI host that supports the Agent Skills format and authenticated Streamable HTTP MCP. Installation and authentication are separate checks.
- A group, time window, timezone and output language that you choose.
- Optional, only for artifacts: Python for the dashboard and HTML deck helpers. A finished video also needs an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. Catch-up and materials review need none of these.

## 1. Install the skill folders

Copy each complete skill folder, with its `SKILL.md` and every file it references, into your host's documented skills location.

| Host | Documented local folder route |
| --- | --- |
| Claude Code | Project `.claude/skills/<skill-name>/` or personal `~/.claude/skills/<skill-name>/`. |
| Codex CLI or IDE | Project `.agents/skills/<skill-name>/` or personal `~/.agents/skills/<skill-name>/`. |
| Another compatible host | Its documented folder or archive import route, preserving the complete folder. |

The [installation guide](installation.md) has a PowerShell example, the exact folder names and the verification table. Confirm in the host that the skills are listed, using its reload or new-session procedure if they are not. A host's documentation of a folder route is a route to try; check that this kit actually runs there.

## 2. Connect Anyx MCP

Authenticate using the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart) and your host's supported account flow, then confirm the imported tools with the [tool reference](https://docs.anyx.app/developers/mcp-tools). Keep credentials in the host's authentication or secret storage, never in a prompt or a file in the project.

## 3. Choose a group and a time window

Ask the agent to check Anyx status, list the connected groups and select the returned group that matches your request. Resolve ambiguous names before reading messages. State the timezone and the window. A seven-day request still depends on the history available to the connected account, and the agent should show the retrieved bounds and any missing coverage.

## 4. Try a catch-up or a materials review

Replace `GROUP_NAME` and `TIMEZONE`.

### Project catch-up

```text
Use anyx-team-catchup for GROUP_NAME for the last seven days,
timezone TIMEZONE. Check Anyx status and select the matching returned group.
Read the available pages and recover referenced text when the imported tools allow it.
Give me a short update: what changed, confirmed or withdrawn decisions,
accepted next steps, and open questions, with sources.
Keep agent suggestions and reported work separate from human commitments
and independently verified execution. Do not send messages or update other systems.
```

### Materials review

```text
Use anyx-materials-review for GROUP_NAME for the last seven days,
timezone TIMEZONE. Check Anyx status and select the matching returned group.
Find actual material requests, corrections, cancellations and exact units.
Show the latest supported quantities, missing details and sources.
Prepare a supplier inquiry draft only if the information supports it.
Do not invent a request when none appears, and do not send the draft.
```

An applicable result with no confirmed materials request is useful. It should say that no supported materials request was found in the reviewed window, state the scope and missing information, and leave purchase needs unresolved. Partial captured history is not a record of stock or current demand.

## 5. Inspect source references and unknowns

- Open several source references, including the newest correction or withdrawal.
- Check quantities and units, approval conditions, accepted owners and known deadlines.
- Confirm that missing, truncated or expired content stays marked incomplete. Captured records do not establish that all WhatsApp activity was captured.
- Check that a suggestion or reported work is not presented as a human commitment or as verified execution.
- For long text, the host needs the actual reference-mode arguments and recovery tool. A capability mentioned by status is not proof that the host imported the tool; incomplete coverage must stay explicit if recovery is unavailable.

## 6. Generate an artifact if you want one

From the reviewed brief, ask for one of these:

| Skill | What you get | Needs |
| --- | --- | --- |
| `anyx-project-dashboard` | A local HTML dashboard snapshot with a status filter. Not a live data connection. | Python |
| `anyx-project-presentation` | A native deck if your host has a backend, otherwise a labeled HTML deck. | Python for the HTML deck |
| `anyx-project-video` | A video composition. Rendering it to MP4 uses the documented local toolchain; the skill says so when rendering is still pending. | Python, Hyperframes CLI, Node 22+, FFmpeg/FFprobe, Chrome |
| `anyx-workspace-sync` | An exact change proposal, validated locally, for your approval. It writes nothing itself. | A destination connector for execution |

Inspect every new artifact. A prepared composition is not a rendered MP4, and a sync proposal is not a destination integration. The [public synthetic examples](../examples/rendered/dashboard.html) were produced on 17 November 2026 and show the output shapes.

## External actions need your approval

The starter workflows return drafts. The skills instruct the agent not to send or update anything, but they cannot restrict other tools your host provides. Sending a supplier message, writing to a CRM or any other external action needs a separate available host tool, the current target state and your approval for that specific action. The fifteen systems in the [systems matrix](systems-compatibility.md) are API candidates, not built-in integrations.

## What was and was not tested

The authenticated synthetic pilot (18–19 November 2026) and the alpha.3 tests (17 November 2026) are recorded with their exact scope in [validation](validation.md). They used one existing Windows machine and Claude Code, with synthetic test messages. They did not show real WhatsApp ingestion through this kit, other hosts, a new machine or destination writes. These limits describe what may be claimed. They are not extra prerequisites for trying the two starters on your own scoped group, but check your own host before relying on it.

## Feedback without private content

Open a [GitHub issue](https://github.com/mkisilenko/anyx-agent-kit/issues/new) with the sanitized details below. Feedback is manual, not automatic telemetry.

```text
Version or release:
Host and version:
Skill used:
Expected result:
Observed result:
Steps to reproduce with synthetic data:
Sanitized error text:
Installation or first-use help needed:
```

Do not include credentials, content references, raw group or message identifiers, customer conversations, screenshots of private groups, original attachments or private artifact files.

## בקצרה בעברית

מתקינים תיקיות סקילים שלמות, מחברים את Anyx MCP, בוחרים קבוצה מחוברת וטווח זמן, ומריצים עדכון פרויקט (`anyx-team-catchup`) או בדיקת חומרים (`anyx-materials-review`). לפני השימוש בתוצאה פותחים את הפניות המקור ובודקים מה סומן כלא ידוע. דשבורד, מצגת או סרטון נוצרים מהסיכום שנבדק, רק אם רוצים. שליחה או עדכון של מערכת חיצונית דורשים כלי נפרד אצל המארח ואישור שלכם לפעולה הספציפית. מקור הערכה הוא בגרסה 1.0.0; מומלץ לבחור את הגרסה להתקנה ולאמת את קובץ ה־checksum שפורסם עבורה. רשומות הבדיקה ההיסטוריות נשארות מתוארכות ב־[validation](validation.md).
