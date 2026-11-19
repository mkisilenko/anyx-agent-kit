# Agent Kit launch review package, 19 November 2026

**TLDR:** Review drafts for one site section, one update to the existing supplier-inquiry article and one social slot, plus a frontend handoff and a claims register. Nothing here is published, scheduled, deployed or merged. Alpha.3 stays the current release; no new tag or archive is proposed.

## Status

| Item | Status on 19 November 2026 |
| --- | --- |
| Release | [v0.1.0-alpha.3](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3), published 17 November 2026, current. Assets verified by anonymous download on 19 November. |
| Kit documentation | Updated on local branch `claude/kit-launch-20261119` from source `1cef823`. Not pushed, not merged and not public. Public `main` still shows the 17 November OAuth blocker until this update merges. |
| Release body | Correction proposed in [release-notes-draft.md](release-notes-draft.md). The live release is unchanged. |
| Landing page | Content drafts plus a local design preview in the separate review workspace. Codex's final browser checks of the preview passed (EN/HE × dark/light × 390/1440). Not implemented in the site. Integration by the existing frontend owner waits for the current frontend RC to close. |
| Blog | One additive section per language for the existing article, mapped to exact headings in the blog MDX source at `main` `06f0b69`. Not applied. |
| Social | EN/HE and LinkedIn/X alternatives for one slot. Not sent or scheduled. Codex exported the four card PNGs (LinkedIn 1200×627, X 1600×900, EN/HE) as private review assets; they are not published and not part of any release archive. |
| Final source review | Independent final review pending, after the 19 November blog wording correction. Not yet approved. |
| Release archives | Kept as published. They contain the 17 November documentation; current guidance tells readers to use the online beta and validation guides for later evidence. No repackaging or version bump. |

## Review order

1. [claims.json](claims.json): every launch claim with its date, exact scope and whether it may be used publicly.
2. Kit docs: [README](../../README.md), [validation](../../docs/validation.md), [installation](../../docs/installation.md), [public beta](../../docs/public-beta.md), [launch plan](../../docs/launch-plan.md) and the [public-beta handoff](../public-beta/README.md).
3. [release-notes-draft.md](release-notes-draft.md): proposed text for the existing alpha.3 release body.
4. [website.en.md](website.en.md) and [website.he.md](website.he.md), checked against the local design preview.
5. [FRONTEND-HANDOFF.md](FRONTEND-HANDOFF.md) for the existing frontend writer.
6. [blog-update.en.md](blog-update.en.md) and [blog-update.he.md](blog-update.he.md).
7. [social.en.md](social.en.md) and [social.he.md](social.he.md): pick one language and one platform.

## Ownership

| Work | Owner | This package provides |
| --- | --- | --- |
| Kit docs and release body | Repository owner | Edited docs on the local branch and a proposed release-body correction. Push, merge and release edits need their own approval. |
| Site section | Existing Claude frontend writer in the organic-growth workstream, which keeps exclusive frontend ownership and comes first | Content, design reference and handoff. No frontend repository change. |
| Existing article | Existing blog owner | Insertion blocks. URL and canonical unchanged. |
| Social slot | Existing social owner | One slot's alternatives and visual instructions. Existing automations unchanged. |
| Checks and previews | Codex | Runs tests, captures previews and returns fixes to the writer. |
| Merge, deployment, publication | Michael | Explicit approval before each one. |

## Allocation

One existing weekly source (the supplier-inquiry article) and at most three derivatives in total across owners. The site section is one, the selected social post is one, and the third stays unallocated. The EN/HE and LinkedIn/X versions are alternatives for the same single post, not a queue.

## Publication order

1. Merge the kit doc update first, so public links no longer show the 17 November blocker.
2. Update the release body if approved.
3. The article update and social post link the GitHub release and the beta guide until a landing route is actually deployed.
4. The landing route is linked only after its owner deploys it and confirms the registry and canonical entries.

## Public-safety note

Website, blog and social drafts use only the kit's public synthetic example (J42 and J21/J22/J25 from `examples/rendered/video/brief.json`) and the original logo. They contain no pilot messages, identifiers, accounts, private artifacts or evidence paths. [FRONTEND-HANDOFF.md](FRONTEND-HANDOFF.md) describes the structure of the separate frontend repository; the owner decides whether it stays in this public repository or moves into the frontend PR.
