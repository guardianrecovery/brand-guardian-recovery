# HANDOFF.md

Session-to-session handoff log. **Read this at the start of every session** (after `CLAUDE.md`) to get up to speed.
**Update it at the end of every session** by adding a new entry at the top of the Session Log.

---

## Current State (keep this section current — overwrite, don't append)

**Last updated:** 2026-12-18

- **Hosting:** Cloudflare Workers (static assets), Guardian Recovery account (`693ba284ff035a8f489710a0d8025f6c`), worker `brand-guardian-recovery`, custom domain `brand.guardianrecovery.com`. Config in `wrangler.jsonc`; `workers.dev` and preview URLs are off. Deploy by hand with `npm run deploy` (needs `wrangler login`). Moved off the DigitalOcean server (`159.65.217.5`) on 2026-11-25; that server is untouched and can be retired. Rollback: recreate the proxied A record `brand` → `159.65.217.5` and remove the Worker custom domain.
- **CI/CD:** Workers Builds connected 2026-11-25 (Workers & Pages → `brand-guardian-recovery` → Settings → Builds): repo `guardianrecovery/brand-guardian-recovery`, branch `main`, root `/`, build `npm run build`, deploy `npx wrangler deploy`, build variable `NODE_VERSION=22`. Merging to `main` deploys to brand.guardianrecovery.com. Previews are on (`npx wrangler preview` for other branches), which uses build minutes; turn off in the Builds settings if unwanted.

- **App:** Single-file React/Vite SPA brand guide — logic lives in `src/App.jsx` (~5,000 lines).
- **Supporting modules:** `src/links.js` (download URLs, `LETTERHEAD` map, `toDirectDownload()`), `src/images.js`, `src/index.css`.
- **Assets:** Facility logos in `src/assets/logos/` (`fac-<slug>[-inv][-vert].svg`), graphics in `src/assets/graphics/`. Placeholder logos can be regenerated with `scripts/generate-logo-placeholders.mjs`.
- **Design docs:** `docs/superpowers/specs/` and `docs/superpowers/plans/`.
- **Completed features:** Letterhead downloads (general + per-facility) in Print & Collateral — see plan `docs/superpowers/plans/2026-06-01-letterhead-and-manifest.md`.
- **Known gaps / notes:**
  - `CLAUDE.md` says "no CSS files" but `src/index.css` exists; it also doesn't mention `links.js` / `images.js`. Update if it causes confusion.
  - No test suite; verify with `npm run build` and a browser check via `npm run dev`.
  - Node.js 22 (`C:\Program Files\nodejs`) was installed 2026-11-20. Shells opened before then won't have `node`/`npm` on PATH; `.claude/launch.json` calls `npm.cmd` by full path for the preview server.

### Gotchas
- **"Promote to live" is per-browser only.** `ReviewBlock` (`src/App.jsx`) stores live/review state in `localStorage` (`gr-review-live:<label>`). Promoting a block only affects the browser that clicked it — nothing is published for other viewers. Making content truly live requires a code change (e.g. removing the `ReviewBlock` wrapper). Current review-gated blocks: "Service line taglines", "Other Stationery".
- **Review PIN is visible in source.** `REVIEW_PIN` in `src/App.jsx` is hardcoded and client-side, separate from the `ExecGate` PIN. Neither is a security control.
- **`npm run lint` doesn't exist.** `package.json` has no `lint` script and ESLint isn't in its devDependencies, despite `eslint.config.js` and `CLAUDE.md`. `npm run build` is the only working check for now.
- **Stale copies in `public/`.** `public/app.jsx` is an old (~4,300-line) copy of `App.jsx` from the initial commit, and `public/assets/index-DICR2wke.js` is an old build bundle. Neither is the live source — edit `src/App.jsx`. They are still in the repo and in `dist/`, but `public/.assetsignore` keeps them out of the Cloudflare deploy (they fall through to the SPA `index.html`). Ask before deleting them.
- **Install dependencies first.** `node_modules` isn't present in a fresh checkout — run `npm install` before `npm run dev` / `build`. `npm install` rewrites `package-lock.json`; restore it (`git checkout -- package-lock.json`) unless a dependency change is intended.
- **Layout width rules live in the global `<style>` tag** in `src/App.jsx` (search `.mc p`). `.tx` caps text at 75ch; `.bx` makes a bordered box shrink to fit its content; `.row` (set by `Row()`) makes `.bx` children stack one per line. New boxes or text blocks need these classes to follow the same rules.
- **Copy lives in two places.** Brand copy in `src/App.jsx` is duplicated in the downloadable `public/assets/brand-guidelines-v2.md` (served via `GUIDE_MD` in `src/links.js`). Update both when changing copy.

### In Progress
- Nothing open. The 2026-12-18 changes (19 locations / seven states copy, 1140px content width) were merged to `main` via branch `copy-edits-2026-12-18`.
- See the handoff section "Executive Resources gate" at the bottom for the next task after that.

### Next Up / Backlog
- **Missing logo links** (`src/links.js` `LOGOS`): Virtual Counseling horizontal full-color Vector Print + Print; all Bishop Health (South Portland), Bishop Health - Bangor and Wisconsin lockups.
- **Service line icon artwork.** Tiles are hidden behind `SHOW_SERVICE_LINE_ICONS = false` in `src/App.jsx`. When real icons exist: replace the files in `src/assets/icons/` (`icon-sud`, `icon-mh`, `icon-adol`, `icon-virtual`), set the flag to `true`, restore the icon list in `brand-guidelines-v2.md`, and consider darkening the Mental Health / Adolescent tile titles (low contrast).

### Open Questions / Decisions Pending
- **Wisconsin rollout (Kenosha launches Jan 2027):** The site copy now says 19 locations across seven states (2026-12-18, user's call). Still missing: Wisconsin logo files (`fac-wisconsin*.svg`; the lockup card shows a text placeholder), letterhead links, and the `brand-guidelines-v2.md` facility lists. Open wording questions: (1) the Brand Story says "19 *in-person* facilities" but the boilerplates say "19 locations *including virtual*". This mismatch was already there at 18. (2) "Paid search across seven states" was changed for consistency, but Wisconsin hasn't launched yet.

---

## Session Log (newest first)

<!--
Template — copy this for each new session:

### YYYY-MM-DD — <short title>
**Goal:** what the session set out to do
**Changes:**
- `path/to/file` — what changed and why
**Decisions:** choices made and the reasoning
**Verification:** lint / build / browser check results
**Left unfinished / next steps:** anything the next session must pick up
-->

### 2026-12-18 — Facility count 19, state count 7; content width 1140px
**Also:** `src/App.jsx`: `<main className="mc">` now has `maxWidth: 1140`, which includes its 20px side padding. It stays left-aligned next to the sidebar (user's call; not centered). Measured at exactly 1140px in an 1800px viewport. Merged via PR from `copy-edits-2026-12-18`.

**Goal:** Change the site to 19 facilities and seven states ahead of the Kenosha, WI launch in Jan 2027.
**Changes:**
- `src/App.jsx` and `public/assets/brand-guidelines-v2.md`:
  - 18 → 19 in the Brand Story, the long/medium/short boilerplates and the Executive Resources facts table.
  - "Six states" → "seven states" in the Brand Story, Voice ("Inclusive, not generic"), the boilerplates, Digital (paid search) and the facts table.
  - Wisconsin / WI added to the state lists.
**Decisions:** The virtual counts ("five states", "five state-licensed virtual practices") were left as they are: they count virtual licensing, not facility states.
**Verification:** `npm run build` passes. On the dev server the page text has no "18 locations", "18 in-person" or "six states", and the new lines render.
**Left unfinished / next steps:** Push the branch and open a PR. Settle the wording questions under Open Questions.

### 2026-12-17 — Room for the consent and accessibility buttons in the sidebar
**Goal:** the privacy gateway (guardianrecovery/grn-privacy-gateway) is prepared to show the consent banner on brand.guardianrecovery.com. After a choice it leaves two small buttons at the bottom left, "Privacy choices" and the accessibility button, which covered "Markdown Version" and "Review Mode".
**Changes:**
- `src/App.jsx` — the desktop sidebar (`NavPanel`) keeps a clear 116px strip at the bottom (a bottom border in the sidebar's dark blue; a transparent one shows the background pattern); the phone menu overlay gets the same 116px as bottom padding.
**Verification:** `npm run build`; in Chrome behind a local copy of the gateway, window heights 700, 900 and 1100: no sidebar item is covered.
**Left unfinished / next steps:** merge (this deploys) only when the gateway change goes live; without it the strip is just empty space.

### 2026-12-07 — Master Brand icon download links; icon dropdown color
**Goal:** Wire up downloads for the three Master Brand icons and fix their yellow format dropdowns.
**Changes:**
- `src/links.js` — `ICONS` filled in for `sunrise`, `sunrise-gambodge`, `sunrise-frost` (all 5 formats each, Drive share links).
- `src/App.jsx` — Master Brand Icons no longer pass `ac={C.gam}` to `IconDownload`, so their dropdowns match the logo dropdowns (navy text, light border). Service-line icons still pass their accent color.
**Decisions:** Only the Master Brand icons were changed; service-line icon dropdowns keep their accent colors.
**Verification:** `npm run build` passes. In the browser, all 15 icon formats resolve to direct-download URLs, and every format dropdown on the page has the same color.
**Left unfinished / next steps:** Logo link audit (same session) found these gaps in `LOGOS`: `logo-virtual-counseling` (horizontal, full color) is missing `vector-print` and `print`; `fac-bishop-health*`, `fac-bishop-health-bangor*` and `fac-wisconsin*` have no links at all. Primary logos are complete.

### 2026-12-02 — Facility table columns aligned; Bishop Health (South Portland) added
**Goal:** Brand Architecture facility tables had different column positions per region (most visible on the new Wisconsin table).
**Changes:**
- `src/App.jsx` — `Tb` takes an optional `w` prop (array of column widths; switches the table to `table-layout: fixed`). New `FAC_COLS` (40% / 22% / 38%) passed to the five facility tables. Other tables unchanged.
- `src/App.jsx` and `public/assets/brand-guidelines-v2.md` — New England table: new row "Bishop Health", "South Portland, ME", "MH PHP, MH IOP, MH OP, Virtual Adol IOP", above Bishop Health - Bangor. No GR prefix (user's call). `FACS`: matching New England entry, `hasGRPrefix` false.
**Decisions:** User confirmed Bishop Health (South Portland) is separate from GR - Portland Psychiatry & Counseling, so that row stays. Location counts not changed.
**Verification:** `npm run build` passes; column positions measured identical across the five tables at 1500px and 390px widths.
**Left unfinished / next steps:** Review and merge the PR (merging deploys it live).

### 2026-12-01 — 4-across logo grid, dropdown heights, Wisconsin facility
**Goal:** UI edits on branch `ui-edits-2026-12-01`.
**Changes** (all `src/App.jsx`):
- `lg3` grid: new 4-column breakpoint at 1600px+ (3 at 1200px+, 2 default, 1 on phones).
- Format dropdowns in `LogoDownload`, `IconDownload` and `FacilityLockupCard` are 33px tall to match the Download button. `LogoGrid` toolbar row uses `alignItems: "stretch"` so the dropdown and filter chips are both 24px (dividers keep `alignSelf: "center"`).
- `REGIONS`: added "Wisconsin" (after New England). `FACS`: added "Wisconsin", Kenosha, WI, services copied from the Brand Architecture table.
- Facility Collateral `CollateralNav` now skips regions with no facilities — `SubCollateral` crashes on an empty item list.
**Decisions:** 1600px chosen for 4 across so cards stay about 300px wide next to the 290px sidebar.
**Verification:** `npm run build` passes. Browser: 4 columns at 1700px; all dropdown heights measured; every Wisconsin button clicked with no console errors. Lint not run (no lint setup).
**Left unfinished / next steps:** Review and merge the PR. Wisconsin logo files and letterhead are still needed.

### 2026-11-27 — Logo grid, STEM warning, pattern tiles, web and email examples
**Goal:** UI edits on branch `ui-edits-2026-11-27`.
**Changes** (all `src/App.jsx` unless noted):
- Logo grids (`lg3` class, user's change): primary, inverted and 2-column `LogoGrid` logos use a grid — 1 across on phones, 2 by default, 3 at 1200px+. `Row()` now accepts `className`.
- Typography: STEM "Never use…" sentence moved onto its own line in a yellow warning box nested in the STEM card. `brand-guidelines-v2.md` splits it into its own paragraph.
- Graphics > Brand Pattern: Frost tile gets a Sand (`C.san`) border; Frost and Glacier labels now Midnight (13.6:1 and 10.8:1; were gray, under 3:1).
- Digital > Website: `Cd` takes a new `ex` prop rendered below the text. `WebsiteExample` mini page (logo header, semibold Plex nav, Gambodge CTAs, DM Serif headline, rounded photo, pattern hero, service line accent cards).
- Digital > Email Marketing: `EmailExample` mini email after the text (centered logo, Midnight DM Serif headline, Eerie Plex body, Gambodge CTA, Cerulean service line divider, footer with website, phone (561) 623-3009, unsubscribe, disclaimer).
**Decisions:** Examples are visual only and not in `brand-guidelines-v2.md`. Example body text is smaller than the 15–17px spec so the mocks fit.
**Verification:** `npm run build` passes. Browser: desktop and 375px checked; no horizontal scroll.
**Left unfinished / next steps:** Review and merge PR #13 (merging deploys it live).

### 2026-11-25 — Migrate hosting to Cloudflare Workers
**Goal:** Move brand.guardianrecovery.com from the DigitalOcean server to the Guardian Recovery Cloudflare account, with CI/CD via Workers Builds.
**Changes:**
- `wrangler.jsonc` (new) — static assets from `./dist`, SPA fallback, account pinned (wrangler is logged in to three accounts), custom domain route, `workers_dev` and `preview_urls` off.
- `public/.assetsignore` (new) — `/app.jsx` and `/assets/index-DICR2wke.js` excluded from the deploy.
- `package.json` / `package-lock.json` — `wrangler` devDependency, `deploy` script.
- DNS — deleted the proxied A record `brand.guardianrecovery.com` → `159.65.217.5` (zone `962533e2644705254ff4daad42a25c56`, record `73ef1d9b66f16f01e7f1f0a76826cd3b`); Worker custom domain created by `wrangler deploy`.
- PR #9 merged. Deployed by hand with `npx wrangler deploy` from the branch.
**Decisions:** Workers with static assets, not Pages. Stale `public/` files excluded, not deleted (user: exclude if not needed). Cloudflare Access for the Executive Resources PIN goes on a path, not the whole site (user) — see the handoff section below.
**Verification:** `npm run build`, `wrangler deploy --dry-run`; live check: `/` 200 with the new bundle `index-cj8qUm9P.js`, `/assets/brand-guidelines-v2.md` 200 `text/markdown`, `/app.jsx` falls through to `index.html`, workers.dev URL 404.
**Left unfinished / next steps:** Retire the DigitalOcean server when ready. Executive Resources gate (below). Workers Builds was connected in the dashboard afterwards (the build-token step cannot be done through the API); first build from `main` succeeded and the site stayed up.

### 2026-11-24 — Callout boxes, Logo Misuse, phone fix
**Goal:** UI edits on branch `ui-edits-2026-11-24`.
**Changes:**
- `src/App.jsx` — Light Gambodge callout boxes (`C.gam + "1F"` fill, `C.gam + "66"` border, radius 10, `bx tx`) around three lines: Voice "Never: Addict…" (italic, Midnight), Voice "SEO exception…" and Logos "Never reproduce the logo…" (Cavern; was light gray, too faint on yellow).
- `src/App.jsx` — New "Logo Misuse" sub-section after the logo warning box: `LogoMisuse` grid (`.pg`, 3 across / 2 on phone) with 1 correct + 5 don't tiles (retyped in Georgia, skewed, rotated, drop shadow, off-palette recolor). Uses `gr-horizontal.svg?raw` inline via `grHorizontalSvg()`, which strips the white rect, crops the margin, and can swap colors. `DONT_RED` (#B3261E) is used only for the ✕ labels and is not a brand color.
- `src/App.jsx` — Phone spill fix: Typography type-scale rows (`.ts`) now wrap under 600px (label + spec on top, sample below). Page was 447px wide at 375px.
- `public/assets/brand-guidelines-v2.md` — Logo Misuse list added.
**Decisions:** Callout boxes are repeated inline styles, not a shared component (only three so far).
**Verification:** `npm run build` passes. Browser: desktop and 375px checked; no horizontal scroll at 375px.
**Left unfinished / next steps:** Merged as PR #8 (2026-11-24).

### 2026-11-23 — README rewritten for non-technical readers
**Goal:** Make `README.md` readable for staff, not just developers.
**Changes:**
- `README.md` — rewritten: what the guide is, who it's for, section-by-section overview, downloads, contact (marketing team), PIN caveat, then a short technical section for maintainers. Live URL brand.guardianrecovery.com. PIN value removed. Old file had a stray UTF-16 line appended; new file is plain UTF-8.
**Decisions:** User chose non-technical audience, team (not a person) as contact, PINs mentioned without values.
**Verification:** N/A (docs only).
**Left unfinished / next steps:** Not committed.

### 2026-11-23 — Service line icons hidden ("Coming soon")
**Goal:** Hide the stand-in service line icon tiles until real artwork exists (branch `iconography-updates-2026-11-23`).
**Changes:**
- `src/App.jsx` — Iconography: service line tiles wrapped in `SHOW_SERVICE_LINE_ICONS` (module-level flag, `false`). A "Coming soon" notice (Gambodge left border, `.bx`/`.tx`) shows instead. Tile code and icon files kept for when artwork arrives. "Condition and program sub-icons… V3" note unchanged.
- `public/assets/brand-guidelines-v2.md` — Service Line Icons list replaced with the same "Coming soon" text (app wins).
- `HANDOFF.md` — this entry; In Progress and Backlog updated.
**Decisions:** Hidden behind a flag instead of deleted, so turning the tiles back on is a one-line change.
**Verification:** `npm run build` passes. Browser: notice renders under Service Line Icons, tiles gone, Master Brand Icons unchanged.
**Left unfinished / next steps:** Review and merge the PR.

### 2026-11-23 — Wide layout: full-width main, capped text, fit-to-content boxes
**Goal:** UI updates on branch `ui-updates-2026-11-23`.
**Changes** (all `src/App.jsx`):
- `<main>`: removed `maxWidth: 800` (added `minWidth: 0`) so the content column fills the space right of the sidebar.
- Global style tag: `.mc p, .mc li, .mc blockquote, .mc .tx { max-width: 75ch }` keeps line length readable.
- `tx` class on text inside bordered boxes: `Cd` body, tagline explanation, three typography cards, Creative Request Portal.
- `bx` class (`width: fit-content; max-width: 100%`) on `Cd`, the blue tagline box, the typography cards and the Creative Request box. `row` class on `Row()` with `.row > .bx { flex: 0 0 100%; max-width: fit-content }` so row cards stack instead of going 2-up.
- Photography and Imagery: added "Photography in Practice" — a 6-tile placeholder grid (flat palette color + image icon + shot label) after Core Principles. Full column width, 3 across (`.pg` class; 2 across under 600px). Now filled with six photos from guardianrecovery.com in `src/assets/photos/practice/` (webp; placeholder still renders if a file is missing), each with a caption, plus a small note that these are the images currently in use. Labels changed: "Diverse portrait" → "Portrait", "Family moment" → "Peer conversation" (no family photo on the site). Skipped headshots, cutout program heroes, Instagram, and an AI-generated Immersion image. Not in `brand-guidelines-v2.md` (visual only).
- Color chips (`Sw`): text color now computed per swatch (`swInk`) — Midnight or white, black fallback for mid-tones; secondary lines softened but kept ≥4.5:1. All 30 chips pass AA (min 4.52). Removed the `light` prop. Service line cards in Color use darker title inks (Pacific 900, Sage 700).
- Iconography: `src/assets/icons/` was missing, so all 7 icons were broken. Added sunrise icons (rays + arc from `nav-logo.svg`; Prussian / Gambodge / Frost; Gambodge and Frost shown on Midnight) and service line icons (same sunrise in Cerulean, Pacific, Sage, Prussian — no separate artwork exists; replace files with real art if designed).
**Decisions:** Tables, grids and headings stay full width. User chose to leave the low-contrast Mental Health / Adolescent titles on the Iconography service line cards. Pull quotes (`Q`) run ~680px because of larger serif type; left as is.
**Verification:** `npm run build` passes. Browser at 1600px: no text wider than ~660px, boxes 623–881px with no large empty space, no horizontal scroll. At 375px nothing overflows.
**Left unfinished / next steps:** Merged as PR #4 (2026-11-23); branch deleted. Real service line icon artwork, if designed, replaces the sunrise stand-ins in `src/assets/icons/`.

### 2026-11-23 — Wisconsin added to Brand Architecture
**Goal:** Add Wisconsin and the Kenosha facility to the facility list (user request).
**Changes** (each in `src/App.jsx` and `public/assets/brand-guidelines-v2.md`):
- Brand Architecture: new "Wisconsin" heading and table after New England, one row: "GR - Wisconsin", "Kenosha, WI", "IOP, Virtual Detox (coming soon), Residential (coming soon)".
- `HANDOFF.md` — this entry; open question updated.
**Decisions:** Table only. `FACS`, `REGIONS`, location counts and "six states" copy left unchanged (copy already counts Kenosha as the 18th location; the state-count question is still open).
**Verification:** `npm run build` passes.
**Left unfinished / next steps:** PR opened for Marc to review before go-live. The live site is not auto-deployed from GitHub; it needs a build and upload after merge.

### 2026-11-20 → 2026-11-22 — Copy edits (Brand Story)
**Goal:** Copy updates on branch `copy-edits-2026-11-20`.
**Changes** (each in `src/App.jsx` and `public/assets/brand-guidelines-v2.md`):
- Location count: origin story "16 in-person facilities" → "18"; boilerplates (long/medium/short) and fact sheet "19 locations including virtual" → "18 locations including virtual".
- Origin story: "By 2019, expanded SUD offerings…" → "By 2019, Guardian Recovery expanded SUD offerings…".
- Origin story: "that treatment should be…" → "that the level and quality of treatment should be…".
- Origin story: "service lines added" → "service lines were added".
- Brand Promise: → "We provide the quality of care we would seek for ourselves or a loved one."
- `src/App.jsx` only: palette `C.mid` / `C.pru` swapped so Midnight = #083045 (deep blue, confirmed by user) and Prussian = #004860, matching the markdown. Changes every Midnight background/gradient on the site. Note: primary logo SVGs use #004860 as ink; inverted facility logos sit on #083045.
- `brand-guidelines-v2.md` only: Guardian Virtual launch year 2024 → 2022 (confirmed by user), moved into chronological order to match the app.
- **Virtual Counseling = five states** (FL, TX, NJ, ME, CO; confirmed by user). Both files: architecture table, Specialty Programs card, Virtual OP level of care, Appendices "States" (dropped "+ virtual in PA") and "Virtual" rows. Previously said seven (incl. NH, PA).
- **Full app ↔ markdown sync (rule: app wins).** `brand-guidelines-v2.md` rewritten to match the app: added hero intro/version/founder quote, 2025 regionalization line, app's "Today:" sentence, MH program wording, Specialty Program Logos, Shell swatch, Master Brand Icons intro, icon names, arch caption, Executive Resources item lists + V3 note (removed claim that talking points are "managed here"), Digital Meeting Backgrounds, Asset Hub Letterhead, Folder Booklet + Virtual in facility/regional collateral, app footer. Removed md-only content: New Pathway Paramus (not a current facility), Portland Addiction Center footnote, inverted-logo intro sentence, §15 Stationery and Print Ordering "Stationery" (letterhead lives in Asset Hub; envelopes/notecards are review-gated). Review-gated app content deliberately left out of the md.
- `HANDOFF.md` — this entry; Current State updated (Node install, copy-in-two-places gotcha, open questions).
**Decisions:** User chose "18 locations including virtual" (not 23) as the total for boilerplate/fact-sheet copy. Stale `public/app.jsx` and `public/assets/index-*.js` left untouched.
**Verification:** `npm run build` passes; each edit confirmed in the browser via `npm run dev`.
**Left unfinished / next steps:** Merged as PR #3. Resolve the open question above (Kenosha, WI).

### 2026-11-20 — Gotchas added
**Goal:** Capture non-obvious pitfalls found while surveying the repo.
**Changes:**
- `HANDOFF.md` — added "Gotchas" section (review-mode localStorage, review PIN, missing lint script, stale `public/` copies, `npm install`); dropped `npm run lint` from the verify note.
**Decisions:** Kept to gotchas only; general project facts (links.js/Drive, manifest docs, repo/version) intentionally left out.
**Verification:** N/A (docs only).
**Left unfinished / next steps:** None.

### 2026-11-20 — Handoff doc created
**Goal:** Set up a running handoff document for session continuity.
**Changes:**
- `HANDOFF.md` — created (this file).
- `CLAUDE.md` — added a pointer telling Claude to read and update `HANDOFF.md` each session.
**Decisions:** "Current State" is overwritten each session to stay short; "Session Log" is append-only, newest first.
**Verification:** N/A (docs only).
**Left unfinished / next steps:** None.


---

## Handoff: Executive Resources gate (Cloudflare Access)

**Goal:** Replace the client-side PIN on "Executive Resources" (and the review PIN) with a real access control. Done = anyone without access gets a Cloudflare Access login, not the content, and the gated content is not in the public JS bundle.

**State:** Scoped only, not started.
- `ExecGate` in `src/App.jsx` (~line 1773) compares input to a hardcoded PIN in the browser. Rendered in `<Sec id="exec" pn="III" t="Executive Resources">` (~line 5016). The unlocked content ships in the bundle to every visitor.
- `REVIEW_PIN` (~line 1530) and `ReviewBlock` (~line 1533) work the same way. It gates "Service line taglines" (~2683) and "Other Stationery" (~5325), and "promote to live" is per-browser `localStorage`. Not covered by this task unless Marc says so.
- The unlocked `ExecGate` content today is placeholder tiles only (Internal: Board Deck, Investor Deck, Meeting Templates, Reports; External: Executive Summary, Thought Leadership, Speaker Kit, Media Kit) plus a V3 note. No real confidential material is exposed yet.
- Marc's decision: put the PIN/gate in Cloudflare, in front of a path, not the whole site.
- Cloudflare Access protects URL paths. The app has none today (navigation is `scrollIntoView`), so a path-scoped Access app protects nothing until the gated content has its own path.

**Files touched:** none yet. Read: `src/App.jsx` (ExecGate, REVIEW_PIN, `<Sec id="exec">`).

**Changes:** none.

**Failures:** none.

**Next steps:**
1. Decide the shape with Marc: (a) a separate static page such as `/exec/` (own `exec/index.html` as a second Vite entry, or a second Worker route), or (b) client routing with the exec view code-split and served from `/exec/*`. Option (a) is simpler and keeps the main bundle free of exec content.
2. Move the gated content out of `App.jsx` into that page; the `exec` section in the main guide becomes a link to `/exec/` (keep the sidebar `SECS` entry working).
3. Remove `ExecGate` and its PIN from `src/App.jsx`; update `README.md` (it mentions the PIN caveat) and `public/assets/brand-guidelines-v2.md` if they mention it.
4. Create a Cloudflare Access application (Zero Trust, Guardian Recovery account) for `brand.guardianrecovery.com/exec*`, with an allow policy (Guardian Recovery email domain, or a named group). Marc must confirm who is allowed and the identity provider (one-time PIN by email works with no setup).
5. Verify: logged-out request to `/exec/` returns the Access login (302), the main page stays public, and `grep` of `dist/assets/*.js` finds no exec content.

**Decisions:** Access goes on a path, not the whole site (Marc, 2026-11-25). Treat the existing PINs as not secure; do not copy their values into docs or commits.

**Dead ends:** Putting Access in front of the current single-page app protects nothing, because exec content is in the shared JS bundle and there is no path to match.

**How to run/test:** `npm install`, `npm run dev` for local; `npm run build` to check; deploy with `npm run deploy` (wrangler logged in to the Guardian Recovery account, id in `wrangler.jsonc`) or let Workers Builds deploy on merge to `main`. Test Access with `curl -sI https://brand.guardianrecovery.com/exec/`.

**Open questions:**
- Who gets access (email domain, specific people)?
- Does the review PIN (`ReviewBlock`) get the same treatment, or stay as is?
- Is a separate `/exec/` page acceptable, or should it stay inside the single-page app?

---

## Handoff: Cloudflare Workers migration of brand.guardianrecovery.com

**Goal:** Host the brand guide on the Guardian Recovery Cloudflare account at brand.guardianrecovery.com, off the DigitalOcean server, with CI/CD from GitHub via Workers Builds. Done = site served by the Worker, merges to `main` deploy automatically, old server retired.

**State:** Migrated and live (2026-11-25). Only cleanup is left.
- Worker `brand-guardian-recovery`, account `693ba284ff035a8f489710a0d8025f6c` (wrangler is logged in to three accounts, so `account_id` is pinned in `wrangler.jsonc`). Zone `guardianrecovery.com` is `962533e2644705254ff4daad42a25c56`.
- Custom domain `brand.guardianrecovery.com` attached; `workers_dev` and `preview_urls` are off.
- Workers Builds connected by Marc in the dashboard: branch `main`, root `/`, build `npm run build`, deploy `npx wrangler deploy`, `NODE_VERSION=22`, auto-build on. Build for merge commit `b706fc8` succeeded.
- Marc's decisions: Workers (not Pages); stale `public/app.jsx` and `public/assets/index-DICR2wke.js` excluded from the deploy, not deleted; Access PIN goes on a path, not the whole site (separate task, see the Executive Resources gate section).
- Not checked: whether the old DigitalOcean server served anything other than the SPA (extra paths, redirects, other hostnames). I never inspected that server.

**Files touched:** `wrangler.jsonc`, `public/.assetsignore`, `package.json`, `package-lock.json`, `HANDOFF.md`. Read: `src/App.jsx`, `src/links.js`, `vite.config.js`, `index.html`, `public/`.

**Changes:** PRs #9 (deploy config) and #10 (HANDOFF) merged into `main`; `main` is at `b706fc8` and the working tree is clean. DNS: deleted the proxied A record `brand` → `159.65.217.5` (record id `73ef1d9b66f16f01e7f1f0a76826cd3b`). First deploy was by hand with `npx wrangler deploy`.

**Failures:** None blocking. The Workers Builds build token cannot be created through the Cloudflare API from Claude Code (needs an API token id and secret), so Marc connected the repo in the dashboard. Local `npm install` warned that `esbuild` and `workerd` install scripts were skipped (npm 11); `wrangler deploy` and `--dry-run` worked anyway, but `wrangler dev` may not.

**Next steps:**
1. Marc decides on previews: the dashboard turned them on (`npx wrangler preview` for non-`main` branches), which uses build minutes. Turn off in Settings → Builds if unwanted.
2. Retire the DigitalOcean server (`159.65.217.5`) once Marc is sure nothing else uses it. Check first for other sites or DNS records pointing at it.
3. Optional: delete the stale `public/` files (needs Marc's OK) and the `.assetsignore` entries with them.
4. Optional: update `CLAUDE.md` (it says `npm run lint` exists and "no CSS files"; neither is true, see HANDOFF.md gotchas) and add the deploy notes.
5. Executive Resources gate: separate section above.

**Decisions:** Workers with static assets because Cloudflare points new static sites there, and the account already runs about 70 Workers. Delete the A record and deploy right after, accepting a gap of seconds, because the custom-domain deploy fails while the record exists. `account_id` committed in `wrangler.jsonc` because it is not a secret and wrangler has several accounts.

**Dead ends:** Creating the Workers Builds build token through the API (needs a pre-made API token). Looking for an existing reusable build token: none visible to this login.

**How to run/test:** `npm install`, `npm run build`, `npx wrangler deploy --dry-run`, `npm run deploy` (needs `wrangler login`). Check the live site: `curl -s https://brand.guardianrecovery.com/ | grep -o 'assets/index-[^"]*js'` and `curl -sI https://brand.guardianrecovery.com/assets/brand-guidelines-v2.md`. Roll back: recreate the proxied A record `brand` → `159.65.217.5` and remove the Worker custom domain.

**Open questions:**
- Previews on or off?
- When can the DigitalOcean server be retired, and does anything else depend on it?
- Delete the stale `public/` files or keep excluding them?
- Host asset files in R2 (deferred by Marc, 2026-11-25)? Options: (a) downloads only, replacing the ~600 Google Drive URLs in `src/links.js` with R2 URLs on a public custom domain (Claude's recommendation); (b) all assets, UI images in `src/assets` included (little gain: they are already bundled and served from the edge, and `?raw` SVG imports must stay in the bundle); (c) stay as is. If yes: new bucket (none of the 11 existing ones fits), custom domain such as `assets.brand.guardianrecovery.com` (not `r2.dev`), upload with `wrangler r2 object put` or rclone, optional Cloudflare Access if some downloads must stay private.

