# Portfolio site starter

Static site skeleton for a small game-design studio. Two pages, one stylesheet and a
machine-readable catalogue.

## Files

- `index.html` — landing page: intro, featured designs, awards, contact.
- `games.html` — full catalogue page (not created yet).
- `data/games.json` — machine-readable catalogue consumed by the site tooling.
- `assets/style.css` — the only stylesheet; every page must link it with
  `<link rel="stylesheet" href="assets/style.css">`.

## Markup conventions

- Each release year gets its own `<section>` whose first child is
  `<h2 class="year-heading">2025</h2>`.
- Each design is an `<article class="design" id="...">` containing:
  - `<h3>` with the title,
  - `<p class="meta">` with the publisher, the role and the player count,
    separated by `&middot;`.
- Featured designs on the landing page are `<a class="card" href="games.html#...">`
  blocks inside `.card-grid`.

Keep the stylesheet untouched: the layout depends on the class names above.
