# Videosly AI — Codex automation handoff

Prepared: 2026-12-18. Source: read-only inspection of the signed-in Videosly interface. This document omits private account information, project titles, credentials, and generated media. No video or series was created, rendered, downloaded, deleted, shared, or posted during inspection.

## 1. Integration strategy: MCP first

Videosly advertises a remote MCP endpoint on its own Connectors screen:
- Dashboard: https://app.videosly.ai/videos
- Connector instructions: https://app.videosly.ai/connectors
- Remote MCP server: https://api.videosly.ai/mcp

Use the official connector instead of reverse-engineering undocumented endpoints or scraping private application state. The provider says its connection can support making/editing videos, checking progress, posting to social channels, library operations, and plan/usage queries. These are advertised capabilities, not verified MCP tool names or schemas. Authenticate, discover the available tools, and test them read-only before implementing. Do not presume a given operation or permission exists.

### Codex setup (local CLI / IDE / desktop, not the hosted web task)
OpenAI's current MCP guide: https://developers.openai.com/codex/mcp
For a terminal with Codex installed:
```sh
codex mcp add videosly --url https://api.videosly.ai/mcp
codex mcp list
codex mcp login videosly
```
Use the login command if OAuth authorization is needed; complete consent manually in the browser. The endpoint and vendor-provided instructions were observed, but setup against this account has not been tested.

Alternative local config:
```toml
[mcp_servers.videosly]
url = "https://api.videosly.ai/mcp"
```
Desktop/IDE: Settings / MCP servers / Add server / Streamable HTTP, enter the URL, save, restart, and Authenticate if offered. In ChatGPT web, use Plugins > Add > Add custom MCP where enabled; native web plugins are separate from a local Codex config. For hosted Codex, verify network access, supported connector configuration, and OAuth independently. Never commit credentials, tokens, cookies, OAuth redirects, or storage state.

### Initial read-only discovery
1. Inspect tool list and schemas after successful auth.
2. Identify read-only tools for library, video status, templates/options, and remaining plan/usage. Record actual names, parameters, capability gaps, and permission scopes in an ignored local file if it contains account data.
3. List first page of videos; map ID/title/status/type/date/pagination fields if exposed.
4. Inspect a selected completed item, without changing visibility, generating, editing or publishing.
5. Determine whether safe artifact download is supported and document outputs, expiry, and file formats; never write signed URLs to Git.
6. Implement only supported operations; prefer direct MCP responses over UI text. If MCP is unavailable, use the browser fallback below.

## 2. Observed application navigation
The sidebar is collapsible; accessible link labels may disappear when collapsed. Stable observed path anchors are useful in the fallback.
| Section | Observed path |
| --- | --- |
| Home | /home |
| New Video | /create/video |
| New Series | /create/series |
| Videos | /videos |
| Series | /series |
| Characters | /characters |
| Calendar | /calendar |
| Integrations | /connect |
| Connectors | /connectors |
| Tutorials | /tutorials |
| My Purchases | /purchases |

System theme and account menu are also present. Avoid interacting with purchase, account, and permission controls unless separately authorized. Integration-related pages must not be treated as auth grants.

## 3. Observed /videos interface
- Heading: All Videos (h2).
- Tabs: All, Single, Series (ARIA tab role).
- Search input placeholder: Search videos...
- A grid of cards: thumbnail with title alt text, title in an h3, status, relative timestamp, optional series marker titled Part of a series, a preview/play control, and an overflow menu.
- The inspected page displayed 15 completed items, with Page 1 of 15, Previous (disabled on first page), Next, and page-number buttons (e.g., Page 2). Pagination may vary.
- Completed item overflow menu: Edit, Preview, Download, Post, Download Thumbnail, Download Pictures (zip), Make Private, Delete.
- The menu options can depend on record status and visibility. Do not click Post, Make Private, Delete, or other state-changing controls by default.
- Exact file format of downloads was not tested. Use the actual filename and inspect type/size after download; do not infer format only from button labels.

### UI fallback locator examples (Playwright; validate against live DOM)
The following are *observed* selectors adapted into sample Playwright syntax. The browser automation implementation must run in a permitted authenticated browser, and only on the authorized user's own data. Use a normal interactive login; never copy a live session to a remote machine or bypass permissions.
```ts
const p = page;
await p.goto("https://app.videosly.ai/videos");
await p.getByRole("heading", { name: "All Videos", exact: true }).waitFor();
await p.getByRole("tab", { name: "All", exact: true }).click();
await p.getByPlaceholder("Search videos...").fill(query);
// Wait for the results to stabilize and confirm unique exact match.
const card = p.locator('[data-slot="context-menu-trigger"]').filter({
  has: p.getByRole("heading", { level: 3, name: exactTitle, exact: true })
});
if (await card.count() !== 1) throw new Error("Expected exactly one matching title");
await card.locator('[data-slot="dropdown-menu-trigger"]').click();
await p.getByRole("menuitem", { name: "Download", exact: true }).waitFor();
// Click Download and await the download event ONLY when the user requests this file.
```
Card elements and the overflow trigger have observed data-slot attributes as above. Prefer semantic locators to generated CSS classes or positions. Match duplicate titles by stable MCP ID when possible; without unique ID or differentiator, ask the operator. To enumerate pages, collect first-page rows, click Next while enabled, and stop on duplicate/unchanged pages or a safety limit.

## 4. Observed /create/video workflow
Heading: Video. Template filter categories: All, Stories, Religious, Educational, Inspirational, Lifestyle, Kids. Observed template examples: Whiteboard Explainer, Did You Know, Mystery File, History Unveiled, Kids Story, Life Lessons, Comedy Short, Motivation, Moral Story, Tech Breakdown, Travel Guide, Storybook, Space Secrets, Animal Facts, Myth Buster, Concept Explainer, Quiz, Biography, Book Summary, Guided Meditation, Folk Tale, How To, Company Story, Tech History, Business Case Study, and More templates. Actual catalog may change.

Composer:
- One contenteditable DIV (no observed aria-label, role, or placeholder attribute). The displayed hint is an example of a video prompt. Scope and require a unique visible editor; fill via supported user interaction and verify text afterward.
- Cast; Add character.
- Random template.
- Add a PDF or a script (file input exists; inspect accepted formats and limits before uploads).
- Language, Duration, Ratio, Style, Skill, Subtitles, Voice, Sound effects (SFX).
- Generate (initially disabled with empty prompt).

Confirmed ratio choices: Portrait 9:16 (short-form), Landscape 16:9 (web/video), Square 1:1 (feed).
Confirmed duration choices: Auto, approximately 30 sec, 1 min, 3 min, 5 min. These are approximate, not guaranteed exact runtime. Language, style, voice, skill, subtitles and SFX choice lists have not been enumerated.

Recommended automation sequence:
1. Validate input and desired output format before any external operation.
2. Choose a known supported template, prompt/script, optional cast, language, ratio, duration, style, voice, subtitles, SFX.
3. Verify visible configuration and if applicable a credit estimate; if unavailable, return unknown, not zero.
4. Present generation preview and explicit approval with quantity and budget or credit limit.
5. Submit exactly once after approval, persist returned unique job/project ID and timestamp, then monitor.
6. Mark completed only when the provider confirms completion; surface failures without retrying creation blindly. Download the requested output only after completion.

## 5. Observed /create/series workflow
Heading: Series. Same template catalog/filter layout and series theme editor. Composer exposes Cast, Add character, Language, Duration, Ratio, Style, Skill, Subtitles, Voice, Random template. Additional observed controls: 5 Episodes, Mons, Render Only. These were displayed values; other available options and exact scheduling semantics were not verified. Create series is initially disabled. Default planning mode should be render-only, without scheduling/posting unless the user requests it explicitly and confirms destinations/times/budget.

Do not automate a schedule until episode count, frequency, timezone, dates, credit ceiling and publication destinations have been verified. Distinguish render-only and publication. Treat series creation and scheduled posting as write operations.

## 6. Proposed implementation (not an existing Videosly API)
Build an adapter with capability discovery so workflows remain usable if the provider changes its schemas.

Suggested internal components:
- `providers/videosly/mcp-adapter` — authenticated, allowlisted remote calls; translate actual discovered schemas.
- `providers/videosly/browser-adapter` — optional supervised UI fallback; no hidden/private endpoints, login bypass, or raw credential export.
- `jobs` — persisted request manifest, unique idempotency key, approval state, submission timestamp and provider reference.
- `video-library` — read-only listing, filtering, exact lookup and status checks.
- `exports` — explicitly requested video/thumbnail/pictures export, sanitized filenames, type/size verification, collision-safe local paths.
- `approval` — review before paid rendering, series creation, editing, posting, deletions, visibility changes, or connector authorization.
- `audit` — redacted action logs without secrets, private media URLs, prompts or other unnecessary account data.

Proposed internal job manifest (example desired input, not remote parameter names):
```json
{
  "job_id": "local-unique-id",
  "operation": "create_video",
  "prompt": "Explain a basic scientific concept in clear language.",
  "template": "Concept Explainer",
  "language": "English",
  "ratio": "16:9",
  "duration_target": "3 minutes",
  "style": null,
  "voice": null,
  "subtitles": null,
  "sound_effects": null,
  "character_ids": [],
  "publish": false,
  "approved": false,
  "max_jobs": 1,
  "credit_limit": null
}
```
Null denotes unspecified. Do not silently replace an unsupported choice with another. Do not submit while approval is false or when a required budget is missing. Map each field to discovered tools, not invented endpoint parameters.

Local state machine: DRAFT → VALIDATED → AWAITING_APPROVAL → SUBMITTING → SUBMITTED → IN_PROGRESS → COMPLETED → EXPORTED. FAILED, CANCELLED and UNKNOWN outcomes are explicit. On ambiguous submit outcome, reconcile by provider ID/idempotency key before retrying. Stop if unable to reconcile.

Suggested distinct workflows:
- inventory: list/search completed and in-progress assets, identify series entries, show status.
- batch planning: import an approved manifest (CSV/JSON), validate per row and show totals without creating.
- single generation: after approval, create one video, record provider job identity, monitor status, optionally export.
- series: plan episodes and cadence, render only by default; separate publication approval.
- exports: select an exact video, download requested video/thumbnail/pictures ZIP; do not upload or redistribute elsewhere by default.
- publish: separate explicitly approved step with title/description/channel/time/timezone; verify outcome and never double-post.

Use bounded backoff and a maximum polling time appropriate for the provider, respecting rate limits. Do not log sensitive parameters. Store OAuth credentials via Codex's supported auth flow, never in Git or plaintext job manifests.

## 7. Test and acceptance plan
Phase A (read-only):
- Connect and discover actual tools; no write calls.
- List first page; filter single/series; match one exact item; verify completion metadata.
- Report capabilities versus observed UI, missing tools, account-scope limitations, and errors.
Phase B (dry-run):
- Validate one 16:9 ~3-minute test manifest and one 9:16 ~1-minute manifest. No remote write.
- Confirm unsupported options, duplicates, empty prompt, missing cost limits, expired auth and rate limiting fail safely.
Phase C (requires separate operator approval):
- Submit exactly one low-cost, non-publishing test; monitor job to completion; confirm returned ID and output; export only requested artifact.
- Simulate timeout after submission and prove duplicate creation is prevented.
- Test series only after separately authorizing count, timing, budget and render-only behavior.
- Posting and destructive operations are outside initial test scope.

Acceptance: actual discovered MCP schema documented, read-only inventory works, dry-run makes zero write calls, retries cannot silently create duplicate paid jobs, credentials never enter version control, and every paid or externally visible write requires review.

## 8. Codex task prompt
Read this handoff. First configure the Videosly official MCP server if it is not already connected, requesting the user's manual OAuth approval. Inspect actual tool schemas and perform read-only inventory. Build the adapter and manifest validator with dry-run as default, not an alternate unofficial API. Produce a capability report and tests before any generation. Do not render, post, delete, alter visibility, spend credits, or modify a live account until the operator approves the specific action. If MCP is unavailable, use the documented Playwright fallback only with a permitted authenticated user session. Keep all account data, tokens and media out of Git.

Sources: user-authorized Videosly UI inspection, /videos, /create/video, /create/series, /connectors; OpenAI Codex MCP guide (https://developers.openai.com/codex/mcp) and Docs MCP example (https://developers.openai.com/learn/docs-mcp). Not exercised: MCP auth or call schemas, rendering, downloading, payment, social posting, series scheduling, private API endpoints.
