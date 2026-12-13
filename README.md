<div align="center">

<img src="assets/banner.svg" alt="Showcash — the product catalogue of Rajan Bhattarai" width="100%">

<br><br>

[![Website](https://img.shields.io/badge/Website-cdrrazan.com-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](https://cdrrazan.com)
[![GitHub](https://img.shields.io/badge/GitHub-cdrrazan-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](https://github.com/cdrrazan)
[![X](https://img.shields.io/badge/X-@cdrrazan-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](https://x.com/cdrrazan)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-cdrrazan-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](https://www.linkedin.com/in/cdrrazan)
[![Writing](https://img.shields.io/badge/Writing-dev.to-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](https://dev.to/cdrrazan)
[![CI](https://img.shields.io/github/actions/workflow/status/cdrrazan/Showcash/ci.yml?branch=main&style=flat-square&label=CI)](https://github.com/cdrrazan/Showcash/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-0b0b0c?style=flat-square&labelColor=1e1e20&color=c8a978)](LICENSE)

<br>

*The complete product catalogue of* **Rajan Bhattarai** *— full-stack Rails engineer,*
*GitKraken Ambassador, and author of* Case Brand when Dev*.*

</div>

<br>

## Preview

<div align="center">
<img src="assets/preview-hero.png" alt="Editorial hero in dark mode with studio statement and author details" width="90%">
<br><br>
<img src="assets/preview-light.png" alt="The same hero in light mode — warm paper with dark brass accent" width="90%">
<br><br>
<img src="assets/preview-grid.png" alt="Hairline product grid with numbered entries and status markers" width="90%">
</div>

<br>

## The catalogue

| № | Product | Category | What it is | Stack | Status |
|---|---|---|---|---|---|
| 01 | **[Trackaru](https://trackaru.com)** | SaaS | Subscription tracking — never miss a payment | Rails | Live |
| 02 | **Trovaru** | SaaS | Domain & SSL operations for agencies | Rails | In development |
| 03 | **Linkaru** | Link Tools | URL shortening, analytics & QR codes | TypeScript | In development |
| 04 | **Linkart** | Link Tools | Link-in-bio pages, unlimited & instant | Rails | In development |
| 05 | **Signaru** | Dev Tools | Browser-trusted TLS certs via Let's Encrypt | Rails · ACME | In development |
| 06 | **Keeparu** | Writing | Private writing vault, public by choice | Rails | In development |
| 07 | **[Kamandar](https://kamandar.byaru.com)** | Dev Tools | Personal GitHub command center | Ruby stdlib | Live |
| 08 | **[Denizens](https://devis.im)** | Dev Tools | Free `name.devis.im` subdomains & aliases | Ruby · TS · Actions | Live |
| 09 | **Pasten** | Utilities | In the workshop | — | Coming soon |
| 10 | **[Roost](https://roost.pages.dev)** | Dev Tools | Local apps → live HTTPS on your own domain | Go · Docker · Caddy | Live |
| 11 | **[Boardly](https://boardly-gh.pages.dev)** | Dev Tools | GitHub Projects boards on autopilot | TS · Actions | Live |
| 12 | **[Kromab](https://github.com/cdrrazan/kromab)** | Utilities | Self-hosted Chrome bookmark manager | Cloudflare Pages · D1 | Live |

The catalogue is filterable by category on the page itself.

## Running locally

One self-contained `index.html`. No build step, no dependencies, no framework.

```sh
open index.html          # just open it
python3 -m http.server   # …or serve it → http://localhost:8000
```

There is no test suite. CI ([`ci.yml`](.github/workflows/ci.yml)) syntax-checks
the inline scripts with `node --check`, validates every product `status`, and
confirms referenced images exist in `assets/`.

## Adding a product

Edit the `products` array in the `<script>` block of `index.html`; the grid
and the category filters render from it. Each entry takes `name`, `cat`,
`tagline`, `desc`, `stack` and `status`, plus optional `url` and `github`.

| Status | Meaning |
|---|---|
| `live` | Has a working public URL |
| `dev` | Repo exists, no public site yet |
| `soon` | Nothing public yet |

## Design notes

- **Material 3** — navy blue tonal palette, rounded surface cards in a
  gapped grid, filter chips, pill buttons with state layers, elevation
  on hover, Google Sans throughout
- **Dark & light** — follows the system preference, with a manual toggle
  persisted in `localStorage`; deep navy surfaces or cool blue-white light
- **Data-driven** — products live in one JS array; the grid renders from it
- **Quiet motion** — staggered scroll reveals via `IntersectionObserver`,
  understated hover states, full `prefers-reduced-motion` support
- **Zero dependencies** — plain HTML, CSS and vanilla JS

## Project structure

```
index.html        The whole site: markup, CSS and JS inline
assets/           README banner and preview screenshots
.github/          CI workflow, Dependabot, issue/PR templates, CODEOWNERS
CHANGELOG.md      Notable changes (Keep a Changelog)
CONTRIBUTING.md   How to propose changes
CLAUDE.md         Guidance for AI coding assistants
```

## Contributing

Fixes for typos, broken links, accessibility or rendering bugs are welcome.
See [CONTRIBUTING.md](CONTRIBUTING.md) and the
[Code of Conduct](CODE_OF_CONDUCT.md). Security issues go through
[SECURITY.md](SECURITY.md), not public issues.

## License

[MIT](LICENSE) © Rajan Bhattarai

<br>

<div align="center">

*Built by [Rajan Bhattarai](https://cdrrazan.com) · [@cdrrazan](https://x.com/cdrrazan)*

</div>
