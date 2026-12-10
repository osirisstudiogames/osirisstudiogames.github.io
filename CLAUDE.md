# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Static GitHub Pages site (`osirisstudiogames.github.io`) hosting support/legal pages for oSiRiS Studio's apps. No build step, no dependencies, no tests — every page is a self-contained HTML file with inline CSS, served as-is by GitHub Pages from `main`.

## Commands

None. Preview changes by opening the HTML file directly in a browser (or a local static server); commit and push to `main` to publish — GitHub Pages serves the branch directly.

## Structure

- `index.html` — landing page, links to both apps below.
- `404.html` — custom not-found page.
- `sudoku/` — pages for **Sudoku Master: Classic Logic** (mobile app): `support.html`, `privacy.html`, `terms.html`.
- `nutricart/` — pages for **NutriCart** (mobile app): `support.html`, `privacy.html`, `terms.html`, plus `join/index.html` (fallback for group-invite App Links, `/nutricart/join/?code=...`, same role as `play/`).
- `vektra/` — pages for **Vektra** (Discord bot): `support.html`, `privacy.html`, `terms.html`.
- `cta-optimizer/` — pages for **CTA Optimizer** (web tool for the game Crush Them All, hosted at `guille87.github.io/cta-optimizer/`): `support.html`, `privacy.html`, `terms.html`. The tool's UI is in Spanish, so these pages quote its Spanish button names with the English meaning in brackets.
- `play/` — fallback landing page for Sudoku Master's shared-puzzle deep links (see "Android App Links" below).
- `.well-known/assetlinks.json` — Digital Asset Links file backing the Android App Link verification for `play/` (see below).
- `app-ads.txt` — required at the root by AdMob for the Sudoku app; do not move.
- `.nojekyll` — disables Jekyll processing; required so GitHub Pages serves `.well-known/assetlinks.json` (a dot-directory) as-is instead of ignoring it.
- `favicon.png` in the root and in each app folder (`sudoku/favicon.png`, `vektra/favicon.png`) — every page's `<link rel="icon">`/`apple-touch-icon`/`og:image` points at the favicon in its own folder, so a new page must live inside the right folder to pick up the correct icon without extra config.

## Conventions across pages

- Every page repeats the same inline `<style>` block (no shared stylesheet) — when tweaking shared look and feel (colors, fonts, footer style), edit each page individually; there's no single source of truth to change once.
- Every page carries the full meta-tag set: `favicon`, `apple-touch-icon`, `theme-color` (`#1a73e8`, the accent blue used for links/headers everywhere — keep new pages consistent with it), `description`, and Open Graph (`og:type`, `og:title`, `og:description`, `og:url`, `og:image`) + `twitter:card`. Copy this block from a sibling page in the same folder rather than reinventing it, and update the `og:url`/`og:title`/`og:description` values for the new page.
- Footers cross-link the sibling pages in the same folder plus `../index.html`; keep that pattern when adding a page so navigation stays consistent.
- Each app's `support.html` documents that app's account/data-deletion flow — required by app store / platform verification (Google Play data safety, Discord app verification). If a new data-collecting feature is added to either app, its `privacy.html` and `support.html` need a corresponding update.
- Contact email across all pages is `osirisstudio.games@gmail.com` (not the personal account email) — keep it consistent.

## External dependencies on exact URLs

Several pages' URLs are registered in external systems and must not be moved/renamed without updating those systems first:
- `sudoku/support.html`, `sudoku/privacy.html`, `sudoku/terms.html` — linked from Google Play Console (data safety / account deletion).
- `nutricart/support.html`, `nutricart/privacy.html`, `nutricart/terms.html` — linked from Google Play Console; `nutricart/join/` is hardcoded in NutriCart's `AndroidManifest.xml` (`pathPrefix="/nutricart/join"`) and needs its own entry in `.well-known/assetlinks.json`.
- `vektra/support.html`, `vektra/privacy.html`, `vektra/terms.html` — linked from the Discord Developer Portal (app verification for Monetization).
- `cta-optimizer/privacy.html`, `cta-optimizer/terms.html` — linked from the Google Auth Platform branding page (Sign in with Google for CTA Optimizer).
- `.well-known/assetlinks.json` and `play/` — the exact paths `https://osirisstudiogames.github.io/.well-known/assetlinks.json` and `https://osirisstudiogames.github.io/play/` are hardcoded in the Sudoku Master Android app (`AndroidManifest.xml`'s App Link intent-filter and `ShareBoardImageHelper`'s share URL, in the separate `SudokuMasterClassicLogicPuzzle` repo). Moving either path breaks shared-puzzle links and App Link verification until the app is updated to match.

Changing any of these paths requires updating the corresponding external console afterward.

## Android App Links (`play/` + `.well-known/assetlinks.json`)

Sudoku Master lets players share a specific puzzle as a link:
`https://osirisstudiogames.github.io/play/?p=<81-digit initial board>&s=<81-digit solution>&d=<difficulty key>`.

- `.well-known/assetlinks.json` declares that `com.osirisstudio.sudokumaster`, signed with a specific SHA-256 cert fingerprint, is allowed to handle this domain — this is what lets Android open the app directly (verified App Link) instead of the browser. The fingerprint must be **Play Console's "App signing key certificate"** (Setup → App integrity), not the upload key — a local debug/release build will never verify against it. If that signing key is ever rotated, this file's fingerprint needs updating or verification silently starts failing.
- `play/index.html` is what's shown only when the App Link doesn't resolve to the app (not installed, or verification hasn't completed on that device) — a static bilingual (ES/EN) fallback with a Play Store link and an "I already have the app" button. That button uses an `intent://` URL (not a plain re-navigation to the same `https://` URL) because Chrome does not reliably re-trigger app-link resolution for a same-tab link click — `intent://` explicitly asks Android to launch the package, with `browser_fallback_url` back to this same page if it's not installed.
- Verify a deployment with `curl -I https://osirisstudiogames.github.io/.well-known/assetlinks.json` (expect `200`, `content-type: application/json`, no redirects) and, on a device with the app installed, `adb shell pm get-app-links com.osirisstudio.sudokumaster`.
