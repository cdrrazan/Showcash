# CLAUDE.md

Guidance for Claude Code (and other AI assistants) working in this repository.
Follow everything here unless Rajan says otherwise in the session. Personal,
uncommitted overrides go in `CLAUDE.local.md` (gitignored).

## Project

- **Name:** Showcash
- **What it is:** single-page, animated catalogue of the products built by Rajan Bhattarai
- **Repo:** `cdrrazan/Showcash` · **Visibility:** public · **License:** MIT
- **Stack:** static HTML + inline CSS + vanilla JS · no build step · no dependencies
- **Live / demo:** https://byaru.com (the repo's GitHub homepage)
- **Author:** Rajan Bhattarai (@cdrrazan) · github@rajan.dev
- **Tickets:** GitHub issues

## What this project is

**Showcash** is a single-page, animated showcase of products built by
Rajan Bhattarai ([@cdrrazan](https://github.com/cdrrazan)). It is a static
site — no framework, no build step, no dependencies.

## Repository layout

```
index.html        The entire site: markup, CSS, and JS in one self-contained file
README.md         Project overview with product table
assets/           Images used by the README (banner, screenshots)
.github/          CI workflow, Dependabot, issue/PR templates, CODEOWNERS
CHANGELOG.md      Keep a Changelog; add to `Unreleased` as you go
CONTRIBUTING.md   Contributor guide
CLAUDE.md         This file
```

## Architecture of index.html

- **Product data** lives in the `products` array inside the `<script>` tag.
  Each entry has: `name`, `cat` (category shown on the card and used by the
  filter bar), `tagline`, `desc`, `url`, `github`, `stack` (array), and
  `status` (`live` | `dev` | `soon`).
- The filter bar is generated from the distinct `cat` values; the colophon
  cell stays visible in every filter and spans the remainder of the last
  grid row (`sizeColophon()`).
- Cards are rendered into `#grid` by mapping over `products` — to add or edit
  a product, change the data array, not the markup.
- Cover images fall back to a gradient + monogram via an inline `onerror`
  handler, so cards never show broken images.
- Animations: aurora background (pure CSS), staggered scroll-in reveal via
  `IntersectionObserver`, hover lift/glow. All animation respects
  `prefers-reduced-motion`.
- Theme variables are defined in `:root` at the top of the stylesheet.

## Conventions

- Keep the site a **single self-contained HTML file** — inline all CSS/JS.
  Do not introduce build tools, package.json, or external JS libraries.
  The one permitted external resource is the Google Fonts stylesheet
  (Google Sans, used for all text including headings); the stack must
  keep a system-ui fallback so the page renders correctly offline.
- Colors are Material 3-style tokens in `:root` (dark default) with light
  overrides under `:root[data-theme="light"]` and
  `prefers-color-scheme: light` — surface/on-surface/primary/container
  pairs seeded from navy blue. Never hard-code a color in a component
  rule — add a token. Buttons use the `.btn` classes (filled, tonal,
  outlined, text) with an `::after` state layer.
- External images (GitHub avatars, OpenGraph previews) must always have a
  graceful fallback.
- Never invent product facts. Unverified products are labeled
  "In Development" or "Coming Soon" with no dead links.
- Product statuses: `live` requires a working public URL; `dev` means the
  repo exists but no public site; `soon` means nothing public yet.

## Commands

```sh
python3 -m http.server   # serve locally → http://localhost:8000
open index.html          # or open the file directly
```

CI (`.github/workflows/ci.yml`) runs `node --check` on every inline
`<script>`, validates product `status` values, and checks that referenced
`assets/` files exist. It uses Node built-ins only.

## Verifying changes

There is no test suite. Verify visually:

```sh
python3 -m http.server   # then open http://localhost:8000
```

Or headless (Chromium + Playwright), checking for `pageerror` events and
that `document.querySelectorAll('.card').length` matches the product count.

## How to work in this repo

1. **Before finishing any task:** verify in a browser (dark + light, every
   filter, no console errors), CI checks pass, and README / CLAUDE.md /
   CHANGELOG `Unreleased` are updated if behaviour or conventions changed.
2. **Commit only when Rajan asks**, then in small atomic Conventional Commits
   (`feat:` `fix:` `refactor:` `docs:` `style:` `chore:` `build:` `ci:` `perf:`),
   one concern per commit. If Rajan says "don't commit" / "I'll commit",
   leave changes unstaged and suggest commit messages instead.
3. **Branches:** base is `main` (no `develop`). Never commit directly to
   `main` unless Rajan explicitly says "commit to main". Branch name
   `type/desc`, e.g. `fix/broken-roost-link`. Push and PRs need Rajan's OK.
   Never force-push, never merge a PR.
4. **Ask before** adding any dependency or external resource, or changing the
   single-file architecture.
5. **Don't guess.** Never invent URLs, product facts or version history.

## Code standards

- JavaScript: `camelCase` functions/variables, `UPPER_SNAKE_CASE` constant
  lookup tables (`STATUS`, `CATS`). Names say what something is or does.
- CSS: lowercase hyphenated classes and custom properties; colours only via
  tokens.
- JSDoc on functions and the `Product` typedef. Inline comments explain *why*,
  not *what*. No commented-out code. Update comments with the code they
  describe, in the same commit.
- 2-space indentation, LF line endings (`.editorconfig`, `.gitattributes`).

## Definition of done

- [ ] Checked in a browser, no console errors
- [ ] Product facts verified; statuses follow the rules above
- [ ] README / CLAUDE.md updated if structure or conventions changed
- [ ] `CHANGELOG.md` `Unreleased` entry for visitor-facing changes
- [ ] Atomic Conventional Commits, no secrets committed
- [ ] CI green

## Never

- Commit secrets or `.env` files
- Force-push, or commit directly to `main` (unless Rajan explicitly says "commit to main")
- Mix unrelated changes in one commit
- Add build tools, `package.json`, JS libraries or other dependencies without asking
- Write placeholder images, fake badges, or invented docs content
- Start, stop or restart servers or background processes unless asked
