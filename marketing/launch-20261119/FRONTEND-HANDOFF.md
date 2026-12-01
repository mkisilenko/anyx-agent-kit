# Frontend handoff: proposed Agent Kit page

**TLDR:** Implementation brief for the existing Claude frontend writer in the organic-growth workstream, who keeps exclusive frontend ownership. Deferred until the current RC review and acceptance close. Then work from a fresh observation of `main` and production, on a separate launch branch and PR. Nothing here has been implemented, and the RC must not absorb these changes.

## Preconditions

| Item | Value |
| --- | --- |
| Verified RC reference | `fa3f104ac7b5007cfeae881673775e29c1199a17`. New RC changes after that are not independently accepted. |
| Verified main reference | `cd661784715ee2f5c15c6de83356f43447521270` |
| Reference copy used for this handoff | `site-routes.json` (checked 15-11-2026), `sprint-tokens.css`, `sprint-pages.css`, `render-sprint.ts`, `sprint-content.json` (dateModified 2026-11-18), `mcp-content.json`, `McpPublicPage.tsx`, `Header.tsx`, `Footer.tsx`, frontend `AGENTS.md`. `footer-links.ts`, `site-routes.ts`, the sprint page component and the prerender list were not in the copy. |
| Start condition | RC closed. Re-read every file above from the then-current `main` and recheck production. If they differ from this handoff, the fresh source wins. |
| Branch | One new branch and PR for this launch only. |
| Approval | Michael approves each merge and each deployment explicitly. A merge to `main` may deploy production. |
| Blog | The blog may live in a separate repository with its own owner. This PR does not touch blog URLs or canonicals. |

## 1. Route registry (`src/seo/site-routes.json`)

The registry is authoritative. Proposed additions, for the owner's final check:

```json
{ "key": "agentKit", "owner": "front", "language": "prefixed",
  "paths": { "en": "/en/agent-kit", "he": "/he/agent-kit" },
  "state": "planned", "prototype": "agent-kit",
  "note": "Agent Kit landing page. Proposed 19-11-2026. Not linkable before release." }
```

**Gating: same as `mcpHub`.** The registry rule is that a build without public MCP pages says nothing about MCP. The kit depends on Anyx MCP, so `agentKit` follows the existing `mcpHub` gate (`VITE_MCP_PUBLIC` is preview, beta or ga) and its existing owner's decisions about that gate. This handoff does not propose a new gate, mode or flag.

External links currently written by hand need registry entries, since sprint content links only through `{{route:key}}`:

| Proposed key | URL |
| --- | --- |
| `kit.release` | `https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3` |
| `kit.betaGuide` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/public-beta.md` |
| `kit.installation` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/installation.md` |
| `kit.validation` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/validation.md` |
| `kit.dashboard` | `https://github.com/mkisilenko/anyx-agent-kit/blob/v0.1.0-alpha.3/examples/rendered/dashboard.html` |
| `kit.deck` | `https://github.com/mkisilenko/anyx-agent-kit/blob/v0.1.0-alpha.3/examples/rendered/presentation.html` |
| `kit.video` | `https://github.com/mkisilenko/anyx-agent-kit/blob/v0.1.0-alpha.3/examples/rendered/video/project-update.mp4` |
| `kit.issues` | `https://github.com/mkisilenko/anyx-agent-kit/issues/new` |

All `owner: "external"`, `language: "single"`, `state: "live"`. Existing keys reused: `docsMcpQuickstart`, `pricing`. The `main` docs links must not go live before the kit doc update merges, because public `main` still shows the 17 November sign-in blocker.

**Do not link:** `mcpGuide.claudeCode` (unlisted draft), `mcpQuickstart` on the site (gated beta/ga), or any second MCP hub. Use `docsMcpQuickstart` as the current setup source.

## 2. Content (`src/seo/sprint-content.json`)

Add `pages.agentKit.en` and `pages.agentKit.he` with `title`, `description`, `heading` and `html`, using the exact copy in [website.en.md](website.en.md) and [website.he.md](website.he.md). The local design preview renders that copy; use its markup as a reference, not as source to paste.

- Links only as `{{route:key}}` or `{{route:key#anchor}}`.
- The page itself is gated like `mcpHub`; any link to it from an ungated page sits inside the existing `<!--gate:mcp-->` markers.
- Anchors: `how-it-works`, `first-uses`, `example`, `workflows`, `evidence`, `install`, `faq` on each language route (one language per page, so no `he-` prefix in production; the prefix exists only in the two-language preview).
- Set `dateModified` in the change that actually publishes the page.

## 3. Static SEO and prerender

- Build the static copy with `renderSprintBody('agentKit', lang, mode, 'main')` and the React page with tag `article`, as the existing sprint pages do, so crawler and visitor markup match.
- Head through the existing content-head path (`mountContentHead`, as in `McpPublicPage.tsx`): title, description, canonical (self), `hreflang` en/he and `x-default` to `/en/agent-kit`, structured data limited to what the existing content-head path already supports: a `WebPage`, plus a `SoftwareSourceCode` entity (`name`, `codeRepository` = the GitHub repository, `license` = MIT, `programmingLanguage` only if accurate) if that path can emit it without new framework code. No `offers` or price: MIT covers the kit code only and says nothing about Anyx service pricing. No ratings or review markup.
- Add to the prerender list, sitemap and `llms.txt` only when `state` is live for that language and mode. While planned or gated-closed: not built as linkable, not in sitemap or `llms.txt`.
- `<main lang dir class="anyx-sprint">` wrapper, with the app's `dark` class controlling theme.

## 4. Entry points (only after the route is linkable)

| Slot | Proposed change | Gate |
| --- | --- | --- |
| Learn, “What do you want to do?” rows | New row: “I want my AI agent to brief me from a group” → `agentKit`, with `docsMcpQuickstart` as secondary link. | `gate:mcp` + `gate:route:agentKit` |
| Learn, “Guides for real questions” | Optional row linking the existing supplier-inquiry article once it is in the registry. | `gate:mcp` |
| MCP hub, after “Which AI apps” or in the closing band | One link: “Use ready-made workflows: Anyx Agent Kit”. | Hub is already gated; add `gate:route:agentKit` |
| Footer, MCP connections or Resources column (`footer-links.ts`, read fresh) | One link to `agentKit`. | Same rule as the column |
| Header | No change. The single MCP/Routines slot stays as it is. | — |

The supplier-inquiry article is not in the registry copy. Its public paths are `/blog/whatsapp-mcp-materials-supplier-inquiry` (EN) and `/blog/he/whatsapp-mcp-materials-supplier-inquiry` (HE), `translationKey: "whatsapp-mcp-materials-supplier-inquiry"` in the blog source at `main` `06f0b69b935c622beb7c4c53447a35264639a377`. If the owner links it, add it as `blog.supplierInquiry` with `frozen: true` and recheck the paths against the then-current blog source.

## 5. Tokens and components

- Use `sprint-tokens.css` unchanged, and the existing `sprint-pages.css` classes: `hero`, `eyebrow`, `lead`, `ctas`, `btn-primary`, `btn-ghost`, `flow`/`step-card`, `steps`, `code`, `rows`/`row`, `callout`, `details.faq`, `band`, `tbl stack`.
- New, page-scoped classes needed (see the preview stylesheet): demo tabs, source-highlight state, copy-button feedback, workflow groups and the dated evidence list. Keep them under `.anyx-sprint` so the scope test passes.
- Light-theme issue in the shared stylesheet: `.callout b`, `.callout .t` and `.crumbs a:hover` use `#fff`, and `.code pre` uses `#e5e7eb`. They are unreadable on the light theme. Either use tokens there (a shared change with its own review) or override locally on this page.
- Cascade traps found in the preview's first browser pass (fixed there; check the same in production): a scoped `.anyx-sprint a { color: inherit }` outranks `.btn-primary` and dropped the primary CTA to about 1.05:1 (dark) and 1.87:1 (light); a scoped `.anyx-sprint p { margin: 0 }` removed `.lead` spacing; and any `display` rule on an element with the `hidden` attribute makes it visible again. Give button and lead rules at least the same scope as the generic rules, and measure CTA contrast in both themes.
- Below 767px, the shared `padding-top: 11rem` for the fixed header applies; the preview omits it because it has no app header.
- Logo: the header and footer use `/logo.png`. Confirm it is byte-identical to the original (SHA-256 `4b898fa294753d522b6a5c39475f0a430e01b5127cb0bfb39e208d29b80d3f43`, 1,303,035 bytes, 1024×1024). If it is not, use the original file; do not recolor, crop or flatten it. Show it with explicit `width`/`height` and `object-fit: contain`.

## 6. Interaction, media and accessibility

- **Progressive enhancement.** Static HTML shows all three example panels in order. A page effect turns them into tabs; no inline scripts.
- **Tabs.** `role="tablist"`/`tab`/`tabpanel`, `aria-selected`, roving `tabindex`, arrow keys mirrored in RTL, Home/End.
- **Source check.** Brief lines are buttons with `aria-pressed`; matching source rows get a visible non-color marker and a polite live-region announcement.
- **Copy.** `navigator.clipboard.writeText`, then a selection-based fallback; success or failure text in an `aria-live="polite"` element. No analytics on copy unless the owner adds an existing tracked component.
- **Video.** Link only, to the 17 November public MP4. No autoplay or embed by default. If embedded later: `preload="none"`, `controls`, a poster, and the brief as the text alternative (the video has no audio). Never use pilot media.
- **Example label.** “Illustrative example, synthetic data” stays visible on every tab and in the static copy.
- **Other.** Contrast from tokens in both themes; focus visible; targets at least 44px on touch; `prefers-reduced-motion` respected; status shown as text, not color only; no third-party requests on load.

## 7. Tests

- Registry: unique keys and paths; `agentKit` state per mode; no link to unlisted or closed-gate routes.
- Content: every `{{route:...}}` resolves in off, preview, beta and ga modes; closed gates leave no `agentKit` link anywhere.
- SEO: static `main` snapshot for EN and HE; title, description, canonical and hreflang; sitemap and `llms.txt` include or exclude the route by state.
- Styles: existing scope and contrast tests pass; new classes scoped.
- Browser, both languages × both themes at 390 and 1440 wide: no horizontal scroll, keyboard tab order, tab arrows in LTR and RTL, copy success and fallback, axe with no serious violations, zero network requests to other origins on load.
- Links: every external URL returns 200 at review time; GitHub `main` docs show the merged update.
- Blog: existing article URL and canonical unchanged.

## 8. Acceptance evidence for the PR

Record per the frontend `AGENTS.md` release handoff: originating thread, development owner, independent reviewer, test operator, exact reviewed commit, test results (passed/failed/skipped/not run), Preview URL and screenshots for EN/HE × dark/light × mobile/desktop, the approval reference for merge and deployment, deployed ID, verified SHA and domains, smoke results and remaining unknowns. Use UNKNOWN with a reason rather than inventing evidence.

Until all of that is complete, the page is proposed, the blog and social copy link the GitHub release and beta guide, and no copy claims the page exists.
