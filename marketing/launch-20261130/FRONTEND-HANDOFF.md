# Frontend handoff: proposed Agent Kit page (stable)

**TLDR:** Brief for the existing frontend writer, who exclusively owns real frontend implementation on their own fresh base. The organic-site MCP, Learn and connect work was released on 29 November 2026, so the earlier wait for its release candidate no longer applies. This handoff and the local design preview are reusable design inputs only. Nothing has been implemented, no frontend checkout was touched, and the page does not exist.

## Preconditions

| Item | Value |
| --- | --- |
| Start condition | Re-read the then-current `main`, production, route registry, shared stylesheet and the frontend `AGENTS.md` from your own fresh base. If they differ from this handoff, the fresh source wins. |
| Branch | One new branch and pull request for this launch only. |
| Approval | Michael approves each merge and each deployment explicitly. A merge to `main` may deploy production. |
| Kit state | The kit is prepared as `1.0.0` locally. No `v1.0.0` tag or release exists. Until one exists, the primary CTA links the repository; use no release or download link. |
| Blog | The blog may live in a separate repository with its own owner. This work does not touch blog URLs or canonicals. |
| Design reference | A local proposed v1.0 preview (HTML, CSS, JS, two locales, no network requests) in the private design workspace, plus its `social-card.html`. It renders the copy in [website.en.md](website.en.md) and [website.he.md](website.he.md). Use its markup as a reference, not as source to paste. |

## 1. Route registry

Proposed entry, for the owner's final check against the then-current registry shape:

```json
{ "key": "agentKit", "owner": "front", "language": "prefixed",
  "paths": { "en": "/en/agent-kit", "he": "/he/agent-kit" },
  "state": "planned", "prototype": "agent-kit",
  "note": "Agent Kit landing page. Proposed 30-11-2026. Not linkable before the owner approves it." }
```

Gating: re-read how the existing MCP hub is gated after the 29 November release and follow the same mechanism. This handoff proposes no new gate, mode or flag.

External links need registry entries if the content system links only through route keys:

| Proposed key | URL | When |
| --- | --- | --- |
| `kit.repo` | `https://github.com/mkisilenko/anyx-agent-kit` | Now (valid). |
| `kit.installation` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/installation.md` | Exists on `main`. |
| `kit.validation` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/validation.md` | Exists on `main`. |
| `kit.gettingStarted` | `https://github.com/mkisilenko/anyx-agent-kit/blob/main/docs/getting-started.md` | Only after the kit docs merge; does not exist on `main` yet. |
| `kit.release` | The `v1.0.0` release URL | Only after that release actually exists. Never point it at alpha.3 as the stable download. |
| `kit.dashboard`, `kit.deck`, `kit.video` | `https://github.com/mkisilenko/anyx-agent-kit/blob/v0.1.0-alpha.3/examples/rendered/` `dashboard.html`, `presentation.html`, `video/project-update.mp4` | Valid now. Label them as the 17 November 2026 examples. |
| `kit.issues` | `https://github.com/mkisilenko/anyx-agent-kit/issues/new` | Valid now. |

Existing keys reused where they exist: the Anyx MCP quickstart and pricing pages. Do not link unlisted drafts or closed-gate routes.

## 2. Content

Add EN and HE page content with title, description, heading and body using the exact copy of [website.en.md](website.en.md) and [website.he.md](website.he.md). Anchors per language route: `how-it-works`, `first-uses`, `example`, `workflows`, `evidence`, `install`, `faq` (no `he-` prefix in production; it exists only in the two-language preview). Set the modified date in the change that actually publishes the page.

Production copy must not contain machine paths, worktree names, commit identifiers other than public ones, or internal implementation details. Remove or replace the preview-only FAQ "Is v1.0 available yet?" and the local-preview strip and footer at publication.

## 3. Static SEO and prerender

- Build static and React markup from the same content path so crawler and visitor markup match.
- Head: title, description, self canonical, `hreflang` en/he and `x-default` to `/en/agent-kit`. Structured data only as far as the existing head path supports it: a web page and, if possible without new framework code, a software-source-code entity with the repository and MIT license. No `offers`, price, rating or review markup.
- Add to prerender, sitemap and `llms.txt` only when the route state is live for that language. While planned or closed: not built as linkable.
- `<main lang dir>` wrapper with the app's theme class controlling dark and light.

## 4. Entry points (only after the route is linkable)

Learn "What do you want to do?" row, an MCP hub link, and one footer link, each inside the existing gate markers. Header unchanged. Link the supplier-inquiry article only after confirming its paths in the then-current blog source.

## 5. Tokens, components and known traps

- Use the shared sprint tokens unchanged. The preview's page-scoped classes cover demo tabs, source highlighting, copy feedback, workflow groups, the dated evidence list and the hero quick-steps chips. Keep them under the page scope.
- The shared stylesheet hard-codes `#fff` and `#e5e7eb` in a few callout, crumb and code rules, which are unreadable on the light theme. Override locally or fix with tokens in a separate reviewed change.
- Cascade traps found in the preview: a scoped `a { color: inherit }` outranked `.btn-primary` and dropped CTA contrast; a scoped `p { margin: 0 }` removed `.lead` spacing; any `display` rule on an element with the `hidden` attribute makes it visible again. The preview fixes these with zero-specificity resets and a `[hidden]` override. Measure CTA contrast in both themes.
- Below 767px the shared fixed-header padding applies; the preview omits it because it has no app header.
- Logo: confirm the app's logo file is byte-identical to the original (SHA-256 `4b898fa294753d522b6a5c39475f0a430e01b5127cb0bfb39e208d29b80d3f43`, 1,303,035 bytes, 1024×1024). If not, use the original; never recolor, crop, flatten or recreate it. Use explicit width/height and `object-fit: contain`.

## 6. Interaction, media and accessibility

- **Progressive enhancement.** Static HTML shows all three example panels in order; a page effect turns them into tabs. No inline scripts.
- **Tabs.** `tablist`/`tab`/`tabpanel`, `aria-selected`, roving `tabindex`, arrow keys mirrored in RTL, Home/End.
- **Source check.** Brief lines are buttons with `aria-pressed`; matching source rows get a visible non-color marker and a polite live-region announcement.
- **Copy.** Clipboard API, then a selection-based fallback; success or failure text in a polite live region. No analytics on copy unless the owner adds an existing tracked component.
- **Video.** Link only, to the public 17 November 2026 MP4. No autoplay or embed by default. Never use pilot media. No new video was rendered for this launch.
- **Example label.** "Illustrative example, synthetic data" stays visible on every tab and in the static copy.
- **Other.** Contrast from tokens in both themes; visible focus; touch targets of at least 44px; `prefers-reduced-motion` respected; status shown as text, not color alone; no third-party requests on load.

## 7. Tests

- Registry: unique keys and paths; `agentKit` state per mode; no link to unlisted or closed-gate routes.
- Content: every route reference resolves in every mode; closed gates leave no `agentKit` link.
- SEO: static snapshots for EN and HE; title, description, canonical, hreflang; sitemap and `llms.txt` follow state.
- Styles: existing scope and contrast tests pass; new classes scoped.
- Browser: both languages × both themes at 390 and 1440 wide: no horizontal scroll, tab order, tab arrows in LTR and RTL, copy success and fallback, no serious axe violations, zero requests to other origins on load.
- Links: every external URL returns 200 at review time; the getting-started link only after the kit docs are on `main`.
- Blog: existing article URL and canonical unchanged.

## 8. Acceptance evidence for the pull request

Record per the frontend `AGENTS.md`: originating thread, development owner, independent reviewer, test operator, exact reviewed commit, test results (passed, failed, skipped, not run), Preview URL and screenshots for EN/HE × dark/light × mobile/desktop, the approval reference for merge and deployment, deployed ID, verified SHA and domains, smoke results and remaining unknowns. Use UNKNOWN with a reason rather than inventing evidence.

Until all of that is complete, the page is proposed, the blog and social copy link the repository, and no copy claims the page exists.
