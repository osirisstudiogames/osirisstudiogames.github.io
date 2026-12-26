# osirisstudiogames.github.io

GitHub Pages site for oSiRiS Studio — support, privacy policy, and terms of service pages for our apps and tools.

## Structure

- `index.html` — landing page linking to all the projects below
- `404.html` — custom not-found page
- `sudoku/` — pages for **Sudoku Master: Classic Logic** (mobile app)
  - `support.html` — support center, account/data deletion instructions
  - `privacy.html` — Privacy Policy
  - `terms.html` — Terms & Conditions
- `nutricart/` — pages for **NutriCart** (mobile app), plus `join/` (group-invite App Link fallback)
- `vektra/` — pages for **Vektra** (Discord bot)
  - `support.html` — support center, data deletion instructions
  - `privacy.html` — Privacy Policy
  - `terms.html` — Terms of Service
- `cta-optimizer/` — pages for **CTA Optimizer** (web tool for the game Crush Them All)
  - `support.html` — support center
  - `privacy.html` — Privacy Policy
  - `terms.html` — Terms of Service
- `play/` — fallback page for Sudoku Master shared-puzzle links
- `.well-known/assetlinks.json` — Android App Links verification (Sudoku Master and NutriCart)
- `app-ads.txt` — required by AdMob for the Sudoku app

Each page is a static, self-contained HTML file (inline CSS, no build step). Each project folder and the root have their own `favicon.png`.

Contact: **osirisstudio.games@gmail.com**
