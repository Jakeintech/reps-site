# reps-site

Marketing, support and legal pages for the Reps iOS app, served by GitHub Pages at
https://jakeintech.github.io/reps-site/.

Source of truth for `index.html`, `privacy-policy.html`, `support.html`,
`data-deletion.html`, `style.css` and `assets/` is `site/` in Jakeintech/Reps
(copy changes from there). `terms-of-service.html` and `health-disclaimer.html`
live only here for now.

The guide pages (Lock Screen, progressive overload, year in review, Apple Watch,
no account, switching, programs and calculators) also live only here. `index.html`
links to them, so carry those links into `site/` before copying it over again.

`531.html` was corrected here on December 23, 2026: 5/3/1 Lite does set its main lifts from a training max
(`WaveProgram.swift`). `scripts/make_site_pages.py` in the app repo still has the old note, so fix it there before
running it again.

The app links to these exact paths (`Shared/Services/LegalURLs.swift` in the app
repo), so don't rename files.
