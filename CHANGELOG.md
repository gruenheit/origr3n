# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased]

---

## [v1.3.0] — Unified Bookmarklet (2026-12-12)

### Changed
- Bookmarklets: "Shaare link" and "Add Note" merged into one bookmarklet (selected text becomes the description; without a selection only the link is shared). Tracking and credential-like URL parameters (`utm_*`, `fbclid`, `token`, `sig` and similar) are removed before the URL is passed to Shaarli; the `#` fragment is kept.
- Favicon: additional inline SVG icon (sharp at any size); `favicon.ico` stays as fallback. The `#` at the end of the `data:` link keeps Shaarli from prefixing the theme path.

### Fixed
- Bookmarklet: opens its window before any dialog (pop-up blockers), keeps fragment routes intact and no longer cuts emoji in half. Editor: no layout shift when the web font loads (`font-display: optional` instead of `swap`).
- Bookmarklet: query parameters are no longer re-encoded when a secret one is removed (`;`, `~`, `%20` and flags without a value stay as they were); the Shaarli window drops its `opener` link to the shared page; description and title are capped by their encoded length (about 6000 bytes), so Cyrillic or CJK text no longer produces an address the server rejects (HTTP 414). Found by a code review; template rendered with Shaarli's RainTPL class before release.
- Bookmarklet: the filter for secret URL parameters missed camelCase names (`accessToken`, `clientSecret`) and compound keys (`x-api-key`, `google_api_key`, `user_pass`, `passwort`); it now splits camelCase, matches names ending in `apikey`/`accesskey`/`secretkey`/`privatekey` and knows `pass`, `passwort`, `kennwort`. Encoded names in the fragment (`#%74oken=`) are decoded before the check, and `user:password@` is removed from the shared address. Harmless names (`authorId`, `keyword`, `bypass`) stay. Found by a code review; template rendered with Shaarli's RainTPL class before release.

---

## [v1.2.3] — FAB Position Presets (2026-08-29)

### Added

- Right-click (desktop) or long-press (touch) on the green Add-Shaare FAB opens a 2×2
  corner picker (top/bottom × left/right). Choice persists per browser in `localStorage`;
  default position (bottom right) stays unchanged for everyone who never picks one.
- Weighed against two alternatives on a comparison page first (the original fixed FAB,
  a one-time hint overlay) before settling on repositioning presets — existing click
  behavior (`/admin/add-shaare`) and the `n` keyboard shortcut are untouched.

### Fixed

- JS cache-busting counter (`r=` in `page.footer.html`) was left unbumped after the change
  above — without it, the old `origr3n.js` kept being served. Bumped `r=29` → `r=30`.
- Deploy docs still pointed at a stale prod target (dockerbase); the instance actual
  visitors hit has run on Manitu (`8cy.de`, behind the gr3n.de redirect) since 2026-07-19.
  Deploy workflow corrected accordingly.

---

## [v1.2.2] — Bookmarklet & Add-Shaare Fixes (2026-07-11)

### Added

- `n` keyboard shortcut to jump straight to "Add shaare" (logged-in users only).

### Fixed

- Bookmarklet popup was too short, forcing a manual resize; enlarged to 1040×720.
- Broken `{t('...')}` template syntax on the batch add-link form left two labels ("Enter one URL per line", "Private") untranslated and visibly raw.

---

## [v1.2.1] — i18n Fixes (2026-07-08)

### Fixed

- Filter and "select links" header buttons had hardcoded German `aria-label`/`title` text, unlike every other custom UI string in the theme; both now follow `<html lang>` (DE/EN) via the existing JS i18n table, matching the theme-toggle and timeline buttons.
- Bumped the theme's manual JS cache-busting revision (`r=` query parameter) — without it, Cloudflare's edge cache kept serving the previous `origr3n.js` indefinitely after deploys, since the URL itself hadn't changed.

---

## [v1.2.0] — Keyboard Shortcuts & Combinable Search (2026-07-07)

### Added

- Legal notice and privacy policy pages for the showcase, linked in the footer (EN + DE).
- `t` and `d` keyboard shortcuts (open tag search, toggle timeline) alongside the existing `/`; the search overlay now shows the term and tag fields side by side so both can be combined in one query.
- `p` and `m` keyboard shortcuts (toggle "private only" filter, toggle multi-select) for logged-in users.
- Keyboard shortcuts help overlay, opened via `?` or a new "Keyboard shortcuts" footer link.
- Clear (×) button on every search field, including the tag-cloud and tag-list pages.

### Changed

- Replaced the default `favicon.ico` (glossy sphere, inherited from the Shaarli Material theme) with a flat green dot matching the theme's own brand mark.
- Desktop header icon buttons (`<button>` elements: theme toggle, timeline, filter, select) now share the same sizing/centering rule as the `<a>`-based icons, matching the pattern already used on mobile.

### Fixed

- Resolved a stuck GitHub Pages deployment.
- Removed legal-notice/privacy links accidentally hardcoded into the theme footer; moved to a site-specific plugin instead.
- Various copy-editing fixes in the German and English showcase text (punctuation, quotation marks).
- Awesomplete suggestion dropdown (dark-mode colors, left-aligned text, pointer arrow) now applies consistently to every search field instead of only the header overlay.
- Timeline toggle button label and date separators now fall back to English instead of German when the interface language is set to "auto" (the `lang` attribute is absent in that case).
- Configure-page toggle switches now center the knob precisely instead of being off by a pixel.
- Alert close (×) button: excluded it from a generic `[class*="alert-"]` notification style that unintentionally gave it padding, a colored left border and no dark-mode background; the success banner row is now vertically centered instead of top-aligned. A follow-up `!important` on that row's `display: flex` had also silently broken the click-to-dismiss handler (it overrides Shaarli's own non-`!important` `style.display = "none"`) — removed.
- Desktop theme-toggle button was missing a `title` tooltip, unlike every other header icon; added, and its label now follows `<html lang>` (DE/EN) via the theme's existing JS i18n table, matching the pattern already used for the timeline button.

---

## [v1.1.1] — Bugfix Release (2026-06-23)

### Added

- "Live instance" button on the showcase pages.

### Changed

- Refactored CSS custom properties and consolidated JS initialization into a single entry point.
- Revised showcase copy for clarity and accuracy (DE + EN).

### Fixed

- Visibility filter no longer loses search context when switching Private/Public.
- Filter panel pills and labels now respect browser language and visited-link styling.
- Fixed self-referential CSS custom properties for semantic colors.
- Fixed invisible link hover color inside card descriptions.
- Fixed asset path handling in `includes.html`.

### Security

- Replaced the Google Fonts CDN with locally bundled fonts.
- Escaped template outputs and removed internal hostnames from showcase pages.
- Added Subresource Integrity hashes for remaining CDN assets.

---

## [v1.1.0] — Timeline Feature (2026-06-17)

### Added

- Timeline view: day-separator dividers between link cards, toggled via a header icon, state persisted locally.

---

## [v1.0.0-pub] — GitHub Release (2026-06-17)

### Added

- Full i18n support (DE/EN) for templates and JS strings.
- `/` shortcut to open the search overlay.
- GitHub repository published with topics, labels, and release notes.

### Changed

- Search overlay selection highlight restyled.
- README rewritten in English.

### Security

- Removed internal hostnames and ports from design files and changelog history.

---

## [v1.0.0] — Initial Release (2026-06-16)

### Added

- Initial theme release: Deep Forest design language, dark/light mode, sticky header, search overlay, filter panel, timeline, select mode, tag cloud, markdown toolbar, full i18n support.

### Changed

- Minor CSS cleanup and light-mode refinements.

### Fixed

- Cross-browser layout fixes (Safari flex-wrap, mobile header/search overlay, footer band jumping, dual-search race condition, RainTPL image path rewriting).

---

*For earlier development history and iteration details, see the git log.*
