# Validation evidence

**TLDR:** Alpha.3 passed 69 local tests and eight portable skill checks (17 November 2026). Fresh project installation invoked all eight skills in Claude Code 2.1.319 on an existing Windows machine (17 November). Fresh sign-in consent on that machine completed on 18 November. On 19 November, authenticated reads in native Claude Code 2.1.328 recovered synthetic test messages and reassembled one long Unicode message exactly from two chunks. Each scope below keeps its own date and limits.

## Stable v1.0.0 preparation note, 30 November 2026

The kit source was prepared as `1.0.0` on 30 November 2026 (manifest version and documentation, plus an MIT `LICENSE` resource added to each skill folder after independent review; no SKILL.md instruction, helper, runtime, test, brand-asset or workflow change was made). The 69 alpha.3 tests ran on 17 November 2026 and the authenticated synthetic pilot ran on 18–19 November 2026 against the alpha.3 kit; those results below are not relabeled as v1.0.0 results. The preparation checks are recorded in the next section as a dated snapshot. At that preparation boundary the writer had performed no v1.0.0 tag, release, publication or deployment. A stable release uses a new tag and newly packaged archives, and never alters alpha.3 or its published checksums. Source, review and package identity for a release belong to the coordinator's release record and the attached published release.

## Writer-preparation snapshot, 30 November 2026

This is a writer-preparation snapshot dated 30 November 2026, taken on the v1.0.0 preparation worktree based on `9f8e39615e73d012f42c94de04627fae4f9b13b6`, before the coordinator records final source identity, package hashes and exact-head independent review. Those later records belong to the coordinator's release record and the attached published release when one exists. These are local checks, not production, publication or a fresh MCP authentication test.

| Check | Observed result |
| --- | --- |
| Structure validator | Passed all eight skills. |
| Full unittest run | 69 cases in 25.491 seconds: 67 passed and two browser-dependent cases were skipped because this worktree had no local puppeteer dependency path. No code failures. |
| Selected browser/PDF/watchdog re-run | The two skipped cases passed in 4.592 seconds using an existing read-only public test dependency supplied through `ANYX_PRINT_PUPPETEER`. Nothing was installed or copied. |
| Unique case count | 69 unique cases passed across the suite plus the selected re-run. The initial run was not 69/69 without skips, and the two re-run cases are not additional distinct cases. |
| Unchanged baseline | The unchanged base `9f8e396` separately passed 69/69 in 43.168 seconds. It does not replace the split result above. |
| Private landing preview QA | Eight states (English and Hebrew, dark and light, 390 and 1440 pixel widths), six interaction checks, zero observed JavaScript errors and zero attempted external requests. The original logo hash was unchanged. This is local preview QA only: not proof of the real site's deployment, human screen-reader acceptance or every browser. |
| Social card exports | Four private PNG exports were rendered with exact dimensions and child-content bounds checks passed: LinkedIn English and Hebrew at 1200×627, X English and Hebrew at 1600×900. They are prepared assets, not published posts. |
| Packaging, first pass | At the preparation point, before the MIT notices were added, nine ZIPs passed CRC and the eight per-skill ZIPs were byte-identical to alpha.3. That is a dated preparation-stage observation, not a claim about final packages; no first-pass size or hash is recorded here as final. |
| Per-skill MIT notice | Each skill distribution now contains an additional MIT `LICENSE` resource, a copy of the root license, so Git folder copies and standalone ZIPs keep the copyright and permission notice. The new per-skill archives are expected to differ from alpha.3 only by that addition. A fresh rebuild and check of package contents, CRC, hashes and notice preservation is still required before the final source is reviewed or released; it has not been recorded as passed here. The published alpha.3 tag, assets and source package are unchanged historical snapshots. |
| Upstream documentation | The official MCP tools and quickstart pages were fetched on 30 November 2026; normalized hashes match the pinned sources, with no drift. This does not mean every client was newly tested. |

Runtime, helpers, SKILL.md instructions, tests, branding and workflows are unchanged; the only additions to skill folders are the MIT `LICENSE` resources. No new video or presentation render was made for this snapshot. Frontend implementation is separately in progress and not deployed; public availability is not established by the kit writer, and blog implementation is separately coordinated. No v1.0.0 tag, release, publication or deployment had been performed by the writer at this dated preparation boundary.

Everything from here to the end is dated evidence for the alpha.3 kit and its pilots, and stays as recorded.

Local and release checks were reviewed on 17 November 2026, Asia/Jerusalem. The authenticated-session and release-download sections were added on 19 November 2026. All shipped conversations, projects, external records and media demos are synthetic. Live-read evidence is summarized without group identities, message content, account details or private artifacts.

The owner authorized alpha.3 publication and public-beta preparation. The [alpha.3 prerelease](https://github.com/mkisilenko/anyx-agent-kit/releases/tag/v0.1.0-alpha.3) was published on 17 November 2026 at 23:31:36 Asia/Jerusalem from source `1cef82347deb1e369d38091b83fa2e9974c48ca1`. It is a prerelease and a historical published snapshot, not the stable kit.

## Release download check, 19 November 2026

At 13:17 Asia/Jerusalem, all ten alpha.3 release assets downloaded without signing in and matched their published sizes and SHA-256 values. All nine ZIP archives passed integrity checks. This confirms the published files. It does not publish or verify any later documentation change. The downloaded full-kit ZIP's SHA-256 (`ce6a5e4d270943be2c289330e630d89d2b03abecbde42ee2947650ca97b50adb`) matches the prepared archive exactly, so its `docs/public-beta.md` still shows the 17 November "OAuth blocked" row. The archives are kept unchanged as point-in-time copies; this online record carries the later connection evidence, and the [getting-started guide](getting-started.md) is the current onboarding.

## Authenticated native Claude Code session, 18 to 19 November 2026

| Check | Observed result |
| --- | --- |
| Host | The existing Windows machine used for the 17 November installation. Not a new machine or a new OS installation. The 19 November reads below ran in native Claude Code 2.1.328. |
| Sign-in | A fresh human consent and automatic browser completion were confirmed on 18 November. The 18 November run record places authentication and metadata in the original Claude Code 2.1.319 phase, followed by an update to 2.1.327; no 2.1.328 version is attached to the consent. The authenticated reads below ran on 19 November in 2.1.328 using that authenticated setup; no new sign-in on 19 November is claimed. The OAuth parameters (PKCE, state and callback port) were not inspected on the wire in this run. |
| Read result | Both expected synthetic messages were recovered. |
| Long text | A 98,502-byte Unicode message, including Hebrew, emoji and a late correction, was reassembled exactly from two chunks of 65,535 and 32,967 bytes. Its SHA-256 matched the expected value. |
| Installed skill acquisition | One installed `anyx-team-catchup` skill acquired its MCP context in that native session. |
| Workflow drafts | Eight real invocations of installed skills produced drafts from that freshly verified context. The coordinator reviewed those drafts after they were produced. They reused one acquisition and are not eight independent live reads. |
| Artifacts | Installed helpers generated a private dashboard, a six-slide HTML deck and a final 132-second MP4. The coordinator ran the rendering helpers; the restricted native model did not run every renderer on its own. These private outputs are not the public 124-second example and not a render for any later launch. |

The test data were synthetic fixtures held in the service database. This session therefore does not show real WhatsApp capture, onboarding on a new machine, kit execution on other hosts, customer activation, outcomes or writes to a CRM or other destination. Messages, identifiers, account details and private artifacts from this session are not published; only the aggregate results above are public. The public dashboard, deck and 124-second MP4 below remain the 17 November examples.

## Alpha.3 integration checks, 17 November 2026

This local revision integrates the independent review fixes onto branded source `8387975a5a45f5053afe1702fa8f8a16559424f5`. The original PNG, all four byte-identical asset copies, eight-skill structure and binary ZIP packaging are preserved.

| Layer | Observed result |
| --- | --- |
| Automated suite | 69 tests passed without skips: the 63 integrated alpha.3 cases plus six residual-review regressions. The original replay scenarios were not edited. |
| Input and time bounds | Malformed containers, rows and excessively nested JSON produce clean errors. Missing optional arrays normalize consistently. Evidence cutoff cannot precede the window start; known source timestamps cannot exceed it. A requested end after cutoff requires partial coverage. |
| Canonical action text and UTF-8 | Actions always render their validated title. Null/conflicting text aliases fail cleanly; an identical alias is accepted with identical output. The complete JSON, including nested metadata and keys, must encode as strict UTF-8 before any artifact API creates output. Actual CLI/API tests verify no partial output for lone high/low surrogates and preserve Hebrew plus literal/escaped paired emoji. |
| Sync structure | Approved state requires an authorization reference in either mode. Exact identifier, business-key, receipt and ledger-reference types and SHA-256 base format are checked. Validation still performs zero remote writes and does not authenticate grants or receipts. |
| Independent batches | The full ledger retains unknown outcomes. A separate independent execute batch preserves operation IDs, keys, bases and provenance; unresolved or unverified dependencies remain blocked. Live freshness and reconciliation remain executor responsibilities. |
| Video pacing | Visible text, including repeated brand/footer, receives a heuristic 20 Unicode codepoints per second with a four-second minimum. Default total limit is 180 seconds; an explicit 60-second limit rejects the 124-second demo before creating output. Rows, statuses, owners, deadlines, conditions and source markers are retained. |
| Actual PDF geometry | Existing local Chrome printed the independent Hebrew brief at initial viewports 390 and 1440. Six pages per run matched 1280×720 CSS pixels / 960×540 PDF points, with one logo image on each page. A deliberately stalled browser operation verified named timeouts and cleanup limited to its own test process tree. |
| New actual video | Hyperframes 0.9.61 rendered 124.000 seconds, 1280×720 H.264, 24 fps, 2,976 frames and no audio. This is a new alpha.3 render, rather than evidence reused from an earlier 40-second MP4. |
| Visual inspection | All ten actual video midpoint frames, dashboard at desktop/mobile and all ten deck slides at desktop/mobile were inspected. Original image bytes, visible branding, conditions and per-job material distinctions were retained, with no blocking clipping. Browser inspection observed no script errors or outbound attempts. |
| Current-source binding | Regeneration with the final validators produced byte-identical dashboard, deck and video composition HTML to the reviewed render inputs. |
| Imported tools | All eight reading references and installation guidance distinguish useful legacy core reads from long-text recovery requiring actually imported tools and returned references. Any truncation flag makes the affected field incomplete. |

The shipped demonstration is a synthetic group briefing: J42 decisions and scope are separate from J21/J22/J25 materials. Its three portable skill copies share that clarified example. Independent replay fixtures retain their separate scenario contexts. No live group identity, customer content, credentials or private pilot result was copied into public code or examples.

These automated and rendering checks are local. The browser check explicitly skips on a machine without its existing Node/Chrome/puppeteer-core/pypdf dependencies; it actually executed in this run. The pacing budget aids review and does not prove human reading speed. Sampling ten video frames is narrower than checking every frame. The local validator cannot establish live access, fresh remote state or write authority. Fresh project discovery and local long-text transport have separate evidence below. The 19 November authenticated session above covers hosted chunk recovery for synthetic fixtures on one host; destination writes remain open.


## Earlier scoped live-read evidence, before 18 November 2026

A bounded live read of synthetic messages passed through the core tools. A separate legacy long-text attempt returned a truncation marker without an available imported recovery tool/reference, so that field remained incomplete and coverage stayed partial.

An authorized text-read pilot was also verified on one existing host: frozen pagination, reverse rescan, direct lookup and search were checked for consistency over the retrieved records. Text was inline, so long-text chunk recovery was not exercised. Private sourced dashboard, deck and video artifacts were produced and inspected. Their records and artifacts are kept private and were not copied into the public examples. These checks do not establish complete WhatsApp capture, compatibility with every host, clean installation or destination writes.

## Fresh project installation, 17 November 2026

A new temporary Windows project received all eight alpha.3 skill ZIPs, with every extracted file compared against its archive. Claude Code 2.1.319 discovered and actually invoked all eight skills from those new `.claude/skills` paths. Nine referenced files were read. Three rendering skills invoked their installed helpers in four actual commands, including a saved dashboard request repeated with byte-identical output. The three HTML artifacts embedded the original PNG bytes. The installed video helper produced an explicitly unrendered 124-second composition; the separately rendered MP4 evidence above remains distinct.

The supported run used `--setting-sources project`, the existing CLI binary and subscription authentication. Existing managed settings and personal registry were present, but invocation base paths identified the new project copies. No personal skill installation was overwritten or credential copied. This proves a fresh project installation on the existing machine, not a fresh OS, account or every client. The `--restricted` diagnostic did not register project skills on that version and was not the passing route.

### Historical OAuth attempt, 17 November 2026

This was the status on 17 November 2026. It is kept as dated history and is no longer the current blocking status; see the [18 to 19 November session](#authenticated-native-claude-code-session-18-to-19-november-2026): fresh consent completed on 18 November, followed by authenticated reads in Claude Code 2.1.328 on 19 November. The published alpha.3 archives still contain the 17 November documentation.

A separate project-scoped Anyx OAuth connection was prepared for an authenticated run in the same fresh CLI. The user approved the project server, but the actual authorization request failed with `invalid_request`: its loopback redirect contained a callback port and Anyx rejected it as not matching the registered redirect URI. An anonymous validation probe accepted a portless localhost callback and rejected the observed callback with a port. Claude Code 2.1.319 kept an explicit `:80` when configured with callbackPort 80, and that form was also rejected. The client-only fixed-port attempt therefore did not resolve authentication. No consent, token, hosted long-text result or backend change is claimed. The [official Claude MCP authentication guide](https://code.claude.com/docs/en/mcp#authenticate-with-remote-mcp-servers) describes the normal flow; existing-host native access does not authenticate this new client automatically.

## Local long-text integration, 17 November 2026

Five selected integration tests passed over actual loopback HTTP MCP, REST and SQL using isolated synthetic data and PGlite 0.5.8. Backend source was pinned to `ff9047892982951e5e891c22386d492b80170e3c`; it is separate from the kit release revision and is not asserted to be the hosted version. Remote network access was blocked and no real credentials were supplied. Fifteen unrelated tests in that backend suite were intentionally unselected, not extra passes.

The checks reconstruct mixed Hebrew, emoji and CJK text from hundreds of kilobytes to over two megabytes, compare complete text and hashes, recover after an oversized-response error, exercise direct-lookup references, and reject altered references, cross-credential use, expired snapshots and changed source text. References are issued only for fields larger than 16,384 UTF-8 bytes; there is no force-reference argument.

As of 17 November, the then-authorized native live group returned only inline text, so its completed read could not prove a successful hosted chunk call. A legacy Reviewer connection imported only the core tools and its truncated field stayed incomplete. Hosted long-text recovery requires an updated connection, an actual returned reference and the same credential throughout. The 19 November session above met those conditions for one synthetic message on one host.

## Historical test scopes

| Earlier scope | Recorded result |
| --- | --- |
| Isolated pre-branding review candidate | 53 tests passed in that separate candidate; this was not the branded integration or a live MCP test. |
| Alpha.2 branding baseline | 36 tests passed, described below. |
| Integrated alpha.3 source `5d6abe95744ceaef648d691f1442d1ea340ec051` | 63 tests passed before the six canonical-alias/Unicode residual tests were added. |

These are separate snapshots. The current result is 69, rather than their sum.

## Historical alpha.2 branding checks

Version `0.1.0-alpha.2` was a branding update. The validation and timing changes below were not included in that earlier version.

| Layer | Observed result |
| --- | --- |
| Automated suite | 36 tests passed: 32 existing cases plus four dedicated branding tests. |
| Original asset | Canonical PNG and all three skill copies match SHA-256 `4b898fa294753d522b6a5c39475f0a430e01b5127cb0bfb39e208d29b80d3f43`, 1,303,035 bytes each. |
| Actual output image | Each skill was unpacked from its ZIP and run from an unrelated working directory. Independently decoded PNG data URIs match the original bytes. There is one persistent logo in each HTML document, with proportional contain sizing. |
| Binary packaging | Extracted PNGs from three skill ZIPs and the full-kit ZIP match the original. Full-kit branding guidance is included. Existing archive reproducibility and private-state exclusion checks passed. |
| Image policy | Dashboard CSP permits `data:` images without remote image origins. Existing escaping and source-registry checks passed with only the trusted logo image allowed. |
| Portable structure | Eight skills passed frontmatter and self-contained-reference checks. |
| Regenerated public examples | Dashboard and all ten HTML slides opened in local Chrome at desktop and mobile widths. The original image loaded and remained visible with contain sizing. A local Chrome print produced ten PDF pages with the logo on every page, also inspected after rasterization. |
| Branded MP4 | The public video example was rendered again: H.264, 1280x720, 24fps, 40 seconds, no audio. Ten frames sampled at each scene midpoint showed the original logo without cropping or distortion. |

All examples are synthetic and English. This branding QA used local Chrome and sampled video frames. It does not establish other browser behavior, every video frame, general caption readability or live MCP behavior. The pre-existing four-second scene timing is unchanged in this branding-only release. No live Anyx or destination records were read for these checks.

## Historical alpha.1 evidence

The evidence below predates the original-logo integration. Its 32-test count, five workflow cases and rendering observations describe alpha.1, rather than extra alpha.2 checks.

| Layer | Observed result |
| --- | --- |
| Portable skills | Eight self-contained folders passed skill-creator validation and package reference checks. |
| Automated suite | 32 tests passed, covering replay, UTF-8, archives, source-backed briefs, escaping, credential URLs, provenance, rendering limits and sync-plan preconditions. |
| Independent workflows | Five reviewed Hebrew results: catch-up, materials, decision log, project control and workspace sync. |
| Dashboard | Generated offline HTML opened in Chrome. Layout, evidence and status filtering were observed. |
| Presentation | Ten-slide HTML deck opened in Chrome. Cover, content navigation and source readability were observed. No PPTX was produced. |
| Video | Hyperframes 0.9.61 rendered H.264 at 1280x720, 24fps, 40 seconds, without audio. FFprobe verified the stream. Opening, middle and closing frames were inspected. |
| Hebrew | UI labels, unknown fields and lossless source-registry round-trip passed focused checks. A Hebrew composition was generated. The MP4 inspected here is English. |
| Public source baseline | Two reviewed MCP documentation files are pinned by hashes in upstream-sources.json. |

The video runtime used Node 22.17.0, Hyperframes 0.9.61, Chrome and private FFmpeg/FFprobe paths. Runtime executables and node_modules are excluded from source control and archives. No paid media generation was used. External tools keep their own licenses.

Hyperframes lint reported zero errors and 11 nonblocking editor-structure warnings. These recommend more sub-compositions for editing. The render used strict errors and no best-effort capture fallback. Every new real brief still needs its own visual inspection.

## Historical synthetic workflow checks

Catch-up completed pages and three UTF-8 chunks, retaining the difference between a reported reassignment and an accepted commitment. Materials kept corrections, cancellations, exact units and missing fields. Decision log preserved conditional and withdrawn approvals.

Project control completed an empty continuation page and kept the work hold, CRM signature evidence, accepted supplier check, failing CI and missing deployment distinct. Sync reconciled a prior timeout from an operation-specific simulated audit receipt without retrying, then held a proposal affected by a concurrent human edit. The existing scoped policy remained valid.

The five cases used 26 simulated Anyx calls. No live Anyx account or customer records were read. Destination observations were fictional supplied records. Fixed fixtures do not establish actual transport, expiry, capture completeness, transaction or server-idempotency behavior.

## Remaining verification

- Real WhatsApp capture through this kit, onboarding on a new machine, kit execution on other hosts, and other accounts. This kit pilot did not verify other hosts; it makes no statement about separate Anyx client testing outside the kit. The 19 November authenticated session used synthetic database fixtures in Claude Code 2.1.328 on the existing Windows machine.
- Independent live reads per workflow. The eight 19 November drafts reused one verified acquisition.
- Model-driven rendering end to end. In the 19 November session the coordinator ran the rendering helpers.
- Actual destination connections. The 15 systems in systems-compatibility.md are API/mapping candidates, not fifteen implemented authenticated integrations.
- Native presentation formats. The portable helper creates HTML slides; other formats require a real host backend.
- Fresh remote versions and user authority. The sync helper validates plan structure and performs no remote writes.
- New real output quality. A prepared composition is not an MP4, and local HTML has no live data connection.
- Search indexing, traffic, useful customer activation, outcomes and model recommendations.

## Reproduce

Run `python tools/validate_kit.py`, `python -B -m unittest discover -s tests` and `python tools/build_skill_zips.py`. The generated manifest records per-artifact SHA-256 values. Archives normalize text line endings and exclude private validation state and runtime dependencies.

Optional `python tools/check_upstream.py --check` reads bounded public sources and never rewrites instructions. Original test traces remain in ignored .validation folders. Public examples are labeled synthetic.

