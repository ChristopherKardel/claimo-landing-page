# App screenshots

The website ships only `assets/img/screens/games-{de,en}-{540,1080}.webp` (hero).
They were made from the captures of 10 November 2026, with the Google Play icon
next to the rating removed (Google brand review, December 2026). New captures
must not show that icon.

The older PNG captures and the `offer-*` images were removed in December 2026
(they are in the Git history). `tools/partner/build.mjs` (currently disabled) needs
new `offer-{de,en}-{540,1080}.webp` captures before it is switched on again, and
`tools/mockups/hero-bonus.html` no longer finds its PNG captures.
