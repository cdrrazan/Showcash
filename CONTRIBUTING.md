# Contributing to Showcash

Thanks for taking a look. Showcash is my personal product catalogue, so most
changes come from me, but fixes for typos, broken links, accessibility issues
or rendering bugs are very welcome.

## Setup

There is nothing to install. The whole site is one self-contained
`index.html`: markup, CSS and JavaScript inline, no build step, no
dependencies.

```sh
git clone https://github.com/cdrrazan/Showcash.git
cd Showcash
python3 -m http.server   # then open http://localhost:8000
```

Opening `index.html` directly in a browser works too.

## Branches

- Base branch: `main`.
- Branch names follow `type/desc`, e.g. `fix/broken-roost-link` or
  `docs/readme-preview`. `type` is the Conventional Commit type.
- Open a pull request into `main`. Never push straight to `main`.

## Commits

[Conventional Commits](https://www.conventionalcommits.org/), one concern per
commit:

`feat:` `fix:` `refactor:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`

Example: `fix(grid): keep colophon span correct on two-column layouts`

## Code style

- Keep the site a **single self-contained HTML file**. No build tools,
  `package.json` or external JS libraries. The Google Fonts stylesheet is
  the one allowed external resource, with a `system-ui` fallback.
- Colours are Material 3-style tokens in `:root`. Never hard-code a colour in
  a component rule; add a token instead, with a light-theme override.
- Products live in the `products` array in the `<script>` block. To add or
  edit a product, change the data, not the markup.
- External images always need a graceful fallback.
- Every animation must respect `prefers-reduced-motion`.
- Indentation: 2 spaces (see `.editorconfig`).

### Naming

- JavaScript: `camelCase` functions and variables, `UPPER_SNAKE_CASE` for
  constant lookup tables (`STATUS`, `CATS`).
- CSS: lowercase, hyphenated class names and custom properties.

## Product facts

Never invent product facts. A product is:

- `live` only with a working public URL,
- `dev` when the repo exists but there's no public site,
- `soon` when nothing is public yet.

## Checks

There is no test suite. Before opening a PR:

1. Serve the site and check it in a browser, in both dark and light themes,
   and with each category filter.
2. Confirm the browser console shows no errors.
3. Confirm the number of `.card` elements matches the product count plus the
   colophon card.

CI runs a JavaScript syntax check on the inline scripts and verifies the HTML
parses. It must be green before merge.

## Changelog

Add a line under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) for any change
a visitor would notice.
