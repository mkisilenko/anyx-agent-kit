# Proposed correction to the alpha.3 release body

**TLDR:** Proposed replacement text for the description of the existing [v0.1.0-alpha.3 prerelease](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3). It changes wording only. It does not edit the live release, retag, rebuild, re-upload or repackage any asset. Applying it needs the repository owner's approval.

## Why a correction

The release body was written on 17 November 2026, when a new Anyx sign-in in a fresh Claude Code project had failed and hosted long-text recovery was unverified. Later evidence on the same machine shows fresh sign-in consent completed on 18 November, followed on 19 November by authenticated reads and long-text reassembly in native Claude Code 2.1.328. The published files did not change and stay valid.

The release archives are point-in-time: the full ZIP (SHA-256 `ce6a5e4d270943be2c289330e630d89d2b03abecbde42ee2947650ca97b50adb`, identical to the prepared local archive) still contains the 17 November `docs/public-beta.md`, including its "OAuth blocked" row. This proposal keeps every asset and the tag as they are and adds a visible note instead of repackaging or bumping the version.

**Status:** proposal only. The live release body has not been edited.

Before applying, compare the current live body with this draft and keep any asset table, checksum list or other text that the draft does not mention.

## Proposed body

---

**Anyx Agent Kit 0.1.0-alpha.3** (MIT prerelease, source `1cef82347deb1e369d38091b83fa2e9974c48ca1`)

Eight agent skills that turn authorized WhatsApp group context from Anyx into a reviewed brief, then optionally a dashboard, an HTML deck, a video, or a proposed workspace update for human approval.

**Start with one of two read-only workflows**

- `anyx-team-catchup`: what changed, decisions confirmed or withdrawn, accepted next steps and open questions, with sources.
- `anyx-materials-review`: requested items, corrections, exact units and missing details, with a supplier-inquiry draft for review.

Both return drafts for you to review. Anyx MCP is read-only; any external action, such as sending a message, needs a separate tool available in your host and your approval for that action. The kit does not restrict other tools your host provides.

**What this release includes**

- Input validation, authorization-reference, evidence-cutoff, independent-batch, print-geometry and video-pacing fixes.
- The original Anyx logo, unchanged, in the dashboard, deck and video helpers.
- Synthetic public examples: dashboard HTML, ten-slide HTML deck and a 124-second MP4.

**Evidence, by date**

- 17 November 2026: 69 local tests passed. In Claude Code 2.1.319 on an existing Windows machine, all eight skills were installed in a fresh project and invoked.
- 18 November 2026: fresh sign-in consent completed on the same machine.
- 19 November 2026: authenticated reads in native Claude Code 2.1.328 recovered synthetic test messages. A long Unicode message was reassembled exactly from two chunks.
- 19 November 2026: all ten release assets downloaded anonymously and matched their published sizes and SHA-256 values.

**Archived documentation:** the ZIPs below keep the documentation as of 17 November 2026, including the earlier sign-in blocker in `docs/public-beta.md`. For later connection evidence, use the current online [public-beta guide](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md) and [validation record](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/validation.md).

**Not shown by this kit pilot:** real WhatsApp capture through the kit, setup on a new machine, execution on other hosts, customer results and writes to any destination system. The 17 November sign-in failure in the earlier CLI stays documented as history in [validation](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/validation.md).

**Requirements:** an eligible Anyx account with connected groups, a host that supports Agent Skills and authenticated Streamable HTTP MCP, and the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart). Dashboard and HTML deck helpers need Python. A finished video needs Python plus an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome. The fifteen systems in the compatibility matrix are API candidates, not built-in connectors; workspace sync validates a proposal and has no destination writer of its own.

Start with the [public-beta guide](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md) and [installation](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/installation.md). Check the checksum manifest before installing.

---

## Apply only after

1. The doc update on `claude/kit-launch-20261119` is merged, so the linked `main` docs match this body.
2. The owner approves the release-body edit. Editing the body does not change the tag, assets or checksums; verify that after saving.
