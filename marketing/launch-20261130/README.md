# Agent Kit stable launch package, 30 November 2026

**TLDR:** A dated writer-preparation record (30 November 2026) for the stable Anyx Agent Kit launch: one site section, one additive update to the existing supplier-inquiry article and one social slot, plus a frontend handoff, a claims register and a conditional release-notes draft. It describes the writer's preparation point only. Final source identity, package hashes and exact-head review belong to the coordinator's release record and the attached published release when one exists.

This package supersedes the [19 November package](../launch-20261119/README.md) for launch preparation. That folder stays unchanged as a dated record.

## Status

| Item | Writer-preparation snapshot, 30 November 2026 |
| --- | --- |
| Kit source | Manifest `1.0.0` and refreshed docs prepared on a local worktree from reviewed docs candidate `9f8e396`. The final source identity is recorded later by the coordinator. |
| Tests | Local: structure validator passed all eight skills; 69 unique cases passed (initial run 67 passed and 2 browser-dependent skipped, then those 2 passed in a selected re-run). Recorded in [validation](../../docs/validation.md). Separate from the alpha.3 tests of 17 November 2026. |
| Packaging | At the preparation point, before the MIT notices were added, nine first-pass ZIPs passed CRC and the eight per-skill ZIPs were byte-identical to alpha.3. Each skill distribution now contains an additional MIT `LICENSE` resource; runtime, helpers, SKILL.md instructions, brand assets, workflows and tests are unchanged. The new per-skill archives are expected to differ from alpha.3 only by that addition, and a fresh rebuild and check of contents, CRC, hashes and notice preservation is required before final review and release. It has not been recorded as passed here. Final commit, package and review identity belong to the coordinator's external release record. |
| Local QA | Private landing preview QA passed (EN/HE, dark/light, 390/1440, no JavaScript errors or external requests). Local preview only, not a deployment check. |
| Release boundary | The writer performed no v1.0.0 tag, release, publication or deployment. Any later release is identified by its own attached checksum manifest. [v0.1.0-alpha.3](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) (17 November 2026) is a historical published prerelease and is never retagged or modified. |
| Site | A local proposed v1.0 design preview exists in the private review workspace. Frontend implementation is separately in progress and not deployed; public availability is not established by the kit writer, who does not verify the frontend's final source. |
| Blog | One additive section per language for the existing article. Prepared; implementation is separately coordinated and no applied or live result is recorded here. |
| Social | Alternatives for one slot. Four private PNG exports were rendered on 30 November 2026 (LinkedIn English/Hebrew 1200×627; X English/Hebrew 1600×900) with dimension and child-bounds checks passed. They are prepared drafts, not published posts; the source card and PNGs are unchanged. |
| Video and deck | No new video or presentation was rendered at this snapshot. The public synthetic example (124-second MP4 of 17 November 2026) may be linked with that date. |

## Review order

1. [claims.json](claims.json): every claim with date, scope and permitted use.
2. Kit docs: [README](../../README.md), [getting started](../../docs/getting-started.md), [installation](../../docs/installation.md), [validation](../../docs/validation.md), [launch plan](../../docs/launch-plan.md).
3. [release-notes-draft.md](release-notes-draft.md): conditional text for a v1.0.0 release, for use only if and when one is published.
4. [website.en.md](website.en.md) and [website.he.md](website.he.md), checked against the local design preview.
5. [FRONTEND-HANDOFF.md](FRONTEND-HANDOFF.md) for the existing frontend writer.
6. [blog-update.en.md](blog-update.en.md) and [blog-update.he.md](blog-update.he.md).
7. [social.en.md](social.en.md) and [social.he.md](social.he.md): choose one language, one platform, one slot.

## Ownership

| Work | Owner | This package provides |
| --- | --- | --- |
| Kit docs, tag and release | Repository owner | Prepared source and release-notes draft. Commit, merge, tag and release need explicit approval. |
| Site section | Existing frontend workstream (exclusive frontend owner, on its own fresh base) | Content, design reference and handoff. No frontend change. |
| Existing article | Existing blog owner | Insertion blocks, to be checked against fresh source. |
| Social slot | Existing social owner | One slot's alternatives and visual instructions. |
| Tests, packaging, renders, review | Coordinator | The checks listed in the handoff to the coordinator. |
| Merge, deployment, publication | Michael | Explicit approval before each. |

## Allocation

One existing weekly source (the supplier-inquiry article) and at most three derivatives in total: the site section is one, the selected social post is one, and the third stays unallocated.

## Publication order (after approval and the real gates)

1. Exact-source review, packaging checks and final preview complete; Michael approves publication.
2. Merge the kit source and create the new `v1.0.0` tag and archives. Verify the published files.
3. The article update and the social post link the repository, then the release, until a landing route is actually deployed.
4. The landing route is linked only after its owner deploys it and confirms its registry and canonical entries.

## Public-safety note

Website, blog and social drafts use only the kit's public synthetic example (J42 and J21/J22/J25 from `examples/rendered/video/brief.json`) and the original logo. They contain no pilot messages, identifiers, accounts, private artifacts or machine paths.
