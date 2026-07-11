# Ann's Portfolio

A personal portfolio site built with plain HTML and CSS — showcasing my front-end development work and Adjumani Community Tech Hub, a peer-led digital skills initiative I founded for youth, women, and community members in Adjumani district, Uganda.

**Live site:** _add your GitHub Pages link here once deployed_

## Preview

_Add a screenshot here once deployed, e.g._
```md
![Portfolio homepage](screenshot.png)
```

## Sections

- **Hero** — intro headline with a diagonal stripe motif
- **About** — CS background and career path
- **Skills** — grouped by Layout & Structure, Styling & Interaction, Tooling
- **Projects** — freeCodeCamp projects and client work
- **Tech Hub** — Adjumani Community Tech Hub overview and partners
- **Contact** — email, LinkedIn, GitHub links

## Built with

- **HTML5** — semantic structure
- **CSS3** — no frameworks, no build tools
  - CSS custom properties (design tokens) for colors, fonts
  - Flexbox (nav, buttons, hero actions)
  - CSS Grid (`repeat()`, `1fr`) for skills/projects layout
  - `clamp()` for fluid, responsive type sizing
  - `repeating-linear-gradient()` for the stripe motif
  - `backdrop-filter: blur()` for the frosted sticky nav
  - `position: sticky` / `absolute` with `inset`
  - `prefers-reduced-motion` and visible focus states for accessibility
- **Google Fonts** — Space Grotesk, DM Sans, JetBrains Mono

## File structure

```
portfolio/
├── index.html
├── style.css
└── README.md
```

## Running locally

No build step or dependencies needed. Just open `index.html` in a browser, or use VS Code's Live Server extension for auto-reload while editing.

## Before deploying

- [ ] Replace placeholder email in the `mailto:` link
- [ ] Replace placeholder LinkedIn and GitHub URLs
- [ ] Swap project card descriptions/links for real repo URLs
- [ ] Add real project screenshots to the project swatches (optional)
- [ ] Deploy via GitHub Pages

## Notes to self

Concepts practiced in this build: CSS custom properties, `clamp()`, `repeating-linear-gradient()`, `backdrop-filter`, `inset`, CSS Grid `repeat()`, and `rel="noopener"` on external links.

## License

Personal project — feel free to browse the code, but please don't reuse the design or content as your own.