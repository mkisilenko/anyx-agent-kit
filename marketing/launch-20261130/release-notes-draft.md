# Draft release notes for a new v1.0.0 release

**TLDR:** Proposed body for a **new** `v1.0.0` GitHub release. It is a draft: no tag or release is published, the final package is not yet rebuilt, and nothing may be published without the owner's explicit approval after the exact-source review and packaging checks. It does not edit, retag or replace the alpha.3 prerelease or its published checksums.

## Fill in at publication time

Replace each placeholder from actual results; leave none unfilled and invent none.

- `<SOURCE_SHA>`: the exact reviewed source commit of the tag.
- Test result: already filled below from the 30 November 2026 local run. Confirm it still matches `docs/validation.md`, and re-run if the final source differs from what was tested.
- Assets and checksum manifest: list only files that were actually built and inspected. The post-closure package must be rebuilt and checked first; no release asset is uploaded.

## Proposed body

---

**Anyx Agent Kit 1.0.0** (MIT, source `<SOURCE_SHA>`)

Eight agent skills that turn connected WhatsApp group context from Anyx into a brief you can check, with source references and the unknowns kept visible. From the same reviewed brief they can produce a local dashboard or HTML deck, a video composition for a local renderer, a sourced project-control review and an exact workspace change proposal for your approval.

**Start with one of two workflows**

- `anyx-team-catchup`: what changed, decisions confirmed or withdrawn, accepted next steps and open questions, with sources.
- `anyx-materials-review`: requested items, corrections, exact units and missing details, with a supplier-inquiry draft for review.

Both read an authenticated Anyx MCP connection and return drafts for you to review. The skills instruct the agent not to send or update anything; they do not restrict other tools in your host. Any external action needs a separate available tool and your approval for that specific action.

**What 1.0.0 is**

- The eight MIT skills, the original Anyx logo in the visual helpers, synthetic public examples and refreshed documentation, including a [getting-started guide](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/getting-started.md).
- A static dashboard is a local snapshot, not a live data connection. A sync proposal is not a destination integration. The fifteen systems in the compatibility matrix are API candidates, not built-in connectors.

**Requirements:** an eligible Anyx account with connected groups, a host that supports Agent Skills and authenticated Streamable HTTP MCP (see the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart)), and your chosen group, window and timezone. Dashboard and HTML deck helpers need Python. A finished video also needs an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome.

**Evidence, by date** (see [validation](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/validation.md))

- 17 November 2026, alpha.3: 69 local tests passed; all eight skills installed and invoked in a fresh Claude Code 2.1.319 project on an existing Windows machine.
- 18–19 November 2026: fresh consent completed on 18 November; authenticated reads in Claude Code 2.1.328 on 19 November recovered both expected synthetic messages, including a 98,502-byte message reassembled exactly from 65,535 + 32,967 byte chunks. One installed skill acquired the context; eight skill invocations produced reviewed drafts from it.
- 30 November 2026, v1.0.0 candidate (proposed, local): all eight skills passed the structure validator. The unittest run had 69 cases: 67 passed and two browser-dependent cases were skipped for lack of a local browser dependency path; a selected re-run of those two passed. So 69 unique cases passed, across the suite plus the re-run. This is local verification, not production or a fresh MCP authentication test. Source is the exact reviewed commit `<SOURCE_SHA>`.

**Not established:** real WhatsApp ingestion through this kit, a new machine or OS, all hosts, live CRM or other destination writes, direct OAuth wire fields, per-request deployment attestation, customer outcomes, traffic, indexing and language-model recommendations. These limit what is claimed; they are not prerequisites for trying the starters.

Check the checksum manifest before installing. The earlier alpha.3 prerelease is unchanged.

---

## Apply only after

1. The exact-source review and the actual packaging checks have passed on the final source.
2. The final preview is done and Michael has approved the tag and release.
3. The new tag and archives are created fresh, with the refreshed documentation. Alpha.3's tag, assets and checksums are not touched, and the published files are downloaded and verified afterwards.
