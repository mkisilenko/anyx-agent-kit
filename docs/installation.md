# Install Anyx Agent Kit

**TLDR:** Install the complete skill folders, connect Anyx through your MCP host, and select a group and time window. A skill installation and an authenticated Anyx connection are separate readiness checks. Both were observed with the alpha.3 kit in Claude Code on one existing Windows machine: installation on 17 November 2026 (2.1.319), fresh sign-in consent on 18 November, and authenticated reads on 19 November 2026 (2.1.328). For a short walkthrough, see [getting started](getting-started.md).

**Version and sources:** the manifest in this source is `1.0.0`. A clone of the [repository](https://github.com/mkisilenko/anyx-agent-kit) and a verified published release are both normal installation choices; published archives and checksum manifests are in [GitHub Releases](https://github.com/mkisilenko/anyx-agent-kit/releases). Choose the version you intend to install and verify its published checksum manifest instead of assuming an artifact is current from its label. Alpha.3 is a historical published snapshot with its original files and checksums; it is not a stable release and is never retagged or replaced.

## Prerequisites

- An eligible [Anyx account](https://anyx.app) with the groups you intend to use already connected.
- A host that supports the Agent Skills format and authenticated Streamable HTTP MCP.
- Access to a clone of the kit or a published release archive whose checksum you have verified against that release's manifest.
- An initial group, time window, timezone, and output language approved by the user.
- For the local dashboard and HTML deck helpers: Python.
- Only for rendered video: Python plus an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. Catch-up and materials review need none of these local tools; the dashboard and deck need Python but not the video toolchain.

Use the [Anyx MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart) for the current endpoint and authentication procedure. Consult the [tool reference](https://docs.anyx.app/developers/mcp-tools) for the current schema. Keep credentials in the host's authentication or secret storage.

## Install skill folders

Each installable unit is a complete folder containing `SKILL.md` and any files it references:

```text
skills/anyx-team-catchup/
skills/anyx-materials-review/
skills/anyx-decision-log/
skills/anyx-project-dashboard/
skills/anyx-project-presentation/
skills/anyx-project-video/
skills/anyx-project-control/
skills/anyx-workspace-sync/
```

Choose the installation route documented for the actual host. Folder support in the host documentation establishes a route to try. Successful operation of this kit on that host still needs verification.

| Host | Documented local folder route |
| --- | --- |
| Codex CLI or IDE | Project `.agents/skills/<skill-name>/` or personal `~/.agents/skills/<skill-name>/`. |
| Claude Code | Project `.claude/skills/<skill-name>/` or personal `~/.claude/skills/<skill-name>/`. |
| Another compatible host | Use its documented folder or archive import route and preserve the complete skill folder. |

See the current [Codex skills instructions](https://learn.chatgpt.com/docs/build-skills) and [Claude Code skills instructions](https://code.claude.com/docs/en/skills). ChatGPT workspace or plugin distribution needs its own supported installation path.

### Windows PowerShell example for local Codex use

Run from the kit directory. This copies the eight skills to the documented personal discovery directory. An existing destination stops the copy so that an update can be compared first.

```powershell
$kitRoot = (Get-Location).Path
$skillNames = @(
    'anyx-team-catchup',
    'anyx-materials-review',
    'anyx-decision-log',
    'anyx-project-dashboard',
    'anyx-project-presentation',
    'anyx-project-video',
    'anyx-project-control',
    'anyx-workspace-sync'
)
$skillsDestination = Join-Path $env:USERPROFILE '.agents\skills'

foreach ($skillName in $skillNames) {
    $sourceDirectory = Join-Path $kitRoot "skills\$skillName"
    $targetDirectory = Join-Path $skillsDestination $skillName
    if (-not (Test-Path -LiteralPath "$sourceDirectory\SKILL.md")) {
        throw "Missing skill source: $sourceDirectory"
    }
    if (Test-Path -LiteralPath $targetDirectory) {
        throw "Compare the existing installation before updating: $targetDirectory"
    }
}

New-Item -ItemType Directory -Path $skillsDestination -Force | Out-Null
foreach ($skillName in $skillNames) {
    $sourceDirectory = Join-Path $kitRoot "skills\$skillName"
    Copy-Item -LiteralPath $sourceDirectory -Destination $skillsDestination -Recurse
}
```

Confirm discovery in the host. In Codex CLI or the IDE, select a skill through `/skills` or a `$` mention. Claude Code documents invocation as `/skill-name`. Use the host's reload or new session procedure if the skill does not appear.

Clone [mkisilenko/anyx-agent-kit](https://github.com/mkisilenko/anyx-agent-kit) and use the folders above. You may instead download a complete skill ZIP or the full kit from the [GitHub releases](https://github.com/mkisilenko/anyx-agent-kit/releases); check that release's checksum manifest before installing.

> **Archived alpha.3 documentation.** The alpha.3 prerelease ZIPs, published 17 November 2026, are unchanged point-in-time copies and are not the stable kit. Their `docs/` folder reflects 17 November 2026, including the earlier "OAuth blocked" status in the historical `docs/public-beta.md`. For later connection evidence, use the current [validation record](validation.md).

For alpha.3, a fresh project installation was verified in Claude Code 2.1.319 on an existing Windows machine: all eight skills were invoked from the newly extracted project folders, references loaded, and installed helpers produced synthetic artifacts. The run used project settings with the existing binary and subscription authentication. On that version, `--restricted` omitted project skills in the diagnostic run. This installation proof is separate from MCP authentication.

Fresh sign-in consent on the same machine completed on 18 November 2026. On 19 November, native Claude Code 2.1.328 read synthetic test messages through that authenticated Anyx connection. A long Unicode message was reassembled exactly from two chunks. A 17 November sign-in attempt in the earlier CLI had failed; that history and the exact scope of both results are in [validation evidence](validation.md#authenticated-native-claude-code-session-18-to-19-november-2026). This kit pilot did not verify execution on other hosts or a new machine; each needs its own check.

## Connect and scope Anyx

1. Authenticate using the quickstart and the host's supported account flow.
2. Confirm the connection status and available tools. Follow the current Anyx instructions for `get_status`, then `list_groups`.
3. Select the intended returned group. Resolve ambiguous names before retrieving messages.
4. State the time window and timezone. Request messages only within the user's scope using the current schema.
5. Invoke one installed skill and inspect its evidence, coverage limits, and proposed output.

For a first live trial, a designated demo group containing synthetic messages is a careful choice, though you may start with a scoped real group you are authorized to read. Record the host version, skill revision, tool schema, group scope, time window, and observed result. A local fixture run and a live MCP run have separate evidence records.


## Imported toolset compatibility

A legacy import exposing the core status, group-list and message-list tools can support a small bounded read when the required returned fields are complete. Check the tool definitions actually imported by the host: a capability reported by status does not itself import its tool or arguments.

Long-message work may require an updated tool import exposing reference mode and `get_message_content`. Use the host's documented refresh/import procedure when those capabilities are needed. Preserve the already selected account and group scope. Classify a missing imported recovery tool as a compatibility limitation of that connection, with its observed coverage bounds.

Any truncation marker, including `truncated: true`, makes the affected field incomplete even without a large-response error. Recovery requires both an actually exposed tool and a real returned content reference. When either is missing, report partial coverage and avoid conclusions based on the unavailable tail. Do not guess a reference, assume the short text is complete, change accounts or silently reconnect as part of a briefing.

## Verify the installation

| Check | Passing evidence |
| --- | --- |
| Skill discovery | Host lists the selected Anyx skill and loads its referenced files. |
| Authentication | Anyx status confirms the expected account connection. |
| Group scope | The selected returned group matches the requested demo group. |
| Time scope | Retrieval follows the approved window and reports incomplete coverage. |
| Workflow output | A useful result includes source references and distinguishes evidence from proposals. |
| External action control | Supplier text stays a reviewable draft unless a separately authorized action is available. |

## התחלה בעברית

1. התקינו את תיקיית היכולת במיקום המתועד של המארח.
2. חברו את Anyx לפי מדריך MCP ובדקו שהחיבור פעיל.
3. בחרו קבוצה, טווח זמן ושפה.
4. הפעילו יכולת אחת על קבוצת הדגמה ובדקו את המקורות והתוצאה.

כדאי להתחיל בעדכון פרויקט (`anyx-team-catchup`) או בבדיקת חומרים (`anyx-materials-review`). דשבורד ומצגת HTML מקומיים דורשים Python. וידאו מוגמר דורש Python ובנוסף את Hyperframes CLI הקיים, Node 22 ומעלה, FFmpeg/FFprobe ו־Chrome. מקור הערכה הוא בגרסה 1.0.0; אפשר לשכפל את המאגר או להשתמש בגרסה שפורסמה ולאמת את ה־checksum שלה. קובצי ה־ZIP של alpha.3 שומרים את התיעוד מ־17 בנובמבר ואינם הערכה היציבה; לראיות חיבור מאוחרות יותר ראו את רשומת הבדיקות. להתחלה מהירה: [getting-started](getting-started.md).

פקודות הבדיקה המקומיות, מתוך תיקיית הערכה:

```text
python tools/validate_kit.py
python -B -m unittest discover -s tests
python tools/build_skill_zips.py
```
