# Update to the existing supplier-inquiry article: English

**TLDR:** One additive section and one optional illustration for the existing article at `https://anyx.app/blog/whatsapp-mcp-materials-supplier-inquiry`. Not a new article. Mapped against the current MDX source from blog `main` `06f0b69b935c622beb7c4c53447a35264639a377` (`translationKey: "whatsapp-mcp-materials-supplier-inquiry"`, `lang: "en"`). The blog owner applies it after the kit docs merge. Nothing has been applied.

## Constraints

- Keep the URL, canonical, slug, `title`, `description`, `answer`, `publishDate: 2026-11-16`, `translationKey`, `takeaways` and `faq` unchanged. The source frontmatter has no `author` key; do not add one.
- Change `updatedDate` (currently `2026-11-16`) only on the day the change is actually published.
- Keep the frontmatter `cta` unchanged (`label: "Check the Anyx MCP setup"`, `href: "https://docs.anyx.app/developers/mcp-quickstart"`). The kit links go in the body block below, not in a second frontmatter CTA.
- Do not edit the article's own five-filter example: the `<ChatMock lang="en" title="Materials requests for the office" …>`, the J21/J22/J23 worksheet, the existing `<PromptCard>`, the `<Steps>` block or the sample supplier question.
- Link the GitHub release and beta guide. Do not link `/en/agent-kit` until that route is deployed; then the owner may swap the secondary link.
- No indexing, traffic, ROI, time-saved or AI-preference claims.

## Insertion points (exact literals in the current source)

| ID | Insert after | Insert before | Action |
| --- | --- | --- | --- |
| B1 | The paragraph beginning `Start with one group and one review. Ask the owner whether the packet made the next clarification easier to identify.` (last paragraph of `## How do you know the first review is good enough?`) | `## FAQ` | Insert the new section below |
| B2 (optional) | The end of the B1 section, after its CTA line | `## FAQ` | Insert the illustration only if the owner wants it; default is omit |

No body date or byline line exists in the source, so there is no separate "Updated" note in the body. The page's own `updatedDate` handling shows the change on publication.

## B1: new section

```mdx
## Can you run this review as a ready-made agent skill?

The steps above work with any compatible AI app connected to Anyx MCP. The [Anyx Agent Kit](https://github.com/mkisilenko/anyx-agent-kit) packages them as `anyx-materials-review`, one of eight open-source (MIT) agent skills. It keeps quantities by exact item, unit and job, keeps corrections and cancellations visible, lists what is missing, and prepares a supplier inquiry draft only when the messages support one. The result is a draft for your review. Anyx MCP is read-only; contacting a supplier needs a separate tool in your app and your approval for that action.

1. **Install the skill folder** in your agent host. In Claude Code that is `.claude/skills/anyx-materials-review/`.
2. **Connect Anyx MCP** with an account whose groups are already connected, using the [MCP quickstart](https://docs.anyx.app/developers/mcp-quickstart).
3. **Ask for one group and one time window** with the request below.

<PromptCard lang="en" title="Materials review with the Anyx Agent Kit" prompt="Use anyx-materials-review for GROUP_NAME for the last seven days, timezone TIMEZONE. Check Anyx status and select the matching returned group. Find actual material requests, corrections, cancellations and exact units. Show the latest supported quantities, missing details and sources. Prepare a supplier inquiry draft only if the information supports it. Do not invent a request when none appears, and do not send the draft." />

Check the result against its sources, especially the newest correction, before you use the draft. If no supported materials request was found in the reviewed window, that is the answer for that window only. It does not show stock or current need, so the purchase question stays open until someone checks them.

This kit pilot installed and ran the skills in a fresh Claude Code project on 17 November 2026. Fresh connection consent completed on 18 November, and on 19 November the skills read synthetic test messages through the authenticated connection in Claude Code 2.1.328. The pilot did not verify execution on other hosts.

The kit is in public beta. You need an Anyx account with connected groups and an agent host that supports Agent Skills and authenticated MCP. Catch-up and materials review need nothing else. Optional dashboard and HTML deck helpers need Python; video also needs an existing Hyperframes CLI, Node 22 or later, FFmpeg/FFprobe and Chrome.

[Download alpha.3 on GitHub](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) · [Read the beta guide](https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md)
```

Notes for the owner:

- The H2 is phrased as a question to match every other H2 in the article.
- `<PromptCard>` is the component the article already uses for copyable prompts. The `prompt` attribute contains no double quotes.
- `GROUP_NAME` and `TIMEZONE` are placeholders the reader replaces.

## B2: optional illustration (default: omit)

The kit's public example reuses the job numbers J21 and J22 with different quantities from the article's own scenario. Placing both on one page can read as a contradiction, so the default is to leave this out. If the owner includes it, keep the full label.

```mdx
> **Illustrative example from the kit (synthetic data).** A separate scenario from the kit's public example, 17 November 2026, 09:00–11:00. Its job numbers are unrelated to the jobs earlier in this article.
>
> | Job | Latest supported request | Missing | Sources |
> | --- | --- | --- | --- |
> | J21 | Four F20 pieces (corrected) | None noted | S4 |
> | J22 | Three F20 pieces | None noted | S5 |
> | J25 | Two F20 boxes | Pack size | S2 |
>
> In the same window, project J42 was on hold pending a revised signed scope. The review keeps that separate from the materials.
```

## Owner checklist

- [ ] Kit docs update merged to `main` before publishing (the online beta guide must not show the 17 November blocker as current).
- [ ] B1 inserted between the `Start with one group and one review.` paragraph and `## FAQ`; nothing else in the body changed.
- [ ] URL, canonical, `title`, `publishDate`, frontmatter `cta`, `takeaways`, `faq` and structured data unchanged; `updatedDate`/`dateModified` changed only on actual publication.
- [ ] `<PromptCard>` renders and copies correctly.
- [ ] Links return 200.
- [ ] If B2 is used, its illustrative label and "unrelated job numbers" sentence are kept.
