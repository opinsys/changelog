
# changelog.opinsys.fi

## Content updating

Edit `index.html`, commit and push to `gh-pages` or just use the edit
button on Github.

## Javascript hacking

Install node.js run `make`, edit `index.js`, commit bundle with `make
commit-js` and push.


## Styling

Pages are styled with the [Opinsys Design System](https://github.com/opinsys/designsystem)
plus a thin brand layer:

- `css/design-system.min.css` — vendored build of the design system (v3.11.0).
  To update, run `make` in the designsystem repo and copy
  `build/design-system-<version>.min.css` over it.
- `css/brand.css` — maps the Opinsys graphic guidelines (Pms 3561 / 7708 /
  Cool Gray 8, Poppins) onto the design system's `--os-*` tokens.
- `css/style.css` — page layout, built on the tokens.
- `img/opinsys-logo.svg`, `img/opinsys-logo-negative.svg` — logo for light and
  dark backgrounds (swapped with `prefers-color-scheme`).
- `fonts/` — Poppins (SIL Open Font License 1.1), Latin subset, self-hosted so
  that visitors' browsers do not contact Google Fonts.
