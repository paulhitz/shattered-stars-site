# Shattered Stars — Brochure Site

The public marketing/brochure site for [Shattered Stars](https://github.com/paulhitz/shattered-stars),
hosted via GitHub Pages. Plain HTML/CSS, no build step, no dependencies.

Live at: `https://paulhitz.com/shattered-stars-site/`. GitHub Pages is enabled (source: `main`,
HTTPS enforced) — the `github.io` URL for this repo now 301-redirects to that address, because
`paulhitz.github.io` has a custom domain configured and GitHub Pages applies it to every
project site under the account automatically.

## Why this exists

Shattered Stars is released on the Apple App Store:
[apps.apple.com/app/id6796014971](https://apps.apple.com/app/id6796014971). App store review
required publicly reachable URLs for a privacy policy and a support contact before the
submission was approved, and this site continues to serve as the app's live marketing,
privacy, and support presence:

- `index.html` — landing page, with an App Store badge, app icon, and screenshot strip
- `how-to-play.html` — how the game is played (mirrors the in-game How To Play screen)
- `privacy.html` — privacy policy
- `support.html` — support / contact, with an iOS-focused FAQ
- `terms.html` — terms of use
- `credits.html` — third-party asset attribution

The former web build (`shattered-stars.vercel.app`) is retired. Every page links to the App
Store listing instead — update `https://apps.apple.com/app/id6796014971` in all 6 pages'
nav plus the CTAs if the app ever changes its App Store ID.

Both Apple's "Data Not Collected" privacy label and Google Play's "No data collected" Data
safety declaration match what `privacy.html` describes — the game has no accounts, no
analytics, and no third-party trackers.

## Structure

```
index.html            Home / landing
how-to-play.html       How To Play
privacy.html            Privacy policy
support.html            Support & contact
terms.html               Terms of use
credits.html              Asset attribution
css/site.css               Shared stylesheet (design tokens, layout, panels)
fonts/orbitron-latin.woff2
favicon.ico
images/                    Wordmark, unit art, and How To Play screenshots copied from the
                           game's public/images; a few (e.g. campaign_map.png) are site-specific
                           screenshots added directly here, not sourced from the game repo
images/app-store-badge.svg  Apple's official "Download on the App Store" badge (Marketing
                           Tools, black/en-us). Trademarked asset — do not recolour, add
                           filters/glow, or otherwise restyle it; only resize proportionally.
images/app-icon.jpg        512x512 App Store app icon
images/screenshots/        App Store screenshots (iPhone set), resized/recompressed for web
mockups/                   Design exploration (3 homepage directions) — reference only, not shipped
```

## Design system

Visual language matches the game's title screen and How To Play screen: Orbitron display
type, a cyan accent (`--title-accent`), hex-tag buttons, and translucent dark reading panels
over starfield art. The `:root` design tokens in `css/site.css` are copied from the game's
`src/hud/hud.css` — if the game's palette changes, update both.

## Updating content

All pages are static HTML with a shared header/nav/footer duplicated per page (no templating).
When editing shared chrome (nav links, footer), update every page.

## Local preview

No build step — open any `.html` file directly, or serve the folder:

```bash
npx serve .
```
