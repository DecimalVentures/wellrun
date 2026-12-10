# Wellrun decks

Investor decks for Wellrun, served with GitHub Pages.

- `decks/angels/` is the angels deck. It started as a copy of the built page at wellrunpm.com/decks/angels (December 11, 2026), with figures updated to the financial model of December 10, 2026.
- `_ploy_static/` holds the page's stylesheet and scripts. The question panels' text lives in `_ploy_static/_astro/page.kennzgde.js`. Visible slide text is also in `decks/angels/index.html`, so change both together.
- `.nojekyll` stops GitHub Pages from hiding the `_ploy_static` folder.

Preview locally from the folder above this one: `python3 -m http.server 4322`, then open http://localhost:4322/wellrun/decks/angels/
