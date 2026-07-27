# Shattered Stars — Brochure Site

The public marketing/brochure site for [Shattered Stars](https://github.com/paulhitz/shattered-stars),
hosted via GitHub Pages. Plain HTML/CSS, no build step, no dependencies.

Live at: `https://paulhitz.github.io/shattered-stars-site/` (once Pages is enabled on this repo).

## Why this exists

App store review (Apple App Store, Google Play) requires publicly reachable URLs for a
privacy policy and a support contact before a submission can be approved. This site provides:

- `index.html` — landing page
- `how-to-play.html` — how the game is played (mirrors the in-game How To Play screen)
- `privacy.html` — privacy policy (**required for app store submission**)
- `support.html` — support / contact (**required for app store submission**)
- `terms.html` — terms of use
- `credits.html` — third-party asset attribution

## Before submitting to an app store

Two placeholders need real values — search the repo for them:

1. **Support email** — `support@shattered-stars.example` appears in `privacy.html`,
   `support.html`, and `terms.html`. Replace with a real, monitored address.
2. **Governing law jurisdiction** — `[JURISDICTION]` in `terms.html`. Fill in a country/state.

Both Apple's "Data Not Collected" privacy label and Google Play's "No data collected" Data
safety declaration match what `privacy.html` describes — the game has no accounts, no
analytics, and no third-party trackers. Fill in the store forms consistently with that page.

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
images/                    Copied from the game's public/images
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
